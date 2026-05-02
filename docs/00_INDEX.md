# KesarVadi E-Commerce Platform — Technical Documentation

> **Project:** KesarVadi — E-Commerce for Fruits, Fruit Plants, Veggie Seeds & Fertilizers
> **Backend:** Golang 1.26.2 (Gin framework)
> **Frontend:** Next.js 16.2.4 (App Router, TypeScript, Tailwind CSS 4.2.4) — Mobile-first, responsive for laptops
> **Database:** PostgreSQL 18.3 (via GORM ORM)
> **Cache:** Redis 8.0.18
> **Payments:** Razorpay (UPI, Cards, Net Banking, Wallets)
> **Image Storage:** Cloudinary (all product/category images)
> **Email:** SMTP (Gmail or any SMTP provider)
> **Deployment:** Docker Compose on a single VPS (2 vCPU, 4GB RAM)
> **Target Scale:** ~100 orders/day maximum
> **Team Size:** 1–2 Developers

---

## Document Index

| # | Document | Description | Authoritative For |
|----|----------|-------------|-------------------|
| 00 | **This file** | Canonical rules, quick start, SSOT guide | Business rules, architecture constraints |
| 01 | [System Design & Architecture](./01_SYSTEM_DESIGN.md) | Architecture diagram, request flows, component communication | Architecture diagrams, request flow sequences |
| 02 | [Technology Stack](./02_TECHNOLOGY_STACK.md) | Every technology, its role, version, and connections | Dependency versions, library configs |
| 03 | [Database Design](./03_DATABASE_DESIGN.md) | Complete PostgreSQL schemas, GORM models, indexes, seed data | GORM models, DB schema, indexes, seed data |
| 04 | [API Design](./04_API_DESIGN.md) | All REST endpoints with request/response examples | API contracts, request/response shapes |
| 05 | [Project Structure](./05_PROJECT_STRUCTURE.md) | Folder layout for Go backend and Next.js frontend | File/folder names, component responsibility |
| 06 | [Authentication & Security](./06_AUTH_AND_SECURITY.md) | JWT flow, RBAC, bcrypt, middleware implementation | Auth code, JWT, password, middleware |
| 07 | [Razorpay Payment Integration](./07_PAYMENT_INTEGRATION.md) | End-to-end payment flow, webhook handling, refunds | Payment code, Razorpay integration |
| 08 | [Redis Caching Strategy](./08_REDIS_CACHING.md) | Cache keys, TTLs, invalidation, rate limiting, guest cart | Redis keys, cache patterns, TTLs |
| 09 | [Docker & Deployment](./09_DOCKER_AND_DEPLOYMENT.md) | Dockerfiles, docker-compose, Nginx config, deployment steps | Docker, Nginx, deployment |
| 10 | [Development Workflow & Feature Checklist](./10_DEVELOPMENT_WORKFLOW.md) | Complete list of all features to implement | Build order, task checklist |
| 11 | [Environment Variables](./11_ENVIRONMENT_VARIABLES.md) | Complete .env reference for all services | Env vars, config loader |
| 12 | [Testing Strategy](./12_TESTING_STRATEGY.md) | Unit, integration, and E2E testing with code examples | Test code, data-testid attrs |
| 13 | [Observability, Background Jobs, CI/CD & Operations](./13_OBSERVABILITY_OPS_CICD.md) | Logging, health checks, Asynq job queue, GitHub Actions pipeline, Goose migrations, runbook | Logging format, job queue, health endpoints, CI pipeline, migrations |
| — | [AI Development Prompts](./AI_DEVELOPMENT_PROMPTS.md) | 6 phased prompts for AI vibe coding (copy-paste ready) | AI prompt instructions |

---

## Single Source of Truth (SSOT) Guide

> **RULE FOR AI:** When a detail appears in multiple documents, the document listed as "Authoritative For" wins. If a conflict exists between any doc and `00_INDEX.md` CANONICAL RULES below, the CANONICAL RULES win. NEVER invent rules not documented here.

| Concern | Authoritative Document |
|---------|----------------------|
| Business rules (shipping, returns, stock, etc.) | **This file (00_INDEX)** — CANONICAL RULES section |
| GORM model struct definitions | **03_DATABASE_DESIGN** |
| API endpoint contracts (URL, method, request, response) | **04_API_DESIGN** |
| File/folder paths and component names | **05_PROJECT_STRUCTURE** |
| Auth middleware code | **06_AUTH_AND_SECURITY** |
| Payment/refund code | **07_PAYMENT_INTEGRATION** |
| Redis key patterns and TTLs | **08_REDIS_CACHING** |
| Docker/Nginx/deployment configs | **09_DOCKER_AND_DEPLOYMENT** |
| Environment variable names and defaults | **11_ENVIRONMENT_VARIABLES** |
| Logging, health checks, job queue, CI/CD, migrations | **13_OBSERVABILITY_OPS_CICD** |

---

## CANONICAL RULES — Single Source of Truth

> **These are the definitive business rules for the entire project. Other documents may reference these rules but MUST NOT contradict them. If any document contradicts a rule below, this document wins.**

### RULE 1 — Architecture Constraints (NEVER violate)
1. Next.js NEVER connects to PostgreSQL or Redis directly.
2. Next.js NEVER uploads to Cloudinary — only displays image URLs.
3. Image/video upload flow: `Frontend → Go Backend (multipart) → Cloudinary SDK → returns URL`.
4. All business logic lives in Go service layer, NEVER in handlers or frontend.
5. JWT validation happens ONLY in Go backend. Next.js only stores and forwards tokens.
6. Nginx is the ONLY public entry point. PostgreSQL and Redis are NEVER exposed externally.

### RULE 2 — Monetary Values (CRITICAL — prevents rounding bugs)
- All monetary fields are stored as `int64` in **paise** (1 Rupee = 100 paise).
- Database columns use `BIGINT`, NOT `decimal` or `float`.
- GORM model fields use `int64`, NOT `float64`.
- API responses return amounts in **paise**. Frontend converts: `(amount / 100).toFixed(2)`.
- Razorpay also uses paise natively — no conversion needed for Razorpay API calls.
- Example: ₹599.00 is stored as `59900`, ₹50.00 shipping is `5000`.

### RULE 3 — Media Upload Limits (one definitive set)
| Media Context | Allowed Types | Max Size | Max Count | Max Duration | Cloudinary Folder |
|---------------|--------------|----------|-----------|-------------|-------------------|
| Product images (admin) | jpeg, png, webp | 5 MB | unlimited | — | `KesarVadi/products/` |
| Product videos (admin) | mp4, mov, webm | 50 MB | unlimited | 2 minutes | `KesarVadi/products/` |
| Category banner (admin) | jpeg, png, webp | 5 MB | 1 per cat | — | `KesarVadi/categories/` |
| Review images (customer) | jpeg, png, webp | 5 MB | 5 per review | — | `KesarVadi/reviews/` |
| Review videos | ❌ NOT ALLOWED | — | — | — | — |
| Return proof images (customer) | jpeg, png, webp | 5 MB | 5 per request | — | `KesarVadi/returns/` |
| Return proof video (customer) | mp4, mov, webm | 50 MB | 1 per request | 2 minutes | `KesarVadi/returns/` |
| User avatar | jpeg, png, webp | 5 MB | 1 per user | — | `KesarVadi/avatars/` |

### RULE 4 — Shipping & Delivery
- `delivery_method = "delivery"` → `shipping_fee = 5000` (₹50 flat, in paise).
- `delivery_method = "self_pickup"` → `shipping_fee = 0`.
- If ANY product in cart has `is_shippable = false` → ONLY `self_pickup` is allowed.
- `shipping_address_id` is NULL when `delivery_method = "self_pickup"`.
- `billing_address_id` is REQUIRED for both methods (used for invoice). For `self_pickup`, the billing address is collected at checkout from the user's saved addresses (or a quick form) but no shipping happens.
- Non-shippable products: large plants that admin marks `is_shippable=false`.

### RULE 5 — Return Policy (per product, NOT per category)
- `is_returnable` is set per product by admin. Recommended defaults:
  - Fresh Fruits → `false` (perishable, no returns)
  - Fruit Plants → `true` (7-day return window)
  - Vegetable Seeds → `true` (7-day return window, sealed/unused)
  - Fertilizers → `true` (7-day return window, sealed/unused)
- `is_returnable` is **snapshot** into `order_items.is_returnable` at order creation. Product changes do NOT affect past orders.
- Return window: **7 days** from delivery/pickup date. After 7 days, return not allowed.
- Admin CAN override at discretion for severe quality issues even on non-returnable items.

### RULE 6 — Return Request Flow (uniform — NO direct admin refund)
```
Customer submits return request:
  POST /orders/:id/return-request (multipart: item_ids + reason + description + images + optional video)
  │
  ├── Validate: order status = delivered|picked_up
  ├── Validate: within 7-day return window
  ├── Validate: selected items have is_returnable=true (from order_items snapshot)
  ├── Upload proof media to Cloudinary (KesarVadi/returns/)
  ├── Create return_request (status=pending) + return_request_items + return_request_media
  └── Show message: "Our team will review your request and contact you if needed."

Admin reviews:
  GET /admin/return-requests (filterable: pending|approved|rejected)
  GET /admin/return-requests/:id (view proof media, reason, items)
  │
  ├── If satisfied → PUT /admin/return-requests/:id/approve
  │     └── Triggers Razorpay refund automatically (amount = sum of approved items)
  │     └── Updates return_request status: pending → approved → refunded
  │
  └── If not satisfied → PUT /admin/return-requests/:id/reject (with admin_notes)
        └── OR contacts customer via phone call for clarification

Return request statuses: pending → approved → refunded | pending → rejected
```
- There is NO direct admin refund endpoint. ALL refunds go through return request flow.

### RULE 7 — Stock Deduction
- Stock is deducted ONLY in the Razorpay webhook handler after `payment.captured`.
- NEVER deduct stock at order creation time.
- Atomic SQL: `UPDATE products SET stock_quantity = stock_quantity - qty WHERE id = ? AND stock_quantity >= qty`
- If atomic update returns 0 rows affected → stock insufficient → log error (webhook already paid, handle manually).

### RULE 8 — Order Status Flow
```
Delivery orders:    pending → confirmed → processing → shipped → delivered
Self-pickup orders: pending → confirmed → processing → ready_for_pickup → picked_up
Both can:           → cancelled | → refunded (after return request approval)
```
- Order cancellation rules (definitive):
  - `delivery_method = self_pickup`: cancellable while `status ∈ {pending, confirmed, processing, ready_for_pickup}`. Not cancellable once `picked_up`.
  - `delivery_method = delivery`: cancellable while `status ∈ {pending, confirmed, processing}`. NOT cancellable once `shipped` or `delivered`.
  - If the order's payment is already `captured`, cancellation triggers a full Razorpay refund. This is the ONLY refund path outside the Return Request flow and is restricted to pre-fulfillment cancellations.
  - On cancellation, stock is restored atomically: `UPDATE products SET stock_quantity = stock_quantity + qty WHERE id = ?` per order item.
- Order number format: `KV-YYYYMMDD-XXXX` (zero-padded sequential per day, resets at midnight UTC). Sequence is generated atomically using a Postgres advisory lock keyed on the date — see `internal/utils/order_number.go`.

### RULE 9 — Auth & Roles
- Two roles ONLY: `customer` and `admin`.
- Access token: JWT, 15 minutes, HS256.
- Refresh token: JWT, 7 days, stored in Redis (`refresh:{token_id}` → `user_id`), rotated on every refresh.
- Password requirements: min 8 chars, at least 1 uppercase, 1 lowercase, 1 digit, 1 special character.
- bcrypt cost factor: 12.

### RULE 10 — Reviews
- Only users with a DELIVERED or PICKED_UP order containing the product can review.
- One review per user per product (unique constraint on `user_id + product_id`).
- Reviews require admin approval (`is_approved = false` by default).
- Images only — NO video for reviews. Max 5 images, 5 MB each.
- After review approve/delete → recalculate product `avg_rating` and `review_count`.

### RULE 11 — Guest Cart
- Guest cart stored in Redis Hash: `cart:guest:{session_id}`, field = `product_id`, value = `quantity`, TTL 7 days.
- `session_id` from UUID cookie set on first visit.
- On login: merge guest cart into user's DB cart. Add quantities, cap at `stock_quantity`, delete guest key.
- `/cart` page is NOT auth-protected (guest cart exists). `/checkout` IS auth-protected.

### RULE 12 — Tax
- Tax is set to `0` paise for MVP. Field exists in schema for future use. Do NOT remove.

---

## Confirmed Technology Decisions (No Ambiguity)

| Decision | Answer |
|----------|--------|
| CSS Framework | **Tailwind CSS 4.2.4** |
| Image/Video Storage | **Cloudinary** — server-side upload only (see RULE 3) |
| Payment Gateway | **Razorpay** — UPI, Cards, Net Banking, Wallets |
| Email | **SMTP** — Gmail or any SMTP server |
| SMS/OTP | **Not implemented in MVP** — email is primary verification |
| Frontend CDN | **Not used** — Nginx serves Next.js, Cloudinary serves images/videos |
| Database ORM | **GORM** — AutoMigrate in dev, Goose SQL files for production |
| Containers | **Docker Compose** — single VPS, no Kubernetes |
| Monetary storage | **int64 in paise** — see RULE 2 |

---

## Quick Start

```bash
# Clone the repo
git clone https://github.com/your-org/KesarVadi.git && cd KesarVadi

# Copy and configure environment variables
cp .env.example .env
# Edit .env with your actual values (DB password, JWT secret, Razorpay keys, Cloudinary keys)

# Start all services (dev mode with hot reload)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build

# Run database migrations and seed initial data
docker compose exec backend ./server migrate
docker compose exec backend ./server seed

# Services available at:
# Frontend:   http://localhost:3000
# Backend API: http://localhost:8080/api/v1
# PostgreSQL:  localhost:5432
# Redis:       localhost:6379
```

---

## Architecture in One Line

```
Browser → Nginx (:80/:443) → [Next.js :3000 | Go Backend :8080] → [PostgreSQL :5432 | Redis :6379]
                                                                  → [Razorpay API | Cloudinary API | SMTP]
```

---

*Each document is self-contained for its domain. Start with Document 01 for the full architecture picture. For any business rule, refer to CANONICAL RULES above.*
