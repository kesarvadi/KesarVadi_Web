# 13 — Observability, Background Jobs, CI/CD & Operations

> Production-hardening layer: logging, metrics, health checks, background jobs, CI/CD, migrations.
> **SSOT scope:** This doc is authoritative for logging format, job queue, health endpoints, CI pipeline, and migration commands.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).

---

## 13.1 Logging Strategy (Structured JSON in Production)

Library: `github.com/rs/zerolog` (already in `go.mod`).

### Format
- **Development:** human-readable text (`LOG_FORMAT=text`).
- **Production:** single-line JSON (`LOG_FORMAT=json`) — easily ingested by Loki, CloudWatch, or `docker logs | jq`.

### Required fields on every log line

| Field | Source | Example |
|-------|--------|---------|
| `time` | RFC3339 UTC | `2026-04-30T10:21:33Z` |
| `level` | zerolog level | `info`, `warn`, `error` |
| `msg` | message | `request completed` |
| `request_id` | UUID v4 set by request middleware | `c3a1...` |
| `user_id` | from JWT claims if present | `550e8400-...` or empty |
| `method` | HTTP method | `POST` |
| `path` | request path | `/api/v1/orders` |
| `status` | HTTP status | `201` |
| `latency_ms` | request duration | `42` |
| `ip` | `c.ClientIP()` | `203.0.113.5` |

### Implementation

```go
// internal/middleware/logger.go
func RequestLogger() gin.HandlerFunc {
    return func(c *gin.Context) {
        start := time.Now()
        rid := uuid.New().String()
        c.Set("request_id", rid)
        c.Header("X-Request-ID", rid)

        c.Next()

        userID, _ := c.Get("user_id")
        log.Info().
            Str("request_id", rid).
            Interface("user_id", userID).
            Str("method", c.Request.Method).
            Str("path", c.FullPath()).
            Int("status", c.Writer.Status()).
            Int64("latency_ms", time.Since(start).Milliseconds()).
            Str("ip", c.ClientIP()).
            Msg("request completed")
    }
}
```

### Log levels — when to use what
- `debug`: development tracing only. Disabled in production.
- `info`: every request, every successful payment, every cache invalidation.
- `warn`: recoverable issue (Redis down → fail open, validation reject, expired token).
- `error`: unrecoverable per-request issue, webhook idempotency bypass, refund failure, stock-deduction-after-payment-mismatch.
- `fatal`: only at startup (DB unreachable, missing JWT_SECRET).

### Sensitive data — NEVER log
- Passwords (plain or hashed)
- JWT tokens
- Razorpay key_secret, webhook_secret
- Cloudinary api_secret
- Full credit card data (Razorpay handles this; we never see it)
- Customer phone numbers in plain text (mask: `98XXXXXX10`)

---

## 13.2 Health Checks

Three endpoints, all **public** (no auth), used by Docker healthchecks, Nginx upstream checks, and uptime monitors.

| Endpoint | Purpose | Returns |
|----------|---------|---------|
| `GET /api/v1/health` | Liveness — process is up | `200 {"status":"ok"}` |
| `GET /api/v1/health/ready` | Readiness — dependencies reachable | `200 {"status":"ready","db":"ok","redis":"ok"}` or `503` |
| `GET /api/v1/health/version` | Build metadata | `200 {"version":"1.0.0","commit":"abc123","built_at":"..."}` |

```go
// internal/handler/health_handler.go
func (h *HealthHandler) Live(c *gin.Context) {
    c.JSON(200, gin.H{"status": "ok"})
}

func (h *HealthHandler) Ready(c *gin.Context) {
    ctx, cancel := context.WithTimeout(c.Request.Context(), 2*time.Second)
    defer cancel()

    dbStatus := "ok"
    sqlDB, _ := h.db.DB()
    if err := sqlDB.PingContext(ctx); err != nil {
        dbStatus = "down"
    }

    redisStatus := "ok"
    if err := h.rdb.Ping(ctx).Err(); err != nil {
        redisStatus = "down"
    }

    code := 200
    if dbStatus != "ok" || redisStatus != "ok" {
        code = 503
    }
    c.JSON(code, gin.H{
        "status": map[bool]string{true: "ready", false: "not_ready"}[code == 200],
        "db": dbStatus, "redis": redisStatus,
    })
}
```

Build metadata is injected at compile time:
```bash
go build -ldflags "-X main.Version=$(git describe --tags) -X main.Commit=$(git rev-parse --short HEAD) -X main.BuildTime=$(date -u +%Y-%m-%dT%H:%M:%SZ)" -o server ./cmd/server
```

---

## 13.3 Metrics (Prometheus, optional but recommended)

Library: `github.com/prometheus/client_golang/prometheus`.

`GET /metrics` (auth: basic-auth or IP allowlist). Exposes:
- `http_requests_total{method,path,status}` — counter
- `http_request_duration_seconds{method,path}` — histogram
- `kesarvadi_orders_created_total` — counter
- `kesarvadi_payments_captured_total` — counter
- `kesarvadi_webhook_duplicate_total` — counter (idempotency hits)
- `kesarvadi_email_jobs_queued_total{type}` — counter
- `kesarvadi_email_jobs_failed_total{type}` — counter
- `kesarvadi_low_stock_products` — gauge (refreshed every 5 min)

For the 100 orders/day target, Prometheus is OPTIONAL. If not running Prometheus, leave the `/metrics` endpoint disabled by setting `METRICS_ENABLED=false`.

---

## 13.4 Background Jobs (Asynq)

Library: `github.com/hibiken/asynq` (Redis-backed Go job queue).

### Why a job queue
- **Email sending** must NEVER block the Razorpay webhook (5s timeout).
- **Refund processing** retries automatically on transient Razorpay errors.
- **Daily aggregations** (low-stock alerts, abandoned-cart pings) run on schedule.

### Queues and concurrency

```go
// cmd/worker/main.go — separate binary, runs in its own container
srv := asynq.NewServer(
    asynq.RedisClientOpt{Addr: cfg.Redis.Addr, Password: cfg.Redis.Password},
    asynq.Config{
        Concurrency: 5, // sufficient for 100 orders/day
        Queues: map[string]int{
            "critical": 6, // refunds, webhook follow-ups
            "default":  3, // emails
            "low":      1, // analytics
        },
    },
)
```

### Job types

| Task type | Queue | Max retries | Timeout |
|-----------|-------|-------------|---------|
| `email:order_confirmation` | default | 5 (exponential backoff) | 30s |
| `email:password_reset` | default | 3 | 30s |
| `email:email_verify` | default | 3 | 30s |
| `email:return_status_update` | default | 5 | 30s |
| `payment:retry_refund` | critical | 10 (24h max) | 60s |
| `analytics:recalc_product_rating` | low | 3 | 30s |
| `cron:low_stock_alert` (daily 09:00 IST) | low | 1 | 5m |

### Enqueue example

```go
// internal/service/email_service.go
func (s *EmailService) QueueOrderConfirmation(orderID uuid.UUID) error {
    payload, _ := json.Marshal(map[string]string{"order_id": orderID.String()})
    task := asynq.NewTask("email:order_confirmation", payload,
        asynq.Queue("default"),
        asynq.MaxRetry(5),
        asynq.Timeout(30*time.Second),
    )
    _, err := s.asynqClient.Enqueue(task)
    return err
}
```

### docker-compose addition

```yaml
  worker:
    build:
      context: ./backend
      dockerfile: Dockerfile
    restart: always
    env_file:
      - .env
    command: ["./worker"]
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    networks:
      - KesarVadi_network

  asynqmon:
    image: hibiken/asynqmon:latest
    restart: always
    environment:
      - REDIS_ADDR=redis:6379
      - REDIS_PASSWORD=${REDIS_PASSWORD}
    networks:
      - KesarVadi_network
    # Expose ONLY behind Nginx with basic auth at /admin/jobs
```

### Backend Dockerfile — add worker binary stage

In `backend/Dockerfile`, add to the build stage:
```dockerfile
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-s -w" -o worker ./cmd/worker
```
And copy in the runtime stage:
```dockerfile
COPY --from=builder /app/worker .
```

---

## 13.5 Database Migrations (Goose) — Production

Library: `github.com/pressly/goose/v3`.

### Folder
```
backend/migrations/
├── 001_create_users.up.sql
├── 001_create_users.down.sql
├── 002_create_categories.up.sql
├── 002_create_categories.down.sql
├── ... (one .up + one .down per migration)
```

Every migration MUST have a `.down.sql` that reverses the change. No exceptions.

### Commands

```bash
# Apply all pending migrations
docker compose exec backend ./server migrate up

# Rollback last migration
docker compose exec backend ./server migrate down

# Show current version
docker compose exec backend ./server migrate status

# Create new migration scaffold (dev machine)
goose -dir backend/migrations create add_coupons_table sql
```

### Wire-up in `cmd/server/main.go`

```go
if len(os.Args) > 1 && os.Args[1] == "migrate" {
    sqlDB, _ := db.DB()
    goose.SetBaseFS(nil) // use disk
    if err := goose.SetDialect("postgres"); err != nil { log.Fatal().Err(err).Send() }
    direction := "up"
    if len(os.Args) > 2 { direction = os.Args[2] }
    if err := goose.Run(direction, sqlDB, "./migrations"); err != nil {
        log.Fatal().Err(err).Msg("migration failed")
    }
    return
}
```

### Production rules
- **Forward-compatible only.** Never DROP columns in the same release that stops writing them. Use a 2-step deploy: stop writes → next release drops.
- **Never run AutoMigrate in production.** AutoMigrate only in `APP_ENV=development`.
- **Migrations run BEFORE the new app boots.** CI deploys: `migrate up` → health check passes → swap traffic.

---

## 13.6 CI/CD Pipeline (GitHub Actions)

### `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:18.3-alpine
        env:
          POSTGRES_USER: KesarVadi_test
          POSTGRES_PASSWORD: test
          POSTGRES_DB: KesarVadi_test
        ports: ['5433:5432']
        options: >-
          --health-cmd "pg_isready -U KesarVadi_test"
          --health-interval 10s --health-timeout 5s --health-retries 5
      redis:
        image: redis:8.0.18-alpine
        ports: ['6380:6379']
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version: '1.23'
      - name: Cache Go modules
        uses: actions/cache@v4
        with:
          path: ~/go/pkg/mod
          key: ${{ runner.os }}-go-${{ hashFiles('backend/go.sum') }}
      - name: Lint
        working-directory: backend
        run: |
          go install github.com/golangci/golangci-lint/cmd/golangci-lint@v1.62.2
          golangci-lint run ./...
      - name: Unit tests
        working-directory: backend
        run: go test ./tests/unit/... -v -race -cover
      - name: Integration tests
        working-directory: backend
        env:
          APP_ENV: test
          DB_HOST: localhost
          DB_PORT: '5433'
          REDIS_ADDR: localhost:6380
          JWT_SECRET: test-secret-32-bytes-long-xxxxxxxxxxxxx
        run: go test ./tests/integration/... -v

  frontend:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json
      - name: Install
        working-directory: frontend
        run: npm ci
      - name: Lint
        working-directory: frontend
        run: npm run lint
      - name: Type check
        working-directory: frontend
        run: npx tsc --noEmit
      - name: Unit tests
        working-directory: frontend
        run: npm test -- --ci --coverage --watchAll=false
      - name: Build
        working-directory: frontend
        env:
          NEXT_PUBLIC_API_URL: http://localhost:8080/api/v1
          NEXT_PUBLIC_RAZORPAY_KEY_ID: rzp_test_dummy
          NEXT_PUBLIC_CLOUDINARY_BASE_URL: https://res.cloudinary.com/KesarVadi
        run: npm run build
```

### `.github/workflows/deploy.yml` (deploy on push to main)

```yaml
name: Deploy to Production
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    needs: []
    steps:
      - uses: actions/checkout@v4
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1.0.3
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            set -euo pipefail
            cd /opt/KesarVadi
            git fetch --all
            git checkout main
            git reset --hard origin/main
            docker compose pull
            docker compose build backend frontend worker
            docker compose run --rm backend ./server migrate up
            docker compose up -d --no-deps backend frontend worker nginx
            # Wait for readiness
            for i in {1..30}; do
              if curl -fsS https://${{ secrets.PROD_DOMAIN }}/api/v1/health/ready; then exit 0; fi
              sleep 2
            done
            echo "Health check failed" >&2
            exit 1
```

Required GitHub secrets: `PROD_HOST`, `PROD_USER`, `PROD_SSH_KEY`, `PROD_DOMAIN`.

---

## 13.7 Operations Runbook

### Daily
- Verify `docker compose ps` shows all services healthy.
- Check yesterday's nightly DB backup exists in `/opt/backups/`.
- Skim `docker compose logs --since 24h backend | grep '"level":"error"'`.

### Weekly
- Rotate logs: ensure Docker log driver is `json-file` with `max-size=20m max-file=5`.
- Review Razorpay dashboard for failed webhooks → re-trigger from dashboard if our DB is out of sync.
- Run `docker compose exec backend ./server migrate status` to confirm migrations match the deployed code.

### Incident: webhook missed / payment captured but order still pending
1. Identify the order: `SELECT * FROM payments WHERE razorpay_pay_id IS NULL OR status != 'captured' AND created_at > now() - interval '1 day';`
2. Get the payment from Razorpay Dashboard.
3. Manually trigger: `docker compose exec backend ./server reconcile-payment --razorpay-pay-id pay_XXX`. (Add this as a CLI subcommand.)

### Incident: Redis down
- All cache reads return `redis.Nil` → service falls back to DB (cache-aside guarantees this).
- Rate limiter fails open (RULE: degrade availability over correctness for non-money endpoints).
- Refresh tokens are unavailable → all logged-in users get 401 on next refresh and must re-login.
- Guest carts are lost — acceptable.

### Incident: DB down
- Backend `/health/ready` returns 503 → Nginx returns 502 to users.
- No writes happen; no money is touched.
- Restore from latest `pg_dump` if data corrupted.

---

## 13.8 New Environment Variables (add to `.env.example`)

```env
# ─── BACKGROUND JOBS (ASYNQ) ─────────────────────────────────
ASYNQ_CONCURRENCY=5
ASYNQ_REDIS_DB=1                          # use a dedicated Redis DB for jobs

# ─── METRICS ─────────────────────────────────────────────────
METRICS_ENABLED=false                     # true to expose /metrics
METRICS_BASIC_AUTH_USER=metrics
METRICS_BASIC_AUTH_PASSWORD=change_me

# ─── BUILD METADATA (set by CI/CD, optional locally) ─────────
APP_VERSION=dev
APP_COMMIT=local
APP_BUILD_TIME=
```

These must also be added to `internal/config/config.go` per the same pattern as Doc 11.

---

*End of Doc 13. Return to: [00 — Index](./00_INDEX.md)*
