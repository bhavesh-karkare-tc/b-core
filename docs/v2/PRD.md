# B-Core 2.0 — Product Requirements Document

Status: **Draft v0.1** · Date: 2026-12-23 · Owner: B-Core product

B-Core 2.0 turns B-Core from a single challenge app (Winter Arc) into a **personal life OS** with four
pillars: **Fitness, Finance, Work & Growth, Entertainment**. One Home, one Dashboard and one Reports area
cover every module. Everything is built for speed: any log in 3 taps or less.

| Document | What it covers |
| --- | --- |
| `docs/v2/PRD.md` (this file) | Vision, platform, Home / Dashboard / Reports, shared data, architecture, release plan |
| [`docs/v2/USER_FLOWS.md`](USER_FLOWS.md) | Cross-module user flows F1–F12 with diagrams and fast paths |
| [`docs/v2/modules/fitness.md`](modules/fitness.md) | 10 Fitness sub-modules |
| [`docs/v2/modules/finance.md`](modules/finance.md) | 12 Finance sub-modules + suggested extras |
| [`docs/v2/modules/work-growth.md`](modules/work-growth.md) | To-dos, projects, progress, learnings |
| [`docs/v2/modules/entertainment.md`](modules/entertainment.md) | Watching, new releases, reminders |
| [`docs/MASTER_DOC.md`](../MASTER_DOC.md) | Winter Arc rules (still valid; reused by the Habit Tracker) |

Marking used in this document:

- **[Decided]**: the owner decided it.
- **[Proposal]**: a call made while writing this PRD. Correct it in review.
- **Must / Should / Later**: priority inside 2.0.

---

## 1. Vision and principles

**Vision:** one app to run your body, money, work and free time, without opening five apps.

**Principles**

1. **3 taps, 5 seconds.** Every common log (water, expense, set, episode, to-do) finishes in ≤ 3 taps or
   one Quick Add line. If a flow needs more, it needs a shortcut.
2. **Capture first, organise later.** Anything can go into Quick Add or the Inbox; categories and links
   can be fixed later. Never block a log because a field is missing.
3. **Defaults over setup.** Every module works on day one with templates (Indian context: INR, UPI,
   Indian foods, Sunday rest). Setup is optional tuning.
4. **One day, one close.** The day has one "Close the day" ritual that covers all modules.
5. **Modules are plugins.** The shell, Home, Dashboard and Reports read from a module registry. No shared
   screen imports from a feature folder (rule 4 of `CLAUDE.md` stays).
6. **Private by default.** Finance and sensitive habits sit behind an app lock and are never on share cards.
7. **Free and open.** Free tiers and open source only (Supabase free, Vercel Hobby, TMDB free API).

**Anti-goals (would make 2.0 a failure even if it works)**

- A form-heavy app where logging feels like accounting.
- Five separate apps glued into one sidebar with no links between them.
- Notification spam. Hard daily cap across all modules (see section 4.7).
- Dashboards full of charts that lead to no action.

## 2. Users and personas

**[Decided]** Built for the owner first, ready for public launch later. Every rule must work for one
user without admin tools, and must not block multiple users later (RLS, per-user data, onboarding).

| Persona | Who | Main need | Main risk |
| --- | --- | --- | --- |
| The Owner (primary) | 20s, trains MMA, runs Winter Arc, tracks money and work | Everything in one place, very fast logging, honest numbers | Too many modules = logging fatigue |
| The Optimiser (public) | Gym-goer, counts macros, reads a lot | Deep fitness + learning stats | Wants integrations we don't have yet |
| The Money-saver (public) | Salaried, many UPI payments, EMIs | See where money goes, bills never missed | Stops logging after a week of manual entry |
| The Student (public) | College, courses, side projects, series | To-dos, learning, cheap budget | Low discipline; needs gentle nudges |

**Assumptions**

- Currency INR; amounts stored in paise (integer). Multi-currency is Later.
- One user's timezone applies to all modules; the day ends at local midnight; the Habit Tracker keeps its
  noon-next-day cutoff (Master Doc F3).
- English UI first; Hinglish labels Later (Master Doc I10).
- **[Proposal]** Web-first + installable PWA for 2.0. A native app (Expo / React Native, sharing engines
  and data contracts) comes in 2.1+; Android SMS reading and home-screen widgets wait for it.

## 3. Information architecture

### 3.1 Pillars and modules

| Pillar | Modules (sub-modules) | Accent token **[Proposal]** |
| --- | --- | --- |
| Fitness | Habit Tracker (monthly + seasonal challenges), Body Metrics, Nutrition, Water, Supplements, Workout Log, Workout Planner, Sleep, Meal Plan, Skincare | `accent` ice (existing) |
| Finance | Accounts, Income, Expenses & Categories, UPI, Budget, Savings Goals, Investments, Loans & EMIs, Insurance, Net Worth, Recurring Payments, Bills (+ Credit Cards, Lent/Borrowed, Tax) | `mint` (new) |
| Work & Growth | To-dos, Project Planner, Project Progress, Learnings (Courses, Books, Articles, Videos) (+ Focus Timer, Notes) | `violet` (new) |
| Entertainment | Currently Watching, New Releases, Reminders (+ Watchlist, History) | `rose` (new) |
| Platform | Home, Quick Add, Inbox, Dashboard, Reports, Journal, Goals, Search, Notifications, Settings | neutral |

**[Decided]** Winter Arc and the monthly Habit Tracker run on one engine (`packages/arc-engine`). The
monthly tracker is an arc with one chapter. Winter Arc becomes a seasonal challenge template.

**[Proposal]** Learnings sits under Work & Growth (not a fifth pillar), because books and courses feed
the same to-do and progress loops. Habit Tracker sits under Fitness as the user listed it, but its Home
card is always first because habits span all pillars.

### 3.2 Navigation

**Web (240 px sidebar, 12-col grid, as 1.0)**

```
B-CORE
  Home
  Inbox (3)
  ─ Fitness        ▸ Habits · Body · Food · Water · Workout · Planner · Sleep · Meals · Supps · Skin
  ─ Finance  🔒    ▸ Overview · Transactions · Budget · Bills · Accounts · Goals · Invest · Loans · Insurance · Net worth
  ─ Work & Growth  ▸ Today · Projects · Learning
  ─ Entertainment  ▸ Watching · Releases · Reminders
  Dashboard
  Reports
  Journal
  Settings
[ ⌘K  Quick Add ]
```

- Each pillar expands to its modules; only enabled modules show.
- A pillar landing page (e.g. `/finance`) is that pillar's overview; module pages sit under it
  (`/finance/budget`). Winter Arc routes move to `/fitness/habits/*`; old `/winter-arc/*` routes redirect.

**Mobile (bottom tabs)**

```
[ Home ]  [ Modules ]  [  +  ]  [ Reports ]  [ Me ]
```

- `+` opens Quick Add with the keyboard up, plus 8 one-tap tiles (Water +250, Expense, To-do, Set,
  Episode +1, Weight, Sleep, Habit).
- Modules = a grid of enabled modules grouped by pillar; long-press to pin up to 4 to Home.

### 3.3 Module registry

Every module registers one object; shell, Home, Dashboard, Reports, Search and Quick Add read only this.

| Field | Example |
| --- | --- |
| `id`, `pillar`, `name`, `icon`, `accent` | `finance.expenses`, `finance`, "Expenses", `receipt`, `mint` |
| `routes` | `/finance/transactions` |
| `homeCard` | component + priority + "show when" rule |
| `dashboardWidgets[]` | widgets with sizes (1×1, 2×1, 2×2) |
| `reportSections[]` | weekly / monthly section builders |
| `quickAddParsers[]` | grammar rules (section 4.1) |
| `closeDaySteps[]` | items shown in Close the day |
| `searchProviders[]`, `notificationTypes[]` | as named |
| `settings` | module settings schema (Zod) |

Settings → Modules lets the user enable/disable, reorder and pin modules. Disabling hides data, never
deletes it.

## 4. Platform features (cross-module)

### 4.1 Quick Add (command bar) — Must

One input that logs anything. ⌘K / Ctrl+K on web, `+` on mobile, also `/` on Home.

**Behaviour**

1. User types a line. A parser per module (from the registry) tries to match; the best match shows as a
   **preview chip** ("Expense · ₹20 · Food › Tea · UPI · Today") before saving.
2. `Enter` saves. A toast shows **Undo** for 5 s. Nothing opens unless a required field is missing.
3. If no parser matches, the line goes to **Inbox** as a note/to-do. Never lost.
4. Tab cycles alternative interpretations ("20" as ₹20 vs 20 pages).
5. The last 5 entries and pinned templates show under the input; ↑ repeats the last entry.

**Grammar (v1, all case-insensitive)** **[Proposal]**

| Type | Pattern | Example → result |
| --- | --- | --- |
| Expense | `<what> <amount> [mode] [category] [date]` | `chai 20 upi` → ₹20, Food › Tea, UPI, today |
| Income | `+<amount> <source>` or `income <amount> <source>` | `+52000 salary` → income, Salary |
| Transfer | `<amount> <from> to <to>` | `5000 hdfc to sbi` |
| Water | `water <ml>` / `w <ml>` / `+250` | `water 500` → +500 ml |
| Food | `ate <food> [qty]` | `ate 2 roti dal` → nutrition log |
| Protein | `protein <g>` | `protein 30` |
| Weight | `wt <kg>` | `wt 72.4` |
| Sleep | `slept <bed>-<wake>` | `slept 11:40-6:50` → 7 h 10 m |
| Workout set | `<exercise> <kg>x<reps>[x<sets>]` | `bench 60x8x3` |
| Session | `mma <min>` / `run <km>` | `mma 60` → session + habit MMA done |
| Supplement | `took <name>` | `took creatine` |
| Habit | `<habit> done/min/rest` | `read done` |
| To-do | `todo <text> [date] [!p1] [#project]` | `todo call CA fri !p1` |
| Learning | `read <n> pages [book]` / `course <name> <n>%` | `read 12 pages atomic` |
| Article/video | paste a URL | URL → Articles or Videos queue (YouTube = video) |
| Episode | `watched <show> [sXeY]` / `ep+ <show>` | `ep+ dark` → next episode |
| Reminder | `remind <text> <when>` | `remind pay rent 1st 9am` |
| Journal | `note <text>` / `mood 4` | `mood 4 tired but ok` |

Dates: `today`, `yday`, `tmr`, weekday names, `12 jan`, `1st`. Amounts: `20`, `20k`, `1.2L`, `₹20`.

**Cross-module effects** (one log can update many places; always shown in the preview chip):
`water 500` also updates the "3L Water" habit; `mma 60` marks the MMA habit done and the planned workout
complete; `read 12 pages` updates the book and the "Read 10 Pages" habit.

### 4.2 Home (Today) — Must

One feed for today across all modules. Cards come from `homeCard` in the registry, ordered by priority
and by what needs action now.

```
┌ Good morning · Wed 23 Dec ───────────────── [⌘K Quick add] ┐
│ Life score today 72  ▲ · Habits 64 · 🔥 12-day streak       │
├──────────────────────────────┬──────────────────────────────┤
│ HABITS  ring 64 · 6/10 logged │ TODAY'S TO-DOS (Top 3 ●●○)   │
│ [Water 1.5/3L +250] [Steps]   │ □ Call CA  □ Ship W06  ✓ Gym │
├──────────────────────────────┼──────────────────────────────┤
│ BODY  Protein 62/140g ▓▓░     │ MONEY  ₹840 safe to spend    │
│ Calories 1,240/2,400          │ today · Rent due in 2 days   │
│ Workout: Boxing + Core 17:00  │ [+ Expense]                  │
├──────────────────────────────┼──────────────────────────────┤
│ SLEEP last night 6h 50 · 78   │ TONIGHT  Dark S2E4 out ·     │
│ Supps: Creatine ○ Omega ○     │ Book: 120/320 pages          │
├──────────────────────────────┴──────────────────────────────┤
│ [ Close the day ]   (from 21:00, or any time)               │
└─────────────────────────────────────────────────────────────┘
```

**Rules**

- "Needs action" cards rise to the top: bill due ≤ 2 days, yesterday's habits unlogged before noon
  cutoff, workout planned in the next 3 h, budget overspent, supplement time passed.
- Each card has one primary inline action (e.g. Water +250, Expense +, Mark to-do done, Ep +1) so most
  logs never leave Home.
- Cards for disabled modules never show. User can hide/pin cards (Settings → Home).
- States: first day (template cards with "Set up in 30 s"), all done ("Day complete" summary), offline
  (cached, actions queued), error per card (card shows retry; other cards still render).

### 4.3 Close the day — Must

One sheet, steps built from each module's `closeDaySteps`:

1. Habits: unlogged habits (Winter Arc close flow, Master Doc F2).
2. Money: "Any spend not logged?" — shows UPI/SMS candidates (mobile, later) + one-line add.
3. Food & water: today's totals vs target; "Log dinner" shortcut.
4. To-dos: undone today → Tomorrow / Pick date / Drop.
5. Journal: mood 1–5, energy 1–5, one line "Win of the day".
6. Summary: day score per pillar + Life Score, tomorrow's first 3 items.

Every step is skippable; the whole sheet finishes in under 60 s for a normal day.

### 4.4 Dashboard — Must

One page, filters at top: **Range** (7d / 30d / this month / custom) and **Pillar** (All / one).

**Section A — Life overview**

- **Life Score (0–100)** **[Proposal]**: weighted average of pillar scores for the range. Default weights
  Fitness 35, Finance 25, Work & Growth 30, Entertainment 10 (Entertainment score = "kept within limits",
  not "watched a lot"). Weights editable; disabled pillars drop out and weights re-normalise.
- Pillar score definitions:
  - Fitness = mean of daily habit score, nutrition adherence (days protein ≥ 90% target), workout
    plan adherence, sleep score.
  - Finance = budget adherence (categories within budget), bills paid on time %, savings rate vs target.
  - Work & Growth = to-dos done vs planned, Top 3 hit rate, project milestones on time, learning minutes vs goal.
  - Entertainment = days within screen/watch limit.
- Four pillar cards: score, trend arrow, one key number each (streak, ₹ saved, tasks done, episodes).

**Section B — Pillar widgets** (from `dashboardWidgets`, user can reorder):
habit heatmap (1.0), weight trend, protein/calorie bars, sleep chart, workout volume, spend by category,
budget vs actual, net worth line, cash-flow (in vs out), tasks done per week, project progress bars,
reading pages per day, watch time.

**Section C — Cross-module insights** (needs 14 days of data; locked state shows "unlocks in N days"):

| Insight | Rule |
| --- | --- |
| Sleep → habits | mean habit score on nights < 6 h vs ≥ 7 h; show if gap ≥ 10 points |
| Sleep → spend | mean daily discretionary spend after short nights vs normal |
| Workout → food | protein on training days vs rest days |
| Phone/screen → sleep | bedtime on days with > X h watching |
| Weekday pattern | weakest weekday per pillar |
| Money leak | top 3 merchants / categories growing month over month |
| Stalled work | projects with no task done in 7 days |

Each insight ends with **one action** (button): "Set bedtime reminder", "Lower Food budget", "Plan Tue workout".

States: empty (first week: shows what each widget will show + sample), loading skeletons, error per widget,
privacy mode (Finance values masked `₹•••` until unlocked).

### 4.5 Reports — Must

| Report | When | Contents |
| --- | --- | --- |
| Daily recap | after Close the day | pillar scores, wins, misses, tomorrow plan |
| Weekly review | Sunday 20:00 (configurable) | per pillar: score, best/worst day, 3 numbers, 1 insight; habit weekly summary (1.0); spend vs budget; tasks done; workouts done vs planned; pages read; episodes; reflection prompts |
| Monthly review | 1st of month | everything weekly has + body check (1.0), net worth snapshot, savings rate, budget review per category, project status, books/courses finished, month-over-month deltas, next-month targets |
| Life Review (combined) | monthly + yearly | one scroll story across pillars: "This month you…", top 5 achievements, top 3 fixes |
| Module reports | on demand | each module's own detail (e.g. Expense report by category, Workout PRs) |
| Year in review | 31 Dec | totals, records, streaks, share card (sensitive data excluded) |

Every report: export PDF / CSV, share card (opt-in, no finance numbers by default), reflections saved to Journal.

### 4.6 Inbox, Journal, Goals, Search — Must (Goals: Should)

- **Inbox:** unparsed Quick Add lines, shared links, imported items needing review (statement rows). Each
  item: convert to to-do / expense / article / note in one tap, or archive. Badge count in sidebar.
- **Journal:** one entry per day: mood, energy, win, note, photos; auto-filled facts (score, spend, workout).
  Reflection prompts from reports land here. Searchable.
- **Goals (cross-module):** a goal has a target and links to sources from any module.
  Examples: "Lose 4 kg by 31 Mar" (Body), "Save ₹1L emergency fund" (Savings), "Read 12 books in 2027"
  (Books), "Ship B-Core 2.0" (Project). Progress auto-computed from linked data; shows on Home and Dashboard.
- **Global search:** ⌘K also searches (type `?` or just search text): transactions, to-dos, notes, books,
  shows, foods, exercises. Filters by pillar.

### 4.7 Notifications and reminders — Must

- One **notification centre** (bell) + push (web push now, native later).
- Every module declares types (bill due, supplement time, episode out, workout in 1 h, budget 80%, habit
  cutoff…). Each type: on/off, time, channel.
- **Global daily cap** **[Proposal]**: max 6 push/day across modules (1.0 cap was per module); quiet hours
  23:00–07:00; bundling ("3 things due today") at 09:00.
- Priority order when the cap is hit: money due > health (supplements/meds) > habit cutoff > work > entertainment.
- Reminders module (generic, in Entertainment and platform): any reminder with date/time/recurrence, linked to any item.

### 4.8 Settings, privacy, data — Must

- Profile: name, timezone, currency, week start (Mon), units (kg/cm, ml).
- Modules: enable/disable, order, pin to Home, accent.
- **App lock:** PIN / passkey / biometric (on mobile) for Finance and Journal; auto-lock after 5 min;
  privacy mode masks amounts on screen.
- Data: export all (JSON + CSV per module), import (CSV templates, bank statements), delete module data,
  delete account.
- Sensitive items: any habit, category or note can be marked **private** → excluded from share cards,
  exports by default, and notification text ("Private habit due").

### 4.9 Onboarding — Must (public), Should (owner)

Pick pillars → pick templates per module → set 3 key targets (water, protein, monthly budget) → import
(optional: Winter Arc data, bank CSV) → land on Home. Under 3 minutes; everything skippable. See
[USER_FLOWS F1](USER_FLOWS.md#f1-first-run-onboarding).

## 5. Shared data model

All tables have `id (uuid)`, `user_id`, `created_at`, `updated_at`, `deleted_at` (soft delete). Days are
ISO dates `YYYY-MM-DD`; moments are UTC timestamps + the user's timezone. Money in paise (`bigint`).

| Entity | Key fields | Notes |
| --- | --- | --- |
| User / Profile | timezone, currency, week_start, units, life_score_weights | |
| ModuleSetting | module_id, enabled, order, pinned, settings (json) | registry state per user |
| Tag | name, color | shared across modules |
| EntryLink | from_type, from_id, to_type, to_id, kind | cross-module effects ("water log → habit entry") |
| Goal | title, target_value, unit, due_date, sources (json), status | |
| Reminder | title, at, rrule, item_type, item_id, channel | |
| Notification | type, title, body, item ref, read_at, sent_at | |
| JournalDay | date, mood, energy, win, note, photo ids | |
| InboxItem | raw_text, source, suggested_type, status | |
| Attachment | storage_path, mime, item ref | Supabase Storage |
| QuickAddLog | raw_text, parsed (json), result refs | for undo + parser tuning |

Module entities are defined in each module doc. Habit entities stay as in Master Doc section 14.

## 6. Architecture impact

Keeps every 1.0 architecture rule. Additions:

| Package | Pure logic (Vitest, `now` injected, no I/O) |
| --- | --- |
| `packages/arc-engine` (exists) | add "monthly mode" = 1-chapter arc, templates, carry-over |
| `packages/core-engine` (new) | life score, pillar scores, recurrence (RRULE subset), reminder scheduling, notification cap/priority, date parsing for Quick Add, insight rules |
| `packages/finance-engine` (new) | money math in paise, budgets/rollover, safe-to-spend, EMI amortisation + prepayment, net worth, recurring schedules, bill status, categorisation rules, statement CSV parsing |
| `packages/fitness-engine` (new) | BMR/TDEE, macro targets, nutrition totals, water target, sleep duration/score, 1RM (Epley), volume, PR detection, plan adherence |
| `packages/work-engine` (new) | task status, recurrence, project % and RAG, reading pace/ETA |
| `packages/quick-add` (new) | grammar + parser registry (pure; module parsers registered from apps/web) |

- `apps/web/data/` splits per module (`data/finance/index.ts` …), each with mock + Supabase implementations
  behind the same async signatures; `data/index.ts` re-exports.
- Routes: `/(shell)/home`, `/fitness/*`, `/finance/*`, `/work/*`, `/entertainment/*`, `/dashboard`,
  `/reports`, `/journal`, `/inbox`, `/settings/*`.
- Features under `apps/web/features/<pillar>/<module>/`.
- External APIs (TMDB, later Google Fit) only through `data/` adapters, cached server-side, keys in env.
- **[Proposal]** Supabase + Auth move to the start of 2.0 (milestone α). Multi-module data is too large
  and too linked for localStorage mocks beyond prototyping.

## 7. Suggested additions (not in the original list)

| # | Idea | Pillar | Why | Priority |
| --- | --- | --- | --- | --- |
| S1 | Quick Add natural-language bar | Platform | The speed promise depends on it | Must |
| S2 | Inbox (capture first) | Platform | Nothing gets lost; fast capture | Must |
| S3 | Daily journal + mood/energy | Platform | Makes cross-module insights possible | Must |
| S4 | App lock + privacy mode | Platform | Finance data on a shared screen | Must |
| S5 | Global search | Platform | Find any transaction/note/book fast | Must |
| S6 | Data export/import | Platform | Trust; required for public launch | Must |
| S7 | Cross-module Goals | Platform | Links pillars ("save for gloves", "lose 4 kg") | Should |
| S8 | Credit cards (due, statement, utilisation) | Finance | Most UPI-era users have one; missed dues are costly | Should |
| S9 | Lent / borrowed with friends | Finance | Very common in India; "who owes me" | Should |
| S10 | Tax tracker (80C, 80D, HRA proof) | Finance | Uses data already logged (insurance, PPF, ELSS) | Should |
| S11 | Emergency fund meter | Finance | 6× monthly expenses target from real spend | Should |
| S12 | Health: medicines, doctor visits, reports, blood tests | Fitness | Supplements module already covers dose reminders | Should |
| S13 | Steps & cardio log (manual now, Health Connect later) | Fitness | Habit #5 "10k steps" needs a source | Should |
| S14 | Progress photos (private) | Fitness | Body Metrics is incomplete without them | Should |
| S15 | Focus timer / Pomodoro | Work | Turns to-dos into tracked time; feeds learning minutes | Should |
| S16 | Notes (quick notes linked to projects/books) | Work | Book highlights, meeting notes | Should |
| S17 | Weekly review ritual (guided) | Platform | The Sunday flow that ties all pillars together | Should |
| S18 | Watchlist + ratings + history | Entertainment | "Current watching" needs a "next" list | Should |
| S19 | Screen/watch-time limit | Entertainment | Keeps entertainment from eating habits/sleep | Should |
| S20 | People: birthdays, gifts, check-ins | Platform | Light relationship reminders | Later |
| S21 | Documents vault (policies, warranties, IDs) | Finance | Insurance module needs attachments anyway | Later |
| S22 | Trips & travel budget | Finance | Short-lived budget + packing list | Later |
| S23 | Games / music / podcasts / events | Entertainment | Same tracker model as series | Later |
| S24 | AI weekly coach note (all pillars) | Platform | Master Doc I9 extended | Later |
| S25 | Google Fit / Health Connect / Apple Health | Fitness | Steps, sleep, workouts without typing | Later |
| S26 | Account Aggregator bank sync | Finance | Auto transactions; paid + regulated | Later |
| S27 | Widgets, lock-screen quick log, voice log | Platform | Native app needed | Later |
| S28 | Shared/family finance, accountability partner | Platform | Multi-user features for public launch | Later |
| S29 | Grocery list from meal plan | Fitness | Meal plan → shopping in one tap | Should (in Meal Plan) |
| S30 | Habit templates beyond Winter Arc (Spring/Summer arcs, 30-day challenges) | Fitness | Master Doc I14 | Should |

## 8. Non-functional requirements

| Area | Requirement |
| --- | --- |
| Speed | Home interactive < 1 s on 4G (cached); Quick Add save < 300 ms optimistic; any log ≤ 3 taps |
| Offline | PWA: Home, Quick Add and today's logs work offline; queue syncs when back online; conflict = last write wins per field, except money (both kept, flagged in Inbox) |
| Accessibility | All 1.0 rules: 44 px targets, status never by colour alone, contrast ≥ 4.5:1, keyboard for everything on web (⌘K, shortcuts list on `?`) |
| Security | Supabase RLS per user on every table; app lock; sensitive fields (account numbers, policy numbers) stored masked (last 4 only) — B-Core never stores full card/bank numbers, passwords or UPI PINs |
| Reliability | Daily backup (Supabase); export any time |
| Correctness | All scoring/money/fitness math in pure engines with tests; money only integer paise |
| Privacy | No third-party analytics with personal data; TMDB calls carry no user data |
| Cost | Free tiers only; TMDB free with attribution; web push free |
| Localisation | INR formatting (₹1,23,456), Indian date format option; Hinglish Later |

## 9. Release plan

| Milestone | Scope | Done when |
| --- | --- | --- |
| **2.0-α Platform** | Supabase + Auth, module registry, new shell + IA, Home, Quick Add (habits, water, expense, to-do), Inbox, Monthly Habit Tracker on arc-engine, Winter Arc migrated as template, Settings → Modules, app lock | Owner uses Home + Quick Add daily for 7 days |
| **2.0-β1 Money core** | Accounts, Income, Expenses & Categories, UPI mode + merchant rules, Budget, Bills, Recurring, CSV statement import, Finance overview | One full month closed with budget review |
| **2.0-β2 Fitness core** | Water, Nutrition (Indian food library), Workout Log, Weekly Planner, Sleep, Body Metrics | 14 days logged, cross-module habit links working |
| **2.0-β3 Work & Growth** | To-dos (+ Top 3 link), Projects, Progress, Learnings (books, courses, articles, videos) | A real project tracked for 2 weeks |
| **2.0-RC** | Entertainment (TMDB), unified Dashboard (A, B, C), Reports (weekly, monthly, Life Review), notification centre + cap, Journal, Goals, Search, export | All pillars on Dashboard and in reports |
| **2.0 GA** | Polish, onboarding for public, empty/error states audit, performance pass | Section 10 targets met |
| **2.1+** | Savings goals depth, Investments, Loans & EMIs, Insurance, Net Worth, Credit cards, Lent/Borrowed, Tax, Meal Plan, Supplements, Skincare, native app + SMS, widgets, Health Connect | — |

**[Proposal]** Order puts Money before Fitness because Fitness already has the Habit Tracker covering
water/steps/workout basics, while money has no tracking today. Swap β1 and β2 if fitness detail matters more.

The sprint-by-sprint plan is written in `docs/SPRINT_PLAN.md` only after this PRD is approved.

## 10. Success metrics

| Metric | Target (owner phase) |
| --- | --- |
| Days with Home opened | ≥ 6 / 7 |
| Median time per log | ≤ 5 s |
| Share of logs via Quick Add or Home inline action | ≥ 70% |
| Close the day completed | ≥ 5 / 7 |
| Unlogged spend found in monthly close (bank statement vs app) | ≤ 10% of amount |
| Notification opt-outs | 0 types disabled out of annoyance in month 1 |

## 11. Open questions

- [ ] Life Score weights: are Fitness 35 / Finance 25 / Work 30 / Entertainment 10 right, or should Life Score not exist at all?
- [ ] Money before Fitness in the release order (section 9)?
- [ ] Should the Habit Tracker stay under Fitness, or become a platform feature (habits can be finance/work too)?
- [ ] Global push cap 6/day — too high or too low?
- [ ] Which investment types matter on day one (MF, stocks, FD, PPF, EPF, NPS, gold, crypto)?
- [ ] Is a native app needed before 2.0 GA (for SMS reading), or is PWA + CSV import enough?
- [ ] Do entertainment "new release" alerts need regional OTT availability (JustWatch-style), or only release dates?
- [ ] Public launch: free forever, or paid tier later? (affects which features are "core")
