# CineFuze

**A media center for Android TV boxes with Dolby Vision FEL and 3D Blu-ray (MVC)** – built for the Dune HD and
R_volution players with an Amlogic S928X or S905X4, on its own libVLC build that
plays the full enhancement layer of Dolby Vision profile 7 (composited on the GPU of the S928X, by the Dolby Vision core
of the S905X4) and 3D Blu-ray (MVC) in frame packing. From 2.0 it plays Dolby Vision FEL on the Amlogic Zidoo players too
(measured on the Z9X 8K). It also runs on Dune HD boxes with Homatics firmware, there without Dolby Vision FEL, and on
Realtek players (Dune HD Real Vision 4K, Zappiti – experimental), where Dolby Vision plays in the box's own Realtek
player under CineFuze's controls.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%98%95%20buy%20me%20a%20coffee-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/djnice)

![Movies wall](screenshots/movies.jpg)

> **New in CineFuze 2.0.3:** movies from a **NAS** ride out short network stalls, wait for a
> connection that drops and go on from the same place, and stay in the library when the NAS fails to answer for a moment;
> on **Zidoo** players Dolby Vision FEL movies hardly lose pictures with the Dolby Vision output; on **Realtek** players
> Blu-ray discs show their **forced subtitles**; Avatar's **3D Blu-ray** image plays, with a "3D output: Always" setting
> for TVs behind a splitter; **tone mapping** switched on and off during a movie; the technical details of **WebDAV**
> movies and the real audio tracks of discs; free and ad-supported services under "Streaming on".
>
> **CineFuze 2.0.2 – Christmas Edition:** **tone mapping of Dolby Vision** movies with right blacks, shadows and
> highlights, and it stays on when the TV is switched to another input and back; on **Zidoo** players no pictures are
> lost when a subtitle changes, and FEL movies stay in 4K; the live black bar detection follows **IMAX scenes** sooner;
> **Blu-ray folders and ISO files** with full details on the INFO panel; the speaker and tone mapping cards no longer
> cover that panel; the language flags on the movie and TV show pages too.
>
> **CineFuze 2.0.1 – Christmas Edition:** far fewer dropped pictures after a **seek** or a resume, and Dolby
> Vision FEL runs smoothly on Zidoo players; the seek preview images always leave **free space** on the box; the place
> where you stopped is kept, with Jellyfin and Emby too; discs played without their menu show their **forced subtitles**;
> on **Realtek** players movies with both Dolby Vision and HDR10+ go out as HDR10+ on TVs that support it; live TV and
> add-ons no longer freeze or close CineFuze when a server stops answering; Arabic among the audio and subtitle
> languages.
>
> **CineFuze 2.0 – Christmas Edition:** **Dolby Vision FEL on the Amlogic Zidoo players**, such as the Z9X 8K; a
> **video processor** on Dune HD boxes with the S928X – dynamic tone mapping to SDR or HDR10 for HDR10, HDR10+ and
> Dolby Vision, black bars followed live, CinemaScope screens and anamorphic lenses, subtitles in the scene's color and
> brightness; the **speakers on screen** with the INFO panel, live in a 3D room, with a Dolby Atmos track's objects
> where they are; movies with both Dolby Vision and HDR10+ play in **HDR10+** on a TV without Dolby Vision; **AV1 Dolby
> Vision** goes out as Dolby Vision where the box can decode it; faster reading from Windows 11 and other NAS shares
> that sign their traffic; no more skipped pictures in VC-1 movies, and CineFuze no longer closes while the box's
> drives wake up; FLAC music from shares that refused it before; clearer **settings** with icons, rewind after a long
> pause, a heart on favorites, flags for languages, a movie's collection on its page, genre buttons with TV shows;
> [home automation](EXTERNAL-CONTROL.md): the home page, the settings or any wall opened from outside, a TV show by its
> Emby or Jellyfin ID.
>
> 🎄 **Merry Christmas and happy watching!**
>
> **CineFuze 1.9.9:** **VC-1 Blu-ray discs** without skipped pictures on S905X4 boxes such as the Dune HD Pro Vision 4K;
> discs played without the menu start with the **best audio track** of your language; no more freeze on Realtek boxes
> when you leave a movie's page while its trailer starts; Realtek boxes set to **720p** play movies at their own frame
> rate; the **automatic refresh** reads only the source that changed.
>
> **CineFuze 1.9.8 – Christmas Edition:** a festive logo and a **Christmas screensaver**; **VC-1** films at 23.976, 25i
> and 29.97i without stutter; far less work for the processor while a film plays; on **Homatics** firmware no burst of
> noise at the start of a DTS-HD film; the **library backup** works with very large libraries and asks for the storage
> access it needs; your preferred **audio and subtitle language** first on the movie page; the **category's name** on
> its wall.
>
> **CineFuze 1.9.7:** **big libraries** – with tens of thousands of files the menus no longer freeze while the media info
> is read, and a big Emby library is read in much faster; accented names in **MP3** files no longer turn into Chinese
> characters; a movie's **own trailers and extras** are found in the folders of all its versions; the **number keys** jump
> on the walls (5: the middle); in the 2.39:1 layouts nothing reaches into the black bars; no more crash when the NAS
> can't be reached as a movie starts.
>
> **CineFuze 1.9.6:** with everything from 1.9.5, which was withdrawn on the day it came out – on **Zappiti and Realtek
> Dune** boxes no more crash when one movie follows another, and no start that hangs on the loading screen for good; a
> video that crashes the app while its **seek previews** are made is left out; the **debug log** tells the reason of an
> unexpected stop and now works on Zidoo boxes; the menus no longer stand still while **sleeping USB drives** spin up;
> **VC-1** films without skipped pictures on the Pro Vision 4K (and 29.97 ones on Homatics boxes); UHD Blu-rays made of
> **many clips** play without stalls at the start; dual-track Dolby Vision MP4s no longer buffer over the network; a TV
> show's page shows the episode's **audio track**; sorting by release date goes by the **exact date**.
>
> **CineFuze 1.9.4:** a new layout, **Spotlight + small posters** – two rows of small posters under the spotlight
> in 16:9; the **4K mark** on posters off or as a small badge, the **watched check** can be turned off; **Favourite
> movies** and **Favourite TV shows** in home rows of their own; elapsed / remaining time and the end time on the
> **INFO panel**; Blu-rays without the menu: a playlist that ends before its clip plays, and a disc with several cuts
> shows its track languages; the network search no longer hangs on a rooted box that isn't a Dune.
>
> **CineFuze 1.9.3:** a film's **versions in order** – 4K, 3D, 1080p, 720p, a set's discs together; a TV show's
> **poster and background chosen** from TMDB's; a **WebDAV server's folders chosen** one by one, as an SMB share's;
> Emby / Jellyfin `.strm` items play their address directly; dual-track Dolby Vision MP4s read once over the network
> (the right bitrate, faster seeks); 1080i VC-1 / MPEG-2 at 50 / 59.94 Hz with every field on Homatics firmware; a
> Blu-ray's forced-only subtitles without its menu too.
>
> **CineFuze 1.9.2:** a Jellyfin / Emby film's **own trailers and extras from the server**; the trailer can wait
> when you come back from the film; Dolby Vision FEL stays in 4K with the Dune's automatic resolution; subtitles in the
> bar below a 2.39 picture (madVR DSO) and the player's screen within the picture; the Realtek player takes the
> subtitles' colour and size; [home automation](EXTERNAL-CONTROL.md): an Emby title's ID, `part=`, audio and subtitle
> tracks, stop back to the page of what played; the home screen's spotlight can be turned off; FEL on Android 14 boxes
> with the Codec2 decoder; a ready-made **[YouTube Music add-on](#add-ons)** – new album releases and album search in
> the music player.
>
> **New in CineFuze 1.9:** the **Zappiti 4K HDR series (Android 6, RTD1295): experimental** – a separate APK with
> the box's own Realtek player, frame rate and HDR switching, Blu-ray and DVD menus from a NAS; a film's
> **versions** as one poster or each its own, one file taken out with its own collection, the playing version on its
> button; Blu-rays without the menu **ask which playlist is the film** (cuts) and skip decoy playlists; a Blu-ray
> track's **forced captions only** as an entry of their own; a film's own trailers and extras on its page; Jellyfin /
> Emby favourites both ways and skip recap / preview / credits; track picks kept for a whole show; watch counters and
> seasons by your rating; Start Page rows to the end; [home automation](EXTERNAL-CONTROL.md) – open an item, read
> and control what plays (Home Assistant); a **screensaver** while paused, six animated styles; subtitles raised for
> scope screens and on time to the frame; one folder scanned again; HDMI content type (Amlogic); a share whose login
> the player is refused with plays through the box's own connection.
>
> **CineFuze 1.8.7 (hotfix):** no more background re-read of the whole library after the update to 1.8.6 – the
> subtitle track names are read just before a movie plays.
>
> **CineFuze 1.8.6:** **the movie's own resolution** as an option – a 1080p movie at 1080p, your display upscales it
> (Homatics firmware, Direct refresh rate switching); episodes identified by their show's title; forced / name / format in
> the subtitle list (the Realtek player too); FEL kept when a UHD disc image is resumed; the sound no longer runs ahead
> after a long pause; Emby's Watching order.
>
> **CineFuze 1.8.5:** **no FEL hitch** about every 40 s on the Dune firmware 261128 (on r25 with the DV FEL plugin
> 2026.12.06.1); **home page rows of your own**; TMDB's TV shows in Identify; add-on tabs in the source list; trailers
> in French, German, Spanish and Swedish, titles sorted by their language's alphabet; a subtitle file added to a movie
> shows up in the Realtek player.
>
> **CineFuze 1.8.4:** a much **faster start** with a large library; leaving a movie on a box whose menu is in Dolby
> Vision is **one switch** back to the menu's mode (no flashing, no "No Signal"); Zidoo USB drives the system doesn't
> report show up; the layout picked in Settings stays; the Dune's player comes back to CineFuze at the movie's end; the
> debug log survives a hang and a restart.
>
> **CineFuze 1.8.3:** the **Zappiti's own player** starts from CineFuze again (Dolby Vision, 3D, TrueHD / DTS-HD);
> **collections of your own** and the last used one at the top of the picker; a Jellyfin library's **Blu-ray folders
> in the Dune's player** over a share; the loading screen with the logo in the middle; a larger trailer size to choose.
>
> **CineFuze 1.8.2:** two new **slideshow styles**, Vintage and Watercolor; a movie's **collection set by hand**; a
> per-source **"Extras folders"** switch; a **debug log** with a Send button; an **Off** choice for the front display,
> which also follows the Dune's own setting; a single HDMI switch when a **Dolby Vision** movie ends; **3D frame
> packing** on the Realtek players; Blu-ray discs pick the 4K playlist, Emby multi-part movies, Castilian Spanish logos.
>
> **CineFuze 1.8.1:** a DVD with its menu plays its movie with the **hardware decoder** on the Amlogic players; DVD
> and Blu-ray folders play from the **Folders** view, outside the library too; a Blu-ray **TrueHD track to an optical
> output** as its Dolby Digital 5.1 core; a **black theme**; the **yellow key** goes to the home screen from any wall;
> the library **backup** can go to a drive of the player; missing posters are fetched again; a faster Dolby Vision
> FEL composition (libdvfelplay 2026.11.17.1).
>
> **CineFuze 1.8:** **sorting your way** - every tab keeps its own order and layout, your lists and the TMDB
> collections their own order, arranged by hand if you like; **sort titles and genres** editable in CineFuze, a
> **Movies and TV shows** category, **favourite actors**; for TV shows **P+ / P-** to the next episode, a **Next
> episode** button in the credits and a **best rated seasons** row; **.strm files**, a **CSV export** of the library,
> **theme songs** on the walls, Emby multi-part movies; **ASS subtitles** with their styles and places; Settings,
> Backup and storage, **Storage** shows what CineFuze's data takes; large Emby libraries no longer freeze.
>
> **1.7.10:** **DVD folders** (VIDEO_TS) play with or without the disc's menu, like a DVD image; a
> setting builds the **music library from the files' own tags and covers** only, nothing from the internet; on Realtek
> players TrueHD and DTS-HD no longer switch the output to PCM mid-playback (a hum), and Blu-ray folders' Dolby
> Digital tracks get their names and languages; YouTube trailers play again; the Gold theme's clock is white.
>
> **1.7.9:** on **Realtek players** every movie and stream (add-ons, Jellyfin, Emby, WebDAV) plays with
> the box's own player, as the Dune HD player plays it: **TrueHD and DTS-HD MA** reach the amplifier as a bitstream
> instead of silence, and where the box's player gives no picture CineFuze's own takes over with sound (TrueHD as
> PCM, DTS-HD as its DTS core); a 24 fps movie from a stream plays at 24 Hz, not 23.976; with a setting, a movie you
> rate is marked watched too.
>
> **1.7.8:** **better movie identification** - for a name with a year the movie of exactly that title comes
> first, an unknown movie of the same year no longer takes its place; an .nfo file holding just a title and a year
> no longer leaves a movie unidentified, it is looked up by its name. Movies hit by either are looked up again at the
> next library refresh.
>
> **1.7.7:** large **Jellyfin and Emby libraries** (thousands of movies) load without running out of
> memory; on Realtek players a 4K movie the box's own player gives no picture for plays on with libVLC, and Blu-rays
> made of many clips no longer stutter; the HDMI mode is kept when the display reconnects; a `.nomedia` or
> `.cinefuze_disabled` file leaves a folder out of the library; macOS's `._` files no longer show up as a second
> version of a movie.
>
> **1.7.6:** **lyrics from the internet** (lrclib.net, synced, for tracks without their own; off by default)
> gliding line by line; a Blu-ray folder or ISO without its menu shows "Opening the disc…" while it opens; titles
> numbered within a saga ("Harry Potter 1 Sorcerers Stone") identified; after a 1080p movie the HDMI mode no longer
> stays at 1080p behind a video / AV processor; on Realtek players an audio format left out of the bitstream formats
> plays as PCM on discs too; remotes' AUDIO and SUBTITLE buttons without a key code work; white names and values in
> Vision Discovery Gold.
>
> **1.7.5:** **WebDAV servers** as library sources (a cloud service such as Premiumize, a Nextcloud, a NAS);
> **Emby servers** next to Jellyfin; **music and photo libraries** from Jellyfin and Emby (a "Home videos and photos"
> library split into its photos and its videos); the server's **intro markers** for "Skip intro" and Emby's preview
> images; NFO-only TV shows with their own show, season and episode images; one show in two sources is one show;
> German titles written without umlauts found; old FLAC rips' accented tags read right; white descriptions in Vision
> Discovery Gold.
>
> **1.7.4:** a **theme** to choose: the usual CineFuze blue or **Vision Discovery Gold** (a gold logo, gold
> focus and highlights), under Settings → Appearance → Theme.
>
> **1.7.3:** **local Kodi .nfo files** (their ids, titles and plots) and the posters / fanart beside your
> movies and shows; the music player shows the track's **lyrics** (embedded or a .lrc beside it, synced lines follow
> the music); movies and series from **add-ons on Watch later** and your own lists; on Realtek players smooth 1080p
> movies at the right refresh rate, audio and subtitle delay and subtitle files with the box's own engine too, and a
> smoother poster wall.
>
> **1.7.2:** **an actor's movies** from their biography, the ones in your library first; the biography
> scrolls with Up / Down; [three rows of small posters](#screenshots) in the 2.39:1 band again; CineFuze can **start on
> an add-on** (Cinemeta, say); DVDs on the hardware decoder at the disc's own rate (Amlogic and Realtek); 3D Blu-ray
> fixes on the S905X4 (controls and subtitles in both eyes, no HDMI handshake at a seek); on Realtek players DTS as
> PCM where the TV lacks it and UHD Blu-ray ISOs with the box's own engine; separate PLAY / PAUSE and FAST FORWARD /
> REWIND for **Control4** and other home automation; shows in a TV source's root each their own; a seasons row that
> scrolls.
>
> **1.7.1:** **Java menus (BD-J) of 3D Blu-rays** played by CineFuze itself, the movie taken over in 3D
> (experimental; the Java runtime, 22 MB, is downloaded once under Settings → Playback); a collection's posters with
> your rating and the 4K band; a movie file replaced under the same name read again.
>
> **1.7:** in frame packed **3D the menus, the INFO panel and the subtitles are in both eyes**; 3D discs with their
> menu, taken over in 3D; fast chapter jumps and seeks on 3D discs; preview images for Blu-ray discs; on Realtek
> players 4K movies with the box's own player engine.
>
> **1.6:** 3D Blu-ray ISOs no longer freeze; 3D films made of several clips in 3D; **DVD ISOs** with their menu in
> CineFuze's own player; a 3D tab; the front display shows the movie's time; an episode's files as one card.
>
> **1.5:** your own rating (0.5–10) and your own lists (Favourites, Watch later and lists of your own), each list
> with its own wall, menu tab and home row; a TV show inside a movies-only source.
>
> **1.4.3:** [favorite scene playlists](#screenshots); Jellyfin movies grouped into their collections; own images,
> title and year for a movie TMDB doesn't have; the blue key opens Settings; help for every setting.
>
> **1.4.2:** DTS:X / DTS-HD MA in MP4 passed through as DTS-HD; refresh rate switching on Zidoo and other
> Amlogic boxes without the Dune firmware; Jellyfin collections' movies all listed; bitstream behind an HDMI audio
> extractor; Back ends on the home screen.
>
> **1.4.1:** login to Jellyfin 12 servers fixed; add-on addresses, IPTV playlists and the TMDB server
> **typed on your phone** (a QR code on the TV); **library backup and restore**; hide watched titles with any order; a
> "Not identified" category; Extras folders left off the walls; the AUDIO / SUBTITLE keys open the track list;
> subtitles switched on for audio in another language; subtitle brightness and calmer colours; audio delay in 5 ms
> steps; 16:9-only or 2.39:1-only layouts and the red key to switch them; the poster wall and the letters row wrap.
>
> **1.4:** a [Home screen](#screenshots) (off by default) with a spotlight, rows and tiles, in 16:9 and in the 2.39:1
> band; **Jellyfin servers** as library sources, played without transcoding, watch states synced; library
> statistics; 3D and 4K in the Category filter; better matching of names with "3D", "UHD" or "Disc 1"; public live TV
> channels by country (iptv-org).
>
> **1.3.9:** HDR10+ kept on Philips (MediaTek) TVs; Dolby Vision + HDR10+ hybrids recognised from the video stream;
> HDR10+ as Dolby Vision on Realtek players; DTS and real channel counts in MP4; faster seek previews.
> **1.3.8:** text subtitles drawn by the app itself; subtitles from feliratok.eu; your own posters next to the films.

> **Since 1.3:** [AI subtitle translation](#subtitles) (Gemini) while the movie plays; subtitles from OpenSubtitles,
> from the network or the box's drives, with a subtitle delay; frame stepping on Amlogic boxes, Blu-rays included;
> number keys jump to a tenth of the movie; a search of your own library; HDR10+ movies as Dolby Vision 8.1, frame
> by frame from their own HDR10+ metadata; 4K AV1 on the hardware decoder; spoiler protection for TV shows; the age
> rating and the production countries on the movie page; an editable top menu; a "4K ULTRA HD" band on 4K posters;
> no stutter with interlaced movies.

> **CineFuze 1.3:** 4K and Collections tabs for the top menu (off by default); audio delay; the audio track's bit depth
> and bitrate in the INFO panel; a Simplified Chinese interface; DSF / DFF (DSD) music sounds right; on Zidoo boxes
> (experimental) music plays through the Zidoo's own music engine at the file's own sample rate.

> **New in CineFuze 1.2:** [add-ons](#add-ons) – Stremio add-ons and CineFuze add-on files bring catalogs, search
> and playback from the web ([write your own](ADDONS.md)); add-ons' movies open on the movie page with the trailer,
> extras, cast and IMDb's technical specs; your own categories with sources of their own that stay off the main
> walls; movies and TV shows in one source, told apart by themselves; the Watching tab first; Skiptro intro skipping;
> subtitle color; the interface in German, French, Spanish and Swedish too; sources that refresh by themselves.

> **CineFuze 1.0** is out. It runs on every S928X player of Dune HD and R_volution; it is tested on the Dune HD Pro
> 8K Plus, Pro One 8K Plus and the R_volution PlayerPro 8K (S928X), the Dune HD Pro Vision 4K (S905X4, firmware r24
> and r25; R_volution's S905X4 players are the same hardware) and the Dune HD Premier 4K Pro with Homatics
> firmware (Android 14, no Dolby Vision FEL). This repository presents the app and hosts its APK under
> [Releases](https://github.com/djnice/cinefuze/releases).

## Features

### Library
- Sources: SMB shares (NAS, PC) and the box's own drives (USB, internal HDD); network browsing (NetBIOS, mDNS) that
  reuses the logins the player's firmware has saved; **WebDAV servers** (a cloud service such as Premiumize, a
  Nextcloud, a NAS) over HTTPS with a login, read only.
- **Jellyfin and Emby servers** as sources: login by password (or Quick Connect on Jellyfin), the movies and TV shows
  with the server's own metadata and artwork, its music and photos too, played as they are (Dolby Vision, HDR10+, no transcoding), resume points and watched marks
  synced with the server; favourites synced both ways (movies, series, favourite people as favourite actors); a
  Blu-ray folder's or image's real audio and video facts read from the disc through the box's share.
- **Statistics:** movies, files with every version, 4K, 3D, Dolby Vision, HDR10+, collections, TV shows and episodes.
- **Scan one folder again** from a movie's menu (a new or replaced file, a trailer added) – the rest of the library
  stays as it was.
- **Library backup and restore:** identifications, artwork, watched states and resume points saved in the player's
  storage, and restored from there into another CineFuze on the same player.
- Movies, TV shows, other videos, photos and music, each with its own wall – or all of them as folders.
- **Your own categories** (Kids, Concerts, Documentaries …): a type and the sources it comes from, a tab of its own in
  the top menu if you like. A source can be **categories only**, so its titles stay off the main walls; a new source
  can be added right in a category.
- **Your own lists:** Favourites, Watch later and as many lists of your own as you like ("Snowy landscapes", "Must
  rewatch" …), independent of the folders – a movie or TV show can be in several, an add-on's movies and series
  too. "Lists…" in a poster's menu, the green key for Favourites; a title you watch leaves Watch later. Each list has
  its own wall, a tab in the menu, a home tile with a cover of your own; the posters show how many lists a title is in,
  and a **heart** marks the titles in Favourites on their posters and pages (it can be turned off).
- **Your own rating** from 0.5 to 10 on movies and TV shows: on the poster's corner, a "My rating" sort and a home row;
  with a setting, a movie you rate is marked watched too.
- **Movies and TV shows in one source:** episodes are told apart by their names (S01E02, 1x02, Season 1 …), their
  folders and TMDB; whatever it gets wrong can be set by hand from the item's menu – in a movies-only source too, and a
  whole season in one file is found as well. A folder identified as a TV show is that show, whatever is in it.
- Sources refresh by themselves when files change on the server (SMB change notifications while the app is open, a
  regular check otherwise); an unplugged drive's titles leave the walls and come back with it. A `.nomedia` or `.cinefuze_disabled`
  file in a folder leaves it, and everything under it, out of the library.
- Local Kodi .nfo files beside the movies and shows (their TMDB / IMDb ids, titles, sort titles and plots) and the
  poster / fanart images next to them, when you keep your library in Kodi's way. An .nfo with only a title and a
  year (a media server's or a renamer's) is left aside: the movie is looked up by its name.
- Metadata from TMDB in 20 languages (titles, plots, posters, backdrops, title logos), disc art from fanart.tv; the
  age rating of your TMDB language's country and the production countries. A TMDB id, an IMDb id or a link can be
  typed when a title needs to be matched by hand, and the results show their posters and plots; an own TMDB server
  address and key where TMDB cannot be reached.
- **Your own posters:** an image next to the film (`<film>-poster.jpg`, `<film>.jpg`, or poster / folder / cover in a
  one-film folder, as Kodi and Plex name them), or one picked from the film's folder in the poster window.
- **Search your own library:** movies, TV shows, collections and albums while you type (accents and a leading
  article do not matter); titles sort without their leading article ("The Matrix" under M), or as written.
- Media info read from the files themselves: resolution, HDR10 / HDR10+ / HLG, Dolby Vision profile and FEL / MEL,
  MaxCLL / MaxFALL and the RPU's L6, Atmos / DTS:X / DTS-HD MA audio, subtitles, chapters.
- Watched marks, resume points and favorite scenes shared between boxes through the NAS.
- **Watch counters** for movies, TV shows and seasons (set by hand), shown on the poster and the page, with a sort by
  them.
- **Your own collections** ("3D", "Christmas") with a poster and background of their own from an image file.
- The interface in English, Hungarian, Russian, German, French, Spanish, Swedish and Simplified Chinese (Settings →
  Home screen and menu; German, French, Spanish and Chinese are machine translated – corrections are welcome – and the
  Swedish is reviewed by @Cotignac).

### Browsing
- **Home screen** (off by default): a spotlight with the movies under way and the new ones, rows (Watching, Recently
  added, New episodes, Collections, Top rated, My top rated, Favourites, Watch later, In the most lists) and two rows
  of tiles for tabs, categories, lists and genres, each with a cover image of your own if you like (ready-made
  [genre pictures](genre-pictures/) by @Cotignac); the genre buttons show the movies, or the movies and TV shows (a
  setting), and a genre that only TV shows have shows those; rows of your own;
  every row scrolls to its last title; in 16:9 and in the 2.39:1 band.
- Wall layouts: Highlight (the selected title large; with one row of posters or two rows of small ones), Full wall,
  Large posters, and 2.39:1 variants for scope screens, three rows of small posters among them.
- Sort and filter chips: A–Z, rating, runtime, date added, year, category (3D and 4K first, then TMDB's genres),
  folder; page jumps with P+ / P-.
- Detail page: backdrop, title logo, director, a technical card (with the picture's aspect ratio, black bars inside the
  file left out), the movie's **collection** with its place in it ("2 / 4") and a button that opens it, cast with
  face-centred photos and biographies (an actor's movies from there, the ones in your library first), extras (the
  movie's own trailers and extras from its folder first, then TMDB videos and the soundtrack; any file can be made an
  extra by hand, online trailers can be turned off), and the trailer in a soft-edged window.
- TV shows: episode detection from folders and file names, season posters, episode stills, a countdown to the next
  episode, Blu-ray discs whose chapters are episodes; episodes numbered 1×02 or S01E02, as you like.
- **Folders view** for those who prefer folders to a poster wall: the sources' folders and files as a list, the file
  name first and the library's title, year, size, length, badges and watched / resume marks with it, and a preview
  beside it. Movies play with their resume point, an album plays from the song you pick, photos open in the viewer.
- **Edit the top menu:** keep only Movies, or any set of walls and categories, in the order you like (Settings →
  Home screen and menu → Edit menu). The menu goes round: Left on the first tab leads to its last icon.
- **Settings** in twelve categories with icons; in the 2.39:1 layouts they stay inside the CinemaScope band too. The
  yellow key (home screen) and the blue key (Settings) work from any page, not only the walls – but in the players and
  in live TV.
- **Spoiler protection** for TV shows: the stills of unwatched episodes blurred, their plots hidden if you like.
- A **"4K ULTRA HD" band** across 4K movies' posters, as on a UHD Blu-ray case (off by default).
- Versions of a movie (4K and 1080p, 3D, other cuts) on one poster, in collections too: the versions button shows
  the one playing ("2160p · DV 1/3"), the Versions window each one's file name. The grouping can be turned off, or one
  file taken out as a movie of its own, with its own collection. The labels on the posters (versions, collection
  size, edition) can be turned off.
- **A movie in several files** ("Part 1" / "Part 2", "Disc 1" / "Disc 2") is one movie with a Parts button when the
  files' lengths add up to it; the next part starts at the end of one.
- The TV wall **by your seasons' ratings:** a poster for each rated season, the best first, with a range filter.
- **Watching** comes first: the movies and TV shows you left part way, the latest first – from the library and from
  add-ons.

### What works on which chip

| | Amlogic **S928X**<br>Dune HD firmware | Amlogic **S928X**<br>Zidoo (Z9X 8K) | Amlogic **S905X4**<br>Dune HD firmware | Amlogic **S905X4**<br>Homatics firmware | **Realtek**<br>RTD1619 / RTD1295 |
|---|:---:|:---:|:---:|:---:|:---:|
| Dolby Vision profile 7 **FEL** | ✅ | ✅ | ✅ | – | – |
| **3D Blu-ray** (MVC) | ✅ | – | ✅ | – | ✅ ² |
| **Video processor:** dynamic tone mapping, picture controls, measured brightness, black bars followed live, subtitles in the scene's color | ✅ ¹ | – | – | – | – |
| **Picture size:** fill, anamorphic lens, scope screen (bars from the seek preview images) | ✅ | ✅ | ✅ | ✅ | not tested |
| **Speakers on screen**, live levels, 3D room | ✅ | ✅ | ✅ | ✅ | only the layout, no levels ² |
| **Dolby Atmos objects** in the 3D room (Atmos sent as a bitstream) | ✅ | ✅ | ✅ | ✅ | – |

<sub>Dune HD firmware: the players of Dune HD and R_volution. FEL and 3D need the kernel module that CineFuze or the
firmware loads (Realtek plays 3D without one).<br>
¹ Tested on firmware r25; on r22 / r24 CineFuze installs the module itself, not tested yet.<br>
² Movies play in the box's own Realtek player there: it plays 3D Blu-ray by itself, and gives CineFuze no speaker levels.</sub>

### Playback
- **Dolby Vision profile 7 FEL with its full enhancement layer**, composited on the GPU on the S928X and by the
  SoC's own Dolby Vision core on the S905X4 (MEL is converted to profile 8.1), and on Amlogic Zidoo players through their
  firmware's own FEL module; dual-track (DTDL) MP4 and Blu-ray m2ts.
- **Video processor** – on Dune HD boxes with the S928X, under Settings → Picture:
  - **Dynamic tone mapping** (off by default) for projectors and TVs that cannot reach HDR brightness: the box measures
    every picture and fits each scene to your screen – what fits stays as it is, the highlights roll off instead of
    clipping. To SDR or HDR10, with a target of 100 to 1000 nits in steps of 10; for HDR10, HDR10+ and Dolby Vision
    profile 7 and 8 movies, the enhancement layer kept.
  - **Picture controls** while the movie plays: a second press of INFO brings up brightness, highlights, shadows,
    highlight whitening, peak protection and reaction, and switches the tone mapping itself on and off (for a disc image
    or a DVD from its next start); the INFO panel shows the measured brightness.
  - **Black bars followed live**, so an IMAX movie's taller scenes open up as they come. **Picture size:** fill the
    screen, an anamorphic lens (1.33× or 1.25×) or a **scope screen** (2.40, 2.35, 2.20 or 2.00:1) that every movie is
    fitted into, with the player's bar, panels and subtitles inside it. Other boxes have the picture size too, there the
    bars are found in the movie's seek preview images.
  - **Subtitles that follow the scene:** a pale tint of its main color, and dimmer lines in dark scenes (text subtitles).
- **3D Blu-ray (MVC)** in frame packing for 3D projectors and TVs (MKV / MK3D, m2ts, SSIF). On a display that reports no
  3D the movie plays in 2D, and CineFuze says so at its start; with "3D output: Always" (Settings → Picture) it goes out
  in 3D anyway, for a TV or projector whose 3D is hidden by a splitter, a switch or a receiver.
- **Audio as an HDMI bitstream:** Dolby TrueHD / Atmos, DTS-HD MA / DTS:X, E-AC-3, AC-3, DTS – per format, only what
  the receiver takes.
- **The speakers on screen:** press INFO during a movie and a card shows its speakers in a 3D room with their level bars,
  live where CineFuze's own player plays the movie, for a bitstream too; with Dolby Atmos as a bitstream you also see
  where the objects are. The 3D room can be turned off (Settings → Audio), which is lighter on slower boxes.
- **HDR10+ as Dolby Vision:** HDR10+ movies can play as Dolby Vision 8.1 on a Dolby Vision TV, frame by frame from
  their own HDR10+ metadata (a setting, off by default).
- **Hybrid movies (Dolby Vision + HDR10+)** follow the TV: one that has HDR10+ but no Dolby Vision gets HDR10+, on Dune HD
  r25, Homatics and Zidoo firmware, for add-ons' streams too. A profile 7 FEL movie keeps its Dolby Vision where the box
  composites the FEL. With a setting they always play as HDR10+. (Not on Realtek players, and not from discs yet.)
- 4K AV1 on the box's hardware decoder; **AV1 Dolby Vision** (profile 10) goes out as Dolby Vision on boxes that can
  decode it.
- Automatic refresh-rate switching, seek previews (made in the background), chapters, audio / subtitle panels, an
  INFO panel (the stream, the live Dolby Vision levels – L1 L2 L5 L6 and CM v4.0's L8–L11 –, the audio, the
  subtitle, the chip's temperature and load), and a FEL demo mode on the S928X (split screen: FEL vs. the base
  layer).
- **Frame stepping** on Amlogic boxes: Left / Right steps one frame while paused, exact on Blu-rays too; the number
  keys jump to a tenth of the movie (5: half way, 0: the start).
- Audio delay, subtitle delay.
- **Rewind after a long pause** (off by default): a movie paused for at least 30 seconds to 30 minutes, as you set it,
  goes back 5 to 60 seconds as it plays on.
- **Player bar:** hidden 3 to 30 seconds after the last key, as you set it; a seek shows the bar alone. It can be kept
  within the movie's picture, off the black bars – also those inside a UHD Blu-ray's 16:9 picture.
- **Read-ahead over HTTP:** how far ahead a movie from WebDAV, Jellyfin / Emby or an add-on is read, automatic or 3 to 30
  seconds, for slow lines. From an SMB or NFS share up to 64 MB is read ahead by itself (32 MB on a box with 2 GB of
  memory).
- **A lost connection does not end the movie:** when the NAS or the network drops out, CineFuze looks for the movie for up
  to five minutes and goes on from the same place. (Library movies and episodes over SMB and NFS; not over WebDAV, and
  not for 3D discs, DVDs, Blu-ray menus and add-on streams.)
- **Blu-ray folders and ISO images:** you choose how a disc starts – with its menu in the player's own Blu-ray player
  (HDMV and BD-J; when the main movie starts, CineFuze takes over, over SMB or NFS), or without the menu, straight into
  the main movie in CineFuze; a movie can resume without the menu too. A 3D Blu-ray's Java (BD-J) menu can be played by
  CineFuze itself on S928X / S905X4 boxes (experimental, the [Java
  runtime](https://github.com/djnice/bdj-runtime-android) downloaded once). Without the menu, a disc with several
  film-length playlists (cuts) asks once which one is the movie; decoy playlists are skipped. It starts with the best
  audio track of your language.
- **DVD ISO images and DVD folders (VIDEO_TS):** in CineFuze's own player, with the disc's menu (the remote's arrows
  and OK steer it; MENU brings it back from the chapter list) or straight into the movie, with the resume point; an
  ISO on every box, a folder from an SMB share the box can mount (Dune HD firmware).
- **Audio and subtitle languages:** the languages a movie starts with, a "forced subtitles only" mode as in Kodi, and
  the tracks you switch to are remembered for each movie (each episode); a track picked in an episode is kept for
  the rest of the show. The player's lists can show a **flag** instead of the language's name (Settings → Audio).
- The Dune HD player can be chosen instead: movies and episodes then play in the Dune HD's own player (its OSD), with
  the resume point saved; a disc starts with its menu or in lite mode.
- Favorite scenes: mark the start and end while a movie plays; scene cards and a timeline on the detail page;
  playlists of scenes from any movies, played back to back (a Scenes tab).
- **Skiptro:** a TV episode with its `.skiptro.json` beside it shows "OK: skip the intro" while the intro runs; a
  Jellyfin server's media segments give skip buttons for the recap, the preview and the intro, and "Next episode"
  at the credits.
- **Screensaver while paused:** six animated, OLED-friendly styles (neon flowers, flow, aurora, liquid neon, stardust,
  silk) or a random one; it can also be set as the box's own Android screensaver.
- **HDMI content type** (Amlogic): Cinema while a movie plays, Graphics in the menus, for TVs and projectors that
  switch their picture mode by it.
- A share whose login CineFuze's player is refused with (a Windows PC's account, say) plays through the box's own
  connection to it (Dune HD).
- **Home automation:** open a movie or an episode from outside, read what plays and control it, go to the home page,
  the settings, a genre, a category or a wall (Home Assistant, scripts) – see
  [EXTERNAL-CONTROL.md](EXTERNAL-CONTROL.md).

### Subtitles
- Text subtitles (subtitle files, an MKV's SRT / ASS / WebVTT tracks) are drawn by CineFuze itself over the picture,
  as the Dune HD player draws them, on time to the frame; Blu-ray (PGS) subtitles by libVLC. Color, size (up to
  200 %), background, and their **position** – raised by a percent of the screen's height for scope screens, in the
  settings or while the movie plays; the height can count from the bottom of a letterboxed movie's picture instead of the
  screen's.
- **Forced subtitles:** a forced subtitle of the audio's language comes on by itself, as in Kodi; a Blu-ray track
  whose forced captions are flagged inside the full track gets a "forced captions only" entry of its own. A Blu-ray
  played without its menu shows the forced captions of its first subtitle track by itself while you have picked none.
  On Realtek players too (not on the Zappiti 4K HDR series), from a drive or an SMB share with a login.
- Subtitle files next to the movie (`Movie.hu.srt`, a `Subs` folder) are found by themselves; any file can be loaded
  from the network (SMB) or the box's drives while the movie plays, in its language's usual code page when it is not
  UTF-8.
- **Online subtitles** from the subtitle panel, with no key or login: OpenSubtitles (for your own files the
  subtitles made for that very release first, by the file's hash; for add-on streams by the IMDb id) and, with a
  Hungarian TMDB language, feliratok.eu; with a setting a downloaded subtitle is saved next to the movie as
  `<movie>.<language>.srt`.
- **AI subtitle translation (Gemini):** an English text subtitle translated to your language while the movie plays,
  ahead of the playing position; a free Google AI Studio key is enough (typed, or pasted from a phone by a QR code).
  Lines translated once are kept for the next time.

### Add-ons
- **Stremio add-ons** by their manifest address (Cinemeta, for example): their catalogs as walls with search,
  year and genre pickers; stream add-ons give the sources a title plays from.
- **CineFuze add-on files:** a JSON file that maps a website's own API to catalogs, item pages and streams – logins,
  multi-step streams and Widevine DRM included, no code. How to write one: **[ADDONS.md](ADDONS.md)**.
- A movie an add-on knows by its IMDb id opens on the **movie page**: TMDB's artwork and texts in your language, the
  trailer, extras and cast, and **IMDb's technical specs** (sound mix, aspect ratio, camera, negative, process) in the
  technical card.
- Add-ons are added in Settings → Library → Add-ons (an address, an `smb://` path or a file on the box), each can have
  a tab of its own; adult add-ons ask once before they open. Add-on files can also build catalogs from TMDB's lists.
- **YouTube Music** (CineFuze 1.9.2+): add
  `https://raw.githubusercontent.com/djnice/cinefuze/main/addons/ytmusic.json` in Settings → Library → Add-ons – new album
  releases and album search, the albums played in CineFuze's music player (sound only, no account needed).

### Live TV (IPTV)
- Your provider's **M3U playlist** (URL or file) or **Xtream Codes** login, with its **XMLTV programme guide**.
- Channel list by group with logos and what is on now; now and next with descriptions; favorites.
- Zapping with Up / Down, P+ / P- or the channel number, a now / next bar, audio and subtitle tracks, automatic
  reconnect, refresh-rate and resolution switching.
- **Archive (catch-up):** channels with an archive in the playlist (`tvg-rec`, `catchup`, `catchup-source`) or on
  the Xtream server get an ARCHIVE tag; Right opens the past days' programs, OK plays one from its start, with
  seeking and the next / previous program.
- **Public channels by country:** a country's free-to-air list from [iptv-org](https://github.com/iptv-org/iptv)
  added with a country picker.
- CineFuze contains no channels: it plays the playlist you add, or the iptv-org list you pick.

### Photos and music
- Photo wall with dates and places (EXIF), a full-screen viewer with a map of where the photo was taken
  (small, medium or large).
- A live slideshow rendered on the GPU in five styles – Polaroid, Photo table, Gallery wall, Collage zoom, Memories – with music
  if you like.
- Music: album wall with covers and disc art (MusicBrainz, Cover Art Archive, fanart.tv – or only the files' own tags
  and covers, with a setting), an album page with a spinning record, and a player with four visualizers – bars, ring,
  neon wave and piano lights – and the track's lyrics (embedded in the file or a .lrc beside it, or from lrclib.net if
  you turn it on, only synced ones if you like; synced ones follow the music); FLAC, APE and the usual formats, WavPack
  and DSD (DSF / DFF). On Dune HD boxes music can play at the track's own sample rate; on Zidoo boxes (experimental)
  through the Zidoo's own music engine.

### On the player's firmware
- Firmware without the Dolby Vision FEL module (Dune HD r22 / r24): the kernel module is installed with the first
  FEL movie (it asks once if root access is off, and switches it back off).
- Firmware with the module (Dune HD r25): the firmware brings it itself; CineFuze uses it and installs no FEL module.
  Newer modules come as a Dune HD plugin from [vlc-fel-android](https://github.com/djnice/vlc-fel-android/releases).
- R_volution players are handled the same way.
- The **video processor** (Dune HD with the S928X) has a kernel module of its own, `dvfel_vp`, that comes with CineFuze and
  is loaded beside the FEL module. CineFuze asks about it at the start of a FEL movie – play one once to get the tone
  mapping. On r22 / r24 it is installed once; on r25 CineFuze loads it again at its first start after each restart of
  the player, without asking again. Without it FEL plays as before and the video processor is off.
  Alternatively the *DV video processor (S928X)* plugin of the
  [VLC FEL repository](https://github.com/djnice/vlc-fel-android/releases) loads it at every start of the player, and
  CineFuze asks nothing – handy if you play no FEL movies.
  While a tone-mapped movie plays, CineFuze changes the Dune's HDR and Dolby Vision output settings and puts them back
  after it. If the player loses power in the middle of such a movie, open CineFuze once: it puts them back at its start.
- Zidoo players with an Amlogic chip (Z9X 8K): Dolby Vision FEL plays with the FEL module of Zidoo's own firmware –
  CineFuze installs nothing and needs no root access. Where the firmware does not allow it, a FEL movie plays converted
  to profile 8.1, as before 2.0. The remote's play / pause, fast forward and rewind keys work in the player. No video
  processor there.
- S905X4 (Dune HD r24; r22 not tested): CineFuze installs its S905X4 kernel module with the first FEL movie, the same
  way. 3D MVC plays there on the hardware decoder (from 1.1.2). R_volution's S905X4 players are the same hardware
  and work the same way.
- Dune HD boxes with Homatics firmware (the Dune HD app on Android 14): **no Dolby Vision FEL** (there is no root
  access for the kernel module) and no video processor; everything else plays. The Dune HD app's player can be chosen,
  TrueHD is decoded by the TV / amplifier or by the box (a setting), Dolby Vision movies get black letterbox bars, and
  the refresh rate follows Android's "match content frame rate" setting.
- Zappiti 4K HDR series (Android 6, RTD1295: Zappiti One, Duo, Mini 4K HDR) – experimental: install
  `CineFuze-<version>-zappiti-android6.apk` from the latest release that has one (now
  [2.0.3](https://github.com/djnice/cinefuze/releases/tag/v2.0.3); the main APK needs Android 7). Movies play in the box's own
  Realtek player with frame rate and HDR switching; Blu-ray menus in the box's own navigation or, from a NAS share,
  in CineFuze's player (BD-J too); DVD folders and images with their menus. No Dolby Vision or HDR10+ on this chip
  (they play in HDR10). Tested on a Zappiti Mini 4K HDR.
- Realtek players (Dune HD Real Vision 4K, Zappiti – experimental): movies and streams play in the box's own Realtek
  player, as in the Dune HD player, with CineFuze's controls, tracks, subtitles and resume: Dolby Vision output,
  TrueHD and DTS-HD MA as a bitstream; profile 7 FEL plays without its enhancement layer, as in the Dune HD player. Blu-ray folders and ISO images start with the Dune HD's disc menu
  and the main movie goes on in CineFuze. Frame stepping is not possible there.

## Screenshots

New in 2.0:

| | |
|---|---|
| ![The speakers of a Dolby Atmos track](screenshots/2.0/speakers-atmos.jpg)<br><sub>The speakers on screen: the levels live, and a Dolby Atmos track's objects (the blue balls) where they are in the room</sub> | ![INFO panel with the speakers and the brightness](screenshots/2.0/info-atmos.jpg)<br><sub>The INFO panel with the speakers and the measured brightness: TrueHD Atmos with 13 objects, and an HDR10 scene of about 600 nits fitted to a 100-nit screen</sub> |
| ![Dynamic tone mapping](screenshots/2.0/tone-mapping.jpg)<br><sub>Dynamic tone mapping: the scene's brightness, the target, and the picture controls (INFO twice)</sub> | ![Settings, Picture](screenshots/2.0/settings-picture.jpg)<br><sub>Settings → Picture: the video processor's settings</sub> |

<sub>The box's screen capture leaves out the video plane; the movie frame behind the panels is added from the same file, at about the same moment.</sub>

New in 1.7.2:

![Three rows of small posters in 2.39:1](screenshots/1.7.2/small-posters-scope.jpg)
<sub>Three rows of small posters in the 2.39:1 band of a CinemaScope screen</sub>

| | |
|---|---|
| ![Actor biography](screenshots/1.7.2/actor-biography.jpg)<br><sub>An actor's biography: Up / Down scroll it, the "Movies" button under the photo</sub> | ![Actor's movies](screenshots/1.7.2/actor-movies.jpg)<br><sub>The actor's movies, the ones in your library first; OK opens a movie's page</sub> |

New in 1.4.3:

| | |
|---|---|
| ![Scene playlist](screenshots/1.4.3/scene-playlist.jpg)<br><sub>Favorite scene playlists: scenes of several movies, played back to back or repeated</sub> | ![Add to playlist](screenshots/1.4.3/scenes-add-to-playlist.jpg)<br><sub>A movie's favorite scenes: Add to playlist</sub> |

New in 1.4:

| | |
|---|---|
| ![Home screen](screenshots/1.4/home.jpg)<br><sub>Home screen: the spotlight and Watching</sub> | ![Home screen in 2.39:1](screenshots/1.4/home-scope.jpg)<br><sub>The Home screen in the 2.39:1 band of a scope screen</sub> |
| ![Home screen tiles](screenshots/1.4/home-rows.jpg)<br><sub>Tiles for tabs, categories and genres, with their counts</sub> | ![Category filter](screenshots/1.4/category-4k.jpg)<br><sub>The Category filter: 4K (and 3D) first, then TMDB's genres</sub> |
| ![Identify](screenshots/1.4/identify.jpg)<br><sub>Identify: the focused result's poster and plot – the same title, years apart</sub> | ![Statistics](screenshots/1.4/statistics.jpg)<br><sub>Statistics of the library</sub> |

New in 1.2:

| | |
|---|---|
| ![Add-ons](screenshots/1.2/addons-cinemeta.jpg)<br><sub>Add-ons: a Stremio catalog (Cinemeta) with its chips, search and genre picker</sub> | ![Add-on movie page](screenshots/1.2/addon-movie-page.jpg)<br><sub>An add-on's movie on the movie page, with IMDb's technical specs</sub> |
| ![Own category](screenshots/1.2/own-category.jpg)<br><sub>An own category (Kids) in the top menu, Watching first</sub> | ![Categories only](screenshots/1.2/categories-only.jpg)<br><sub>Categories: a source "categories only", a new source right in the category</sub> |

![Playback with seek preview](screenshots/playback.jpg)
<sub>Playback: chapters, Dolby Vision P7 FEL, the seek preview while scrubbing. (The box's screen capture leaves out
the video plane; the movie frame behind the controls is taken from the same file at the same time.)</sub>

| | |
|---|---|
| ![Detail page](screenshots/detail.jpg)<br><sub>Detail page: title logo, the trailer in a soft-edged window, the technical card (Dolby Vision P7 FEL)</sub> | ![Technical card](screenshots/techinfo.jpg)<br><sub>MaxCLL / MaxFALL and the RPU's L6, the audio tracks with Atmos</sub> |
| ![Favorite scenes](screenshots/scenes.jpg)<br><sub>Favorite scenes: cards, the movie's timeline, play / loop</sub> | ![Extras](screenshots/extras.jpg)<br><sub>Extras: trailers and the soundtrack</sub> |
| ![Cast](screenshots/cast.jpg)<br><sub>Cast biography</sub> | ![TV show](screenshots/tvshow.jpg)<br><sub>TV show: seasons, episode stills, watched marks</sub> |
| ![Full wall](screenshots/layout-wall.jpg)<br><sub>Full wall layout</sub> | ![Large posters](screenshots/layout-large.jpg)<br><sub>Large posters layout</sub> |
| ![2.39:1](screenshots/layout-scope.jpg)<br><sub>Highlight layout for 2.39:1 screens</sub> | ![Settings](screenshots/settings.jpg)<br><sub>Settings</sub> |
| ![Photos](screenshots/photos.jpg)<br><sub>Photo wall with dates and places</sub> | ![Slideshow](screenshots/slideshow.jpg)<br><sub>Slideshow, Polaroid style</sub> |
| ![Album](screenshots/album.jpg)<br><sub>Album page with cover and disc art</sub> | ![Music player](screenshots/music.jpg)<br><sub>Music player with the spectrum visualizer</sub> |
| ![Folders view](screenshots/folders.jpg)<br><sub>Folders view: file names, the library's facts, the preview</sub> | ![Menu tabs](screenshots/menu-tabs.jpg)<br><sub>Choosing the top menu's tabs</sub> |
| ![Full-screen wall](screenshots/1.0-RC3/01-fullscreen-wall.jpg)<br><sub>Full-screen wall</sub> | ![INFO panel](screenshots/1.0-RC3/16-info-panel.jpg)<br><sub>INFO panel: the stream, Dolby Vision, the audio</sub> |

![Piano lights visualizer](screenshots/music-piano.jpg)
<sub>The music player's piano lights visualizer: rainbow silk waves and spikes over a keyboard whose keys light up
with their own frequency band.</sub>

![Live TV](screenshots/live-tv.jpg)
<sub>Live TV: groups, channels with what is on now, now and next. (A public playlist from iptv-org with an
epgshare01 guide; the programme texts are the guide's, in Hungarian.)</sub>

## Requirements
- A Dune HD or R_volution player with an Amlogic S928X or S905X4 (a Dune HD with Dune HD or Homatics firmware), Android
  11 or newer; or a Zidoo player with an Amlogic chip (tested on the Z9X 8K); or a Realtek player (Dune HD Real Vision
  4K, Zappiti – experimental); or a Zappiti 4K HDR series player (Android 6, RTD1295 – experimental, its own APK).
- A 32-bit (armeabi-v7a) userspace.
- Media on a NAS / PC (SMB), a WebDAV, Jellyfin or Emby server, or a drive connected to the box.

## Download
The APK is under [Releases](https://github.com/djnice/cinefuze/releases). Install it like any other APK on the box
(from a USB stick or a network share); a newer APK installs over the old one and keeps the library.

| File | For |
|---|---|
| `CineFuze-2.0.3-armeabi-v7a.apk` | every player but the Zappiti 4K HDR series |
| `CineFuze-2.0.3-zappiti-android6.apk` | the Zappiti 4K HDR series (Android 6: Zappiti One, Duo, Mini 4K HDR) – experimental |

- **Updates (from 1.0):** at its start CineFuze looks for a newer release here and offers it with its changelog;
  Settings → About shows the version and checks by hand. The first time, Android asks you to allow CineFuze to install
  apps.
- CineFuze is a complete player on its own, with its own FEL playback library: VLC FEL is not needed. VLC FEL is a
  separate app (VLC with FEL); the two can be installed side by side, neither needs the other.
- It does not touch the Dune HD firmware's own player. On r25 the Dune HD plugin (`dune_plugin_s928x_dvfel`) loads the
  FEL kernel module at boot; CineFuze uses that module and installs no FEL module of its own, so FEL in the Dune HD
  player works as before. Only the video processor's module is loaded beside it, once you have allowed it. The plugin and
  CineFuze are updated separately: the plugin from the [vlc-fel-android
  releases](https://github.com/djnice/vlc-fel-android/releases) (for the Dune HD player), CineFuze with a newer APK.
- **Home automation:** CineFuze can be opened on an item and controlled from outside (Home Assistant, scripts) –
  see [EXTERNAL-CONTROL.md](EXTERNAL-CONTROL.md).
- CineFuze appears as one more app among the box's apps: start it from there, and the Home button takes you back to
  the Dune HD shell. It does not replace the launcher and has no start-at-boot option of its own.

## Related projects
- [vlc-fel-android](https://github.com/djnice/vlc-fel-android) – the libVLC patches, the `dvfel` kernel module and
  `libdvfelplay` that CineFuze plays Dolby Vision FEL with, the 3D MVC decoding (GPL), and the Dune HD plugin.

## Credits
This product uses the TMDB API but is not endorsed or certified by TMDB. Disc art from fanart.tv, music metadata
from MusicBrainz and the Cover Art Archive, maps © OpenStreetMap contributors. Video playback by VLC (libVLC).
Movie artwork and channel logos in the screenshots belong to their owners.

Dolby, Dolby Vision, Dolby Atmos and Dolby TrueHD are trademarks of Dolby Laboratories; DTS, DTS-HD and DTS:X are
trademarks of DTS, Inc.; Dune HD and R_volution are trademarks of their owners. CineFuze is not affiliated with any
of them.
