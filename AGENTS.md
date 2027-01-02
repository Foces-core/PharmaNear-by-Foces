# PharmaNear-by-Foces — Agent Instructions

Monorepo: frontend + backend (pnpm). Read `README.md`, `CONTRIBUTING.md`, and `memory.md` before changing behavior.

## Don't
- Never commit `.env`, secrets, tokens, or credentials; use `.env.example` as reference.
- Don't do broad unrequested refactors; keep fixes scoped.
- Don't claim checks passed unless you ran them.
- Don't edit generated/vendor dirs (`node_modules/`, build outputs).

## Project structure (map)
- `frontend/` — Vite web client (`src/`, `public/`).
- `backend/` — Node/Express API server (`server.js`, routes/controllers/models).
- `docs/` — project docs.
- `.github/workflows/` — CI/automation.
- Root `package.json` — workspace-level test/install scripts.

## Setup & build
```sh
pnpm run install:all        # root + backend + frontend
# dev
cd backend && pnpm start    # node server.js
cd frontend && pnpm dev     # vite
# build
cd frontend && pnpm build   # vite build
```

## Code style & lint
```sh
cd backend && pnpm lint     # eslint .
cd frontend && pnpm lint    # eslint .
```
Follow existing ESLint config in each package; keep formatting consistent with touched files.

## Tests (run tests)
```sh
pnpm test                   # backend + frontend
pnpm run test:backend       # backend (jest)
pnpm run test:frontend      # frontend (vitest run)
```

## Run a single test
```sh
cd backend && pnpm test -- <test-file-or-pattern>   # jest
cd frontend && pnpm test -- <test-file-or-pattern>  # vitest run
```
Use the narrowest file/pattern for the changed area.

## Commit & PR conventions
- Conventional Commits required: `<type>(<scope>): <description>`.
- Work on assigned issues when applicable; keep PRs focused.
- PR name follows the same conventional format.

## Checks before PR
- `cd backend && pnpm lint && pnpm test`
- `cd frontend && pnpm lint && pnpm test && pnpm build`
- Root: `pnpm test` (runs both) when convenient.
- CI (`.github/workflows/ci.yml`) must pass before merge.
