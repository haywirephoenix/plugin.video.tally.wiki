# Development

Tally is pure Python standard library and Kodi modules. The source is in
[`resources/lib`](https://github.com/haywirephoenix/plugin.video.tally/tree/main/resources/lib); the parts
below have no Kodi imports and are tested without Kodi:

```
python -m unittest discover tests
```

## The database

`resources/lib/store.py`: SQLite in the add-on's profile (`addon_data/plugin.video.tally/tally.db`),
versioned with `PRAGMA user_version`.

| Table | Holds |
| --- | --- |
| `media` | Tracked titles: ids, title, status, added and last activity, a show's next episode and episodes left |
| `plays` | Every play: a `uid`, the movie or episode, `watched_at` |
| `progress` | Resume points, one per movie or episode |
| `shows` | Each show's seasons and air dates from TMDb (a cache, not synced) |
| `imports` | The import log |
| `changes` | The sync log (below) |
| `removed` | When something was removed (below) |
| `peers` | Paired devices: their key, address, and how far their log was pulled |
| `sync` | This device's id |

A show's status, next episode and episodes left are worked out from its plays and its seasons.

**Migrations:** add one by appending SQL to `MIGRATIONS` (and, if it needs Python, a method in
`MIGRATION_HOOKS`); never edit one that has been released. Each runs in one transaction with the version
bump, after `BEGIN IMMEDIATE`, so when several processes open the store at once (widgets after an update)
one migrates and the others wait and find it done.

## How sync works

Every change to what's watched or listed is an **op**, applied and logged in the same transaction:

| Op | Data |
| --- | --- |
| `title` | On the watchlist: kind, tmdb, meta, `added_at` |
| `unlist` | Off the watchlist, `at` |
| `play` | `uid`, the movie or episode, `watched_at`, meta |
| `unplay` | Plays of a movie or episode up to `at` removed |
| `progress` | A resume point: position, duration, `updated_at`, meta |
| `unprogress` | A resume point up to `at` removed |
| `forget` | A title's plays and resume points up to `at`, and the title |

Each logged change has a `uid` and its device's `seq`. Applying one is **idempotent and
order-independent**:

- Plays keep their `uid`; one within a minute of a stored play of the same item is the same watch.
- A resume point is kept only if newer than the stored one and any play of it.
- Removals record their time in `removed`, and an op older than a removal of its item (or title) is
  skipped, so a peer can't bring back what was removed.
- Each store's clock for its own changes moves past the time of every change it receives
  (`Store._now`), so an action taken after seeing another device's change counts as later, whatever the
  clocks say.

The log is seeded with the existing history when the database is upgraded, so a device's first sync gets
everything. Only the latest resume point per item is kept in the log.

`Store.changes(after)` reads the log; `Store.apply_changes(changes)` applies a peer's changes and keeps
them in this device's log under their original `uid`, so they pass on to devices further away. Unknown ops
(from a newer Tally) are kept and passed on but not applied.

### The network

`resources/lib/sync.py` (`sync.Node`), run by the service while Sync is on:

| Endpoint | |
| --- | --- |
| `GET /tally/hello` | The device's id, name and port; whether a pairing code is open |
| `POST /tally/pair` | `{device, name, port, code}` → `{device, name, token, port}` |
| `GET /tally/changes?after=SEQ&limit=500` | `{device, last, changes}` |
| `POST /tally/poke` | "I have news": the receiver pulls from the sender |
| `POST /tally/unpair` | The sender removes itself |

Requests other than `hello` and `pair` carry `X-Tally-Device`, `X-Tally-Port` and
`Authorization: Bearer <token>`; the receiver notes where they came from, so peers' addresses stay current.
Discovery is a UDP broadcast on port 52402 (`{"tally": "discover"}` → `{"tally": "here", device, name, port}`);
a peer unreachable at its last address is looked for that way.

Each node pulls from every peer at start and every 5 minutes, pulls from one at once when it pokes, and
pokes its peers about 3 seconds after its log grows. Changes it pulled grow its log too, which is how they
pass on; changes a node already has don't, which is where it stops.

The plugin's dialogs (`sync_ui.py`) talk to the service through the Home window properties
`tally.sync.request`, `tally.sync.code` and `tally.sync.paired`.

## Releases

Bump the version and news in `addon.xml`; the publish workflow releases it to repository.haywire.
