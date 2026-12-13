# Xgo Recovery Tracker — v100.0

A simple, private diary for recovery: log exercises, pain levels, notes and appointments, and see your progress over time.

## What's new in v100.0 — grouped by milestone

This is a single jump from v1.1.3 to v100.0. The version number is a milestone marker, not 99 separate releases — every group below is a real, working change in `index.html`, tested in this release.

### Milestone A — Diary depth (v2–v10)
- Edit a log entry: load it back into the form, change it, save or cancel — no more delete-and-retype.
- Duplicate warning: saving the same date + exercise shows an inline hint (still allowed — some days genuinely repeat).
- Notes capped at 500 characters and exercise at 120, with a clear error if date or exercise is missing.
- Pain slider now shows a plain-language label as well as the number: 0 None, 1–3 Mild, 4–6 Moderate, 7–8 High, 9–10 Severe, with a matching colour dot in the log table.

### Milestone B — Seeing the trend (v11–v25)
- Stats strip under the days-logged card: current streak (consecutive days), lowest and highest pain, entries logged this month, appointments listed, and last logged date.
- Trend line: average pain over the last 7 days vs the previous 7 days (up / down / about the same) — labelled as a diary trend only, not medical advice.
- Search the log (exercise or notes) and sort by newest, oldest, highest pain or lowest pain, with a "Showing X of Y entries" line.

### Milestone C — Pain-over-time chart (v26–v40)
- Canvas line chart of pain scores for the last 30 days, drawn on this device only from diary entries — no library, no network.
- Accessible text fallback under the chart listing the same recent entries, so the trend is readable even where canvas is unavailable.

### Milestone D — Taking it to your clinician (v41–v55)
- Print summary button: a print stylesheet hides the forms, buttons and demo log and prints a one-page summary (stats, weekly summary, trend, recent entries, appointments) with the not-medical-advice wording.
- Appointments CSV export, alongside the existing log CSV export.

### Milestone E — Data safety (v56–v70)
- Undo delete: deleting a log entry or an appointment shows an Undo bar to restore it.
- JSON backup export (log + appointments, stamped v100.0) and JSON restore that merges and skips exact duplicates instead of wiping the diary.
- Storage migrated to `xgo_recovery_v100` / `xgo_recovery_appts_v100`; old v1 entries are read once and moved over automatically, so nothing is lost in the upgrade.
- Exports no longer crash where `URL.createObjectURL` is unavailable — the file content is still produced and recorded for download.

### Milestone F — Gentle reminder, accessibility, phone layout (v71–v85)
- "Log today?" card (from the original plan): shows only if nothing is logged today, dismissible for today only. Browser-only, no server, no notifications.
- Tables now sit in horizontal-scroll wrappers so nothing overflows at 375px; stats reflow to two columns at 375px, buttons go full-width; canvas is 100% wide; desktop keeps the 720px centred column.
- Table headers use `scope="col"`, stats use `aria-live`, the chart has a text alternative, and the confirm dialog is guarded so Clear log still works where `confirm()` is unavailable.

### Milestone G — Polish and performance (v86–v100)
- Single-pass render kept from v1.1.3 (cached DOM refs, one table write per table, storage written only on change), plus the chart redrawn only as part of render.
- `scrollIntoView` calls guarded so edit / "Log today" never throw in environments without it.
- Version bumped to v100.0 everywhere (page title and footer). No features removed, no prices changed.

## Earlier versions (for reference)
- **v1.1.3 — Peak Performance upgrade:** faster rendering (single pass over the log, cached DOM refs, one table write per table); storage writes moved out of render(); pain slider only updates its own label; demo log built with textContent; `touch-action: manipulation`, `content-visibility: auto` on below-fold cards.
- **v1.1.2:** 2027-spec polish — glassy cards, tabular numbers, 44px touch targets, focus-visible outlines, responsive phone + desktop layout, on-screen demo log (timestamped, capped at 8, with Clear); privacy note added.
- **v1.1.1:** saving no longer throws when browser storage is unavailable (e.g. private mode) — tracker keeps working in memory.
- **v1.1:** weekly summary — last 7 days logged, most common exercise, average pain.

## What it does
- Log a day: date, exercise / activity, pain 0–10, and a short note; edit or delete entries, search and sort the log
- See days logged, average pain, a 7-day summary, a streak, lowest/highest pain, a 7-day trend, and a pain-over-time chart (last 30 days)
- Keep an appointments list (physio, doctor, MRI) with date, time and place, sorted soonest first
- Delete single entries (with Undo), clear the log, download the log or appointments as CSV, back up / restore as JSON, and print a one-page summary to show your clinician
- Everything is saved in your browser only (localStorage) — nothing is sent anywhere, no account needed

## What it is NOT
- Not medical advice, not a diagnosis tool, and not a replacement for your physio or doctor.
- It does not track you, share your health notes, or connect to any health service.
- It does not book, sync or remind you about real appointments — the appointments list is a manual list only, and the "Log today?" card is a browser-only nudge, not a notification.

## How to use it
Open `index.html` in any modern browser. No install, no server, no internet needed.

## How it differs from existing Xgo products
`medication-reminder` is about medicines; `dementia-care-tracker` and `family-carer-dashboard` are about caring for someone else. This one is for the person's own recovery diary — exercises, pain and appointments in one place. It is kept separate and single-purpose: no merging with other apps.

## Plan
1. Ship as a single-file HTML app (done — `index.html`).
2. Add a simple pain-over-time chart and a weekly summary (done — chart in v100.0, weekly summary in v1.1).
3. Add a printable one-page summary to take to appointments (done — v100.0).
4. Optional: a Gumroad listing at the affordable end of the catalogue, once Joel approves the name and price (not done — do not publish without Joel).

## Status
Local draft only. Not published, not on GitHub, not on Gumroad, not on Google Drive. Awaiting Joel's approval. No real personal appointments or health details are included in this template — the user adds their own.

## Testing

v100.0 re-test, 13 Dec 2026: `node --check` pass (script extracted to `/tmp/recovery.js`); jsdom 39/39 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", version v100.0 in title and footer with no v1.1.3 strings left, log add / edit / search / sort / delete / undo, pain slider with Mild/Moderate labels, chart text fallback, streak and trend stats, appointment add, log CSV + appointments CSV + JSON backup exports, print summary, Clear log, and v1 → v100 localStorage migration (old entry loads). Phone alignment checked by CSS: 375px media query, table scroll wrappers, 100%-wide canvas, two-column stats at 375px — no layout engine was run, so a real-phone visual check is still worthwhile before any listing.

v1.1.3 re-test, 13 Dec 2026: `node --check` pass; jsdom 9/9 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", log/appointment add, delete, pain slider and weekly summary work and are logged, Clear log works.

v1.1.2 re-test, 13 Dec 2026: `node --check` pass; jsdom 8/8 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", core actions work and are logged, Clear log works.

---
© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
