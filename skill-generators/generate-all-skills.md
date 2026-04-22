# Skill Generator: Master Orchestrator

## Purpose
รัน skill generators ทั้งหมดในครั้งเดียว สำหรับ project ที่มีทั้ง NuxtJS + NestJS + Prisma

## Trigger
ใช้เมื่อได้รับคำสั่งเช่น:
- "generate skills จาก repo ทั้งหมด"
- "สร้าง skill ให้โปรเจค"
- "อ่าน codebase แล้วสร้าง skill ทุกอย่าง"

---

## Step 1 — ระบุ Repo Structure

```
ก่อนรันอะไรก็ตาม ให้อ่านโครงสร้างก่อน:

ถาม user หรืออ่าน root directory เพื่อหา:
- repo ที่มี nuxt.config.ts หรือ nuxt.config.js → consumer-frontend หรือ admin-frontend
- repo ที่มี nest-cli.json หรือ @nestjs/core ใน package.json → backend service
- repo ที่มี prisma/schema.prisma → schema source

โครงสร้างที่เป็นไปได้:
A. Monorepo: ทุกอย่างอยู่ใน repo เดียว
   apps/consumer-frontend/
   apps/admin-frontend/
   apps/[service-name]/
   prisma/

B. Multi-repo: แต่ละส่วนอยู่คนละ repo
   → ต้องระบุ path หรือ fetch แต่ละ repo แยก

C. Hybrid: frontend รวมกัน, backend แยก service
```

---

## Step 2 — กำหนด Prefix

```
ถามหรืออนุมานจากชื่อ repo/folder:

- consumer frontend repo → prefix: "consumer"
- admin frontend repo → prefix: "admin"
- backend service → ใช้ชื่อ service จริง (เช่น "order", "user")

ถ้าไม่แน่ใจ → ถาม user ก่อน
```

---

## Step 3 — รัน Generators ตามลำดับ

```
ลำดับที่แนะนำ (เพราะ schema ต้องรู้ก่อน):

1. generate-prisma-skills.md
   → สร้าง schema/data-models.md ก่อน
   → เพราะ NestJS skill จะ reference model names

2. generate-nestjs-skills.md (สำหรับแต่ละ backend service)
   → สร้าง maps/backend-index.md
   → สร้าง maps/backend/[service]-service.md
   → สร้าง maps/flows/[flow]-flow.md

3. generate-nuxtjs-skills.md (สำหรับแต่ละ frontend)
   → สร้าง maps/[prefix]-index.md
   → สร้าง maps/pages/[prefix]-[group].md

4. สร้าง INDEX.md สุดท้าย
   → รวม paths ทั้งหมดที่สร้างมา
```

---

## Step 4 — สร้าง INDEX.md

หลังรัน generators ทั้งหมดแล้ว สร้าง INDEX.md:

```markdown
# Project Skill Index

## Decision Rule
1. อ่าน request → ระบุว่าเกี่ยวกับส่วนไหน
2. Fetch index ของส่วนนั้นก่อนเสมอ
3. ให้ index บอกว่าต้อง fetch ไฟล์ไหนต่อ
4. Fetch process/task-breakdown.md เสมอเมื่อต้องแตก task
5. Fetch schema/data-models.md เฉพาะเมื่อ feature แตะ DB

## Maps
[list ทุก index file ที่สร้าง]
- maps/consumer-index.md → [ชื่อ app] consumer frontend
- maps/admin-index.md → [ชื่อ app] admin frontend
- maps/backend-index.md → backend services และ flows

## Process
- process/task-breakdown.md → วิธีแตก feature เป็น tasks + ส่ง Jira MCP

## Schema
- schema/data-models.md → Prisma models (โหลดเฉพาะเมื่อแตะ DB)
```

---

## Step 5 — Final Report

```
✅ Skill Generation Complete

📁 ไฟล์ที่สร้างทั้งหมด:
[list ทุกไฟล์พร้อม path]

📊 สรุป:
- Frontend skill files: [X] ไฟล์
- Backend service files: [X] ไฟล์
- Flow files: [X] ไฟล์
- Schema files: [X] ไฟล์
- Total: [X] ไฟล์

⚠️  สิ่งที่ต้องทำต่อ (manual):
[รวม warnings จากทุก generator]

🔄 ควร Re-generate เมื่อ:
- เพิ่ม pages หรือ routes ใหม่
- เพิ่ม NestJS module ใหม่
- แก้ Prisma schema (เพิ่ม model หรือ enum)
- เพิ่ม cross-service flow ใหม่
```
