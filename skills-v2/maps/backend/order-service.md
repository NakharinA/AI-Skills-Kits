# Order Service

## Location
[path/to/order-service/]

## Routes
| Method | Path | หน้าที่ | Auth |
|--------|------|---------|------|
| POST | /orders | สร้าง order | user |
| GET | /orders/:id | ดู order | owner/admin |
| PATCH | /orders/:id/status | อัปเดต status | admin |
| POST | /orders/:id/cancel | ยกเลิก order | owner |

## Business Rules
- Cancel ได้เฉพาะ status = PENDING หรือ PROCESSING
- Status flow: PENDING → PROCESSING → CONFIRMED → COMPLETED

## Calls ไป Service อื่น
- product-service: reserve/release stock
- user-service: ดึง shipping address

## Files สำคัญ
- routes/order.routes.ts
- services/order.service.ts
