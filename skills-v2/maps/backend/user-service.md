# User Service

## Location
[path/to/user-service/]

## Routes
| Method | Path | หน้าที่ | Auth |
|--------|------|---------|------|
| GET | /users/me | ดู profile ตัวเอง | user |
| PATCH | /users/me | แก้ profile | user |
| GET | /users/:id | ดู user (admin) | admin |
| PATCH | /users/:id/role | เปลี่ยน role | admin |

## Business Rules
- [กฎสำคัญเกี่ยวกับ user]

## Files สำคัญ
- routes/user.routes.ts
- services/user.service.ts
