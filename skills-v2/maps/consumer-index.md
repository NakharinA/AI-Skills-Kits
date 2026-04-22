# Consumer Frontend - Page Index

## Routing Rules
- "หน้าแรก / landing / banner / hero" → maps/pages/consumer-home.md
- "สินค้า / รายการสินค้า / ค้นหา / filter / category" → maps/pages/consumer-product.md
- "ตะกร้า / cart" → maps/pages/consumer-cart.md
- "checkout / ชำระเงิน / สั่งซื้อ" → maps/pages/consumer-checkout.md
- "บัญชี / profile / ประวัติ order / การตั้งค่า" → maps/pages/consumer-account.md
- "login / logout / สมัครสมาชิก / forgot password" → maps/pages/consumer-auth.md

## Shared ข้ามทุกหน้า
- Layout wrapper: components/layout/ConsumerLayout.tsx
- Design system: components/ui/
- API client: services/api.ts
- Global types: types/consumer.ts

## Tech
Next.js 14 App Router, Tailwind, [state management]
