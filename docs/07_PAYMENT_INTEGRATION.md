# 07 — Razorpay Payment Integration

> SDK: razorpay-go/v2 (Backend) + Checkout.js (Frontend, loaded from Razorpay CDN)
> Supports: UPI, Credit/Debit Cards, Net Banking, Wallets
> Currency: INR only — amounts always in **paise** (Rs 1.00 = 100 paise)
> **SSOT scope:** This doc is authoritative for payment integration code.
> **Business rules:** See [00_INDEX.md CANONICAL RULES](./00_INDEX.md#canonical-rules--single-source-of-truth).

---

## 7.1 Payment Flow — Complete Sequence

```
BROWSER          NEXT.JS         GO BACKEND         RAZORPAY
   │                │                 │                 │
   │ 1. Click       │                 │                 │
   │ "Place Order"  │                 │                 │
   ├───────────────▶│                 │                 │
   │                │ 2. POST /orders │                 │
   │                ├────────────────▶│                 │
   │                │                 │ Validate cart,  │
   │                │                 │ stock           │
   │                │                 │ Create Order    │
   │                │                 │ (status=pending)│
   │                │ 3. {order_id}   │                 │
   │                │◀────────────────┤                 │
   │                │                 │                 │
   │                │ 4. POST         │                 │
   │                │ /orders/create- │                 │
   │                │ payment         │                 │
   │                ├────────────────▶│                 │
   │                │                 │ 5. Create       │
   │                │                 │ Razorpay Order  │
   │                │                 ├────────────────▶│
   │                │                 │ 6. razorpay_    │
   │                │                 │ order_id        │
   │                │                 │◀────────────────┤
   │                │ 7. {razorpay_   │                 │
   │                │ order_id+key_id}│                 │
   │                │◀────────────────┤                 │
   │                │                 │                 │
   │ 8. Open        │                 │                 │
   │ Razorpay Modal │                 │                 │
   │◀───────────────┤                 │                 │
   │                │                 │                 │
   │ 9. User pays   │                 │                 │
   ├────────────────┼─────────────────┼────────────────▶│
   │                │                 │                 │
   │                │                 │ 10. WEBHOOK     │
   │                │                 │ POST /webhooks  │
   │                │                 │ /razorpay       │
   │                │                 │◀────────────────┤
   │                │                 │ Verify HMAC sig │
   │                │                 │ Update payment  │
   │                │                 │ Update order    │
   │                │                 │ Deduct stock    │
   │                │                 │ Clear cart      │
   │                │                 │ Send email      │
   │                │                 │ Return 200 OK   │
   │                │                 ├────────────────▶│
   │                │                 │                 │
   │ 11. Razorpay   │                 │                 │
   │ returns        │                 │                 │
   │ {payment_id,   │                 │                 │
   │  signature}    │                 │                 │
   │ to handler fn  │                 │                 │
   │                │                 │                 │
   │ 12. Frontend   │                 │                 │
   │ calls verify   │                 │                 │
   ├───────────────▶│ POST /orders/   │                 │
   │                │ verify-payment  │                 │
   │                ├────────────────▶│                 │
   │                │                 │ Verify signature│
   │                │ 13. {confirmed} │                 │
   │                │◀────────────────┤                 │
   │                │                 │                 │
   │ 14. Redirect   │                 │                 │
   │ to success page│                 │                 │
   │◀───────────────┤                 │                 │
```

---

## 7.2 Razorpay Setup Checklist

1. Create account at https://dashboard.razorpay.com
2. Get API keys: Settings → API Keys → Generate Key
3. Set up Webhook: Settings → Webhooks → Add new webhook URL
   - URL: `https://yourdomain.com/api/v1/webhooks/razorpay`
   - Events to subscribe: `payment.authorized`, `payment.captured`, `payment.failed`, `order.paid`, `refund.processed`
4. Copy the Webhook Secret shown on webhook creation
5. Enable Auto-Capture in Settings (so payments are captured automatically)

---

## 7.3 Backend Implementation (Go)

### Payment Service

```go
// internal/service/payment_service.go
package service

import (
    "crypto/hmac"
    "crypto/sha256"
    "encoding/hex"
    "fmt"
    razorpay "github.com/razorpay/razorpay-go/v2"
)

type PaymentService struct {
    client        *razorpay.Client
    webhookSecret string
    keySecret     string
    orderRepo     repository.OrderRepository
    paymentRepo   repository.PaymentRepository
    productRepo   repository.ProductRepository
    cartRepo      repository.CartRepository
    emailSvc      *EmailService
}

func NewPaymentService(cfg config.RazorpayConfig, repos ...) *PaymentService {
    client := razorpay.NewClient(cfg.KeyID, cfg.KeySecret)
    return &PaymentService{
        client:        client,
        webhookSecret: cfg.WebhookSecret,
        keySecret:     cfg.KeySecret,
        // ... inject repos and services
    }
}
```

### Create Razorpay Order

```go
func (s *PaymentService) CreateRazorpayOrder(orderID uuid.UUID) (*dto.PaymentOrderResponse, error) {
    order, err := s.orderRepo.GetByID(orderID)
    if err != nil {
        return nil, fmt.Errorf("order not found: %w", err)
    }
    if order.Status != "pending" {
        return nil, fmt.Errorf("order is not in pending state")
    }

    // order.TotalAmount is already in paise (see RULE 2 in 00_INDEX)
    amountInPaise := int(order.TotalAmount)

    razorpayOrderData := map[string]interface{}{
        "amount":   amountInPaise,
        "currency": "INR",
        "receipt":  order.OrderNumber,
        "notes": map[string]interface{}{
            "order_id":       order.ID.String(),
            "customer_email": order.User.Email,
        },
    }

    rzpOrder, err := s.client.Order.Create(razorpayOrderData, nil)
    if err != nil {
        return nil, fmt.Errorf("razorpay order creation failed: %w", err)
    }

    razorpayOrderID := rzpOrder["id"].(string)

    // Save payment record with status=created
    payment := &models.Payment{
        OrderID:         order.ID,
        RazorpayOrderID: razorpayOrderID,
        Amount:          order.TotalAmount,
        Currency:        "INR",
        Status:          "created",
    }
    if err := s.paymentRepo.Create(payment); err != nil {
        return nil, fmt.Errorf("failed to save payment record: %w", err)
    }

    return &dto.PaymentOrderResponse{
        RazorpayOrderID: razorpayOrderID,
        RazorpayKeyID:   s.client.Auth.Key,
        Amount:          amountInPaise,
        Currency:        "INR",
        OrderID:         order.ID,
    }, nil
}
```

### Verify Payment Signature (Frontend callback verification)

```go
func (s *PaymentService) VerifyPayment(req *dto.VerifyPaymentRequest) error {
    // Signature = HMAC-SHA256(razorpay_order_id + "|" + razorpay_payment_id, key_secret)
    data := req.RazorpayOrderID + "|" + req.RazorpayPaymentID
    h := hmac.New(sha256.New, []byte(s.keySecret))
    h.Write([]byte(data))
    expectedSig := hex.EncodeToString(h.Sum(nil))

    if expectedSig != req.RazorpaySignature {
        return fmt.Errorf("payment signature verification failed")
    }

    // Update payment status
    err := s.paymentRepo.UpdateByRazorpayOrderID(req.RazorpayOrderID, map[string]interface{}{
        "razorpay_pay_id":    req.RazorpayPaymentID,
        "razorpay_signature": req.RazorpaySignature,
        "status":             "captured",
    })
    if err != nil {
        return fmt.Errorf("failed to update payment: %w", err)
    }

    // Update order status to confirmed
    payment, _ := s.paymentRepo.GetByRazorpayOrderID(req.RazorpayOrderID)
    return s.orderRepo.UpdateStatus(payment.OrderID, "confirmed")
    // Note: stock deduction and cart clearing are done by webhook handler, not here.
    // The verify-payment endpoint just confirms the signature and updates DB status.
}
```

### Webhook Handler

```go
// internal/handler/webhook_handler.go
func (h *WebhookHandler) Razorpay(c *gin.Context) {
    // Read raw body BEFORE any parsing
    body, err := io.ReadAll(c.Request.Body)
    if err != nil {
        c.JSON(400, gin.H{"error": "failed to read body"})
        return
    }

    // Verify HMAC-SHA256 webhook signature
    webhookSig := c.GetHeader("X-Razorpay-Signature")
    mac := hmac.New(sha256.New, []byte(h.webhookSecret))
    mac.Write(body)
    expectedSig := hex.EncodeToString(mac.Sum(nil))

    if !hmac.Equal([]byte(expectedSig), []byte(webhookSig)) {
        c.JSON(401, gin.H{"error": "invalid webhook signature"})
        return
    }

    // Parse event
    var event map[string]interface{}
    json.Unmarshal(body, &event)
    eventType := event["event"].(string)

    switch eventType {
    case "payment.captured", "order.paid":
        // Idempotency: skip if this razorpay_payment_id is already processed.
        // Use a Redis SET NX with 24h TTL keyed on the payment id.
        rzpPayID := extractPaymentID(event)
        if rzpPayID != "" {
            ok, _ := h.rdb.SetNX(c, "webhook:processed:"+rzpPayID, "1", 24*time.Hour).Result()
            if !ok {
                c.JSON(200, gin.H{"status": "already_processed"})
                return
            }
        }
        h.handlePaymentCaptured(event)
        // Inside a single DB transaction, this handler:
        // 1. Locks the payment row FOR UPDATE; if status is already "captured", returns (idempotent).
        // 2. Updates payment.status = "captured" and stores razorpay_payment_id + signature.
        // 3. Updates order.status = "confirmed".
        // 4. Deducts stock atomically per item:
        //      UPDATE products SET stock_quantity = stock_quantity - qty
        //      WHERE id=? AND stock_quantity >= qty
        //    If 0 rows affected on any item, log ERROR with order_id (payment was captured but stock
        //    insufficient — admin must manually reconcile; do NOT fail the webhook).
        // 5. Clears user's DB cart for that user.
        // 6. Enqueues an order-confirmation email job (Asynq queue) — NEVER sends synchronously
        //    because SMTP latency can exceed Razorpay's 5s webhook timeout.

    case "payment.failed":
        h.handlePaymentFailed(event)
        // Updates payment status to "failed". Order remains "pending" (user can retry).

    case "refund.processed":
        h.handleRefundProcessed(event)
        // Updates payment.refund_status to "full" or "partial".
        // Updates the linked return_request.status → "refunded" and order.status → "refunded".
    }

    // ALWAYS return 200 to Razorpay, even on errors
    // Otherwise Razorpay will retry the webhook
    c.JSON(200, gin.H{"status": "ok"})
}
```

### Process Refund (Triggered by Return Request Approval)

```go
// Called ONLY when admin approves a return request. No direct admin refund exists.
// All refunds flow through: Customer submits return request → Admin reviews → Admin approves → refund triggered.
// If admin is not satisfied with proof, they can contact customer via call, otherwise approve directly.
func (s *PaymentService) ProcessRefundForReturnRequest(returnRequestID uuid.UUID) error {
    returnReq, err := s.returnRequestRepo.GetByID(returnRequestID)
    if err != nil {
        return fmt.Errorf("return request not found: %w", err)
    }
    if returnReq.Status != "approved" {
        return fmt.Errorf("return request must be approved before refund")
    }

    order, _ := s.orderRepo.GetByID(returnReq.OrderID)
    payment, err := s.paymentRepo.GetByOrderID(order.ID)
    if err != nil {
        return fmt.Errorf("payment not found: %w", err)
    }
    if payment.RazorpayPayID == "" {
        return fmt.Errorf("no razorpay payment ID to refund")
    }

    // Calculate refund amount in paise from the approved return request items
    var refundAmount int64
    for _, item := range returnReq.Items {
        refundAmount += item.OrderItem.Total
    }
    if refundAmount == 0 {
        return fmt.Errorf("no refundable items in this return request")
    }

    amountInPaise := int(refundAmount)
    refundData := map[string]interface{}{
        "amount": amountInPaise,
        "speed":  "normal", // 5-7 business days
        "notes": map[string]interface{}{
            "reason":            returnReq.Reason,
            "return_request_id": returnReq.ID.String(),
        },
    }

    refund, err := s.client.Payment.Refund(payment.RazorpayPayID, amountInPaise, refundData, nil)
    if err != nil {
        return fmt.Errorf("refund failed: %w", err)
    }

    refundStatus := "full"
    if refundAmount < order.TotalAmount {
        refundStatus = "partial" // some items were not included in return request
    }

    s.paymentRepo.UpdateByOrderID(order.ID, map[string]interface{}{
        "refund_id":     refund["id"],
        "refund_amount": refundAmount,
        "refund_status": refundStatus,
    })

    // Update return request status to refunded
    s.returnRequestRepo.UpdateStatus(returnRequestID, "refunded")
    s.orderRepo.UpdateStatus(order.ID, "refunded")
    return nil
}
```

> **IMPORTANT:** There is NO direct admin refund endpoint. ALL refunds go through the return request flow. See [00_INDEX RULE 6](./00_INDEX.md#rule-6--return-request-flow-uniform--no-direct-admin-refund) for the full sequence.

---

## 7.4 Frontend Implementation (Next.js)

### Load Razorpay Script

```typescript
// src/lib/razorpay.ts
export function loadRazorpayScript(): Promise<boolean> {
  return new Promise((resolve) => {
    if (document.getElementById('razorpay-script')) {
      resolve(true)
      return
    }
    const script = document.createElement('script')
    script.id = 'razorpay-script'
    script.src = 'https://checkout.razorpay.com/v1/checkout.js'
    script.onload = () => resolve(true)
    script.onerror = () => resolve(false)
    document.body.appendChild(script)
  })
}
```

### Razorpay Payment Button Component

```tsx
// src/components/checkout/RazorpayButton.tsx
'use client'

import { useState } from 'react'
import { useRouter } from 'next/navigation'
import toast from 'react-hot-toast'
import { loadRazorpayScript } from '@/lib/razorpay'
import api from '@/lib/api'
import { useAuthStore } from '@/store/authStore'

declare global {
  interface Window { Razorpay: any }
}

interface RazorpayButtonProps {
  orderId: string
  amount: number // in rupees (display only)
}

export default function RazorpayButton({ orderId, amount }: RazorpayButtonProps) {
  const [loading, setLoading] = useState(false)
  const { user } = useAuthStore()
  const router = useRouter()

  const handlePayment = async () => {
    setLoading(true)

    const loaded = await loadRazorpayScript()
    if (!loaded) {
      toast.error('Failed to load payment gateway. Check your internet connection.')
      setLoading(false)
      return
    }

    try {
      // Step 1: Create Razorpay order via our Go backend
      const { data } = await api.post('/orders/create-payment', { order_id: orderId })
      const paymentData = data.data

      // Step 2: Open Razorpay Checkout modal
      const options = {
        key: paymentData.razorpay_key_id,
        amount: paymentData.amount,       // in paise
        currency: paymentData.currency,
        name: 'KesarVadi',
        description: 'Fresh Fruits, Plants & Seeds',
        image: '/logo.svg',
        order_id: paymentData.razorpay_order_id,
        prefill: {
          name: `${user?.first_name} ${user?.last_name}`,
          email: user?.email,
        },
        theme: { color: '#16a34a' }, // primary-600 green
        handler: async (response: any) => {
          // Step 3: Verify payment on our backend
          try {
            await api.post('/orders/verify-payment', {
              order_id: orderId,
              razorpay_order_id: response.razorpay_order_id,
              razorpay_payment_id: response.razorpay_payment_id,
              razorpay_signature: response.razorpay_signature,
            })
            toast.success('Payment successful!')
            router.push(`/orders/success?order_id=${orderId}`)
          } catch {
            toast.error('Payment verification failed. Please contact support.')
          }
        },
        modal: {
          ondismiss: () => {
            toast.error('Payment cancelled')
            setLoading(false)
          },
        },
      }

      const rzp = new window.Razorpay(options)
      rzp.on('payment.failed', (response: any) => {
        toast.error(`Payment failed: ${response.error.description}`)
        setLoading(false)
      })
      rzp.open()
    } catch (error) {
      toast.error('Failed to initialize payment. Please try again.')
      setLoading(false)
    }
  }

  return (
    <button
      onClick={handlePayment}
      disabled={loading}
      className="w-full bg-primary-600 hover:bg-primary-700 disabled:opacity-50
                 text-white font-semibold text-lg py-3 px-6 rounded-lg
                 transition-colors duration-200 cursor-pointer"
    >
      {loading ? 'Processing...' : `Pay ₹${amount.toFixed(2)}`}
    </button>
  )
}
```

---

## 7.5 Test Cards for Development

| Card Type | Number | CVV | Expiry |
|-----------|--------|-----|--------|
| Mastercard (success) | 5267 3181 8797 5449 | Any 3 digits | Any future date |
| Visa (success) | 4111 1111 1111 1111 | Any 3 digits | Any future date |
| Mastercard (fail) | 5105 1051 0510 5100 | Any 3 digits | Any future date |

**Test UPI ID:** `success@razorpay` (always succeeds)

---

## 7.6 Payment Status State Machine

```
CREATED
   │
   ▼
AUTHORIZED  (Razorpay authorized the payment)
   │
   ├──▶ CAPTURED  (Payment completed — webhook: payment.captured)
   │         │
   │         └──▶ REFUNDED  (Full or partial refund)
   │
   └──▶ FAILED  (Payment failed — webhook: payment.failed)
```

**Order Status parallel:**
```
delivery orders:    pending → confirmed → processing → shipped → delivered
self_pickup orders: pending → confirmed → processing → ready_for_pickup → picked_up
both can:           → cancelled | → refunded
```
- Cancellation: possible any time for self-pickup and before shipping in case of delivery.

---

## 7.7 Important Rules

1. **Amount always in paise:** Monetary fields are stored as `int64` paise. Pass directly to Razorpay API without multiplication.
2. **Enable Auto-Capture:** In Razorpay Dashboard settings — otherwise payments stay in "authorized" state.
3. **Webhook is source of truth:** Stock deduction and cart clearing happen only in webhook handler, not in verify-payment.
4. **Idempotency (mandatory):** Webhook handler MUST check `webhook:processed:{razorpay_payment_id}` Redis key (SET NX, 24h TTL) before processing. Razorpay retries webhooks on non-2xx and may also send duplicates. The DB transaction must also `SELECT ... FOR UPDATE` the payment row and skip if already `captured`.
5. **Always return 200 to webhook:** Even on processing errors. Errors are logged with the event payload to a `webhook_errors` log stream for manual reconciliation. Returning non-200 causes Razorpay retries that compound the problem.
6. **Async email:** Order confirmation emails are enqueued as a background job (Asynq, see Doc 13), never sent in the webhook request path. SMTP can take >5s and Razorpay's webhook timeout is 5s.
7. **PCI Compliance:** Razorpay Checkout.js handles all card data — Go backend and Next.js never touch card numbers.
8. **Test vs Live keys:** `rzp_test_*` for development, `rzp_live_*` for production.
9. **Refund transaction:** `ProcessRefundForReturnRequest` must run inside a DB transaction that locks `payments` and `return_requests` rows FOR UPDATE before calling Razorpay. On Razorpay error, ROLLBACK and surface the error to the admin UI — do NOT mark the return as refunded.
---

*Next: [08 — Redis Caching Strategy →](./08_REDIS_CACHING.md)*
