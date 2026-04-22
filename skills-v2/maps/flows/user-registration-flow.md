# User Registration Flow

## Overview
สมัครสมาชิก → สร้าง account → ส่ง verify email → user verify → activate account

## Flow
```
Client
  → [1] auth-service: validate email ไม่ซ้ำ + hash password
  → [2] user-service: สร้าง user (status = UNVERIFIED)
  → [3] notification-service: ส่ง verify email (async)
  → [4] auth-service: รับ verify token → activate user
  → [5] user-service: อัปเดต status = ACTIVE
```

## Error & Rollback Matrix
| ล้มเหลวที่ step | Rollback |
|----------------|---------|
| Step 1 | return error ทันที ไม่ต้อง rollback |
| Step 2 | return error |
| Step 3 | log + retry async user ยัง UNVERIFIED |
| Step 4 | return invalid token error |

## Business Rules
- Verify token expire ใน [X ชั่วโมง]
- UNVERIFIED user login ไม่ได้

## Service Files ที่เกี่ยว
- maps/backend/auth-service.md
- maps/backend/user-service.md
