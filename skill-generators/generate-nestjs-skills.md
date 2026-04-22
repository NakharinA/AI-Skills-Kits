# Skill Generator: NestJS Backend

## Purpose
อ่าน repo NestJS แล้วสร้าง skill files สำหรับ backend-index, service files และ flow files อัตโนมัติ

## Trigger
ใช้เมื่อได้รับคำสั่งเช่น:
- "สร้าง skill จาก repo backend"
- "generate nestjs skills"
- "อ่าน backend codebase แล้วสร้าง map"

---

## Step 1 — อ่านโครงสร้าง repo

```
อ่านไฟล์และ directory ต่อไปนี้ตามลำดับ:

1. package.json
   → ดู dependencies: version, guards, interceptors, transport (REST/gRPC/microservice)

2. src/main.ts
   → port, global prefix, versioning, swagger setup

3. src/app.module.ts
   → imports = list of feature modules → นี่คือ services ทั้งหมด

4. สำหรับแต่ละ feature module ที่พบ:
   src/[module]/
   ├── [module].module.ts    → imports, providers
   ├── [module].controller.ts → routes และ decorators
   ├── [module].service.ts   → business logic และ dependencies
   └── dto/                  → input/output shape

5. src/common/ หรือ src/shared/
   → guards, interceptors, decorators, pipes ที่ใช้ร่วม

6. หา cross-service calls:
   → ค้นหา pattern: constructor injection ของ service อื่น
   → ค้นหา: HttpService, ClientProxy, EventEmitter calls
```

---

## Step 2 — วิเคราะห์แต่ละ Module

สำหรับแต่ละ module อ่าน controller และดึงข้อมูล:

```
จาก [module].controller.ts:
- @Controller('[prefix]') → base path
- @Get/@Post/@Patch/@Delete + path → full route
- @UseGuards() → auth requirement
- @Roles() → role requirement (ถ้ามี)
- Parameter decorators: @Param, @Body, @Query

จาก [module].service.ts:
- constructor dependencies → รู้ว่า inject service/repo อะไร
- method names → business operations
- calls to other services → cross-service dependency

จาก dto/:
- CreateXxxDto, UpdateXxxDto → fields ที่รับเข้า
- response type → fields ที่ส่งออก
```

---

## Step 3 — ตรวจหา Cross-Service Flows

ค้นหา flow ข้าม service โดย:

```
Pattern ที่ต้องหา:

1. Service inject Service อื่น:
   constructor(private readonly orderService: OrderService,
               private readonly productService: ProductService)
   → module นี้เรียกทั้งสอง service = potential flow

2. EventEmitter / Message Pattern:
   this.eventEmitter.emit('order.created', ...)
   @OnEvent('order.created')
   → async flow ระหว่าง module

3. HttpService calls:
   this.httpService.post('http://other-service/...')
   → external service call

4. ClientProxy (Microservice transport):
   this.client.send('pattern', data)
   → message-based inter-service

สำหรับแต่ละ flow ที่พบ:
- ระบุ initiating service
- ระบุ downstream services
- ระบุ pattern (sync/async/event)
- ระบุ error handling ที่มี (try/catch, rollback logic)
```

---

## Step 4 — สร้างไฟล์ output

### 4a. สร้าง maps/backend-index.md

```markdown
# Backend - Service & Flow Index

## Orchestration
- Entry: src/main.ts → port [X], prefix '[prefix]'
- Transport: [REST / Microservice / Hybrid]
- Auth: [JWT Guard / API Key / ระบุ]
- Global: [interceptors/pipes ที่ใช้ทุก route]

## กฎการเลือก
- Feature ข้าม 2+ services หรือมี event flow → โหลด flow file ก่อน
- Feature แตะ service เดียว → โหลด service file ตรงๆ

## Flows (cross-service)
[สร้างจาก Step 3]
- "[keyword]" → maps/flows/[flow-name]-flow.md

## Services
[สร้างจาก modules ที่พบ]
- "[keyword ภาษาไทยและอังกฤษ]" → maps/backend/[module]-service.md
```

### 4b. สร้าง maps/backend/[module]-service.md สำหรับแต่ละ module

```markdown
# [Module] Service

## Location
src/[module]/

## Routes
| Method | Path | หน้าที่ | Guard |
|--------|------|---------|-------|
[สร้างจาก controller analysis]

## Business Rules
[สร้างจาก service method logic และ comments]
- [ถ้าไม่ชัดเจน ใส่ "[กรุณาเพิ่มเติม]"]

## Dependencies (inject)
[list services/repos ที่ inject เข้ามา]

## Calls ไป Service อื่น
[list cross-service calls ที่พบ]
- [ถ้าไม่มี ใส่ว่า "ไม่มี (standalone service)"]

## Files สำคัญ
- src/[module]/[module].controller.ts
- src/[module]/[module].service.ts
- src/[module]/dto/
```

### 4c. สร้าง maps/flows/[flow]-flow.md สำหรับแต่ละ cross-service flow

```markdown
# [Flow Name] Flow

## Overview
[สรุป flow ใน 1 บรรทัด]

## Flow
[สร้างจาก Step 3 — trace การเรียกข้าม service]
  → [1] [service]: [action] ([sync/async])
  → [2] [service]: [action]
  ...

## Pattern
- Communication: [HTTP / Event / Message]
- Error Handling: [try-catch / saga / compensating transaction]

## Rollback / Compensation
[สร้างจาก catch blocks และ rollback logic ที่พบใน code]
| ล้มเหลวที่ step | การจัดการ |
|----------------|---------|
[ถ้าไม่มี rollback ใส่ว่า "[กรุณาเพิ่มเติม rollback strategy]"]

## Service Files ที่เกี่ยว
[list service files]
```

---

## Step 5 — Validation ก่อน output

```
□ ทุก module ใน app.module.ts มี service file
□ ทุก cross-service call มี flow file (ถ้าซับซ้อนพอ)
□ Routes ครบตาม controller (นับ @Get/@Post ฯลฯ)
□ Guard/Auth ระบุครบทุก route
□ Flow file มี rollback matrix (แม้จะ placeholder)
```

---

## Output Summary

```
✅ สร้างไฟล์ทั้งหมด X ไฟล์:
- maps/backend-index.md
- maps/backend/[module]-service.md (X ไฟล์)
- maps/flows/[flow]-flow.md (X ไฟล์)

⚠️  จุดที่ต้องเติมเอง:
- [list fields ที่ใส่ "[กรุณาเพิ่มเติม]"]

🔗 Cross-service dependencies ที่พบ:
[diagram หรือ list]

⚠️  Flow ที่ไม่มี rollback logic ใน code (ควรเพิ่ม):
- [list flows]
```
