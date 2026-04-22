# Task Breakdown Process

## ขั้นตอน
1. วิเคราะห์ feature → ระบุ layers ที่เกี่ยวข้อง
2. ดู flow file ถ้า feature ข้าม service
3. แตก task ย่อยตาม layer และ dependency
4. ประเมิน story points
5. ส่งให้ Jira MCP สร้าง Epic + Stories

## Task Categories และ Story Points
| Category | ตัวอย่าง | Points |
|----------|---------|--------|
| UI Component | สร้าง/แก้ component | 1-2 |
| Page | สร้างหน้าใหม่ | 2-3 |
| API Integration | เชื่อม frontend กับ API | 2-3 |
| Service Logic | business logic ใน service | 2-5 |
| DB Migration | เพิ่ม/แก้ Prisma schema | 1-3 |
| Orchestration | เพิ่ม route หรือ middleware | 1-3 |
| New Service | สร้าง microservice ใหม่ | 5-8 |

## ลำดับ Dependency มาตรฐาน
1. DB migration (ถ้ามี)
2. Backend service logic
3. Backend route / orchestration
4. Frontend API integration
5. Frontend UI

## เมื่อส่งให้ Jira MCP ระบุ
- Epic name = ชื่อ feature
- Story title = [Layer] [Action] [Object]
- Story points ตามตาราง
- Link: "blocked by" task ที่ต้องทำก่อน
- Label: consumer-fe / admin-fe / backend / db / migration / new-service
