# Skin integration

Tally's routes have the same shapes as Floppy's (`plugin.video.floppy`), so a skin can point at either.
[skin.ultra](https://github.com/haywirephoenix/skin.ultra) uses everything on this page.

## Routes

All are `plugin://plugin.video.tally/?action=…`.

| Route | What |
| --- | --- |
| `list&cat=<cat>&widget=1&limit=N` | A list (see [[Lists and widgets|Lists-and-widgets]]); `&page=N` for later pages |
| `search&media_type=movie\|tv\|both\|person\|collection&query=…` | TMDb search, with your watched state |
| `genre&media_type=movie\|tv\|both&genres=A / B&language=ja&keywords=6075&page=N` | Popular TMDb titles by genre |
| `genres`, `discover` | Genre folders; the Discover menu |
| `seasons&tmdb=ID`, `episodes&tmdb=ID&season=N` | A show's seasons and episodes |
| `play&kind=movie\|episode&tmdb=ID[&season=S&episode=E]` | Hand off to the chosen player |
| `add_watchlist\|remove_watchlist&media_type=movie\|tv&tmdb=ID` | Watchlist |
| `mark_watched\|unwatch\|clear_resume&kind=movie\|episode&tmdb=ID[&season&episode]` | Item actions |
| `mark_season_watched&tmdb=ID&season=N`, `mark_show_watched&tmdb=ID` | Bulk |
| `untrack&media_type=movie\|tv&tmdb=ID` | Forget a title |
| `refresh` | Re-read watched shows from TMDb and reload widgets |
| `import_history[&importer=ID][&url=URL]` | Import another tracker's export |
| `sync_pair`, `sync_devices`, `sync_now` | The [[Sync]] dialogs |

## Item properties

### Every item

| Property | Value |
| --- | --- |
| `tmdb_id`, `tmdb_type` | The TMDb id; `movie` or `tv` |
| `tally.status` | Movies and shows: `0` watchlist, `1` in progress, `3` watched; unset when not tracked |
| `tally.add_watchlist_path`, `tally.remove_watchlist_path` | Movies and shows: routes to run |

### Movies and episodes

| Property | Value |
| --- | --- |
| `tally.play_path` | Tally's play route; on resume lists it carries the position |
| `unaired` | `true` for an episode not out yet: it can't be played, so a skin can show it differently and ignore clicks |
| `tvshow.tmdb_id`, `tvshow.imdb_id`, `tvshow.tvdb_id` | Episodes: the show's ids |

### Shows

| Property | Value |
| --- | --- |
| `tally.seasons_path` | The show's seasons |
| `tally.next_play_path`, `tally.next_label` | Its next episode's play route, and label (`S01E02`) |
| `tally.episodes_left` | Aired episodes left to watch |
| `watchedepisodepercent` | Episodes watched out of those aired, 0–100 |
| `comingsoon` | `true` when every aired episode is watched and another is announced with a date to come |
| `newepisodes` | `true` when there are episodes left to watch and the latest came out in the last 14 days |

### Seasons

| Property | Value |
| --- | --- |
| `TotalEpisodes`, `WatchedEpisodes`, `UnWatchedEpisodes` | Episode counts, as Kodi's library sets them |
| `watchedepisodepercent` | Episodes watched out of those aired, 0–100 |
| `tvshow.tmdb_id` | The show's id |

Kodi only reads `watchedepisodepercent` into `ListItem.PercentPlayed` for folders, and Tally's show items
aren't folders, so a skin reads `ListItem.Property(watchedepisodepercent)` itself. For example, a bar only
while a show is part watched:

```xml
<control type="progress">
    <info>ListItem.Property(watchedepisodepercent)</info>
    <visible>Integer.IsGreater(ListItem.Property(watchedepisodepercent),4) + Integer.IsLess(ListItem.Property(watchedepisodepercent),100)</visible>
</control>
```

And a card banner:

```xml
<control type="label">
    <label>Coming Soon</label>
    <visible>String.IsEqual(ListItem.Property(comingsoon),true)</visible>
</control>
```

Continue Watching-style lists (`all_in_progress`) include shows you've caught up on that have a
`comingsoon` episode, so the banner has somewhere to appear.

## Home window properties

| Property | Use |
| --- | --- |
| `tally.widget_reload` | Changes whenever widget data changes; add `&reload=$INFO[Window(Home).Property(tally.widget_reload)]` to widget paths |
| `tally.play.kind\|tmdb\|imdb\|tvdb\|season\|episode\|title\|resume` | Set by a skin that starts playback itself, just before it plays, to name what plays. `resume`: `auto` for the saved position, or seconds (`0` from the start); Tally won't ask again |
| `ultra.bg.trailer` | Set by skin.ultra while it plays a trailer behind Home: that playback isn't tracked |

Playback started elsewhere is still tracked when its TMDb id can be found.
