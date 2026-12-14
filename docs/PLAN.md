# Aqua grove — project structure and milestone plan

## Context

`docs/SPEC.md` describes a water reminder PWA for a small group of friends. Each week you grow a tree, and drinks water it. Finished trees go into a forest. It has a Next.js client, a Supabase backend (Postgres + RLS, pg_cron, Edge Functions), Web Push, and Vietnamese and English text. The repo is empty apart from the spec. This plan sets up the project layout and a build order based on the spec's "MVP build order". Nothing from Phase 2, Phase 3 or "Maybe" gets built.

### Decisions made with you

- **Join day is not evaluated.** The first evaluated day is the first full app day after joining. "No evaluated days when the week ends" means the seed is not planted and carries over to the next week.
- **Comeback flag:** any day under 70% sets `comeback_ready`, even at stage 0. The flag lives on the tree row, so every new seed starts with it off.
- **Bedtime reminder is one shot.** It's checked once, on the first 15-minute run at or after sleep − 60. If it's skipped then (snoozed, or a reminder in the last 30 min), there's no bedtime reminder that day. I'll also stop daytime reminders from sleep − 60 onward, so the two don't overlap. Tell me if you want that changed.
- **Abuse guard:** Supabase's built-in per-IP limit on anonymous sign-ins (`config.toml`). No captcha.

## Project structure

```
aqua-grove/
├── docs/SPEC.md
├── src/
│   ├── app/                     # App Router. No locale in the URL (locale comes from a cookie / profile)
│   │   ├── layout.tsx, manifest.ts
│   │   ├── onboarding/          # steps: language → inputs → goal → home-screen guide → notifications → seed
│   │   ├── (main)/page.tsx      # home: tree + drink button
│   │   ├── forest/  settings/
│   ├── components/              # DrinkButton, CupChips, UndoToast, Tree (procedural SVG), …
│   ├── lib/
│   │   ├── supabase/            # browser + server clients (@supabase/ssr)
│   │   ├── offline-queue.ts     # IndexedDB queue (idb), keyed by client UUID
│   │   └── push.ts              # subscribe / unsubscribe
│   ├── i18n/                    # next-intl request config (no i18n routing)
│   └── messages/{vi,en}.json    # every screen, tree names, notification copy
├── public/sw.js                 # hand-written service worker: push, notificationclick, actions, drink queue
├── supabase/
│   ├── config.toml
│   ├── migrations/              # one SQL file per milestone; RLS on every table
│   ├── seed.sql
│   └── functions/
│       ├── _shared/game/        # ← the PURE game-rules module (no dependencies, see below)
│       │   ├── goal.ts appDate.ts evaluation.ts vitality.ts reminders.ts week.ts index.ts
│       │   └── *.test.ts        # Vitest
│       ├── _shared/push-copy/   # reminder text in vi and en (5–10 variants per tone, written natively)
│       ├── evaluate-days/index.ts
│       └── send-reminders/index.ts
├── vitest.config.ts, tsconfig.json (strict), package.json
```

**Why the game module lives in `supabase/functions/_shared/game/`:** Supabase's docs say shared Edge Function code should go in `functions/_shared` and be imported by relative path. Code outside the `supabase/` folder isn't reliably bundled on deploy. Next.js imports the same files through a tsconfig alias `@game/*`. The module:

- uses explicit `.ts` import extensions (Deno needs them; set `allowImportingTsExtensions` in tsconfig),
- has no npm dependencies. Time zone maths uses `Intl.DateTimeFormat`, which works the same in Node, the browser and Deno,
- takes `now` and all state as plain arguments and returns new state. No I/O and no clock reads, so it's fully testable.

### Game module API (draft)

- `computeGoal(weightKg, activity)` → round to the nearest 100, clamp to 1,200–4,000
- `appDate(instant, timeZone)` → `YYYY-MM-DD` with the 03:00 boundary. `weekStart(appDate)` → Monday
- `cappedPct(intakeMl, goalMl)` → capped at 150. `capSingleLog(ml)` → at most 1,000
- `evaluateDay({stage, comebackReady}, pct)` → `{stageAfter, comebackReady, bonusApplied}` (stays within 0–7)
- `daysToEvaluate({lastEvaluated, joinAppDate, nowLocalAppDate})` → list of days to catch up, in order. Handles skipped days (travelling east), the join day, and each day at most once
- `weekRollover(tree, evaluatedDays)` → plant or carry over (late joiner)
- `expectedPct(now, wake, sleep, tz)`, `vitality(actualPct, expectedPct)` → happy / thirsty / wilting. Handles a sleep time after midnight
- `growthTicks(pct)` → 0–4
- `nextGap(ignoredStreak)` → 60, 60, 120, 240 (cap). `shouldSendDaytime(state, ctx)`, `shouldSendBedtime(state, ctx)`, `applySent/applyDrink/rollReminderDay`
- `toneFor(nthReminder)` → cute / dramatic / bedtime

## Milestones (I stop after each one and wait for your review)

**M0 — Scaffold + game rules (test-first).**
`create-next-app` (TS strict, App Router, ESLint), Vitest, `supabase init`, `git init`, path alias, empty next-intl setup with `vi.json`/`en.json`. The complete game module with tests:

- the example week 100,100,40,80,100,100,100 → 1,2,1,1,3,4,5 (planted at stage 5)
- stage floor (0 with a −2 day) and ceiling (7 with a +2 day)
- comeback flag set at stage 0, kept through hold days, cleared by a bonus day
- 150% cap and the 1,000 ml single-log cap. Goal formula and clamping
- app_date around 03:00, and in different time zones
- time zone change: travelling east skips a day with no penalty, travelling west doesn't evaluate a day twice
- late joiner: join day not evaluated, so a seed with no evaluated days carries over. A mid-week joiner gets planted
- backoff 60/60/120/240 then stays at 240, reset when you drink, daily limit of 5
- bedtime: sent despite backoff or the daily limit; skipped if snoozed or reminded within 30 min; one shot; not counted toward the 5
- waking window that wraps past midnight; vitality bands

**M1 — Anonymous auth, onboarding, goal, vi/en.** Migration: `profiles` (+RLS; also `pending_goal_ml`, `goal_changes_on` so that "goal changed mid-day applies from the next day" works; `created_app_date` for the join-day rule). Silent `signInAnonymously` on first launch, rate limit in `config.toml`. Onboarding steps 1–3 and 6, a language toggle preselected from `navigator.language`, `locale` saved to the profile and a cookie. Device time zone stored with the profile. (Steps 4–5, home-screen guide and notification permission, come in M5, where push exists.)

**M2 — Drink logging.** Migration: `drinks` (+RLS, a check that amount ≤ 1,000, `app_date` computed on the client from `drunk_at` and checked by a DB function). Big button, cup chips + custom amount, a 5-second undo toast, edit/delete only for today. IndexedDB queue with a client UUID, `upsert … on conflict do nothing`, and sync on `online`/app open. A minimal service worker caches the app shell for offline use.

**M3 — Procedural SVG tree.** A `Tree` component driven by `(stage, vitality, renderSeed)`: 8 stages, 3 vitality looks, blossoms at stage 7, a dry seed at stage 0. Growth tick animations and the "Grows tonight" preview. I'll load the frontend-design skill for the look. Small tests that rendering is the same for the same seed.

**M4 — Evaluation job + weekly planting.** Migration: `trees`, `daily_results` (+RLS; writes only by the service role). Edge Function `evaluate-days` uses the game module: catches up missing days in order, applies the comeback bonus, plants on Monday and gives a new seed, carries over a late joiner's seed. Partial unique index: one growing tree per user. pg_cron runs hourly at :05 → `net.http_post`. Rerunning is safe thanks to the unique key. A Deno test hits the function locally against seeded data.

**M5 — Reminders + Web Push.** Migrations: `push_subs`, `reminder_state` (+ `goal_reached_sent`, `new_week_sent`). VAPID keys stored as function secrets. Edge Function `send-reminders` runs every 15 min: daytime, bedtime, goal-reached and new-week messages, in the right tone and locale; 404/410 subscriptions get deleted. Service worker: the `push` event, action buttons "Drank a glass" / "Snooze 30 min" (the drink is logged through the IndexedDB session mirror + queue). On iOS, tapping a notification opens the app. Onboarding steps 4–5 (home-screen guide for each platform, notification permission) + a dismissible banner if notifications are denied.

**M6 — Forest view.** A grid with the newest tree first, week labels formatted for each locale ("17–23 Nov" / "17–23/11"), a detail sheet with each day's intake and stage change, and totals (trees planted, perfect weeks, streak of weeks at stage 5 or higher).

**M7 — Pause, dormancy, Settings.** Pause (paused days count as holds and send no reminders, at most 7 per month). Rules added to the game module with tests, plus a `pauses` table. Dormancy after 14 days with no drinks (no reminders, no planting, fresh seed on return). Settings: all onboarding inputs, language, reminders on/off, pause button, the warning about losing your data.

## Cross-cutting

- Every table: `enable row level security` + policies with `user_id = auth.uid()`. Job writes use the service role. Types generated with `supabase gen types`.
- Before using each library (next-intl, @supabase/ssr, web-push in Deno, pg_cron/pg_net) I'll check its current docs with Context7.
- Commits at the end of each milestone, only after you've reviewed it.

## Verification

- `npx vitest run` — game module tests (M0 onward), and they must stay green at every milestone.
- `supabase start` + `supabase db reset` applies the migrations. RLS checked with a SQL test (user A can't read user B's rows).
- M4/M5: `supabase functions serve` + call it with curl using a fake `now`, check `daily_results`/`trees`, and check that a push arrives in Chrome (localhost works for push).
- UI: `npm run dev`, then go through onboarding → logging → offline logging (DevTools offline) → sync, in vi and en; check in the browser with screenshots.

