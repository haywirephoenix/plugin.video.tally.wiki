# Settings

Open them from Tally's context menu, or Add-ons → Video add-ons → Tally → Configure.

## Playback

| Setting | What it does |
| --- | --- |
| Play items with | None, Plugin path, or Custom URL (see [[Getting started|Getting-started]]). |
| Movie path / Episode path | A plugin path from any video add-on or a TMDb Helper player file, with placeholders. |
| Browse for movie / episode path… | Lists installed player files and add-ons to pick a path from. |
| Movie / Episode path starts the video itself | For paths that play on their own instead of returning a video to Kodi (player files with `is_resolvable` false): Tally runs them with `RunPlugin`. Set when you pick a path. |
| Movie / Episode URL template | The Custom URL templates. |
| When a TV show is selected | Open its seasons, or play the next episode. |
| Resume from saved positions | Off, Ask, or Always. |

## Tracking

| Setting | What it does |
| --- | --- |
| Track videos played outside Tally | Also track movies and episodes started from a skin, the library or another add-on. |
| Count as watched after | How far through counts as watched (default 80%). Playing to the very end always counts. |
| Save resume positions | Saves where you stopped, for Continue Watching. |
| While playing, save the position every | Seconds between saves while playing. |
| Test import | Try an export without changing anything: a report of what it would add. |
| Import watch history | Merge a Floppy or Trakt export: see [[Importing history|Import]]. |
| Import URL | The last URL imported from, offered again. |
| Export watch history | Save Tally's history for another tracker: see [Exporting](Import#exporting). |

## Lists

| Setting | What it does |
| --- | --- |
| Items per page | How many items a list shows at once. |
| Show a Next page item | Adds a Next page item at the end of a list. |
| Next Up order | Most recently watched, latest aired, or title. |
| Hide movies not out to watch yet | TMDb's movie lists leave out movies with no digital, disc or TV release that have been in cinemas less than 120 days. Search still finds them. |

## Images

Poster, fanart, clear logo and episode thumbnail sizes fetched from TMDb. Smaller images make rows appear
sooner, above all on slow TVs: 342 px posters and 1280 px backgrounds suit a 1080p screen.

## Sync

See [[Sync]].

| Setting | What it does |
| --- | --- |
| Sync with other devices | Off by default. While on, this device syncs with the ones it is paired with. |
| This device's name | What the other devices call this one. Empty: Kodi's device name (Settings → Services → General). |
| Pair a device | Show a code here, or enter the code another device shows. |
| Paired devices | The devices this one syncs with and when they last synced; sync one now or remove it. |
| Sync now | Get every paired device's changes now. |
| Port | (Expert level) The port other devices reach this one on: 52401 by default. Devices find each other on 52402. |

## TMDb

| Setting | What it does |
| --- | --- |
| Get a free TMDb API key | Opens [themoviedb.org's API settings](https://www.themoviedb.org/settings/api) in a browser; without one, shows the address to open on another device. |
| TMDb API key | Needed for artwork, details, search, trending and popular lists, genres and seasons. A free key from themoviedb.org (Settings → API). |
| Language | TMDb language code, e.g. `en-GB` or `en-US`. |

## Advanced

| Setting | What it does |
| --- | --- |
| Debug logging | Tally's debug messages in Kodi's log, with timings of each list. |
| Clear cache | Clears cached TMDb data (not your watch history). |
| Show widget paths | Lists every list's path, to add as a widget. |
