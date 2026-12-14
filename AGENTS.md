# AGENTS.md

Instructions and project context for AI coding agents working on **Aqua grove** (`aqua-grove`).

## Project Overview

Aqua grove is a lighthearted water-reminder PWA for a small group of friends. Each week a user grows one tree from a seed (Monday–Sunday); logging drinks waters it; finished trees are planted into a personal forest.

- **Scope:** MVP only (individual loop end-to-end). Phase 2 (account linking, stats, extra species), Phase 3 (social/friends), and "Maybe" features are **out of scope**.
- **Languages:** Vietnamese (`vi`) and English (`en`) from day one, covering all UI copy, tree names, and push notifications.

## Source of Truth

- [docs/SPEC.md](docs/SPEC.md) — Product specification, game mechanics, data model, edge cases, i18n, and MVP scope.
- [docs/PLAN.md](docs/PLAN.md) — Planned directory layout, architectural decisions, and milestone build order (`M0`–`M7`).
- [PROGRESS.md](PROGRESS.md) — Current milestone status, completed work, and session handoff notes. **Read this first at the start of every session and update it as work progresses.**

## Tech Stack & Architecture

- **Frontend:** Next.js (App Router, TypeScript `strict`), ESLint, `next-intl` (cookie/profile-based locale; **no** locale prefix in URLs), hand-written PWA service worker (`public/sw.js`), IndexedDB (`idb`) for offline drink queue and Supabase session mirror.
- **Backend:** Supabase (Postgres with Row-Level Security on every table, anonymous auth with built-in per-IP rate limit in `supabase/config.toml`, Deno Edge Functions, `pg_cron` + `pg_net` scheduled jobs).
- **Push:** Web Push with VAPID keys stored as Edge Function secrets (`web-push` in Deno).
- **Testing:** Vitest for pure game rules (`npx vitest run`), Deno tests / local `supabase functions serve` for Edge Functions, and RLS SQL checks.

### Shared Game Module (`supabase/functions/_shared/game/`)

All core game rules live in `supabase/functions/_shared/game/` so both Next.js (via `@game/*` tsconfig path alias) and Supabase Edge Functions (via relative imports) share the exact same logic:

- **Zero npm dependencies** (use `Intl.DateTimeFormat` for timezone math so behavior matches across Node, browser, and Deno).
- **Explicit `.ts` import extensions** (required by Deno; enable `allowImportingTsExtensions` in `tsconfig.json`).
- **Pure functions only:** pass `now` and state as plain arguments; no I/O or clock reads.

## Key Domain Rules & Decisions

1. **App day & week:** An app day runs `03:00`–`03:00` in the user's local timezone. Weeks run Monday–Sunday. Sleep times after `03:00` (night shifts) are out of scope for MVP.
2. **Goal calculation:** `round_100(weight_kg * 35 * activity_multiplier)` (`0.9` couch, `1.0` normal, `1.2` sporty), clamped to `1,200–4,000 ml`. Mid-day goal changes apply starting the next app day (`pending_goal_ml` + `goal_changes_on`).
3. **Logging caps:** Single log capped at `1,000 ml`. Daily progress toward the tree capped at `150%`.
4. **Daily evaluation & comeback:** Stages `0–7`. Daily change: `≥100%` → `+1`, `70–99%` → `0`, `30–69%` → `-1`, `<30%` → `-2`. Any day under `70%` sets `comeback_ready` on the `trees` row (even at stage `0`); the next `≥100%` day gives `+2` and clears the flag.
5. **Join day & rollover:** Join day is not evaluated. A tree with no evaluated days at week end is not planted; its seed carries over to the next week.
6. **Reminders:** Checked every 15 min. Daytime backoff is `60, 60, 120, 240` min (resets on drink, max 5/day) and stops from `sleep - 60` onward. Bedtime reminder is one-shot at `sleep - 60` (skipped if snoozed or reminded within 30 min; does not count toward the 5/day limit).
7. **Abuse guard:** Supabase built-in per-IP rate limit on anonymous sign-ins (`config.toml`). No captcha.

## Working Conventions

- **Milestone cadence:** Implement one milestone at a time (`M0` → `M7` as defined in `docs/PLAN.md`). Stop after each milestone for user review before committing.
- **Database & RLS:** Every table must have `enable row level security` and `user_id = auth.uid()` policies. Scheduled job writes use the service role. Regenerate TypeScript types with `supabase gen types` after schema changes.
- **Library docs:** Check current documentation (e.g., via Context7 or official docs) before integrating `next-intl`, `@supabase/ssr`, `web-push` in Deno, or `pg_cron`/`pg_net`.
- **Verification:** Keep `npx vitest run` green at every milestone. Verify migrations with `supabase start` / `supabase db reset` and RLS SQL checks.

## Progress Tracking Protocol

- **On session start:** Check `PROGRESS.md` for the current milestone, open tasks, and recent notes.
- **During work:** Update task checkboxes and status in `PROGRESS.md` as steps are completed or blocked.
- **On milestone completion or handoff:** Record what was built, how it was verified, any deviations from `docs/PLAN.md`, and what comes next in `PROGRESS.md`.
