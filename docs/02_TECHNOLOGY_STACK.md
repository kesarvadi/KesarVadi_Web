# 02 — Technology Stack & Responsibilities

> Every technology in this stack has a specific job. This document explains **what** each does,
> **why** it was chosen, **what version** to use, and **how it connects** to others.
> **SSOT scope:** This doc is authoritative for dependency versions and library configurations.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).

---

## 2.1 Technology Map

```
USER (Browser)
    │
    ▼ HTTPS
NGINX 1.30.0 (Reverse Proxy + SSL)
    │
    ├── /* ──────────────▶ NEXT.JS 16.2.4 (Frontend, :3000)
    │                         │ TypeScript + Tailwind CSS 4.2.4 (Mobile-first)
    │                         │ Server Components (SSR/ISR)
    │                         │ Client Components (Cart, Forms)
    │                         │ Zustand (client state)
    │                         │ Axios (HTTP client)
    │
    └── /api/* ──────────▶ GOLANG 1.26.2 / GIN (Backend API, :8080)
                              │
                              ├──▶ POSTGRESQL 18.3 (:5432) via GORM
                              ├──▶ REDIS 8.0.18 (:6379) via go-redis
                              ├──▶ RAZORPAY API (HTTPS, razorpay-go SDK)
                              ├──▶ CLOUDINARY API (HTTPS, cloudinary-go SDK)
                              └──▶ SMTP Server (TCP :587)
```

---

## 2.2 Next.js 16.2.4 — Frontend

| Property | Value |
|----------|-------|
| **Role** | User-facing web application (all pages and UI) |
| **Port** | 3000 (internal Docker, not exposed publicly) |
| **Language** | TypeScript |
| **CSS** | Tailwind CSS 4.2.4 | Utility-first CSS, configured for mobile-first responsive design |
| **Rendering** | SSR (product/category pages) + ISR (static pages) + CSR (cart, forms) |

### What Next.js Handles
- All UI rendering (pages, layouts, components)
- SEO via SSR on product pages, category pages, homepage
- Client-side interactivity: cart, checkout form, login/register
- Displaying Cloudinary image URLs (Next.js Image component with Cloudinary domain)
- File-based routing via App Router
- Server Components for data fetching (no extra JS sent to browser)
- Client Components for interactive elements (wrapped in `'use client'`)

### What Next.js Does NOT Handle
- ❌ Business logic (all in Go)
- ❌ Database connections (never connects to PostgreSQL or Redis)
- ❌ Image uploads (sends to Go backend, Go uploads to Cloudinary)
- ❌ JWT validation (only stores and sends tokens)
- ❌ Payment processing (only opens Razorpay modal)

### Dependencies (package.json)

```json
{
  "dependencies": {
    "next": "15.1.4",
    "react": "19.0.0",
    "react-dom": "19.0.0",
    "zustand": "5.0.2",
    "axios": "1.7.9",
    "react-hook-form": "7.54.2",
    "zod": "3.24.1",
    "@hookform/resolvers": "3.9.1",
    "react-hot-toast": "2.4.1",
    "lucide-react": "0.469.0",
    "sharp": "0.33.5",
    "recharts": "2.15.0"
  },
  "devDependencies": {
    "typescript": "5.7.2",
    "@types/node": "22.10.5",
    "@types/react": "19.0.2",
    "@types/react-dom": "19.0.2",
    "tailwindcss": "3.4.17",
    "postcss": "8.4.49",
    "autoprefixer": "10.4.20",
    "eslint": "9.17.0",
    "eslint-config-next": "15.1.4"
  }
}
```

> **Version note:** Next.js 16 / Tailwind CSS 4 / TypeScript 6 / React 19.2 mentioned elsewhere as future targets are NOT yet stable releases at implementation time. Use the versions above (latest stable as of January 2026). Upgrade only after migration testing.

### next.config.ts — Image Domains

```typescript
// frontend/next.config.ts
import type { NextConfig } from 'next'

const nextConfig: NextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'res.cloudinary.com',
        pathname: '/KesarVadi/**',
      },
    ],
  },
  output: 'standalone', // Required for Docker deployment
}

export default nextConfig
```

### Tailwind CSS Configuration

```typescript
// frontend/tailwind.config.ts
import type { Config } from 'tailwindcss'

const config: Config = {
  content: [
    './src/pages/**/*.{js,ts,jsx,tsx,mdx}',
    './src/components/**/*.{js,ts,jsx,tsx,mdx}',
    './src/app/**/*.{js,ts,jsx,tsx,mdx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50:  '#f0fdf4',
          100: '#dcfce7',
          500: '#22c55e',
          600: '#16a34a',  // Main brand green
          700: '#15803d',
          900: '#14532d',
        },
        accent: {
          500: '#f59e0b',  // Amber — used for sale badges, stars
        },
      },
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
    },
  },
  plugins: [],
}

export default config
```

### Color System (Used Throughout UI)

| Token | Hex | Usage |
|-------|-----|-------|
| `primary-600` | #16a34a | Buttons, links, active states |
| `primary-50` | #f0fdf4 | Backgrounds, hover states |
| `accent-500` | #f59e0b | Sale badges, star ratings |
| `gray-900` | #111827 | Primary text |
| `gray-600` | #4b5563 | Secondary text |
| `gray-100` | #f3f4f6 | Card backgrounds, borders |
| `white` | #ffffff | Page background, cards |
| `red-600` | #dc2626 | Error states, out of stock |

---

## 2.3 Golang 1.26.2 (Gin) — Backend API

| Property | Value |
|----------|-------|
| **Role** | REST API server — all business logic, data access, external service calls |
| **Port** | 8080 (internal Docker) |
| **Language** | Go 1.26.2 |
| **Framework** | Gin |

### What Go Backend Handles
- All business logic (pricing, inventory validation, order management)
- JWT generation and validation
- All CRUD operations via GORM
- Input validation and sanitization
- Razorpay: order creation, signature verification, refund processing
- Image upload processing and forwarding to Cloudinary
- Email sending (order confirmations, password reset)
- Redis: cache management, session storage, rate limiting
- Webhook processing (Razorpay)

### What Go Backend Does NOT Handle
- ❌ HTML rendering (that is Next.js)
- ❌ Static file serving (that is Nginx)
- ❌ SSL termination (that is Nginx)

### go.mod Dependencies

```
github.com/gin-gonic/gin              v1.12.0  — HTTP framework
gorm.io/gorm                          v1.31.2  — ORM
gorm.io/driver/postgres               v1.6.0   — PostgreSQL GORM driver
github.com/redis/go-redis/v9          v9.19.0  — Redis client
github.com/razorpay/razorpay-go/v2    v2.0.0   — Razorpay payment SDK
github.com/golang-jwt/jwt/v5          v5.3.1   — JWT tokens
github.com/go-playground/validator/v10 v10.30.2 — Input validation
golang.org/x/crypto                   v0.50.0  — bcrypt password hashing
github.com/joho/godotenv              v1.5.1   — .env file loading
github.com/rs/zerolog                 v1.35.1  — Structured logging
github.com/google/uuid                v1.6.0   — UUID generation
github.com/cloudinary/cloudinary-go/v2 v2.15.0  — Cloudinary image upload
gorm.io/datatypes                     v1.2.7   — JSONB support
github.com/lib/pq                     v1.12.3  — PostgreSQL array types
github.com/microcosm-cc/bluemonday    v1.0.27  — HTML sanitization (XSS prevention)
github.com/hibiken/asynq              v0.25.1  — Background job queue (Redis-backed)
github.com/pressly/goose/v3           v3.24.1  — SQL migrations (production)
github.com/prometheus/client_golang   v1.20.5  — Optional Prometheus metrics
```

### Gin Middleware Stack (Applied in Order)

```
Incoming Request
    │
    ├── 1. Recovery()           — panic recovery, returns 500 instead of crashing
    ├── 2. Logger()             — zerolog request logging (method, path, status, latency)
    ├── 3. CORS()               — whitelist frontend origin only
    ├── 4. RateLimiter()        — Redis-backed per-IP counter
    ├── 5. AuthMiddleware()     — JWT validation (applied only on protected routes)
    ├── 6. AdminMiddleware()    — role=admin check (applied only on admin routes)
    │
    ▼
Route Handler → Service Layer → Repository Layer → Database
```

---

## 2.4 PostgreSQL 18.3 — Primary Database

| Property | Value |
|----------|-------|
| **Role** | Persistent data store — source of truth for all data |
| **Port** | 5432 (internal Docker only, never exposed publicly) |
| **Access** | Only from Go backend via GORM |

### What PostgreSQL Stores
- Users (customers and admins)
- Products (all four categories: fruits, plants, seeds, fertilizers)
- Categories (tree structure with parent/child)
- Product images (Cloudinary URLs, not files)
- Orders and order items (with price snapshot at order time)
- Payments (Razorpay IDs, status)
- Addresses (shipping and billing)
- Reviews and ratings
- Wishlists

### Connection from Go Backend (GORM)

```go
dsn := "host=db user=KesarVadi password=<DB_PASSWORD> dbname=KesarVadi port=5432 sslmode=disable"
db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{
    Logger: logger.Default.LogMode(logger.Info),
})
sqlDB, _ := db.DB()
sqlDB.SetMaxOpenConns(10)   // Sufficient for 100 orders/day
sqlDB.SetMaxIdleConns(5)
sqlDB.SetConnMaxLifetime(300 * time.Second)
```

---

## 2.5 Redis 8.0.18 — Cache & Session Store

| Property | Value |
|----------|-------|
| **Role** | Caching, JWT refresh token store, guest cart, rate limiting, OTP |
| **Port** | 6379 (internal Docker only) |
| **Access** | Only from Go backend via go-redis |
| **Max Memory** | 256MB (allkeys-lru eviction policy) |

### What Redis Stores

| Use Case | Key Pattern | TTL |
|----------|-------------|-----|
| Single product cache | `product:{slug}` | 30 min |
| Product list page | `products:list:{page}:{limit}:{cat}:{sort}:{order}` | 15 min |
| Featured products | `products:featured` | 1 hour |
| Category tree | `categories:tree` | 2 hours |
| Homepage data | `homepage:data` | 30 min |
| Search results | `search:{sha256(query+filters)}` | 10 min |
| JWT refresh token | `refresh:{token_id}` | 7 days |
| Guest cart | `cart:guest:{session_id}` | 7 days |
| Email OTP | `otp:email:{email}` | 10 min |
| Rate limit counter | `ratelimit:{ip}:{endpoint}` | 1 min |
| Email verify token | `email_verify:{token}` | 24 hours |
| Password reset token | `pwd_reset:{token}` | 1 hour |

### Connection from Go Backend

```go
rdb := redis.NewClient(&redis.Options{
    Addr:     "redis:6379",
    Password: "<REDIS_PASSWORD>",
    DB:       0,
    PoolSize: 10,  // Sufficient for 100 orders/day
})
```

---

## 2.6 Cloudinary — Image Storage & CDN

| Property | Value |
|----------|-------|
| **Role** | Store and serve all product and category images |
| **Upload Method** | Go backend uploads using cloudinary-go SDK (server-side only) |
| **Frontend Access** | Next.js displays Cloudinary URLs — never uploads directly |

### Folder Structure in Cloudinary

```
KesarVadi/
├── products/          — Product images + videos (auto-optimized)
│   ├── alphonso-mango-main.webp
│   ├── alphonso-mango-2.webp
│   └── alphonso-mango-video.mp4
├── categories/        — Category banner images (max 800px wide)
│   ├── fresh-fruits.webp
│   └── fruit-plants.webp
├── reviews/           — Customer review images (max 5 per review)
│   └── review-abc123-1.webp
├── returns/           — Return request proof (images + videos)
│   ├── return-xyz789-1.webp
│   └── return-xyz789-video.mp4
└── avatars/           — User profile avatars (max 200x200px, square crop)
```

### Upload Configuration (Go backend)

```go
// Upload options for product images
imageParams := uploader.UploadParams{
    Folder:         "KesarVadi/products",
    Transformation: "q_auto,f_auto,w_1200,c_limit",
    ResourceType:   "image",
}

// Upload options for product videos
videoParams := uploader.UploadParams{
    Folder:         "KesarVadi/products",
    Transformation: "q_auto,f_auto,w_1280,c_limit",
    ResourceType:   "video",
}
// Returns: secure_url like https://res.cloudinary.com/KesarVadi/...
```

### Accepted Formats & Limits

> **See [00_INDEX.md RULE 3](./00_INDEX.md#rule-3--media-upload-limits-one-definitive-set) for the complete, definitive media limits table.** Do not duplicate here.

---

## 2.7 Razorpay — Payment Gateway

| Property | Value |
|----------|-------|
| **Role** | Process all payments (UPI, Cards, Net Banking, Wallets) |
| **Backend SDK** | razorpay-go/v2 |
| **Frontend** | Razorpay Checkout.js (loaded from Razorpay CDN at payment time) |
| **Currency** | INR only |
| **Amount format** | Always in **paise** (Rs 599.00 = 59900 paise) |

---

## 2.8 Nginx 1.30.0 — Reverse Proxy

| Property | Value |
|----------|-------|
| **Role** | Public entry point — SSL, routing, compression, security headers |
| **Ports** | :80 (HTTP) and :443 (HTTPS) |

### Routing Rules
- `/api/*` → Go Backend (:8080)
- `/webhooks/*` → Go Backend (:8080)
- `/_next/static/*` → Next.js with long-term cache (1 year, immutable)
- `/*` → Next.js Frontend (:3000)

---

## 2.9 Docker & Docker Compose — Containerization

All services run in Docker containers on a single VPS.

```
docker-compose.yml services:
├── nginx      (public, :80/:443 exposed)
├── frontend   (Next.js, :3000 internal)
├── backend    (Go/Gin, :8080 internal)
├── db         (PostgreSQL 18.3, :5432 internal)
└── redis      (Redis 8.0.18, :6379 internal)

Network: KesarVadi_network (bridge)
Volumes: pgdata (PostgreSQL data), redisdata (Redis persistence)
```

---

## 2.10 Version Requirements

| Technology | Version |
|------------|---------|
| Go | 1.26.2 |
| Node.js | 20 LTS |
| Next.js | 16.2.4 |
| PostgreSQL | 18.3 |
| Redis | 8.0.18 |
| Docker | 24+ |
| Docker Compose | 2.20+ |
| Nginx | 1.30.0 |
| Tailwind CSS | 4.2.4 |

---

*Next: [03 — Database Design →](./03_DATABASE_DESIGN.md)*
