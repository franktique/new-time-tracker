# PRD: Habit & Task Tracker

## Problem Statement

Tracking daily habits and recurring tasks requires logging activity across many days in a single view. Existing tools either lack granular metric types (simple checkboxes only) or lack the calendar-grid layout needed to see an entire month at a glance. The user needs a personal productivity app where every habit and task can be logged daily with the appropriate metric — a simple completion tick, a recurring check-in, a measured quantity, or tracked elapsed time — all visible in one monthly grid.

## Solution

A React web app with a monthly calendar grid as its primary view. Tasks are organized into user-defined categories shown as tabs. Each column in the grid is a day of the month; each row is a task. Cells are filled by interacting directly with the grid. The user can navigate between months and always lands on the current month by default, with today's column highlighted. A persistent timer indicator in the app header handles active time-tracking sessions across navigation and browser restarts.

## User Stories

1. As a user, I want to sign in with my Google account, so that my data is saved and accessible from any device.
2. As a user, I want to be automatically redirected to the current month on first load, so that I can start logging without extra navigation.
3. As a user, I want today's column to be visually highlighted in the grid, so that I can instantly find the current day.
4. As a user, I want to navigate to the previous or next month using arrow buttons, so that I can review or backfill historical data.
5. As a user, I want to create a category with a name, so that I can group related tasks together.
6. As a user, I want each category to appear as a tab above the grid, so that I can switch between groups without leaving the main view.
7. As a user, I want a "All" tab that shows every task regardless of category, so that I can see my full workload at once.
8. As a user, I want to reorder tasks within a category by dragging and dropping, so that I can prioritize what I see first.
9. As a user, I want to create a task of type **Todo**, so that I can track one-off completions.
10. As a user, I want to mark a Todo task as completed for a specific day by clicking its grid cell, so that it reflects the day I finished it.
11. As a user, I want to click a completed Todo cell again to unmark it, so that I can correct mistakes.
12. As a user, I want a completed Todo task to show its custom color in the grid cell, so that I can visually distinguish it.
13. As a user, I want to create a task of type **Recurring Todo**, so that I can track habits I perform on multiple days without the task ever auto-closing.
14. As a user, I want to mark a Recurring Todo on any individual day by clicking its grid cell, so that each daily check-in is recorded independently.
15. As a user, I want an archive button next to a Recurring Todo in the task list, so that I can close it permanently when the habit ends.
16. As a user, I want to create a task of type **Measure** with a unit (seconds, minutes, hours, or a custom quantity label), so that I can log numeric values per day.
17. As a user, I want to define a goal value and date range for a Measure task, so that the grid can show whether I met my target.
18. As a user, I want to add multiple goals with different date ranges to a Measure task, so that my target can change month to month.
19. As a user, I want clicking an empty Measure cell to open an inline popover with a number input, so that I can log a value with minimal friction.
20. As a user, I want the logged value and unit to be displayed inside the filled Measure cell, so that I can read the data directly from the grid.
21. As a user, I want clicking a filled Measure cell to reopen the popover pre-filled with the existing value, so that I can edit it in place.
22. As a user, I want to create a task of type **Time Tracker**, so that I can record elapsed time spent on an activity each day.
23. As a user, I want a play button to appear when I hover over an empty Time Tracker cell, so that I can start recording with a single click.
24. As a user, I want the timer to start recording when I click play, so that elapsed time is captured from that moment.
25. As a user, I want only one timer to be active at a time — starting a new one automatically stops the previous one, so that my data stays consistent.
26. As a user, I want a persistent timer indicator in the app header showing the task name and elapsed time, so that I know a timer is running regardless of which tab or month I'm viewing.
27. As a user, I want a stop button in the header indicator to stop the active timer, so that I can end a session from anywhere in the app.
28. As a user, I want a stop button to appear when I hover over a Time Tracker cell that has an active timer, so that I can stop it directly from the grid.
29. As a user, I want multiple time intervals to be saved for the same task on the same day, so that I can pause and resume across a workday.
30. As a user, I want an active timer to survive page navigation and browser restarts, so that accidentally closing the tab does not lose my session.
31. As a user, I want clicking a filled Time Tracker cell to open a panel listing all intervals for that day, so that I can review or delete individual intervals.
32. As a user, I want the accumulated time for a day shown inside the filled Time Tracker cell, so that I can see totals at a glance.
33. As a user, I want a "Totals" row at the top of the grid that sums Time Tracker time per day across all visible tasks, so that I can see my total logged hours for each day.
34. As a user, I want each task to have a custom color chosen at creation time, so that I can identify tasks visually without reading labels.
35. As a user, I want to open a modal to create a new task within the current category, so that all task fields (name, type, unit, goal, color) are easy to fill in one place.
36. As a user, I want to edit an existing task's name, color, or goal settings from the same modal, so that I can update it without recreating it.
37. As a user, I want to delete a task and all its records, so that I can clean up tasks I no longer need.
38. As a user, I want a "Hide completed" toggle that removes fully-completed tasks from the grid view, so that I can focus on what still needs logging.
39. As a user, I want to export all my data as a JSON file, so that I have a local backup independent of Supabase.
40. As a user, I want to import a previously exported JSON file to restore my data, so that I can migrate between accounts or recover from data loss.
41. As a user, I want to switch between light and dark mode, so that the app is comfortable in different lighting conditions.
42. As a user, I want weekends (Saturday and Sunday) to be visually distinct in the grid header, so that I can orient myself within the week.

## Implementation Decisions

### Modules

**1. Auth Module**
Wraps Supabase Auth with Google OAuth. Exposes a `useAuth` hook returning the current user and sign-in/sign-out actions. All data queries are scoped to `auth.uid()` via Supabase Row Level Security — no user ID is passed manually in query code.

**2. Category Store**
Manages CRUD for categories. Categories are global (not month-scoped). Interface: `useCategories()` → `{ categories, createCategory, updateCategory, deleteCategory }`.

**3. Task Store**
Manages CRUD for tasks and their goal configurations. A task belongs to exactly one category and has a `type` field (`todo | recurring_todo | measure | time_tracker`), a `color` (hex string), and a `sort_order` integer for manual ordering. Interface: `useTasks(categoryId?)` → `{ tasks, createTask, updateTask, deleteTask, reorderTasks }`.

**4. Goal Store**
Manages the list of goals attached to a Measure task. Each goal has `task_id`, `target_value`, `unit`, `start_date`, `end_date` (nullable). Interface: `useTaskGoals(taskId)` → `{ goals, addGoal, updateGoal, deleteGoal }`. The active goal for a given date is resolved client-side by finding the goal whose range contains that date.

**5. Daily Record Store**
Manages per-day entries. A record is keyed on `(task_id, date)`. For Measure tasks the record stores a `value`. For Todo/Recurring Todo it stores `completed: boolean`. For Time Tracker the record is a container — actual data lives in the interval store. Interface: `useDailyRecords(taskIds, month, year)` → `{ records, markComplete, unmarkComplete, setMeasureValue }`.

**6. Time Interval Store**
Manages time intervals for Time Tracker tasks. Each interval has `task_id`, `date`, `start_time`, `end_time` (nullable for open/active interval). Interface: `useTimeIntervals(taskId?, date?)` → `{ intervals, startTimer, stopTimer, deleteInterval }`. An open interval (null `end_time`) is the active timer. On app load, the store checks for any open interval belonging to the current user and restores the active timer state.

**7. Active Timer Context**
A React context that holds the single currently active timer: `{ activeTaskId, startedAt, elapsedSeconds }`. Updated by the Time Interval Store. Consumed by the Header component to render the persistent timer indicator.

**8. Grid Component**
Renders the monthly calendar grid. Accepts a list of tasks and a `(taskId, date)` record map. Columns are days 1–N of the selected month. The column for today is highlighted. Weekends are visually distinct. Each cell delegates to a `<Cell>` component typed to the task's metric type. The grid scrolls horizontally; the task-name column is sticky.

**9. Cell Components (per type)**
- `<TodoCell>` — click toggles completed state, fills with task color when done.
- `<RecurringTodoCell>` — same as TodoCell, but task is never auto-closed.
- `<MeasureCell>` — click opens `<MeasurePopover>` with number input; filled cell shows `value + unit`; highlights if value meets active goal.
- `<TimeTrackerCell>` — hover reveals play/stop button; filled cell shows formatted duration; click opens `<IntervalPanel>`.

**10. Month Navigator**
Controls selected month/year state. Defaults to current month. Exposes prev/next actions. Shared via context so Grid, Totals row, and header all read the same month.

**11. Export / Import Service**
Pure functions (no React) that serialize the full user dataset to JSON and deserialize it back. Import validates the shape before writing to Supabase. No external dependencies.

### Database Schema (Supabase / PostgreSQL)

```
users           — managed by Supabase Auth (auth.users)

categories
  id            uuid PK
  user_id       uuid FK auth.users
  name          text
  created_at    timestamptz

tasks
  id            uuid PK
  user_id       uuid FK auth.users
  category_id   uuid FK categories
  name          text
  type          text  CHECK (type IN ('todo','recurring_todo','measure','time_tracker'))
  color         text  (hex string)
  sort_order    integer
  archived_at   timestamptz nullable  -- set when recurring_todo is archived
  created_at    timestamptz

task_goals
  id            uuid PK
  task_id       uuid FK tasks
  target_value  numeric
  unit          text
  start_date    date
  end_date      date nullable

daily_records
  id            uuid PK
  task_id       uuid FK tasks
  user_id       uuid FK auth.users
  date          date
  completed     boolean nullable
  value         numeric nullable
  UNIQUE (task_id, date)

time_intervals
  id            uuid PK
  task_id       uuid FK tasks
  user_id       uuid FK auth.users
  date          date
  start_time    timestamptz
  end_time      timestamptz nullable   -- null = timer currently active
```

Row Level Security is enabled on all tables; all policies restrict to `auth.uid() = user_id`.

### Key Interaction Contracts

- **Active timer detection on load**: query `time_intervals WHERE end_time IS NULL AND user_id = auth.uid()` on app mount. If a row exists, populate Active Timer Context from it.
- **Starting a timer**: first stop any open interval (set `end_time = now()`), then insert a new row with `end_time = null`.
- **Totals row**: computed client-side by summing `(end_time - start_time)` across all Time Tracker intervals for each day in the visible month.
- **Goal resolution**: for a Measure task on a given date, find the `task_goals` row where `start_date <= date AND (end_date IS NULL OR end_date >= date)`. If multiple match (shouldn't happen in valid data), prefer the most recently created.
- **Drag-and-drop order**: on drop, recompute `sort_order` integers for affected tasks and batch-update via Supabase.

## Testing Decisions

Good tests verify observable behavior from the outside — what a user or caller sees — not internal implementation details. Tests should not assert on intermediate state, private functions, or the specific Supabase queries fired.

### Modules to test

| Module | What to test |
|---|---|
| Goal Store | `getActiveGoal(goals, date)` — pure function, test date boundary cases (goal starts today, ends today, overlapping ranges, no goal) |
| Daily Record Store | `markComplete` / `unmarkComplete` idempotency; `setMeasureValue` rejects non-numeric input |
| Time Interval Store | `startTimer` closes any existing open interval before opening a new one; `stopTimer` sets `end_time` on the correct row; elapsed time calculation |
| Active Timer Context | restores active timer from an open interval on mount; clears context when timer stopped |
| Export / Import Service | round-trip: export then import produces identical data; import rejects malformed JSON; import rejects data belonging to a different user shape |
| Grid Component | renders correct number of columns for a 28/29/30/31-day month; today's column has the highlight class; weekend columns have the weekend class |
| MeasureCell | shows popover on click; submits value on confirm; shows existing value when record exists |
| TimeTrackerCell | shows play on hover when no active timer; shows stop on hover when timer is active for this task; shows accumulated duration when intervals exist |

### Prior art
No existing tests in the codebase — this is a greenfield project. Use Vitest (ships with Vite) for unit tests and React Testing Library for component tests. For Supabase interactions, use the `supabase-js` mock utilities rather than hitting the real DB in unit tests.

## Out of Scope

- Push notifications or email reminders
- Multiple simultaneous active timers
- Hierarchical task structure (tasks have no parent/child relationship)
- Mobile-specific layout (app is desktop-first; horizontal scroll handles narrower viewports)
- Sharing tasks or categories with other users
- Recurring task schedules (tasks do not auto-create records on a schedule)
- Native mobile app

## Further Notes

- The app should default to the current month and scroll the grid so today's column is visible on load.
- The task-name column must remain sticky (fixed) during horizontal scroll so users always know which row they are on.
- Dark/light mode preference should be persisted to `localStorage` so it survives a page reload without a flash.
- The JSON export format should include a schema version field so future import logic can handle migrations gracefully.
- Supabase free tier limits are sufficient for personal use; no pagination is needed in v1 (a user is unlikely to have more than a few hundred records per month).
