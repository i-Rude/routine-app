# SPEC: Routine App (working name)

## Vision
A habit and daily-routine planner that shows a person where their 24 hours go: sleep, baseline habits, and the remaining free time for productive work. It tracks habits, plans the day in time blocks, and tracks weekly and monthly goals, with reminders. Works offline, on web, Android, and iOS (desktop via PWA).

## Core idea: the Day Budget
Free hours = 24h - sleep - total planned baseline habit time.
Example: 24 - 8 - 5 = 11 free hours. Shown on Today and Planner screens, and updates as habits change.

## Users and principles
- One person tracking their own life. No social features in v1.
- Offline-first: everything works without internet. Cloud sync comes later.
- Fast: checking off a habit takes one tap.
- Calm, minimal UI. Dark mode. Accessible (keyboard, screen readers, contrast).

## Screens
1. **Today**: date header, Day Budget bar, checklist of today's habits, progress, today's tasks.
2. **Habits**: list, add, edit, archive. Habit types: checkbox, timed (minutes), count.
3. **Planner**: 24-hour timeline for a chosen day. Drag habits and tasks into time blocks. Free-time summary. Apply a template (Morning, Night, Workday).
4. **Goals**: weekly and monthly goals with progress bars (for example "5 interview-prep sessions this week").
5. **Stats**: completion rate, streaks, time per category, weekly review.
6. **Health**: weight log, trend chart, BMI, BMR, goal progress (optional).
7. **Settings**: sleep window, week start day, theme, export/import data, reminders on/off.

## Amount habits (water, protein, calories, pages read, steps)
- A habit can have a numeric daily target and a unit chosen by the user, for example 3 L of water, 120 g of protein, 2000 kcal, 20 pages.
- Quick buttons add to the day's total (for example +250 ml, +500 ml, or a custom amount). Entries can be undone or edited. A progress bar shows total vs target.
- Amounts can be simple user-entered numbers. A food database, barcode scanning, and meal logging are a much larger feature and stay out of scope for now.
- Nutrition targets are optional, have no default values, and use neutral wording. Nothing is pushed on the user.

## Planned time vs actual time
- A plan block is the intention (for example guitar 09:30-09:50). Completion is recorded per day, so doing it at 16:00-16:20 counts as done for that day, exactly like doing it on time.
- Tapping Done records the current time as the actual time by default; the user can edit start time and minutes. No reschedule step is needed.
- Items not done yet stay visible on Today as pending until the day ends. The user can also "Move to later" to change the planned slot for that day only.
- Timed habits can have several sessions in a day (for example 10 + 10 minutes); the habit counts as done when total minutes reach the target, or when the user marks it done.
- Past days can be edited (forgot to log yesterday).
- Stats treat late completion as a normal success. An optional detail shows planned vs actual time, with no negative wording.
- Day boundary: a day starts at the user's chosen time (default 03:00), so finishing at 00:30 still counts for the previous day.

## Progress and motivation
- **Day:** a progress ring (done / planned), planned vs actual time, remaining free time.
- **Week:** bar chart of daily completion, streaks, time per category, and weekly goals.
- **Month:** calendar heatmap (darker = more done), monthly goals, best and worst days.
- Streaks are forgiving: rest days and skipped days (with a reason) do not break a streak. Missed days never show guilt messages; the tone is encouraging.
- A short weekly review: what went well, what to change, one tap to adjust next week's plan.

## Health section (optional, separate from habits)
- The user can turn it on or off. Off by default until they open it.
- **Profile:** height, optional age/birth year and the body-formula setting needed for BMR; units in kg/lb and cm/ft-in.
- **Entries:** log weight whenever they like (daily, weekly, monthly). Past entries can be edited or deleted.
- **Calculated automatically:** BMI = weight(kg) / height(m)^2, and BMR using the Mifflin-St Jeor equation (needs weight, height, age, and a formula setting; the user may skip BMR). Optional daily energy estimate if an activity level is chosen.
- **Trend line:** a moving average over the raw points, because body weight naturally fluctuates day to day. The chart shows both so small ups and downs do not discourage the user.
- **Goal:** lose, gain, or maintain, with a target and a progress bar. The app warns gently about unusually fast targets and suggests speaking to a professional for medical goals.
- **Age rule:** the profile asks for birth year. For users under 18, BMI and BMR are hidden (adult formulas do not suit growing bodies), and weight-goal features are not offered.
- **Wording and safety:** BMI and BMR are estimates and screening tools, not diagnoses, and BMI can mislead for very muscular people, children, and others. No shaming language, no pushing weight loss, and the app is not medical advice. Health data stays on the device by default; cloud sync of health data is a separate opt-in. The user can export or delete all health data at any time.
- Possible later integration: Apple Health and Google Health Connect (read-only, opt-in).

## Features by version
**MVP**: habit CRUD with schedules, Today checklist, logs, streaks, local storage.
**V1**: Day Budget, Planner timeline, templates, tasks, goals, stats, local reminders.
**V2**: cloud login and sync, PWA install, data export, weekly review, Android build.
**Later**: iOS build, widgets, calendar integration, AI planning assistant, desktop wrapper.

## Out of scope for now
Social features, payments, team sharing, gamification beyond streaks.

## Planning model: habits are WHAT, plans are WHEN
- A **habit** is something the user does (name, type, duration).
- A **day plan** is a named, reusable arrangement of habits and tasks on the timeline (for example "Weekday", "Weekend", "Exam day").
- A **week pattern** assigns a day plan to each weekday. The user chooses the freedom they want:
  - the same plan every day,
  - one plan for some days and another for the rest (for example Mon-Fri vs Sat-Sun),
  - a different plan for every day of the week.
- **Overrides:** change one specific date ("just today") or all future matching days ("every Tuesday from now on").
- **Routine periods:** a pattern can have a date range (for example an exam month or a vacation), after which the previous pattern resumes. The month view shows each date's plan.
- **Quick actions:** copy a day to other days, copy a week, duplicate a plan, skip a day, rest day.
- **Flexible habits:** a habit with a weekly target ("3 times a week, any day") is not tied to a plan and appears in a "Flexible" section on Today.

## Data model
All records have: `id` (uuid), `createdAt`, `updatedAt`, `deletedAt` (soft delete, needed for sync).
Dates are local date strings `YYYY-MM-DD`. Times of day are minutes since midnight (0-1439).

**Habit**: name, category, icon, color, kind (`check` | `timed` | `amount`), targetMinutes?, targetAmount?, unit? (for example ml, glasses, g, kcal), weeklyTarget? (for flexible habits not tied to a day), startDate?, endDate?, reminderMinutes?, defaultStartMinutes?, archived, sortOrder.

**HabitLog**: habitId, date (the day it counts for), status (`done` | `skipped` | `partial`), sessions? [{startMinutes, minutes}] (when it was actually done), entries? [{time, amount}] (for amount habits, for example +250 ml), note?. Unique per (habitId, date). Completion belongs to the day, not to the planned time slot.

**Task**: title, estimateMinutes?, priority, dueDate?, status (`todo` | `done`), goalId?.

**PlanBlock**: date, startMinutes, durationMinutes, habitId? or taskId? or title.

**DayPlan**: name, items [{habitId | taskId | title, startMinutes, durationMinutes}].

**WeekPattern**: name, assignments {mon..sun: dayPlanId | null}, startDate?, endDate? (routine period), priority.

**PlanOverride**: date, dayPlanId | null (rest day) | custom items.

**HealthProfile**: heightCm, birthYear?, sexForFormula? (optional, used only for BMR), activityLevel?, unitSystem.

**HealthEntry**: date, weightKg, note?, optional extra measures (waist, body fat) later.

**HealthGoal**: kind (`lose` | `gain` | `maintain`), targetWeightKg, targetDate?.

**Goal**: title, period (`week` | `month`), periodStart, metric (`habit_completions` | `minutes_in_category` | `tasks_done`), target, habitId? or category?.

**Settings**: dayStartMinutes (when a new day begins, default 03:00 so late-night activity counts for the day the user is still living), sleepStartMinutes, wakeMinutes (user-defined sleep window), tipsEnabled, weekStartsOn, theme, remindersEnabled.

Streaks and stats are calculated from HabitLog, never stored.

## Habits are created by the user
Every habit, task, and routine is created by the user: name, category, duration, schedule, reminder. Nothing is hard-coded.
- First run starts empty, with an optional "Add some examples" choice (generic ones such as Drink water, Stretch, Read, Walk). Examples are normal habits the user can edit or delete.
- Optional starter templates (Morning, Night, Workday) are also generic and fully editable.
- No personal data of the app's author is stored in the code, docs, or database seeds.

## Time units
- All durations are stored as whole minutes (integers) and displayed as `1h 30m`.
- Day Budget and totals add up minutes and display hours and minutes.

## Sleep window
- The user sets their own sleep window: bedtime and wake time (for example 23:00 to 07:00, or 00:00 to 08:00). Duration is calculated, including windows that cross midnight.
- The app shows a gentle, dismissible tip that most adults are commonly advised to aim for about 7 to 9 hours. It never blocks or forces anything.

## Tips and recommendations
- Optional wellbeing tips (sleep, movement, hydration, breaks, wind-down time) shown as suggestions.
- Always dismissible, can be turned off in Settings, and never prevent the user from planning how they want.
- General guidance only, not medical advice.

## Look and feel
- Clean, minimal, dark by default. Light mode and "follow system" also supported.
- Calm colors, generous spacing, one accent color, readable type. Colors and spacing live in design tokens so the theme can change later.

## Planner interaction
- Tap or click an empty slot on the 24-hour timeline to add a block (opens a small form or bottom sheet).
- Drag to move and resize blocks where pointer input allows it.
- Every action also has a non-drag alternative (form fields, buttons), for accessibility and small phone screens.

## Privacy and security
- No secrets, API keys, personal paths, emails, or personal routines in the repo, docs, or front-end bundle.
- User data stays on the device until the user signs in and enables sync. Synced data is protected by row-level security.
- Users can export and delete all their data.

## Definition of done (per feature)
Works offline, has tests for logic, passes lint/typecheck/CI, looks right in light and dark mode on a phone-width screen.


## Revised roadmap
- **MVP:** user-created habits, Today checklist, logs, day plans and week pattern (basic), daily progress ring.
- **V1:** timeline planner with overrides and routine periods, goals, week and month progress, reminders (with Done/Snooze actions).
- **V1.5:** Health section (profile, weight log, trend, BMI, BMR, goal).
- **V2:** cloud account and sync, PWA install, export/import, Android build, weekly review.
- **Later:** iOS, widgets, focus timer for timed habits, calendar import, health platform integration, voice quick-add, multiple languages.

## UX principles
1. Today is the home screen and shows what to do next.
2. Common actions take one tap. Prefer undo over confirmation dialogs.
3. Smart defaults, minimal typing; quick-add accepts a name and a duration.
4. Reminders are actionable (Done, Snooze, Skip) and limited, never spammy.
5. Fast to open, works offline, no required account to start.
6. Encouraging tone; forgiving streaks; no guilt.
7. Show only the numbers that help; hide advanced metrics until asked.
8. Everything is editable later, and the user's data is exportable.
