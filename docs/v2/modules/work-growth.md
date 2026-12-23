# Work & Growth pillar — module specs

Part of [B-Core 2.0 PRD](../PRD.md). Engine: `packages/work-engine` (new) + `core-engine` (recurrence).

**[Proposal]** "Learnings" (courses, books, articles, videos) lives in this pillar: learning items become
tasks, progress and minutes in the same loops as work.

| # | Sub-module | Route | Release |
| --- | --- | --- | --- |
| WRK-1 | To-dos | `/work/today`, `/work/inbox` | 2.0-β3 (Quick Add in α) |
| WRK-2 | Project Planner | `/work/projects` | 2.0-β3 |
| WRK-3 | Project Progress Tracker | `/work/projects/[id]/progress` | 2.0-β3 |
| LRN-1 | Courses | `/work/learning/courses` | 2.0-β3 |
| LRN-2 | Books | `/work/learning/books` | 2.0-β3 |
| LRN-3 | Articles | `/work/learning/articles` | 2.0-β3 |
| LRN-4 | Videos to Watch | `/work/learning/videos` | 2.0-β3 |
| WRK-S | Suggested: Focus Timer, Notes, Weekly Review | — | Should |

---

## WRK-1 To-dos

**Purpose:** capture fast, decide what matters today, finish it.

**Micro-functionalities**

- Views: **Inbox** (no date), **Today** (due today + overdue + Top 3), **Upcoming** (7 days, calendar
  strip), **Project** lists, **Someday**, **Done** log.
- Task fields: title (only required), notes, due date/time, priority P1–P4, project, section, labels,
  subtasks (checklist), estimate (min), reminder, recurrence, link (URL), attachment.
- **Top 3 of today:** pin up to 3 tasks as the day's must-dos → feeds Winter Arc habit "Top 3 Tasks Done"
  (3 = done, 1–2 = minimum per Master Doc). **[Proposal]** Top 3 chosen at morning check-in or first open.
- Natural language: `todo call CA fri 5pm !p1 #taxes` → parsed chips.
- Recurring tasks ("every Mon", "every 2 weeks", "1st of month"), completing creates the next one.
- Overdue handling: morning "3 overdue → Today / Reschedule all / Pick".
- Keyboard: `q` quick add, `t` today, `x` complete, `1–4` priority, `d` date (web).
- Swipe right = done, swipe left = reschedule (mobile).
- Drag to reorder; group by project/priority.

**Data:** `Task(title, notes, due_on?, due_at?, priority, project_id?, section_id?, labels[], parent_id?,
estimate_min?, rrule?, is_top3_on?, status open|done|dropped, done_at, source)`.

**Rules:** overdue = due_on < today and open; Top 3 max 3 per day; habit "Top 3" resolves at cutoff from
Top 3 done count; recurring next instance from completion date or schedule (setting per task).

**Fastest flow:** Quick Add `todo …` → Enter (1 step). Complete: tap circle (1 tap).

**States:** empty Today ("Pick your Top 3" from Inbox suggestions); all done ("Day cleared"); overdue banner;
offline.

**Home:** Top 3 + next 3 tasks. **Dashboard:** done per day/week, Top 3 hit rate, overdue trend, by project.
**Reports:** tasks done, carried over, by label/project.

**Links:** Habit #8 (bound), Projects, Learning items ("Read ch. 4" task), Bills (optional task), Focus Timer, Calendar export.

**Test cases:** TC-WRK-01 Top 3 limit; TC-WRK-02 2 of 3 done → habit minimum; TC-WRK-03 recurring "every
Mon" next instance; TC-WRK-04 overdue computation at midnight in user timezone.

---

## WRK-2 Project Planner

**Purpose:** break a project into milestones and tasks and plan when they happen.

**Micro-functionalities**

- Project: name, goal/outcome, area (work, personal, side-project, learning), start, target date, status,
  colour, cover emoji.
- Structure: project → **milestones** → tasks (tasks are WRK-1 tasks with `project_id`).
- Views: **List**, **Board** (To do / Doing / Review / Done; custom columns), **Timeline** (milestones on
  weeks; drag dates), **Calendar**.
- Templates: "Software sprint", "Launch", "Course study plan", "Event".
- Plan a week: drag tasks into days (shares the Weekly plan screen with Workout/Meals — USER_FLOWS F6).
- Dependencies (Should): task B blocked by A.
- Notes & links per project; attachments.
- Archive / complete project with a short retro.

**Data:** `Project(name, outcome, area, start_on, target_on, status active|paused|done|archived, color)`;
`Milestone(project_id, name, due_on, order, done_at)`; `BoardColumn(project_id, name, order)`; `Task.milestone_id`, `Task.column_id`.

**Fastest flow:** New project → template → name + target date → Create (tasks pre-filled).

**States:** no projects (templates); project with no tasks ("Add first milestone"); paused (greyed).

**Home:** none (tasks surface via To-dos). **Dashboard:** active projects with % and RAG. **Reports:** per project done this week.

**Test cases:** TC-WRK-10 template creates milestones + tasks with relative dates; TC-WRK-11 moving a milestone shifts its tasks (option).

---

## WRK-3 Project Progress Tracker

**Purpose:** know honestly whether a project is on track.

**Micro-functionalities**

- % complete = done tasks / all tasks (or by estimate if all tasks estimated) **[Proposal]**.
- **RAG status** auto: Green (on/ahead of ideal burn), Amber (behind < 15%), Red (behind ≥ 15% or milestone
  overdue); manual override with reason.
- Burn-up chart (scope line + done line); scope changes visible.
- Milestone tracker: due, done, slipped days.
- Weekly update (2-line note: done / next / blockers), prompted Friday; history list.
- Time spent (from Focus Timer).
- Stalled detection: no task done in 7 days → Dashboard insight.

**Rules:** ideal = elapsed days / total days × scope; behind % = ideal − done %.

**Fastest flow:** Friday prompt → type update → Save (1 field).

**States:** no target date (no RAG, only %); scope 0.

**Dashboard:** progress bars + RAG. **Reports:** weekly updates digest, milestones hit/slipped.

**Test cases:** TC-WRK-20 RAG thresholds; TC-WRK-21 % by estimate when all estimated; TC-WRK-22 stalled after 7 days.

---

## LRN-1 Courses

**Purpose:** finish the courses you start.

**Micro-functionalities**

- Course: name, platform (Udemy, Coursera, YouTube playlist, other), URL, total modules/lessons or hours,
  price (→ Finance), start, target finish, certificate upload.
- Progress: tick lessons or set %; minutes studied.
- Study plan: "3 lessons/week" → creates recurring tasks; ETA from pace.
- Notes per lesson (Notes, S16).
- Status: wishlist, in progress, paused, done.

**Data:** `Course(name, platform, url, total_units, unit_kind lessons|hours, done_units, target_on, status, price_paise?, certificate_id?)`; `StudyLog(item_type, item_id, date, minutes, units)`.

**Rules:** ETA = remaining units / avg units per week (last 4 weeks).

**Fastest flow:** Home "Course: Next.js — lesson 14" → ✓ lesson. 1 tap. Quick Add `course nextjs 40%`.

**States:** wishlist; stalled (no progress 14 days → nudge).

**Dashboard:** learning minutes/week, courses progress. **Reports:** lessons done, courses finished.

**Test cases:** TC-LRN-01 ETA from pace; TC-LRN-02 completing all units marks done.

---

## LRN-2 Books

**Purpose:** read more; remember what you read.

**Micro-functionalities**

- Book: title, author, pages, format (paper, Kindle, audio — minutes instead of pages), cover (Open Library
  free API lookup by title/ISBN), status (want, reading, done, dropped).
- Log pages (current page or +pages); reading session timer.
- Daily goal pages (default 10 — matches Winter Arc habit "Read 10 Pages", bound).
- ETA finish; yearly goal (e.g. 12 books) with progress.
- Highlights & notes (quotes, page), key takeaways on finish; rating.
- Multiple books in parallel.

**Data:** `Book(title, author, pages, format, isbn?, cover_url?, status, started_on, finished_on, rating?)`;
`ReadingLog(book_id, date, from_page, to_page, minutes)`; `Highlight(book_id, page, text, note)`.

**Rules:** pages today = Σ (to − from) across books; habit "Read 10 Pages": ≥ 10 done, ≥ 3 minimum.

**Fastest flow:** Home "Reading: Atomic Habits p.120" → `+10` → done. 1 tap. Quick Add `read 12 pages atomic`.

**States:** no book (add via search); finished (takeaways prompt); page beyond total (cap + ask).

**Dashboard:** pages/day, books this year vs goal. **Reports:** pages, books finished, top highlights.

**Test cases:** TC-LRN-10 pages across two books sum; TC-LRN-11 habit minimum at 3–9 pages.

---

## LRN-3 Articles

**Purpose:** a read-later queue you actually clear.

**Micro-functionalities**

- Save by pasting a URL (Quick Add / Inbox / share sheet on mobile later) → title, site, reading time
  (word count / 230 wpm) fetched server-side.
- Queue sorted by: newest, shortest first, tag.
- Mark read, archive, highlight notes; tags.
- Weekly "clear the queue" nudge (if > 10 unread); auto-archive unread after 60 days (setting).

**Data:** `Article(url, title, site, minutes, tags[], status unread|read|archived, saved_at, read_at, note)`.

**Fastest flow:** paste URL in Quick Add → saved. 1 step.

**States:** fetch failed (keep URL as title, edit later); duplicate URL (show existing).

**Dashboard/Reports:** articles read, minutes.

**Test cases:** TC-LRN-20 duplicate URL detection (ignoring utm params); TC-LRN-21 reading time.

---

## LRN-4 Videos to Watch

**Purpose:** learning videos (YouTube, talks) in a queue with time estimates.

**Micro-functionalities**

- Save URL → title, channel, duration (YouTube oEmbed / free metadata; manual if not available).
- Queue with total time; "I have 20 min" filter → fits list.
- Mark watched, notes, playlist grouping (a playlist can become a Course).
- Separate from Entertainment watching (this is learning) **[Proposal]**; a toggle moves an item between them.

**Data:** `Video(url, title, channel, duration_min, status, tags[], note)`.

**Fastest flow:** paste URL → saved; tap "Watched".

**Dashboard/Reports:** videos watched, learning minutes.

**Test cases:** TC-LRN-30 "fits in 20 min" filter; TC-LRN-31 YouTube URL routed to Videos not Articles.

---

## WRK-S Suggested additions (Should)

- **Focus timer / Pomodoro:** 25/5 (custom); start from any task or learning item; logs minutes to the
  item and project; daily focus minutes on Home; Do-not-disturb hint.
- **Notes:** quick markdown notes, linkable to projects, books, courses, days (Journal).
- **Weekly review (guided, Sunday):** clear Inbox → review projects (RAG) → pick next week's milestones →
  plan workouts/meals → set budget tweaks → done (see USER_FLOWS F11 part).
- **Calendar view/export:** tasks with times, workout blocks, bills on one calendar (.ics export; Google
  Calendar sync Later).
