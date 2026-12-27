# soog log

An offline study app. You plan your day, track study time, read books, and see how you're doing. It works with no internet and no account. Everything you enter is stored only on your device.

The same app is available as:
- a single web page (`soog-log.html`), which opens in any browser
- an Android app, built from this repository

---

## Features

### Dashboard
- Today's date and total study time for today.
- **Efficient time** shown next to study time (see Efficiency below).
- Daily goal progress as a percentage.
- Tasks completed and tasks remaining for today.
- Current study streak.
- A 7-day bar chart of study time.
- Upcoming planned tasks for today.
- Recent study sessions.
- Today's **cup** (see Cups below).

### Planner
Three views share the same tasks, so switching views never deletes anything:
- **Timeline:** a day view with blocks you can drag to move and drag at the edges to resize. Click an empty area to create a task at that time. Zoom with the + and − buttons or Ctrl + scroll. Overlapping blocks are flagged.
- **Tasks:** a list you can reorder by dragging. Shows estimated total time, completed time, and remaining time.
- **Hybrid:** timed and untimed tasks together in one list.

For each task you can set a title, type (time-specific or duration only), date, start time, estimated minutes, subject, book, topic, priority, color, and notes. You can also mark it complete, duplicate it, move it to another day, log study for it, or delete it.

**Auto-plan day:** creates one reading task for each unfinished book, using that book's planned pages per day, and places the tasks in free time between 9:00 and 21:00. Time-specific tasks you've set are not moved.
**Accept plan:** keeps the planned times as they are.
**Learning:** when you move or resize an auto-planned block, or change its time in the edit form, the planner remembers your choice for that subject. Future plans use your usual start time and how long you actually spend.

### Study Tracker
- **Timer:** start, pause, resume, and stop. The timer keeps running correctly after a page refresh. You can link the timer to a subject, book, topic, and planner task.
- **After each session,** the app asks how efficient the session was (0–100%). If a book is linked, it also asks how many pages you read.
- **Manual sessions:** add a session with date, duration, subject, book, topic, linked task, efficiency, and notes.
- **Totals:** study time for today, this week, this month, and all time, plus a breakdown by subject.
- **History:** searchable and filterable by subject, grouped by day. You can edit or delete any session.

### Library
- Add, edit, and delete books. Each book has a title, author, subject, total pages, pages read, reading status (Not Started, Reading, Completed), planned pages per day, description, and personal notes.
- **+ Pages** button on each book: add pages you've read, and the progress bar moves right away.
- Search by title, author, or description. Filter by subject. Sort by title, author, progress, or status.
- Deleting a book also deletes its chapters and topics. You're warned first.

### Topics & Chapters
- Build a structure: Subject → Book → Chapter → Topic.
- See the study time recorded for each topic.
- Search the structure.
- Deleting a subject, chapter, or topic that is in use shows a warning, and linked sessions keep their time.

### Reports
- **Streak:** current streak, longest streak, total active days, days that met your daily goal, and a grid of the last 365 days. A day counts when at least one valid session was recorded.
- **Daily review:** pick any date to see planned time, actual time, efficient time, today's cup, completed and incomplete tasks, and the sessions. You can write and save a daily reflection.
- **Calendar:** a monthly view with each day's study time. Move between months, and click a day to open its daily review.

### Cups
Each day's cup depends on total study time (not efficient time):

| Study time in a day | Cup |
|---|---|
| more than 1 hour | Bronze cup |
| more than 3 hours | Silver cup |
| more than 6 hours | Golden cup |
| more than 10 hours | Diamond cup |
| more than 13 hours | Golden Soog cup |

The cup for each day is shown on the dashboard and in the daily review.

### Efficiency
Each session can be rated from 0 to 100%. Efficient time is the real time multiplied by that rating. Sessions you don't rate count as 100%. Efficient time is shown on the dashboard and in the daily review. It is not used for the League or for cups.

### League
- A leaderboard with 36 fictional users, plus your own row.
- Switch between **Daily**, **Weekly**, and **Monthly** periods.
- Switch between **Table view** and **Card view**.
- Fictional users are marked "simulated." Their study times are generated, and they are not real people.
- Your row uses your real recorded study time.
- "grand mother soog" always ranks first.

### Settings
- Theme: dark or light.
- Daily and weekly study goals.
- Default planner view.
- Timeline hour height and default task length.
- Whether the sidebar stays collapsed or expanded between visits.
- **Erase data:** deletes everything stored in the app. Export a backup first.

### Backup & Restore
- **Export:** saves all your data (tasks, sessions, books, subjects, chapters, topics, reviews, goals, and settings) as a JSON file with a timestamp. The Android app saves it to `Downloads/StudyFlow`.
- Shows when the last backup was made.
- **Import:** choose a backup file, see a preview of what it contains, then choose:
  - **Merge:** adds records you don't have yet and keeps your existing data.
  - **Replace:** erases current data, then restores from the backup.
- Invalid or incompatible files are rejected with a clear message.

### Everyday use
- **+ button** (bottom right, on every page): add a task, log a session, add a book, or add a topic.
- Keyboard shortcuts: **N** to create a task, **B** to show or hide the sidebar, **Esc** to close a dialog.
- The app opens on the last page you used.
- The app asks the browser to keep its data safe from automatic clean-up. Some browsers refuse, and the Backup page will warn you if so.

---

## Android app

The Android app shows the same app in a full-screen window with its own icon.
- It has **no internet permission**, so it cannot connect to the internet.
- Data is stored on the phone only.
- Backups are saved to `Downloads/StudyFlow`.

### Build the APK on GitHub (no computer software needed)
1. Open the **Actions** tab.
2. Choose **Build APK**, then tap **Run workflow**. (It also runs automatically after each change to the code.)
3. When the run finishes, open it and download **soog-log-apk** from the Artifacts section.
4. Open the file on your phone and install it. Allow installing from this source if Android asks.

### Updating the app
- Export a backup first.
- Install the new APK over the old one. Your data is kept because the package name and signing key stay the same.

### Important
- **Keep the package name `com.studyflow.app`.** Changing it makes Android treat the app as a different app, and your data won't carry over.
- **Uninstalling the app deletes its data.** Export a backup before uninstalling.
- `app/debug.keystore` is a fixed signing key. It's fine for installing on your own phone, but not for publishing to a store.

---

## Repository layout

| Path | What it is |
|---|---|
| `app/src/main/assets/index.html` | The app (web page) |
| `app/src/main/java/com/studyflow/app/MainActivity.java` | Android wrapper: opens the app, handles file picking, saves backups to Downloads |
| `app/src/main/AndroidManifest.xml` | App name and settings (no internet permission) |
| `app/src/main/res/drawable/ic_launcher.xml` | App icon |
| `build.gradle`, `settings.gradle`, `app/build.gradle` | Build configuration |
| `app/debug.keystore` | Fixed signing key |
| `.github/workflows/build-apk.yml` | Build script run by GitHub Actions |

## Known limits
- The planner's learning data is kept on the device, but it is **not yet included in backup files**. Restoring a backup won't restore what the planner has learned.
- League hours for other users are simulated.
- Data lives in the browser or app on that device. Clearing browser data or uninstalling the app deletes it unless you have a backup.
