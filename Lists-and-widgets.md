# Lists and widgets

Every list Tally shows can be a Home screen widget. **Settings → Advanced → Show widget paths** lists them
all, ready to copy.

## The lists

| List | Path `cat=` | What's in it |
| --- | --- | --- |
| **All videos** | | |
| Continue Watching | `continue_watching` | Movies and episodes with a resume point, latest first. |
| In Progress | `all_in_progress` | Movies and shows you're part-way through, and shows you've caught up on with an episode on its way, last watched first. |
| Next Up | `all_next_up` | The next episode of each show in progress, with movies in progress. |
| **Movies** | | |
| Continue Watching | `movies_continue` | |
| Trending, Popular, Top Rated | `movies_trending`, `movies_popular`, `movies_top_rated` | From TMDb. |
| All-Time Greats You Haven't Seen | `movies_greats` | TMDb's top rated, without what you've watched. |
| Coming Soon | `movies_coming_soon` | TMDb's upcoming movies. |
| Watchlist | `movies_watchlist` | |
| In Progress | `movies_in_progress` | |
| Recently Watched | `movies_history` | |
| Watched | `movies_completed` | |
| **TV** | | |
| Next Up | `tv_next_up` | The next aired episode of each show in progress. |
| Continue Watching | `tv_continue` | Episodes with a resume point. |
| Trending, Popular, Top Rated | `tv_trending`, `tv_popular`, `tv_top_rated` | From TMDb. |
| All-Time Greats You Haven't Seen | `tv_greats` | |
| On The Air | `tv_on_the_air` | Shows with an episode airing this week. |
| Watching | `tv_watching` | Shows in progress. |
| In Progress: Not Caught Up | `tv_in_progress` | Shows with aired episodes left to watch. |
| Watchlist | `tv_watchlist` | |
| Recently Watched | `tv_history` | Episodes. |
| Watched | `tv_completed` | |

The path of a list is `plugin://plugin.video.tally/?action=list&cat=<cat>`. Add `&widget=1&limit=N` for a
widget of N items.

## Keeping widgets current

Tally changes the Home window property `tally.widget_reload` whenever what its lists show changes:
after a play, a watchlist change, a sync, or new artwork. Add it to a widget's path so Kodi lists it again:

```
plugin://plugin.video.tally/?action=list&cat=continue_watching&widget=1&limit=25&reload=$INFO[Window(Home).Property(tally.widget_reload)]
```

**Refresh widgets** in Tally's context menu re-reads every watched show's seasons from TMDb and reloads them.

## The context menu

Kodi's context menu on a Tally item has one **Tally** entry. It lists what applies to that item:

- Mark as watched / Mark as unwatched
- Mark show watched
- Remove from Continue Watching
- Add to watchlist / Remove from watchlist
- Forget this title: its plays, resume points and status
- Go to show (episodes)
- Refresh widgets

## Shows

A show's seasons and episodes show what you've watched. Tally re-reads a watched show's seasons from TMDb
once a day, so new episodes appear in Next Up. Episodes not out yet are listed but can't be played, and
skins can show them differently (see [[Skin integration|Skin-integration]]).
