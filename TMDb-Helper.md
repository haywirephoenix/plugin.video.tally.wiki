# TMDb Helper

[TMDb Helper](https://github.com/jurialmunkey/plugin.video.themoviedb.helper) 6.19.0 and later can use Tally
for its watched status, resume points, Next Up and watchlist, both ways, through
[TMDbHelper Sync - Tally](https://github.com/haywirephoenix/script.module.tmdbhelper.sync.tally).

## Install

1. Install **TMDbHelper Sync - Tally (Installer)** from repository.haywire. Kodi brings the provider
   module, Tally and TMDb Helper with it.
2. In TMDb Helper's settings, choose **Tally** for history and progress, the watchlist and, if you want,
   scrobbling. TMDb Helper shows a third-party warning the first time.

## What it syncs

| TMDb Helper | From Tally |
| --- | --- |
| Watched movies and episodes, show progress | Tally's plays |
| Resume points | Tally's resume points |
| Next episodes | Tally's Next Up |
| Watchlist | Movies and shows on Tally's watchlist |

Tally has no dropped status or collection, so TMDb Helper doesn't offer Tally for them.

Tally's service already tracks videos TMDb Helper plays (while **Track videos played outside Tally** is on),
so the provider doesn't scrobble them twice. See the provider's README for its settings.

Changes made through TMDb Helper are Tally's own changes, so they reach your other devices with [[Sync]].
