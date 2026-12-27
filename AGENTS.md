# LedgerApp — Repository Rules

## Monorepo Layout
- `backend/`: Laravel 13 REST API (Sanctum) + Filament v5 admin panel.
- `mobile/`: Flutter mobile app (Android & iOS).
- `docs/`: Product requirements (`docs/PRD.md`), technical blueprint (`docs/BLUEPRINT.md`), and active priority queue (`docs/PRIORITIZATION.md`).

## Architecture Conventions (No Over-Engineering)
- **Backend:** Use **Action / Service Pattern** (`Thin Controller` + `FormRequest` + `Policy` + `Action/Service` + `API Resource`). Reuse Actions across REST API and Filament v5.
- **Mobile:** Use **Feature-First Layered Architecture + Repository Pattern** (`lib/features/<feature>/{data,providers,presentation}`) with Riverpod (`AsyncNotifier`) and Dio. Do not introduce heavy Clean Architecture boilerplate.

## Git, Branch, and PR Rules
- Integration branch: `main`.
- Never commit directly to `main`; create a branch `<type>/<issue-number>-<slug>` per issue.
- Use Conventional Commits in English (`feat(backend): ...`, `feat(mobile): ...`, `chore(docs): ...`); put issue references only in commit footers (`Refs #N` / `Closes #N`).
- Always open PRs as **Draft PRs** via `gh` CLI with Bahasa Indonesia descriptions and zero AI attribution.
- Never merge PRs, mark PRs ready, close issues, or run destructive commands without explicit confirmation.

## Scope & Privacy
- Keep public repo data strictly generic (demo UMKM/freelancer seeders only; no personal data or secrets).
- Follow `docs/PRD.md`, `docs/BLUEPRINT.md`, and `docs/PRIORITIZATION.md` as the source of truth for MVP v1.
