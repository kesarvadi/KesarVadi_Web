# 05 — Project Structure

> Backend: Go (Gin) — Clean Architecture (Handler → Service → Repository → Database)
> Frontend: Next.js 16.2.4 — App Router with TypeScript, Tailwind CSS 4.2.4 (Mobile-first responsive)
> **SSOT scope:** This doc is authoritative for file/folder paths and component responsibility.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).

---

## 5.1 Monorepo Root

```
KesarVadi/
├── docker-compose.yml           # Production orchestration (all 5 services)
├── docker-compose.dev.yml       # Dev overrides (hot reload, expose DB/Redis ports)
├── .env.example                 # Template — copy to .env and fill values
├── .env                         # Actual secrets (gitignored)
├── .gitignore
├── README.md
├── Makefile                     # Common commands: dev, prod, test, migrate, seed, backup
│
├── backend/                     # Go (Gin) API Server
├── frontend/                    # Next.js 16.2.4 Application
├── nginx/                       # Nginx Reverse Proxy Configuration
└── migrations/                  # Goose SQL migration files (for production)
```

---

## 5.2 Backend (Go) — Clean Architecture

```
backend/
├── Dockerfile                   # Multi-stage production build (scratch or alpine)
├── Dockerfile.dev               # Dev: uses Air for hot reload
├── go.mod
├── go.sum
├── .air.toml                    # Air hot-reload config
│
├── cmd/
│   └── server/
│       └── main.go              # Entry point: load config → connect DB & Redis → setup routes → start server
│
├── internal/
│   │
│   ├── config/
│   │   └── config.go            # Reads all ENV vars → returns typed Config struct
│   │
│   ├── models/                  # GORM models — one file per table
│   │   ├── user.go
│   │   ├── product.go
│   │   ├── category.go
│   │   ├── order.go
│   │   ├── order_item.go
│   │   ├── payment.go
│   │   ├── cart.go
│   │   ├── address.go
│   │   ├── review.go
│   │   ├── review_image.go
│   │   ├── wishlist.go
│   │   ├── product_media.go
│   │   ├── return_request.go
│   │   ├── return_request_item.go
│   │   └── return_request_media.go
│   │
│   ├── repository/              # Database queries via GORM — one file per model
│   │   ├── user_repo.go         # FindByID, FindByEmail, Create, Update
│   │   ├── product_repo.go      # List (with filters), GetBySlug, Search, Create, Update, Delete
│   │   ├── category_repo.go     # ListTree, GetBySlug, Create, Update
│   │   ├── order_repo.go        # Create, GetByID, ListByUser, ListAll, UpdateStatus
│   │   ├── payment_repo.go      # Create, GetByOrderID, GetByRazorpayOrderID, Update
│   │   ├── cart_repo.go         # GetByUser, Add, Update, Remove, Clear
│   │   ├── address_repo.go      # CRUD for a user's addresses
│   │   ├── review_repo.go       # Create, ListByProduct (approved), HasDeliveredOrder
│   │   ├── wishlist_repo.go     # Add, Remove, ListByUser
│   │   └── return_request_repo.go # Create, GetByOrderID, ListAll (admin), UpdateStatus
│   │
│   ├── service/                 # Business logic — one file per domain
│   │   ├── auth_service.go      # Register, Login, JWT generation, token refresh, password reset, email verify
│   │   ├── product_service.go   # List with caching, Search (PostgreSQL FTS), Featured
│   │   ├── order_service.go     # Create order (validate stock, calc totals), Cancel
│   │   ├── payment_service.go   # Razorpay order create, signature verify, refund, stock deduction
│   │   ├── cart_service.go      # Add, Update, Remove, Clear, MergeGuestCart
│   │   ├── user_service.go      # GetProfile, UpdateProfile, ChangePassword
│   │   ├── review_service.go    # Create (check delivered order), Update, Delete, RecalcRating
│   │   ├── category_service.go  # BuildCategoryTree, GetBySlug
│   │   ├── upload_service.go    # Upload image/video to Cloudinary, Delete from Cloudinary
│   │   ├── email_service.go     # SendOrderConfirmation, SendPasswordReset, SendEmailVerify
│   │   ├── admin_service.go     # Dashboard stats, order status update, user management
│   │   └── return_request_service.go # Create return request, Admin approve/reject, trigger refund
│   │
│   ├── handler/                 # Gin handlers — parse request → call service → return JSON
│   │   ├── auth_handler.go
│   │   ├── product_handler.go
│   │   ├── order_handler.go
│   │   ├── payment_handler.go
│   │   ├── cart_handler.go
│   │   ├── user_handler.go
│   │   ├── address_handler.go
│   │   ├── review_handler.go
│   │   ├── category_handler.go
│   │   ├── wishlist_handler.go
│   │   ├── admin_handler.go
│   │   ├── webhook_handler.go   # Razorpay webhook processing
│   │   ├── return_request_handler.go # Customer submit + admin review return requests
│   │   └── handler.go           # Aggregator: Handler struct with all sub-handlers
│   │
│   ├── middleware/
│   │   ├── auth.go              # JWT validation → set user_id, role in Gin context
│   │   ├── admin.go             # Check role=admin from Gin context
│   │   ├── cors.go              # CORS — allow FRONTEND_URL only
│   │   ├── ratelimit.go         # Redis-backed per-IP rate limiter
│   │   ├── logger.go            # zerolog request logging
│   │   └── recovery.go          # Panic recovery → 500 response
│   │
│   ├── dto/                     # Request/Response structs (Data Transfer Objects)
│   │   ├── auth_dto.go          # RegisterRequest, LoginRequest, TokenResponse
│   │   ├── product_dto.go       # ProductResponse, ProductListFilter, CreateProductRequest
│   │   ├── order_dto.go         # CreateOrderRequest, OrderResponse
│   │   ├── cart_dto.go          # AddToCartRequest, CartResponse
│   │   ├── payment_dto.go       # CreatePaymentRequest, VerifyPaymentRequest, PaymentOrderResponse
│   │   ├── user_dto.go          # UpdateProfileRequest, UserResponse
│   │   ├── review_dto.go        # CreateReviewRequest, ReviewResponse
│   │   ├── admin_dto.go         # DashboardResponse, UpdateOrderStatusRequest
│   │   ├── return_request_dto.go # CreateReturnRequestRequest, ReturnRequestResponse, AdminApproveRequest
│   │   └── common_dto.go        # APIResponse, PaginationMeta, ErrorResponse
│   │
│   ├── utils/
│   │   ├── jwt.go               # GenerateAccessToken, GenerateRefreshToken, ValidateToken
│   │   ├── password.go          # HashPassword (bcrypt cost=12), CheckPassword
│   │   ├── response.go          # Success(), Error(), Paginated() helper functions
│   │   ├── validator.go         # Custom validation rules
│   │   ├── slug.go              # GenerateSlug from product/category name
│   │   ├── order_number.go      # GenerateOrderNumber — format KV-YYYYMMDD-XXXX
│   │   └── razorpay.go          # VerifyWebhookSignature, VerifyPaymentSignature
│   │
│   └── database/
│       ├── postgres.go          # Connect to PostgreSQL via GORM, set connection pool
│       ├── redis.go             # Connect to Redis via go-redis
│       ├── migrate.go           # AutoMigrate all models (dev) or run Goose (prod)
│       └── seed.go              # Seed categories and admin user (run once)
│
├── migrations/                  # Goose SQL files for production (see Doc 03)
│   ├── 001_create_users.sql
│   └── ... (see 03_DATABASE_DESIGN.md)
│
└── tests/
    ├── unit/
    │   ├── utils/               # JWT, password, slug, order_number tests
    │   └── service/             # Service layer tests with mocked repositories
    ├── integration/             # API endpoint tests with real test database
    └── testutils/
        ├── db.go                # Setup/teardown test PostgreSQL database
        ├── fixtures.go          # Test data factories (CreateTestUser, CreateTestProduct)
        └── helpers.go           # HTTP test helpers
```

### Backend Architecture Flow

```
HTTP Request
    │
    ▼ [Middleware chain]
Recovery → Logger → CORS → RateLimiter → Auth (if needed) → Admin (if needed)
    │
    ▼ [Handler]
Parse request body → bind to DTO struct → validate with go-playground/validator
    │
    ▼ [Service]
Business logic: validate rules, orchestrate repositories, manage cache
    │
    ▼ [Repository]
GORM database queries (PostgreSQL or Redis)
    │
    ▼ [Response]
utils.Success(c, data) or utils.Error(c, code, message)
```

---

## 5.3 Frontend (Next.js 16.2.4) — App Router

```
frontend/
├── Dockerfile                   # Multi-stage production build (output: standalone)
├── Dockerfile.dev               # Dev with hot reload
├── package.json
├── package-lock.json
├── next.config.ts               # Cloudinary remote image pattern, output: standalone
├── tsconfig.json
├── postcss.config.js            # Required for Tailwind CSS
├── tailwind.config.ts           # Tailwind config with brand colors and Inter font
│
├── public/
│   ├── favicon.ico
│   ├── logo.svg                 # KesarVadi logo (green leaf + text)
│   └── images/
│       └── hero-bg.jpg          # Hero section background
│
└── src/
    │
    ├── app/                     # Next.js App Router — all pages
    │   ├── layout.tsx           # Root layout: Inter font, Toaster, Zustand Provider, Navbar, Footer
    │   ├── page.tsx             # Homepage (SSR): hero, category grid, featured products, testimonials
    │   ├── loading.tsx          # Root loading skeleton
    │   ├── error.tsx            # Root error boundary
    │   ├── not-found.tsx        # Custom 404 page
    │   │
    │   ├── (auth)/              # Auth pages (no main layout)
    │   │   ├── login/page.tsx
    │   │   ├── register/page.tsx
    │   │   ├── forgot-password/page.tsx
    │   │   └── reset-password/page.tsx
    │   │
    │   ├── products/
    │   │   ├── page.tsx         # Product listing with filter sidebar (SSR with search params)
    │   │   └── [slug]/page.tsx  # Product detail (ISR, revalidate: 3600)
    │   │
    │   ├── categories/
    │   │   └── [slug]/page.tsx  # Category page with product grid (SSR)
    │   │
    │   ├── search/page.tsx      # Search results page (SSR with ?q= param)
    │   │
    │   ├── cart/page.tsx        # Shopping cart (CSR — requires auth)
    │   │
    │   ├── checkout/page.tsx    # Checkout: address selection + order summary + Razorpay (CSR)
    │   │
    │   ├── orders/
    │   │   ├── page.tsx         # Order history list (CSR)
    │   │   ├── [id]/page.tsx    # Order detail (CSR)
    │   │   └── success/page.tsx # Order success/confirmation (CSR)
    │   │
    │   ├── account/
    │   │   ├── layout.tsx       # Account sidebar layout
    │   │   ├── page.tsx         # Profile page
    │   │   ├── addresses/page.tsx
    │   │   ├── wishlist/page.tsx
    │   │   └── settings/page.tsx  # Change password
    │   │
    │   ├── admin/               # Admin panel (CSR, role=admin check in middleware.ts)
    │   │   ├── layout.tsx       # Admin sidebar layout
    │   │   ├── page.tsx         # Dashboard: stats cards + recent orders + top products
    │   │   ├── products/
    │   │   │   ├── page.tsx     # Product management table
    │   │   │   ├── new/page.tsx # Create product form
    │   │   │   └── [id]/edit/page.tsx  # Edit product form
    │   │   ├── orders/
    │   │   │   ├── page.tsx     # Order management table
    │   │   │   └── [id]/page.tsx       # Order detail + status update
    │   │   ├── categories/page.tsx
    │   │   ├── customers/page.tsx
    │   │   ├── reviews/page.tsx
    │   │   └── return-requests/
    │   │       ├── page.tsx     # Return request management table (filterable: pending/approved/rejected)
    │   │       └── [id]/page.tsx       # Return request detail with proof media + approve/reject
    │   │
    │   └── (static)/
    │       ├── about/page.tsx
    │       ├── contact/page.tsx
    │       ├── privacy/page.tsx
    │       └── terms/page.tsx
    │
    ├── components/
    │   ├── ui/                  # Base UI components (no business logic)
    │   │   ├── Button.tsx       # Variants: primary, secondary, outline, danger
    │   │   ├── Input.tsx        # With label, error message
    │   │   ├── Select.tsx
    │   │   ├── Modal.tsx
    │   │   ├── Badge.tsx        # Status badges: In Stock (green), Out of Stock (red), etc.
    │   │   ├── Card.tsx
    │   │   ├── Skeleton.tsx     # Loading skeleton shapes
    │   │   ├── Spinner.tsx
    │   │   ├── Pagination.tsx
    │   │   └── StarRating.tsx
    │   │
    │   ├── layout/
    │   │   ├── Navbar.tsx       # Logo + category nav + search bar + cart icon + user menu
    │   │   ├── Footer.tsx
    │   │   ├── Sidebar.tsx      # Filter sidebar (product listing) + Account/Admin sidebars
    │   │   └── MobileMenu.tsx   # Mobile drawer navigation
    │   │
    │   ├── product/
    │   │   ├── ProductCard.tsx  # Image, name, price, compare price, rating, add-to-cart, ReturnPolicyBadge
    │   │   ├── ProductGrid.tsx  # Responsive grid layout for ProductCard list
    │   │   ├── ProductGallery.tsx  # Image/video carousel on product detail page (supports both images and videos)
    │   │   ├── ProductInfo.tsx  # Price, unit, stock status, quantity selector, add-to-cart, return policy notice
    │   │   ├── ProductFilters.tsx  # Category, price range, rating, tags filter panel
    │   │   ├── ReturnPolicyBadge.tsx # Shows "Non-Returnable" (red) or "7-Day Returns" (green) based on is_returnable
    │   │   └── ReviewList.tsx   # Approved reviews with star ratings and customer-uploaded images
    │   │
    │   ├── cart/
    │   │   ├── CartItem.tsx     # Product image, name, price, quantity controls, remove button
    │   │   ├── CartSummary.tsx  # Subtotal, shipping, total + proceed button
    │   │   └── CartIcon.tsx     # Navbar cart icon with item count badge
    │   │
    │   ├── checkout/
    │   │   ├── AddressForm.tsx  # Full address input form with validation
    │   │   ├── AddressSelector.tsx  # Radio select from saved addresses
    │   │   ├── OrderSummary.tsx     # Final itemized order summary
    │   │   ├── DeliveryMethodSelector.tsx # Radio: "Delivery (₹50)" or "Self Pickup (Free)" — see RULE 4 in 00_INDEX
    │   │   └── RazorpayButton.tsx   # Payment button — loads Checkout.js, opens modal
    │   │
    │   ├── home/
    │   │   ├── HeroBanner.tsx       # Full-width hero with headline + CTA button
    │   │   ├── CategoryGrid.tsx     # 4-category visual showcase grid
    │   │   ├── FeaturedProducts.tsx # Horizontal scroll or grid of featured products
    │   │   └── Testimonials.tsx     # Customer testimonials section
    │   │
    │   ├── review/
    │   │   ├── ReviewForm.tsx       # Write review — see RULE 10 in 00_INDEX for constraints
    │   │   └── ReviewImageUpload.tsx # Image picker for review — see RULE 3 in 00_INDEX for limits
    │   │
    │   ├── returns/
    │   │   ├── ReturnRequestForm.tsx # Return request form — see RULE 6 in 00_INDEX for flow
    │   │   └── ReturnRequestStatus.tsx # Shows return request status and admin response
    │   │
    │   └── admin/
    │       ├── StatsCard.tsx        # Revenue, order count, customer count stat card
    │       ├── DataTable.tsx        # Reusable sortable/paginated table
    │       ├── ProductForm.tsx      # Create/edit product form with image/video upload
    │       ├── OrderStatusBadge.tsx # Color-coded order status pill
    │       ├── ReturnRequestDetail.tsx # View return proof media, approve/reject with notes
    │       └── RevenueChart.tsx     # Monthly revenue bar chart (using Recharts)
    │
    ├── lib/
    │   ├── api.ts               # Axios instance with base URL + JWT interceptor + auto-refresh on 401
    │   ├── auth.ts              # getUser(), isAdmin(), isAuthenticated() helpers
    │   ├── utils.ts             # formatPrice(amount), formatDate(date), truncateText(str, n)
    │   └── constants.ts         # API_URL, CLOUDINARY_BASE_URL, ORDER_STATUSES enum
    │
    ├── hooks/
    │   ├── useAuth.ts           # Returns { user, isAuthenticated, isAdmin, login, logout }
    │   ├── useCart.ts           # Returns { cartItems, addItem, removeItem, updateQty, clearCart }
    │   ├── useProducts.ts       # SWR/fetch wrapper for product list with filters
    │   └── useDebounce.ts       # Debounce hook for search input
    │
    ├── store/                   # Zustand client-side state (persisted in localStorage)
    │   ├── authStore.ts         # { user, accessToken, refreshToken, isAuthenticated, login, logout }
    │   ├── cartStore.ts         # { items, total, itemCount, addItem, removeItem, updateQty, clearCart }
    │   └── uiStore.ts          # { isMobileMenuOpen, isCartOpen, toggleMobileMenu, toggleCart }
    │
    ├── types/                   # TypeScript interfaces matching backend DTOs
    │   ├── product.ts           # Product, Category, ProductMedia, ProductFilters
    │   ├── order.ts             # Order, OrderItem, Payment, OrderStatus, ReturnRequest
    │   ├── user.ts              # User, Address, UserRole
    │   ├── cart.ts              # CartItem, CartResponse
    │   └── api.ts               # APIResponse<T>, PaginationMeta, ErrorResponse
    │
    ├── middleware.ts            # Next.js route middleware: redirect unauthenticated users from /cart, /checkout, /orders, /account, /admin
    │
    └── styles/
        └── globals.css          # Tailwind CSS base imports + custom font (Inter from Google Fonts)
```

## 5.4 Nginx Configuration Files

```
nginx/
├── nginx.conf                   # Global nginx config (worker_processes, events)
└── conf.d/
    └── default.conf             # Server block (routing rules — see Doc 09)
```

---

## 5.5 File Responsibility Summary

| Layer | Backend (Go) | Frontend (Next.js) |
|-------|-------------|-------------------|
| Entry Point | `cmd/server/main.go` | `src/app/layout.tsx` |
| Configuration | `internal/config/config.go` | `next.config.ts` + `.env.local` |
| Data Models | `internal/models/*.go` | `src/types/*.ts` |
| Data Access | `internal/repository/*.go` | `src/lib/api.ts` (Axios) |
| Business Logic | `internal/service/*.go` | `src/hooks/*.ts` |
| HTTP Layer | `internal/handler/*.go` | `src/app/**/page.tsx` |
| Middleware | `internal/middleware/*.go` | `src/middleware.ts` |
| Client State | Redis (sessions/cache) | `src/store/*.ts` (Zustand) |
| DTOs | `internal/dto/*.go` | `src/types/*.ts` |
| Utilities | `internal/utils/*.go` | `src/lib/utils.ts` |

---

*Next: [06 — Authentication & Security →](./06_AUTH_AND_SECURITY.md)*
