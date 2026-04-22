# Checkout Flow

## Overview
User กด checkout → สร้าง order → reserve stock → เก็บเงิน → confirm → แจ้งเตือน

## Flow
```
Client
  → [1] order-service: สร้าง order (status = PENDING)
  → [2] product-service: reserve stock
  → [3] payment-service: process payment
  → [4] order-service: confirm (status = CONFIRMED)
  → [5] notification-service: ส่ง email/push (async)
```

## Error & Rollback Matrix
| ล้มเหลวที่ step | Rollback |
|----------------|---------|
| Step 2 | ลบ order draft |
| Step 3 | release stock reserve + ลบ order draft |
| Step 4 | refund + release stock + ลบ order draft |
| Step 5 | log + retry async ไม่ rollback |

## จุดที่แก้บ่อย
- เพิ่ม promo code → แทรกระหว่าง step 2-3
- เปลี่ยน payment gateway → แก้เฉพาะ step 3
- เพิ่ม loyalty points → เพิ่ม step หลัง step 4

## Service Files ที่เกี่ยว
- maps/backend/order-service.md
- maps/backend/product-service.md
