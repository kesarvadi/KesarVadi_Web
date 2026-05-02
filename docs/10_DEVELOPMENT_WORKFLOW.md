# 10 — Feature Checklist

> Complete list of all features to implement for KesarVadi.
> Use this as the development task list — check off as you build.
> Ordered by implementation priority (dependencies first).
> **SSOT scope:** This doc is authoritative for the implementation checklist.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).

---

## Phase 1: Foundation

- [ ] Initialize Go module with all dependencies (go.mod)
- [ ] Set up folder structure (Clean Architecture: cmd, internal, migrations)
- [ ] PostgreSQL connection via GORM (internal/database/postgres.go)
- [ ] Redis connection via go-redis (internal/database/redis.go)
- [ ] Load all GORM models and run AutoMigrate
- [ ] Implement User registration with bcrypt password hashing and strict validation (see RULE 9 in 00_INDEX)
- [ ] Implement User login (JWT access + refresh token generation)
- [ ] Store refresh tokens in Redis with 7-day TTL
- [ ] Implement token refresh endpoint (rotate refresh token)
- [ ] Implement logout (delete refresh token from Redis)
- [ ] JWT validation Auth middleware
- [ ] Admin role check middleware
- [ ] Rate limiting middleware (Redis-backed, 100 req/min general, 5 req/min login)
- [ ] CORS middleware (allow FRONTEND_URL only)
- [ ] Standard API response helpers (Success, Error, Paginated)
- [ ] Set up Gin router with all route groups
- [ ] Set up Docker Compose with all 5 services
- [ ] Create Dockerfiles for backend (dev + prod)
- [ ] Configure Air for Go hot reload (.air.toml)
- [ ] Initialize Next.js 16.2.4 project (App Router, TypeScript)
- [ ] Configure Tailwind CSS 4.2.4 with brand colors, Inter font, and mobile-first responsive strategy
- [ ] Set up Axios instance with JWT interceptor and auto-refresh on 401
- [ ] Create Zustand authStore (user, tokens, login, logout)
- [ ] Create Zustand cartStore (items, total, itemCount, add, remove, update, clear)
- [ ] Create Zustand uiStore (mobile menu, cart drawer states)
- [ ] Configure next.config.ts (Cloudinary remote image pattern, output: standalone)
- [ ] Create Dockerfiles for frontend (dev + prod)
- [ ] Configure Nginx reverse proxy (routing rules, SSL, headers)
- [ ] Implement database seed (categories + admin user)
- [ ] Build Login page (/login)
- [ ] Build Register page (/register)
- [ ] Build Forgot Password page (/forgot-password)
- [ ] Build Reset Password page (/reset-password)
- [ ] Implement email verification flow (send link, verify token)
- [ ] Next.js middleware.ts for route protection (/cart, /checkout, /orders, /account, /admin)

---

## Phase 2: Product & Category System

- [ ] Category CRUD — repository (ListTree, GetBySlug, Create, Update)
- [ ] Category CRUD — service (BuildCategoryTree, GetBySlug, Create, Update)
- [ ] Category CRUD — handler (GET /categories, GET /categories/:slug)
- [ ] Admin category API (POST, PUT, DELETE /admin/categories)
- [ ] Cloudinary image upload service (upload_service.go — backend proxied)
- [ ] Admin category image upload (POST /admin/categories/:id/image)
- [ ] Product CRUD — repository (List with filters, GetBySlug, Search, Create, Update, SoftDelete)
- [ ] Product CRUD — service (with Redis caching: 30min single, 15min list, 1h featured)
- [ ] Product CRUD — handler (GET /products, GET /products/featured, GET /products/:slug)
- [ ] Product full-text search (PostgreSQL GIN index + to_tsvector)
- [ ] Redis cache invalidation on product update/create/delete
- [ ] Admin product API (POST, PUT, DELETE /admin/products)
- [ ] Admin product media upload (POST /admin/products/:id/media, multipart/form-data — see RULE 3 in 00_INDEX for limits)
- [ ] Admin product media delete (DELETE /admin/products/:id/media/:media_id — also removes from Cloudinary)
- [ ] Admin set primary media (PUT /admin/products/:id/media/:media_id/primary — images only)
- [ ] Build Navbar (logo, category dropdown, search bar, cart icon with count badge, user menu)
- [ ] Build Footer
- [ ] Build Homepage (hero banner, 4-category grid, featured products, testimonials section)
- [ ] Build Product Listing page (/products) — grid + filter sidebar (category, price, rating, tags)
- [ ] Build Product Detail page (/products/:slug) — image gallery, info, add-to-cart, reviews section
- [ ] Build Category page (/categories/:slug)
- [ ] Build Search Results page (/search?q=)
- [ ] Build ProductCard component (image, name, price, compare price, rating, add-to-cart)
- [ ] Build ProductGrid component (responsive grid layout)
- [ ] Build ProductGallery component (image carousel on detail page)
- [ ] Build ProductFilters component (sidebar filters with URL query params)
- [ ] Build Pagination component
- [ ] Build StarRating component

---

## Phase 3: Cart, Checkout & Payment

- [ ] Cart CRUD — repository (GetByUser, Add/Upsert, Update, Remove, Clear)
- [ ] Cart CRUD — service (with stock validation on add)
- [ ] Cart CRUD — handler (GET, POST, PUT, DELETE /cart)
- [ ] Guest cart (Redis Hash, session_id cookie)
- [ ] Guest cart merge on login (add quantities, cap at stock, delete guest key)
- [ ] Order creation service (validate stock, calculate totals, create order + items)
- [ ] Order CRUD handler (POST /orders, GET /orders, GET /orders/:id, POST /orders/:id/cancel)
- [ ] Razorpay order creation (POST /orders/create-payment)
- [ ] Razorpay payment verification (POST /orders/verify-payment)
- [ ] Razorpay webhook handler (POST /webhooks/razorpay — HMAC verify, update status, deduct stock, clear cart, send email)
- [ ] Stock deduction — atomic SQL (UPDATE products SET stock_quantity = stock_quantity - qty WHERE id=? AND stock_quantity >= qty)
- [ ] Delivery method support: `delivery` (flat ₹50 shipping) and `self_pickup` (₹0 shipping, no shipping address required)
- [ ] Non-shippable product check: if any cart item has `is_shippable=false`, force `delivery_method=self_pickup`
- [ ] Build DeliveryMethodSelector component (radio: "Delivery ₹50" / "Self Pickup — Free")
- [ ] Return policy: `is_returnable` flag on Product (fruits=false, fertilizers/seeds/plants=true)
- [ ] Snapshot `is_returnable` into OrderItem at order creation
- [ ] Show "Non-Returnable" badge on ProductCard and ProductDetail for non-returnable items
- [ ] Order confirmation email via SMTP (order items, total, delivery address, return policy per item)
- [ ] Return request flow — customer submit (POST /orders/:id/return-request, multipart: reason + description + proof images/videos — see RULE 6 in 00_INDEX)
- [ ] Return request — validate return window (7 days from delivery/pickup) and is_returnable flag on order_items
- [ ] Return request — store proof media in Cloudinary (KesarVadi/returns folder)
- [ ] Return request — show message: "Our team will review your request and contact you if needed."
- [ ] Admin return request approval (PUT /admin/return-requests/:id/approve — triggers Razorpay refund automatically)
- [ ] Admin return request rejection (PUT /admin/return-requests/:id/reject — with admin_notes reason)
- [ ] Build Cart page (/cart) — item list, quantities, summary, proceed to checkout button
- [ ] Build CartItem component
- [ ] Build CartSummary component (subtotal, shipping, total)
- [ ] Build CartIcon component (navbar badge with item count)
- [ ] Build Checkout page (/checkout) — address selector, order summary, pay button
- [ ] Build AddressForm component (with react-hook-form + zod validation)
- [ ] Build AddressSelector component (radio list of saved addresses)
- [ ] Build OrderSummary component (final itemized summary)
- [ ] Build RazorpayButton component (loads Checkout.js, opens modal, handles success/fail)
- [ ] Build Order Success page (/orders/success?order_id=)

---

## Phase 4: User Account & Reviews

- [ ] User profile API (GET /users/me, PUT /users/me, PUT /users/me/password)
- [ ] Address management API (GET, POST, PUT, DELETE /users/me/addresses)
- [ ] Wishlist API (GET, POST, DELETE /users/me/wishlist)
- [ ] Order history API (GET /orders with pagination)
- [ ] Review eligibility check (HasDeliveredOrder query: orders WHERE user_id=? AND status=delivered joined with order_items WHERE product_id=?)
- [ ] Review submission API (POST /products/:id/reviews — multipart: rating + title + comment + images[] — see RULE 10 in 00_INDEX)
- [ ] Review update/delete API (PUT, DELETE /reviews/:id — owner only)
- [ ] Review image upload API (POST /reviews/:id/images — add images to existing review)
- [ ] Average rating recalculation after review approve/delete
- [ ] Build Account section layout with sidebar (/account/*)
- [ ] Build Profile page (/account) — name, phone, avatar upload
- [ ] Build Address Management page (/account/addresses)
- [ ] Build Order History page (/orders)
- [ ] Build Order Detail page (/orders/:id) — items, status, payment info
- [ ] Build Wishlist page (/account/wishlist)
- [ ] Build Account Settings page (/account/settings) — change password
- [ ] Build ReviewList component (approved reviews with stars and customer-uploaded images)
- [ ] Build review submission form on product detail page (star rating + title + comment + upload images button)
- [ ] Build ReturnRequestForm component on order detail page (reason dropdown + description + upload proof images/video)
- [ ] Build ReturnRequestStatus component (shows request status and admin message)

---

## Phase 5: Admin Dashboard

- [ ] Dashboard stats API (GET /admin/dashboard — revenue, orders_today, pending count, low_stock, recent orders, top products)
- [ ] Admin order management API (GET /admin/orders, GET /admin/orders/:id, PUT /admin/orders/:id/status)
- [ ] Admin user management API (GET /admin/users, PUT /admin/users/:id/status)
- [ ] Admin review moderation API (GET /admin/reviews, PUT /admin/reviews/:id/approve, DELETE /admin/reviews/:id)
- [ ] Build Admin layout with sidebar navigation (/admin/*)
- [ ] Build Admin Dashboard page — stats cards, revenue chart, recent orders table, top products
- [ ] Build Admin Product Management page — searchable, sortable table with pagination
- [ ] Build Admin Product Form — create/edit with image upload (drag-drop or file picker, preview)
- [ ] Build Admin Order Management page — filterable by status, date range
- [ ] Build Admin Order Detail page — full order info + status dropdown (no direct refund button — refunds via return requests only)
- [ ] Build Admin Category Management page — tree view with create/edit/delete
- [ ] Build Admin Customer List page — search, activate/deactivate
- [ ] Build Admin Review Moderation page — pending reviews list with approve/delete (shows review images)
- [ ] Build Admin Return Request Management page — filterable table (pending/approved/rejected), detail view with proof media
- [ ] Build Admin Return Request Detail page — view customer proof (images + video), reason, description, approve/reject buttons with notes
- [ ] Build StatsCard component (revenue, orders, customers, products)
- [ ] Build DataTable component (reusable sortable/paginated table with search)
- [ ] Build OrderStatusBadge component (color-coded status pill)
- [ ] Build RevenueChart component (monthly bar chart using Recharts)

---

## Phase 6: Polish & Deployment

- [ ] Responsive design: all pages work on mobile (375px+), tablet (768px+), desktop (1024px+)
- [ ] Loading skeletons for product grid, product detail, order list
- [ ] Error boundary pages (404, 500)
- [ ] SEO: meta titles and descriptions on all public pages (product, category, homepage)
- [ ] Open Graph meta tags for social sharing
- [ ] Favicon and logo.svg
- [ ] Static pages: About, Contact, Privacy Policy, Terms & Conditions
- [ ] Password forgot/reset email flow (send link with UUID token, verify from Redis)
- [ ] Backend unit tests: JWT utils, password utils, slug utils
- [ ] Backend integration tests: auth API, product API, order API
- [ ] Frontend component tests: ProductCard, CartItem, RazorpayButton
- [ ] E2E tests: register → browse → add to cart → checkout → payment → order success
- [ ] Set up production VPS (install Docker, clone repo, configure .env)
- [ ] SSL certificate (Certbot + Let's Encrypt)
- [ ] Daily database backup cron job
- [ ] GitHub Actions CI (run tests on push to main)
- [ ] Production deployment and smoke test

---

## Phase 7: Observability, Jobs & Ops Hardening (see Doc 13)

- [ ] Structured JSON logging via zerolog with `request_id`, `user_id`, `latency_ms` (Doc 13 §13.1)
- [ ] Sensitive-data scrub: never log passwords, tokens, secrets, full phones
- [ ] Health endpoints: `/health` (live), `/health/ready` (deps), `/health/version` (build metadata)
- [ ] Build metadata injected via `-ldflags` (Version, Commit, BuildTime)
- [ ] Asynq job queue: separate `worker` container, queues `critical`/`default`/`low`
- [ ] Migrate order-confirmation, password-reset, email-verify, return-status emails to Asynq jobs
- [ ] Webhook idempotency via Redis `webhook:processed:{razorpay_payment_id}` SETNX 24h
- [ ] Refund processing inside DB transaction; rollback on Razorpay error
- [ ] Goose migrations: every up has matching down; `migrate up` runs before app boot in deploy
- [ ] CLI subcommand `./server reconcile-payment --razorpay-pay-id` for incident recovery
- [ ] GitHub Actions `ci.yml` (lint, unit, integration, build) on PR + main
- [ ] GitHub Actions `deploy.yml` (SSH deploy, migrate, health-check gate) on push to main
- [ ] Docker log driver pinned to `json-file` with `max-size=20m max-file=5`
- [ ] Optional: Prometheus `/metrics` endpoint with basic-auth (gated by `METRICS_ENABLED`)
- [ ] Asynqmon UI mounted behind Nginx at `/admin/jobs` with basic-auth

---

*Next: [11 — Environment Variables →](./11_ENVIRONMENT_VARIABLES.md)*
