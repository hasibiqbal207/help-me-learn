# HelpMeLearn Backend

Express + MySQL REST API for the HelpMeLearn tutoring platform.

## Setup

1. Copy `.env.example` to `.env.development` and set your MySQL and JWT values.
2. Start MySQL from `../database/compose.yml` (`docker compose -f ../database/compose.yml up -d`) and load `config/dbMigration.sql`.
3. Install dependencies from the repo root (`npm run install:all`) or here (`npm install`).

## Commands

- `npm run dev` — start API in development mode with nodemon (default `http://localhost:3000`)
- `npm run build` — transpile `src/` to `dist/` with Babel
- `npm run prod` — run production build (`node dist/server.js`)
- `npm run lint` — run ESLint (`eslint .`)
- `npm run format` — format `src/**/*.js` with Prettier

## API & Docs

- API base path: `/api` (e.g., `http://localhost:3000/api`)
- Swagger UI: `http://localhost:3000/docs`
