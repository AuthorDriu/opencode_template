# Пример заполнения для TypeScript + React + Node.js

Пример для SPA на React (Vite) с REST API на Node.js/Express и PostgreSQL через Prisma. Значения условны.

## PROJECT.md (фрагмент)

````markdown
## 1. Название проекта

`OrderDesk`

## 2. Описание

```
Веб-приложение для приёма и обработки заказов: менеджеры создают заказы,
меняют статусы и видят историю изменений.
```

## 3. Цели

- Быстро создавать заказы с позициями и клиентом
- Отслеживать статусы заказов и историю изменений
- Искать и фильтровать заказы по клиенту и статусу
- Работать в браузере на десктопе и планшете

## 4. Стек технологий

| Категория | Выбор | Версия / Примечание |
|-----------|-------|---------------------|
| Язык программирования | `TypeScript` | `5.x`, strict mode |
| Фронтенд | `React + Vite` | `React 19`, `Vite 6` |
| Бэкенд | `Node.js + Express` | `Node 22 LTS` |
| База данных | `PostgreSQL + Prisma` | `Prisma 6` |
| Управление зависимостями | `pnpm` | `pnpm-lock.yaml` |
| Тестирование | `Vitest + Testing Library + Playwright` | unit, component, e2e |
| Линтер / форматтер | `ESLint + Prettier` | конфиги в корне |
| CI / CD | `GitHub Actions` | `.github/workflows/ci.yml` |
| Инфраструктура / деплой | `Docker + VPS` | `docker compose` |
````

## ARCHITECTURE.md (фрагмент)

````markdown
## 1. Обзор системы

`OrderDesk` — SPA на React, которое общается с REST API на Node.js/Express.
API хранит данные в PostgreSQL через Prisma. Статика фронтенда раздаётся через nginx.

## 2. Компоненты

| Компонент | Назначение | Технологии | Взаимодействует с |
|-----------|------------|------------|-------------------|
| SPA `web` | Интерфейс заказов | React, TypeScript, Vite | API по HTTP/JSON |
| API `server` | Бизнес-логика, авторизация, REST | Node.js, Express, zod | PostgreSQL, SPA |
| PostgreSQL | Хранение заказов и пользователей | PostgreSQL 16 | API через Prisma |
| nginx | Раздача статики и проксирование API | nginx | Браузер, API |

## 3. Схема взаимодействия (Mermaid)

```mermaid
graph TD
    browser["Браузер (React SPA)"] -->|HTTP/JSON| nginx["nginx"]
    nginx -->|статика| browser
    nginx -->|/api| server["Node.js API"]
    server -->|Prisma| db[("PostgreSQL")]
    db -->|данные| server
```
````

## CODING_STANDARDS.md (фрагмент)

````markdown
## 1. Языки программирования

- Основной: `TypeScript`
- Дополнительные: `CSS`, `HTML`, `Bash`
- Не используются: `JavaScript без типов`

## 2. Стиль кода

- Отступы: `2 пробела`
- Максимальная длина строки: `100` символов
- Кодировка: `UTF-8`
- Конец строки: `LF`
- Форматирование: `Prettier`
- Конфигурация линтера/форматтера: `.eslintrc.cjs`, `.prettierrc`

## 3. Именование

| Сущность | Правило | Пример |
|----------|---------|--------|
| Переменные | `camelCase` | `orderItems` |
| Функции / методы | `camelCase` | `createOrder()` |
| Классы / типы | `PascalCase` | `OrderFormProps` |
| Константы | `UPPER_SNAKE_CASE` | `MAX_ITEMS_PER_ORDER` |
| Файлы / каталоги | `kebab-case` | `order-form.tsx` |
| Таблицы / модели | `snake_case` в БД, `PascalCase` в Prisma | `OrderItem` → `order_items` |

## 5. Коммиты (Conventional Commits)

- `feat(orders): добавить форму создания заказа`
- `fix(api): исправить валидацию статуса`
- `test(orders): покрыть тестами смену статуса`

## 6. Тестирование

- Фреймворк: `Vitest + Testing Library + Playwright`
- Расположение тестов: `src/**/*.test.ts(x)`, `e2e/`
- Цель по покрытию: `не ниже 75 %` для `src/`
- Команды:

  ```bash
  pnpm test
  pnpm test:coverage
  pnpm test:e2e
  ```

## 7. Инструменты и команды проверки

- Установка зависимостей: `pnpm install`
- Запуск проекта: `pnpm dev`
- Линтер: `pnpm lint`
- Форматтер: `pnpm format:check`
- Типизация / статический анализ: `pnpm exec tsc --noEmit`
- Полный набор проверок перед коммитом:

  ```bash
  pnpm lint
  pnpm format:check
  pnpm exec tsc --noEmit
  pnpm test
  ```
````

## COMMANDS.md — команды проекта (фрагмент)

````markdown
### /установить-зависимости
**Назначение:** Установить зависимости фронтенда и бэкенда.
**Аргументы:** нет.
**Шаг выполнения:**
1. Выполнить `pnpm install`.
2. Проверить, что Prisma Client сгенерирован (`pnpm prisma generate`).
**Ожидаемый результат:** Зависимости установлены.

### /запустить
**Назначение:** Запустить фронтенд и API в режиме разработки.
**Аргументы:** нет.
**Шаг выполнения:**
1. Выполнить `pnpm dev`.
2. Открыть `http://localhost:5173`.
**Ожидаемый результат:** Vite и API запущены.

### /запустить-тесты
**Назначение:** Запустить unit- и компонентные тесты.
**Аргументы:** `шаблон` (необязательно).
**Шаг выполнения:**
1. Выполнить `pnpm test`.
2. Для e2e — `pnpm test:e2e`.
**Ожидаемый результат:** Все тесты проходят.

### /проверить-линтер
**Назначение:** Проверить стиль и типы.
**Аргументы:** `путь` (по умолчанию `.`).
**Шаг выполнения:**
1. Выполнить `pnpm lint --fix`.
2. Выполнить `pnpm format`.
3. Выполнить `pnpm exec tsc --noEmit`.
**Ожидаемый результат:** Ошибок линтера и типов нет.
````

## TASKS.md (фрагмент)

````markdown
| ID | Название | Статус | Приоритет | Описание | Исполнитель | Сроки | Связанный коммит/PR |
|----|----------|--------|-----------|----------|-------------|-------|---------------------|
| T-001 | Каркас монорепозитория | Done | High | `web`, `server`, общие конфиги ESLint/TS | Агент OpenCode | 05.02.2026 | `b1c2d3e` |
| T-002 | Схема Prisma и API заказов | Done | High | Модели `Order`, `OrderItem`, `User`, CRUD API | Агент OpenCode | 07.02.2026 | `e4f5a6b` |
| T-003 | Страница списка заказов | In Progress | High | Таблица, фильтр по статусу, пагинация | Агент OpenCode | 10.02.2026 | — |
| T-004 | E2E-тесты оформления заказа | Todo | Medium | Playwright-сценарий создания заказа | — | — | — |
````

## JOURNAL.md (фрагмент)

````markdown
## J-20260210-001 — 2026-02-10 11:05 — T-003 — Страница списка заказов

- **Статус:** завершено
- **Инициатор:** пользователь
- **Связь:** T-003 (`.opencode/TASKS.md`)
- **Цель:** Реализовать список заказов с фильтром по статусу и пагинацией.
- **Выполнено:** Добавлены хук `useOrders`, компонент `OrdersTable`, фильтр по статусу через query-параметры, unit-тесты.
- **Изменённые файлы:** `src/features/orders/OrdersTable.tsx`; `src/features/orders/useOrders.ts`; `src/features/orders/OrdersTable.test.tsx`; `src/api/orders.ts`
- **Проверка:** `pnpm test` → 32 passed; `pnpm exec tsc --noEmit` → успешно; `pnpm lint` → без ошибок.
- **Решения и риски:** Состояние фильтров хранится в URL; серверная пагинация уже поддержана API.
- **Следующий шаг:** нет.
````
