# 11 — Environment Variables Reference

> Complete .env reference for all services.
> NEVER commit .env to Git. Use .env.example as the template.
> All secrets must be in .env — never hardcoded anywhere in source code.
> **SSOT scope:** This doc is authoritative for all environment variable keys.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).

---

## 11.1 Master .env File (Go Backend)

```env
# ============================================================
# KesarVadi — ENVIRONMENT VARIABLES
# Copy this file to .env and fill in all values.
# ============================================================

# ─── APPLICATION ─────────────────────────────────────────────
APP_ENV=development                    # development | staging | production
APP_PORT=8080
GIN_MODE=debug                         # debug (dev) | release (prod)
APP_NAME=KesarVadi
APP_URL=http://localhost               # Base URL (no trailing slash)
FRONTEND_URL=http://localhost:3000     # Used for CORS whitelist

# ─── POSTGRESQL ──────────────────────────────────────────────
DB_HOST=db                             # Docker service name (use 'localhost' outside Docker)
DB_PORT=5432
DB_USER=KesarVadi
DB_PASSWORD=your_strong_db_password_here
DB_NAME=KesarVadi
DB_SSLMODE=disable                     # disable (dev) | require (prod)
DB_MAX_OPEN_CONNS=10                   # Sufficient for ~100 orders/day
DB_MAX_IDLE_CONNS=5
DB_CONN_MAX_LIFETIME=300               # Seconds

# ─── REDIS ───────────────────────────────────────────────────
REDIS_ADDR=redis:6379                  # Docker service name
REDIS_PASSWORD=your_strong_redis_password_here
REDIS_DB=0
REDIS_POOL_SIZE=10                     # Sufficient for ~100 orders/day

# ─── JWT AUTHENTICATION ──────────────────────────────────────
JWT_SECRET=your_64_char_random_secret_use_openssl_rand_hex_32
JWT_ACCESS_TOKEN_EXPIRY=15m            # 15 minutes
JWT_REFRESH_TOKEN_EXPIRY=168h          # 7 days
PASSWORD_MIN_LENGTH=8                  # See RULE 9 in 00_INDEX

# ─── RAZORPAY ────────────────────────────────────────────────
RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx       # rzp_live_xxx in production
RAZORPAY_KEY_SECRET=xxxxxxxxxxxxxxxxxxxxxxxx
RAZORPAY_WEBHOOK_SECRET=xxxxxxxxxxxxxxxx   # From Razorpay webhook settings

# ─── CLOUDINARY (IMAGE STORAGE) ──────────────────────────────
CLOUDINARY_CLOUD_NAME=KesarVadi
CLOUDINARY_API_KEY=xxxxxxxxxxxxxxxxxxxx
CLOUDINARY_API_SECRET=xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
CLOUDINARY_FOLDER=KesarVadi           # Root folder in Cloudinary

# ─── EMAIL (SMTP) ────────────────────────────────────────────
SMTP_HOST=smtp.gmail.com               # Or any SMTP provider host
SMTP_PORT=587
SMTP_USER=noreply@KesarVadi.com
SMTP_PASSWORD=your_gmail_app_password_here
SMTP_FROM_NAME=KesarVadi
SMTP_FROM_EMAIL=noreply@KesarVadi.com

# ─── RATE LIMITING ───────────────────────────────────────────
RATE_LIMIT_GENERAL=100                 # Requests per minute (all API)
RATE_LIMIT_AUTH=5                      # Requests per minute (login endpoint)
RATE_LIMIT_WINDOW=60                   # Window in seconds

# ─── LOGGING ─────────────────────────────────────────────────
LOG_LEVEL=debug                        # debug | info | warn | error
LOG_FORMAT=text                        # text (dev) | json (prod)

# ─── CORS ────────────────────────────────────────────────────
CORS_ALLOWED_ORIGINS=http://localhost:3000

# ─── FILE UPLOAD ─────────────────────────────────────────
# These values MUST align with the canonical limits in 00_INDEX RULE 3.
MAX_IMAGE_UPLOAD_SIZE_MB=5
MAX_VIDEO_UPLOAD_SIZE_MB=50
MAX_VIDEO_DURATION_SEC=120                 # 2 minutes max for product/return videos
ALLOWED_IMAGE_TYPES=image/jpeg,image/png,image/webp
ALLOWED_VIDEO_TYPES=video/mp4,video/quicktime,video/webm

# ─── PAGINATION ──────────────────────────────────────────
DEFAULT_PAGE_SIZE=20
MAX_PAGE_SIZE=100
```

---

## 11.2 Frontend Environment Variables (Next.js)

```env
# frontend/.env.local

# Public variables (prefix NEXT_PUBLIC_ — accessible in browser)
NEXT_PUBLIC_API_URL=http://localhost:8080/api/v1
NEXT_PUBLIC_APP_NAME=KesarVadi
NEXT_PUBLIC_RAZORPAY_KEY_ID=rzp_test_xxxxxxxxxxxx
NEXT_PUBLIC_CLOUDINARY_BASE_URL=https://res.cloudinary.com/KesarVadi

# Server-only variables (NOT exposed to browser)
REVALIDATE_SECRET=your_revalidation_secret_here    # For Next.js on-demand ISR revalidation
```

> **Rule:** NEVER put Cloudinary API_KEY or API_SECRET in frontend .env. Only the base URL is public.
> **Rule:** NEVER put RAZORPAY_KEY_SECRET in frontend .env. Only the public Key ID is needed.

---

## 11.3 Variable Usage by Service

| Variable | Go Backend | Next.js (public) | Next.js (server) |
|----------|-----------|------------------|-----------------|
| DB_* | ✅ | ❌ | ❌ |
| REDIS_* | ✅ | ❌ | ❌ |
| JWT_SECRET | ✅ | ❌ | ❌ |
| RAZORPAY_KEY_ID | ✅ | ✅ (NEXT_PUBLIC_) | ❌ |
| RAZORPAY_KEY_SECRET | ✅ | ❌ | ❌ |
| RAZORPAY_WEBHOOK_SECRET | ✅ | ❌ | ❌ |
| CLOUDINARY_CLOUD_NAME | ✅ | ❌ | ❌ |
| CLOUDINARY_API_KEY | ✅ | ❌ | ❌ |
| CLOUDINARY_API_SECRET | ✅ | ❌ | ❌ |
| CLOUDINARY_BASE_URL (display only) | ❌ | ✅ (NEXT_PUBLIC_) | ❌ |
| SMTP_* | ✅ | ❌ | ❌ |
| NEXT_PUBLIC_API_URL | ❌ | ✅ | ✅ |
| REVALIDATE_SECRET | ❌ | ❌ | ✅ |

---

## 11.4 Go Config Loader

```go
// internal/config/config.go
package config

import (
    "fmt"
    "os"
    "strconv"
    "time"
    "github.com/joho/godotenv"
    "github.com/rs/zerolog/log"
)

type Config struct {
    App        AppConfig
    DB         DBConfig
    Redis      RedisConfig
    JWT        JWTConfig
    Razorpay   RazorpayConfig
    Cloudinary CloudinaryConfig
    SMTP       SMTPConfig
    CORS       CORSConfig
    Upload     UploadConfig
}

type AppConfig struct {
    Env         string
    Port        string
    Name        string
    URL         string
    FrontendURL string
}

type DBConfig struct {
    Host            string
    Port            string
    User            string
    Password        string
    Name            string
    SSLMode         string
    DSN             string
    MaxOpenConns    int
    MaxIdleConns    int
    ConnMaxLifetime time.Duration
}

type RedisConfig struct {
    Addr     string
    Password string
    DB       int
    PoolSize int
}

type JWTConfig struct {
    Secret             string
    AccessTokenExpiry  time.Duration
    RefreshTokenExpiry time.Duration
}

type RazorpayConfig struct {
    KeyID         string
    KeySecret     string
    WebhookSecret string
}

type CloudinaryConfig struct {
    CloudName string
    APIKey    string
    APISecret string
    Folder    string
}

type SMTPConfig struct {
    Host      string
    Port      int
    User      string
    Password  string
    FromName  string
    FromEmail string
}

type CORSConfig struct {
    AllowedOrigins string
}

type UploadConfig struct {
    MaxImageSizeMB     int
    MaxVideoSizeMB     int
    MaxVideoDurationSec int
    AllowedImageTypes  string
    AllowedVideoTypes  string
}

func Load() *Config {
    if err := godotenv.Load(); err != nil {
        log.Warn().Msg("No .env file found, using system environment variables")
    }

    maxOpenConns, _ := strconv.Atoi(getEnv("DB_MAX_OPEN_CONNS", "10"))
    maxIdleConns, _ := strconv.Atoi(getEnv("DB_MAX_IDLE_CONNS", "5"))
    connMaxLifetime, _ := strconv.Atoi(getEnv("DB_CONN_MAX_LIFETIME", "300"))
    accessExpiry, _ := time.ParseDuration(getEnv("JWT_ACCESS_TOKEN_EXPIRY", "15m"))
    refreshExpiry, _ := time.ParseDuration(getEnv("JWT_REFRESH_TOKEN_EXPIRY", "168h"))
    smtpPort, _ := strconv.Atoi(getEnv("SMTP_PORT", "587"))
    redisDB, _ := strconv.Atoi(getEnv("REDIS_DB", "0"))
    redisPoolSize, _ := strconv.Atoi(getEnv("REDIS_POOL_SIZE", "10"))
    maxImageMB, _ := strconv.Atoi(getEnv("MAX_IMAGE_UPLOAD_SIZE_MB", "5"))
    maxVideoMB, _ := strconv.Atoi(getEnv("MAX_VIDEO_UPLOAD_SIZE_MB", "50"))
    maxVideoDuration, _ := strconv.Atoi(getEnv("MAX_VIDEO_DURATION_SEC", "120"))

    dbConfig := DBConfig{
        Host:            getEnv("DB_HOST", "localhost"),
        Port:            getEnv("DB_PORT", "5432"),
        User:            getEnv("DB_USER", "KesarVadi"),
        Password:        getEnv("DB_PASSWORD", ""),
        Name:            getEnv("DB_NAME", "KesarVadi"),
        SSLMode:         getEnv("DB_SSLMODE", "disable"),
        MaxOpenConns:    maxOpenConns,
        MaxIdleConns:    maxIdleConns,
        ConnMaxLifetime: time.Duration(connMaxLifetime) * time.Second,
    }
    dbConfig.DSN = fmt.Sprintf(
        "host=%s user=%s password=%s dbname=%s port=%s sslmode=%s",
        dbConfig.Host, dbConfig.User, dbConfig.Password,
        dbConfig.Name, dbConfig.Port, dbConfig.SSLMode,
    )

    return &Config{
        App: AppConfig{
            Env:         getEnv("APP_ENV", "development"),
            Port:        getEnv("APP_PORT", "8080"),
            Name:        getEnv("APP_NAME", "KesarVadi"),
            URL:         getEnv("APP_URL", "http://localhost"),
            FrontendURL: getEnv("FRONTEND_URL", "http://localhost:3000"),
        },
        DB: dbConfig,
        Redis: RedisConfig{
            Addr:     getEnv("REDIS_ADDR", "localhost:6379"),
            Password: getEnv("REDIS_PASSWORD", ""),
            DB:       redisDB,
            PoolSize: redisPoolSize,
        },
        JWT: JWTConfig{
            Secret:             getEnv("JWT_SECRET", ""),
            AccessTokenExpiry:  accessExpiry,
            RefreshTokenExpiry: refreshExpiry,
        },
        Razorpay: RazorpayConfig{
            KeyID:         getEnv("RAZORPAY_KEY_ID", ""),
            KeySecret:     getEnv("RAZORPAY_KEY_SECRET", ""),
            WebhookSecret: getEnv("RAZORPAY_WEBHOOK_SECRET", ""),
        },
        Cloudinary: CloudinaryConfig{
            CloudName: getEnv("CLOUDINARY_CLOUD_NAME", ""),
            APIKey:    getEnv("CLOUDINARY_API_KEY", ""),
            APISecret: getEnv("CLOUDINARY_API_SECRET", ""),
            Folder:    getEnv("CLOUDINARY_FOLDER", "KesarVadi"),
        },
        SMTP: SMTPConfig{
            Host:      getEnv("SMTP_HOST", ""),
            Port:      smtpPort,
            User:      getEnv("SMTP_USER", ""),
            Password:  getEnv("SMTP_PASSWORD", ""),
            FromName:  getEnv("SMTP_FROM_NAME", "KesarVadi"),
            FromEmail: getEnv("SMTP_FROM_EMAIL", ""),
        },
        CORS: CORSConfig{
            AllowedOrigins: getEnv("CORS_ALLOWED_ORIGINS", "http://localhost:3000"),
        },
        Upload: UploadConfig{
            MaxImageSizeMB:      maxImageMB,
            MaxVideoSizeMB:      maxVideoMB,
            MaxVideoDurationSec: maxVideoDuration,
            AllowedImageTypes:   getEnv("ALLOWED_IMAGE_TYPES", "image/jpeg,image/png,image/webp"),
            AllowedVideoTypes:   getEnv("ALLOWED_VIDEO_TYPES", "video/mp4,video/quicktime,video/webm"),
        },
    }
}

func getEnv(key, fallback string) string {
    if value, exists := os.LookupEnv(key); exists && value != "" {
        return value
    }
    return fallback
}
```

---

## 11.5 Generating Secrets

```bash
# JWT Secret (64 hex characters)
openssl rand -hex 32

# Redis password
openssl rand -base64 32

# Database password
openssl rand -base64 24

# REVALIDATE_SECRET (for Next.js ISR)
openssl rand -hex 16
```

---

## 11.6 Environment Differences

| Variable | Development | Production |
|----------|-------------|------------|
| APP_ENV | development | production |
| GIN_MODE | debug | release |
| DB_SSLMODE | disable | require |
| DB_HOST | db (Docker) | db (Docker) |
| LOG_LEVEL | debug | warn |
| LOG_FORMAT | text | json |
| CORS_ALLOWED_ORIGINS | http://localhost:3000 | https://KesarVadi.com |
| RAZORPAY_KEY_ID | rzp_test_xxx | rzp_live_xxx |
| RAZORPAY_KEY_SECRET | test secret | live secret |
| NEXT_PUBLIC_API_URL | http://localhost:8080/api/v1 | https://KesarVadi.com/api/v1 |
| NEXT_PUBLIC_RAZORPAY_KEY_ID | rzp_test_xxx | rzp_live_xxx |

---

*Next: [12 — Testing Strategy →](./12_TESTING_STRATEGY.md)*
