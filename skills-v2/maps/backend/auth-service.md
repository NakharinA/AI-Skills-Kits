# Auth Service

## Location
[path/to/auth-service/]

## Routes
| Method | Path | หน้าที่ | Auth |
|--------|------|---------|------|
| POST | /auth/login | Login, return JWT | - |
| POST | /auth/logout | Invalidate token | user |
| POST | /auth/refresh | Refresh JWT | user |
| POST | /auth/verify-email | Verify email token | - |

## Business Rules
- JWT expire: [ระยะเวลา]
- Refresh token strategy: [วิธีที่ใช้]
- Password hashing: [bcrypt / argon2]

## Files สำคัญ
- routes/auth.routes.ts
- services/auth.service.ts
- middleware/jwt.middleware.ts
