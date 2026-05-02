# 01 — System Design & Architecture

> **KesarVadi E-Commerce Platform**
> Scale: ~100 orders/day on a single VPS
> Stack: Golang (Gin) · Next.js 16.2.4 · PostgreSQL 18.3 · Redis 8.0.18 · Cloudinary · Razorpay
> **SSOT scope:** This doc is authoritative for architecture diagrams and request flow sequences.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth) for definitive business rules.

---

## 1.1 High-Level Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                           INTERNET                                   │
└─────────────────────────────┬────────────────────────────────────────┘
                              │
                              ▼
┌──────────────────────────────────────────────────────────────────────┐
│                   NGINX REVERSE PROXY (:80 / :443)                   │
│          SSL Termination · Rate Limiting · Gzip Compression          │
│     /* → Next.js Frontend     /api/* → Go Backend                   │
└──────────┬───────────────────────────────────┬───────────────────────┘
           │                                   │
           ▼                                   ▼
┌──────────────────────────┐    ┌──────────────────────────────────────┐
│  NEXT.JS 16.2.4 FRONTEND │    │         GOLANG (GIN) BACKEND         │
│        (:3000)           │    │                (:8080)               │
│                          │    │                                      │
│  App Router (SSR/ISR)    │    │  Auth Module    (JWT + RBAC)         │
│  React Server Components │    │  Product Module (CRUD + Search)      │
│  Tailwind CSS 4.2.4      │    │  Order Module   (Lifecycle)          │
│  Zustand (client state)  │    │  Cart Module    (DB + Guest Redis)   │
│  Axios (API calls)       │    │  Payment Module (Razorpay)           │
│  react-hook-form + zod   │    │  Upload Module  (Cloudinary)         │
│                          │    │  Admin Module   (Dashboard)          │
│  API Calls ─────────────────▶ REST /api/v1/*                        │
└──────────────────────────┘    └──────────┬───────────┬──────────────┘
                                           │           │
                              ┌────────────┘           └──────────────┐
                              ▼                                        ▼
               ┌──────────────────────────┐         ┌─────────────────────────┐
               │  POSTGRESQL 18.3 (:5432) │         │   REDIS 8.0.18 (:6379)  │
               │                          │         │                         │
               │  Users & Addresses       │         │  JWT Refresh Tokens     │
               │  Products & Categories   │         │  Product/Category Cache │
               │  Orders & Order Items    │         │  Guest Cart (Hash)      │
               │  Payments & Refunds      │         │  OTP Codes (email)      │
               │  Reviews & Ratings       │         │  Rate Limit Counters    │
               │  Wishlists               │         │  Search Result Cache    │
               │                          │         │                         │
               └──────────────────────────┘         └─────────────────────────┘
                              │
                              ▼
               ┌──────────────────────────┐
               │     EXTERNAL SERVICES    │
               │                          │
               │  Razorpay  (Payments)    │
               │  Cloudinary (Images)     │
               │  SMTP      (Emails)      │
               └──────────────────────────┘
```

---

## 1.2 Key Architecture Rules

These rules are absolute — do NOT deviate from them:

| Rule | Details |
|------|---------|
| **Next.js never touches DB** | Next.js NEVER connects to PostgreSQL or Redis directly |
| **Next.js never touches Cloudinary API** | Only displays Cloudinary image URLs, never uploads |
| **Image upload is backend-proxied** | Frontend sends file to Go backend → Go uploads to Cloudinary → returns URL |
| **JWT is only on backend** | Next.js only stores and forwards JWT tokens, never validates them |
| **All business logic in Go** | Pricing, inventory, order management — all in Go service layer |
| **Nginx is the only public entry point** | PostgreSQL and Redis are never exposed externally |

---

## 1.3 Request Flow — Page Load (SSR/ISR)

```
User Browser
    │
    ▼
Nginx (:443) ──────▶ Next.js Server (:3000)
                           │
                           │ [Server Component fetches data]
                           ▼
                     Go Backend (:8080)
                           │
                           ├──▶ Redis (check cache key) ──▶ HIT → return JSON
                           │
                           └──▶ PostgreSQL (cache MISS) ──▶ query → store in Redis → return JSON
                                     │
                                     ▼
                           Next.js renders HTML → sends to browser
```

---

## 1.4 Request Flow — Client-Side API Call (Add to Cart, Place Order)

```
User Browser (React Client Component)
    │
    │ fetch('/api/v1/cart', { method: 'POST', headers: { Authorization: 'Bearer <token>' } })
    ▼
Nginx → Go Backend (:8080)
              │
              ├──▶ CORS Middleware
              ├──▶ Rate Limit Middleware (Redis counter)
              ├──▶ Auth Middleware (validate JWT, set user context)
              ├──▶ Input Validation (go-playground/validator)
              ├──▶ Handler → Service → Repository
              ├──▶ PostgreSQL (write)
              ├──▶ Redis (invalidate related cache keys)
              │
              ▼
        JSON Response → Browser updates UI
```

---

## 1.5 Payment Flow (Razorpay)

```
User clicks "Pay Now"
    │
    ▼
Next.js → POST /api/v1/orders  [create order in PostgreSQL, status=pending]
    │
    ▼
Next.js → POST /api/v1/orders/create-payment
    │           │
    │           ▼
    │     Go Backend → Razorpay API (create razorpay order)
    │           │
    │           ▼ returns razorpay_order_id + key_id
    │
    ▼
Next.js opens Razorpay Checkout Modal (Checkout.js)
    │
    │ [User completes payment on Razorpay's UI]
    │
    ├──▶ Razorpay sends WEBHOOK → POST /api/v1/webhooks/razorpay
    │         │
    │         ├──▶ Verify HMAC-SHA256 signature
    │         ├──▶ Update payment status in PostgreSQL (status=captured)
    │         ├──▶ Update order status (status=confirmed)
    │         ├──▶ Decrement product stock (atomic SQL update)
    │         ├──▶ Clear user's cart
    │         └──▶ Send order confirmation email (SMTP)
    │
    └──▶ Frontend also calls POST /api/v1/orders/verify-payment [cross-verify signature]
              │
              ▼ Redirect to /orders/success?order_id=...
```

---

## 1.6 Media Upload Flow (Cloudinary — Backend Proxied)

> **For complete media type/size limits, see [00_INDEX.md RULE 3](./00_INDEX.md#rule-3--media-upload-limits-one-definitive-set).**

```
Admin user selects image or video in browser
    │
    │ POST /api/v1/admin/products/:id/media  (multipart/form-data)
    ▼
Go Backend
    │
    ├──▶ Validate file type + size (see RULE 3 in 00_INDEX)
    ├──▶ Upload to Cloudinary using cloudinary-go SDK
    │         Folder: KesarVadi/products/
    │         Image transformation: q_auto, f_auto, w_1200, c_limit
    │         Video transformation: q_auto, f_auto, w_1280, c_limit
    │         ResourceType: "image" or "video" based on file type
    │
    ├──▶ Cloudinary returns secure_url + public_id
    │
    ├──▶ Save ProductMedia record in PostgreSQL (media_type: image|video)
    │
    └──▶ Return { id, media_url, media_type, is_primary } to frontend
```

> **Customer uploads:** Reviews (images only) and return request proof (images + videos) follow the same backend-proxied flow via their respective endpoints. See RULE 3 in 00_INDEX for limits.

---

## 1.7 Architecture Decision Table

| Decision | Choice | Reason |
|----------|--------|--------|
| Backend Framework | Gin (Go) | Fast, minimal overhead, great middleware ecosystem |
| Frontend Framework | Next.js 16.2.4 App Router | SSR/ISR for SEO, React Server Components, Mobile-first responsive |
| CSS Framework | Tailwind CSS 4.2.4 | Rapid UI development, utility-first, Mobile-first |
| Database | PostgreSQL 18.3 | ACID transactions, JSONB, full-text search |
| ORM | GORM | Developer velocity, auto-migrations, relationship handling |
| Cache | Redis 8.0.18 | Session store, cache, rate limiting, guest cart |
| Auth | JWT (Access + Refresh) | Stateless, works with SSR/CSR hybrid |
| Payment | Razorpay | India-focused, Go SDK, UPI support |
| Image Storage | Cloudinary | CDN, transformations, free tier sufficient for 100 orders/day |
| Email | SMTP | Simple, no vendor lock-in |
| Containers | Docker Compose | Single-command dev and prod |
| Reverse Proxy | Nginx | SSL termination, routing, static file caching |
| Scale Target | Single VPS | 100 orders/day — no need for clustering |
| Delivery | Flat ₹50 via delivery partner + self-pickup option | See RULE 4 in 00_INDEX |
| Monetary storage | int64 in paise | Prevents floating-point rounding bugs (see RULE 2 in 00_INDEX) |

---

## 1.8 Security Layers

```
Layer 1: Nginx
  ├── SSL/TLS (Let's Encrypt via Certbot)
  ├── Rate Limiting (100 req/min per IP)
  ├── Request Size Limit (10MB max body)
  └── Security Headers (HSTS, X-Content-Type-Options, X-Frame-Options)

Layer 2: Go Middleware
  ├── CORS (whitelist Next.js origin only)
  ├── JWT validation on all protected routes
  ├── RBAC (admin role check on admin routes)
  ├── Input Validation (go-playground/validator on every request body)
  └── Rate Limiting per route (5 req/min for login, 100 req/min general)

Layer 3: Database
  ├── Parameterized queries via GORM (prevents SQL injection)
  ├── PostgreSQL not exposed outside Docker network
  └── Least-privilege DB user (SELECT/INSERT/UPDATE/DELETE only, no DROP)

Layer 4: Application
  ├── Bcrypt password hashing (cost=12)
  ├── Razorpay webhook HMAC-SHA256 signature verification
  ├── All secrets in environment variables (never hardcoded)
  └── Cloudinary credentials only in Go backend (never in frontend)
```

---

## 1.9 Component Communication Matrix

| From → To | Next.js | Go Backend | PostgreSQL | Redis | Razorpay | Cloudinary | SMTP |
|-----------|---------|------------|------------|-------|----------|------------|------|
| **Next.js** | — | HTTP REST (fetch/axios) | ❌ Never | ❌ Never | JS Checkout modal only | Image URLs only | ❌ Never |
| **Go Backend** | ❌ | — | TCP :5432 (GORM) | TCP :6379 (go-redis) | HTTPS (razorpay-go SDK) | HTTPS (cloudinary-go SDK) | TCP :587 (SMTP) |
| **PostgreSQL** | ❌ | Responds to queries | — | ❌ | ❌ | ❌ | ❌ |
| **Redis** | ❌ | Responds to commands | ❌ | — | ❌ | ❌ | ❌ |
| **Razorpay** | JS events | Webhooks (HTTPS POST) | ❌ | ❌ | — | ❌ | ❌ |
| **Cloudinary** | ❌ | Returns URLs | ❌ | ❌ | ❌ | — | ❌ |

---

*Next: [02 — Technology Stack →](./02_TECHNOLOGY_STACK.md)*
