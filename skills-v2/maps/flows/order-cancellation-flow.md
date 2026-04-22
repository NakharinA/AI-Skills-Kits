# Order Cancellation Flow

## Overview
ยกเลิก order → release stock → คืนเงิน → แจ้งเตือน

## Flow
```
Client
  → [1] order-service: validate cancel ได้ (status check)
  → [2] product-service: release stock reserve
  → [3] payment-service: refund (ถ้าชำระแล้ว)
  → [4] order-service: อัปเดต status = CANCELLED
  → [5] notification-service: แจ้ง user (async)
```

## Error & Rollback Matrix
| ล้มเหลวที่ step | Rollback |
|----------------|---------|
| Step 1 | return error (cancel ไม่ได้) |
| Step 2 | retry stock release |
| Step 3 | manual refund queue + alert admin |
| Step 4 | retry + alert |
| Step 5 | log + retry async |

## Business Rules
- Cancel ได้เฉพาะ PENDING หรือ PROCESSING
- Refund SLA: [X วันทำการ]

## Service Files ที่เกี่ยว
- maps/backend/order-service.md
- maps/backend/product-service.md
