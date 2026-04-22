# Product Service

## Location
[path/to/product-service/]

## Routes
| Method | Path | หน้าที่ | Auth |
|--------|------|---------|------|
| GET | /products | รายการสินค้า | - |
| GET | /products/:id | ดูสินค้า | - |
| POST | /products | สร้างสินค้า | admin |
| PATCH | /products/:id | แก้สินค้า | admin |
| DELETE | /products/:id | ลบสินค้า | admin |
| POST | /internal/stock/reserve | Reserve stock | internal |
| POST | /internal/stock/release | Release stock | internal |

## Business Rules
- Internal routes ใช้ service-to-service token เท่านั้น
- Stock reserve จะ expire ใน [X นาที] ถ้าไม่ถูก confirm

## Files สำคัญ
- routes/product.routes.ts
- routes/internal.routes.ts
- services/product.service.ts
- services/stock.service.ts
