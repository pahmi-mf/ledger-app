# LedgerApp

Multi-book invoice and cashflow tracker for freelancers and small businesses, built as a monorepo with **Laravel 13**, **Filament v5**, and **Flutter**.

## Key Features (MVP v1)

- **Multi-Book Ledgers:** Manage multiple businesses or cashbooks under a single account with isolated balances, transactions, and invoices.
- **Daily Cashflow Tracking:** Record income and expenses with categories, payment methods (Cash, Transfer, QRIS), dates, and notes.
- **Invoicing & Automated Reconciliation:** Create itemized invoices with per-book auto-numbering (`<PREFIX>-YYYYMM-NNN`, default `INV`), track `draft`, `unpaid`, `paid`, and derived `overdue` statuses, and automatically record income in an atomic database transaction when marked as paid.
- **Zero-Cost WhatsApp Reminders:** One-tap pre-filled payment reminders via `wa.me` deep links.
- **Dual Interface:** Mobile app (Flutter) for fast daily entries and reminders, paired with a web admin dashboard (Laravel Filament v5) for monthly reporting and master-data management.

## Repository Structure

```text
ledger-app/
├── backend/   # Laravel 13 REST API (Sanctum) + Filament v5 Admin Panel
├── mobile/    # Flutter mobile application (Android & iOS)
└── docs/      # PRD, architecture blueprint, and MVP v1 prioritization
```

## Documentation

- [`docs/PRD.md`](docs/PRD.md) — MVP v1 product requirements, feature list, and scope boundaries.
- [`docs/BLUEPRINT.md`](docs/BLUEPRINT.md) — Architecture patterns, database ERD, REST API contract, and Flutter screen plan.
- [`docs/PRIORITIZATION.md`](docs/PRIORITIZATION.md) — Active MVP v1 issue order and project board.
