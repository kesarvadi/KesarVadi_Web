# 09 — Docker & Deployment

> All services run in Docker containers on a single VPS.
> Target: ~100 orders/day. Server: 2 vCPU, 4GB RAM, 40GB SSD.
> Single docker-compose.yml — no Kubernetes, no managed DB needed at this scale.
> **SSOT scope:** This doc is authoritative for Docker, Nginx, and deployment configs.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).

---

## 9.1 Container Architecture

```
VPS (2 vCPU, 4GB RAM)
└── Docker Compose Stack (KesarVadi_network bridge)
    │
    ├── nginx      :80 / :443 (EXPOSED to internet)
    │     ├──▶ frontend :3000 (internal only)
    │     └──▶ backend  :8080 (internal only)
    │
    ├── frontend   :3000 (Next.js, internal only)
    │
    ├── backend    :8080 (Go/Gin, internal only)
    │     ├──▶ db    :5432 (internal only)
    │     └──▶ redis :6379 (internal only)
    │
    ├── db         :5432 (PostgreSQL, internal only)
    │     └── Volume: pgdata
    │
    └── redis      :6379 (Redis, internal only)
          └── Volume: redisdata
```

---

## 9.2 Docker Compose — Production

```yaml
# docker-compose.yml
services:
  nginx:
    image: nginx:1.25-alpine
    restart: always
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/ssl:/etc/nginx/ssl:ro         # SSL certificates (gitignored)
    depends_on:
      - frontend
      - backend
    networks:
      - KesarVadi_network

  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    restart: always
    environment:
      - NODE_ENV=production
      - NEXT_PUBLIC_API_URL=https://yourdomain.com/api/v1
      - NEXT_PUBLIC_APP_NAME=KesarVadi
      - NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_live_xxx
      - NEXT_PUBLIC_CLOUDINARY_BASE_URL=https://res.cloudinary.com/KesarVadi
    depends_on:
      - backend
    networks:
      - KesarVadi_network

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    restart: always
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/api/v1/health"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - KesarVadi_network

  db:
    image: postgres:18.3-alpine
    restart: always
    environment:
      - POSTGRES_USER=KesarVadi
      - POSTGRES_PASSWORD=${DB_PASSWORD}
      - POSTGRES_DB=KesarVadi
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U KesarVadi"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - KesarVadi_network

  redis:
    image: redis:8.0.18-alpine
    restart: always
    command: >
      redis-server
      --requirepass ${REDIS_PASSWORD}
      --maxmemory 256mb
      --maxmemory-policy allkeys-lru
      --save 900 1
      --save 300 10
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD}", "ping"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - KesarVadi_network

networks:
  KesarVadi_network:
    driver: bridge

volumes:
  pgdata:
    driver: local
  redisdata:
    driver: local
```

> **Log rotation (apply to every service above):** add the following block under each service to bound disk use:
> ```yaml
>     logging:
>       driver: json-file
>       options:
>         max-size: "20m"
>         max-file: "5"
> ```

---

## 9.3 Docker Compose — Development Override

```yaml
# docker-compose.dev.yml
# Usage: docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
services:
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile.dev
    volumes:
      - ./frontend/src:/app/src
      - ./frontend/public:/app/public
    ports:
      - "3000:3000"   # Expose for direct browser access in dev
    environment:
      - NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
      - NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_test_xxx
      - NEXT_PUBLIC_CLOUDINARY_BASE_URL=https://res.cloudinary.com/KesarVadi

  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile.dev
    volumes:
      - ./backend:/app   # Mount source for Air hot reload
    ports:
      - "8080:8080"   # Expose for direct API testing in dev

  db:
    ports:
      - "5432:5432"   # Expose for DB client tools (DBeaver, pgAdmin)

  redis:
    ports:
      - "6379:6379"   # Expose for Redis Insight or redis-cli
```

---

## 9.4 Dockerfiles

### Backend Dockerfile — Production (Multi-stage)

```dockerfile
# backend/Dockerfile
# Stage 1: Build Go binary
FROM golang:1.26.2-alpine AS builder
WORKDIR /app
RUN apk add --no-cache git ca-certificates
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 \
    go build -ldflags="-s -w" -o server ./cmd/server

# Stage 2: Minimal runtime image
FROM alpine:3.19
WORKDIR /app
RUN apk add --no-cache ca-certificates tzdata
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY --from=builder /app/server .
COPY --from=builder /app/migrations ./migrations
USER appuser
EXPOSE 8080
STOPSIGNAL SIGTERM
CMD ["./server"]
```

### Backend Dockerfile — Development (with Air hot reload)

```dockerfile
# backend/Dockerfile.dev
FROM golang:1.26.2-alpine
WORKDIR /app
RUN apk add --no-cache git
RUN go install github.com/air-verse/air@latest
COPY go.mod go.sum ./
RUN go mod download
COPY . .
EXPOSE 8080
CMD ["air", "-c", ".air.toml"]
```

### Backend .air.toml (hot reload config)

```toml
# backend/.air.toml
root = "."
tmp_dir = "tmp"

[build]
  cmd = "go build -o ./tmp/server ./cmd/server"
  bin = "./tmp/server"
  include_ext = ["go", "tpl", "tmpl", "html"]
  exclude_dir = ["assets", "tmp", "vendor", "tests"]
  delay = 1000  # ms

[log]
  time = true
```

### Frontend Dockerfile — Production (Multi-stage, standalone output)

```dockerfile
# frontend/Dockerfile
# Stage 1: Install dependencies
FROM node:20-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

# Stage 2: Build
FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Stage 3: Runtime (uses Next.js standalone output)
FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
ENV PORT=3000
CMD ["node", "server.js"]
```

### Frontend Dockerfile — Development

```dockerfile
# frontend/Dockerfile.dev
FROM node:20-alpine
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm install
COPY . .
EXPOSE 3000
CMD ["npm", "run", "dev"]
```

---

## 9.5 Nginx Configuration

```nginx
# nginx/conf.d/default.conf
upstream frontend { server frontend:3000; }
upstream backend  { server backend:8080;  }

server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    # Redirect all HTTP to HTTPS
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name yourdomain.com www.yourdomain.com;

    ssl_certificate     /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_ciphers         HIGH:!aNULL:!MD5;

    # Security headers
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    # Compression
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml;
    gzip_min_length 1000;

    # Request size limit (for image + video uploads — max 50MB video + overhead)
    client_max_body_size 60M;

    # API requests → Go Backend
    location /api/ {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 60s;
    }

    # Razorpay Webhook → Go Backend
    location /webhooks/ {
        proxy_pass http://backend/api/v1/webhooks/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    # Next.js static assets (immutable, cache 1 year)
    location /_next/static/ {
        proxy_pass http://frontend;
        add_header Cache-Control "public, max-age=31536000, immutable";
    }

    # Everything else → Next.js
    location / {
        proxy_pass http://frontend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

---

## 9.6 Deployment Steps (First Time)

```bash
# 1. SSH into your VPS
ssh root@your-server-ip

# 2. Install Docker
curl -fsSL https://get.docker.com | sh
systemctl enable docker && systemctl start docker

# 3. Clone repository
git clone https://github.com/your-org/KesarVadi.git /opt/KesarVadi
cd /opt/KesarVadi

# 4. Configure environment variables
cp .env.example .env
nano .env   # Fill in all required values (DB password, JWT secret, Razorpay keys, Cloudinary keys)

# 5. Build and start all services
docker compose up --build -d

# 6. Run database migrations and seed data
docker compose exec backend ./server migrate
docker compose exec backend ./server seed
# This creates: all tables, default categories, admin user (admin@KesarVadi.com)

# 7. Install Certbot and get SSL certificate
apt install certbot
certbot certonly --standalone -d yourdomain.com -d www.yourdomain.com
# Copy certificates to nginx/ssl/
cp /etc/letsencrypt/live/yourdomain.com/fullchain.pem ./nginx/ssl/
cp /etc/letsencrypt/live/yourdomain.com/privkey.pem ./nginx/ssl/

# 8. Restart Nginx to apply SSL
docker compose restart nginx

# 9. Verify everything is running
docker compose ps
curl https://yourdomain.com/api/v1/health
```

---

## 9.7 Makefile Commands

```makefile
# Makefile at project root

dev:
	docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build

prod:
	docker compose up --build -d

stop:
	docker compose down

restart:
	docker compose restart

logs:
	docker compose logs -f

backend-logs:
	docker compose logs -f backend

db-shell:
	docker compose exec db psql -U KesarVadi -d KesarVadi

redis-shell:
	docker compose exec redis redis-cli -a $$REDIS_PASSWORD

backup:
	docker compose exec db pg_dump -U KesarVadi KesarVadi > backups/backup_$$(date +%Y%m%d_%H%M%S).sql

migrate:
	docker compose exec backend ./server migrate

seed:
	docker compose exec backend ./server seed

test-backend:
	cd backend && go test ./... -v -cover

rebuild-backend:
	docker compose up --build -d backend

rebuild-frontend:
	docker compose up --build -d frontend
```

---

## 9.8 Server Recommendations

| Metric | Value |
|--------|-------|
| Target load | ~100 orders/day |
| Recommended server | 2 vCPU, 4GB RAM, 40GB SSD |
| Provider options | DigitalOcean Droplet ($24/mo) or AWS EC2 t3.small |
| Estimated monthly cost | $20–30/mo including storage |
| Backup strategy | Daily PostgreSQL dump to local file, weekly to offsite |

---

## 9.9 Database Backup Automation

```bash
# Add to crontab on VPS (crontab -e)
# Daily backup at 2 AM
0 2 * * * cd /opt/KesarVadi && docker compose exec -T db pg_dump -U KesarVadi KesarVadi > /opt/backups/KesarVadi_$(date +\%Y\%m\%d).sql

# Keep only last 7 days of backups
0 3 * * * find /opt/backups -name "KesarVadi_*.sql" -mtime +7 -delete
```

---

*Next: [10 — Development Workflow & Feature Checklist →](./10_DEVELOPMENT_WORKFLOW.md)*
