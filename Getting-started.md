# Getting started

## Install

Install **Tally** from [repository.haywire](https://github.com/haywirephoenix/repository.haywire)
(Add-ons → Install from repository → haywire → Video add-ons), or from a release zip.
Tally needs Kodi 21.

## Add a TMDb key

Artwork, details, search, the TMDb lists, genres and seasons come from [TMDb](https://www.themoviedb.org/).
Get a free API key from your TMDb account (Settings → API) and enter it in
**Tally → Settings → TMDb → TMDb API key**. The lists of what you've watched work without it, but
show the details Tally already has.

## Choose how videos play

Tally doesn't find sources itself: it hands each play to a player add-on you choose in
**Settings → Playback → Play items with**:

- **Plugin path:** pick a path from any video add-on, or a TMDb Helper player file, with
  **Browse for movie path… / Browse for episode path…**. Tally turns the ids and titles in it into
  placeholders such as `{tmdb}` and `{title_url}` and fills them in for each play.
- **Custom URL:** write the movie and episode URLs yourself with the placeholders
  `{tmdb} {imdb} {tvdb} {season} {episode} {title} {eptitle} {year} {premiered} {poster} {name}`.
  Add `_url`, `_url+`, `_+`, `_-`, `_escaped` or `_escaped+` to encode one, e.g. `{title_url}`.
- **None:** Tally only lists and tracks; play from elsewhere.

## Tracking

Everything Kodi plays is tracked while **Settings → Tracking → Track videos played outside Tally** is on,
as long as its TMDb id can be found (from its ids, TMDb Helper, the library or its title). Past
**Count as watched after** (80% by default) it counts as a play; before that, its position is saved as a
resume point.

## Next steps

- Add Tally's lists to your Home screen: [[Lists and widgets|Lists-and-widgets]].
- Bring in history from another tracker: [[Importing history|Import]].
- Keep more than one Kodi device in step: [[Sync]].
