# Xgo Recovery Tracker — v1.1.2

A simple, private diary for recovery: log exercises, pain levels, notes and appointments, and see your progress over time.

## What's new in v1.1.2
- 2027-spec polish: glassy cards with soft shadows and rounded corners, tighter header, tabular numbers, larger touch targets (44px), focus-visible outlines, responsive phone + desktop layout, and a small on-screen demo log ("Demo log · simulated entries only", timestamped, capped at 8, with Clear).
- Privacy note added on screen: diary stays on this device only — nothing is sent anywhere, no account, no tracking.
- No price change. Demo only; not medical advice, not a diagnosis tool.

## What's new in v1.1.1
- Fix: saving the log no longer throws an error when browser storage is unavailable (e.g. private mode) — the tracker keeps working in memory.

## What's new in v1.1
- Weekly summary under the days-logged card: last 7 days logged, most common exercise, and average pain.

## What it does
- Log a day: date, exercise / activity, pain 0–10, and a short note
- See how many days you've logged and your average pain score
- Keep an appointments list (physio, doctor, MRI) with date, time and place, sorted soonest first
- Delete single entries, clear the log, and download the log as CSV to show your clinician
- Everything is saved in your browser only (localStorage) — nothing is sent anywhere, no account needed

## What it is NOT
- Not medical advice, not a diagnosis tool, and not a replacement for your physio or doctor.
- It does not track you, share your health notes, or connect to any health service.

## How to use it
Open `index.html` in any modern browser. No install, no server, no internet needed.

## How it differs from existing Xgo products
`medication-reminder` is about medicines; `dementia-care-tracker` and `family-carer-dashboard` are about caring for someone else. This one is for the person's own recovery diary — exercises, pain and appointments in one place.

## Plan
1. Ship as a single-file HTML app (done — `index.html`).
2. Add a simple pain-over-time chart and a weekly summary.
3. Add a printable one-page summary to take to appointments.
4. Optional: a Gumroad listing at the affordable end of the catalogue, once Joel approves the name and price.

## Status
Local draft only. Not published, not on GitHub, not on Gumroad. Awaiting Joel's approval. No real personal appointments or health details are included in this template — the user adds their own.

## Testing

v1.1.2 re-test, 13 Dec 2026: `node --check` pass; jsdom 8/8 pass — page loads, demo log seeded with 2 entries and labelled "Demo log · simulated entries only", core actions work and are logged, Clear log works.
