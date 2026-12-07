# DESIGN

Direction: clean, calm, minimal, dark by default. Mobile-first (360-430px wide), scales up to tablet and desktop. Light mode and "follow system" are supported through the same tokens.

## Design tokens (dark)
| Token | Value | Use |
|---|---|---|
| background | #0B0D10 | app background |
| surface | #12161B | cards, sheets |
| surface-raised | #181D24 | hover, selected |
| border | #1F252C | dividers, outlines |
| text | #E6E9EE | primary text |
| text-muted | #8B94A1 | secondary text |
| accent | #2DD4BF | one accent: progress, primary buttons, focus ring |
| success | #4ADE80 | completed |
| warning | #FBBF24 | pending or attention (never alarming) |
| danger | #F87171 | delete only |

- Font: Geist (already installed). Sizes: 12 / 14 / 16 / 20 / 28. Numbers use tabular figures.
- Radius: 12px cards, 999px chips and progress bars. Spacing scale: 4 / 8 / 12 / 16 / 24 / 32.
- Motion: 150-250ms ease-out. Respect "reduce motion".
- Touch targets at least 44px. Contrast at least WCAG AA.
- Category colors are muted tints, not saturated.

## Navigation
Bottom tab bar on phones (Today, Plan, Progress, Health, Settings); left sidebar on desktop. A floating "+" button opens Quick Add.

## Screen 1: Today (home)
- Header: greeting-free, just the date and a small progress ring (done / planned).
- Day Budget bar: sleep | planned habits | free time, with hours and minutes.
- "Next up" card: the next planned item with time, a big Done button, and a Move to later action.
- Timeline list of today's items in time order. Each row: checkbox, name, planned time, duration, category dot. Done rows are dimmed with the actual time. Amount habits (for example water) show a bar and +250 / +500 buttons.
- "Flexible" section for habits with weekly targets.
- Empty state: "Nothing planned yet" with buttons "Add a habit" and "Add some examples".
- Swipe or tap to complete; undo toast after every action.

## Screen 2: Add / edit habit (bottom sheet)
- Name (autofocus), type chips: Check, Timed, Amount.
- Timed: duration with quick chips (10, 15, 20, 30, 45, 60 min) and a custom field. Amount: target number and unit (ml, L, glasses, g, kcal, pages, custom) with quick-add step sizes.
- Category (chips), icon and color (optional, collapsed).
- Reminder toggle with time. Advanced section collapsed: weekly target, start and end date.
- "Add to plan" row: choose a day plan and a time, or "Add later". Primary button: Save.
- Quick Add mode: type "Guitar 20" and a smart default creates a timed habit of 20 minutes.

## Screen 3: Plan (day plans and week pattern)
- Top: segmented control Day | Week | Month.
- Day: a vertical 24-hour timeline. Sleep window shaded. Tap an empty slot to add a block; drag to move and resize; tap a block to edit. A summary strip shows total planned time and free hours.
- Week: seven rows (Mon to Sun), each showing its assigned day plan name. Tap a row to pick a plan or create one. "Copy to..." and "Apply to Mon-Fri" shortcuts.
- Month: calendar showing the plan name or a dot per date; tap a date to override or mark a rest day.

## Later screens
Progress (day ring, week bars, month heatmap, streaks), Goals, Health, Settings (sleep window, day start, theme, tips, export).

## Prompt for a design tool (Figma Make, Stitch, or similar)
"Design a mobile-first dark-mode habit and daily routine planner. Style: clean, calm, minimal, lots of spacing, one teal accent (#2DD4BF) on near-black surfaces (#0B0D10 background, #12161B cards), Geist font, 12px rounded cards. Screens: (1) Today: date header with a small progress ring, a Day Budget bar showing sleep, planned habits and free time, a Next Up card with a large Done button, a time-ordered checklist (including a water habit with +250 ml / +500 ml buttons and a progress bar), and a floating plus button. (2) Add Habit bottom sheet: name field, type chips (Check, Timed, Amount), duration chips (10, 15, 20, 30, 45, 60 min), category chips, reminder toggle, 'Add to plan' row, and a Save button. (3) Plan screen: segmented control Day / Week / Month; the Day view is a vertical 24-hour timeline with a shaded sleep window and draggable blocks. Include a bottom tab bar: Today, Plan, Progress, Health, Settings. No gradients, no illustrations, no clutter. Accessible contrast and 44px touch targets."
