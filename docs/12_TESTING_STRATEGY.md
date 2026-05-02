# 12 — Testing Strategy

> Backend: Go standard testing + testify/assert
> Frontend: React Testing Library + Jest
> E2E: Playwright
> Goal: Critical paths always work — don't over-test, but protect the money flow.
> **SSOT scope:** This doc is authoritative for test structure and testing tools.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).

---

## 12.1 Testing Pyramid

```
           /\
          /  \         E2E Tests (5%) — Playwright
         / E2E\        - Critical user flows only
        /------\
       /        \
      / Integr.  \     Integration Tests (25%) — Go httptest
     /   Tests    \    - API endpoints with real test DB
    /--------------\
   /                \
  /   Unit Tests     \ Unit Tests (70%)
 /____________________\ - Services with mocked repos
                        - JWT, password, slug utilities
                        - React component rendering
```

---

## 12.2 Backend Unit Tests (Go)

### Password Utils

```go
// tests/unit/utils/password_test.go
package utils_test

import (
    "testing"
    "github.com/stretchr/testify/assert"
    "github.com/your-org/KesarVadi/internal/utils"
)

func TestHashPassword(t *testing.T) {
    t.Run("hashes password successfully", func(t *testing.T) {
        hash, err := utils.HashPassword("SecurePass@123")
        assert.NoError(t, err)
        assert.NotEmpty(t, hash)
        assert.NotEqual(t, "SecurePass@123", hash)
    })

    t.Run("verifies correct password", func(t *testing.T) {
        hash, _ := utils.HashPassword("SecurePass@123")
        assert.True(t, utils.CheckPassword("SecurePass@123", hash))
    })

    t.Run("rejects wrong password", func(t *testing.T) {
        hash, _ := utils.HashPassword("SecurePass@123")
        assert.False(t, utils.CheckPassword("WrongPassword", hash))
    })
}
```

### JWT Utils

```go
// tests/unit/utils/jwt_test.go
func TestJWT(t *testing.T) {
    secret := "test-secret-key-for-testing-32ch"
    userID := uuid.New()

    t.Run("generates and validates access token", func(t *testing.T) {
        token, err := utils.GenerateAccessToken(userID, "test@test.com", "customer", secret)
        assert.NoError(t, err)
        assert.NotEmpty(t, token)

        claims, err := utils.ValidateToken(token, secret)
        assert.NoError(t, err)
        assert.Equal(t, userID, claims.UserID)
        assert.Equal(t, "customer", claims.Role)
    })

    t.Run("rejects token with wrong secret", func(t *testing.T) {
        token, _ := utils.GenerateAccessToken(userID, "test@test.com", "customer", secret)
        _, err := utils.ValidateToken(token, "wrong-secret")
        assert.Error(t, err)
    })
}
```

### Order Number Utils

```go
// tests/unit/utils/order_number_test.go
func TestGenerateOrderNumber(t *testing.T) {
    t.Run("generates format KV-YYYYMMDD-XXXX", func(t *testing.T) {
        num := utils.GenerateOrderNumber(1)
        assert.Regexp(t, `^KV-\d{8}-\d{4}$`, num)
    })

    t.Run("pads sequence to 4 digits", func(t *testing.T) {
        num := utils.GenerateOrderNumber(5)
        assert.Contains(t, num, "-0005")
    })
}
```

---

## 12.3 Backend Integration Tests (Go)

### Test Infrastructure

```go
// tests/testutils/db.go
package testutils

import (
    "gorm.io/gorm"
    "gorm.io/driver/postgres"
    "github.com/your-org/KesarVadi/internal/database"
)

// Uses a separate test database on port 5433 (see docker-compose.test.yml)
func SetupTestDB() *gorm.DB {
    dsn := "host=localhost user=KesarVadi_test password=test dbname=KesarVadi_test port=5433 sslmode=disable"
    db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
    if err != nil {
        panic("Failed to connect to test database: " + err.Error())
    }
    database.RunMigrations(db)
    return db
}

func TruncateTables(db *gorm.DB, tables ...string) {
    for _, table := range tables {
        db.Exec("TRUNCATE TABLE " + table + " CASCADE")
    }
}
```

```go
// tests/testutils/fixtures.go
func CreateTestUser(db *gorm.DB, email string) *models.User {
    hash, _ := utils.HashPassword("TestPassword@123")
    phone := fmt.Sprintf("98%08d", rand.Intn(1e8)) // unique per fixture
    user := &models.User{
        FirstName:    "Test",
        LastName:     "User",
        Email:        email,
        Phone:        &phone,
        PasswordHash: hash,
        Role:         "customer",
        IsActive:     true,
        IsVerified:   true,
    }
    db.Create(user)
    return user
}

func CreateTestProduct(db *gorm.DB, categoryID uuid.UUID) *models.Product {
    product := &models.Product{
        CategoryID:    categoryID,
        Name:          "Test Mango",
        Slug:          "test-mango-" + uuid.New().String()[:8],
        Price:         29900,
        SKU:           "TST-" + uuid.New().String()[:8],
        StockQuantity: 100,
        IsActive:      true,
    }
    db.Create(product)
    return product
}

func CreateTestAdmin(db *gorm.DB) *models.User {
    hash, _ := utils.HashPassword("AdminPass@123")
    phone := "9000000001" // distinct from seeded admin (9999999999)
    admin := &models.User{
        FirstName: "Admin", LastName: "Test",
        Email: "admin_test@example.com", Phone: &phone,
        PasswordHash: hash, Role: "admin", IsActive: true, IsVerified: true,
    }
    db.Create(admin)
    return admin
}
```

### Auth API Integration Tests

```go
// tests/integration/auth_test.go
package integration_test

import (
    "bytes"
    "encoding/json"
    "net/http"
    "net/http/httptest"
    "testing"
    "github.com/stretchr/testify/assert"
    "github.com/stretchr/testify/suite"
)

type AuthTestSuite struct {
    suite.Suite
    router *gin.Engine
    db     *gorm.DB
}

func (s *AuthTestSuite) SetupSuite() {
    s.db = testutils.SetupTestDB()
    s.router = testutils.SetupTestRouter(s.db)
}

func (s *AuthTestSuite) TearDownSuite() {
    sqlDB, _ := s.db.DB()
    sqlDB.Close()
}

func (s *AuthTestSuite) TearDownTest() {
    testutils.TruncateTables(s.db, "users")
}

func (s *AuthTestSuite) TestRegister_Success() {
    body, _ := json.Marshal(map[string]string{
        "first_name": "Test", "last_name": "User",
        "email": "test@example.com", "phone": "9876543210",
        "password": "SecurePass@123",
    })
    req := httptest.NewRequest("POST", "/api/v1/auth/register", bytes.NewBuffer(body))
    req.Header.Set("Content-Type", "application/json")
    w := httptest.NewRecorder()
    s.router.ServeHTTP(w, req)

    assert.Equal(s.T(), http.StatusCreated, w.Code)
    var resp map[string]interface{}
    json.Unmarshal(w.Body.Bytes(), &resp)
    assert.True(s.T(), resp["success"].(bool))
    assert.NotEmpty(s.T(), resp["data"].(map[string]interface{})["access_token"])
}

func (s *AuthTestSuite) TestRegister_DuplicateEmail() {
    testutils.CreateTestUser(s.db, "test@example.com")
    body, _ := json.Marshal(map[string]string{
        "first_name": "Test", "last_name": "User",
        "email": "test@example.com", "phone": "9876543211",
        "password": "SecurePass@123",
    })
    req := httptest.NewRequest("POST", "/api/v1/auth/register", bytes.NewBuffer(body))
    req.Header.Set("Content-Type", "application/json")
    w := httptest.NewRecorder()
    s.router.ServeHTTP(w, req)

    assert.Equal(s.T(), http.StatusConflict, w.Code)
}

func (s *AuthTestSuite) TestLogin_Success() {
    testutils.CreateTestUser(s.db, "login@example.com")
    body, _ := json.Marshal(map[string]string{
        "email": "login@example.com", "password": "TestPassword@123",
    })
    req := httptest.NewRequest("POST", "/api/v1/auth/login", bytes.NewBuffer(body))
    req.Header.Set("Content-Type", "application/json")
    w := httptest.NewRecorder()
    s.router.ServeHTTP(w, req)

    assert.Equal(s.T(), http.StatusOK, w.Code)
}

func TestAuthSuite(t *testing.T) {
    suite.Run(t, new(AuthTestSuite))
}
```

---

## 12.4 Frontend Component Tests (React Testing Library)

```tsx
// tests/components/ProductCard.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import ProductCard from '@/components/product/ProductCard'

const mockProduct = {
  id: '1',
  name: 'Alphonso Mango',
  slug: 'alphonso-mango',
  price: 59900,
  compare_price: 79900,
  primary_image: 'https://res.cloudinary.com/KesarVadi/image/upload/v1/KesarVadi/products/test.webp',
  avg_rating: 4.5,
  review_count: 23,
  stock_quantity: 50,
  unit: 'kg',
  category: { name: 'Seasonal Fruits', slug: 'seasonal-fruits' },
}

describe('ProductCard', () => {
  it('renders product name and price', () => {
    render(<ProductCard product={mockProduct} />)
    expect(screen.getByText('Alphonso Mango')).toBeInTheDocument()
    expect(screen.getByText(/599/)).toBeInTheDocument()
  })

  it('shows sale badge when compare_price exists', () => {
    render(<ProductCard product={mockProduct} />)
    // Rs 599 from Rs 799 = 25% off
    expect(screen.getByText(/25%\s*off/i)).toBeInTheDocument()
  })

  it('shows out of stock when stock is 0', () => {
    const outOfStock = { ...mockProduct, stock_quantity: 0 }
    render(<ProductCard product={outOfStock} />)
    expect(screen.getByText(/out of stock/i)).toBeInTheDocument()
  })

  it('calls onAddToCart when button clicked', async () => {
    const onAdd = jest.fn()
    render(<ProductCard product={mockProduct} onAddToCart={onAdd} />)
    await userEvent.click(screen.getByRole('button', { name: /add to cart/i }))
    expect(onAdd).toHaveBeenCalledWith(mockProduct.id, 1)
  })
})
```

---

## 12.5 E2E Tests (Playwright) — Critical Flows Only

```typescript
// tests/e2e/purchase-flow.spec.ts
import { test, expect } from '@playwright/test'

test.describe('Full Purchase Flow', () => {
  test('browse → add to cart → checkout → payment success', async ({ page }) => {
    // 1. Homepage loads
    await page.goto('http://localhost:3000')
    await expect(page).toHaveTitle(/KesarVadi/)

    // 2. Navigate to product
    await page.click('[data-testid="category-nav-fresh-fruits"]')
    await page.click('[data-testid="product-card"]:first-child')
    await expect(page.locator('h1')).toContainText('')

    // 3. Add to cart
    await page.click('[data-testid="add-to-cart-btn"]')
    await expect(page.locator('[data-testid="cart-count"]')).toContainText('1')

    // 4. Go to cart
    await page.click('[data-testid="cart-icon"]')
    await expect(page.locator('h1')).toContainText('Cart')

    // 5. Proceed to checkout (requires login)
    await page.click('[data-testid="checkout-btn"]')
    // Should redirect to login
    await expect(page).toHaveURL(/\/login/)

    // 6. Login
    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.fill('[data-testid="password-input"]', 'TestPassword@123')
    await page.click('[data-testid="login-btn"]')

    // Should return to checkout after login
    await expect(page).toHaveURL(/\/checkout/)

    // 7. Select address and place order
    await page.click('[data-testid="address-option"]:first-child')
    await page.click('[data-testid="place-order-btn"]')

    // 8. Razorpay modal should appear
    await expect(page.locator('.razorpay-container')).toBeVisible({ timeout: 10000 })
  })
})

test.describe('Search', () => {
  test('search for product finds results', async ({ page }) => {
    await page.goto('http://localhost:3000')
    await page.fill('[data-testid="search-input"]', 'mango')
    await page.press('[data-testid="search-input"]', 'Enter')
    await expect(page).toHaveURL(/\/search\?q=mango/)
    await expect(page.locator('[data-testid="product-card"]').first()).toBeVisible()
  })
})

test.describe('Admin Flow', () => {
  test('admin can create a product', async ({ page }) => {
    await page.goto('http://localhost:3000/login')
    await page.fill('[data-testid="email-input"]', 'admin@KesarVadi.com')
    await page.fill('[data-testid="password-input"]', 'Admin@KesarVadi2026')
    await page.click('[data-testid="login-btn"]')

    await page.goto('http://localhost:3000/admin/products/new')
    await page.fill('[data-testid="product-name-input"]', 'Test Alphonso Mango')
    await page.fill('[data-testid="product-price-input"]', '599')
    await page.fill('[data-testid="product-stock-input"]', '100')
    await page.click('[data-testid="save-product-btn"]')
    await expect(page.locator('[data-testid="success-toast"]')).toBeVisible()
  })
})

test.describe('Return Request Flow', () => {
  test('customer can submit return request with proof', async ({ page }) => {
    // Login as customer with a delivered order
    await page.goto('http://localhost:3000/login')
    await page.fill('[data-testid="email-input"]', 'test@example.com')
    await page.fill('[data-testid="password-input"]', 'TestPassword@123')
    await page.click('[data-testid="login-btn"]')

    // Navigate to a delivered order
    await page.goto('http://localhost:3000/orders')
    await page.click('[data-testid="order-row"]:first-child')

    // Click "Request Return" button
    await page.click('[data-testid="request-return-btn"]')

    // Fill return request form
    await page.selectOption('[data-testid="return-reason-select"]', 'damaged')
    await page.fill('[data-testid="return-description-input"]', 'Product arrived damaged')

    // Upload proof image
    const fileInput = page.locator('[data-testid="return-proof-upload"]')
    await fileInput.setInputFiles('tests/fixtures/proof-image.jpg')

    await page.click('[data-testid="submit-return-btn"]')
    await expect(page.locator('[data-testid="return-success-message"]')).toContainText('Our team will review your request')
  })
})
```

---

## 12.6 Test Infrastructure (Docker Compose for Tests)

```yaml
# docker-compose.test.yml
services:
  test-db:
    image: postgres:18.3-alpine
    environment:
      POSTGRES_USER: KesarVadi_test
      POSTGRES_PASSWORD: test
      POSTGRES_DB: KesarVadi_test
    ports:
      - "5433:5432"
    tmpfs:
      - /var/lib/postgresql/data   # In-memory DB for test speed

  test-redis:
    image: redis:8.0.18-alpine
    ports:
      - "6380:6379"
```

```bash
# Start test infrastructure
docker compose -f docker-compose.test.yml up -d

# Run backend unit tests
cd backend && go test ./tests/unit/... -v -cover

# Run backend integration tests
cd backend && APP_ENV=test go test ./tests/integration/... -v

# Run all backend tests with coverage report
cd backend && go test ./... -coverprofile=coverage.out && go tool cover -html=coverage.out

# Run frontend component tests
cd frontend && npm test

# Run E2E tests (requires all services running on localhost)
cd frontend && npx playwright test

# Cleanup
docker compose -f docker-compose.test.yml down
```

---

## 12.7 Coverage Targets

| Layer | Target | Priority |
|-------|--------|----------|
| Go utils (JWT, password, slug, order_number) | 90%+ | HIGH |
| Go services (business logic) | 80%+ | HIGH |
| Go handlers (API endpoints) | 70%+ | MEDIUM |
| React components (critical: ProductCard, CartItem, RazorpayButton) | 70%+ | MEDIUM |
| E2E: purchase flow | 100% | HIGH — this is the money flow |
| E2E: search | 100% | HIGH |
| E2E: admin product create | 100% | HIGH |
| E2E: return request submit | 100% | HIGH — customer trust flow |

---

## 12.8 data-testid Attributes Required in Frontend

All interactive elements that are tested by E2E tests must have `data-testid` attributes:

| Element | data-testid |
|---------|-------------|
| Search input | `search-input` |
| Product card | `product-card` |
| Add to cart button | `add-to-cart-btn` |
| Cart icon (navbar) | `cart-icon` |
| Cart item count badge | `cart-count` |
| Proceed to checkout button | `checkout-btn` |
| Address option (radio) | `address-option` |
| Place order button | `place-order-btn` |
| Email input | `email-input` |
| Password input | `password-input` |
| Login button | `login-btn` |
| Category nav links | `category-nav-{slug}` |
| Success toast | `success-toast` |
| Product name input (admin) | `product-name-input` |
| Product price input (admin) | `product-price-input` |
| Product stock input (admin) | `product-stock-input` |
| Save product button (admin) | `save-product-btn` |
| Request return button | `request-return-btn` |
| Return reason select | `return-reason-select` |
| Return description input | `return-description-input` |
| Return proof upload | `return-proof-upload` |
| Submit return button | `submit-return-btn` |
| Return success message | `return-success-message` |
| Review image upload | `review-image-upload` |
| Review submit button | `review-submit-btn` |

---

*Next: [13 — Observability, Background Jobs, CI/CD & Operations →](./13_OBSERVABILITY_OPS_CICD.md)*
*Return to: [00 — Index](./00_INDEX.md)*
