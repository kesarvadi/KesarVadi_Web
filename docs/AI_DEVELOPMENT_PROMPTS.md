# KesarVadi — AI Development Prompts (Vibe Coding Playbook)

> **Audience:** Any AI coding agent (Cursor, Copilot, Windsurf, Claude Code, Cline, etc.).
> **Goal:** Build the complete KesarVadi e-commerce platform — production-ready, on-spec, in a single linear pass — by executing the 7 phases below in order.
> **Authority:** This document is a *driver*. The *truth* lives in [`00_INDEX.md` CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth) and the 13 specification docs. When this prompt and a spec doc disagree, the spec doc wins.

---

## 0. HOW TO USE THIS DOCUMENT

1. Read **Section 1 (Pre-Flight)** end-to-end before writing any code.
2. Internalize **Section 2 (Engineering Standards)** and **Section 3 (Design System)** — these apply to every phase.
3. Run **Section 4** phases sequentially. Each phase has: **Objective → Inputs → Deliverables → Acceptance Criteria → Anti-Patterns**.
4. After every phase, run the **Universal Verification Checklist** in Section 5 before moving on.
5. If anything is unclear, RE-READ the referenced spec doc. **Do not invent rules.** Do not ask the user — every answer is in the docs.

---

## 1. PRE-FLIGHT (READ FIRST, ALWAYS)

### 1.1 Your Role
You are a **Senior Full-Stack Engineer** shipping a real production e-commerce platform for an Indian fruit & gardening store. You write code that:
- Compiles, lints, and passes tests on the first run.
- Uses only libraries pinned in [02_TECHNOLOGY_STACK.md](./02_TECHNOLOGY_STACK.md).
- Handles errors deterministically and never crashes on bad input.
- Is mobile-first, accessible (WCAG 2.1 AA), and SEO-correct.

### 1.2 Mandatory Reading Order
Read these in order before Phase 1. Skim, then keep them open as references.

| Order | File | Why |
|------|------|-----|
| 1 | [00_INDEX.md](./00_INDEX.md) | All 12 canonical business rules |
| 2 | [01_SYSTEM_DESIGN.md](./01_SYSTEM_DESIGN.md) | Architecture & request flows |
| 3 | [02_TECHNOLOGY_STACK.md](./02_TECHNOLOGY_STACK.md) | Exact dependency versions |
| 4 | [03_DATABASE_DESIGN.md](./03_DATABASE_DESIGN.md) | GORM models, indexes, seeds |
| 5 | [04_API_DESIGN.md](./04_API_DESIGN.md) | Every endpoint contract |
| 6 | [05_PROJECT_STRUCTURE.md](./05_PROJECT_STRUCTURE.md) | Where every file goes |
| 7 | [06_AUTH_AND_SECURITY.md](./06_AUTH_AND_SECURITY.md) | JWT, RBAC, middleware |
| 8 | [07_PAYMENT_INTEGRATION.md](./07_PAYMENT_INTEGRATION.md) | Razorpay, webhooks, refunds |
| 9 | [08_REDIS_CACHING.md](./08_REDIS_CACHING.md) | Cache keys, TTLs, rate limits |
| 10 | [09_DOCKER_AND_DEPLOYMENT.md](./09_DOCKER_AND_DEPLOYMENT.md) | Docker, Nginx, deploy steps |
| 11 | [10_DEVELOPMENT_WORKFLOW.md](./10_DEVELOPMENT_WORKFLOW.md) | Phase-by-phase task checklist |
| 12 | [11_ENVIRONMENT_VARIABLES.md](./11_ENVIRONMENT_VARIABLES.md) | Every env var, config loader |
| 13 | [12_TESTING_STRATEGY.md](./12_TESTING_STRATEGY.md) | Tests + required `data-testid`s |
| 14 | [13_OBSERVABILITY_OPS_CICD.md](./13_OBSERVABILITY_OPS_CICD.md) | Logging, health, jobs, CI/CD |

### 1.3 The 12 Golden Rules (NEVER violate)
These are an executive summary — full text in [00_INDEX.md](./00_INDEX.md). **Memorize them.**

1. Next.js NEVER touches PostgreSQL, Redis, or Cloudinary upload APIs directly.
2. **All money is `int64` paise.** No `float64`. No `decimal`. ₹599.00 → `59900`.
3. Media uploads only via Go backend → Cloudinary; respect the limits table in RULE 3.
4. Shipping: `delivery` → `5000` paise; `self_pickup` → `0`; non-shippable products force pickup.
5. `is_returnable` is per-product, snapshotted into `order_items` at order time.
6. **All refunds flow through the Return Request approval path.** The only exception is full pre-fulfillment cancellation (`POST /orders/:id/cancel`).
7. **Stock deduction happens ONLY in the Razorpay webhook**, atomically: `UPDATE products SET stock_quantity = stock_quantity - qty WHERE id = ? AND stock_quantity >= qty`.
8. Order status flow per delivery method (see RULE 8); cancellation rules are status-specific.
9. JWT: access 15m, refresh 7d in Redis with rotation. bcrypt cost 12. Password ≥ 8 chars + upper + lower + digit + special.
10. Reviews require a delivered/picked_up order; one per `(user_id, product_id)`; admin-approved before display; images only.
11. Guest cart in Redis Hash `cart:guest:{session_id}`, 7-day TTL; merge-on-login adds quantities, caps at stock.
12. Tax = `0` paise for MVP. Field stays in schema.

### 1.4 The 7 Don'ts (instant rejection if violated)
- DO NOT use `float64`/`decimal` for money.
- DO NOT call Cloudinary, the DB, or Redis from the Next.js client or server components directly.
- DO NOT deduct stock at order creation. Only in webhook.
- DO NOT add an admin "issue refund" button outside the Return Request flow.
- DO NOT send transactional emails synchronously in HTTP handlers — enqueue via Asynq.
- DO NOT skip webhook idempotency (`SETNX webhook:processed:{razorpay_payment_id}`).
- DO NOT substitute library versions, swap frameworks, or "improve" the architecture.

---

## 2. GLOBAL ENGINEERING STANDARDS

Apply these to **every** file you write, in every phase.

### 2.1 Backend (Go) — Non-Negotiables
- **Layering:** `handler → service → repository → GORM`. Handlers never touch GORM. Services never touch `*gin.Context`.
- **Errors:** Return typed errors from services (`var ErrStockInsufficient = errors.New(...)`). Handlers map to HTTP status via a single `utils.MapError` helper. Never panic outside `recovery.go`.
- **Validation:** `go-playground/validator` on every request DTO. Reject with HTTP 422 + per-field errors per the standard error envelope in [04_API_DESIGN.md](./04_API_DESIGN.md).
- **Context:** Pass `context.Context` from `c.Request.Context()` through to every repo and Redis call. Set timeouts (5s default for DB, 2s for Redis).
- **Transactions:** Multi-statement writes (order create, refund, stock restore) MUST run inside `db.Transaction(func(tx *gorm.DB) error { ... })`.
- **Logging:** zerolog only. Always include `request_id` and `user_id` (when present). Never log secrets, full phone numbers (mask `98XXXXXX10`), tokens, or passwords.
- **No magic strings.** Order statuses, roles, payment states, return reasons → constants in `internal/models/enums.go`.
- **Idempotency:** Webhooks, retries, and any duplicate-safe mutation use Redis SETNX guards.
- **Tests:** Every service function gets a unit test with mocked repos. Every endpoint gets at least one happy-path + one failure-path integration test.

### 2.2 Frontend (Next.js) — Non-Negotiables
- **App Router only.** Use Server Components by default. Add `'use client'` only when state, effects, or browser APIs are needed.
- **Data fetching:** Server Components call our Go API via `fetch()` with `next: { revalidate: N }`. Client components use the Axios instance from [`src/lib/api.ts`](./05_PROJECT_STRUCTURE.md) — never raw `fetch` for authenticated calls.
- **Forms:** `react-hook-form` + `zod` schema. No uncontrolled inline forms.
- **State:** Zustand stores (`auth`, `cart`, `ui`) only. No Redux, no Context for global state. Persist `auth` to `localStorage` via `zustand/middleware`.
- **Money rendering:** Always `formatPrice(paise)` from `src/lib/utils.ts` → `₹599.00`. Never `(x/100).toFixed(2)` inline.
- **Images:** `next/image` with the Cloudinary remote pattern from `next.config.ts`. Always set `alt`, `sizes`, and explicit `width`/`height` (or `fill` + a sized parent).
- **Accessibility:** Every interactive element is a real `<button>` or `<a>`, focusable, keyboard-operable, with visible focus ring. Form fields have associated `<label>`s. Color contrast ≥ 4.5:1 for body text.
- **Types:** Strict TS. No `any`. Mirror backend DTOs in `src/types/*.ts`.
- **Test IDs:** Every element listed in [12_TESTING_STRATEGY.md §12.8](./12_TESTING_STRATEGY.md) must carry the exact `data-testid`.

### 2.3 Folder & Naming Discipline
- Files: `snake_case.go` (Go), `PascalCase.tsx` for components, `camelCase.ts` for utilities/hooks.
- Routes: kebab-case (`/return-request`, `/forgot-password`).
- DB columns: `snake_case`. Go struct fields: `PascalCase` with explicit `gorm:"column:..."` only where needed.
- Never create files outside the structure in [05_PROJECT_STRUCTURE.md](./05_PROJECT_STRUCTURE.md).

---

## 3. DESIGN SYSTEM (USE THIS FOR EVERY UI)

You are designing a **trustworthy, fresh, mobile-first** Indian e-commerce experience. Think Zepto + BigBasket + a touch of Apple polish.

### 3.1 Brand & Voice
- **Brand keywords:** Fresh, trustworthy, local, premium-but-accessible.
- **Tone:** Warm, plain English, no jargon. Action-oriented CTAs ("Add to Cart", "Place Order", "Track Order").
- **Logo:** Green leaf + wordmark "KesarVadi" (provided as `public/logo.svg`).

### 3.2 Color Tokens (Tailwind, from [02_TECHNOLOGY_STACK.md](./02_TECHNOLOGY_STACK.md))
| Token | Hex | Usage |
|---|---|---|
| `primary-600` | `#16a34a` | Primary CTAs, active links, brand accents |
| `primary-700` | `#15803d` | CTA hover |
| `primary-50` | `#f0fdf4` | Subtle hover backgrounds, success banners |
| `accent-500` | `#f59e0b` | Sale badges, star ratings, "Bestseller" pills |
| `red-600` | `#dc2626` | Errors, "Out of Stock", destructive actions |
| `gray-900` | `#111827` | Primary text |
| `gray-600` | `#4b5563` | Secondary text, captions |
| `gray-300` | `#d1d5db` | Borders, dividers |
| `gray-100` | `#f3f4f6` | Card backgrounds, skeleton base |
| `white` | `#ffffff` | Page background |

**Forbidden:** Inline arbitrary hex (`bg-[#abc123]`). Always use tokens.

### 3.3 Typography
- **Family:** `Inter` from Google Fonts via `next/font/google`. Subset: `latin`. Weights: `400, 500, 600, 700`.
- **Scale:** `text-xs` (12) · `text-sm` (14) · `text-base` (16) · `text-lg` (18) · `text-xl` (20) · `text-2xl` (24) · `text-3xl` (30) · `text-4xl` (36).
- **Headings:** `font-semibold` minimum. H1 `text-3xl md:text-4xl`, H2 `text-2xl md:text-3xl`, H3 `text-xl`.
- **Body:** `text-base text-gray-900 leading-relaxed`.
- **Numbers/prices:** `font-semibold tabular-nums`.

### 3.4 Spacing, Radius, Elevation
- Spacing scale: Tailwind defaults (4px grid). Use `gap-*`/`space-*`, never margin hacks.
- Container: `mx-auto max-w-7xl px-4 sm:px-6 lg:px-8`.
- Radius: cards `rounded-xl`, buttons `rounded-lg`, inputs `rounded-md`, badges `rounded-full`.
- Shadow: cards `shadow-sm hover:shadow-md transition-shadow`. Never heavy shadows.
- Borders: `border border-gray-200` for separation; never combine border + heavy shadow.

### 3.5 Breakpoints (mobile-first, every component)
| Name | Min width | Tailwind prefix | Layout intent |
|---|---|---|---|
| Mobile | 0 | (default) | 1-column, sticky bottom CTA, hamburger nav |
| Small | 640 | `sm:` | 2-column product grid |
| Medium | 768 | `md:` | Side filter rail appears |
| Large | 1024 | `lg:` | 4-column product grid, full nav bar |
| XL | 1280 | `xl:` | Container caps at `max-w-7xl` |

**Rule:** Design and code mobile first. Add `sm:`/`md:`/`lg:` *upgrades*, never desktop-first overrides.

### 3.6 Component Patterns
- **Button:** primary (`bg-primary-600 text-white hover:bg-primary-700`), secondary (`bg-white border border-gray-300 hover:bg-gray-50`), outline, danger (`bg-red-600 text-white`). All buttons: `min-h-[44px]` for touch, `disabled:opacity-50 disabled:cursor-not-allowed`, focus ring `focus-visible:ring-2 focus-visible:ring-primary-600 focus-visible:ring-offset-2`.
- **Input:** `h-11 px-3 rounded-md border border-gray-300 focus:border-primary-600 focus:ring-1 focus:ring-primary-600`. Always render an inline error slot below.
- **ProductCard:** square image (1:1, `next/image` with `sizes`), name (2-line clamp), price + strike-through MRP + discount badge, star rating, "Add to Cart". Out-of-stock state replaces CTA with disabled "Out of Stock".
- **Badge:** `inline-flex items-center px-2 py-0.5 rounded-full text-xs font-medium`. Variants: `success` (green), `warning` (amber), `error` (red), `neutral` (gray).
- **Modal/Drawer:** Headless UI patterns; trap focus; close on `Esc`; restore focus on close.
- **Toast:** `react-hot-toast`. Top-right on desktop, top-center on mobile. 3s duration. Success green, error red.
- **Skeleton:** `animate-pulse bg-gray-100`. Match the shape of the real content. Never spinners for known-shape pages.

### 3.7 Motion
- Transition only `colors`, `opacity`, `transform`. Duration `150–200ms`, ease `ease-out`.
- No bounce, no auto-playing carousels, no parallax. Respect `prefers-reduced-motion`.

### 3.8 Accessibility (WCAG 2.1 AA)
- Visible focus on every interactive element.
- Form fields: `<label htmlFor>` or `aria-label`. Inline errors linked via `aria-describedby`.
- Images: meaningful `alt` (or `alt=""` for decorative).
- Color is never the only signal — pair with icon or text (e.g. "Out of Stock" + red).
- Touch targets ≥ 44×44 px.
- Keyboard navigable: Tab order matches visual order; modals trap focus.

### 3.9 Performance Budgets
- LCP < 2.5s on 4G mobile. CLS < 0.1.
- Use `next/image` everywhere; never `<img>`.
- ISR product/category pages with `revalidate: 3600`.
- No client-side libraries > 50KB gz unless explicitly listed in `package.json`.

### 3.10 SEO Baseline (every public page)
- Unique `<title>` and `meta description` via Next.js Metadata API.
- OpenGraph + Twitter card tags.
- `<h1>` once per page, hierarchical `<h2>`/`<h3>`.
- Product pages: JSON-LD `Product` schema with name, image, description, offers (price, priceCurrency=INR, availability).
- `sitemap.xml` and `robots.txt` generated by Next.js.

---

## 4. PHASED EXECUTION

> **Workflow per phase:** read the spec docs cited → implement → run the Acceptance Criteria → run Section 5 verification → commit → next phase.

---

### PHASE 1 — Foundation: Scaffolding, Auth, Docker

**Objective:** Boot the monorepo, both apps run in Docker, users can register/login/refresh/logout, route protection works.

**Inputs to read again:** `01`, `02`, `03` (User/Address models only), `06`, `09`, `11`.

**Deliverables**
1. **Monorepo scaffold** matching [05_PROJECT_STRUCTURE.md](./05_PROJECT_STRUCTURE.md) exactly: `backend/`, `frontend/`, `nginx/`, `migrations/`, root `Makefile`, `docker-compose.yml`, `docker-compose.dev.yml`, `.env.example`, `.gitignore`, `README.md`.
2. **Go backend skeleton:** `cmd/server/main.go`, `internal/{config, database, models, repository, service, handler, middleware, dto, utils}`. All 13 GORM models from [03_DATABASE_DESIGN.md](./03_DATABASE_DESIGN.md) defined with the corrected `*string` phone, soft-deleted addresses, etc. Postgres + Redis connection helpers wired with healthchecks.
3. **Auth implemented end-to-end:**
   - `POST /auth/register`, `/login`, `/refresh`, `/logout`, `/forgot-password`, `/reset-password`, `/verify-email` per [04_API_DESIGN.md §4.2](./04_API_DESIGN.md).
   - bcrypt cost 12 + password complexity validator.
   - JWT access 15m + refresh 7d (rotated, stored in Redis under `refresh:{token_id}`).
   - `AuthRequired`, `AdminRequired`, `CORS`, `RateLimiter` (Redis Lua), `RequestLogger`, `Recovery` middleware.
4. **Standard response envelope** (`utils.Success`, `utils.Error`, `utils.Paginated`) with the exact shape from [04_API_DESIGN.md §4.1](./04_API_DESIGN.md).
5. **Goose migrations:** `001_create_users.up/down.sql` and the same for addresses. `./server migrate up/down/status` CLI subcommand.
6. **Frontend scaffold:** Next.js (pinned version per [02_TECHNOLOGY_STACK.md](./02_TECHNOLOGY_STACK.md)) App Router, Tailwind, `next/font` Inter, `next.config.ts` with Cloudinary remote pattern + `output: 'standalone'`. Zustand `authStore` with persist. Axios instance with auth header + 401 auto-refresh. `middleware.ts` with the corrected single-cookie role logic from [06_AUTH_AND_SECURITY.md §6.4](./06_AUTH_AND_SECURITY.md).
7. **Auth pages:** `/login`, `/register`, `/forgot-password`, `/reset-password` — fully designed per Section 3, mobile-first, with `react-hook-form` + `zod`, inline errors, `data-testid` attributes.
8. **Docker compose** runs all 5 services (`nginx`, `frontend`, `backend`, `db`, `redis`) with healthchecks and log rotation. `docker compose up --build` boots everything; `docker compose exec backend ./server seed` creates the admin user.

**Acceptance Criteria**
- `curl http://localhost/api/v1/health` → `200 {"status":"ok"}`.
- Register a user via UI → cookie set → land on `/`.
- Hit `/cart` while logged out → redirect to `/login?redirect=/cart`.
- Hit `/admin` as a customer → redirect to `/`.
- Wait 16 minutes, click any authenticated action → axios silently refreshes the token and the action succeeds.
- `golangci-lint run ./...` is clean. `npx tsc --noEmit` is clean. `npm run lint` is clean.

**Anti-patterns to avoid**
- Storing the access token in a cookie (it lives in Zustand/localStorage; only the role-status cookie hits the browser).
- Validating JWTs in `middleware.ts` (it only reads the role cookie; real validation is the Go backend's job).
- Sending verification/reset emails synchronously — enqueue via Asynq once Phase 7 lands; for Phase 1, log the link to stdout if SMTP isn't configured yet.

---

### PHASE 2 — Catalog: Categories, Products, Search, Homepage

**Objective:** Customers can browse the catalog. Admin can CRUD products + media. Cache works.

**Inputs to read again:** `02`, `03` (full), `04 §§4.3 + 4.9 admin product/category routes`, `08`.

**Deliverables**
1. **Category CRUD** with nested-tree response. `GET /categories` cached 2h. Admin endpoints + image upload to `KesarVadi/categories/`.
2. **Product CRUD** with filters (`category`, `min_price`, `max_price`, `tags`, `sort`, `order`, `page`, `limit`), pagination, slug-based detail. Postgres GIN full-text index for search. Cache: single product 30m, list 15m, featured 1h, search 10m.
3. **Cache invalidation** per [08_REDIS_CACHING.md §8.6](./08_REDIS_CACHING.md): on product write, invalidate `product:{slug}`, `products:list:*`, `products:featured`, `homepage:data`, `category:{cat_slug}:*`.
4. **Cloudinary upload service** in Go with type/size guards from RULE 3. Endpoints: `POST /admin/products/:id/media` (image or video), `DELETE` (also removes from Cloudinary by `public_id`), `PUT .../primary` (images only). Generate `q_auto,f_auto,w_1200,c_limit` for images and `q_auto,f_auto,w_1280,c_limit` for video.
5. **Frontend pages**, all designed to Section 3 specs:
   - **Homepage** (`/`): hero (full-bleed, CTA "Shop Fresh"), 4-category grid (image + name + arrow on hover), 8 featured products grid, testimonials. SSR with `revalidate: 1800`.
   - **Product Listing** (`/products`): URL-driven filters (search params), sticky filter sidebar on `lg:`, off-canvas drawer on mobile, infinite skeleton on load.
   - **Product Detail** (`/products/[slug]`): gallery (thumbnail rail + main image, video support), name, price + strike MRP + discount %, rating, stock pill, quantity stepper, "Add to Cart" CTA, return policy badge (RULE 5), tabs for Description / Reviews. ISR `revalidate: 3600`. JSON-LD Product schema.
   - **Category** (`/categories/[slug]`): heading + child-category chips + product grid.
   - **Search** (`/search?q=`): same grid + result count + "no results" empty state with suggestions.
6. **Admin pages:** `/admin/products` (DataTable: search, sort, pagination, status badge), `/admin/products/new`, `/admin/products/[id]/edit` (image-grid with reorder + primary toggle, video upload), `/admin/categories` (tree).

**Acceptance Criteria**
- Open the homepage → all images via `next/image` from `res.cloudinary.com`. Lighthouse mobile Performance ≥ 85, Accessibility ≥ 95, SEO ≥ 95.
- `GET /api/v1/products?q=mango` returns FTS results in < 200 ms (cached < 30 ms).
- Update a product as admin → reload product page → change reflects after first request (cache invalidated).
- Try uploading a 6 MB image → rejected with 422; 5 MB image → accepted.
- Try uploading a 3-minute video → rejected; 90-second 30 MB video → accepted.
- Mobile (375px): filter drawer opens with focus trapped, Esc closes.

---

### PHASE 3 — Commerce: Cart, Checkout, Razorpay

**Objective:** Guest browses → adds to cart → registers/logs in → cart merges → checkout → Razorpay → order confirmed via webhook.

**Inputs to read again:** `00 §§RULE 4, 6, 7, 8`, `04 §§4.4, 4.5`, `07`, `08 §8.8`.

**Deliverables**
1. **Cart service:** auth users → DB; guests → Redis Hash `cart:guest:{session_id}` (UUID cookie, 7-day TTL). `MergeGuestCart` on login: add quantities, cap at `stock_quantity`, `DEL` guest key.
2. **Order service:**
   - Validate cart not empty, every product active, every quantity ≤ stock.
   - Compute `subtotal`, set `shipping_fee` per RULE 4, `tax_amount = 0`, `total_amount`.
   - Force `delivery_method=self_pickup` if any item is `is_shippable=false`; require `shipping_address_id` only when `delivery`. `billing_address_id` always required.
   - Snapshot `product_name`, `product_image`, `price`, `is_returnable` into `order_items`.
   - Generate order number atomically with `pg_advisory_xact_lock` per [03_DATABASE_DESIGN.md](./03_DATABASE_DESIGN.md).
3. **Razorpay integration** per [07_PAYMENT_INTEGRATION.md](./07_PAYMENT_INTEGRATION.md):
   - `POST /orders/create-payment` → creates Razorpay order, persists `payments` row `status=created`.
   - `POST /orders/verify-payment` → HMAC-SHA256 check, updates payment+order to confirmed (no stock touch).
   - `POST /webhooks/razorpay` → verify signature → idempotency SETNX → handle `payment.captured` / `order.paid` / `payment.failed` / `refund.processed` inside a single DB transaction with `SELECT … FOR UPDATE`. Atomic stock deduction. Cart cleared. Email **enqueued** (Asynq stub OK in this phase; full Phase 7 wires the worker).
4. **Cancel order:** `POST /orders/:id/cancel` per the new RULE 8 matrix; refunds via Razorpay if payment captured; restores stock atomically.
5. **Frontend pages:**
   - `/cart`: line items with quantity stepper, remove, summary card (subtotal, shipping placeholder, total), "Proceed to Checkout" CTA. Mobile: sticky bottom checkout bar.
   - `/checkout`: stepper UI — Address → Delivery method → Review → Pay. `AddressSelector` + inline `AddressForm`, `DeliveryMethodSelector` (radio cards with price), `OrderSummary`, `RazorpayButton`.
   - `/orders/success?order_id=`: confirmation hero, order number, ETA, "Track order" CTA.

**Acceptance Criteria**
- Add 3 items as guest → log in → cart shows 3 items merged with stored cart.
- Try checkout with one non-shippable item → only "Self Pickup" radio is enabled.
- Complete a test payment with `success@razorpay` → webhook fires → order goes `pending → confirmed`, stock decrements, cart empties, email job appears in Asynq queue (or stdout in this phase).
- Replay the webhook payload → idempotency guard returns 200 without double-deducting stock.
- Cancel a `confirmed` (delivery) order → status `cancelled`, refund initiated, stock restored.
- Try cancelling a `shipped` order → 409 Conflict.

---

### PHASE 4 — Account, Reviews, Returns

**Objective:** Logged-in users manage profile, addresses, wishlist, view orders, write reviews on delivered items, file return requests.

**Inputs to read again:** `00 §§RULE 5, 6, 10`, `04 §§4.6, 4.7, 4.8`.

**Deliverables**
1. **User profile** APIs and pages: `/account` (name, phone, avatar upload to `KesarVadi/avatars/`), `/account/addresses` (list + add + edit + soft-delete), `/account/wishlist`, `/account/settings` (change password).
2. **Order history & detail:** `/orders` (paginated list with status pills + reorder CTA on delivered), `/orders/[id]` (line items, totals, address, payment, "Cancel" button if eligible, "Request Return" button if delivered + within 7 days + has returnable items).
3. **Reviews:**
   - `POST /products/:id/reviews` (multipart: rating, title, comment, up to 5 images) — server enforces RULE 10 (delivered/picked_up + unique per `(user_id, product_id)`).
   - Owner can `PUT`/`DELETE`. On delete, also delete Cloudinary images by `public_id`.
   - Recompute `avg_rating` + `review_count` on approve/delete (enqueue Asynq job).
   - Frontend: review form on product detail (only shown if eligibility check passes), review list under product (only `is_approved=true`).
4. **Return requests** per [00 §RULE 6](./00_INDEX.md):
   - `POST /orders/:id/return-request` (multipart: `item_ids[]`, `reason`, `description`, up to 5 images, optional 50MB / 2-min video). Validate within 7-day window and selected items are `is_returnable=true`.
   - Customer success message: *"Our team will review your request and contact you if needed."*
   - `GET /orders/:id/return-request` to read status + admin notes.
   - Frontend: `ReturnRequestForm` (multi-step: select items → reason → description → upload proof → submit), `ReturnRequestStatus` panel inside the order detail page.

**Acceptance Criteria**
- Try to review a product you didn't order → 403.
- Try to file a return on an 8-days-after-delivery order → 400 "Return window expired".
- Upload 6 review images → server rejects (max 5).
- Approved review reflects on product page on next visit; `avg_rating` recalculated.

---

### PHASE 5 — Admin Dashboard

**Objective:** Admin runs the store: stats, product/category management (built in Phase 2), orders, customers, reviews, return-request approval.

**Inputs to read again:** `00 §§RULE 6, 8`, `04 §4.9`.

**Deliverables**
1. **Dashboard** (`/admin`): `StatsCard` grid (Today's Revenue, Today's Orders, Pending Orders, Low-Stock Products), `RevenueChart` (Recharts monthly bars), recent orders table, top products list. Data from `GET /admin/dashboard`.
2. **Order management:** `/admin/orders` (filters: status, date range, search by order number or customer), `/admin/orders/[id]` (read-only customer info, items, payment, status dropdown progressing through the RULE 8 flow). **No refund button anywhere in this view.**
3. **Customer management:** `/admin/customers` — search, paginate, activate/deactivate.
4. **Review moderation:** `/admin/reviews` — pending list with images, "Approve" / "Delete" actions.
5. **Return request management** — the *only* refund surface:
   - `/admin/return-requests` — filter by `pending|approved|rejected|refunded`.
   - `/admin/return-requests/[id]` — view proof gallery (images + video), reason, description, item list. Two CTAs: "Approve & Refund" (confirm modal → triggers Razorpay refund inside a DB transaction; rollback on Razorpay error and show admin a clear error toast) and "Reject" (require `admin_notes` text).

**Acceptance Criteria**
- A pending return on a `delivered` order: admin clicks Approve → Razorpay refund created → `payments.refund_status` set, `return_requests.status='refunded'`, `orders.status='refunded'`, customer sees refund ETA on the order page.
- Force a Razorpay error (use a deliberately bad test secret in dev) → admin sees error toast, return remains `approved` (NOT `refunded`), admin can retry.
- The order detail page has zero refund-related buttons.
- Admin layout: sidebar collapses on mobile; current section highlighted.

---

### PHASE 6 — Polish, SEO, Static Pages, Tests

**Objective:** Ship-quality. Empty states, loading states, error states, full test coverage on the money paths, SEO complete.

**Deliverables**
1. **Empty states** for: empty cart, empty wishlist, empty order history, no search results, no products in category. Friendly illustration (SVG, ≤ 5 KB) + heading + CTA back to shopping.
2. **Loading states**: route-level `loading.tsx` skeleton matching the page shape (not a spinner) for `/`, `/products`, `/products/[slug]`, `/orders`, `/admin/*`.
3. **Error boundaries**: `error.tsx` per route segment with friendly copy + "Try again" + "Go home" CTAs. Custom `not-found.tsx` (404) and `global-error.tsx` (500). Log errors to backend `/api/v1/client-errors` (optional).
4. **Static pages**: `/about`, `/contact` (with simple form posting to a backend `/api/v1/contact` endpoint that enqueues an email job), `/privacy`, `/terms`, `/shipping-policy`, `/return-policy`. Mobile-first, plain typography.
5. **SEO**: per-page Metadata, OpenGraph, Twitter cards, JSON-LD on product/breadcrumbs/organization. `app/sitemap.ts` and `app/robots.ts`.
6. **Favicon set**, app manifest (PWA-ready, optional install).
7. **Tests** per [12_TESTING_STRATEGY.md](./12_TESTING_STRATEGY.md):
   - Unit: `utils/{password, jwt, slug, order_number}` ≥ 90%.
   - Service: every service ≥ 80% with mocked repos.
   - Integration: auth flow, product CRUD + cache, order + payment verify, webhook idempotency, return-request approval.
   - Component: `ProductCard`, `CartItem`, `RazorpayButton`, `ReturnRequestForm`.
   - E2E (Playwright): the four critical flows (purchase, search, admin product create, return request). Every required `data-testid` from §12.8 in place.

**Acceptance Criteria**
- Lighthouse mobile on `/`, `/products`, `/products/[slug]`: Performance ≥ 85, Accessibility ≥ 95, SEO ≥ 95.
- `npm test -- --ci` passes. `go test ./... -race -cover` passes; coverage report shows the targets above.
- `npx playwright test` passes the 4 critical flows.
- Disable JS in Chrome → product pages still render server-side and look correct.

---

### PHASE 7 — Production Hardening: Observability, Jobs, CI/CD, Migrations

**Objective:** Make it run reliably forever. Logs, health, jobs, deploy pipeline.

**Inputs to read again:** [13_OBSERVABILITY_OPS_CICD.md](./13_OBSERVABILITY_OPS_CICD.md) end-to-end.

**Deliverables**
1. **Structured JSON logging** (zerolog) with `request_id`, `user_id`, `method`, `path`, `status`, `latency_ms`, `ip`. Sensitive-data scrub. `LOG_FORMAT=json` in prod, `text` in dev.
2. **Health endpoints:** `/health`, `/health/ready` (DB + Redis ping with 2s timeout), `/health/version` (build metadata via `-ldflags`).
3. **Asynq worker:** `cmd/worker/main.go` + Docker `worker` service + `asynqmon` UI behind Nginx basic-auth at `/admin/jobs`. Queues: `critical` (refunds), `default` (emails), `low` (analytics). Migrate every email send + rating recompute to Asynq jobs.
4. **Cron jobs** (Asynq scheduler): daily 09:00 IST low-stock alert email to admin.
5. **Webhook idempotency** must already be live from Phase 3 — verify.
6. **Refund DB transaction** with `SELECT … FOR UPDATE` — verify.
7. **Goose** is the only production migration tool. Every up has a matching down. App boot in prod NEVER calls `AutoMigrate`. `./server reconcile-payment --razorpay-pay-id pay_XXX` CLI for missed-webhook recovery.
8. **GitHub Actions:** `.github/workflows/ci.yml` (lint, unit, integration, build) and `deploy.yml` (SSH deploy → migrate → health-check gate). Use the templates in [13 §13.6](./13_OBSERVABILITY_OPS_CICD.md).
9. **Docker log rotation** (`json-file`, `max-size: 20m`, `max-file: 5`) on every service.
10. **Operations runbook** lives in [13 §13.7](./13_OBSERVABILITY_OPS_CICD.md) — verify every incident scenario is reproducible.

**Acceptance Criteria**
- `curl https://<prod>/api/v1/health/ready` → `200 {"status":"ready","db":"ok","redis":"ok"}`.
- Stop Postgres → `/health/ready` returns `503` within 3s.
- Replay a captured-payment webhook 5× → only one stock decrement; 4 idempotency hits in logs.
- Push to `main` → CI green → deploy workflow runs migrations → health gate → traffic switches → no downtime.
- Force a Razorpay refund failure → return request stays `approved`, error logged with full context, admin can retry.

---

## 5. UNIVERSAL VERIFICATION CHECKLIST (run after every phase)

Before declaring a phase done, every box must be checkable.

**Backend**
- [ ] `golangci-lint run ./...` clean.
- [ ] `go vet ./...` clean.
- [ ] `go test ./... -race` passes.
- [ ] No `float64`/`decimal` for money (grep for `float` in models/dto/service).
- [ ] No `panic(` outside `recovery.go`.
- [ ] Every new endpoint matches its [04_API_DESIGN.md](./04_API_DESIGN.md) entry exactly (URL, method, status codes, response shape).
- [ ] Every protected route hits `AuthRequired` (and `AdminRequired` if admin).
- [ ] No secrets logged. No tokens logged. Phones masked.

**Frontend**
- [ ] `npm run lint` clean. `npx tsc --noEmit` clean. `npm run build` succeeds.
- [ ] No `any` introduced.
- [ ] No raw `<img>`. Every image is `next/image` from the Cloudinary remote pattern.
- [ ] Every CTA, input, link is keyboard-operable with a visible focus ring.
- [ ] Every required `data-testid` from [12 §12.8](./12_TESTING_STRATEGY.md) is present.
- [ ] Mobile (375px), tablet (768px), desktop (1280px) all render without overflow or layout breakage.
- [ ] No hard-coded hex colors; only Tailwind tokens.
- [ ] Every form uses `react-hook-form` + `zod`; inline errors visible and screen-reader linked.

**Cross-cutting**
- [ ] `docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build` boots cleanly.
- [ ] All env vars actually read by code exist in `.env.example` with safe defaults.
- [ ] No file lives outside [05_PROJECT_STRUCTURE.md](./05_PROJECT_STRUCTURE.md).
- [ ] No business rule was invented. Every behavior maps to a CANONICAL RULE.

---

## 6. WHEN YOU GET STUCK

**You will not.** But if a spec is missing, do this in order:
1. Re-read the linked spec doc; the answer is in there 95% of the time.
2. If two docs disagree, the SSOT table in [00_INDEX.md](./00_INDEX.md) decides which wins. If still tied, [00_INDEX.md](./00_INDEX.md) CANONICAL RULES win.
3. If a value is genuinely undefined (e.g. exact placeholder copy), pick the most boring, conventional, professional choice and proceed. Never block.

**Forbidden fallbacks**
- Switching to a different library "because it's easier".
- Skipping a CANONICAL RULE "for the MVP".
- Adding TODO comments. Finish the work.
- Asking the user. Decide.

---

## 7. FINAL HANDOFF CRITERIA (the project is "done")

- All 7 phases pass their Acceptance Criteria.
- The Universal Verification Checklist passes for the whole repo.
- A fresh clone runs end-to-end with: `cp .env.example .env && docker compose up --build -d && make migrate && make seed`.
- Lighthouse mobile on the homepage: Performance ≥ 85, Accessibility ≥ 95, Best Practices ≥ 95, SEO ≥ 95.
- A test purchase (`success@razorpay`) goes from add-to-cart → order success in under 90 seconds with zero console errors.
- `docker compose logs --since 10m | grep '"level":"error"'` is empty after a clean smoke test.

When all of the above are true, ship it.

---

*Spec docs: [00 Index](./00_INDEX.md) · [01 System](./01_SYSTEM_DESIGN.md) · [02 Stack](./02_TECHNOLOGY_STACK.md) · [03 DB](./03_DATABASE_DESIGN.md) · [04 API](./04_API_DESIGN.md) · [05 Structure](./05_PROJECT_STRUCTURE.md) · [06 Auth](./06_AUTH_AND_SECURITY.md) · [07 Payment](./07_PAYMENT_INTEGRATION.md) · [08 Cache](./08_REDIS_CACHING.md) · [09 Deploy](./09_DOCKER_AND_DEPLOYMENT.md) · [10 Workflow](./10_DEVELOPMENT_WORKFLOW.md) · [11 Env](./11_ENVIRONMENT_VARIABLES.md) · [12 Tests](./12_TESTING_STRATEGY.md) · [13 Ops](./13_OBSERVABILITY_OPS_CICD.md)*
