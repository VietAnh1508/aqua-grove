# Water Reminder App – Specification

Nov 21, 2026 · @Thien Viet Anh Tong

## Overview

A lighthearted PWA that reminds friends to drink water and turns each drink into watering a tree. Every week a user grows one tree from a seed; finished trees are planted into a personal forest that shows their hydration history at a glance.

- **Audience:** a small group of friends, installed from a shared link, not an app store.
- **Tone:** playful and forgiving. Guilt is allowed, punishment is not.
- **MVP focus:** the individual experience only.
- **Non-goals for MVP:** friends, pokes, leaderboards, shared groves, alternate pets (cat, fish), medical accuracy beyond a sensible rule of thumb.

## Platform and architecture

The app is a Next.js PWA backed by Supabase; reminders need a server because a PWA cannot schedule its own background notifications.

- **Client:** Next.js PWA, installable to the home screen, with a service worker for push and notification actions. Trees are procedural SVG driven by stage, vitality and a per-tree random seed.
- **Auth:** Supabase anonymous sign-in on first launch. Email or Google linking comes in phase 2. Anonymous sign-in is protected with captcha or rate limiting.
- **Data:** Supabase Postgres with row-level security on every table.
- **Jobs:** pg_cron triggers Supabase Edge Functions for the daily evaluation and for reminders.
- **Push:** Web Push with VAPID keys, sent from the Edge Function using the `web-push` library.

### Platform constraints

- **iOS:** push works only after Add to Home Screen, on iOS 16.4 or later. Notification action buttons are limited, so tapping opens the app.
- **Android and desktop:** push and action buttons work from the browser or the installed app.
- **Browser extension:** out of scope; the PWA covers phones and laptops.

## Onboarding and daily goal

Onboarding takes under a minute and ends with a computed daily goal the user can adjust.

1. Silent anonymous sign-in (Supabase) on first launch. No email, no password. The first screen shows a Vietnamese / English toggle, preselected from the device language.
2. Inputs:
   - Weight in kg (slider, 35–150).
   - Activity level: couch / normal / sporty.
   - Wake time and sleep time (defaults 07:00 and 23:00).
   - Default cup size: 150 / 250 / 350 / 500 ml (default 250).
3. Show the goal ("Your tree needs about 2.1 L a day") with a stepper to adjust in 100 ml steps.
4. Add to Home Screen guide, detected per platform. Required on iOS for push.
5. Request notification permission, after the guide, with a short reason.
6. Hand over the first seed.

### Goal formula

```latex
\text{goal}_{ml} = \text{round}_{100}\left(\text{weight}_{kg} \times 35 \times m_{activity}\right)
```

| Activity | Multiplier |
| -------- | ---------- |
| Couch    | 0.9        |
| Normal   | 1.0        |
| Sporty   | 1.2        |

The goal is clamped to 1,200–4,000 ml. The timezone is read from the device and stored with the profile. All inputs are editable later in Settings.

## Drink logging

Logging a drink is one tap and always feels instant, online or offline.

- **Main button:** a large button on the home screen logs the default cup size.
- **Other sizes:** chips under the button (150 / 250 / 350 / 500 ml) plus a custom amount.
- **Undo:** a toast for 5 seconds after each log. Later edits and deletes are allowed only for today's drinks.
- **From notifications:** action buttons "Drank a glass" (default cup) and "Snooze 30 min". On iOS, where actions are limited, tapping the notification opens the app on the button.
- **Offline:** drinks are written to a local queue with a client-generated UUID and synced when online, so retries never duplicate.
- **Progress unit:** percent of the daily goal in ml, never a count of drinks.

### Rules

- A single log is capped at 1,000 ml.
- Daily progress counted toward the tree is capped at 150% of the goal. Drinking more never earns extra growth.
- No backdating to previous days in the MVP. A drink belongs to the day it was logged in.

## Tree mechanics

Each tree has two independent layers: a **stage** (0–7) that changes once a day, and a **vitality** that changes with every drink.

### Stages

| Stage | Name              | Typical day reached          |
| ----- | ----------------- | ---------------------------- |
| 0     | Seed              | Given Monday morning         |
| 1     | Sprout            | After Monday                 |
| 2     | Seedling          | After Tuesday                |
| 3     | Sapling           | After Wednesday              |
| 4     | Young tree        | After Thursday               |
| 5     | Bushy tree        | After Friday                 |
| 6     | Mature tree       | After Saturday               |
| 7     | Big blooming tree | After Sunday, a perfect week |

The stage never goes below 0 or above 7.

### The app day

An app day runs from 03:00 to 03:00 in the user's local time, so a late-night glass counts toward the day it belongs to. The daily evaluation runs at 03:00 local.

### Daily evaluation

| Day's intake (% of goal) | Stage change |
| ------------------------ | ------------ |
| 100% or more             | +1           |
| 70–99%                   | 0 (hold)     |
| 30–69%                   | −1           |
| Under 30%                | −2           |

**Comeback bonus:** a decay sets a `comeback_ready` flag. The next day that reaches 100% gives +2 instead of +1 and clears the flag. Hold days in between keep the flag.

Example week: 100%, 100%, 40%, 80%, 100%, 100%, 100% gives stages 1, 2, 1, 1, 3, 4, 5. The tree is planted at stage 5.

### Vitality (intraday look)

Vitality is computed live from today's intake compared with where the user should be by now. Expected progress is the share of today's waking hours already passed.

| Vitality | Condition                          | Look                                       |
| -------- | ---------------------------------- | ------------------------------------------ |
| Happy    | On pace or ahead, or goal reached  | Upright leaves, wet soil, sparkles         |
| Thirsty  | Behind pace by 15–35 points        | Leaves droop slightly, soil lightening     |
| Wilting  | Behind pace by more than 35 points | Drooping, browning leaf tips, cracked soil |

### Growth ticks

The day's goal is split into 4 ticks at 25%, 50%, 75% and 100%. Each tick plays a small animation (a splash, a new bud), so roughly every 2–3 drinks show visible progress. Reaching 100% shows a preview: "Grows tonight".

## Weekly cycle and forest

One tree per week, Monday to Sunday in the user's local time; every finished tree is planted into the forest whatever its size.

1. **Monday 03:00:** Sunday's evaluation runs, then the current tree is planted at its final stage.
2. A new seed (stage 0) is handed over immediately, with a short "New week, new seed" moment on next open.
3. During the week, the daily evaluation moves the stage as described in Tree mechanics.

### Planting rules

- The planted tree keeps its final stage. Its size in the forest matches that stage.
- Stage 7 trees get blossoms. Stage 0 trees are planted as a small dry seed, as a gentle joke.
- Each tree gets a random seed value at creation, so procedural rendering makes every tree look slightly different.
- **Mid-week joiners** get a seed on their first day and follow the normal rules. Their first tree is naturally smaller and labeled "Your first tree".
- **Late joiners:** if a tree has no evaluated days when the week ends, it is not planted. The seed carries over into the next week.

### Forest view

- A scrollable grid of planted trees, newest first, each labeled with its week (for example "17–23 Nov").
- Tapping a tree shows that week's daily results: intake per day and stage changes.
- Simple totals at the top: trees planted, perfect weeks, current streak of weeks at stage 5 or higher.

## Reminders

Reminders are pace-based Web Push notifications sent by the server, only during waking hours, and they back off when ignored.

### When to send

The reminder job runs every 15 minutes. A user gets a push only if all of these hold:

- Local time is between wake time + 30 min and sleep time − 30 min.
- Today's intake is under 100% of the goal.
- Intake is behind expected pace by at least 15 points.
- No drink logged in the last 60 minutes.
- The current backoff gap has passed since the last reminder, and not snoozed.
- Fewer than 5 daytime reminders sent today.

Exponential backoff: the gap between reminders starts at 60 minutes and stays there for the first 2 ignored reminders in a row (ignored means no drink within 60 minutes). Logging a drink resets the gap to 60 minutes. After 3 reminders ignored in a row, the gap doubles with each further ignore, up to 4 hours (60, 60, 120, 240 minutes). Daytime reminders stop at the daily limit of 5; the bedtime reminder still goes out.

**Bedtime reminder:** one reminder at sleep time − 60 minutes if today's intake is under 100%, whatever the backoff state. It is skipped only if the user is snoozed or got a reminder in the last 30 minutes. It does not count toward the daytime limit.

### Tone escalation

| Reminder of the day | Tone             | Example                                              |
| ------------------- | ---------------- | ---------------------------------------------------- |
| 1–2                 | Cute             | "Your tree looks a little thirsty"                   |
| 3–4                 | Dramatic         | "The leaves are turning brown. This is on you."      |
| Bedtime             | Gentle last call | "One more glass before bed? The tree sleeps better." |

Write 5–10 variants per tone and pick at random, so messages don't repeat.

### Other notifications

- **Goal reached:** one celebratory message, then silence for the day.
- **New week:** Monday morning at wake time, "Your new seed is here" with last week's tree size.
- Users can turn reminders off entirely in Settings; the game still works without them.

## Languages

The app ships in Vietnamese and English from the MVP, covering every screen, notification and tree name.

- **Default:** detected from the device language on first launch. `vi` gets Vietnamese; anything else gets English.
- **Switching:** a language toggle on the first onboarding screen and in Settings. The change applies instantly in the app and to the next push.
- **Storage:** the choice is saved as `profiles.locale` (`vi` or `en`), because push messages are composed on the server.
- **Library:** `next-intl` with one JSON message file per language. Missing keys fall back to English.
- **Reminder copy:** written natively in each language, not translated, since the jokes rarely survive translation. Each tone needs 5–10 variants per language.
- **Formats:** numbers, volumes and dates follow the locale, for example "2,1 L" and "17–23/11" in Vietnamese, "2.1 L" and "17–23 Nov" in English.

| Stage | English           | Vietnamese       |
| ----- | ----------------- | ---------------- |
| 0     | Seed              | Hạt giống        |
| 1     | Sprout            | Mầm non          |
| 2     | Seedling          | Cây con          |
| 3     | Sapling           | Cây non          |
| 4     | Young tree        | Cây nhỏ          |
| 5     | Bushy tree        | Cây rậm lá       |
| 6     | Mature tree       | Cây trưởng thành |
| 7     | Big blooming tree | Cây lớn nở hoa   |

## Data model and jobs

All data lives in Supabase Postgres with row-level security (`user_id = auth.uid()`) on every table; drinks are raw events and everything else is derived or frozen by jobs.

| Table            | Key columns                                                                                                               | Notes                                       |
| ---------------- | ------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------- |
| `profiles`       | user_id (pk), weight_kg, activity, wake_time, sleep_time, timezone, daily_goal_ml, cup_size_ml, reminders_enabled, locale | One row per user                            |
| `drinks`         | id (client UUID, pk), user_id, amount_ml, drunk_at, app_date                                                              | `app_date` computed with the 03:00 boundary |
| `trees`          | id, user_id, week_start, stage, comeback_ready, status (growing / planted), render_seed, is_first, planted_at             | Exactly one growing tree per user           |
| `daily_results`  | user_id, app_date (unique together), intake_ml, goal_ml, intake_pct, stage_before, stage_after, bonus_applied             | Written by the evaluation job               |
| `push_subs`      | id, user_id, endpoint, p256dh, auth, created_at                                                                           | One row per device                          |
| `reminder_state` | user_id (pk), app_date, sent_today, ignored_streak, current_gap_min, bedtime_sent, last_sent_at, snoozed_until            | Reset when `app_date` changes               |

`daily_results.goal_ml` freezes the goal that applied that day, so later goal changes never rewrite history.

### Scheduled jobs

Both jobs run with pg_cron calling a Supabase Edge Function. VAPID keys are stored as function secrets.

- **Evaluation job, hourly at :05.** Selects users whose local time is in the 03:00 hour and who have no `daily_results` row for the previous app day. It writes the row, updates the tree stage, and on Mondays plants the tree and creates a new seed. The unique key makes reruns safe.
- **Reminder job, every 15 minutes.** Applies the rules in Reminders and sends Web Push to all of a user's subscriptions. Subscriptions that return 404 or 410 are deleted.

### Client

- Next.js PWA with a hand-written service worker for push and notification actions.
- The Supabase session is mirrored into IndexedDB so the service worker can log a drink from a notification action.
- Today's progress and vitality are computed on the client from today's drinks; the server stays the source of truth for stage.

## Edge cases and decisions

These cases have a proposed default; each one can be changed without touching the core rules.

| Case                              | Decision                                                                                                                                                                            |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Goal changed mid-day              | Applies from the next app day. Today keeps the goal it started with.                                                                                                                |
| Timezone changes (travel, moving) | The profile timezone updates when the app opens with a different device timezone. Each app day is evaluated at most once. A day lost by travelling east is skipped with no penalty. |
| Evaluation job missed (outage)    | The next run catches up every missing day in order, so stages stay correct.                                                                                                         |
| Sick day or holiday               | A Pause button freezes the tree: paused days count as holds and send no reminders. Maximum 7 paused days per month.                                                                 |
| Long inactivity                   | After 14 days with no drinks the user goes dormant: no reminders, no planting. On return they get a fresh seed. This keeps forests from filling with dry seeds.                     |
| Notifications denied              | The game works fully without them. A dismissible banner offers to turn them on.                                                                                                     |
| Drink logged offline near 03:00   | `app_date` is computed from `drunk_at` (device time of the tap), not from sync time.                                                                                                |
| Sleep time after midnight         | The waking window wraps midnight. Sleep times after 03:00 (night shifts) are out of scope for the MVP.                                                                              |
| Excessive logging                 | Single logs are capped at 1,000 ml and daily progress at 150%. Extra water earns nothing.                                                                                           |
| Browser data cleared or new phone | The anonymous account is lost in the MVP. Account linking in phase 2 fixes this; until then Settings shows a one-line warning.                                                      |
| Multiple devices                  | One anonymous account per device in the MVP. In phase 2, a linked account can sign in on any device; merging two existing forests is not planned.                                   |

## MVP scope, roadmap and open questions

The MVP ships the solo loop end to end: onboarding, one-tap logging, the weekly tree, reminders and the forest.

### MVP build order

- [ ] Anonymous auth, onboarding and goal calculation, with Vietnamese and English strings from the start
- [ ] Drink button with chips, undo and offline queue
- [ ] Procedural SVG tree: 8 stages and 3 vitality looks
- [ ] Evaluation job with comeback bonus and weekly planting
- [ ] Reminder job, Web Push and notification actions
- [ ] Forest view with week details
- [ ] Pause, dormancy and Settings

### Later phases

- **Phase 2:** account linking (email or Google), stats charts, more tree species unlocked by streaks.
- **Phase 3:** social features: visiting friends' forests, water pokes, shared grove, weekly leaderboard by goal days.
- **Maybe:** alternate companions (cat, fish), seasonal visuals.

### Open questions

- Should the 70–99% hold band be narrower (for example 80–99%) to make the game harder? Decided: keep 70–99% for now and revisit if trees grow too easily.
- Is the 7-day monthly pause limit right, or should pause be unlimited for a friends-only app? Decided: keep 7 days per month for now.
- One tree species for the MVP (decided). Per-tree random variation keeps trees distinct; more species come in phase 2.

