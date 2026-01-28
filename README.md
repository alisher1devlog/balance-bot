🏗️ Loyiha Arxitekturasi va Texnik Vazifasi1. Loyiha Nomlanishi: "Qarz-Daftar SaaS"Bu tizim bitta do'kon emas, bir nechta do'konlar (franchise) yoki alohida mijozlar uchun xizmat ko'rsata oladi.2. Texnologik StekBackend: NestJS (Fastify adapteri bilan – tezlik uchun).Database: PostgreSQL + Prisma ORM.Bot: grammY (NestJS bilan integratsiya qilingan).Frontend: React (Vite) + TailwindCSS + Shadcn/UI.DevOps: Docker, Nginx, DigitalOcean.3. Ma'lumotlar Bazasi Modeli (Prisma)Baza strukturasini shunday quramizki, u har bir tranzaksiyani "kim, qachon, qaysi mijozga" tamoyili bo'yicha saqlaydi.Фрагмент кода// schema.prisma

model Store {
  id        String   @id @default(uuid())
  name      String
  ownerId   String   // Dashboard adminining IDsi
  users     User[]   // Do'kon kassirlari
  customers Customer[]
  debts     Debt[]
  createdAt DateTime @default(now())
}

model User {
  id         String   @id @default(uuid())
  telegramId BigInt?  @unique
  phone      String   @unique
  fullName   String
  role       Role     @default(CASHIER) // OWNER, ADMIN, CASHIER
  storeId    String
  store      Store    @relation(fields: [storeId], references: [id])
  debts      Debt[]
}

model Customer {
  id      String @id @default(uuid())
  phone   String @unique
  name    String
  storeId String
  store   Store  @relation(fields: [storeId], references: [id])
  debts   Debt[]
}

model Debt {
  id          String     @id @default(uuid())
  amount      Float      // Musbat: qarz berildi, Manfiy: qarz to'landi
  description String?
  type        DebtType   @default(LENDING) // LENDING (qarz berish), REPAYMENT (qarz qaytarish)
  cashierId   String
  cashier     User       @relation(fields: [cashierId], references: [id])
  customerId  String
  customer    Customer   @relation(fields: [customerId], references: [id])
  storeId     String
  store       Store      @relation(fields: [storeId], references: [id])
  createdAt   DateTime   @default(now())
}

enum Role {
  OWNER
  ADMIN
  CASHIER
}

enum DebtType {
  LENDING
  REPAYMENT
}
4. Telegram Bot Funksionali (Kassir uchun)Kassir bot bilan muloqot qilganda quyidagi oqim (flow) bo'ladi:Avtorizatsiya: Kassir botga kiradi -> Kontaktini yuboradi -> Agar raqami bazada bo'lsa, tizimga kiradi.Qarz qo'shish: * Format: 998901234567 Ali 50000 non va unBot bu raqamni bazadan qidiradi, topmasa yangi Customer ochadi.To'lov qabul qilish:Kassir mijozni topadi va "To'lov" tugmasini bosadi.Guruhga hisobot:Har bir qarz yozilganda, do'konning Telegram guruhiga:📢 Yangi Qarz!👤 Mijoz: Ali (+99890...)💰 Summa: 50,000 so'm📝 Izoh: non va un👤 Kassir: Asilbek5. Web Dashboard (Do'kon egasi uchun)Dashboardda quyidagi ekranlar bo'ladi:Statistika: Bugungi qarz berish hajmi vs bugungi qarz qaytarilishi hajmi.Mijozlar: Har bir mijozning umumiy balansi (qarzi).Tranzaksiyalar: Hamma yozuvlarning tarixi (filtrlar bilan).Xodimlar: Kassirlarni boshqarish (kim qancha qarz yozganini ko'rish).6. Deployment (Docker + DigitalOcean)Loyiha 3 ta asosiy qismdan iborat bo'ladi:API & Bot (NestJS): Bitta konteynerda ishlaydi (grammY Webhook orqali).Database (PostgreSQL): Ma'lumotlar saqlanadi.Web Panel (React): Nginx orqali servis qilinadi.7. Loyihani boshlash uchun Yo'l xaritasi (Roadmap)BosqichVazifa1-qadamNestJS loyihasini yaratish va Prisma sxemasini o'rnatish.2-qadamTelegram Bot (grammY) modulini yozish va avtorizatsiya qismini bitirish.3-qadamQarz yozish logikasini (Service/Controller) backendda tayyorlash.4-qadamDashboard uchun API interfeyslarini (Auth, Stats, Tables) yozish.5-qadamReact'da Frontend qismini yig'ish.6-qadamDocker-compose fayllarini tayyorlab, DigitalOcean-ga deploy qilish.Sizga hozir Backend (NestJS) ning papkalar strukturasini va birinchi bo'lib Database Module bilan **Bot Module**ni bog'laydigan kodni yozib beraymi?