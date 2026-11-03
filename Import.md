# Importing history

**Settings → Tracking → Import watch history** merges an export from another tracker into Tally:
watchlist, watched movies and episodes, and resume points. Choose **A file** or **A URL**. Tally
recognises which app an export is from, and asks when it can't tell.

## Try it first

**Settings → Tracking → Test import** goes through the same steps without changing anything. The export is
imported into a copy of Tally's data, and a report lists what importing it would add:

- the titles it would add or move on (e.g. *Breaking Bad: in progress (now watchlist)*),
- the plays, by movie and episode,
- the resume points,
- the entries it couldn't match on TMDb, which an import would leave out.

Importing afterwards adds exactly what the report lists, unless something changes in between.

Supported exports:

| Tracker | Format | Definition |
| --- | --- | --- |
| Floppy | CSV export | `floppy.json` |
| Trakt | JSON, or a zip of JSON files | `trakt.json` |

## Trakt

Tally reads Trakt's data in the shape Trakt's API gives it, which is what Trakt export tools save
(for example [traktexport](https://github.com/seanbreckenridge/traktexport)). It takes:

- a single file of one section (your history, say),
- one JSON file holding several sections, or
- a zip of section files.

| Trakt section | Imported as |
| --- | --- |
| History (`/sync/history`) | A play of each movie and episode, at the time you watched it |
| Watched movies and shows (`/sync/watched`) | A play of each movie and episode, at its last watch |
| Watchlist (`/sync/watchlist`) | Movies and shows on Tally's watchlist; a listed season puts its show there |
| Playback (`/sync/playback`) | Resume points |
| Ratings, collection, lists | Not imported |

- A watch in both your history and your watched list counts once.
- Episodes on Trakt's watchlist are skipped, because Tally's watchlist holds movies and shows.
- Trakt saves a resume point as a percentage. Tally can only use it when the export includes the
  movie's or episode's runtime (exports made with Trakt's "extended" details).
- Titles without a TMDb id are matched on TMDb by their IMDb or TVDB id or their title, which needs
  the TMDb key.

## How it merges

- Statuses only move forward (watchlist → in progress → watched).
- A play within a minute of one Tally has is the same play, and resume points older than Tally's are
  skipped, so importing the same file twice adds nothing.
- Shows or seasons marked completed without episode rows get every aired episode (needs the TMDb key).
- With [[Sync]] on, what an import adds reaches the paired devices like any other change.
- Each run is logged.

## Exporting

Settings → Tracking → Export watch history saves Tally's history in another tracker's import format,
in a folder you choose.

| Tracker | File | Holds |
| --- | --- | --- |
| Trakt | `tally-trakt.csv` | Every play of a movie or episode, and the watchlist's movies and shows |

Import it on trakt.tv under Settings → Your data. It is Trakt's CSV format, one flat list:

```
tmdb_id,type,watched_at,watchlisted_at
603,movie,2024-10-25T20:00:00Z,
62085,episode,2024-01-31T21:00:00Z,
95396,show,,2024-03-02T18:12:40Z
```

- Every row is by TMDb id. Trakt has no season or episode columns, so an episode's row carries the
  episode's own TMDb id, looked up from TMDb's season data. This needs the TMDb key; the first export
  makes one request a season, and later ones use the cache.
- An episode TMDb has no id for is left out, and listed when the export finishes.
- Resume points, and Tally's in-progress and watched statuses, aren't exported: Trakt works them out
  from the plays.

## Adding an importer

Each importer is a JSON definition in `resources/importers/`, or in `importers/` in Tally's `addon_data`
folder, which can add one or override a built-in one. It names:

- the file format (`"format": "csv"` or `"json"`), and the file `extensions` offered when browsing;
- how to recognise such an export: `detect`, columns it has all of, and `detect_any`, columns it has at least
  one of;
- how each of Tally's fields is read from a row (`fields`).

**CSV:** a header row, then a row per entry. A repeated column name is read as `name#2`, `name#3`, ...

**JSON:** an array of objects, or an object whose arrays of objects (at any depth) are each read. Each object
is a row whose columns are its keys, nested objects' joined with dots (`movie.ids.tmdb`). `expand` names
arrays whose items each make a row of their own, keeping their parents' columns: Trakt's watched shows
expand `seasons` and `seasons.episodes`, giving columns like `seasons.episodes.number`. `skip` names sections
that aren't read: a zip's file, a JSON file or an object key whose name contains one of its words. Trakt's skips
`favorites`, which look just like its watchlist.

### Fields

`kind` (`movie`, `tv`, `season` or `episode`; other rows are skipped), `tmdb`, `imdb`, `tvdb`, `title`, `year`,
`poster`, `season`, `episode`, `status` (`planning`, `in_progress`, `paused`, `completed`, `dropped`),
`position` and `duration` (seconds), `progress` (percent watched, for a position worked out from the duration),
and `watched_at`, `added_at`, `updated_at` (times).

Episode and season rows are identified by their show's ids. Their `title`, `year` and `poster` are taken as the
episode's own and left out, unless the definition sets `"show_details": true`, as Trakt's does, because they're
the show's there. `statuses` maps statuses Tally has no state for onto one it has (or `null`).

### Field specs

A field spec is a column name, an object, or a list of either; the first that gives a value wins.

| Spec | Gives |
| --- | --- |
| `"title"` | the column's text |
| `{"column": "x", "convert": "int"}` | converted: `int`, `float`, `minutes` (to seconds), `year`, `time`, `json` |
| `{"columns": ["a", "b"], "convert": "time"}` | the first of several columns that has a value |
| `{"column": "x", "convert": "json", "key": "tmdb_id"}` | a key of a JSON object column |
| `{"column": "x", "map": {"a": "b"}}` | looked up (lower-cased); unmapped gives nothing |
| `{"column": "x", "when": {"source": "tmdb"}}` | only on rows where those columns have those values |
| `{"column": "x", "present": ["a", "b"]}` | only on rows where one of those columns has a value |
| `{"column": "x", "value": "movie"}` | this value, wherever the column has one |

`time` reads ISO dates and times (UTC unless they say otherwise) and epoch seconds or milliseconds.
[`floppy.json`](https://github.com/haywirephoenix/plugin.video.tally/blob/main/resources/importers/floppy.json)
and [`trakt.json`](https://github.com/haywirephoenix/plugin.video.tally/blob/main/resources/importers/trakt.json)
are worked examples.

A file format beyond CSV and JSON subclasses `importers.Importer` and registers in `importers.FORMATS`.

The route `?action=import_history[&importer=ID][&url=URL]` starts an import directly.
