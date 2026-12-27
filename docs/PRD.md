# LedgerApp — Product Requirements Document (MVP v1)

## 1. Problem & Goal
Freelancers and small business owners often manage more than one income stream or business unit while still recording cashflow and invoices manually in chat or spreadsheets. **LedgerApp** provides a clean, multi-book mobile + web ledger to record daily cashflow in under 10 seconds, issue invoices, send zero-cost WhatsApp payment reminders, and reconcile paid invoices automatically.

## 2. Target Users
- Independent freelancers handling multiple clients or side businesses.
- Micro / small business owners (UMKM) who need separate cashbooks per business unit under one account.

## 3. Core Features (MVP v1 — In Scope)

### 3.1 Authentication & Multi-Book Ledgers
- User registration (automatically seeds 1 default cashbook and starter income/expense categories, including a system `Invoice Payment` income category).
- Login / logout via Laravel Sanctum token authentication.
- Create, switch, edit, and soft-delete cashbooks (`books`) with isolated data per book and optional `invoice_prefix` (default `INV`).

### 3.2 Categories & Daily Cashflow
- Manage income and expense categories per book.
- Create, edit, delete, and filter daily transactions (`income` / `expense`) by month, type, category, and keyword.
- Payment methods supported: `cash`, `transfer`, `qris`.
- Monthly cashflow summary per book: total income, total expense, net cashflow, and total unpaid receivables.

### 3.3 Customers, Invoicing & Automatic Reconciliation
- Manage customers per book with normalized WhatsApp numbers (`628...`).
- Create itemized invoices with automatic per-book numbering (`<invoice_prefix>-YYYYMM-NNN`), issue date, and due date.
- Track invoice statuses: `draft`, `unpaid`, `paid`, plus derived `overdue` (`status = unpaid` and `today > due_date`).
- One-tap WhatsApp payment reminder via pre-filled `wa.me` link (zero API cost).
- **Mark as Paid (Atomic & Idempotent):** marks invoice `paid`, records `paid_at`, and automatically inserts one linked `income` transaction under the book's default system `income` category inside a single database transaction.
- Export 1-page Invoice PDF (`dompdf`) and share from Flutter.

### 3.4 Web Admin Dashboard (Laravel Filament v5)
- Manage `Book`, `Category`, `Customer`, `Transaction`, and `Invoice` (with inline items).
- Shared `Mark as Paid` action using the exact same backend Action class as the REST API.
- Monthly stats widgets (income, expense, net cashflow, unpaid receivables) and monthly cashflow chart.

## 4. Out of Scope for MVP v1 (Deferred to v2)
- Monthly household/category budget limits & overspending alerts.
- Applied AI features (receipt OCR scan, natural-language transaction entry, AI monthly cashflow digest).
- Paid WhatsApp Business API automation or payment gateway webhooks.
- Multi-user team roles inside a single book.

## 5. Success Criteria (Definition of Done for MVP v1)
- Backend API & atomic `mark-paid` idempotency pass automated feature tests.
- Filament v5 dashboard displays accurate monthly totals matching API responses.
- Flutter app runs smoothly on physical Android device and iOS Simulator for all 7 core screens.
- Public repository has clean CI workflows, architecture documentation, screenshots, and a demo walkthrough.
