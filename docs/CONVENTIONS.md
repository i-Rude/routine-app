# CONVENTIONS

## Code
- TypeScript strict. No `any` unless commented why.
- Function components and hooks only. One component per file, PascalCase file names for components, camelCase for the rest.
- Imports use the `@/` alias for `src/`.
- Prettier formats on save (no semicolons, double quotes, trailing commas). ESLint must pass.
- Do not edit generated shadcn files in `src/components/ui` unless necessary; add new ones with `npx shadcn@latest add <name>`.
- Validate all data crossing a boundary (forms, imports, sync) with Zod.
- Business logic goes in `src/lib` as pure functions, never inside components.
- Only `src/db` talks to Dexie.

## Dates and times
- Day = local date string `YYYY-MM-DD`. Never derive a "day" from a UTC timestamp.
- Time of day = integer minutes since midnight.
- Use date-fns helpers in `src/lib/dates.ts`.

## Testing
- Every function in `src/lib` has unit tests, including edge cases (midnight, DST, week boundaries, empty history).
- Components: test behavior with Testing Library, not implementation details.
- Run `npm run lint`, `npm run typecheck`, `npm run test:run`, `npm run build` before every push.

## Git
- Small commits, Conventional Commit style: `feat:`, `fix:`, `chore:`, `test:`, `docs:`, `refactor:`.
- Work on `main` for now; use branches for risky changes.
- Never commit secrets or `.env` files.

## UI
- Mobile-first layouts, then scale up. Touch targets at least 44px.
- Support light and dark mode. Keep color contrast accessible.
- Every list has an empty state. Every async action has loading and error states.

## Working with AI tools
- Paste SPEC.md, ARCHITECTURE.md, CONVENTIONS.md, and PROGRESS.md at the start of a new session.
- Ask for one small feature at a time. Review the diff. Run the app and tests.
- At the end of a session, ask the AI to update PROGRESS.md, then commit.
