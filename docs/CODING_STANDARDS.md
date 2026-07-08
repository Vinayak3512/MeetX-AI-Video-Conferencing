# CODING_STANDARDS.md

## General
- Language: JavaScript (ES2022+); TypeScript adoption may be considered as a future enhancement (see `RISKS_AND_FUTURE.md`).
- Linting: ESLint with a shared config (Airbnb-base or equivalent) + Prettier for formatting, enforced via pre-commit hook and CI.
- No commented-out code committed; use version control history instead.
- Every exported function/module gets a short JSDoc-style comment describing purpose, params, and return value.

## Backend Standards
- Controllers must **only** handle request/response — no business logic (delegate to `services/`).
- All async route handlers wrapped in a shared `asyncHandler` to funnel errors into the central error middleware.
- All external input validated via a schema validator (e.g. Joi/Zod) before reaching controller logic.
- Environment variables accessed only through a single `config/env.js` module — never `process.env` scattered across files.
- No secrets committed; `.env` is gitignored, `.env.example` documents required keys (see `ENV_VARIABLES.md`).
- Mongoose models define indexes explicitly where query patterns require them.

## Frontend Standards
- Functional components with hooks only — no class components.
- Redux Toolkit slices own all shared/cross-component state; local UI-only state stays in `useState`.
- API calls only happen inside `services/`, never directly inside components.
- Components follow Atomic Design boundaries (see `FOLDER_STRUCTURE.md`) — atoms have no business logic, organisms may.
- Tailwind utility classes preferred over custom CSS; shared design tokens centralized in `tailwind.config.js`.

## Testing Standards
- Unit tests for services/utils; integration tests for API routes; component tests for critical UI (auth forms, meeting controls).
- Minimum coverage target agreed per phase in `ROADMAP.md` Phase 7 (Testing & Deployment).

## Socket/WebRTC Standards
- Every socket event name is namespaced and documented (e.g. `meeting:join`, `chat:message`, `whiteboard:update`) — full list maintained alongside `API.md` once implementation begins.
- Signaling logic isolated in `webrtc/` — no signaling code inside general socket handlers.

## Code Review Checklist
- [ ] Follows folder/file naming rules
- [ ] No business logic in controllers/components
- [ ] Input validated
- [ ] Errors handled via central handler, not swallowed
- [ ] Tests added/updated
- [ ] No secrets or debug logs committed
