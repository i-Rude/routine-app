# PROGRESS

## Current phase
Phase 1: specs and design (in progress)

## Done
- Phase 0: Vite + React + TypeScript project, Tailwind v4, shadcn/ui (button, card, checkbox), Vitest, Prettier, ESLint
- Pushed to GitHub (i-Rude/routine-app), deployed on Vercel, GitHub Actions CI green

## Next
- Finalize SPEC.md (updated: user-created habits, user-defined sleep window, optional tips, dark minimal UI, privacy rules)
- Decide the app name before Phase 8 (Capacitor app id must be final before store release)
- Design 3 core screens (Today, Add Habit, Weekly Goals)
- Phase 2: Dexie schema, schedule rules, streak math, day budget, with tests

## Spec updates
- Added planning model (day plans, week patterns, overrides, routine periods), progress views, Health section, revised roadmap, UX principles

- Added amount habits (water, protein, calories as user-entered numbers) and under-18 rule for BMI/BMR

- Confirmed: habits (what) are separate from day plans (when); BMI/BMR hidden for under-18; DESIGN.md added with tokens, 3 core screens and a design-tool prompt

## Known issues
- Vite warns that `__dirname` in vite.config.ts is unsupported by the native config loader. Cosmetic; fix by using `import.meta.dirname`.

## Decisions log
- Stack: React + Vite + TypeScript, ESLint, Tailwind, shadcn/ui, Dexie, Zustand, TanStack Query, Capacitor later
- Dates stored as local date strings; streaks derived from logs
