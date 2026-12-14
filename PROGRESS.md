# PROGRESS.md

Tracks implementation progress against the milestone plan in [docs/PLAN.md](docs/PLAN.md) and requirements in [docs/SPEC.md](docs/SPEC.md).

## Current Status

- **Active milestone:** None (ready to start **M0 — Scaffold + game rules**)
- **Repository state:** Documentation only (`docs/SPEC.md`, `docs/PLAN.md`, `AGENTS.md`, `PROGRESS.md`). No application code, `package.json`, or `supabase/` directory exists yet.

---

## Milestones

### M0 — Scaffold + game rules (test-first)
- **Status:** `not started`
- **Scope:**
  - [ ] Initialize Next.js app (`create-next-app`, TypeScript strict, App Router, ESLint)
  - [ ] Configure Vitest, `tsconfig.json` (`@game/*` alias, `allowImportingTsExtensions`), and `supabase init`
  - [ ] Set up minimal `next-intl` config (cookie/profile locale, no URL routing) with `src/messages/vi.json` and `src/messages/en.json`
  - [ ] Implement pure game module in `supabase/functions/_shared/game/` (`goal.ts`, `appDate.ts`, `evaluation.ts`, `vitality.ts`, `reminders.ts`, `week.ts`, `index.ts`)
  - [ ] Add unit tests (`*.test.ts`) covering example week, stage floor/ceiling, `comeback_ready` (including stage 0), 150% / 1,000 ml caps, goal clamping, `03:00` boundary & timezone travel (east/west), late/mid-week joiners, reminder backoff (`60/60/120/240`) & daily limit, one-shot bedtime reminder, midnight-wrapping waking window, and vitality bands
- **Verification:** `npx vitest run` passes all tests.

### M1 — Anonymous auth, onboarding, goal, vi/en
- **Status:** `not started`
- **Scope:**
  - [ ] Migration: `profiles` (+ RLS, `pending_goal_ml`, `goal_changes_on`, `created_app_date`)
  - [ ] Configure anonymous sign-in rate limit in `supabase/config.toml`
  - [ ] Silent `signInAnonymously` on first launch
  - [ ] Onboarding steps 1–3 and 6 (language toggle preselected from `navigator.language`, inputs, goal stepper, first seed)
  - [ ] Persist `locale` to profile and cookie; store device timezone

### M2 — Drink logging
- **Status:** `not started`
- **Scope:**
  - [ ] Migration: `drinks` (+ RLS, `amount_ml <= 1000` check, `app_date` validation function)
  - [ ] Home logging UI: main button, cup chips (`150/250/350/500 ml`), custom amount, 5s undo toast, today-only edit/delete
  - [ ] IndexedDB offline queue (`idb`) with client UUID, `upsert … on conflict do nothing`, sync on `online` / app open
  - [ ] Minimal `public/sw.js` caching app shell for offline use

### M3 — Procedural SVG tree
- **Status:** `not started`
- **Scope:**
  - [ ] `Tree` component driven by `(stage, vitality, renderSeed)` — 8 stages, 3 vitality looks, stage 7 blossoms, stage 0 dry seed
  - [ ] Growth tick animations (`25% / 50% / 75% / 100%`) and "Grows tonight" preview
  - [ ] Determinism tests for `renderSeed`

### M4 — Evaluation job + weekly planting
- **Status:** `not started`
- **Scope:**
  - [ ] Migration: `trees`, `daily_results` (+ RLS, partial unique index for one growing tree per user, service-role writes)
  - [ ] Edge Function `evaluate-days` using `@game/*` / `_shared/game`
  - [ ] `pg_cron` hourly at `:05` → `net.http_post`
  - [ ] Local Deno test against seeded data

### M5 — Reminders + Web Push
- **Status:** `not started`
- **Scope:**
  - [ ] Migrations: `push_subs`, `reminder_state` (`goal_reached_sent`, `new_week_sent`)
  - [ ] Native `vi` and `en` push copy in `supabase/functions/_shared/push-copy/` (5–10 variants per tone)
  - [ ] Edge Function `send-reminders` (every 15 min; daytime, bedtime, goal-reached, new-week; delete 404/410 subs)
  - [ ] Service worker `push` & `notificationclick` handlers ("Drank a glass" / "Snooze 30 min" via IndexedDB session mirror + queue)
  - [ ] Onboarding steps 4–5 (Add to Home Screen guide + notification permission) and dismissible denied-notifications banner

### M6 — Forest view
- **Status:** `not started`
- **Scope:**
  - [ ] Forest grid (newest first, locale-formatted week labels)
  - [ ] Tree detail sheet (daily intake & stage changes)
  - [ ] Totals header (trees planted, perfect weeks, streak of weeks at stage ≥ 5)

### M7 — Pause, dormancy, Settings
- **Status:** `not started`
- **Scope:**
  - [ ] Pause rules in game module + tests + `pauses` table (max 7 days/month)
  - [ ] Dormancy after 14 days with no drinks (no reminders, no planting, fresh seed on return)
  - [ ] Settings screen (onboarding inputs, language, reminders toggle, pause button, data-loss warning)

---

## Decisions & Notes Log

- **2026-11-23 / 2026-12-12 (from `docs/PLAN.md`):**
  - Join day is not evaluated; a seed with no evaluated days at week end carries over to the next week.
  - Any day under 70% sets `comeback_ready` on the `trees` row (even at stage 0).
  - Bedtime reminder is one-shot at `sleep - 60`; daytime reminders stop from `sleep - 60` onward.
  - Anonymous sign-in abuse guard uses Supabase's built-in per-IP rate limit in `config.toml` (no captcha).
- **2026-12-14:** Created `AGENTS.md` and `PROGRESS.md` to track project context and milestone progress.
