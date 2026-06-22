## 1. Тема, мета, посилання

### 1.1 Тема
«Створення бази даних у PostgreSQL. Підключення Node.js до PostgreSQL. Робота з ORM Prisma у системі взаємодії зі спільними просторами». 

### 1.2 Мета
Побудувати реляційну базу даних для власного web-застосунку Meeting Room Booking, підключити серверний REST API на Node.js до СКБД PostgreSQL, реалізувати механізми взаємодії з таблицями через Prisma ORM, розробити CRUD-маршрути для керування користувачами, кімнатами й сесіями резервування, а також окремо реалізувати шар прямих SQL-запитів через низькорівневий драйвер для порівняльного аналізу ефективності розробки.

### 1.3 Посилання
- Репозиторій власного веб-застосунку (GitHub): [посилання](https://github.com/NVDIV/meeting-booking-system)
- Власний веб-застосунок (Жива сторінка): [посилання](https://NVDIV.github.io/meeting-booking-system/)
- Репозиторій звітного HTML-документа (GitHub): [посилання](https://github.com/NVDIV/IP-z31_appRECORD-RybakNadiia-FIOT-2026)
- Звітний HTML-документ (Жива сторінка): [посилання](https://NVDIV.github.io/IP-z31_appRECORD-RybakNadiia-FIOT-2026/)

---

## 2. Короткі теоретичні відомості

### 2.1 PostgreSQL
Для збереження інформації застосунку обрано PostgreSQL — розширювану об'єктно-реляційну систему керування базами даних (СКБД). Вона забезпечує суворе дотримання вимог ACID та ідеально підходить для сценарію паралельного бронювання кімнат, де критично важливо уникати конфліктів овербукінгу на рівні обмежень таблиць (constraints) та підтримувати цілісність зв'язків за допомогою зовнішніх ключів із каскадним видаленням (ON DELETE CASCADE).

### 2.2 Node.js та Fastify
Асинхронне HTTP API побудовано на базі середовища виконання Node.js та високопродуктивного веб-фреймворку Fastify. Завдяки низьким накладним витратам на обробку запитів і вбудованій схемній валідації, Fastify дозволяє розгорнути модульну структуру маршрутизації для сутностей системного інтерфейсу (users, rooms, bookings, booking_histories), спрощуючи інтеграцію з UI-клієнтом.

### 2.3 Prisma ORM
Замість написання ручних обгорткових методів використано наступне покоління ORM — Prisma. Опис структури даних і типів даних СУБД декларативно фіксується у файлі schema.prisma. Автоматично згенерований строго типізований клієнт PrismaClient ізолює розробника від рутинних запитів, надаючи безпечні методи для вибірки та збереження об'єктів з автоматичним завантаженням зв'язаних реляцій (include).

### 2.4 Прямі SQL-запити
ля демонстрації глибинних процесів роботи з реляційною базою та порівняння швидкодії, у проект інтегровано скрипт на базі драйвера pg (node-postgres). Безпосереднє виконання сирих SQL-операцій (SELECT, INSERT, UPDATE, DELETE) у процесі лабораторного тестування унаочнює різницю між високорівневими абстракціями ORM-рівня та безпосереднім маніпулюванням структурами даних у пам'яті PostgreSQL.

---

## 3. Проєктування бази даних

### 3.1 Предметна область
Об'єктом моделювання виступає індустріальна екосистема координації спільних офісних просторів. Головна мета архітектури даних — забезпечити несуперечливий життєвий цикл резервування тайм-слотів, фіксацію текстових нотаток до зустрічей, а також автоматичний поділ прав на модерацію та обов'язковий аудит будь-яких ручних маніпуляцій зі статусами броні.

### 3.2 Основні сутності
Логічна схема БД оперує чотирма базовими реляційними таблицями:
- User — обліковий запис співробітника або модератора із визначеною роллю доступу;
- Room — фізична характеристика переговорної локації (місткість, розташування, обладнання);
- Booking — зареєстрований часовий інтервал користування кімнатою;
- BookingHistory — журнал системного аудиту змін станів бронювань з прив'язкою до відповідального актора.

### 3.3 Зв’язки між таблицями
Архітектура бази реалізує наступні типи зв'язків One-to-Many (1:N):
- User -> Booking: Один співробітник може ініціювати безліч бронювань;
- Room -> Booking: Одна кімната послідовно містить велику кількість запланованих тайм-слотів;
- Booking -> BookingHistory: Одне бронювання в процесі модерації може змінювати статус кілька разів, утворюючи хронологічний ланцюжок записів;
- User -> BookingHistory: Конкретний менеджер або адміністратор фіксується як виконавець ручних змін у багатьох записах логування аудиту.

### 3.4 Prisma-схема
Нижче наведено скорочений фрагмент схеми даних, яка використовується в проєкті:

```prisma
enum Role {
  USER
  MANAGER
  ADMIN
}

enum BookingStatus {
  PENDING
  CONFIRMED
  CANCELLED
  ARCHIVED
}

model User {
  id             Int              @id @default(autoincrement())
  name           String           @db.VarChar(255)
  email          String           @unique @db.VarChar(255)
  password       String           @db.VarChar(255)
  role           Role             @default(USER)
  createdAt      DateTime         @default(now()) @map("created_at")
  bookings       Booking[]
  historyChanges BookingHistory[]

  @@map("users")
}

model Room {
  id        Int       @id @default(autoincrement())
  name      String    @unique @db.VarChar(100)
  capacity  Int
  equipment String?   @db.Text
  location  String    @db.VarChar(255)
  bookings  Booking[]

  @@map("rooms")
}

model Booking {
  id          Int              @id @default(autoincrement())
  userId      Int              @map("user_id")
  roomId      Int              @map("room_id")
  title       String           @db.VarChar(255)
  description String?          @db.Text
  startTime   DateTime         @map("start_time")
  endTime     DateTime         @map("end_time")
  status      BookingStatus    @default(PENDING)
  createdAt   DateTime         @default(now()) @map("created_at")
  
  user        User             @relation(fields: [userId], references: [id], onDelete: Cascade)
  room        Room             @relation(fields: [roomId], references: [id], onDelete: Cascade)
  histories   BookingHistory[]

  @@map("bookings")
}

model BookingHistory {
  id        Int           @id @default(autoincrement())
  bookingId Int           @map("booking_id")
  changedBy Int           @map("changed_by")
  status    BookingStatus
  changedAt DateTime      @default(now()) @map("changed_at")

  booking   Booking       @relation(fields: [bookingId], references: [id], onDelete: Cascade)
  user      User          @relation(fields: [changedBy], references: [id], onDelete: Cascade)

  @@map("booking_histories")
}
```

---

## 4. Реалізація backend-частини

### 4.1 Структура серверної частини
Серверна частина застосунку інтегрована в загальну структуру монорепозиторію на базі менеджеру пакетів **npm** (`npm workspaces`). Ізольований модуль API розміщено в каталозі `apps/api`. Структура ключових файлів серверного шару має такий вигляд:
* `src/server.ts` — ініціалізація, конфігурація та запуск HTTP-сервера Fastify, реєстрація middleware-функцій;
* `src/lib/auth.js` — допоміжні утиліти для хешування паролів та генерації/валідації Access JWT-токенів;
* `prisma/schema.prisma` — декларативна специфікація реляційних моделей бази даних для генерації Prisma Client;
* `prisma/seed.js` — автоматизований скрипт очищення таблиць та генерації початкових демонстраційних даних.

### 4.2 Підключення до PostgreSQL через драйвер адаптера
У проєкті використано сучасний підхід підключення Prisma ORM до бази даних PostgreSQL за допомогою явного створення пулу з'єднань через низькорівневий драйвер `pg` (`node-postgres`) та передачі його в конструктор через `@prisma/adapter-pg`. Це забезпечує стабільний контроль над життєвим циклом підключень та дозволяє паралельно виконувати як високорівневі методи ORM, так і прямі низькорівневі SQL-операції.

```js
// Ініціалізація підключення до бази даних у файлі конфігурації
const { Pool } = require('pg');
const { PrismaPg } = require('@prisma/adapter-pg');
const { PrismaClient } = require('@prisma/client');

// Створення стандартного пулу з'єднань на основі URI
const connectionString = process.env.DATABASE_URL;
const pool = new Pool({ connectionString });

// Створення та передача адаптера для Prisma
const adapter = new PrismaPg(pool);
const prisma = new PrismaClient({ adapter });
```

### 4.3 Конфігурація Fastify
Сервер ініціалізується за допомогою Fastify з увімкненим логуванням подій. Для забезпечення зв'язку з клієнтським інтерфейсом, що працює на окремому хості, підключено плагін @fastify/cors з гнучким налаштуванням заголовків безпеки та підтримкою передачі авторизаційних даних (credentials).

Для захисту приватних ендпоінтів реалізовано проміжний обробник (middleware) requireAuth, який виконує парсинг та валідацію JWT-токенів з заголовка Authorization: Bearer <token>.

```js
const fastify = require('fastify')({ logger: true });
const cors = require('@fastify/cors');

fastify.register(cors, {
  origin: '*',
  methods: ['GET', 'POST', 'PUT', 'PATCH', 'DELETE', 'OPTIONS'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  credentials: true
});

// Middleware для захисту приватних маршрутів API за допомогою JWT
async function requireAuth(request, reply) {
  const authHeader = request.headers.authorization;
  if (!authHeader || !authHeader.startsWith('Bearer ')) {
    return reply.status(401).send({ error: 'Автентифікація обов’язкова. Токен відсутній.' });
  }

  const token = authHeader.split(' ')[1];
  const payload = verifyAccessToken(token);
  if (!payload) {
    return reply.status(401).send({ error: 'Токен недійсний або його термін дії вичерпано.' });
  }

  // Запис розшифрованих даних оператора в об'єкт запиту
  request.authUser = payload;
}
```

### 4.4 CRUD-маршрути
Серверний шар реалізує RESTful API для повної взаємодії із сутностями системи. Створення бронювання (POST /api/bookings) містить комплексну бізнес-логіку: валідацію часу, перевірку на накладання часових слотів (овербукінг) в межах однієї кімнати, автоматичне виставлення статусу (CONFIRMED для кімнат місткістю менше 10 осіб, або PENDING для великих залів), а також виконання атомарної транзакції ($transaction) для одночасного збереження броні та логування дії в історію.

Нижче наведено фрагменти ключових операцій:

```js
// 1. Отримання всіх бронювань з підтягуванням зв'язаних реляцій
fastify.get('/api/bookings', async (request, reply) => {
  try {
    const bookings = await prisma.booking.findMany({
      include: {
        room: true, 
        user: { select: { id: true, name: true, email: true, role: true } }
      }
    });
    return bookings;
  } catch (error) {
    fastify.log.error(error);
    reply.status(500).send({ error: 'Помилка при отриманні бронювань' });
  }
});

// 2. Створення резервування з транзакційним логуванням та бізнес-валідацією
fastify.post('/api/bookings', async (request, reply) => {
  try {
    const { title, description, roomId, userId, startTime, endTime } = request.body;
    const start = new Date(startTime);
    const end = new Date(endTime);

    // Валідація лінійності часу та перевірка накладок (спрощено для звіту)
    const room = await prisma.room.findUnique({ where: { id: Number(roomId) } });
    if (!room) return reply.status(404).send({ error: 'Кімнату не знайдено' });

    // Авто-статус на основі бізнес-правила місткості кімнати
    const finalStatus = room.capacity < 10 ? 'CONFIRMED' : 'PENDING';

    // Виконання ізольованої транзакції
    const result = await prisma.$transaction(async (tx) => {
      const newBooking = await tx.booking.create({
        data: { title, description, roomId: Number(roomId), userId: Number(userId), startTime: start, endTime: end, status: finalStatus }
      });

      // Автоматичне фіксування операції створення в таблиці аудиту
      await tx.bookingHistory.create({
        data: { bookingId: newBooking.id, status: finalStatus, changedBy: Number(userId) }
      });

      return newBooking;
    });

    return reply.status(201).send({ message: 'Резервування успішно створено!', booking: result });
  } catch (error) {
    fastify.log.error(error);
    reply.status(500).send({ error: 'Помилка при створенні бронювання' });
  }
});

// 3. Модерація статусу бронювання (Доступно лише для MANAGER та ADMIN)
fastify.patch('/api/bookings/:id/status', { preHandler: requireAuth }, async (request, reply) => {
  try {
    const { id } = request.params;
    const { status } = request.body;
    const operatorId = request.authUser.sub;
    const operatorRole = request.authUser.role;

    if (operatorRole !== 'ADMIN' && operatorRole !== 'MANAGER') {
      return reply.status(403).send({ error: 'Доступ заборонено. Модерація дозволена лише менеджерам або адміністраторам.' });
    }

    const updatedBooking = await prisma.$transaction(async (tx) => {
      const booking = await tx.booking.update({
        where: { id: Number(id) },
        data: { status }
      });

      // Логування ручної зміни стану із фіксацією ID оператора з JWT-токену
      await tx.bookingHistory.create({
        data: { bookingId: booking.id, status, changedBy: Number(operatorId) }
      });

      return booking;
    });

    return reply.send({ message: 'Статус транзакції успішно змінено та зафіксовано в логах журналу.', booking: updatedBooking });
  } catch (error) {
    fastify.log.error(error);
    reply.status(500).send({ error: 'Не вдалося оновити статус бронювання.' });
  }
});
```


### 4.5 Початкові дані
Для оперативного тестування інтерфейсу та демонстрації функціоналу без ручного введення даних, у проєкті налаштовано автоматичний запуск скрипта сидингу.

---

## 5. Інтеграція з web-інтерфейсом

### 5.1 Сторінка перегляду розкладу та бронювань
Маршрут `/bookings` інтегрує клієнтську частину з ендпоінтом бекенду `GET /api/bookings`. Сторінка відображає інтерактивний загальний розклад усіх активних сесій резервування переговорних локацій. Завдяки використанню конструкції `include` на сервері, кожна картка броні в інтерфейсі містить не лише назву та часовий інтервал, а й деталізовані дані про саму кімнату (назва, розташування) та інформацію про автора зустрічі, що дозволяє валідувати коректність зв'язування реляційних таблиць без використання Postman.

### 5.2 Сторінка профілю та особистого кабінету
Маршрут `/profile` (а також динамічний перегляд користувачів `/api/users/:id`) відображає персональний термінал співробітника. На цій сторінці реалізовано вибірку даних конкретного авторизованого користувача та хронологічний список саме його бронювань, відсортованих від найсвіжіших до минулих (`orderBy: { startTime: 'desc' }`). Сторінка дозволяє наочно продемонструвати роботу захищеного middleware `requireAuth`, оскільки контент завантажується лише за наявності валідного JWT-токена в `localStorage`.

### 5.3 Форма створення нового бронювання
Сторінка `/bookings/new` надає інтерактивний інтерфейс для резервування кімнати на обраний час, що взаємодіє з ендпоінтом `POST /api/bookings`. Форма містить поля для введення назви зустрічі, опису (коментаря) та вибору конкретної переговорної. При відправці форми на практиці перевіряється клієнтська обробка відповідей сервера на овербукінг (якщо кімната зайнята) та автоматичне присвоєння бізнес-статусу (`CONFIRMED` / `PENDING`) залежно від місткості обраної локації.

### 5.4 Панелі переговорних кімнат та списку користувачів
Окремі інтерфейсні розділи `/rooms` та `/users` забезпечують повний доступ до однойменних довідників системи. Сторінка користувачів відображає список зареєстрованих співробітників компанії, дату створення їхніх акаунтів та поточні системні ролі. Для адміністратора системи ці сторінки слугують UI-оболонкою для перевірки динамічної зміни прав доступу (`PATCH /api/users/:id/role`) та модерації статусів, що дозволяє продемонструвати повне покриття CRUD-операціями всіх архітектурних шарів бази даних.

---

## 6. Результати виконання

![Успішний сидинг](/assets/labs/lab-2/screen-1.png)
**Рис. 1 - Успішний сидинг**  

![Перегляд структури даних у Prisma Studio](/assets/labs/lab-2/screen-2.png)
**Рис. 2 - Перегляд структури даних у Prisma Studio**  

![Сторінка перегляду деталей заявки](/assets/labs/lab-2/screen-3.png)
**Рис. 3 - Сторінка перегляду деталей заявки**  

![Сторінка перегляду існуючих кімнат](/assets/labs/lab-2/screen-4.png)
**Рис. 4 - Сторінка перегляду існуючих кімнат**  

---

## 8. Висновки

У межах лабораторної роботи для проєкту Meeting Room Booking успішно побудовано реляційну базу даних у СКБД PostgreSQL та забезпечено її інтеграцію з серверною частиною на базі Node.js та Fastify.

---

## 9. Перелік використаних джерел
1. Документація PostgreSQL.  
2. Документація Node.js.  
3. Документація Fastify.  
4. Документація Prisma ORM.  
5. Документація Next.js.