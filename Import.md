# Importing history

**Settings → Tracking → Import watch history** merges an export from another tracker into Tally:
watchlist, watched movies and episodes, and resume points. Choose **A file** or **A URL**.

Supported exports:

| Tracker | Format | Definition |
| --- | --- | --- |
| Floppy | CSV export | `floppy.json` |

## How it merges

- Statuses only move forward (watchlist → in progress → watched).
- A play within a minute of one Tally has is the same play, and resume points older than Tally's are
  skipped, so importing the same file twice adds nothing.
- Shows or seasons marked completed without episode rows get every aired episode (needs the TMDb key).
- With [[Sync]] on, what an import adds reaches the paired devices like any other change.
- Each run is logged.

## Adding an importer

Each importer is a JSON definition in `resources/importers/`, or in `importers/` in Tally's `addon_data`
folder, which can add one or override a built-in one. It names the file format, the columns that identify
such an export (`detect`) and how each of Tally's fields is read from a row. The field spec syntax is
documented in `resources/lib/importers.py`.

A new file format subclasses `importers.Importer` and registers in `importers.FORMATS`.

The route `?action=import_history[&importer=ID][&url=URL]` starts an import directly.
