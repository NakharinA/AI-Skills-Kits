# Data Models (Prisma)

## Core Models

```prisma
model User {
  id        String     @id @default(cuid())
  email     String     @unique
  role      Role
  status    UserStatus
  createdAt DateTime   @default(now())
  updatedAt DateTime   @updatedAt
  deletedAt DateTime?
  orders    Order[]
}

model Product {
  id         String      @id @default(cuid())
  name       String
  price      Decimal
  stock      Int
  createdAt  DateTime    @default(now())
  updatedAt  DateTime    @updatedAt
  orderItems OrderItem[]
}

model Order {
  id        String      @id @default(cuid())
  userId    String
  user      User        @relation(fields: [userId], references: [id])
  status    OrderStatus
  items     OrderItem[]
  createdAt DateTime    @default(now())
  updatedAt DateTime    @updatedAt
}

model OrderItem {
  id        String  @id @default(cuid())
  orderId   String
  order     Order   @relation(fields: [orderId], references: [id])
  productId String
  product   Product @relation(fields: [productId], references: [id])
  quantity  Int
  price     Decimal
}

enum Role        { ADMIN EDITOR CONSUMER }
enum UserStatus  { UNVERIFIED ACTIVE SUSPENDED }
enum OrderStatus { PENDING PROCESSING CONFIRMED COMPLETED CANCELLED }
```

## Relations
- User → Orders: one-to-many
- Order → OrderItems: one-to-many
- OrderItem → Product: many-to-one

## Convention
- ID: String @id @default(cuid())
- Timestamps: createdAt, updatedAt ทุก model
- Soft delete: deletedAt DateTime?

## Migration
```bash
npx prisma migrate dev --name [feature-name]
npx prisma generate
```
