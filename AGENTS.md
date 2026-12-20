# HelpMeLearn — Agent Instructions

## Repo Map
- `backend/` — Express + MySQL REST API (ESM, Node.js; see `backend/AGENTS.md`)
- `frontend/` — React 18 + Vite + Redux-Saga SPA (see `frontend/AGENTS.md`)
- `database/` — Docker Compose file for local MySQL 8 (`database/compose.yml`)

## Commands (run from repo root)
- Install all deps: `npm run install:all`
- Dev servers: `npm run dev:backend` (port `3000`) and `npm run dev:frontend` (Vite default `5173`)
- Build both: `npm run build`
- Lint both: `npm run lint`

## Cross-Service Contracts
- **API base URL:** `http://localhost:3000/api` (configured via `frontend/.env` -> `VITE_BACKEND_API_BASEURL`)
- **Auth:** JWT signed with `JWT_PRIVATE_KEY`, sent as `Authorization: Bearer <token>`
- **Enums (shared across backend & frontend):**
  - `userType`: `100` = Admin, `101` = Tutor, `102` = Student
  - `status`: `100` = Pending, `101` = Approved, `102` = Rejected
- **Static files:** Uploaded PDFs live under `backend/resources/static` (`/resources/static`), profile pictures under `backend/public/images` (`/public/images`).
- **Swagger docs:** Served at `http://localhost:3000/docs` (configured in `backend/config/swagger.js`).

## Rules
- Never commit `.env` or `.env.*` files; update `backend/.env.example` or `frontend/.env.example` when adding env vars.
- When changing a backend route path, query parameter name, or response shape, update `frontend/src/core/endpoints.js` and the calling saga in the same change.
- Run `npm run lint` and `npm run build` from the repo root before finishing.
