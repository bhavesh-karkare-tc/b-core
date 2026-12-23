# Finance pillar — module specs

Part of [B-Core 2.0 PRD](../PRD.md). Engine: `packages/finance-engine` (new). All money is integer paise;
display as ₹1,23,456.78. Finance sits behind the app lock (PRD 4.8).

**[Decided]** Data comes in by **manual entry + smart import**: 2-tap manual entry, CSV/PDF bank statement
import, and (with the native Android app, 2.1+) reading bank/UPI SMS. No bank auto-sync in 2.0; Account
Aggregator is listed as Later (S26). B-Core **never** stores full account/card numbers, passwords or UPI PINs
and never initiates payments.

| # | Sub-module | Route | Release |
| --- | --- | --- | --- |
| FIN-1 | Bank Accounts (and wallets, cash) | `/finance/accounts` | 2.0-β1 |
| FIN-2 | Income | `/finance/transactions?type=income` | 2.0-β1 |
| FIN-3 | Expenses & Categories | `/finance/transactions` | 2.0-β1 (Quick Add in α) |
| FIN-4 | UPI Payments | (mode on transactions + import) | 2.0-β1 |
| FIN-5 | Monthly Budget | `/finance/budget` | 2.0-β1 |
| FIN-6 | Savings (goals) | `/finance/goals` | 2.1 (basic in β1) |
| FIN-7 | Investments | `/finance/invest` | 2.1 |
| FIN-8 | Loans & EMIs | `/finance/loans` | 2.1 |
| FIN-9 | Insurance | `/finance/insurance` | 2.1 |
| FIN-10 | Net Worth | `/finance/net-worth` | 2.1 |
| FIN-11 | Recurring Payments & Subscriptions | `/finance/recurring` | 2.0-β1 |
| FIN-12 | Bills | `/finance/bills` | 2.0-β1 |
| FIN-S | Suggested: Credit Cards, Lent/Borrowed, Tax, Emergency Fund | — | Should |

**Finance overview (`/finance`)**: this month in/out/left, safe-to-spend today, budget bars (top 5),
upcoming bills & EMIs (7 days), accounts total, net worth (if set up), "Review N imported items".

---

## FIN-1 Bank Accounts (and wallets, cash)

**Purpose:** every rupee sits somewhere; balances you can trust.

**Micro-functionalities**

- Account types: savings, current, salary, credit card (see FIN-S), wallet (Paytm etc.), cash, investment
  cash, loan (liability).
- Fields: name ("HDFC Salary"), bank, last 4 digits, opening balance + date, colour, default payment
  mode, linked UPI handle label (e.g. "GPay on HDFC").
- Balance = opening + Σ in − Σ out (+ transfers).
- **Reconcile:** "Bank says ₹12,430" → shows difference → add adjustment or find missing transactions
  (suggests from import).
- Transfers between accounts (not income/expense); ATM withdrawal = transfer to Cash.
- Archive closed accounts (history kept).
- Default account for Quick Add.

**Data:** `Account(name, type, bank, last4, opening_paise, opening_date, currency, archived)`;
`Transaction(account_id, type in|out|transfer|adjustment, amount_paise, date, …)` (shared with FIN-2/3).

**Rules:** balance computed, never stored (cached snapshot for speed); transfer = one row with from/to,
excluded from income/expense totals; adjustment excluded from budgets.

**Fastest flow:** setup — "Add account" → name + balance → Save (2 fields). Reconcile — account → "Reconcile" → type bank balance → Add adjustment.

**States:** no accounts (one is auto-created: "Cash" + prompt for main bank); negative balance (allowed,
flagged); last reconciled > 30 days → nudge.

**Home:** none (Finance card shows total). **Dashboard:** balances by account, cash-flow. **Reports:** opening/closing per account.

**Test cases:** TC-FIN-01 balance with transfers in/out; TC-FIN-02 transfer not counted as expense;
TC-FIN-03 reconcile creates adjustment of the difference.

---

## FIN-2 Income

**Purpose:** know what comes in and when.

**Micro-functionalities**

- Sources: salary, freelance, business, interest, dividend, refund, gift, cashback, other (editable).
- Expected income (recurring): salary on 1st → "Salary expected" on Home; one tap to confirm actual amount.
- Gross vs net (optional): salary with TDS/PF deduction lines (feeds Tax).
- Refunds can be linked to the original expense (reduces that category's spend instead of income) **[Proposal]**.

**Rules:** income totals exclude transfers and refunds-linked; savings rate = (income − expenses) / income.

**Fastest flow:** Quick Add `+52000 salary` or Home "Salary expected ₹52,000 → Received". 1 tap.

**States:** expected not received by +3 days → "Salary late?" Home note.

**Dashboard:** income by source, in vs out. **Reports:** monthly income, savings rate.

**Test cases:** TC-FIN-10 linked refund reduces expense category; TC-FIN-11 savings rate with zero income shows "—".

---

## FIN-3 Expenses & Categories

**Purpose:** log every spend in seconds; see where money goes.

**Micro-functionalities**

- **Add expense sheet:** amount keypad first (auto-focus), then category grid (8 recent/top), then Save.
  Optional: note, merchant, account, payment mode, date, tags, split, receipt photo.
- Default categories (two levels) **[Proposal]**: Food (groceries, eating out, tea/snacks, delivery),
  Transport (fuel, cab/auto, metro, parking), Home (rent, electricity, internet, maintenance), Shopping,
  Health (medicines, doctor, gym, supplements), Personal care (skincare, salon), Entertainment (OTT,
  movies, games), Education (courses, books), Family, Gifts, Travel, Fees & charges, EMI (system), Investment
  (system, not expense), Other.
- Payment modes: UPI, card, cash, net banking, wallet, auto-debit.
- **Merchant rules:** "Swiggy" → Food › Delivery (learned from your last choice; editable list).
- Split an expense across categories; shared expense with friends → Lent (FIN-S).
- Templates/favourites: "Metro ₹40", "Chai ₹20" as one-tap chips.
- Bulk edit (category, tag) from list; search; filters (date, category, mode, account, amount).
- Tags (e.g. #trip-goa, #wedding) for cross-category tracking.
- Need/Want flag (optional) for spend insight.

**Data:** `Category(name, parent_id, icon, kind expense|income, system)`; `Transaction(... category_id,
merchant, mode, note, tags[], need_want?, receipt_id?, source manual|import|sms|recurring, import_ref?)`;
`MerchantRule(pattern, category_id, mode?)`.

**Rules:** category spend = Σ out in category − linked refunds; deleting a category asks to move its
transactions; system categories (EMI, Investment, Transfer) cannot be deleted.

**Fastest flow:** Home `+ Expense` → type 120 → tap Food → saved (3 taps). Quick Add `swiggy 349`
(merchant rule fills category + mode).

**States:** empty (sample categories + "Log your first spend"); no category chosen → saved as
"Uncategorised" and shown in Inbox (never blocks); future-dated (allowed, marked "planned").

**Home:** Money card "₹840 safe to spend today" + `+ Expense`. **Dashboard:** spend by category (bar),
daily spend line, top merchants, need vs want. **Reports:** monthly spend by category, MoM change, biggest
expenses, money leaks.

**Links:** Budget, Bills, Recurring, Lent/Borrowed, Fitness (supplement/skincare purchases), Learning
(course purchases), Entertainment (OTT subscriptions).

**Test cases:** TC-FIN-20 merchant rule applies last chosen category; TC-FIN-21 split totals equal amount;
TC-FIN-22 delete category moves transactions; TC-FIN-23 uncategorised goes to Inbox.

---

## FIN-4 UPI Payments

**Purpose:** most spending is UPI; capture it with almost no typing. UPI is a **payment mode + import
source**, not a separate ledger.

**Micro-functionalities**

- UPI as payment mode with app label (GPay, PhonePe, Paytm, BHIM) and account (which bank it debits).
- **Statement import (2.0):** upload CSV/XLS/PDF from bank or UPI app → parse rows (date, amount,
  narration, UPI ref) → auto-categorise by merchant rules → **review screen** (approve all / fix few) →
  saved. Duplicate detection against manual entries (same amount ± 1 day, same account).
- **SMS reading (2.1, Android native only):** bank/UPI debit SMS → notification "₹349 to SWIGGY — Food?
  ✓" → one tap. Never reads OTPs; on-device parsing; opt-in.
- UPI narration parser: extracts payee VPA/name ("UPI/DR/1234/SWIGGY/…").
- Monthly UPI view: count, total, top payees, small-ticket spend (< ₹200) total.

**Data:** `ImportBatch(source, file_name, account_id, rows, status)`; `ImportRow(batch_id, raw json,
parsed json, match_transaction_id?, status new|duplicate|approved|ignored)`.

**Rules:** duplicate if |amount| equal, same account, date within ±1 day, and (UPI ref equal or narration
similar); duplicates default to "ignore" but are shown.

**Fastest flow:** monthly — Finance → Import → choose file → "48 new, 6 duplicates" → Approve all → fix 3 categories. Under 2 minutes for a month.

**States:** unsupported file (show supported banks list + CSV template); parse errors per row (row left
in review with raw text); partial import resume.

**Dashboard:** UPI share of spend, small-ticket leak. **Reports:** UPI count/total, top payees.

**Test cases:** TC-FIN-30 HDFC CSV row parse; TC-FIN-31 duplicate within ±1 day; TC-FIN-32 merchant rule on narration;
TC-FIN-33 credit rows become income/refund candidates.

**Edge cases:** reversed/failed UPI (credit with same ref → pair as refund); statement in another
currency (reject in 2.0).

---

## FIN-5 Monthly Budget

**Purpose:** decide the month's money before it's spent; know daily how much is OK to spend.

**Micro-functionalities**

- Budget per category (envelopes) + overall cap; start from last month's actuals or 50/30/20 template.
- **Safe to spend today** = (remaining flexible budget − upcoming bills/EMIs this month) / days left.
- Rollover options per category: none / carry unspent / carry overspend.
- Alerts at 80% and 100% of a category (one push each, respect global cap).
- Fixed vs flexible categories (rent fixed; food flexible).
- Mid-month adjust (move ₹ between envelopes; logged).
- Month close (with Monthly review): actual vs budget table, suggestions for next month.
- No-spend days counter (optional habit link).

**Data:** `Budget(month, total_paise?)`; `BudgetLine(budget_id, category_id, amount_paise, rollover)`; `BudgetMove(from, to, amount, at)`.

**Rules:** spent = category spend (FIN-3 rule) in month; left = amount + rollover − spent; safe-to-spend
excludes fixed categories already paid; never below 0 (show "over by ₹X").

**Fastest flow:** new month — "Copy last month" → adjust 2 lines → Save (≤ 30 s). Daily — read number on Home.

**States:** no budget (Home shows "Set a budget in 30 s"); overspent category (ember, "Move ₹ from…");
first month without history (template amounts from income).

**Home:** safe to spend today. **Dashboard:** budget vs actual bars, burn line vs ideal. **Reports:** per
category result, overspend days.

**Test cases:** TC-FIN-40 safe-to-spend with upcoming rent; TC-FIN-41 carry unspent rollover; TC-FIN-42
80% alert fires once; TC-FIN-43 refunds reduce spent.

---

## FIN-6 Savings (goals and sinking funds)

**Purpose:** save toward specific things; see savings rate.

**Micro-functionalities**

- Goal: name, target ₹, by date, linked account (optional), icon. E.g. "MMA gloves ₹6,000 by Feb",
  "Emergency fund ₹1.5L", "Goa trip".
- Contributions: manual "Add ₹2,000", or auto monthly amount (recurring).
- Required per month = (target − saved) / months left; on track / behind.
- Sinking funds for yearly costs (insurance premium, gadgets) — auto-suggested from Insurance/Bills.
- Savings rate per month (FIN-2 rule) + history.
- Goal complete → move to "achieved", link to a cross-module Goal.

**Data:** `SavingsGoal(name, target_paise, by_date, account_id?, status)`; `GoalContribution(goal_id, amount_paise, date, transaction_id?)`.

**Fastest flow:** Goal card → "+ Add" → amount → Save. 2 taps.

**States:** no goals (suggest Emergency fund from avg expenses × 6); overdue goal.

**Dashboard:** goal progress bars, savings rate trend. **Reports:** saved this month, goals progress.

**Test cases:** TC-FIN-50 required per month; TC-FIN-51 contribution counted once even if linked to transfer.

---

## FIN-7 Investments

**Purpose:** see all investments in one place with current value; no trading.

**Micro-functionalities**

- Holdings by type: mutual funds, stocks, FD/RD, PPF, EPF, NPS, gold/SGB, crypto, other.
- Each holding: name, units/amount invested, current value (manual update; MF NAV / stock price fetch
  **Later** via free APIs), start date, maturity (FD).
- SIPs as recurring (FIN-11) creating "invest" transactions.
- Allocation chart (equity/debt/gold/cash); invested vs current; absolute gain; XIRR (Later).
- Maturity reminders (FD), lock-in (ELSS 3 yr) shown.
- CAS statement import (Later).

**Data:** `Holding(type, name, units?, invested_paise, current_paise, as_of, maturity?, lockin_until?)`; `HoldingTxn(holding_id, type buy|sell|dividend, units, amount_paise, date)`.

**Rules:** invest transactions are not expenses (system category); gain = current − invested; current
value stale if as_of > 30 days → "update values".

**Fastest flow:** monthly — Investments → "Update values" list → type new values → Save all.

**States:** none (empty with types); stale values; matured FD (prompt: renew / move to account).

**Dashboard:** total invested vs current, allocation. **Reports:** monthly invested, value change.

**Test cases:** TC-FIN-60 SIP not counted in expense; TC-FIN-61 allocation percentages sum to 100.

---

## FIN-8 Loans & EMIs

**Purpose:** know every EMI, what's left and how to finish early.

**Micro-functionalities**

- Loan: lender, type (home, car, personal, education, consumer/no-cost EMI, borrowed from family),
  principal, rate, tenure, start date, EMI day, account.
- Amortisation schedule (interest vs principal per month); outstanding today; months left; total interest.
- EMI as recurring → Bills list → "Paid" one tap (or auto-mark when import matches).
- **Prepayment what-if:** "Pay ₹50,000 extra in March" → reduce tenure vs reduce EMI, interest saved.
- Loan closure checklist (NOC, etc.) **[Should]**.

**Data:** `Loan(name, type, principal_paise, annual_rate_bp, tenure_months, start_date, emi_day, account_id)`; `LoanPayment(loan_id, date, amount_paise, kind emi|prepay)`.

**Rules:** EMI = P·r(1+r)^n / ((1+r)^n − 1), r = monthly rate; outstanding from schedule adjusted by
actual payments; EMI split: interest part counts as expense (category EMI › Interest), principal part
reduces liability **[Proposal]**.

**Fastest flow:** Home "EMI ₹8,420 due tomorrow" → Paid. 1 tap.

**States:** no loans (hide from sidebar unless enabled); overdue EMI (ember, top of Home); loan closed.

**Dashboard:** total outstanding, EMI-to-income ratio. **Reports:** EMI paid, interest paid, outstanding change.

**Test cases:** TC-FIN-70 EMI for ₹5,00,000 at 10.5% for 60 months = ₹10,747; TC-FIN-71 prepayment
reduce-tenure months saved; TC-FIN-72 zero-interest no-cost EMI.

---

## FIN-9 Insurance

**Purpose:** never miss a premium; know what you're covered for.

**Micro-functionalities**

- Policy: type (health, term life, vehicle, home, travel, other), insurer, policy number (stored masked:
  last 4), sum insured, premium, frequency, next due, start/end, nominee, agent contact, document upload.
- Premium due reminders (30, 7, 1 days); premium → Bills; renewal flow.
- Coverage summary: health cover total, life cover vs 10× income guideline.
- Claims log (date, amount, status) **[Should]**.
- Feeds Tax (80D health, 80C life).

**Data:** `Policy(type, insurer, number_last4, sum_insured_paise, premium_paise, frequency, next_due, end_date, nominee, attachment_ids[])`.

**Fastest flow:** reminder → "Paid" → next due rolls forward.

**States:** none; expired policy (ember); due within 30 days (Home card).

**Dashboard:** cover summary. **Reports:** premiums paid this year.

**Test cases:** TC-FIN-80 yearly premium next_due rolls by 12 months after paid; TC-FIN-81 reminders at 30/7/1.

---

## FIN-10 Net Worth

**Purpose:** one number for overall financial progress.

**Micro-functionalities**

- Net worth = assets (accounts, investments, other assets like gold/vehicle/property at manual value) −
  liabilities (loans outstanding, credit card dues, borrowed).
- Monthly snapshot on the 1st (automatic) + manual snapshot any time.
- Line chart over months; change vs last month with "why" (savings, market, debt paid).
- Other assets: manual list with value and as-of date.
- Hide/mask by default (privacy).

**Data:** `Asset(name, kind, value_paise, as_of)`; `NetWorthSnapshot(date, assets_paise, liabilities_paise, breakdown json)`.

**Rules:** snapshot uses latest known values; stale components (> 30 days) flagged in snapshot.

**Fastest flow:** read only; monthly close asks to update stale values.

**States:** < 2 snapshots (show single value + "trend next month"); negative net worth (neutral wording).

**Dashboard:** net worth line. **Reports:** monthly change + breakdown.

**Test cases:** TC-FIN-90 snapshot math; TC-FIN-91 change attribution sums to total change.

---

## FIN-11 Recurring Payments & Subscriptions

**Purpose:** all repeating money in one list; catch forgotten subscriptions.

**Micro-functionalities**

- Recurring item: name, amount (fixed or variable), category, account, mode (auto-debit/manual),
  schedule (monthly day N, yearly, weekly, custom RRULE), start/end, reminder.
- Types: subscription (Netflix, Spotify, gym, iCloud), SIP, rent, EMI (from FIN-8), salary (income), allowance.
- Auto-create transaction on date (auto-debit) or create a "due" item (manual).
- **Subscription audit:** monthly cost total, yearly cost, "last used?" prompt for entertainment ones (links Entertainment).
- Price change detection from imports ("Netflix went ₹499 → ₹649").
- Detect recurring from history: same merchant, similar amount, monthly ≥ 3 times → suggest.

**Data:** `Recurring(name, kind, amount_paise, variable, category_id, account_id, rrule, auto, next_on, end_on)`.

**Rules:** next_on computed by `core-engine` RRULE subset; auto items create transactions at 06:00 local on the day.

**Fastest flow:** suggestion "Spotify ₹119 monthly?" → Add. 1 tap.

**States:** none; ended; paused.

**Dashboard:** fixed monthly commitments. **Reports:** subscriptions total, changes.

**Test cases:** TC-FIN-100 monthly on 31st falls on last day in Feb; TC-FIN-101 detection needs 3 occurrences.

---

## FIN-12 Bills

**Purpose:** see what's due, pay on time, mark paid fast.

**Micro-functionalities**

- Bill = due instance from a Recurring item or one-off (electricity, mobile, broadband, credit card,
  rent, maintenance, insurance, EMI).
- Status: upcoming → due today → overdue → paid (with amount, date, account) / skipped.
- Variable bills: enter amount when bill arrives ("Electricity ₹1,240 due 5 Jan").
- Reminders: 3 days before + due day 09:00 (bundled).
- "Mark paid" creates the expense transaction (or matches import).
- Bills calendar (month view) + list.
- Late history (on-time % in reports).

**Data:** `Bill(recurring_id?, name, amount_paise?, due_on, status, paid_on?, transaction_id?)`.

**Rules:** overdue when today > due_on and not paid; on-time % = paid on/before due / total paid.

**Fastest flow:** Home "Rent ₹15,000 due in 2 days" → Paid → (account default) done. 1 tap.

**States:** nothing due ("All clear for 7 days"); variable bill missing amount ("Enter amount").

**Home:** bills due ≤ 3 days. **Dashboard:** upcoming 30 days, on-time %. **Reports:** bills paid, late ones.

**Test cases:** TC-FIN-110 overdue transition; TC-FIN-111 mark paid creates one transaction; TC-FIN-112 import match marks paid.

---

## FIN-S Suggested additions

- **Credit cards (Should):** card account (last 4), limit, statement day, due day; spends during cycle;
  statement amount + minimum due → Bill; utilisation % (warn > 30%); paying the card = transfer from bank
  (not expense, to avoid double counting).
- **Lent / Borrowed (Should):** person, amount, date, reason, due; partial settle; "split expense with
  Rahul" from expense sheet; reminders; who owes whom summary.
- **Tax tracker (Should):** FY view (Apr–Mar); 80C (PPF, ELSS, EPF, life insurance, home-loan principal),
  80D (health insurance), HRA rent receipts, 24(b) home-loan interest; auto-filled from linked data;
  old vs new regime estimate (simple).
- **Emergency fund (Should):** target = 6 × average monthly essential expenses (last 3 months); progress
  from a tagged savings goal.
- **Documents vault (Later), trips budget (Later), shared/family finance (Later).**
