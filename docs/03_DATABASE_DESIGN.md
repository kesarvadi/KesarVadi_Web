# 03 — Database Design (PostgreSQL 18.3)

> ORM: GORM | Migration: GORM AutoMigrate (dev) + Goose SQL files (prod)
> All IDs are UUID v4. All timestamps are UTC.
> **All monetary values stored as int64 in paise (1 Rupee = 100 paise). See [00_INDEX RULE 2](./00_INDEX.md#rule-2--monetary-values-critical--prevents-rounding-bugs).**
> **SSOT scope:** This doc is authoritative for GORM model definitions, DB schema, indexes, and seed data.

---

## 3.1 Tables Overview

| Table | Description |
|-------|-------------|
| `users` | Customers and admin users |
| `addresses` | Shipping/billing addresses per user |
| `categories` | Product categories (self-referencing tree, max 2 levels) |
| `products` | All products (fruits, plants, seeds, fertilizers) |
| `product_media` | Cloudinary image/video URLs per product |
| `carts` | Authenticated user cart items |
| `orders` | Customer orders |
| `order_items` | Line items per order (price snapshot) |
| `payments` | Razorpay payment records |
| `reviews` | Product reviews (requires delivered order) |
| `review_images` | Customer-uploaded images per review |
| `wishlists` | User product wishlist |
| `return_requests` | Customer-initiated return requests (requires admin approval) |
| `return_request_items` | Order items included in a return request |
| `return_request_media` | Proof images/videos uploaded with return request |

---

## 3.2 GORM Models

### users

```go
type User struct {
    ID           uuid.UUID      `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    Email        string         `gorm:"uniqueIndex;not null;size:255"`
    Phone        *string        `gorm:"size:15"` // nullable; uniqueness enforced via partial index (see 3.3)
    PasswordHash string         `gorm:"not null"`
    FirstName    string         `gorm:"not null;size:100"`
    LastName     string         `gorm:"not null;size:100"`
    Role         string         `gorm:"type:varchar(20);default:'customer';not null"` // customer | admin
    AvatarURL    string         `gorm:"size:500"` // Cloudinary URL
    IsActive     bool           `gorm:"default:true"`
    IsVerified   bool           `gorm:"default:false"` // email verification
    CreatedAt    time.Time
    UpdatedAt    time.Time
    DeletedAt    gorm.DeletedAt `gorm:"index"`

    // Relationships
    Addresses []Address  `gorm:"foreignKey:UserID"`
    Orders    []Order    `gorm:"foreignKey:UserID"`
    Reviews   []Review   `gorm:"foreignKey:UserID"`
    Wishlists []Wishlist `gorm:"foreignKey:UserID"`
    CartItems []Cart     `gorm:"foreignKey:UserID"`
}
```

> **Password requirements (enforced in service layer):** min 8 chars, at least 1 uppercase, 1 lowercase, 1 digit, 1 special character. See [00_INDEX RULE 9](./00_INDEX.md#rule-9--auth--roles).

### addresses

```go
type Address struct {
    ID           uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    UserID       uuid.UUID `gorm:"type:uuid;not null;index"`
    FullName     string    `gorm:"not null;size:200"`
    Phone        string    `gorm:"not null;size:15"`
    AddressLine1 string    `gorm:"not null;size:500"`
    AddressLine2 string    `gorm:"size:500"`
    City         string    `gorm:"not null;size:100"`
    State        string    `gorm:"not null;size:100"`
    Pincode      string    `gorm:"not null;size:10;index"`
    Landmark     string    `gorm:"size:200"`
    IsDefault    bool      `gorm:"default:false"`
    AddressType  string    `gorm:"type:varchar(20);default:'home'"` // home | office | other
    CreatedAt    time.Time
    UpdatedAt    time.Time
    DeletedAt    gorm.DeletedAt `gorm:"index"` // soft delete — keeps address rows referenced by past orders
}
```

> **Why soft-delete:** `orders.shipping_address_id` and `orders.billing_address_id` reference `addresses(id)`. If a user deletes an address used on a past order, the FK must remain valid. Use GORM `DeletedAt` so deleted addresses disappear from the user's address list but remain readable for historical orders.

### categories

```go
// Max 2 levels: top-level categories and their children
// ParentID = nil means top-level category
type Category struct {
    ID          uuid.UUID  `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    Name        string     `gorm:"not null;size:100"`
    Slug        string     `gorm:"uniqueIndex;not null;size:100"`
    Description string     `gorm:"type:text"`
    ImageURL    string     `gorm:"size:500"` // Cloudinary URL
    ParentID    *uuid.UUID `gorm:"type:uuid;index"` // nil = top-level
    SortOrder   int        `gorm:"default:0"`
    IsActive    bool       `gorm:"default:true"`
    CreatedAt   time.Time
    UpdatedAt   time.Time

    // Relationships
    Parent   *Category  `gorm:"foreignKey:ParentID"`
    Children []Category `gorm:"foreignKey:ParentID"`
    Products []Product  `gorm:"foreignKey:CategoryID"`
}
```

### products

```go
// MONETARY FIELDS: All prices stored as int64 in PAISE (₹599.00 = 59900).
// See 00_INDEX RULE 2 for rationale. Frontend converts: (price / 100).toFixed(2).
type Product struct {
    ID             uuid.UUID      `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    CategoryID     uuid.UUID      `gorm:"type:uuid;not null;index"`
    Name           string         `gorm:"not null;size:255"`
    Slug           string         `gorm:"uniqueIndex;not null;size:255"`
    Description    string         `gorm:"type:text"`
    ShortDesc      string         `gorm:"size:500"`
    Price          int64          `gorm:"type:bigint;not null;check:price > 0"`           // in paise (₹599.00 = 59900)
    ComparePrice   int64          `gorm:"type:bigint;default:0"`                          // MRP in paise (shown as strikethrough)
    CostPrice      int64          `gorm:"type:bigint;default:0"`                          // internal cost in paise (admin only)
    SKU            string         `gorm:"uniqueIndex;not null;size:50"`
    StockQuantity  int            `gorm:"not null;default:0;check:stock_quantity >= 0"`
    LowStockThresh int            `gorm:"default:10"` // admin alert threshold
    Weight         float64        `gorm:"type:decimal(8,2)"`           // in grams (NOT money — float OK here)
    Unit           string         `gorm:"type:varchar(20);default:'kg'"` // kg | g | piece | packet | plant
    Attributes     datatypes.JSON `gorm:"type:jsonb"` // {"variety":"Kashmir","organic":true,"shelf_life":"7 days"}
    Tags           pq.StringArray `gorm:"type:text[]"` // ["organic","seasonal","bestseller"]
    IsActive       bool           `gorm:"default:true;index"`
    IsFeatured     bool           `gorm:"default:false;index"`
    IsShippable    bool           `gorm:"default:true"`          // false = self-pickup only (e.g. large plants)
    IsReturnable   bool           `gorm:"default:true"`          // false = non-returnable (perishable). See 00_INDEX RULE 5
    AvgRating      float64        `gorm:"type:decimal(3,2);default:0"` // NOT money — float OK for rating
    ReviewCount    int            `gorm:"default:0"`
    CreatedAt      time.Time
    UpdatedAt      time.Time
    DeletedAt      gorm.DeletedAt `gorm:"index"` // soft delete

    // Relationships
    Category Category       `gorm:"foreignKey:CategoryID"`
    Media    []ProductMedia  `gorm:"foreignKey:ProductID"`
    Reviews  []Review        `gorm:"foreignKey:ProductID"`
}
```

### product_media

```go
// Supports both images and videos for products.
// For accepted types and size limits, see 00_INDEX RULE 3.
type ProductMedia struct {
    ID        uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    ProductID uuid.UUID `gorm:"type:uuid;not null;index"`
    MediaURL  string    `gorm:"not null;size:500"` // Full Cloudinary secure_url
    PublicID  string    `gorm:"size:200"`          // Cloudinary public_id (for deletion)
    MediaType string    `gorm:"type:varchar(10);not null;default:'image'"` // image | video
    AltText   string    `gorm:"size:200"`
    SortOrder int       `gorm:"default:0"`
    IsPrimary bool      `gorm:"default:false"` // One primary image per product (only images can be primary)
    CreatedAt time.Time
}
```

### carts

```go
// Only for authenticated users. Guest carts are in Redis (see Doc 08).
// Unique constraint: (user_id, product_id)
type Cart struct {
    ID        uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    UserID    uuid.UUID `gorm:"type:uuid;not null;index"`
    ProductID uuid.UUID `gorm:"type:uuid;not null"`
    Quantity  int       `gorm:"not null;default:1;check:quantity > 0"`
    CreatedAt time.Time
    UpdatedAt time.Time
}
```

### orders

```go
// MONETARY FIELDS: All amounts stored as int64 in PAISE. See 00_INDEX RULE 2.
// Status flow: See 00_INDEX RULE 8.
type Order struct {
    ID             uuid.UUID  `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    UserID         uuid.UUID  `gorm:"type:uuid;not null;index"`
    OrderNumber    string     `gorm:"uniqueIndex;not null;size:20"` // Format: KV-YYYYMMDD-XXXX
    Status         string     `gorm:"type:varchar(30);default:'pending';not null;index"`
    Subtotal       int64      `gorm:"type:bigint;not null"`          // in paise
    ShippingFee    int64      `gorm:"type:bigint;default:0"`         // in paise (5000 = ₹50, 0 = self_pickup)
    TaxAmount      int64      `gorm:"type:bigint;default:0"`         // in paise (0 for MVP)
    TotalAmount    int64      `gorm:"type:bigint;not null"`          // in paise
    DeliveryMethod string     `gorm:"type:varchar(20);default:'delivery';not null"` // delivery | self_pickup
    ShippingAddrID *uuid.UUID `gorm:"type:uuid"`       // NULL when delivery_method=self_pickup
    BillingAddrID  uuid.UUID  `gorm:"type:uuid;not null"`
    Notes          string     `gorm:"type:text"`
    CreatedAt      time.Time
    UpdatedAt      time.Time

    // Relationships
    User         User        `gorm:"foreignKey:UserID"`
    OrderItems    []OrderItem    `gorm:"foreignKey:OrderID"`
    Payment       Payment        `gorm:"foreignKey:OrderID"`
    ReturnRequest *ReturnRequest `gorm:"foreignKey:OrderID"` // nil if no return requested
    ShippingAddr  *Address       `gorm:"foreignKey:ShippingAddrID"` // nil when self_pickup
    BillingAddr  Address     `gorm:"foreignKey:BillingAddrID"`
}
```

**Order Number Format:** `KV-YYYYMMDD-XXXX` where XXXX is zero-padded sequential per day (UTC), resets at midnight.
Example: `KV-20260429-0001`, `KV-20260429-0002`, ...

**Atomic generation (race-safe):** use a Postgres advisory lock keyed on the date integer to serialize sequence assignment within a transaction:

```go
// internal/utils/order_number.go
func GenerateOrderNumber(tx *gorm.DB) (string, error) {
    today := time.Now().UTC().Format("20060102") // YYYYMMDD
    dateInt, _ := strconv.ParseInt(today, 10, 64)

    // Acquire transaction-scoped advisory lock keyed on date.
    // Released automatically at COMMIT/ROLLBACK.
    if err := tx.Exec("SELECT pg_advisory_xact_lock(?)", dateInt).Error; err != nil {
        return "", err
    }

    var maxSeq int64
    tx.Raw(`
        SELECT COALESCE(MAX(CAST(SUBSTRING(order_number FROM 13) AS INT)), 0)
        FROM orders
        WHERE order_number LIKE ?`, "KV-"+today+"-%").Scan(&maxSeq)

    return fmt.Sprintf("KV-%s-%04d", today, maxSeq+1), nil
}
```
This must be called inside the same DB transaction that INSERTs the order row.

### order_items

```go
// MONETARY FIELDS: All amounts stored as int64 in PAISE. See 00_INDEX RULE 2.
// Prices and product name are SNAPSHOTS taken at order time.
// Product data must never change for existing order items.
type OrderItem struct {
    ID           uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    OrderID      uuid.UUID `gorm:"type:uuid;not null;index"`
    ProductID    uuid.UUID `gorm:"type:uuid;not null"`
    ProductName  string    `gorm:"not null;size:255"` // snapshot
    ProductImage string    `gorm:"size:500"`           // Cloudinary URL snapshot
    Price        int64     `gorm:"type:bigint;not null"` // unit price snapshot in paise
    Quantity     int       `gorm:"not null;check:quantity > 0"`
    Total        int64     `gorm:"type:bigint;not null"` // Price * Quantity in paise
    IsReturnable bool      `gorm:"default:true"`                // snapshot of product.is_returnable at order time
    CreatedAt    time.Time
}
```

### payments

```go
// MONETARY FIELDS: All amounts stored as int64 in PAISE. See 00_INDEX RULE 2.
// Status: created → authorized → captured → failed | refunded
type Payment struct {
    ID                uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    OrderID           uuid.UUID `gorm:"type:uuid;uniqueIndex;not null"` // one payment per order
    RazorpayOrderID   string    `gorm:"uniqueIndex;size:100"`
    RazorpayPayID     string    `gorm:"uniqueIndex;size:100"`
    RazorpaySignature string    `gorm:"size:500"`
    Amount            int64     `gorm:"type:bigint;not null"` // in paise
    Currency          string    `gorm:"type:varchar(10);default:'INR'"`
    Status            string    `gorm:"type:varchar(30);default:'created'"`
    Method            string    `gorm:"type:varchar(30)"` // card | upi | netbanking | wallet
    RefundID          string    `gorm:"size:100"`
    RefundAmount      int64     `gorm:"type:bigint;default:0"` // in paise
    RefundStatus      string    `gorm:"type:varchar(30)"`  // partial | full
    CreatedAt         time.Time
    UpdatedAt         time.Time

    Order Order `gorm:"foreignKey:OrderID"`
}
```

### reviews

```go
// Only users with a DELIVERED or PICKED_UP order containing this product can review it.
// One review per user per product (unique index on user_id + product_id).
// See 00_INDEX RULE 10 for full review rules.
type Review struct {
    ID         uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    UserID     uuid.UUID `gorm:"type:uuid;not null;index"`
    ProductID  uuid.UUID `gorm:"type:uuid;not null;index"`
    Rating     int       `gorm:"not null;check:rating >= 1 AND rating <= 5"`
    Title      string    `gorm:"size:200"`
    Comment    string    `gorm:"type:text"`
    IsApproved bool      `gorm:"default:false"` // admin must approve before showing
    CreatedAt  time.Time
    UpdatedAt  time.Time
    // Unique index: (user_id, product_id) — one review per user per product

    // Relationships
    Images []ReviewImage `gorm:"foreignKey:ReviewID"`
}
```

### review_images

```go
// Customer-uploaded images for product reviews.
// Max 5 images per review, 5MB each. Images only (no video). See 00_INDEX RULE 3.
// Upload flow: Customer → Go Backend → Cloudinary (folder: KesarVadi/reviews/)
type ReviewImage struct {
    ID        uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    ReviewID  uuid.UUID `gorm:"type:uuid;not null;index"`
    ImageURL  string    `gorm:"not null;size:500"` // Full Cloudinary secure_url
    PublicID  string    `gorm:"size:200"`          // Cloudinary public_id (for deletion)
    SortOrder int       `gorm:"default:0"`
    CreatedAt time.Time
}
```

### wishlists

```go
// Unique constraint: (user_id, product_id)
type Wishlist struct {
    ID        uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    UserID    uuid.UUID `gorm:"type:uuid;not null;index"`
    ProductID uuid.UUID `gorm:"type:uuid;not null"`
    CreatedAt time.Time
}
```

### return_requests

```go
// Customer-initiated return request. See 00_INDEX RULE 5 and RULE 6 for full flow.
// Status flow: pending → approved → refunded | pending → rejected
type ReturnRequest struct {
    ID          uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    OrderID     uuid.UUID `gorm:"type:uuid;not null;index"`
    UserID      uuid.UUID `gorm:"type:uuid;not null;index"`
    Status      string    `gorm:"type:varchar(20);default:'pending';not null"` // pending | approved | rejected | refunded
    Reason      string    `gorm:"type:varchar(50);not null"` // damaged | wrong_item | quality_issue | not_as_described | other
    Description string    `gorm:"type:text;not null"` // customer's explanation
    AdminNotes  string    `gorm:"type:text"` // admin's response/notes (visible to customer)
    CreatedAt   time.Time
    UpdatedAt   time.Time

    // Relationships
    Order  Order                `gorm:"foreignKey:OrderID"`
    User   User                 `gorm:"foreignKey:UserID"`
    Items  []ReturnRequestItem  `gorm:"foreignKey:ReturnRequestID"`
    Media  []ReturnRequestMedia `gorm:"foreignKey:ReturnRequestID"`
}
```

### return_request_items

```go
// Which order items are being returned.
// Only is_returnable=true order items can be selected for return.
type ReturnRequestItem struct {
    ID              uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    ReturnRequestID uuid.UUID `gorm:"type:uuid;not null;index"`
    OrderItemID     uuid.UUID `gorm:"type:uuid;not null"`
    CreatedAt       time.Time

    OrderItem OrderItem `gorm:"foreignKey:OrderItemID"`
}
```

### return_request_media

```go
// Proof images and videos uploaded by customer with the return request.
// For limits, see 00_INDEX RULE 3.
// Upload flow: Customer → Go Backend → Cloudinary (folder: KesarVadi/returns/)
type ReturnRequestMedia struct {
    ID              uuid.UUID `gorm:"type:uuid;default:gen_random_uuid();primaryKey"`
    ReturnRequestID uuid.UUID `gorm:"type:uuid;not null;index"`
    MediaURL        string    `gorm:"not null;size:500"` // Full Cloudinary secure_url
    PublicID        string    `gorm:"size:200"`          // Cloudinary public_id (for deletion)
    MediaType       string    `gorm:"type:varchar(10);not null"` // image | video
    SortOrder       int       `gorm:"default:0"`
    CreatedAt       time.Time
}
```

---

## 3.3 Database Indexes

```sql
-- Partial unique index for users.phone (allows multiple NULLs, enforces uniqueness on actual values)
CREATE UNIQUE INDEX idx_users_phone_unique ON users(phone) WHERE phone IS NOT NULL AND deleted_at IS NULL;

-- Product performance indexes
CREATE INDEX idx_products_category_active ON products(category_id) WHERE is_active = true;
CREATE INDEX idx_products_featured ON products(is_featured) WHERE is_active = true;
CREATE INDEX idx_products_price ON products(price) WHERE is_active = true;
CREATE INDEX idx_products_created ON products(created_at DESC);

-- Order indexes
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
CREATE INDEX idx_orders_created ON orders(created_at DESC);
CREATE INDEX idx_orders_number ON orders(order_number);

-- Payment indexes
CREATE INDEX idx_payments_razorpay_order ON payments(razorpay_order_id);
CREATE INDEX idx_payments_order ON payments(order_id);

-- Review indexes
CREATE INDEX idx_reviews_product_approved ON reviews(product_id) WHERE is_approved = true;
CREATE UNIQUE INDEX idx_reviews_user_product ON reviews(user_id, product_id);

-- Cart index
CREATE UNIQUE INDEX idx_cart_user_product ON carts(user_id, product_id);

-- Wishlist index
CREATE UNIQUE INDEX idx_wishlist_user_product ON wishlists(user_id, product_id);

-- Return request indexes
CREATE INDEX idx_return_requests_order ON return_requests(order_id);
CREATE INDEX idx_return_requests_user ON return_requests(user_id);
CREATE INDEX idx_return_requests_status ON return_requests(status);
CREATE INDEX idx_return_requests_created ON return_requests(created_at DESC);

-- Full-Text Search (GIN) for product search
CREATE INDEX idx_products_fts ON products USING GIN(
    to_tsvector('english',
        name || ' ' || COALESCE(description, '') || ' ' || COALESCE(short_desc, '')
    )
);

-- JSONB index for product attributes filtering
CREATE INDEX idx_products_attributes ON products USING GIN(attributes);

-- Tags array index
CREATE INDEX idx_products_tags ON products USING GIN(tags);
```

---

## 3.4 Seed Data

### Default Admin User (seeded on first run)

```sql
-- Password: Admin@KesarVadi2026  (MUST be changed in production via admin panel)
-- Password hash is bcrypt with cost=12 of the above password
INSERT INTO users (first_name, last_name, email, phone, password_hash, role, is_active, is_verified)
VALUES (
    'Admin', 'KesarVadi',
    'admin@KesarVadi.com',
    '9999999999',
    '$2a$12$...', -- bcrypt hash of Admin@KesarVadi2026
    'admin',
    true,
    true
);
```

### Categories Seed

```sql
-- Top-level categories
INSERT INTO categories (name, slug, description, sort_order, is_active) VALUES
('Fresh Fruits',    'fresh-fruits',    'Farm-fresh seasonal and exotic fruits',            1, true),
('Fruit Plants',    'fruit-plants',    'Healthy saplings and grafted fruit plants',        2, true),
('Vegetable Seeds', 'vegetable-seeds', 'High-quality vegetable seeds for home gardening',  3, true),
('Fertilizers',     'fertilizers',     'Organic and chemical fertilizers for plant care',  4, true);

-- Sub-categories: Fresh Fruits
INSERT INTO categories (name, slug, parent_id, sort_order, is_active) VALUES
('Seasonal Fruits', 'seasonal-fruits', (SELECT id FROM categories WHERE slug='fresh-fruits'), 1, true),
('Exotic Fruits',   'exotic-fruits',   (SELECT id FROM categories WHERE slug='fresh-fruits'), 2, true),
('Dry Fruits',      'dry-fruits',      (SELECT id FROM categories WHERE slug='fresh-fruits'), 3, true),
('Organic Fruits',  'organic-fruits',  (SELECT id FROM categories WHERE slug='fresh-fruits'), 4, true);

-- Sub-categories: Fruit Plants
INSERT INTO categories (name, slug, parent_id, sort_order, is_active) VALUES
('Mango Plants',  'mango-plants',  (SELECT id FROM categories WHERE slug='fruit-plants'), 1, true),
('Citrus Plants', 'citrus-plants', (SELECT id FROM categories WHERE slug='fruit-plants'), 2, true),
('Berry Plants',  'berry-plants',  (SELECT id FROM categories WHERE slug='fruit-plants'), 3, true),
('Guava Plants',  'guava-plants',  (SELECT id FROM categories WHERE slug='fruit-plants'), 4, true);

-- Sub-categories: Vegetable Seeds
INSERT INTO categories (name, slug, parent_id, sort_order, is_active) VALUES
('Leafy Vegetables', 'leafy-vegetables', (SELECT id FROM categories WHERE slug='vegetable-seeds'), 1, true),
('Root Vegetables',  'root-vegetables',  (SELECT id FROM categories WHERE slug='vegetable-seeds'), 2, true),
('Fruiting Veggies', 'fruiting-veggies', (SELECT id FROM categories WHERE slug='vegetable-seeds'), 3, true),
('Herbs & Spices',   'herbs-spices',     (SELECT id FROM categories WHERE slug='vegetable-seeds'), 4, true);

-- Sub-categories: Fertilizers
INSERT INTO categories (name, slug, parent_id, sort_order, is_active) VALUES
('Organic Fertilizers',  'organic-fertilizers',  (SELECT id FROM categories WHERE slug='fertilizers'), 1, true),
('Chemical Fertilizers', 'chemical-fertilizers', (SELECT id FROM categories WHERE slug='fertilizers'), 2, true),
('Bio Fertilizers',      'bio-fertilizers',      (SELECT id FROM categories WHERE slug='fertilizers'), 3, true),
('Growth Promoters',     'growth-promoters',      (SELECT id FROM categories WHERE slug='fertilizers'), 4, true);
```

### Return Policy Defaults (Set by Admin When Creating Products)

> **See [00_INDEX RULE 5](./00_INDEX.md#rule-5--return-policy-per-product-not-per-category) for the definitive return policy rules.** `is_returnable` is set per product, not per category. Admin can override per product.

| Category | `is_returnable` default | Reason |
|----------|------------------------|--------|
| Fresh Fruits | `false` | Perishable — cannot be returned |
| Fruit Plants | `true` | Returnable within 7 days if damaged/wrong item |
| Vegetable Seeds | `true` | Returnable within 7 days if sealed/unused |
| Fertilizers | `true` | Returnable within 7 days if sealed/unused |

---

## 3.5 Migration Strategy

```
Development:  GORM AutoMigrate runs on every startup
              db.AutoMigrate(&User{}, &Category{}, &Product{}, &ProductMedia{},
                             &Cart{}, &Order{}, &OrderItem{}, &Payment{},
                             &Review{}, &ReviewImage{}, &Wishlist{},
                             &ReturnRequest{}, &ReturnRequestItem{}, &ReturnRequestMedia{})

Production:   Goose SQL migration files, applied once per deploy
              migrations/
              ├── 001_create_users.sql
              ├── 002_create_categories.sql
              ├── 003_create_products.sql
              ├── 004_create_product_media.sql
              ├── 005_create_carts.sql
              ├── 006_create_orders.sql
              ├── 007_create_order_items.sql
              ├── 008_create_payments.sql
              ├── 009_create_reviews.sql
              ├── 010_create_review_images.sql
              ├── 011_create_wishlists.sql
              ├── 012_create_return_requests.sql
              ├── 013_create_return_request_items.sql
              ├── 014_create_return_request_media.sql
              ├── 015_create_indexes.sql
              └── 016_seed_categories.sql
```

---

## 3.6 Important Business Rules (Enforced in Code)

> **For the definitive list of all business rules, see [00_INDEX CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).** Below are the DB-specific enforcement details only.

| Rule | Where Enforced |
|------|---------------|
| Stock never goes below 0 | `CHECK(stock_quantity >= 0)` on products table + atomic SQL (see RULE 7 in 00_INDEX) |
| Stock deducted only after payment confirmed | `payment_service.go` webhook handler — see RULE 7 in 00_INDEX |
| Review: requires delivered/picked_up order | `review_service.go` — query orders for matching status + product_id |
| Review: one per user per product | Unique index `idx_reviews_user_product` + DB constraint |
| Guest cart merge: duplicate products | Add quantities together, cap at stock_quantity, delete guest cart key after merge |
| Order items: price snapshot in paise | Copy current price (int64 paise) at order creation time, never recalculate from product |
| Order items: is_returnable snapshot | Copy `product.is_returnable` at order creation time |
| Soft delete products | Use GORM `DeletedAt` — deleted products still visible in past orders |
| Monetary precision | All `int64` paise fields — no floating-point rounding errors |

---

*Next: [04 — API Design →](./04_API_DESIGN.md)*
