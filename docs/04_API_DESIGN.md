# 04 — API Design (REST Endpoints)

> Base URL: `/api/v1`
> Content-Type: `application/json`
> Auth: `Authorization: Bearer <access_token>`
> **All monetary values in API responses are int64 in paise (1 Rupee = 100 paise). See [00_INDEX RULE 2](./00_INDEX.md#rule-2--monetary-values-critical--prevents-rounding-bugs).**
> **SSOT scope:** This doc is authoritative for API contracts (URLs, methods, request/response shapes).

---

## 4.1 API Conventions

| Convention | Value |
|------------|-------|
| Base Path | `/api/v1` |
| Content-Type | `application/json` |
| Auth Header | `Authorization: Bearer <access_token>` |
| Pagination | `?page=1&limit=20` |
| Sorting | `?sort=price&order=asc` |
| Filtering | `?category=fresh-fruits&min_price=100&max_price=500` |
| Search | `?q=mango` |
| Default Page Size | 20 items |
| Max Page Size | 100 items |

### Standard Response Format

```json
{
  "success": true,
  "message": "Products fetched successfully",
  "data": { },
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 150,
    "total_pages": 8
  }
}
```

### Standard Error Format

```json
{
  "success": false,
  "message": "Validation failed",
  "errors": [
    { "field": "email", "message": "Email is required" },
    { "field": "password", "message": "Password must be at least 8 characters" }
  ]
}
```

### HTTP Status Codes Used

| Code | Meaning |
|------|---------|
| 200 | OK |
| 201 | Created |
| 204 | No Content (DELETE success) |
| 400 | Bad Request |
| 401 | Unauthorized (missing/invalid/expired token) |
| 403 | Forbidden (valid token but wrong role) |
| 404 | Not Found |
| 409 | Conflict (duplicate email, etc.) |
| 422 | Validation Error |
| 429 | Rate Limited |
| 500 | Server Error |

---

## 4.2 Authentication Endpoints (Public)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/auth/register` | Register new customer |
| POST | `/auth/login` | Login with email + password |
| POST | `/auth/refresh` | Get new access token using refresh token |
| POST | `/auth/logout` | Logout (invalidate refresh token) 🔒 |
| POST | `/auth/forgot-password` | Send password reset email |
| POST | `/auth/reset-password` | Reset password with token from email |
| POST | `/auth/verify-email` | Verify email with token from email |

### POST /auth/register

```json
// Request
{
  "first_name": "Raj",
  "last_name": "Patel",
  "email": "raj@example.com",
  "phone": "9876543210",
  "password": "SecurePass@123"
}
// Password validation: min 8 chars, 1 uppercase, 1 lowercase, 1 digit, 1 special char. See 00_INDEX RULE 9.

// Response 201
{
  "success": true,
  "message": "Registration successful. Please verify your email.",
  "data": {
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "raj@example.com",
      "first_name": "Raj",
      "last_name": "Patel",
      "role": "customer",
      "is_verified": false
    },
    "access_token": "eyJhbGciOiJIUzI1NiIs...",
    "refresh_token": "eyJhbGciOiJIUzI1NiIs...",
    "expires_in": 900
  }
}
```

### POST /auth/login

```json
// Request
{
  "email": "raj@example.com",
  "password": "SecurePass@123"
}

// Response 200
{
  "success": true,
  "message": "Login successful",
  "data": {
    "user": {
      "id": "550e8400-...",
      "email": "raj@example.com",
      "first_name": "Raj",
      "role": "customer",
      "is_verified": true
    },
    "access_token": "eyJ...",
    "refresh_token": "eyJ...",
    "expires_in": 900
  }
}
```

### POST /auth/refresh

```json
// Request
{ "refresh_token": "eyJ..." }

// Response 200
{
  "success": true,
  "data": {
    "access_token": "eyJ...(new)...",
    "refresh_token": "eyJ...(new, old one is now invalid)...",
    "expires_in": 900
  }
}
```

### POST /auth/forgot-password

```json
// Request
{ "email": "raj@example.com" }

// Response 200 (always 200 even if email does not exist — prevents user enumeration)
{ "success": true, "message": "If the email exists, a reset link has been sent." }
```
Server behavior: generate UUID v4 token → store in Redis `pwd_reset:{token}` → user_id, TTL 1h → send email with link `{FRONTEND_URL}/reset-password?token={token}`.

### POST /auth/reset-password

```json
// Request
{ "token": "<uuid-from-email>", "new_password": "NewSecure@123" }

// Response 200
{ "success": true, "message": "Password reset successful. Please log in." }

// Error 400
{ "success": false, "message": "Invalid or expired reset token" }
```
Server: validate token from Redis → hash new password (bcrypt 12) → update users.password_hash → DELETE Redis token → invalidate ALL refresh tokens for that user (`SCAN refresh:* WHERE value=user_id`).

### POST /auth/verify-email

```json
// Request
{ "token": "<uuid-from-email>" }

// Response 200
{ "success": true, "message": "Email verified successfully" }

// Error 400
{ "success": false, "message": "Invalid or expired verification token" }
```
Server: validate Redis `email_verify:{token}` → set users.is_verified=true → DELETE Redis token.

---

## 4.3 Product Endpoints (Public — No Auth Required)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/products` | List products (filters, pagination, search) |
| GET | `/products/featured` | Get featured products (for homepage) |
| GET | `/products/:slug` | Get single product by slug |
| GET | `/products/:id/reviews` | Get approved reviews for product |
| GET | `/categories` | Get all categories as a tree |
| GET | `/categories/:slug` | Get category with its products |
| GET | `/search` | Full-text product search |

### GET /products

```
GET /api/v1/products?page=1&limit=20&category=fresh-fruits&sort=price&order=asc&min_price=50&max_price=500&tags=organic
```

```json
// Response 200
{
  "success": true,
  "data": [
    {
      "id": "550e8400-...",
      "name": "Alphonso Mango (Hapus)",
      "slug": "alphonso-mango-hapus",
      "short_desc": "Premium Ratnagiri Alphonso Mangoes, naturally ripened",
      "price": 59900,
      "compare_price": 79900,
      "unit": "kg",
      "stock_quantity": 150,
      "is_featured": true,
      "is_returnable": false,
      "avg_rating": 4.7,
      "review_count": 23,
      "primary_image": "https://res.cloudinary.com/KesarVadi/image/upload/q_auto,f_auto,w_600/v1/KesarVadi/products/alphonso-mango.webp",
      "category": { "name": "Seasonal Fruits", "slug": "seasonal-fruits" },
      "tags": ["organic", "seasonal", "bestseller"]
    }
  ],
  "meta": { "page": 1, "limit": 20, "total": 45, "total_pages": 3 }
}
```

### GET /products/:slug (Full Detail)

```json
// Response 200
{
  "success": true,
  "data": {
    "id": "550e8400-...",
    "name": "Alphonso Mango (Hapus)",
    "slug": "alphonso-mango-hapus",
    "description": "Long HTML-safe description...",
    "short_desc": "Premium Ratnagiri...",
    "price": 59900,
    "compare_price": 79900,
    "unit": "kg",
    "weight": 1000,
    "stock_quantity": 150,
    "sku": "KV-MANGO-ALPH-001",
    "is_featured": true,
    "is_returnable": false,
    "avg_rating": 4.7,
    "review_count": 23,
    "attributes": { "variety": "Alphonso", "origin": "Ratnagiri", "organic": true },
    "tags": ["organic", "seasonal", "bestseller"],
    "media": [
      {
        "id": "...",
        "media_url": "https://res.cloudinary.com/KesarVadi/image/upload/.../alphonso-mango-1.webp",
        "media_type": "image",
        "alt_text": "Alphonso Mango front view",
        "is_primary": true,
        "sort_order": 0
      },
      {
        "id": "...",
        "media_url": "https://res.cloudinary.com/KesarVadi/video/upload/.../alphonso-mango-video.mp4",
        "media_type": "video",
        "alt_text": "Alphonso Mango unboxing",
        "is_primary": false,
        "sort_order": 1
      }
    ],
    "category": { "id": "...", "name": "Seasonal Fruits", "slug": "seasonal-fruits" }
  }
}
```

### GET /categories (Tree Structure)

```json
// Response 200
{
  "success": true,
  "data": [
    {
      "id": "...",
      "name": "Fresh Fruits",
      "slug": "fresh-fruits",
      "image_url": "https://res.cloudinary.com/KesarVadi/image/upload/.../fresh-fruits.webp",
      "sort_order": 1,
      "children": [
        { "id": "...", "name": "Seasonal Fruits", "slug": "seasonal-fruits", "sort_order": 1, "children": [] },
        { "id": "...", "name": "Exotic Fruits", "slug": "exotic-fruits", "sort_order": 2, "children": [] }
      ]
    }
  ]
}
```

---

## 4.4 Cart Endpoints (🔒 Authenticated Users)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/cart` | Get user's cart with product details |
| POST | `/cart` | Add item to cart |
| PUT | `/cart/:id` | Update cart item quantity |
| DELETE | `/cart/:id` | Remove item from cart |
| DELETE | `/cart` | Clear entire cart |

### POST /cart

```json
// Request
{ "product_id": "550e8400-...", "quantity": 2 }

// Response 201
{
  "success": true,
  "message": "Item added to cart",
  "data": {
    "cart_items": [
      {
        "id": "...",
        "product": {
          "id": "...",
          "name": "Alphonso Mango",
          "price": 59900,
          "stock_quantity": 150,
          "unit": "kg",
          "primary_image": "https://res.cloudinary.com/..."
        },
        "quantity": 2,
        "item_total": 119800
      }
    ],
    "cart_total": 119800,
    "item_count": 1
  }
}
```

---

## 4.5 Order Endpoints (🔒 Authenticated Users)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/orders` | Create order from cart items |
| GET | `/orders` | List user's orders (paginated) |
| GET | `/orders/:id` | Get full order details |
| POST | `/orders/:id/cancel` | Cancel order (only if status=pending) |
| POST | `/orders/create-payment` | Create Razorpay payment order |
| POST | `/orders/verify-payment` | Verify Razorpay payment signature |

### POST /orders

```json
// Request
{
  "shipping_address_id": "550e8400-...",
  "billing_address_id": "550e8400-...",
  "delivery_method": "delivery",
  "notes": "Please deliver before 5 PM"
}
// delivery_method: "delivery" (default) | "self_pickup"
// When delivery_method=self_pickup: shipping_address_id is optional (ignored)
// When delivery_method=delivery: shipping_address_id is REQUIRED
// If cart contains any product with is_shippable=false, only self_pickup is allowed

// Response 201
{
  "success": true,
  "data": {
    "order": {
      "id": "...",
      "order_number": "KV-20260429-0001",
      "status": "pending",
      "delivery_method": "delivery",
      "subtotal": 119800,
      "shipping_fee": 5000,
      "tax_amount": 0,
      "total_amount": 124800,
      "items": [
        {
          "product_name": "Alphonso Mango",
          "product_image": "https://res.cloudinary.com/...",
          "price": 59900,
          "quantity": 2,
          "total": 119800
        }
      ],
      "shipping_address": { "full_name": "Raj Patel", "address_line1": "...", "city": "Mumbai", "pincode": "400001" }
    }
  }
}
```

### POST /orders/create-payment

```json
// Request
{ "order_id": "550e8400-..." }

// Response 200
{
  "success": true,
  "data": {
    "razorpay_order_id": "order_EKm05EcEFw3lqp",
    "razorpay_key_id": "rzp_live_xxx",
    "amount": 124800,
    "currency": "INR",
    "order_id": "550e8400-..."
  }
}
```

### POST /orders/verify-payment

```json
// Request
{
  "order_id": "550e8400-...",
  "razorpay_order_id": "order_EKm05EcEFw3lqp",
  "razorpay_payment_id": "pay_EKm05EcEFw3lqp",
  "razorpay_signature": "abc123..."
}

// Response 200
{
  "success": true,
  "message": "Payment verified successfully",
  "data": {
    "order": { "id": "...", "order_number": "KV-20260429-0001", "status": "confirmed" }
  }
}
```

### POST /orders/:id/cancel

Cancels an order. Allowed when:
- `delivery_method = self_pickup` AND `status ∈ {pending, confirmed, processing, ready_for_pickup}`
- `delivery_method = delivery` AND `status ∈ {pending, confirmed, processing}` (NOT after `shipped`)

If the payment was already captured, cancellation creates a full refund via Razorpay (this is the ONLY non-return-request refund path — used exclusively for pre-fulfillment cancellations) and sets `status = cancelled`. Stock is restored atomically: `UPDATE products SET stock_quantity = stock_quantity + qty WHERE id = ?` for each order item.

```json
// Request: empty body

// Response 200
{
  "success": true,
  "message": "Order cancelled. Refund (if any) will appear in 5-7 business days.",
  "data": { "order": { "id": "...", "status": "cancelled" } }
}

// Error 409 — cannot cancel
{ "success": false, "message": "Order cannot be cancelled at this stage" }
```

---

## 4.6 User Profile Endpoints (🔒 Authenticated)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users/me` | Get current user profile |
| PUT | `/users/me` | Update profile (name, phone, avatar) |
| PUT | `/users/me/password` | Change password |
| GET | `/users/me/addresses` | List user addresses |
| POST | `/users/me/addresses` | Add new address |
| PUT | `/users/me/addresses/:id` | Update address |
| DELETE | `/users/me/addresses/:id` | Delete address |
| GET | `/users/me/wishlist` | Get wishlist |
| POST | `/users/me/wishlist` | Add product to wishlist |
| DELETE | `/users/me/wishlist/:product_id` | Remove from wishlist |

---

## 4.7 Review Endpoints

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/products/:id/reviews` | 🔒 | Submit review with optional images (multipart/form-data, requires delivered order) |
| POST | `/reviews/:id/images` | 🔒 | Upload images to existing review (max 5 images, 5MB each) |
| PUT | `/reviews/:id` | 🔒 | Update own review text/rating |
| DELETE | `/reviews/:id` | 🔒 | Delete own review (also deletes images from Cloudinary) |

### POST /products/:id/reviews

```json
// Request (multipart/form-data)
// Fields:
//   rating: 5 (required)
//   title: "Excellent quality!" (optional)
//   comment: "Best mangoes I've ever ordered." (optional)
//   images: file[] (optional, max 5 files, jpeg/png/webp, 5MB each)

// Response 201
{
  "success": true,
  "message": "Review submitted. It will appear after admin approval.",
  "data": {
    "id": "...",
    "rating": 5,
    "title": "Excellent quality!",
    "is_approved": false,
    "images": [
      { "id": "...", "image_url": "https://res.cloudinary.com/KesarVadi/..." }
    ]
  }
}
```

---

## 4.8 Return Request Endpoints (🔒 Authenticated)

> **For the full return request flow, see [00_INDEX RULE 6](./00_INDEX.md#rule-6--return-request-flow-uniform--no-direct-admin-refund).**

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/orders/:id/return-request` | Submit return request with proof (multipart/form-data) |
| GET | `/orders/:id/return-request` | View return request status and admin response |

### POST /orders/:id/return-request

```json
// Request (multipart/form-data)
// Fields:
//   item_ids: ["order_item_uuid_1", "order_item_uuid_2"] (required, only is_returnable=true items)
//   reason: "damaged" (required: damaged | wrong_item | quality_issue | not_as_described | other)
//   description: "The mangoes arrived damaged and bruised" (required)
//   images: file[] (required, max 5 files, jpeg/png/webp, 5MB each — see RULE 3 in 00_INDEX)
//   video: file (optional, max 1, mp4/mov/webm, 50MB — see RULE 3 in 00_INDEX)

// Response 201
{
  "success": true,
  "message": "Your return request has been submitted. Our team will review it and contact you if needed.",
  "data": {
    "id": "...",
    "status": "pending",
    "reason": "damaged",
    "items": [...],
    "media": [...]
  }
}

// Error 400 — item not returnable
{ "success": false, "message": "Selected items are not eligible for return" }

// Error 400 — return window expired
{ "success": false, "message": "Return window (7 days) has expired for this order" }
```

---

## 4.9 Admin Endpoints (🔒🔑 Admin Role Required)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/admin/dashboard` | Stats: revenue, orders, customers, low stock |
| GET | `/admin/products` | List all products (including inactive) |
| POST | `/admin/products` | Create product |
| PUT | `/admin/products/:id` | Update product |
| DELETE | `/admin/products/:id` | Soft-delete product |
| POST | `/admin/products/:id/media` | Upload product image or video (multipart/form-data, images: 5MB, videos: 50MB) |
| DELETE | `/admin/products/:id/media/:media_id` | Delete product media (also removes from Cloudinary) |
| PUT | `/admin/products/:id/media/:media_id/primary` | Set image as primary (only images can be primary) |
| GET | `/admin/orders` | List all orders (with filters: status, date) |
| GET | `/admin/orders/:id` | Get full order detail |
| PUT | `/admin/orders/:id/status` | Update order status |
| GET | `/admin/return-requests` | List all return requests (filterable by status: pending, approved, rejected) |
| GET | `/admin/return-requests/:id` | View return request detail with proof media |
| PUT | `/admin/return-requests/:id/approve` | Approve return request (triggers Razorpay refund for selected items) |
| PUT | `/admin/return-requests/:id/reject` | Reject return request with admin_notes reason |
| GET | `/admin/users` | List all users |
| PUT | `/admin/users/:id/status` | Activate/deactivate user |
| GET | `/admin/categories` | List all categories |
| POST | `/admin/categories` | Create category |
| PUT | `/admin/categories/:id` | Update category |
| DELETE | `/admin/categories/:id` | Delete category (only if no products) |
| POST | `/admin/categories/:id/image` | Upload category banner image |
| GET | `/admin/reviews` | List reviews pending approval |
| PUT | `/admin/reviews/:id/approve` | Approve review |
| DELETE | `/admin/reviews/:id` | Delete review |

### GET /admin/dashboard

```json
// Response 200
{
  "success": true,
  "data": {
    "total_revenue": 24567000,
    "orders_today": 8,
    "total_orders": 342,
    "total_customers": 189,
    "total_products": 67,
    "pending_orders": 12,
    "low_stock_products": 5,
    "recent_orders": [
      { "id": "...", "order_number": "KV-20260429-0008", "customer": "Raj Patel", "total": 119900, "status": "pending" }
    ],
    "top_products": [
      { "name": "Alphonso Mango", "units_sold": 234, "revenue": 14016600 }
    ]
  }
}
```

### POST /admin/products/:id/media (multipart/form-data)

```
Content-Type: multipart/form-data
Body: file=<file>
  Images: jpeg/png/webp, max 5MB
  Videos: mp4/mov/webm, max 50MB, max 2 min duration

Response 201:
{
  "success": true,
  "data": {
    "id": "...",
    "media_url": "https://res.cloudinary.com/KesarVadi/image/upload/q_auto,f_auto,w_1200/v1/KesarVadi/products/alphonso-mango-3.webp",
    "media_type": "image",
    "is_primary": false,
    "sort_order": 2
  }
}
```

---

## 4.10 Webhook Endpoint

| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/webhooks/razorpay` | Razorpay HMAC Signature | Razorpay payment events |

> Razorpay signs the webhook payload with HMAC-SHA256. Always verify the `X-Razorpay-Signature` header before processing.

---

## 4.11 Gin Router Setup (Go Code)

```go
func SetupRoutes(r *gin.Engine, h *handlers.Handler, mw *middleware.Middleware) {
    api := r.Group("/api/v1")

    // Health check
    api.GET("/health", func(c *gin.Context) {
        c.JSON(200, gin.H{"status": "ok"})
    })

    // Public: Auth
    auth := api.Group("/auth")
    {
        auth.POST("/register", h.Auth.Register)
        auth.POST("/login", RateLimitMiddleware(rdb, 5, time.Minute), h.Auth.Login)
        auth.POST("/refresh", h.Auth.RefreshToken)
        auth.POST("/forgot-password", h.Auth.ForgotPassword)
        auth.POST("/reset-password", h.Auth.ResetPassword)
        auth.POST("/verify-email", h.Auth.VerifyEmail)
    }

    // Public: Products & Categories
    products := api.Group("/products")
    {
        products.GET("", h.Product.List)
        products.GET("/featured", h.Product.Featured)
        products.GET("/:slug", h.Product.GetBySlug)
        products.GET("/:id/reviews", h.Review.ListByProduct)
    }
    api.GET("/categories", h.Category.List)
    api.GET("/categories/:slug", h.Category.GetBySlug)
    api.GET("/search", h.Product.Search)

    // Razorpay Webhook (no JWT, but signature-verified)
    api.POST("/webhooks/razorpay", h.Webhook.Razorpay)

    // Protected: require valid JWT
    protected := api.Group("")
    protected.Use(mw.AuthRequired())
    {
        protected.POST("/auth/logout", h.Auth.Logout)

        // Cart
        cart := protected.Group("/cart")
        {
            cart.GET("", h.Cart.Get)
            cart.POST("", h.Cart.Add)
            cart.PUT("/:id", h.Cart.Update)
            cart.DELETE("/:id", h.Cart.Remove)
            cart.DELETE("", h.Cart.Clear)
        }

        // Orders & Payments
        orders := protected.Group("/orders")
        {
            orders.POST("", h.Order.Create)
            orders.GET("", h.Order.List)
            orders.GET("/:id", h.Order.GetByID)
            orders.POST("/:id/cancel", h.Order.Cancel)
            orders.POST("/create-payment", h.Payment.CreateOrder)
            orders.POST("/verify-payment", h.Payment.Verify)
            // Return requests (customer)
            orders.POST("/:id/return-request", h.ReturnRequest.Create)
            orders.GET("/:id/return-request", h.ReturnRequest.GetByOrder)
        }

        // User profile
        users := protected.Group("/users/me")
        {
            users.GET("", h.User.GetProfile)
            users.PUT("", h.User.UpdateProfile)
            users.PUT("/password", h.User.ChangePassword)
            users.GET("/addresses", h.Address.List)
            users.POST("/addresses", h.Address.Create)
            users.PUT("/addresses/:id", h.Address.Update)
            users.DELETE("/addresses/:id", h.Address.Delete)
            users.GET("/wishlist", h.Wishlist.List)
            users.POST("/wishlist", h.Wishlist.Add)
            users.DELETE("/wishlist/:product_id", h.Wishlist.Remove)
        }

        // Reviews (with image upload support)
        protected.POST("/products/:id/reviews", h.Review.Create)   // multipart: rating + title + comment + images[]
        protected.POST("/reviews/:id/images", h.Review.UploadImages) // add images to existing review
        protected.PUT("/reviews/:id", h.Review.Update)
        protected.DELETE("/reviews/:id", h.Review.Delete)
    }

    // Admin: require JWT + role=admin
    admin := api.Group("/admin")
    admin.Use(mw.AuthRequired(), mw.AdminRequired())
    {
        admin.GET("/dashboard", h.Admin.Dashboard)

        adminProducts := admin.Group("/products")
        {
            adminProducts.GET("", h.Admin.ListProducts)
            adminProducts.POST("", h.Admin.CreateProduct)
            adminProducts.PUT("/:id", h.Admin.UpdateProduct)
            adminProducts.DELETE("/:id", h.Admin.DeleteProduct)
            adminProducts.POST("/:id/media", h.Admin.UploadProductMedia)          // images (5MB) or videos (50MB)
            adminProducts.DELETE("/:id/media/:media_id", h.Admin.DeleteProductMedia)
            adminProducts.PUT("/:id/media/:media_id/primary", h.Admin.SetPrimaryMedia) // only images can be primary
        }

        adminOrders := admin.Group("/orders")
        {
            adminOrders.GET("", h.Admin.ListOrders)
            adminOrders.GET("/:id", h.Admin.GetOrder)
            adminOrders.PUT("/:id/status", h.Admin.UpdateOrderStatus)
        }

        // Return requests (admin review & approval)
        adminReturns := admin.Group("/return-requests")
        {
            adminReturns.GET("", h.Admin.ListReturnRequests)           // ?status=pending|approved|rejected
            adminReturns.GET("/:id", h.Admin.GetReturnRequest)         // detail with proof media
            adminReturns.PUT("/:id/approve", h.Admin.ApproveReturnRequest) // triggers Razorpay refund
            adminReturns.PUT("/:id/reject", h.Admin.RejectReturnRequest)   // with admin_notes reason
        }

        admin.GET("/users", h.Admin.ListUsers)
        admin.PUT("/users/:id/status", h.Admin.UpdateUserStatus)

        adminCategories := admin.Group("/categories")
        {
            adminCategories.GET("", h.Admin.ListCategories)
            adminCategories.POST("", h.Admin.CreateCategory)
            adminCategories.PUT("/:id", h.Admin.UpdateCategory)
            adminCategories.DELETE("/:id", h.Admin.DeleteCategory)
            adminCategories.POST("/:id/image", h.Admin.UploadCategoryImage)
        }

        adminReviews := admin.Group("/reviews")
        {
            adminReviews.GET("", h.Admin.ListPendingReviews)
            adminReviews.PUT("/:id/approve", h.Admin.ApproveReview)
            adminReviews.DELETE("/:id", h.Admin.DeleteReview)
        }
    }
}
```

---

*Next: [05 — Project Structure →](./05_PROJECT_STRUCTURE.md)*
