# Fitness pillar — module specs

Part of [B-Core 2.0 PRD](../PRD.md). Every sub-module uses the same template: purpose, micro-functionalities,
data, rules, fastest flow, screens & states, Home / Dashboard / Reports, links, test cases, edge cases.

Engine: `packages/fitness-engine` (new) + `packages/arc-engine` (exists). All formulas below live in
engines as pure functions with Vitest tests named after the test-case IDs.

| # | Sub-module | Route | Release |
| --- | --- | --- | --- |
| FIT-1 | Monthly Habit Tracker | `/fitness/habits` | 2.0-α |
| FIT-2 | Body Metrics | `/fitness/body` | 2.0-β2 |
| FIT-3 | Nutrition (calories, macros, micros, protein) | `/fitness/food` | 2.0-β2 |
| FIT-4 | Water | `/fitness/water` | 2.0-β2 (Quick Add in α) |
| FIT-5 | Supplements | `/fitness/supplements` | 2.1 |
| FIT-6 | Workout Log | `/fitness/workout` | 2.0-β2 |
| FIT-7 | Weekly Workout Planner | `/fitness/planner` | 2.0-β2 |
| FIT-8 | Sleep Tracker | `/fitness/sleep` | 2.0-β2 |
| FIT-9 | Meal Plan | `/fitness/meals` | 2.1 |
| FIT-10 | Skincare | `/fitness/skin` | 2.1 |
| FIT-S | Suggested: Steps & cardio, Health (meds, doctor, reports), Progress photos | — | Should |

---

## FIT-1 Monthly Habit Tracker

**Purpose:** the Winter Arc experience, every month. One engine, two modes **[Decided]**:

- **Monthly mode:** an arc of one calendar month (one chapter). Starts on the 1st (or mid-month, pro-rated).
- **Challenge mode:** multi-month seasonal arcs (Winter Arc 92 days, Spring/Summer, 30/60/75-day). Rules
  unchanged from `docs/MASTER_DOC.md`.

**Micro-functionalities**

- All 1.0 features: 5 habit types, statuses, points, daily score, strong day, never-miss-two streak,
  shields, sick days, cutoff at noon next day, lock after Day 3, tracker grid, Day Detail, dashboard,
  weekly/monthly reports.
- **New month in 30 s:** on the last 3 days of the month, Home shows "Set up January": carry over all
  habits (default), with suggested target changes (Master Doc I4 adaptive targets: raise if Done ≥ 90%,
  lower if Minimum ≥ 50%).
- **Streak continues across months** in monthly mode (arc streak carries over if months are back-to-back;
  shields carry, max 2). **[Proposal]**
- Habit library: templates by pillar (body, mind, discipline, money — e.g. "No spend day", "Log all
  expenses"); a habit can be in any pillar.
- **Auto-linked habits:** a habit can be bound to a data source so it logs itself (see Links). Manual
  override always allowed until cutoff.
- Month calendar print sheet (1.0 BACKLOG item).
- Run monthly and a challenge at the same time? **No** — one active arc per user stays (Master Doc A).
  A challenge replaces monthly mode for its length; monthly resumes after.

**Data:** as Master Doc section 14, plus `arc.mode (monthly|challenge)`, `arc.template_id`,
`habit.source_binding (json: {module, metric, rule})`.

**Rules**

- Monthly arc length = days in month; chapter = whole month; Day 3 lock applies from the arc start.
- Sick days in monthly mode: 1 per month (Master Doc: 1 per 30 days).
- Ranks: arc points per arc; monthly mode shows a **lifetime rank** too (sum of all arcs) **[Proposal]**.
- Bound habit status = engine rule applied to source value (e.g. water ≥ 3000 ml → done; ≥ 2000 → minimum).

**Fastest flow:** Home habit card → tap chip (yes/no) or +step (count) → done. 1 tap.

**Screens & states:** Today, Tracker, Dashboard, Reports, Setup (1.0) + "New month" sheet. States as
Master Doc section 13 + "month ending" (setup prompt), "linked habit auto-logged" (badge "Auto · Water").

**Home card:** ring + 10 chips + streak pill (1.0 Today, compact). **Dashboard:** heatmap, score trend,
habit completion bars, category balance. **Reports:** habit weekly/monthly (1.0).

**Links:** Water → habit "3L Water"; Workout Log/Planner → "MMA Training"; Steps → "10k Steps"; Books →
"Read 10 Pages"; To-dos Top 3 → "Top 3 Tasks Done"; Skincare routine → "Skin Care"; Sleep bedtime →
"Phone Off by 12 AM" (suggest only — bedtime ≠ phone off; user confirms).

**Test cases**

- TC-FIT-01: monthly arc for Feb 2027 has 28 days and 1 chapter.
- TC-FIT-02: mid-month start on 15 Jan creates a 17-day arc ending 31 Jan.
- TC-FIT-03: streak 12 on 31 Jan carries to 1 Feb arc when Feb arc starts 1 Feb.
- TC-FIT-04: gap of one month without an arc resets the carried streak to 0.
- TC-FIT-05: bound water habit with 2,400 ml at cutoff resolves to minimum.
- TC-FIT-06: manual override of a bound habit before cutoff wins over the source value.
- TC-FIT-07: adaptive target suggestion when Done ≥ 90% in the month.

**Edge cases:** source data edited after cutoff (habit snapshot stays final, Master Doc rule); habit
removed in new month (history kept); timezone change mid-month (Master Doc E-cases).

---

## FIT-2 Body Metrics

**Purpose:** see the body change over time against a goal.

**Micro-functionalities**

- Log weight (kg, 0.1), body-fat %, waist, chest, arms, thighs, hips, neck, resting heart rate.
- Morning weigh-in reminder (optional), same time daily.
- **7-day moving average** line over raw points (daily noise hidden); weekly change.
- Goal: target weight + date → required kg/week and "on track / behind".
- BMI (shown small), estimated lean mass (if BF% logged).
- Monthly Body Check from Winter Arc becomes this module's monthly prompt.
- Progress photos (S14, private, side-by-side compare).
- Units toggle kg/lb, cm/in.

**Data:** `BodyLog(date, weight_kg, bf_pct?, measurements json, rhr?, note)`; `BodyGoal(target_kg, by_date)`; `ProgressPhoto(date, pose, attachment_id)`.

**Rules:** one weight per day (latest wins; history shows edits); moving average = mean of last 7 logged
days within 10 days; required rate = (current_avg − target)/weeks_left; warn if > 1% bodyweight/week.

**Fastest flow:** Quick Add `wt 72.4` or Home Body card → keypad prefilled with yesterday → Save. 2 taps.

**Screens & states:** Body page (chart + latest + goal + measurements table). Empty: "Log your first
weight" with keypad. One point: chart shows dot + "trend after 3 logs". Goal reached: celebrate + new goal.

**Home:** weight today vs avg (only on weigh-in days or if reminder on). **Dashboard:** weight trend,
measurement deltas. **Reports:** weekly change, monthly change, body check.

**Links:** Nutrition targets (TDEE uses latest weight); Water target (35 ml × kg); Goals.

**Test cases:** TC-FIT-10 moving average skips missing days; TC-FIT-11 two logs same day keep latest;
TC-FIT-12 required rate warning at > 1%/week.

**Edge cases:** big jump (> 3 kg in a day) asks "Sure?"; unit switch converts history display only.

---

## FIT-3 Nutrition (calories, protein, macros, micros)

**Purpose:** hit protein and calorie targets with as little typing as possible.

**Micro-functionalities**

- **Targets** from profile (age, sex, height, weight, activity, goal: cut/maintain/bulk): BMR (Mifflin-St
  Jeor) × activity = TDEE; goal adjust −20% / 0 / +10%; protein default 1.8 g/kg; fat 25% kcal; carbs rest.
  User can override any target.
- **Food library:** seeded Indian foods (roti, dal, rice, paneer, egg, chicken curry, poha, idli, dosa,
  chai, banana…) with per-serving values; user foods; recipes (ingredients → per serving).
- **Log by meal** (breakfast, lunch, snacks, dinner, pre/post workout) or just "today".
- **Fast logging:** recent foods first; "same as yesterday's breakfast"; saved meals ("My breakfast");
  serving steppers (½, 1, 2); quick-add calories/protein only (`protein 30`).
- Micros (Should): fibre, sugar, sodium, iron, calcium, vitamin D/B12 — shown only if food has data.
- Barcode scan (Later, native) and photo log (Later).
- Day summary: kcal ring, protein bar, macro split; "protein left: 48 g → e.g. 200 g paneer".
- Eating window (optional): first/last meal time.

**Data:** `Food(name, serving_name, serving_g, kcal, protein, carbs, fat, fibre?, micros json, source)`;
`Recipe(name, items[], servings)`; `FoodLog(date, meal, food_id|recipe_id, qty, kcal…snapshot)`;
`NutritionTarget(kcal, protein, carbs, fat, from, to)`.

**Rules:** log stores a value snapshot (editing the food later does not change past days); day totals =
sum of snapshots; adherence day = protein ≥ 90% target and kcal within ±10% **[Proposal]**.

**Fastest flow:** Home Food card → "Recent" row → tap "2 roti + dal" → logged. 2 taps. Or Quick Add `ate 2 roti dal`.

**Screens & states:** Food day view (meals list + totals), search sheet (recent / saved / library / create),
targets setup. Empty day: suggestion chips from recent. No profile: targets wizard (4 fields). Unknown
food: create in-line with only kcal + protein required.

**Home:** kcal ring + protein bar + "log meal" button. **Dashboard:** protein adherence days, kcal trend vs
target, macro split average, top protein sources. **Reports:** avg kcal/protein, adherence days, best/worst day.

**Links:** Meal Plan (planned meals → one-tap "ate this"); Workout (training-day targets +200 kcal
optional); Body (weight for TDEE); Habit "No Junk" (foods tagged junk → suggest Minimum/Missed).

**Test cases:** TC-FIT-20 Mifflin-St Jeor for 72 kg / 178 cm / 24 y male; TC-FIT-21 editing a food keeps
past snapshots; TC-FIT-22 recipe per-serving math; TC-FIT-23 adherence rule.

**Edge cases:** logging for yesterday (allowed any time; no cutoff for nutrition); deleting a food used in
logs (soft delete, logs keep snapshot).

---

## FIT-4 Water

**Purpose:** drink enough, log in one tap.

**Micro-functionalities**

- Buttons +250 / +500 / custom; long-press to set your glass/bottle sizes (e.g. 750 ml bottle).
- Daily target: default 35 ml × weight, min 2,000; or fixed (3,000 from Winter Arc).
- Undo last; edit entries list with times.
- Smart reminders (Should): only if behind pace (e.g. < 40% by 14:00); stop when target hit.
- Feeds habit "3L Water" automatically.

**Data:** `WaterLog(date, ml, at)`; target in module settings.

**Rules:** day total = sum; pace = total / (target × elapsed share of waking day 07:00–23:00).

**Fastest flow:** Home water chip "+250" → done. 1 tap. Quick Add `w 500`.

**Screens & states:** water page = big bottle fill + today's entries + 7-day bars. Target hit = filled +
check. Over target: fine, no warning (unless > 6 L: gentle note).

**Home:** progress + "+250". **Dashboard:** days target hit, avg ml. **Reports:** hit rate, avg.

**Links:** Habit #1 (bound); Body (target from weight).

**Test cases:** TC-FIT-30 total → habit status done at 3,000, minimum at 2,000; TC-FIT-31 pace reminder
not sent when ahead; TC-FIT-32 undo removes last entry only.

---

## FIT-5 Supplements

**Purpose:** take the stack on time, never run out.

**Micro-functionalities**

- Stack: name, dose, unit, timing (morning, pre-workout, post-workout, with meal, night), days (daily /
  training days only / custom).
- Checklist per time slot on Home; "Took all morning" one tap.
- Stock: pack size + doses left → "Refill in 5 days" reminder; link to buy (user URL).
- Cycle support (e.g. 8 weeks on / 2 off) **[Should]**.
- History calendar; adherence %.
- Medicines (S12) reuse the same model with stricter reminders.

**Data:** `Supplement(name, dose, unit, slots[], schedule rrule, stock_units, per_dose, buy_url)`;
`SupplementLog(date, supplement_id, slot, taken_at, skipped)`.

**Rules:** doses left = stock − taken; days left = doses left / doses per day; refill alert at ≤ 7 days;
training-day-only supplements follow the Workout Planner.

**Fastest flow:** Home "Supps · Morning (2)" → tap "Took all". 1 tap. Quick Add `took creatine`.

**States:** empty (template stacks: basic gym — whey, creatine, multivitamin, omega-3, vitamin D);
out of stock (red pill, "Mark refilled"); skipped (counts against adherence only if not "skip with reason").

**Home:** pending slot checklist. **Dashboard:** adherence %. **Reports:** adherence, refills.

**Links:** Workout Planner (training days), Nutrition (whey adds protein if supplement has macros), Finance
(refill purchase → expense suggestion).

**Test cases:** TC-FIT-40 training-day-only creatine not due on Sunday rest; TC-FIT-41 refill alert at 7 days left.

---

## FIT-6 Workout Log

**Purpose:** log training fast (gym, MMA, running, home) and see progress.

**Micro-functionalities**

- Session types: **strength** (exercise → sets × reps × kg), **MMA/combat** (rounds × minutes, drills,
  sparring yes/no, intensity 1–10), **cardio** (distance, time, pace, HR avg), **mobility/other** (minutes).
- Start from: today's planned workout (Planner) — one tap; a template; or empty.
- **Live mode:** current exercise big, previous session's numbers shown ("last: 60×8, 60×8, 57.5×7"),
  +/- steppers, ✓ set, auto rest timer (90 s default, per exercise).
- Exercise library (seeded ~150: gym, calisthenics, MMA drills) + custom.
- PR detection: heaviest weight, best estimated 1RM (Epley), most reps at weight, longest run → badge.
- Session RPE, notes, body-part tags, duration auto from start/finish.
- Quick log afterwards (no live mode): `bench 60x8x3`, `mma 60`.

**Data:** `Exercise(name, kind, muscles[], equipment)`; `WorkoutSession(date, type, start, end, rpe,
plan_id?, note)`; `WorkoutSet(session_id, exercise_id, order, kg, reps, rounds, minutes, distance_km, done)`.

**Rules:** volume = Σ kg × reps; e1RM = kg × (1 + reps/30); PR if strictly greater than all previous for
that exercise; session completes a planned workout when ≥ 1 set logged in a planned block **[Proposal]**.

**Fastest flow:** Home "Workout: Boxing + Core 17:00" → Start → (live) ✓ ✓ ✓ → Finish. Or `mma 60` → done.

**States:** no plan today ("Rest day" or "Start empty"); session in progress (sticky bar on all pages
"Workout 32:10 — Resume"); offline (works fully, sync later); unfinished session older than 6 h → auto-finish
with prompt.

**Home:** workout of the day + Start. **Dashboard:** sessions/week vs plan, volume trend, PR list,
minutes by type. **Reports:** workouts done, total volume, PRs, MMA rounds.

**Links:** Planner (plan → session), Habit "MMA Training" (session done/minimum: < 15 min = minimum
"shadow boxing" rule from Master Doc), Nutrition (training-day targets), Sleep (recovery insight).

**Test cases:** TC-FIT-50 Epley for 100×5 = 116.7; TC-FIT-51 PR only when strictly greater; TC-FIT-52 MMA
session of 12 min sets habit to minimum; TC-FIT-53 volume ignores unfinished sets.

---

## FIT-7 Weekly Workout Planner

**Purpose:** plan the week once, then just press Start every day.

**Micro-functionalities**

- Week grid Mon–Sun; each day: rest or one/more blocks (e.g. "MMA 18:00", "Strength: Push").
- Split templates: PPL, Upper/Lower, Full body 3×, MMA + strength (default for owner: MMA Mon–Sat,
  Sun rest — matches Winter Arc habit #4).
- Block = list of exercises with target sets/reps/kg (progression rule: +2.5 kg when all sets hit).
- Repeat every week (default) or one-off week; drag to move a day; "Skip & shift".
- Calendar export (.ics, Master Doc I12) **[Should]**.
- Week adherence: planned vs done.

**Data:** `WorkoutPlan(name, weeks, active)`; `PlanDay(plan_id, weekday, blocks[])`; `PlanBlock(type,
time?, exercises[{exercise_id, sets, reps, kg}])`.

**Rules:** adherence = planned blocks done / planned blocks (rest days excluded); moving a block in the
current week does not change the template unless "apply to all weeks".

**Fastest flow:** Planner → pick template → Save. Daily use is from Home (Start).

**States:** no plan (template picker); this week edited (badge "changed this week"); missed day → Home
next morning: "Missed Push day — Do today / Skip".

**Home:** today's block. **Dashboard:** adherence. **Reports:** planned vs done per week.

**Links:** Workout Log, Habit MMA schedule (planner rest days = habit rest days, Master Doc schedule),
Supplements (training days), Meal Plan (training vs rest day meals).

**Test cases:** TC-FIT-60 Sunday rest excluded from adherence; TC-FIT-61 progression adds 2.5 kg after all sets hit.

---

## FIT-8 Sleep Tracker

**Purpose:** sleep enough and regularly; see what sleep does to everything else.

**Micro-functionalities**

- Log bedtime, wake time (default from yesterday), quality 1–5, wake-ups, nap minutes, note.
- Morning check-in prompt on first open after 05:00: "Slept 23:40 → 06:50?" → ✓ (1 tap) or adjust.
- Sleep score 0–100 **[Proposal]**: duration vs target (50%), regularity vs 7-day mean bedtime (30%),
  quality (20%).
- Targets: duration (default 7 h 30), bedtime (default 23:30).
- Wind-down reminder 30 min before target bedtime.
- Health Connect / Apple Health import (Later).

**Data:** `SleepLog(night_of_date, bed_at, wake_at, quality, wakeups, nap_min, note)`.

**Rules:** night belongs to the date you went to bed (bed 00:40 on 24 Dec counts as night of 23 Dec if
before 05:00); duration = wake − bed; regularity penalty = |bed − mean bed| in 15-min steps.

**Fastest flow:** morning prompt → ✓. 1 tap. Quick Add `slept 11:40-6:50`.

**States:** no log (prompt on Home until 12:00); > 14 h duration → "Sure?"; nap only day.

**Home:** last night duration + score (morning only). **Dashboard:** duration bars vs target, bedtime
scatter, score trend. **Reports:** avg duration, regularity, best/worst nights.

**Links:** Habit "Phone Off by 12 AM" (suggestion), Dashboard insights (sleep → habits, spend, workouts),
Entertainment (late watching → bedtime insight).

**Test cases:** TC-FIT-70 bed 00:40 maps to previous night; TC-FIT-71 score for 7 h 30 on target bedtime
quality 4 = 96; TC-FIT-72 duration across midnight.

---

## FIT-9 Meal Plan

**Purpose:** decide food once a week; logging becomes one tap.

**Micro-functionalities**

- Week × meals grid; drop saved meals/recipes in slots; copy day / copy last week.
- Targets check per day (planned kcal/protein vs target) before the week starts.
- **Grocery list** (S29) auto from plan (ingredients × servings, grouped by aisle); tick off; share as text.
- Training vs rest day plans.
- "Ate as planned" one tap → Nutrition logs; "Ate something else" → normal log.
- Meal prep notes (cook Sunday: 6 × chicken rice).

**Data:** `MealPlan(week_start)`; `MealSlot(date, meal, recipe_id|food_id, qty)`; `GroceryItem(plan_id, name, qty, unit, done)`.

**Rules:** "ate as planned" creates FoodLog snapshots from the slot; grocery qty = Σ ingredients rounded up to pack units if set.

**Fastest flow:** Home "Lunch planned: Chicken rice" → "Ate it". 1 tap.

**States:** no plan (start from last week / template); slot without recipe (free text, kcal optional).

**Home:** next meal. **Dashboard:** plan adherence. **Reports:** meals as planned %, grocery spend (from Finance tag).

**Links:** Nutrition, Finance (grocery expenses tagged), Planner (training days).

**Test cases:** TC-FIT-80 grocery list merges same ingredient from two recipes; TC-FIT-81 ate-as-planned snapshot.

---

## FIT-10 Skincare

**Purpose:** keep a simple AM/PM routine and know which products work.

**Micro-functionalities**

- Routines: AM and PM step lists (cleanser, serum, moisturiser, sunscreen…); some steps on certain days
  (exfoliate Wed/Sat).
- One-tap "Done AM" or per step ticks; Minimum = cleanser only (matches habit #9 "face wash only").
- Products: name, step, opened date, PAO (months after opening) → expiry reminder; cost → Finance.
- Skin log (optional): condition 1–5, breakout yes/no, photo (private).
- Reactions: mark product "caused breakout" → shows in product history.

**Data:** `SkinRoutine(slot AM|PM, steps[{name, product_id?, days?}])`; `SkinLog(date, slot, steps_done[],
condition?, photo_id?)`; `SkinProduct(name, step, opened_on, pao_months, price)`.

**Rules:** routine done = all steps due today ticked; minimum = cleanser ticked; feeds habit "Skin Care".

**Fastest flow:** Home "PM routine" → "Done". 1 tap.

**States:** empty (template routine: basic 3-step); product expired (amber chip).

**Home:** pending routine (morning / night). **Dashboard:** routine streak, condition trend. **Reports:** AM/PM %.

**Links:** Habit #9 (bound), Finance (product purchase), Reminders (expiry).

**Test cases:** TC-FIT-90 cleanser only → minimum; TC-FIT-91 exfoliate step not due on Monday.

---

## FIT-S Suggested additions (Should)

- **Steps & cardio:** manual daily steps (or Health Connect later) → binds habit "10k Steps Outside".
- **Health:** medicines (reuse Supplements model, stricter reminders), doctor visits, lab reports
  (attachments + key values like Vitamin D, HbA1c with trend), allergies.
- **Progress photos:** under Body Metrics, private, compare two dates side by side.
