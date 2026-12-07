# ARCHITECTURE

## Stack
- TypeScript (strict), React, Vite
- Tailwind CSS v4, shadcn/ui components in `src/components/ui`
- React Router, Zustand (UI state), TanStack Query (async/sync state)
- Dexie (IndexedDB) for local data, Zod for validation, React Hook Form for forms
- date-fns for dates, Motion for animation
- Vitest + Testing Library for tests, ESLint + Prettier
- Later: Supabase (auth, Postgres, row-level security), Capacitor (mobile), vite-plugin-pwa
- CI: GitHub Actions (lint, typecheck, test, build). Hosting: Vercel (auto-deploy from main).

## Folder structure (target)
```
src/
  app/            routes, providers, layout
  features/
    habits/       components, hooks, schemas
    today/
    planner/
    goals/
    stats/
    settings/
  db/             Dexie schema, repositories (the only code that touches IndexedDB)
  lib/
    schedule/     pure functions: is a habit due on a date
    streaks/      pure functions: streak math from logs
    budget/       pure functions: day budget
    dates.ts      local-date helpers
  components/ui/  shadcn components (generated, do not restructure)
  test/           setup
```

## Key decisions
1. **Local-date strings, not UTC timestamps**, for anything that means "which day". This avoids wrong streaks across midnight, time zones, and DST. Timestamps (`createdAt`, `updatedAt`) are ISO strings in UTC.
2. **Logs, not counters.** Streaks and stats are derived from HabitLog entries.
3. **Pure logic in `lib/`**: no React, no database. Fully unit-tested.
4. **Repository layer in `db/`**: UI never calls Dexie directly. This makes adding cloud sync later possible without rewriting screens.
5. **Soft deletes and `updatedAt` on every record**, so sync can merge changes (last-write-wins per record to start).
6. **Offline-first**: local database is the source of truth; cloud is a replica.
7. **Notifications**: schedule only the next several days of reminders and re-schedule on app open (iOS limits pending local notifications to about 64).
8. **Security**: Supabase row-level security so each user reads only their own rows. No secrets in the repo; `.env` files are git-ignored.
9. **Time of day** is stored as minutes since midnight.

## Build order
Phase 1 specs, Phase 2 core logic and database, Phase 3 core screens, Phase 4 planner, Phase 5 goals and stats, Phase 6 reminders and PWA, Phase 7 cloud sync, Phase 8 mobile (Capacitor), Phase 9 polish, Phase 10 launch.

## Security and privacy rules
- Everything in the front-end bundle is public. Never put secrets in client code or in `VITE_` environment variables.
- Supabase: only the public (anon/publishable) key may be used in the app, and only with row-level security on every table. The service-role key never goes in the app or the repo.
- `.env` files are git-ignored. Local file paths, personal emails, and personal data never go in code or docs.
- Enable GitHub secret scanning and push protection on the repo.
- Use database versioning (Dexie versions and migrations) so the data model can evolve without losing user data.
