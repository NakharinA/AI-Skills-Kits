# Admin Frontend - Page Index

## Routing Rules
- "dashboard / overview / summary" → maps/pages/admin-dashboard.md
- "จัดการ user / สมาชิก / role / permission" → maps/pages/admin-users.md
- "จัดการสินค้า / product / inventory / stock" → maps/pages/admin-products.md
- "จัดการ order / ออเดอร์ / การสั่งซื้อ" → maps/pages/admin-orders.md
- "ตั้งค่า / settings / configuration" → maps/pages/admin-settings.md

## Shared ข้ามทุกหน้า
- Layout: components/layout/AdminLayout.tsx
- Data tables: components/tables/
- Forms: components/forms/
- API client: services/admin-api.ts
- Auth guard: middleware.ts

## Tech
Next.js 14 App Router, Tailwind, [state management]
