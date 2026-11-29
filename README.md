# Lean Bulk Log

A phone-first food logger (installable web app) built from `Daily_Calorie_Tracker.xlsx`.
No build step, no dependencies: plain HTML/CSS/JS. All data stays in the browser on your phone.

## Run it on your computer

```bash
cd lean-bulk-log
python -m http.server 8765
```

Open http://localhost:8765. The first launch imports `seed.json` (121 foods, 77 logged days, your targets).

## Put it on your phone

Android Chrome only offers "Install app" (and offline mode) over **HTTPS**. Any static host works
(Cloudflare Pages, Netlify, GitHub Pages): upload this folder as-is. Open the URL in Chrome,
menu → **Install app**.

## Files

| File | What it does |
| --- | --- |
| `index.html`, `styles.css`, `app.js` | The app |
| `sw.js` | Offline cache (service worker) |
| `manifest.webmanifest`, `icons/` | Home-screen install |
| `seed.json` | One-time import from the Excel file |

## Data and backup

Everything lives in the browser's `localStorage`. Clearing site data or losing the phone erases it,
so use **Settings → Backup (JSON)** regularly (the app nags after 7 days). **Restore…** loads a
backup; **Export log for Excel (CSV)** gives you a spreadsheet.

## Re-importing from Excel

`seed.json` was produced from the workbook. Case-insensitive name matching; four one-off
"exception" rows that were not in the food database were skipped. Dates for the weekly tabs came
from the tab names (the week labels inside several tabs were stale copies).

## Not built yet (version 2)

- Type/voice logging ("3 eggs, 250g brown rice")
- AI macro estimates for unknown foods (needs a small proxy that holds the API key)
- Training-day / rest-day targets

## Video library (big transcript collections)

For a collection too large for the small knowledge base (hundreds of thousands of words), build a library file on the PC and load it on the phone:

1. Put the `.vtt` caption files in one folder and convert them with the builder script (cleans the rolling auto-captions, splits them into ~1,000-character passages with start times, writes `private/coach-library.json`).
2. Copy that file to the phone (Drive, email, USB) and load it in **Settings → Video library → Load library file…**. It is stored in the phone's IndexedDB and is **not** part of backups. Never commit it: keep it in `private/`.
3. For every coach question the phone ranks all passages (BM25 keyword search with gym synonyms), sends the best ~30,000 characters through your proxy, and the coach answers from them. Each answer shows a badge (From your video library / Partly / Not from your library) and links to the videos it used.
4. **Strict** mode (default): method advice must come from the passages, otherwise the coach says the library doesn't cover it. **Add general knowledge** mode lets it fill gaps and labels them.
5. **Try a search** shows exactly which passages the coach would read for a question.

## Cut plan (targets by day type, fixed weekly sessions, weigh-ins)

A private **program file** (`private/cut-plan.json`, built from the workout workbook by a small script; never commit or publish it) holds the numbers: lifting-day and off-day targets, which weekdays are lifting days, the sessions with rep ranges, start weights, the plan's rule text and the starting weight. Load it in **Settings → Program**; Undo is available. The public code contains none of those numbers.

- Targets follow the calendar (`targetsOn(date)`); the sugar limit is the one in Settings.
- A routine with `fixed: true` uses weekdays instead of a rotation. Each exercise can have `range: [lo, hi]`, `jump` (lb added when every set reaches the top) and `restSec`.
- **Morning weight** card on Today, and **Weekly check-ins** (Monday to Sunday averages vs the plan's pace; the sheet's ±150 kcal rule is offered as a button with undo).
- The coach receives the plan rules as `program`, which the worker ranks above principles, documents and the video library.

**Meal photos**: the camera button (Foods tab and the add-food sheet) asks whether it is a nutrition label or a meal. A meal photo goes to the proxy's `/dish` route, where Claude lists the visible components, estimates portions and returns calories, macros, a realistic range and its assumptions. You check and edit the numbers, it is saved to the food database as "name (est.)" in Prepared Meals, and the quantity dialog opens so you can log all or part of it. An optional note ("Boston Pizza, large, ate half") travels with the photo.

**12-week schedule (Alex Leonidas plan)**: an exercise in the program file can carry `sched` (weeks × sets × `[weight, reps]`, copied from the sheet's 12-Week Plan tab), `wave` + `setRanges` (squat, deadlift and bench: top set 4–6 plus a back-down set 5–8) and `jump` (the weight step). Each logged exercise stores its plan week (`wk`) and targets (`tgt`): hit every set and the next session uses the next week, miss and it repeats, whatever the calendar says. Past week 12 the same rules extend the table (waves +5 lb a week, double progression +1 rep then the step). After a workout, a set below the bottom of its range, or the same week missed twice, offers a 5% or 10% deload for that lift only (`ex.off`, kept across program reloads). The calorie rule for lost strength judges these lifts by hitting the targets, not by estimated max, so a wave's planned drop-back is never counted as lost strength. `build_plan.py` reads the tab and asserts week 1 matches the Program tab's start weights.

**Strength vs targets** (Train tab): the program file's `plan.strength` lists each main lift's baseline estimated 1-rep max, the Strength Level target and the five tier thresholds from the sheet's Targets tab. The app shows the best estimated max of any plan week (Epley, as on the Progress tab), the gap to the target and the level now. The coach receives the same list as `plan.strength_vs_targets`.
