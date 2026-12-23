# B-Core 2.0 — User flows

Part of [B-Core 2.0 PRD](PRD.md). Each flow: goal, entry points, diagram, steps, **fast path** (the
fewest taps), and what can go wrong. Module-only flows are in the module docs ("Fastest flow").

Tap budget: a daily flow must finish in ≤ 3 taps on the fast path; a weekly/monthly ritual in ≤ 3 minutes.

| # | Flow | Frequency | Target |
| --- | --- | --- | --- |
| F1 | First-run onboarding | once | < 3 min |
| F2 | Quick Add from anywhere | many/day | 1 line + Enter |
| F3 | Morning check-in | daily | < 30 s |
| F4 | Log an expense (manual / import / SMS) | many/day | 3 taps |
| F5 | Monthly money close | monthly | < 5 min |
| F6 | Plan the week | weekly | < 3 min |
| F7 | Log a workout live | ~6/week | 1 tap per set |
| F8 | Close the day | daily | < 60 s |
| F9 | New episode alert → watched | weekly | 2 taps |
| F10 | Bill due → paid | monthly per bill | 1 tap |
| F11 | Weekly review & monthly Life Review | weekly/monthly | < 3 min / < 5 min |
| F12 | Start a new month of habits | monthly | < 30 s |

---

## F1 First-run onboarding

**Goal:** working Home with useful defaults in under 3 minutes. Every step skippable.

```mermaid
flowchart TD
  A[Sign up / sign in] --> B[Welcome: what B-Core does in 1 line]
  B --> C[Pick pillars: Fitness, Finance, Work and Growth, Entertainment]
  C --> D{Fitness on?}
  D -- yes --> D1[Habits: monthly template or Winter Arc / skip]
  D1 --> D2[Body basics: weight, height, goal -> water + protein targets]
  D -- no --> E
  D2 --> E{Finance on?}
  E -- yes --> E1[Main bank account + balance]
  E1 --> E2[Monthly budget: copy 50/30/20 from income or skip]
  E -- no --> F
  E2 --> F{Work and Growth on?}
  F -- yes --> F1[Add 1 to 3 tasks for today + current book]
  F -- no --> G
  F1 --> G{Entertainment on?}
  G -- yes --> G1[Search shows you are watching]
  G -- no --> H
  G1 --> H[Notifications: one screen, recommended set on]
  H --> I[App lock for Finance: set PIN / passkey]
  I --> J[Home with first-day cards + Quick Add tip]
```

**Steps:** sign in → pick pillars (multi-select chips) → per pillar one screen of essentials → notifications
→ lock → Home. Owner shortcut: "Import Winter Arc data" carries the existing arc, habits and history.

**Fast path:** pick pillars → "Use defaults for everything" → Home (3 taps).

**What can go wrong:** user skips everything → Home shows "Set up in 30 s" cards per module; no empty dead
ends. User enables a pillar later → that pillar's setup runs from its first page.

---

## F2 Quick Add from anywhere

**Goal:** log anything in one line.

```mermaid
flowchart LR
  A[⌘K / + / slash on Home] --> B[Type a line]
  B --> C{Parser match?}
  C -- one match --> D[Preview chip: type, values, side-effects]
  C -- several --> E[Top match + Tab to cycle]
  E --> D
  C -- none --> F[Save to Inbox as note]
  D --> G{Required field missing?}
  G -- no --> H[Enter: saved + toast with Undo 5 s]
  G -- yes --> I[Inline mini-field e.g. amount] --> H
  H --> J[Cross-module effects applied: habit, plan, book]
```

**Fast path:** `chai 20 upi` ⏎. **Examples:** PRD 4.1 grammar table.

**What can go wrong:** wrong interpretation → Tab before Enter or Undo after; offline → saved locally,
synced later (chip shows "queued"); duplicate within 10 s of the same line → "Add again?".

---

## F3 Morning check-in

**Goal:** start the day with yesterday closed and today planned, in under 30 s.

Shown as a stack of cards on first open after 05:00 (each is one tap or skip):

1. **Sleep:** "Slept 23:40 → 06:50?" ✓ / adjust.
2. **Yesterday's habits:** if any unlogged and before noon cutoff → open Close-the-day habit step.
3. **Weight** (only if weigh-in enabled): keypad prefilled.
4. **Top 3 for today:** suggested from due/overdue/P1 → tap to pick 3.
5. **Today at a glance:** workout block, bills due, budget safe-to-spend, reminders.

```mermaid
flowchart TD
  A[First open after 05:00] --> B[Sleep card ✓]
  B --> C{Yesterday unlogged and before noon?}
  C -- yes --> C1[Log yesterday's habits]
  C -- no --> D
  C1 --> D[Weight card if enabled]
  D --> E[Pick Top 3]
  E --> F[Today at a glance -> Home]
```

**Fast path:** ✓ sleep → tap 3 suggested tasks → Done (≈ 5 taps, < 20 s).

**What can go wrong:** opened after noon → sleep card only, no yesterday habit editing (cutoff passed,
Master Doc rule); user dismisses check-in → each card stays as a small item on Home until 12:00.

---

## F4 Log an expense

**Goal:** no spend goes unlogged, with the least typing.

```mermaid
flowchart TD
  subgraph Manual
    M1[Home + Expense or Quick Add] --> M2[Amount keypad] --> M3[Tap category from top 8] --> M4[Saved]
  end
  subgraph Import [Statement import monthly or weekly]
    I1[Finance > Import > choose file + account] --> I2[Parse rows]
    I2 --> I3[Auto-categorise by merchant rules]
    I3 --> I4[Detect duplicates vs manual entries]
    I4 --> I5[Review: approve all / fix few] --> I6[Saved + rules learned]
  end
  subgraph SMS [Android app, 2.1+]
    S1[Bank SMS arrives] --> S2[On-device parse] --> S3[Notification: 349 to SWIGGY - Food? ✓]
    S3 --> S4[Tap ✓: saved] 
  end
  M4 --> B[Budget + safe-to-spend update]
  I6 --> B
  S4 --> B
  B --> C{Category over 80%?}
  C -- yes --> D[One alert, respects daily cap]
```

**Fast path:** manual 3 taps (Expense → 120 → Food); Quick Add with a known merchant 1 line; SMS 1 tap.

**What can go wrong:** no category → "Uncategorised" in Inbox; same spend logged manually and imported →
duplicate rule (finance FIN-4); cash spend never imported → Close-the-day money step asks "Any cash spend?".

---

## F5 Monthly money close

**Goal:** end the month with true numbers and next month's budget set. Triggered on the 1st (Home card
"Close December") and part of the Monthly review.

1. **Import** last month's statements (F4 import) — optional if logging was complete.
2. **Reconcile** each account: enter bank balance → fix difference.
3. **Inbox zero for money:** categorise remaining items.
4. **Update values:** investments, other assets (only stale ones listed).
5. **Budget review:** actual vs budget per category, overspends highlighted.
6. **Net worth snapshot** saved automatically; show change and why.
7. **Next month:** "Copy budget with suggested changes" (raise categories you always overspend, lower unused) → Save.
8. **Savings:** move leftover to goals (one tap per goal).

**Fast path:** if no import needed: Reconcile ✓ → Copy budget → Done (≈ 2 min).

**What can go wrong:** user skips a month → next close covers both months; reconciliation difference
large (> 5%) → suggest import instead of adjustment.

---

## F6 Plan the week

**Goal:** one screen on Sunday (or any day) to plan workouts, meals and tasks together.

```
┌ Plan week 28 Dec – 3 Jan ─────────────────────────────────────────┐
│        Mon      Tue      Wed      Thu      Fri      Sat      Sun  │
│ Train  MMA 18   MMA+Str  MMA 18   MMA+Str  MMA 18   Spar 10  Rest │
│ Meals  Plan A   Plan A   Plan B   Plan A   Plan B   Out      Prep │
│ Tasks  ●●○      ●○       ●●●      ○        ●●       —        —    │
│ Bills           Rent                       Phone                 │
│ Shows                     Dark S2E5                     Movie    │
│ [Copy last week]  [Grocery list]  [Unscheduled tasks: 7 ▸]        │
└───────────────────────────────────────────────────────────────────┘
```

**Steps:** open → "Copy last week" (workouts + meals) → drag tasks from Unscheduled into days → check
warnings (e.g. 5 tasks on Thu + sparring) → Save → grocery list generated.

**Fast path:** Copy last week → Save (2 taps).

**What can go wrong:** a day overloaded (> 6 h estimated tasks) → amber warning; a planned workout falls on
a habit rest day → ask to align schedules.

---

## F7 Log a workout live

```mermaid
flowchart TD
  A[Home: Today's workout → Start] --> B[Live screen: exercise 1, last session's numbers]
  B --> C[Adjust kg/reps with steppers or keep] --> D[✓ set → rest timer]
  D --> E{More sets?}
  E -- yes --> C
  E -- no --> F[Next exercise / add exercise]
  F --> G{Done?}
  G -- no --> B
  G -- yes --> H[Finish: duration, RPE, note]
  H --> I[PRs shown · plan marked done · MMA habit done · protein target +training day]
```

**Fast path:** Start → ✓ per set (same numbers as last time) → Finish.

**What can go wrong:** app closed mid-session → sticky "Resume workout" bar; forgot to finish → auto-finish
after 6 h with prompt; MMA class with no sets → "Log as session: 60 min" one tap.

---

## F8 Close the day

**Goal:** one ritual, all pillars, < 60 s. Available from 21:00 on Home (or any time from the menu).

```mermaid
flowchart LR
  A[Close the day] --> B[Habits: unlogged ones]
  B --> C[Money: any spend not logged? cash / candidates]
  C --> D[Food + water: totals vs target, log dinner]
  D --> E[To-dos: undone → tomorrow / date / drop]
  E --> F[Journal: mood, energy, win of the day]
  F --> G[Summary: pillar scores, Life Score, tomorrow's first 3]
```

Each step shows only if it has something to do; every step skippable; "Close" works with steps skipped.

**Fast path:** nothing pending → mood tap → Close (2 taps).

**What can go wrong:** closed before midnight then more logs happen → allowed; summary recalculates; habits
still editable until noon cutoff (Master Doc).

---

## F9 New episode alert → watched

1. 18:00 bundled push: "Out today: Dark S3E1".
2. Tap → title page with **Ep +1** ready (or "Add to watching" if not tracked).
3. After watching (evening Home card "Up next") → Ep +1.
4. If watch-time limit set and exceeded → gentle line "You're 30 min over today's limit".

**Fast path:** push → Ep +1 later (2 taps total).

---

## F10 Bill due → paid

1. 3 days before: in 09:00 bundle "Rent ₹15,000 due Sat".
2. Home card "Rent due in 2 days" → **Paid** → expense created on default account (editable).
3. Variable bill without amount → Paid asks amount first.
4. Statement import later matches the transaction → no duplicate.

**Fast path:** Home → Paid (1 tap).

**What can go wrong:** paid outside the app and imported first → bill auto-marked paid by match; overdue →
card moves to top, ember colour, one extra reminder.

---

## F11 Weekly review & monthly Life Review

**Weekly (Sunday 20:00, < 3 min):**

1. Week report per pillar (scores, best/worst day, 3 numbers each).
2. One insight with one action (Dashboard section C).
3. Clear Inbox (convert / archive).
4. Projects: RAG check, write 2-line updates.
5. Reflection: "What went well / what to fix" → Journal.
6. Jump to F6 Plan the week.

**Monthly (1st):** Life Review story → Habit monthly review (1.0) → F5 money close → body check →
learning finished items → set 1–3 goals for next month → F12.

---

## F12 Start a new month of habits

1. From the 28th: Home card "Set up January habits".
2. Sheet shows last month's habits with results and suggested target changes (adaptive targets).
3. **Keep all** (1 tap) or edit (add/remove/change targets) → Start.
4. On the 1st the new monthly arc starts; streak and shields carry over if back-to-back.
5. If a seasonal challenge (Winter Arc) is starting, the sheet offers it instead.

**Fast path:** Keep all → Start (2 taps).

**What can go wrong:** not set up by the 1st → arc auto-created with last month's habits at 00:00 and a
banner "Started with December's habits — edit until Day 3".
