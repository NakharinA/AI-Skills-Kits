# Skill Generator: Prisma + PostgreSQL Schema

## Purpose
อ่าน Prisma schema แล้วสร้าง schema/data-models.md ที่กระชับและ agent ใช้งานได้จริง
โดยกรองเฉพาะข้อมูลที่ agent ต้องรู้เพื่อแตก task — ไม่ใช่ copy schema ทั้งหมด

## Trigger
ใช้เมื่อได้รับคำสั่งเช่น:
- "สร้าง skill จาก prisma schema"
- "generate schema skill"
- "อ่าน schema แล้วสร้าง data model map"

---

## Step 1 — อ่านไฟล์ที่เกี่ยว

```
อ่านไฟล์ตามลำดับ:

1. prisma/schema.prisma (หรือ schema/ folder ถ้าแยก)
   → อ่านทั้งหมด

2. prisma/migrations/ (อ่านแค่ชื่อ folder)
   → ดู migration history คร่าวๆ ว่ามีกี่ครั้ง เก่าแค่ไหน

3. .env หรือ .env.example
   → ดู DATABASE_URL pattern (single DB หรือหลาย DB)

4. ถ้ามี seed file: prisma/seed.ts
   → ดูว่า enum values จริงๆ มีอะไรบ้าง
```

---

## Step 2 — วิเคราะห์ Schema

### 2a. จัดกลุ่ม Models

```
จัดกลุ่ม models ตาม domain:

วิธีจัดกลุ่ม:
- Models ที่มี relation ถึงกัน → กลุ่มเดียวกัน
- Models ที่ชื่อ prefix เดียวกัน (OrderItem, OrderStatus) → กลุ่มเดียวกัน
- Junction tables (many-to-many) → รวมกับ model หลักที่เกี่ยว

ตัวอย่างกลุ่ม:
- User domain: User, UserProfile, UserAddress
- Product domain: Product, Category, ProductImage, ProductVariant
- Order domain: Order, OrderItem, OrderStatus
- Payment domain: Payment, PaymentMethod, Refund
```

### 2b. วิเคราะห์แต่ละ Model

```
สำหรับแต่ละ model ดึงข้อมูลต่อไปนี้:

FIELDS ที่ต้องเก็บ (เลือกเฉพาะสำคัญ):
- @id field → primary key strategy
- @unique fields → business identifiers
- Foreign keys → relations
- Enum fields → possible values
- fields ที่มี @default() พิเศษ
- deletedAt → soft delete pattern

FIELDS ที่ไม่ต้องเก็บใน skill:
- createdAt, updatedAt (convention รู้อยู่แล้ว)
- fields ที่เป็น String ธรรมดาที่ชื่อชัดเจน (name, description, etc.)

RELATIONS ที่ต้องระบุ:
- one-to-many: เขียน A → B: one-to-many
- many-to-many: เขียน A ↔ B: many-to-many (via JunctionTable)
- one-to-one: เขียน A — B: one-to-one

BUSINESS LOGIC ที่อ่านได้จาก schema:
- @unique compound → business constraint
- @@index → query pattern ที่ถูกออกแบบมา
- enum values → state machine หรือ type constraints
```

### 2c. ตรวจหา Pattern สำคัญ

```
ค้นหา pattern ต่อไปนี้และระบุใน skill:

1. Soft Delete:
   หา: deletedAt DateTime?
   → ระบุว่า model ไหน soft delete

2. Multi-tenancy:
   หา: tenantId หรือ organizationId ใน models หลัก
   → ระบุว่าเป็น multi-tenant และ field ที่ใช้

3. State Machine:
   หา: enum ที่ชื่อ *Status หรือ *State
   → list values และ transition ที่เดาได้จากชื่อ

4. Audit Trail:
   หา: createdBy, updatedBy, หรือ Log/History models
   → ระบุ pattern

5. Polymorphic Relations:
   หา: [entityType, entityId] compound pattern
   → ระบุ models ที่ใช้

6. Schema แยกหลาย DB:
   หา: datasource db2 หรือ DATABASE_URL_2
   → ระบุว่า models ไหนอยู่ DB ไหน
```

---

## Step 3 — สร้าง Output

### สร้าง schema/data-models.md

```markdown
# Data Models (Prisma + PostgreSQL)

## Database
- Provider: postgresql
- Connection: [single / multiple — ระบุถ้าหลาย DB]
- Soft Delete: [models ที่ใช้ soft delete]

## Domain Groups

### [Domain Name] (เช่น User, Product, Order)
[เขียนเฉพาะ models และ fields สำคัญ]

\`\`\`prisma
model [ModelName] {
  [id field]
  [unique fields]
  [enum fields พร้อม enum definition]
  [foreign keys]
  [fields พิเศษที่มี @default ไม่ธรรมดา]
  [deletedAt ถ้ามี]
}

enum [EnumName] {
  [values]
}
\`\`\`

### [Domain ถัดไป]
...

## Relations Summary
[เขียนเป็น bullet ไม่ใช่ Prisma syntax]
- [Model A] → [Model B]: one-to-many
- [Model A] ↔ [Model B]: many-to-many (via [Junction])
- [Model A] — [Model B]: one-to-one

## Patterns
[เฉพาะ patterns ที่พบจริง]
- Soft Delete: [list models]
- State Machines: [list enums พร้อม values]
- Audit: [ถ้ามี]
- Multi-tenant: [ถ้ามี — field ที่ใช้]

## Conventions
[เขียนเฉพาะที่ต่างจาก default]
- ID: [cuid / uuid / autoincrement]
- Timestamps: [มี/ไม่มีทุก model]
- [convention อื่นที่พบ]

## Migration Commands
\`\`\`bash
npx prisma migrate dev --name [feature-name]
npx prisma generate
npx prisma studio  # ดู data
\`\`\`

## ⚠️ Fields ที่ต้องระวัง
[list fields หรือ relations ที่อาจสร้าง confusion]
- [เช่น: Order.status เป็น String ไม่ใช่ Enum เพราะ legacy]
- [เช่น: User.organizationId nullable แต่ business rule บังคับให้ต้องมี]
```

---

## Step 4 — Validation ก่อน output

```
□ ทุก model ใน schema มีอยู่ใน output (อย่างน้อยชื่อ)
□ ทุก enum มี values ครบ
□ Relations summary ตรงกับ @relation ใน schema
□ State machine enums มี values ครบ
□ ไม่ copy fields ที่ไม่จำเป็น (name, description, createdAt ฯลฯ)
□ ขนาดไฟล์ output ไม่เกิน 600 tokens (ถ้าเกิน ตัด fields ที่ไม่จำเป็นออก)
```

---

## Step 5 — สร้าง Migration Skill (optional)

ถ้า repo มี migrations มากกว่า 10 ครั้ง ให้สร้างไฟล์เพิ่ม:

### schema/migration-history.md

```markdown
# Migration History Summary

## Stats
- Total migrations: [จำนวน]
- First migration: [วันที่ + ชื่อ]
- Latest migration: [วันที่ + ชื่อ]

## Major Changes (migrations สำคัญ)
[อ่านชื่อ migration folder แล้วสรุป]
- [YYYY-MM-DD] [ชื่อ migration] → [สรุปสั้นๆ ว่าเพิ่ม/แก้อะไร]

## Tables ที่มีการ migrate บ่อย (เสี่ยงที่จะมี breaking change)
[นับจำนวน migration ที่แตะ table นั้น]
- [table name]: [X] ครั้ง
```

---

## Output Summary

```
✅ สร้างไฟล์:
- schema/data-models.md (~[X] tokens)
- schema/migration-history.md (ถ้า migrations > 10)

📊 สิ่งที่พบ:
- Models: [X] models ใน [Y] domains
- Enums: [list]
- Soft delete models: [list]
- State machines: [list]
- Multi-tenant: [ใช่/ไม่ใช่]

⚠️  จุดที่ต้องเติมเอง:
- [fields ที่ใส่ "[กรุณาเพิ่มเติม]"]

⚠️  ข้อสังเกตจาก Schema:
- [เช่น: ไม่มี index บน foreign key ที่น่าจะ query บ่อย]
- [เช่น: enum OrderStatus ไม่มี FAILED state — ควรเพิ่มไหม?]
```
