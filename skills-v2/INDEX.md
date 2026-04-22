# Project Skill Index

## Decision Rule
1. อ่าน request → ระบุว่าเกี่ยวกับส่วนไหน
2. Fetch index ของส่วนนั้นก่อนเสมอ (ไม่ fetch detail ตรงๆ)
3. ให้ index บอกว่าต้อง fetch ไฟล์ไหนต่อ
4. Fetch process/task-breakdown.md เสมอเมื่อต้องแตก task
5. Fetch schema/data-models.md เฉพาะเมื่อ feature แตะ DB

## Maps
- maps/consumer-index.md → routing ของ consumer frontend
- maps/admin-index.md → routing ของ admin frontend
- maps/backend-index.md → routing ของ backend services และ flows

## Process
- process/task-breakdown.md → วิธีแตก feature เป็น tasks + ส่ง Jira MCP

## Schema
- schema/data-models.md → Prisma models (โหลดเฉพาะเมื่อแตะ DB)
