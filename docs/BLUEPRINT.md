# LedgerApp — MVP v1 Technical Blueprint

## 1. Overview

- **Product:** Multi-book invoice and cashflow tracker for freelancers and small businesses (see [`docs/PRD.md`](PRD.md) for product requirements and scope).
- **Backend & Web Admin:** Laravel 13 + Sanctum REST API + Filament v5.
- **Mobile App:** Flutter (`flutter_riverpod`, `go_router`, `dio`, `flutter_secure_storage`, `url_launcher`, `intl`).
- **Database:** PostgreSQL / MySQL (SQLite supported for local development and tests).

## 2. Architecture & Design Patterns

```mermaid
flowchart TD
    FL["Flutter App<br/>(Android & iOS Simulator)"]
    API["Laravel 13 API<br/>(Sanctum + Policy + Actions)"]
    FIL["Filament v5 Admin<br/>(Dashboard & Web CRUD)"]
    WA(["WhatsApp App<br/>(wa.me deep link)"])
    DB[("PostgreSQL / MySQL")]

    FL -->|"REST JSON (Dio)"| API
    FL -.->|"url_launcher"| WA
    API -->|"Eloquent + DB::transaction"| DB
    FIL -->|"Shared Actions & Models"| DB
```

We intentionally avoid heavy boilerplate (no full Clean Architecture with redundant entity/use-case/mapper layers) and use pragmatic, testable patterns:

- **Backend (Laravel 13 + Filament v5) — Action / Service Pattern:**
  - `Thin Controller` → `FormRequest` (validation) → `Policy` (authorization, e.g. `BookPolicy`) → `Action / Service` (business logic, e.g. `MarkInvoicePaidAction`) → `API Resource` (JSON response).
  - Both REST API controllers and Filament v5 resources invoke the same Action classes to avoid duplicating domain logic.
- **Mobile (Flutter) — Feature-First Layered Architecture + Repository Pattern:**
  - Folder structure: `lib/core/` (Dio client, router, theme, storage) and `lib/features/<feature>/` (`data/` models & repositories, `providers/` Riverpod `AsyncNotifier` state + DI, `presentation/` screens & widgets).
  - Unidirectional data flow: `Screen / Widget` → `Riverpod Notifier` → `Repository` → `Dio API Client`.

## 3. Database Schema & ERD (7 Tables)

```mermaid
erDiagram
    users ||--o{ books : owns
    books ||--o{ categories : has
    books ||--o{ customers : has
    books ||--o{ invoices : has
    books ||--o{ transactions : has
    customers ||--o{ invoices : receives
    invoices ||--|{ invoice_items : contains
    categories ||--o{ transactions : classifies
    invoices ||--o| transactions : reconciles
```

1. `users`: `id`, `name`, `email`, `password`, timestamps.
2. `books`: `id`, `user_id` (FK), `name`, `invoice_prefix` (default `INV`, max 10 chars), `currency` (default `IDR`), `description`, soft deletes.
3. `categories`: `id`, `book_id` (FK), `name`, `type` (`income` | `expense`), `is_system` (each book seeds a default system `income` category, e.g. `Invoice Payment`, used by automatic invoice reconciliation).
4. `customers`: `id`, `book_id` (FK), `name`, `phone_wa`, `email`, `notes`.
5. `invoices`: `id`, `book_id` (FK), `customer_id` (FK), `invoice_number` (composite unique `(book_id, invoice_number)`, formatted `<invoice_prefix>-YYYYMM-NNN`), `issue_date`, `due_date`, `status` (`draft` | `unpaid` | `paid`), `total_amount`, `paid_at`, `notes`. (`overdue` is derived when `status = unpaid` and `today > due_date`).
6. `invoice_items`: `id`, `invoice_id` (FK), `description`, `qty`, `unit_price`, `subtotal`.
7. `transactions`: `id`, `book_id` (FK), `category_id` (FK), `invoice_id` (nullable unique FK), `type` (`income` | `expense`), `amount`, `payment_method` (`cash` | `transfer` | `qris`), `transaction_date`, `note`.

### Core Invariant: Mark Invoice as Paid
`POST /api/v1/books/{book}/invoices/{invoice}/mark-paid` must execute inside `DB::transaction()` with row locking (`lockForUpdate()`), be idempotent if already `paid`, update `status = paid` and `paid_at`, and create one linked `income` record in `transactions` assigned to the book's default system `income` category (`is_system = true`).

## 4. REST API Endpoints (`/api/v1`)

- **Auth:** `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`
- **Books & Categories:** `GET/POST /books`, `PATCH/DELETE /books/{book}`, `GET/POST /books/{book}/categories`
- **Cashflow:** `GET /books/{book}/summary?month=YYYY-MM`, `GET/POST /books/{book}/transactions`, `PATCH/DELETE /books/{book}/transactions/{transaction}`
- **Customers & Invoices:** `GET/POST /books/{book}/customers`, `GET/POST /books/{book}/invoices`, `GET/PATCH /books/{book}/invoices/{invoice}`, `POST /books/{book}/invoices/{invoice}/mark-paid`, `GET /books/{book}/invoices/{invoice}/pdf`

All book-scoped endpoints enforce Sanctum authentication and `BookPolicy` ownership checks.

## 5. Flutter Screens (MVP v1)

1. Login & Register
2. Dashboard & Book Switcher
3. Daily Transactions (List & Filter)
4. Add / Edit Transaction Form
5. Invoice List (All / Unpaid / Overdue / Paid)
6. Create Invoice Form (Customer + Line Items)
7. Invoice Detail (`wa.me` Reminder, Mark Paid, Share PDF)

## 6. Execution Milestones (2 Weeks)

- **Days 1–3:** Monorepo setup, Laravel 13 backend, 7-table migrations, seeders, Sanctum auth, and policies.
- **Days 4–6:** REST API implementation, atomic `mark-paid` feature tests, and Filament v5 admin resources/widgets.
- **Days 7–11:** Flutter 7-screen MVP tested on Android device and iOS Simulator.
- **Days 12–14:** Invoice PDF (`dompdf`), demo recording, screenshots, and final README polish.
