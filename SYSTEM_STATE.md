# System State (STATE.md)

> **Last Updated:** 2026-01-17
> **Context:** Post-Audit & L2 Refactoring (Frontend + API Factory)

## 1. Overview
SavePlate is a food waste reduction platform. The system operates in a monorepo containing Frontend (React/Vite) and Backend (Cloudflare Workers/Hono).
It recently underwent a deep audit resulting in documentation consolidation, secrets cleanup, and frontend structure refactoring.

## 2. Current Architecture
- **Frontend:** React + Vite + TailwindCSS. Source code moved to `src/`.
- **Backend:** Cloudflare Workers + Hono + D1. Located in `backend/`.
- **Integration:** Factory Pattern in `src/services/api.ts` dynamically controls Mock vs Real usage via `VITE_USE_MOCK`.

## 3. Recent Decisions (Implicit ADRs)
- **Docs Consolidation:** All technical docs centralized in `/docs/_consolidated` (this repo).
- **Frontend Refactor:** All code artifacts (`components`, `services`, `App.tsx`) moved from root to `src/`.
- **API Factory:** Deprecated and removed the fragile `switch-api.cjs` script in favor of environment variable-based dependency injection.

## 4. Roadmap & Next Steps
1.  **[L2] Automated Tests:** Expand Vitest coverage for critical UI components (Smoke Tests & API Factory Tests are implemented).
2.  **[L2] Backend Refactor:** Evaluate moving backend to `src/backend` to standardize the monorepo.
3.  **[L1] Secret Rotation:** Stripe keys exposed in git history must be regenerated.

## 5. Known Risks
- **Secrets in History:** Old keys are still in `git log` of the private repo. Security risk if leaked.
- **Manual Deploy:** Deployment process relies on manual commands, not yet fully automated in CI/CD.
