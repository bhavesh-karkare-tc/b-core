# Entertainment pillar — module specs

Part of [B-Core 2.0 PRD](../PRD.md). Engine: `core-engine` (reminders, recurrence) + small pure helpers
for episode math.

**[Proposal]** Movie/TV data comes from **TMDB** (free API, attribution required), fetched and cached
server-side through a `data/` adapter. Other media (anime, games, books for fun) can be added manually.
No user data is sent to TMDB beyond the search text.

**Goal of this pillar:** enjoy what you watch, never miss what you care about, and keep it from eating
sleep and habits. Entertainment's pillar score = days within your watch-time limit (PRD 4.4), not "watched a lot".

| # | Sub-module | Route | Release |
| --- | --- | --- | --- |
| ENT-1 | Currently Watching Tracker | `/entertainment/watching` | 2.0-RC |
| ENT-2 | New Release Notifications | `/entertainment/releases` | 2.0-RC |
| ENT-3 | Reminders | `/entertainment/reminders` (and platform-wide) | 2.0-RC |
| ENT-S | Suggested: Watchlist, History & ratings, Watch-time limit, Games/music/podcasts | — | Should / Later |

---

## ENT-1 Currently Watching Tracker

**Purpose:** know exactly where you are in every show; update in one tap.

**Micro-functionalities**

- Add title by search (TMDB) → poster, seasons, episodes, runtime, platform (manual pick: Netflix, Prime,
  Hotstar, JioCinema, SonyLIV, YouTube, cinema, other).
- Kinds: series, movie, anime, documentary, other (manual).
- **Ep +1** button: marks next episode watched with today's date; long-press to pick episode; "watched
  whole season".
- Progress: S2 E4 of 8 · 42% of show · time left (episodes × runtime).
- Status: watching, paused, dropped, finished, rewatching.
- Watch log per day → watch minutes (for limit and Sleep insight).
- Rating per episode/season (optional, 1–5) and notes.
- "Up next" row ordered by last watched / new episode available.
- Who with (solo, family, friends) optional tag.

**Data:** `Title(tmdb_id?, kind, name, poster_url, seasons json, runtime_min, platform)`; `WatchItem(title_id,
status, current_season, current_episode, started_on, finished_on, rating?)`; `WatchLog(watch_item_id, date,
season, episode, minutes, at)`.

**Rules:** next episode = after current; season end → next season E1 if exists; finished when last aired
episode watched and show "ended", else status "caught up".

**Fastest flow:** Home "Tonight: Dark S2E4" → Ep +1 (1 tap). Quick Add `ep+ dark`.

**States:** empty (search + "Popular in India" suggestions); caught up (waiting for new episodes); TMDB
unavailable (manual title entry, sync later); unknown runtime (default 45 min).

**Home:** "Up next" (evening only, after 18:00) **[Proposal]**. **Dashboard:** watch minutes/week, shows
in progress, finished this month. **Reports:** episodes, minutes, finished titles, top-rated.

**Links:** Sleep (late watching vs bedtime insight), Habits (watch limit vs score insight), Finance
(OTT subscriptions: "you haven't used Prime in 60 days"), Videos to watch (learning, separate).

**Test cases:** TC-ENT-01 Ep +1 at season end moves to next season; TC-ENT-02 caught up vs finished for
returning vs ended show; TC-ENT-03 watch minutes sum.

---

## ENT-2 New Release Notifications

**Purpose:** be told when something you care about comes out — and only that.

**Micro-functionalities**

- **Follow** a show (new season/episode), a movie (theatrical/digital release date), or a person (actor,
  director → new title announced) **[Should for person]**.
- Release calendar: this week / this month list of followed items with dates.
- Notification types: new episode today, new season announced, season premiere tomorrow, movie release
  this Friday. Each type on/off; default delivery bundled at 18:00 (one push per day max for this module).
- Region: India dates where TMDB has them; else global with label. **[Open question]** platform
  availability (JustWatch-style) not in 2.0.
- One tap from notification → "Add to watching" / "Remind me on release" / "Not interested".
- Daily background check (Vercel Cron, free tier): refresh followed titles' next episode/release dates.

**Data:** `Follow(target_type title|person, tmdb_id, notify_types[])`; `ReleaseEvent(title_id, kind
episode|season|movie, date, season?, episode?, notified_at?)`.

**Rules:** event notified once; events for dropped titles suppressed; a new episode for a "watching"
show moves it to the top of Up next.

**Fastest flow:** on any title → Follow (1 tap). Alert → "Add to watching" (1 tap).

**States:** nothing followed (suggest from watching list: "Follow all 4 shows?"); no upcoming dates; API error (keep last known dates, show "updated 2 days ago").

**Home:** "Out today: Dark S3E1" (only when true). **Dashboard:** upcoming 30 days count. **Reports:** —.

**Test cases:** TC-ENT-10 event notified only once; TC-ENT-11 dropped title suppressed; TC-ENT-12 bundling at 18:00 respects global cap.

---

## ENT-3 Reminders

**Purpose:** remember entertainment plans (and, platform-wide, anything else).

**Micro-functionalities**

- Reminder: text, date/time, recurrence, linked item (title, event, task, bill, person), channel (push, in-app).
- Entertainment presets: "Book tickets" (X days before movie release), "Watch party", "Match/stream
  starts", "Game launch", "Subscription renews — cancel?".
- Snooze (10 min, 1 h, tomorrow, pick); done; recurring next.
- Quick Add: `remind book tickets thu 8pm`.
- The same Reminder engine serves every pillar (PRD 4.7); this page shows all reminders filterable by pillar.

**Data:** `Reminder` (PRD section 5).

**Fastest flow:** Quick Add line → Enter. Snooze from notification.

**States:** no reminders; past due not done (stays until done/dismissed, max 7 days).

**Home:** reminders due today. **Dashboard/Reports:** —.

**Test cases:** TC-ENT-20 snooze tomorrow uses 09:00 local; TC-ENT-21 recurring reminder next instance;
TC-ENT-22 quiet hours delay to 07:00.

---

## ENT-S Suggested additions

- **Watchlist (Should):** "want to watch" list with priority, who recommended it, platform; "pick for
  tonight" by mood/time available (≤ 2 h).
- **History & ratings (Should):** everything finished with date and rating; year totals; rewatch.
- **Watch-time limit (Should):** daily/weekly minutes limit (e.g. 90 min/day); Home shows remaining;
  nudge after limit; feeds Entertainment pillar score and Sleep insight.
- **Games, music, podcasts, live events (Later):** same tracker model (progress + log + follow).
