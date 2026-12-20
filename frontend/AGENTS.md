# Frontend — Agent Instructions

## Structure
- Entry point: `src/main.jsx` -> `src/App.jsx` -> `src/AppRoutes.jsx`.
- Route guards: `src/router/Authorized.jsx` and `src/router/Anonymous.jsx`.
- State & API flow: `src/core/actionTypes/` -> `src/core/actionCreators/` -> `src/core/sagas/` -> `src/core/reducers/` -> `src/core/selectors/`.
- API URLs: centralized in `src/core/endpoints.js`; HTTP execution goes through `executeApiCall` in `src/core/sagas/api.js`.
- Pages: `src/pages/{home,login,registration,tutorProfile,studentProfile}`.

## Conventions & Gotchas
- **Vite env vars:** Use `import.meta.env.VITE_*` (never `process.env.*`). Keep `.env.example` in sync.
- **Query param casing:** Backend expects camelCase query params (`firstName`, `lastName`, `email`, `userType`, `status`).
- **React Hooks:** Never call `useSelector` or other hooks inside helper functions (`render*`); call them at the top level of components.
- **Auth state:** Persisted in `localStorage` via `redux-persist` (`src/core/createStore.js`, whitelisting `user`).
- **Lint & build:** Run `npm run lint` and `npm run build` after edits.
