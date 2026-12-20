# Backend — Agent Instructions

## Structure
- Entry point: `src/server.js` (loads `.env.${NODE_ENV || "development"}`, sets `global.__basedir`, mounts `/api/*` from `src/routes/index.js`).
- Layering: `src/routes/*.route.js` -> `src/controllers/*.controller.js` -> `src/services/*.service.js`.
- Auth middlewares: `src/middlewares/adminAuth.js` (`isAdmin`) and `src/middlewares/tutorAuth.js` (`isTutor`).
- Config & schema: `config/database.config.js`, `config/dbMigration.sql`, `config/logger.config.js`, `config/swagger.js`.

## Conventions & Gotchas
- **ESM (`"type": "module"`):** Always use `import`/`export` with explicit `.js` file extensions. Do not use `require()` or `module.exports`.
- **SQL queries:** Always use parameterized placeholders (`?`) — never interpolate user input into SQL strings.
- **Route ordering:** Register static paths (e.g., `/status`) before parameterized paths (e.g., `/:id`) in Express routers.
- **Env vars:** Read `PORT`, `DATABASE_HOST`, `DATABASE_PORT`, `DATABASE_USER`, `DATABASE_PASSWORD`, `DATABASE_NAME`, `JWT_PRIVATE_KEY`, `TOKEN_EXPIRE`. Keep `.env.example` in sync.
- **Lint & build:** Uses ESLint 9 flat config (`eslint.config.js`) and Babel (`babel src -d dist`). Run `npm run lint` and `npm run build` after edits.
