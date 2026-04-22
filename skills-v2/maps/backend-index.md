# Backend - Service & Flow Index

## กฎการเลือก
- Feature ข้าม 2+ services หรือมี rollback logic → โหลด flow file ก่อน
- Feature แตะ service เดียวแน่ๆ → โหลด service file ตรงๆ

## Flows (cross-service)
- "checkout / สั่งซื้อ / ชำระเงิน" → maps/flows/checkout-flow.md
- "สมัครสมาชิก / verify email / registration" → maps/flows/user-registration-flow.md
- "ยกเลิก order / คืนเงิน / refund" → maps/flows/order-cancellation-flow.md

## Services (single service)
- "login / logout / token / JWT / permission" → maps/backend/auth-service.md
- "user profile / บัญชี / role" → maps/backend/user-service.md
- "สินค้า / product / category / inventory / stock" → maps/backend/product-service.md
- "order / ออเดอร์" → maps/backend/order-service.md

## Orchestration Layer
- Entry point: [gateway/index.ts หรือ path จริง]
- Pattern: [API Gateway / BFF / Direct]
- Auth: JWT validate ที่ [gateway / แต่ละ service]
- Inter-service: [REST / gRPC / event]
- Response format: { data, error, meta }
