# Skill Generator: NuxtJS Frontend

## Purpose
อ่าน repo NuxtJS แล้วสร้าง skill files ตาม project skill format อัตโนมัติ

## Trigger
ใช้เมื่อได้รับคำสั่งเช่น:
- "สร้าง skill จาก repo frontend"
- "generate nuxt skills"
- "อ่าน codebase แล้วสร้าง map"

---

## Step 1 — อ่านโครงสร้าง repo

```
อ่านไฟล์และ directory ต่อไปนี้ตามลำดับ:

1. package.json
   → ดู dependencies: nuxt version, UI library, state management, data fetching

2. nuxt.config.ts
   → ดู modules, runtimeConfig, routeRules

3. app.vue หรือ layouts/
   → ดู layout หลักที่ใช้

4. pages/ (recursive)
   → list ทุกไฟล์ใน pages/
   → แต่ละไฟล์ = 1 route (ใช้ Nuxt file-based routing rules)

5. components/ (1 ระดับแรก)
   → list folder names เท่านั้น (ไม่ต้องลงลึกทุกไฟล์)

6. composables/
   → list ไฟล์และอ่าน export names

7. stores/ หรือ store/ (ถ้ามี)
   → list ไฟล์และอ่าน state/actions หลัก

8. services/ หรือ utils/api* (ถ้ามี)
   → ดูว่า API call ผ่านอะไร
```

---

## Step 2 — สร้าง Route Table

แปลงไฟล์ใน pages/ เป็น route table โดยใช้กฎ Nuxt:

```
pages/index.vue          → /
pages/about.vue          → /about
pages/products/index.vue → /products
pages/products/[id].vue  → /products/:id
pages/[...slug].vue      → /* (catch-all)
```

สำหรับแต่ละ route ให้อ่านไฟล์และดึง:
- `definePageMeta()` → middleware, layout, auth required
- `useFetch / useAsyncData` → API endpoints ที่เรียก
- `useStore / useState` → state ที่ใช้
- comment บนสุดของไฟล์ (ถ้ามี)

---

## Step 3 — จัดกลุ่มหน้า

จัดกลุ่มหน้าที่ share pattern หรือ feature เดียวกัน:

```
กฎการจัดกลุ่ม:
- หน้าใน folder เดียวกัน → จัดกลุ่มเดียวกัน
- หน้าที่ใช้ layout เดียวกัน → อาจจัดกลุ่มได้
- หน้าที่มี logic ซับซ้อน (middleware หลายตัว, API หลาย endpoint) → แยกไฟล์เดี่ยว
- หน้า auth (login/register/forgot) → รวมกลุ่ม auth
- หน้า CRUD ของ entity เดียว → รวมกลุ่ม
```

---

## Step 4 — สร้างไฟล์ output

### 4a. สร้าง maps/[prefix]-index.md

```markdown
# [ชื่อ App] Frontend - Page Index

## Tech Stack
- Framework: Nuxt [version]
- UI: [library จาก package.json]
- State: [pinia / vuex / useState]
- Data Fetching: [useFetch / axios / custom]

## Routing Rules
[สร้างจาก Step 3 — แต่ละกลุ่มใส่ keyword ที่ user น่าจะพูดถึง]
- "[keyword ภาษาไทยและอังกฤษ]" → maps/pages/[prefix]-[group].md

## Shared ข้ามทุกหน้า
- Layout: [layouts/default.vue หรือที่พบ]
- Components: [list folder จาก components/]
- Composables: [list จาก composables/]
- API Client: [path ที่พบ]
```

### 4b. สร้าง maps/pages/[prefix]-[group].md สำหรับแต่ละกลุ่ม

```markdown
# [Group Name] Pages

## Routes
| Route | ไฟล์ | หน้าที่ | Auth Required |
|-------|------|---------|---------------|
[สร้างจาก route table]

## Components ที่ใช้
[list components ที่ import ในหน้ากลุ่มนี้]

## Composables / State
[list composables และ stores ที่ใช้]

## API Endpoints
[list endpoints จาก useFetch/useAsyncData]

## Page Meta
[middleware, layout พิเศษที่ใช้]

## Business Rules
[อ่านจาก comments หรือ logic ใน setup()]
- [ถ้าไม่มีข้อมูลชัดเจน ใส่ว่า "[กรุณาเพิ่มเติม]"]
```

---

## Step 5 — Validation ก่อน output

ตรวจสอบก่อน output ทุกไฟล์:

```
□ ทุก route ใน pages/ มีอยู่ใน index หรือ page file
□ keyword ใน routing rules ครอบคลุมทั้งภาษาไทยและอังกฤษ
□ ไม่มีไฟล์ที่มีแค่ชื่อ route แต่ไม่มี component/API info
□ หน้าที่ซับซ้อน (3+ API calls หรือ 2+ middleware) แยกเป็นไฟล์เดี่ยว
```

---

## Output Summary

หลังสร้างไฟล์ทั้งหมดแล้ว รายงาน:

```
✅ สร้างไฟล์ทั้งหมด X ไฟล์:
- maps/[prefix]-index.md
- maps/pages/[prefix]-[group].md (X ไฟล์)

⚠️  จุดที่ต้องเติมเอง:
- [list field ที่ใส่ "[กรุณาเพิ่มเติม]" ไว้]

📋 หน้าที่แยกเป็นไฟล์เดี่ยวเพราะซับซ้อน:
- [list หน้า]
```
