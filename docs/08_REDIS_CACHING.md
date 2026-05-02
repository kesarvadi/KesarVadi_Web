# 08 — Redis Caching Strategy

> Redis 8.0.18 — Client: github.com/redis/go-redis/v9
> Max memory: 256MB with allkeys-lru eviction policy
> All keys must have a TTL. Never store without expiry.
> **SSOT scope:** This doc is authoritative for Redis keys, cache patterns, and TTLs.

---

## 8.1 Redis Use Cases

| Use Case | Purpose |
|----------|---------|
| **Product Cache** | Avoid repeated PostgreSQL queries for frequently viewed products |
| **Category Cache** | Category tree changes rarely — cache aggressively |
| **Search Cache** | Cache search results per query+filter combination |
| **Homepage Cache** | Featured products, category list — expensive aggregation |
| **JWT Refresh Tokens** | Server-side refresh token storage (enables logout/revocation) |
| **Guest Cart** | Cart for unauthenticated users (Hash data type, 7 day TTL) |
| **Email OTP** | Temporary OTP codes for email verification and password reset |
| **Rate Limiting** | Per-IP request counter per endpoint per minute |

---

## 8.2 Cache Key Reference

| Use Case | Key Pattern | Data Type | TTL | Notes |
|----------|-------------|-----------|-----|-------|
| Single product | `product:{slug}` | String (JSON) | 30 min | Full product with images |
| Product list | `products:list:{page}:{limit}:{cat}:{sort}:{order}:{minprice}:{maxprice}` | String (JSON) | 15 min | Paginated list |
| Featured products | `products:featured` | String (JSON) | 1 hour | Homepage featured section |
| Category tree | `categories:tree` | String (JSON) | 2 hours | Full nested tree |
| Category products | `category:{slug}:page:{page}` | String (JSON) | 15 min | Products in a category |
| Search results | `search:{sha256(query+filters)}` | String (JSON) | 10 min | Hash query for short keys |
| Homepage data | `homepage:data` | String (JSON) | 30 min | Featured + categories aggregated |
| JWT refresh token | `refresh:{token_id}` | String (user_id) | 7 days | Deleted on logout/refresh |
| Guest cart | `cart:guest:{session_id}` | Hash | 7 days | field=product_id, value=quantity |
| Email OTP | `otp:email:{email}` | String (code) | 10 min | 6-digit code |
| Email verify token | `email_verify:{token}` | String (user_id) | 24 hours | UUID token from email link |
| Password reset token | `pwd_reset:{token}` | String (user_id) | 1 hour | UUID token from email link |
| Rate limit counter | `ratelimit:{ip}:{endpoint}` | String (count) | 1 min | INCR + EXPIRE |

---

## 8.3 Redis Connection Setup

```go
// internal/database/redis.go
package database

import (
    "context"
    "github.com/redis/go-redis/v9"
    "github.com/rs/zerolog/log"
)

func NewRedisClient(addr, password string, db int) *redis.Client {
    rdb := redis.NewClient(&redis.Options{
        Addr:     addr,      // "redis:6379"
        Password: password,
        DB:       db,        // 0
        PoolSize: 10,        // Sufficient for ~100 orders/day
    })

    ctx := context.Background()
    if err := rdb.Ping(ctx).Err(); err != nil {
        log.Fatal().Err(err).Msg("Failed to connect to Redis")
    }
    log.Info().Msg("Connected to Redis")
    return rdb
}
```

---

## 8.4 Cache-Aside Pattern (Generic Helper)

```go
// internal/utils/cache.go
package utils

import (
    "context"
    "encoding/json"
    "time"
    "github.com/redis/go-redis/v9"
)

type CacheHelper struct {
    rdb *redis.Client
}

func NewCacheHelper(rdb *redis.Client) *CacheHelper {
    return &CacheHelper{rdb: rdb}
}

// GetOrSet: check Redis → if HIT return cached → if MISS call fetchFn, store, return
func (c *CacheHelper) GetOrSet(
    ctx context.Context,
    key string,
    ttl time.Duration,
    target interface{},
    fetchFn func() (interface{}, error),
) error {
    cached, err := c.rdb.Get(ctx, key).Result()
    if err == nil {
        return json.Unmarshal([]byte(cached), target) // Cache HIT
    }

    // Cache MISS — fetch from source
    data, err := fetchFn()
    if err != nil {
        return err
    }

    jsonData, err := json.Marshal(data)
    if err != nil {
        return err
    }

    c.rdb.Set(ctx, key, jsonData, ttl) // Store in cache

    return json.Unmarshal(jsonData, target)
}

// Invalidate removes specific keys
func (c *CacheHelper) Invalidate(ctx context.Context, keys ...string) {
    if len(keys) > 0 {
        c.rdb.Del(ctx, keys...)
    }
}

// InvalidatePattern removes all keys matching a glob pattern (use sparingly)
func (c *CacheHelper) InvalidatePattern(ctx context.Context, pattern string) {
    iter := c.rdb.Scan(ctx, 0, pattern, 100).Iterator()
    for iter.Next(ctx) {
        c.rdb.Del(ctx, iter.Val())
    }
}
```

---

## 8.5 Using Cache in Services

```go
// internal/service/product_service.go

// Single product — cache 30 min
func (s *ProductService) GetProductBySlug(ctx context.Context, slug string) (*dto.ProductResponse, error) {
    var product dto.ProductResponse
    cacheKey := fmt.Sprintf("product:%s", slug)
    err := s.cache.GetOrSet(ctx, cacheKey, 30*time.Minute, &product, func() (interface{}, error) {
        p, err := s.productRepo.GetBySlug(slug)
        if err != nil {
            return nil, err
        }
        return mapProductToResponse(p), nil
    })
    return &product, err
}

// Featured products — cache 1 hour
func (s *ProductService) GetFeaturedProducts(ctx context.Context) ([]dto.ProductResponse, error) {
    var products []dto.ProductResponse
    err := s.cache.GetOrSet(ctx, "products:featured", time.Hour, &products, func() (interface{}, error) {
        ps, err := s.productRepo.ListFeatured(12)
        if err != nil {
            return nil, err
        }
        return mapProductsToResponse(ps), nil
    })
    return products, err
}

// Category tree — cache 2 hours
func (s *CategoryService) GetCategoryTree(ctx context.Context) ([]dto.CategoryResponse, error) {
    var categories []dto.CategoryResponse
    err := s.cache.GetOrSet(ctx, "categories:tree", 2*time.Hour, &categories, func() (interface{}, error) {
        return s.categoryRepo.ListTree()
    })
    return categories, err
}
```

---

## 8.6 Cache Invalidation Rules

When admin modifies data, the corresponding cache keys must be cleared:

```go
// internal/service/product_service.go
func (s *ProductService) UpdateProduct(ctx context.Context, id uuid.UUID, req *dto.UpdateProductRequest) error {
    product, err := s.productRepo.Update(id, req)
    if err != nil {
        return err
    }

    // Invalidate all caches that may contain this product
    s.cache.Invalidate(ctx,
        fmt.Sprintf("product:%s", product.Slug),
        "products:featured",
        "homepage:data",
    )
    s.cache.InvalidatePattern(ctx, "products:list:*")
    s.cache.InvalidatePattern(ctx, fmt.Sprintf("category:%s:*", product.Category.Slug))

    return nil
}
```

| Event | Keys to Invalidate |
|-------|--------------------|
| Product created/updated/deleted | `product:{slug}`, `products:list:*`, `products:featured`, `category:{cat_slug}:*`, `homepage:data` |
| Category created/updated | `categories:tree`, `category:{slug}:*`, `homepage:data` |
| Review approved | `product:{slug}` (rating changed) |
| Featured flag changed | `products:featured`, `homepage:data` |

---

## 8.7 Rate Limiting with Redis

```go
// internal/middleware/ratelimit.go
func RateLimitMiddleware(rdb *redis.Client, limit int, window time.Duration) gin.HandlerFunc {
    // Lua script: INCR key, if 1 set EXPIRE. Atomic, prevents race conditions.
    script := redis.NewScript(`
        local count = redis.call("INCR", KEYS[1])
        if count == 1 then
            redis.call("EXPIRE", KEYS[1], ARGV[1])
        end
        return count
    `)

    return func(c *gin.Context) {
        ip := c.ClientIP()
        key := fmt.Sprintf("ratelimit:%s:%s", ip, c.FullPath())
        ctx := c.Request.Context()

        count, err := script.Run(ctx, rdb, []string{key}, int(window.Seconds())).Int64()
        if err != nil {
            c.Next() // Redis error — allow request (fail open)
            return
        }

        if count > int64(limit) {
            c.Header("X-RateLimit-Limit", fmt.Sprintf("%d", limit))
            c.Header("X-RateLimit-Remaining", "0")
            c.JSON(429, gin.H{
                "success": false,
                "message": "Too many requests. Please try again later.",
            })
            c.Abort()
            return
        }

        c.Header("X-RateLimit-Limit", fmt.Sprintf("%d", limit))
        c.Header("X-RateLimit-Remaining", fmt.Sprintf("%d", int64(limit)-count))
        c.Next()
    }
}

// Usage in route setup:
api.Use(RateLimitMiddleware(rdb, 100, time.Minute))            // 100 req/min for all API
auth.POST("/login", RateLimitMiddleware(rdb, 5, time.Minute))  // 5 req/min for login
```

---

## 8.8 Guest Cart in Redis

```go
// Guest users get a session_id cookie (UUID), their cart stored as a Redis Hash
// Hash fields: product_id (UUID string) → quantity (string of int)

func (s *CartService) GetGuestCart(ctx context.Context, sessionID string) (*dto.CartResponse, error) {
    key := fmt.Sprintf("cart:guest:%s", sessionID)
    items, err := s.rdb.HGetAll(ctx, key).Result()
    if err != nil || len(items) == 0 {
        return &dto.CartResponse{CartItems: []dto.CartItemResponse{}, Total: 0}, nil
    }
    // items = map["product-uuid-1": "2", "product-uuid-2": "1"]
    // Fetch product details from DB for each product_id and build response
    return s.buildGuestCartResponse(ctx, items)
}

func (s *CartService) AddToGuestCart(ctx context.Context, sessionID, productID string, qty int) error {
    key := fmt.Sprintf("cart:guest:%s", sessionID)
    s.rdb.HSet(ctx, key, productID, qty)
    s.rdb.Expire(ctx, key, 7*24*time.Hour)
    return nil
}

// Called when guest registers or logs in
// Merge rules: if same product in both carts, add quantities, cap at stock_quantity
func (s *CartService) MergeGuestCart(ctx context.Context, sessionID string, userID uuid.UUID) error {
    key := fmt.Sprintf("cart:guest:%s", sessionID)
    guestItems, _ := s.rdb.HGetAll(ctx, key).Result()
    if len(guestItems) == 0 {
        return nil
    }

    for productIDStr, qtyStr := range guestItems {
        productID, _ := uuid.Parse(productIDStr)
        guestQty, _ := strconv.Atoi(qtyStr)

        // Get current user cart quantity for this product
        existingQty := s.cartRepo.GetQuantity(ctx, userID, productID) // 0 if not in cart

        // Get stock to cap at
        stock := s.productRepo.GetStock(ctx, productID)
        newQty := existingQty + guestQty
        if newQty > stock {
            newQty = stock
        }

        if newQty > 0 {
            s.cartRepo.Upsert(ctx, userID, productID, newQty)
        }
    }

    s.rdb.Del(ctx, key) // Remove guest cart after merge
    return nil
}
```

---

## 8.9 Redis Configuration (in docker-compose)

```yaml
redis:
  image: redis:8.0.18-alpine
  command: >
    redis-server
    --requirepass yourpassword
    --maxmemory 256mb
    --maxmemory-policy allkeys-lru
    --save 900 1
    --save 300 10
  volumes:
    - redisdata:/data
```

> `allkeys-lru` eviction: when memory is full, Redis automatically evicts the least recently used keys.
> This is safe because all our data in Redis can be regenerated from PostgreSQL.
> The `--save` options enable RDB persistence so Redis data survives restarts.

---

*Next: [09 — Docker & Deployment →](./09_DOCKER_AND_DEPLOYMENT.md)*
