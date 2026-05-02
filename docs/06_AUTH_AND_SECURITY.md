# 06 — Authentication & Security

> Auth: JWT (Access + Refresh tokens) with RBAC (customer | admin)
> Password hashing: bcrypt cost=12
> Token storage: Access token in memory (Zustand), Refresh token in Redis
> **SSOT scope:** This doc is authoritative for auth code, JWT, passwords, and middleware.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).

---

## 6.1 Authentication Flow

```
1. REGISTER / LOGIN
   User → POST /auth/register or /auth/login
   Go Backend:
     ├── Validate inputs
     ├── Check email in DB
     ├── bcrypt.CompareHashAndPassword (login) or bcrypt.GenerateFromPassword (register)
     ├── Generate Access Token (JWT, 15 min)
     ├── Generate Refresh Token (JWT, 7 days)
     ├── Store refresh token in Redis: SET refresh:{token_id} {user_id} EX 604800
     └── Return both tokens to client

2. API REQUEST (authenticated)
   Client → HTTP Header: Authorization: Bearer <access_token>
   AuthMiddleware:
     ├── Extract token from header
     ├── jwt.Parse(token, secret) — validates signature + expiry
     ├── Set c.Set("user_id", claims.UserID)
     ├── Set c.Set("user_role", claims.Role)
     └── Call c.Next() → handler proceeds

3. TOKEN REFRESH (when access_token expires)
   Client → POST /auth/refresh with { refresh_token: "..." }
   Go Backend:
     ├── Parse refresh token JWT
     ├── Check Redis: GET refresh:{token_id} — must exist
     ├── Delete old refresh token from Redis
     ├── Generate new access_token + new refresh_token
     ├── Store new refresh token in Redis
     └── Return new tokens

4. LOGOUT
   Client → POST /auth/logout (with valid access token)
   Go Backend:
     ├── Get token_id from JWT claims
     ├── DEL refresh:{token_id} from Redis
     └── Client clears Zustand store
```

---

## 6.2 JWT Token Structure

### Access Token (15 minutes)

```json
// Header
{ "alg": "HS256", "typ": "JWT" }

// Payload
{
  "sub": "550e8400-e29b-41d4-a716-446655440000",
  "email": "raj@example.com",
  "role": "customer",
  "iat": 1714300000,
  "exp": 1714300900
}

// Signature: HMAC-SHA256(base64(header) + "." + base64(payload), JWT_SECRET)
```

### Refresh Token (7 days)

```json
{
  "sub": "550e8400-...",
  "token_id": "uuid-v4-unique-per-session",
  "iat": 1714300000,
  "exp": 1714904800
}
// Redis key: refresh:{token_id} → user_id (string)
// TTL: 7 days
// Rotation: every refresh generates a new token_id and deletes the old one
```

---

## 6.3 Go Backend Implementation

### Password Hashing

```go
// internal/utils/password.go
package utils

import "golang.org/x/crypto/bcrypt"

const bcryptCost = 12

func HashPassword(password string) (string, error) {
    bytes, err := bcrypt.GenerateFromPassword([]byte(password), bcryptCost)
    return string(bytes), err
}

func CheckPassword(password, hash string) bool {
    err := bcrypt.CompareHashAndPassword([]byte(hash), []byte(password))
    return err == nil
}
```

### JWT Generation and Validation

```go
// internal/utils/jwt.go
package utils

import (
    "time"
    "github.com/golang-jwt/jwt/v5"
    "github.com/google/uuid"
)

type JWTClaims struct {
    UserID  uuid.UUID `json:"sub"`
    Email   string    `json:"email"`
    Role    string    `json:"role"`
    TokenID string    `json:"token_id,omitempty"` // Only in refresh tokens
    jwt.RegisteredClaims
}

func GenerateAccessToken(userID uuid.UUID, email, role, secret string) (string, error) {
    claims := JWTClaims{
        UserID: userID,
        Email:  email,
        Role:   role,
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(15 * time.Minute)),
            IssuedAt:  jwt.NewNumericDate(time.Now()),
        },
    }
    return jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString([]byte(secret))
}

func GenerateRefreshToken(userID uuid.UUID, secret string) (string, string, error) {
    tokenID := uuid.New().String()
    claims := JWTClaims{
        UserID:  userID,
        TokenID: tokenID,
        RegisteredClaims: jwt.RegisteredClaims{
            ExpiresAt: jwt.NewNumericDate(time.Now().Add(7 * 24 * time.Hour)),
            IssuedAt:  jwt.NewNumericDate(time.Now()),
        },
    }
    token, err := jwt.NewWithClaims(jwt.SigningMethodHS256, claims).SignedString([]byte(secret))
    return token, tokenID, err // return tokenID for Redis key
}

func ValidateToken(tokenString, secret string) (*JWTClaims, error) {
    token, err := jwt.ParseWithClaims(tokenString, &JWTClaims{}, func(t *jwt.Token) (interface{}, error) {
        if _, ok := t.Method.(*jwt.SigningMethodHMAC); !ok {
            return nil, fmt.Errorf("unexpected signing method")
        }
        return []byte(secret), nil
    })
    if err != nil {
        return nil, err
    }
    claims, ok := token.Claims.(*JWTClaims)
    if !ok || !token.Valid {
        return nil, fmt.Errorf("invalid token")
    }
    return claims, nil
}
```

### Auth Middleware

```go
// internal/middleware/auth.go
func (m *Middleware) AuthRequired() gin.HandlerFunc {
    return func(c *gin.Context) {
        authHeader := c.GetHeader("Authorization")
        if authHeader == "" || !strings.HasPrefix(authHeader, "Bearer ") {
            c.JSON(401, gin.H{"success": false, "message": "Authorization header required"})
            c.Abort()
            return
        }

        tokenString := strings.TrimPrefix(authHeader, "Bearer ")
        claims, err := utils.ValidateToken(tokenString, m.config.JWT.Secret)
        if err != nil {
            c.JSON(401, gin.H{"success": false, "message": "Invalid or expired token"})
            c.Abort()
            return
        }

        c.Set("user_id", claims.UserID)
        c.Set("user_email", claims.Email)
        c.Set("user_role", claims.Role)
        c.Next()
    }
}
```

### Admin Role Middleware

```go
// internal/middleware/admin.go
func (m *Middleware) AdminRequired() gin.HandlerFunc {
    return func(c *gin.Context) {
        role, _ := c.Get("user_role")
        if role != "admin" {
            c.JSON(403, gin.H{"success": false, "message": "Admin access required"})
            c.Abort()
            return
        }
        c.Next()
    }
}
```

---

## 6.4 Frontend Token Management (Next.js)

### Zustand Auth Store

```typescript
// src/store/authStore.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'

interface User {
  id: string
  email: string
  first_name: string
  last_name: string
  role: 'customer' | 'admin'
  avatar_url?: string
}

interface AuthState {
  user: User | null
  accessToken: string | null
  refreshToken: string | null
  isAuthenticated: boolean
  login: (data: { user: User; access_token: string; refresh_token: string }) => void
  logout: () => void
  setAccessToken: (token: string) => void
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      accessToken: null,
      refreshToken: null,
      isAuthenticated: false,
      login: (data) => set({
        user: data.user,
        accessToken: data.access_token,
        refreshToken: data.refresh_token,
        isAuthenticated: true,
      }),
      logout: () => set({
        user: null, accessToken: null, refreshToken: null, isAuthenticated: false,
      }),
      setAccessToken: (token) => set({ accessToken: token }),
    }),
    { name: 'KesarVadi-auth' }
  )
)
```

### Axios Interceptor (Auto-Refresh on 401)

```typescript
// src/lib/api.ts
import axios from 'axios'
import { useAuthStore } from '@/store/authStore'

const api = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_URL || 'http://localhost:8080/api/v1',
  headers: { 'Content-Type': 'application/json' },
})

// Attach access token to every request
api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().accessToken
  if (token) {
    config.headers.Authorization = `Bearer ${token}`
  }
  return config
})

// Auto-refresh on 401
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true
      const refreshToken = useAuthStore.getState().refreshToken
      if (!refreshToken) {
        useAuthStore.getState().logout()
        window.location.href = '/login'
        return Promise.reject(error)
      }
      try {
        const { data } = await axios.post(
          `${process.env.NEXT_PUBLIC_API_URL}/auth/refresh`,
          { refresh_token: refreshToken }
        )
        useAuthStore.getState().setAccessToken(data.data.access_token)
        originalRequest.headers.Authorization = `Bearer ${data.data.access_token}`
        return api(originalRequest)
      } catch {
        useAuthStore.getState().logout()
        window.location.href = '/login'
      }
    }
    return Promise.reject(error)
  }
)

export default api
```

### Next.js Middleware (Route Protection)

```typescript
// src/middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

const protectedRoutes = ['/cart', '/checkout', '/orders', '/account']
const adminRoutes = ['/admin']
const authRoutes = ['/login', '/register']

export function middleware(request: NextRequest) {
  const { pathname } = request.nextUrl

  // Auth status cookie set on login by the frontend after a successful /auth/login response.
  // Cookie is set with attributes: HttpOnly=false (must be readable to set on login response),
  // Secure=true (production), SameSite=Strict, Path=/, Max-Age = refresh token TTL (7 days).
  // Value is one of: "customer" | "admin" (the user's role). Absence = guest.
  // SECURITY NOTE: This cookie is for ROUTE GATING ONLY — it never grants real authorization.
  // The Go backend re-validates the JWT for every API call. A user tampering with the cookie
  // can only access UI shells; all data fetches still 401/403 from the API.
  const role = request.cookies.get('KesarVadi-role')?.value
  const isLoggedIn = role === 'customer' || role === 'admin'
  const isAdmin = role === 'admin'

  // Redirect unauthenticated users from protected pages
  if (protectedRoutes.some(route => pathname.startsWith(route)) && !isLoggedIn) {
    return NextResponse.redirect(new URL(`/login?redirect=${pathname}`, request.url))
  }

  // Redirect non-admins from admin pages
  if (adminRoutes.some(route => pathname.startsWith(route)) && !isAdmin) {
    return NextResponse.redirect(new URL('/', request.url))
  }

  // Redirect logged-in users from auth pages
  if (authRoutes.some(route => pathname.startsWith(route)) && isLoggedIn) {
    return NextResponse.redirect(new URL('/', request.url))
  }

  return NextResponse.next()
}

export const config = {
  matcher: ['/cart', '/checkout', '/orders/:path*', '/account/:path*', '/admin/:path*', '/login', '/register'],
}
```

---

## 6.5 Security Checklist

| Category | Measure | Implementation |
|----------|---------|----------------|
| **Passwords** | bcrypt cost=12 + strict validation (see RULE 9 in 00_INDEX) | `golang.org/x/crypto/bcrypt` |
| **Tokens** | Access (15m) + rotating refresh (7d) | `golang-jwt/jwt/v5` |
| **CORS** | Allow only `FRONTEND_URL` | Gin CORS middleware |
| **CSRF** | `SameSite=Strict` for auth-status cookie | Next.js cookies |
| **Rate Limiting** | 100 req/min general, 5 req/min login | Redis-backed counter |
| **Input Validation** | All request bodies validated server-side | `go-playground/validator` |
| **SQL Injection** | Parameterized queries via GORM | GORM auto-parameterization |
| **XSS** | HTML sanitization on text inputs | `microcosm-cc/bluemonday` |
| **HTTPS** | SSL termination at Nginx | Let's Encrypt + Certbot |
| **Security Headers** | HSTS, X-Content-Type, X-Frame-Options | Nginx config |
| **Secrets** | All credentials in environment variables | `.env` file (gitignored) |
| **File Upload** | Type validation + size limits | See RULE 3 in 00_INDEX for canonical limits |
| **Webhook** | HMAC-SHA256 signature verification | `crypto/hmac` + `crypto/sha256` |
| **DB Access** | PostgreSQL never exposed outside Docker | Docker internal network |
| **Cloudinary** | Credentials only in Go backend | Never in frontend env |

---

*Next: [07 — Razorpay Payment Integration →](./07_PAYMENT_INTEGRATION.md)*
