# Habit Haven v0.2

Personal-first habit tracker prototype.

## What changed from v0.1

- Groups are now first-class navigation.
- Sleep / Study / Workout / Mind / Life each have a dedicated dashboard.
- Measurable habits now store actual values (minutes/counts), not just yes/no completion.
- Historical records use a date-based `logs` model.
- Existing v0.1 data is migrated automatically when possible.
- Progress includes Week / Month / Year / All Time.
- Added a 365-day consistency heatmap.
- Added group-specific progress.
- Added JSON export/import.
- Added a service worker for offline caching when served from a proper web server.
- Custom themes have no preset animation; ready-made themes have visual personality.

## Run locally

Opening `index.html` directly works for the core tracker, but the service worker requires a secure/localhost context.

With VS Code Live Server, for example, serve this folder and open the local address.

## Data

Data is stored in `localStorage` under `habit-haven-v2`.

The structure keeps:
- habits and their schedules
- daily logs
- actual values
- profile
- theme settings

Export a JSON backup from Profile before experimenting with major changes.

## Suggested next versions

- Proper per-group habit management (edit/delete from the group page)
- Better calendar navigation
- Sleep-specific data such as bedtime/wake time
- Optional reminders
- More theme animations
- Better mobile navigation
- Optional cloud sync later, only if actually needed
