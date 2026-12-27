# Prioritization — LedgerApp

## Milestone aktif
- **Milestone:** `MVP v1` (Target: 2027-01-10)
- **Integration branch:** `main`
- **Boards:** Belum menggunakan GitHub Project Board terpisah (sumber antrean langsung dari Milestone `MVP v1` dan urutan di bawah).

## Urutan Prioritas
1. Pondasi backend & skema database (P0)
2. Autentikasi Sanctum & isolasi multi-buku (P0)
3. Integritas transaksi pelunasan invoice atomik (P0)
4. Fitur inti Flutter yang dapat diuji end-to-end di Android & iOS Simulator (P0)
5. Dashboard Filament v5, filter transaksi, export PDF, dan polish README (P1)

## Work Queue (MVP v1)
1. [P0] [#2](https://github.com/pahmi-mf/ledger-app/issues/2) — Setup backend Laravel 13, Sanctum, migrasi 7 tabel, dan seeder demo
2. [P0] [#3](https://github.com/pahmi-mf/ledger-app/issues/3) — Implementasi autentikasi Sanctum, CRUD Buku Kas (Books), dan BookPolicy
3. [P0] [#5](https://github.com/pahmi-mf/ledger-app/issues/5) — Implementasi REST API Customers, Invoices, dan mark-paid atomik
4. [P1] [#4](https://github.com/pahmi-mf/ledger-app/issues/4) — Implementasi REST API Categories, Cashflow Transactions, dan ringkasan bulanan
5. [P1] [#6](https://github.com/pahmi-mf/ledger-app/issues/6) — Bangun web admin dashboard Laravel Filament v5 (Resources & Widgets)
6. [P0] [#7](https://github.com/pahmi-mf/ledger-app/issues/7) — Setup proyek Flutter, halaman Auth, dan Dashboard + Book Switcher
7. [P1] [#8](https://github.com/pahmi-mf/ledger-app/issues/8) — Implementasi modul Transaksi Harian (list, filter, form) di Flutter
8. [P0] [#9](https://github.com/pahmi-mf/ledger-app/issues/9) — Implementasi modul Invoice, pengingat WhatsApp wa.me, dan mark-paid di Flutter
9. [P1] [#10](https://github.com/pahmi-mf/ledger-app/issues/10) — Export PDF Invoice (dompdf), CI workflows, dan polish README portofolio
