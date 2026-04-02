
# Aura Studio — Промпт для разработки веб-приложения онлайн-записи в салон красоты

---

## 🎯 Общее описание

Разработай полноценное веб-приложение **"Aura Studio"** — систему онлайн-записи в салон красоты. Деплой на **Vercel**, база данных **Neon (serverless PostgreSQL)**, авторизация через **NextAuth.js v5**. Весь стек должен стабильно работать. Приложение должно строго соответствовать приложенному визуальному стилю (минимализм, стильная журнальная верстка). 

*Примечание для ИИ: На макете используется название "Beauty Room", но в коде и текстах везде используй новое название — **"Aura Studio"**.*

---

## 🛠 Технический стек

- **Frontend + Backend:** Next.js 14 (App Router) + TypeScript
- **Стили:** Tailwind CSS + CSS переменные (строгий минимализм)
- **БД:** Neon (serverless PostgreSQL, бесплатный план, регион eu-central-1)
- **ORM:** Drizzle ORM (`drizzle-orm`, `drizzle-kit`)
- **Аутентификация:** NextAuth.js v5 (Auth.js) — Credentials Provider
- **Пароли:** `bcryptjs`
- **Доп. библиотеки:** `date-fns`, `react-hot-toast`, `lucide-react`, `embla-carousel-react` (для слайдера команды)
- **Деплой:** Vercel (автодеплой из GitHub)

**Установка зависимостей:**
```bash
npm install next-auth@beta drizzle-orm @neondatabase/serverless drizzle-zod
npm install date-fns react-hot-toast lucide-react bcryptjs embla-carousel-react
npm install -D drizzle-kit @types/bcryptjs
```

---

## 🗄 Схема базы данных (Drizzle ORM)

```typescript
// lib/db/schema.ts
import { pgTable, uuid, text, decimal, integer, boolean, date, time, timestamp, pgEnum } from 'drizzle-orm/pg-core'

export const userRoleEnum = pgEnum('user_role', ['client', 'master', 'admin'])
export const appointmentStatusEnum = pgEnum('appointment_status', ['pending', 'confirmed', 'cancelled', 'completed'])

export const users = pgTable('users', {
  id: uuid('id').defaultRandom().primaryKey(),
  fullName: text('full_name').notNull(),
  email: text('email').notNull().unique(),
  passwordHash: text('password_hash').notNull(),
  phone: text('phone'),
  role: userRoleEnum('role').default('client').notNull(),
  avatarUrl: text('avatar_url'),
  bio: text('bio'),
  specialization: text('specialization'),
  isActive: boolean('is_active').default(true),
  createdAt: timestamp('created_at').defaultNow(),
})

export const services = pgTable('services', {
  id: uuid('id').defaultRandom().primaryKey(),
  name: text('name').notNull(),
  description: text('description'),
  price: decimal('price', { precision: 10, scale: 2 }).notNull(),
  durationMinutes: integer('duration_minutes').notNull(),
  category: text('category').notNull(),
  isActive: boolean('is_active').default(true),
  createdAt: timestamp('created_at').defaultNow(),
})

export const masterServices = pgTable('master_services', {
  masterId: uuid('master_id').references(() => users.id, { onDelete: 'cascade' }),
  serviceId: uuid('service_id').references(() => services.id, { onDelete: 'cascade' }),
})

export const schedules = pgTable('schedules', {
  id: uuid('id').defaultRandom().primaryKey(),
  masterId: uuid('master_id').references(() => users.id),
  date: date('date').notNull(),
  startTime: time('start_time').notNull(),
  endTime: time('end_time').notNull(),
  isAvailable: boolean('is_available').default(true),
})

export const appointments = pgTable('appointments', {
  id: uuid('id').defaultRandom().primaryKey(),
  clientId: uuid('client_id').references(() => users.id),
  masterId: uuid('master_id').references(() => users.id),
  serviceId: uuid('service_id').references(() => services.id),
  scheduleId: uuid('schedule_id').references(() => schedules.id),
  date: date('date').notNull(),
  startTime: time('start_time').notNull(),
  status: appointmentStatusEnum('status').default('pending'),
  comment: text('comment'),
  createdAt: timestamp('created_at').defaultNow(),
})

export const reviews = pgTable('reviews', {
  id: uuid('id').defaultRandom().primaryKey(),
  appointmentId: uuid('appointment_id').references(() => appointments.id).unique(),
  clientId: uuid('client_id').references(() => users.id),
  masterId: uuid('master_id').references(() => users.id),
  rating: integer('rating').notNull(),
  comment: text('comment'),
  createdAt: timestamp('created_at').defaultNow(),
})
```

---

## 🔐 Конфигурация NextAuth.js v5

```typescript
// auth.ts (корень проекта)
import NextAuth from 'next-auth'
import Credentials from 'next-auth/providers/credentials'
import { db } from '@/lib/db'
import { users } from '@/lib/db/schema'
import { eq } from 'drizzle-orm'
import bcrypt from 'bcryptjs'

export const { handlers, auth, signIn, signOut } = NextAuth({
  providers: [
    Credentials({
      async authorize(credentials) {
        const { email, password } = credentials as { email: string; password: string }
        const [user] = await db.select().from(users).where(eq(users.email, email))
        if (!user) return null
        const valid = await bcrypt.compare(password, user.passwordHash)
        if (!valid) return null
        return { id: user.id, email: user.email, name: user.fullName, role: user.role }
      }
    })
  ],
  callbacks: {
    jwt({ token, user }) {
      if (user) token.role = (user as any).role
      return token
    },
    session({ session, token }) {
      session.user.role = token.role as string
      return session
    }
  },
  pages: { signIn: '/auth' },
  session: { strategy: 'jwt' }
})
```

---

## ⚙️ Подключение к Neon и Middleware

```typescript
// lib/db/index.ts
import { drizzle } from 'drizzle-orm/neon-http'
import { neon } from '@neondatabase/serverless'
import * as schema from './schema'

const sql = neon(process.env.DATABASE_URL!)
export const db = drizzle(sql, { schema })
```

```typescript
// middleware.ts
import { auth } from './auth'
import { NextResponse } from 'next/server'

export default auth((req) => {
  const { pathname } = req.nextUrl
  const role = req.auth?.user?.role

  if (!req.auth && pathname !== '/auth') {
    return NextResponse.redirect(new URL('/auth', req.url))
  }
  if (pathname.startsWith('/master') && role !== 'master') {
    return NextResponse.redirect(new URL('/auth', req.url))
  }
  if (pathname.startsWith('/admin') && role !== 'admin') {
    return NextResponse.redirect(new URL('/auth', req.url))
  }
  if (pathname === '/auth' && req.auth) {
    const redirectMap: Record<string, string> = {
      admin: '/admin/dashboard',
      master: '/master/dashboard',
      client: '/profile',
    }
    return NextResponse.redirect(new URL(redirectMap[role!] || '/', req.url))
  }
})

export const config = {
  matcher: ['/profile/:path*', '/master/:path*', '/admin/:path*', '/auth']
}
```

---

## 👥 Функционал по ролям

### 👤 Клиент
- **`/`** — Главная страница (дизайн строго по макету, см. раздел "Дизайн").
- **`/booking`** — Пошаговый wizard записи (4 шага с прогресс-баром): Выбор категории -> Выбор услуги -> Выбор мастера -> Календарь (доступные слоты) -> Итог и кнопка "Записаться".
- **`/profile`** — Личный кабинет: предстоящие записи, история, возможность оставить отзыв или отменить запись (за 24ч).

### ✂️ Мастер
- **`/master/dashboard`** — Расписание на сегодня + статистика.
- **`/master/appointments`** — Управление записями (подтвердить/завершить/отменить).
- **`/master/schedule`** — Редактор рабочих часов и выходных.
- **`/master/profile`** — Редактирование профиля.

### 🔑 Админ
- **`/admin/dashboard`** — Дашборд с выручкой и статистикой.
- **`/admin/masters`** — CRUD мастеров.
- **`/admin/services`** — CRUD услуг.
- **`/admin/appointments`** — Сводная таблица всех записей салона.

---

## 🎨 Дизайн и Верстка (СТРОГО ПО РЕФЕРЕНСУ)

> **⚠️ Макет является главным источником истины.** Воспроизведи структуру, отступы, типографику и расположение блоков максимально близко к изображению. 

**Общие требования к UI:**
- **Фон страницы:** Светло-серый, внешний фон вне контейнера (например, `#EBEBEB` или `#E5E5E5`). Весь основной контент находится внутри центрального контейнера светлого оттенка.
- **Шрифты:** Тонкий, современный sans-serif (например, `Inter`, `Helvetica Light` или `Manrope`). Для заголовков используй тонкие начертания. Текст мелкий и аккуратный.
- **Изображения:** Для разработки **используй плейсхолдеры** (URL с Unsplash) подходящей тематики (салон красоты, интерьер, портреты девушек-моделей).

**Структура Главной страницы (`/`):**

1.  **Верхний бар (над белым фоном):** Слева надпись "Внутренние страницы", справа цифра "01".
2.  **Шапка (Header):**
    *   Навигационное меню (Главная, О нас, Услуги, Акции, Обучение).
    *   Активный пункт ("О нас") обведен тонкой скругленной рамкой (border: 1px solid).
3.  **Секция "О нас" (Hero):**
    *   **Левая колонка:** Сложная сетка фотографий. Одно большое вертикальное фото интерьера салона, под ним в ряд 4 маленьких квадратных превью. Скругления углов у фото (border-radius: 8px или 12px).
    *   **Правая колонка:** Заголовок "О нас" с тонкой линией под ним. Текст с описанием студии ("Салон AURA STUDIO - уникальное пространство...").
    *   Кнопка "Записаться" (прозрачная с тонкой рамкой).
    *   Справа внизу карточка со ссылкой на Instagram ("Больше фото и жизни салона...") со стрелочкой по диагонали `↗`.
4.  **Секция "Команда":**
    *   Заголовок "Команда" с линией под ним.
    *   Горизонтальный слайдер (используй `embla-carousel-react`) из 4-х карточек мастеров.
    *   **Карточка мастера:** Высокое вертикальное фото. В самом низу фото — полупрозрачный темный градиент-оверлей, поверх которого белым текстом написано имя (например, "Гринева Софья") и специализация.
    *   Под карточками слева — пагинация (точки), справа — стрелки перелистывания (`←` `→`).
5.  **Секция "Футер" (Footer):**
    *   Тёмный фон (например, `#1A1A1A`).
    *   Текст белым/светло-серым. Логотип `AURA STUDIO`.
    *   Ссылки навигации, график работы (Вт-Сб: 10:00-19:00, Вс-Пн: выходной), адрес. Иконки соцсетей.
    *   **Особая фишка верстки:** Поверх темного футера и светлого фона секции выше (ровно на границе блоков) должно "налезать" одно большое вертикальное портретное фото (как на макете справа внизу). Используй абсолютное позиционирование (`position: absolute; bottom: ...; right: ...`) или отрицательный `margin-top`.

**Цвета (Tailwind конфигурация или CSS Variables):**
```css
:root {
  --bg-body: #EAEAEA;
  --bg-container: #F8F8F8; /* Чуть светлее фона body */
  --text-main: #222222;
  --text-muted: #777777;
  --dark-bg: #1A1A1A;
  --border-color: #D1D1D1;
}
```

---

## 📁 Структура проекта

```text
aura-studio/
├── app/
│   ├── page.tsx                      # Главная (Сверстать по референсу)
│   ├── auth/page.tsx                 # Авторизация
│   ├── booking/page.tsx              # Wizard записи
│   ├── profile/page.tsx              # ЛК клиента
│   ├── master/
│   │   ├── dashboard/page.tsx
│   │   └── ...
│   ├── admin/
│   │   ├── dashboard/page.tsx
│   │   └── ...
│   └── api/
│       └── [...nextauth]/route.ts    
├── auth.ts                           
├── middleware.ts                     
├── lib/
│   └── db/
│       ├── index.ts                  
│       └── schema.ts                 
├── components/
│   ├── ui/           
│   ├── layout/       # Header, Footer, HeroSection, TeamSection
│   └── ...        
├── drizzle.config.ts
└── scripts/
    └── seed.ts                       
```

---

## 📦 Seed-данные (`scripts/seed.ts`)

Сгенерируй тестовые данные, используя фотографии с Unsplash (вставь URL напрямую в БД) для аватарок мастеров, чтобы макет сразу выглядел заполненным.

```typescript
// Пример для файла seed.ts
const testUsers = [
  { email: 'client@test.com',  password: 'Test123456', role: 'client',  fullName: 'Анна Петрова' },
  { 
    email: 'master@test.com',  
    password: 'Test123456', 
    role: 'master',  
    fullName: 'Морозова Анна', 
    specialization: 'Мастер окрашивания',
    avatarUrl: 'https://images.unsplash.com/photo-1595959183082-7b570b7e08e2?q=80&w=400&auto=format&fit=crop'
  },
  { email: 'admin@test.com',   password: 'Test123456', role: 'admin',   fullName: 'Администратор' },
]
// ИИ должен добавить еще 3 мастеров с красивыми женскими портретами с Unsplash, 
// чтобы заполнить блок "Команда", а также добавить услуги и расписание.
```

---

## 📝 README для будущего проекта

1. Зарегистрировать БД на neon.tech (eu-central-1).
2. Создать `.env.local` и добавить `DATABASE_URL`, `NEXTAUTH_SECRET`, `NEXTAUTH_URL`.
3. Выполнить `npm install` -> `npx drizzle-kit push` -> `npx tsx scripts/seed.ts`.
4. Запустить `npm run dev`.
5. Для входа использовать почты: `client@test.com`, `master@test.com`, `admin@test.com` (пароль: `Test123456`).