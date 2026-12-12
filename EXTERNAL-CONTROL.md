# Controlling CineFuze from outside (Home Assistant, scripts)

## Open an item

CineFuze opens a film, an episode or a TV show when it gets a `cinefuze://open` link, for example over ADB:

```
adb shell am start -a android.intent.action.VIEW -d "cinefuze://open?id=<ID>&do=<ACTION>"
```

This also works when CineFuze is not running: it starts and opens the item once its library is read.

### `id` – what to open

| Form | Example | What it is |
|---|---|---|
| Emby / Jellyfin item ID | `id=8f3c2a…` | A film or an episode of an Emby / Jellyfin source in CineFuze. |
| `tmdb:<n>` | `id=tmdb:603` | A film by its TMDB ID. |
| `tmdbtv:<n>` | `id=tmdbtv:1399` | A TV show by its TMDB ID (opens its page). |
| CineFuze ID | `id=cf40908556829a` | Any file or TV show in the library, also from network shares and the box's drives. |

The CineFuze ID stays the same as long as the file keeps its name and place. You find it in the library list:
**Settings → Library → Export the library list** writes `CineFuze-library.csv`, with a **CineFuze ID** column for every
film and TV show.

### `do` – what to do

| Value | What happens |
|---|---|
| `detail` (default) | A film's page; an episode on its show's page. Nothing plays. If something is playing, it stops (its resume point is kept). |
| `resume` | Plays from the resume point (a watched one from the start). |
| `start` | Plays from the beginning. |
| `play` | Plays from `t` seconds, e.g. `do=play&t=754.5`. Without `t`: like `resume`. |

### `version` – one of several files

For a film with several files (4K and 1080p, editions), `version=<n>` picks the n-th one as the film's page lists them
(1 = the best, the one the wall shows). It applies to `tmdb:` and Emby / Jellyfin IDs; a CineFuze ID always names one
file. For an Emby title with several versions, the ID on its Emby page works too: CineFuze asks the server which files
belong to it.

### `part` – one part of a film in parts

For a film split into several files ("Part 1", "Part 2"), `part=<n>` opens or plays its n-th part (1 = the first). It
can be combined with `version`.

### Examples

```
# Show a film's page on the TV (nothing plays)
adb shell am start -a android.intent.action.VIEW -d "cinefuze://open?id=tmdb:603"

# Play an Emby episode from its resume point
adb shell am start -a android.intent.action.VIEW -d "cinefuze://open?id=<Emby item ID>&do=resume"

# Play the second version of a film from 12:34
adb shell am start -a android.intent.action.VIEW -d "cinefuze://open?id=tmdb:603&do=play&t=754&version=2"

# Play the second part of a film in two parts from its beginning
adb shell am start -a android.intent.action.VIEW -d "cinefuze://open?id=tmdb:120&do=start&part=2"
```

In Home Assistant, the same command runs through the
[Android Debug Bridge integration](https://www.home-assistant.io/integrations/androidtv/) (`androidtv.adb_command`):

```yaml
action: androidtv.adb_command
target:
  entity_id: media_player.cinefuze_box
data:
  command: 'am start -a android.intent.action.VIEW -d "cinefuze://open?id=tmdb:603&do=detail"'
```

If an ID matches nothing, CineFuze does nothing (the log, `logcat -s CfOpen`, says why).

## Read what plays

### The status endpoint

Turn on **Settings → Playback → Home automation status**. CineFuze then answers on the local network (the setting
shows the box's address):

| Address | What it gives |
|---|---|
| `http://<box>:8099/status` | What plays now, as JSON; `{"state":"idle"}` when nothing does. |
| `http://<box>:8099/poster` | The poster of what plays (JPEG; for an episode the show's). |
| `http://<box>:8099/backdrop` | Its background picture. |

An example while an episode plays:

```json
{
  "state": "playing",
  "id": "cf40908556829a", "serverId": "", "tmdbId": 0,
  "kind": "episode", "title": "Az álruha", "year": "2004",
  "show": "Peppa malac", "showId": "cfe4df1af0e499", "season": 1, "episode": 18,
  "position": 92.225, "duration": 300.257, "positionMs": 92225, "durationMs": 300257,
  "video": { "width": 1920, "height": 1080, "codec": "avc", "hdr": "SDR", "dolbyVision": "" },
  "audio": [
    { "id": 1, "label": "magyar · AAC 2.0", "lang": "hu", "selected": false },
    { "id": 2, "label": "angol · AAC 2.0", "lang": "en", "selected": true }
  ],
  "subtitles": [],
  "poster": "/poster", "backdrop": "/backdrop"
}
```

- `state`: `playing`, `paused` or `idle`.
- `id` is the file's CineFuze ID, `serverId` its Emby / Jellyfin item ID (empty for other sources), `showId` the show's
  CineFuze ID – all of them work with `cinefuze://open?id=…`.
- `kind`: `movie`, `episode` or `video` (a trailer, an extra, a stream).
- `hdr`: `SDR`, `HDR10`, `HDR10+`, `HLG` or `Dolby Vision`; `dolbyVision` the profile, e.g. `P7 FEL`.

The endpoint is read only and answers on the local network only while the setting is on.

The endpoint is plain HTTP. A Home Assistant dashboard opened over HTTPS (for example in Fully Kiosk Browser) blocks
the `/poster` and `/backdrop` pictures as mixed content; a
[Generic Camera](https://www.home-assistant.io/integrations/generic/) with `http://<box>:8099/poster` as its still
image serves them through Home Assistant over HTTPS (tip from the #121 discussion).

In Home Assistant, a [RESTful sensor](https://www.home-assistant.io/integrations/sensor.rest/) reads it:

```yaml
sensor:
  - platform: rest
    name: CineFuze
    resource: http://192.168.1.50:8099/status
    scan_interval: 5
    value_template: "{{ value_json.state }}"
    json_attributes: [state, title, show, season, episode, position, duration, kind, id, serverId, showId, video, audio, subtitles]
```

### The media session

While a film plays, CineFuze also has an Android media session: its title, the show, the length, the poster, playing or
paused and the position. Home Assistant's Android TV integration and other apps that read the box's media sessions see
it. Play, pause and seek sent to the session reach CineFuze's player.

## Control what plays

```
adb shell am start -a android.intent.action.VIEW -d "cinefuze://control?do=<ACTION>"
```

| Request | What happens |
|---|---|
| `do=seek&t=754.5` | To 12:34.5, exactly (not the key frame before) – e.g. an intro's end. |
| `do=seek&t=%2B30` / `do=seek&t=-10` | 30 s on / 10 s back from where it is (`%2B` is `+` in a link). |
| `do=pause` / `do=play` / `do=toggle` | Pause, play, or the one it is not doing now. |
| `do=stop` | Closes the player (as Back; the resume point is kept) – back on the page of what played. |
| `do=audio&id=2` | The audio track with that `id` in the status endpoint's `audio` list. |
| `do=subtitle&id=4` / `do=subtitle&id=off` | The subtitle track with that `id` in its `subtitles` list / no subtitles. |

A control does nothing when nothing plays, or when the track `id` is not in the list. A track picked so is kept for
the film, as one picked in the player's own panel.

A "Skip intro" button with Emby's intro markers, for example:

```yaml
action: androidtv.adb_command
target:
  entity_id: media_player.cinefuze_box
data:
  command: 'am start -a android.intent.action.VIEW -d "cinefuze://control?do=seek&t={{ intro_end_seconds }}"'
```

## The box's screensaver

`cinefuze://` requests end CineFuze's own screensaver first (Settings → Playback → screensaver, when it is the box's
screensaver too), so the page or the film asked for is on the screen. Another app's screensaver stays: the request is
carried out behind it.
