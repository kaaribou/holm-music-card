# 🎵 HOLM Music Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
![Version](https://img.shields.io/github/v/release/kaaribou/holm-music-card)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-03a9f4)
![Music Assistant](https://img.shields.io/badge/Music%20Assistant-2.x-8a2be2)

[🇫🇷 Français](README.md) · 🇬🇧 English

**A modern Music Assistant player for Home Assistant: big artwork, colours that follow the music, your library and all your speakers in a single card.**

HOLM Music Card uses **everything [Music Assistant](https://music-assistant.io/) can do**: now playing, queue, full library with search across all your services, radio, podcasts, multiroom… The background and accent colour are **taken from the artwork**, gestures feel natural (swipe to change track, double-tap to add to favourites), and a **mini view** lets you fit it into a bar or a corner of a dashboard.

> ✨ **Zero YAML.** Add the card from the card picker, choose your player, and **every setting is in the visual editor**.

### At a glance

- 🎨 **Now playing**: square artwork or **spinning vinyl**, blurred background and accent colour **extracted from the artwork**, scrolling long titles, interactive progress bar, shuffle, repeat, favourite, volume.
- 🎤 **Lyrics** in the enlarged player, **synced** with the music when Music Assistant provides them (the sung line lights up, tap a line to jump to it).
- ➕ **Add to a playlist** the current track (or a track from the queue), choosing among your editable playlists.
- 👆 **Gestures**: swipe on the artwork = next / previous track, double-tap = favourite ♥.
- 📜 **Queue**: current and upcoming tracks, play a track, move, “play next”, remove, clear the queue, **save as playlist**.
- 📚 **Library**: home (recently played, favourites, recently added), **Discover** (Music Assistant's suggestions), playlists, albums, artists, tracks, radio, podcasts, audiobooks; sorting, favourites filter, album / artist / playlist pages.
- 🔎 **Global search**, in your library **and** on your streaming services.
- ▶️ **Play now, next, add to queue, replace**, or start a **radio mode** (similar tracks).
- 🔊 **Speakers**: switch player, **transfer playback** from one room to another, **group** (multiroom), volume per speaker.
- 🪟 **Mini view**: a compact bar with previous, play / pause, next and **volume** (the slider appears on tap); tapping the title opens the full player in a window.
- 🧭 Used by **[HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card)** for the mini player, the music note and the playing players.
- 🌍 **8 languages**: English, French, German, Spanish, Italian, Dutch, Portuguese and Polish.

| Now playing | Queue | Library | Speakers |
|---|---|---|---|
| ![Now playing](docs/images/lecture.png) | ![Queue](docs/images/file.png) | ![Library](docs/images/bibliotheque.png) | ![Speakers](docs/images/enceintes.png) |

**Mini view**

![Mini view](docs/images/mini.png)

*Screenshots in French — the card follows the language of your Home Assistant profile.*

### 🆕 What's new in 1.7.0

- 🔒 **Security and HACS compliance** (review for inclusion in HACS default):
  - the card **no longer creates an "ingress" session** to connect to the Music Assistant add-on on its own. Everything goes through Home Assistant's **Music Assistant integration**, plus the **optional direct connection** (`ma_url` + `ma_token`) for the full queue and Discover, and `ma_image_url` for library artwork over HTTPS. See [Full queue](#full-queue-direct-connection) and [Artwork](#artwork);
  - speaker icon and state and album year are escaped;
  - a search like "rock & roll" displays correctly in "No results".
- ⚠️ **With the add-on, if you used the full queue, Discover or automatic artwork**: fill in the direct connection in the editor (see below). Now playing and its artwork, the library, search, speakers and the short queue (current and next track) work with nothing to set.

### What's new in 1.6.1

- 🎨 **Accent colour always readable** ([#9](https://github.com/kaaribou/holm-music-card/issues/9), thanks to [@kurtenweb](https://github.com/kurtenweb)): a black, white or grey cover no longer gives an unreadable dark-grey button; the card then keeps your **accent colour**. A very dark cover gives a lightened colour, and the icon on the button (play, chips) turns **dark or white**, whichever reads best. See [Colours](#colours).
- Update: refresh the browser (Ctrl+F5); in the mobile app, reset the frontend cache.

### What's new in 1.6.0

- ↔️ **Browse the rows** of Home and Discover ([#8](https://github.com/kaaribou/holm-music-card/issues/8), idea by LoloHD): small **‹ › arrows**, **mouse drag** on desktop (by finger, nothing changes), and **"See all"** to open a whole row as a vertical grid. **Rows** option (`shelf_layout: grid`) to show everything as a grid. See [Rows](#rows).

### What's new in 1.5.0

- 🧭 **Discover** ([#7](https://github.com/kaaribou/holm-music-card/issues/7), thanks to [@LoloHD](https://github.com/LoloHD)): a new library section brings the rows of Music Assistant's **Discover** page: recently played, recently added albums, smart playlists, trending podcasts… Open and play them like the rest of the library. See [Discover](#discover).
- Podcasts, albums and playlists from a service that aren't in your library now open too (episodes, tracks).
- Card update only: refresh the browser (Ctrl+F5).

### What's new in 1.4.0

- 🔎 **Search when you choose** ([#6](https://github.com/kaaribou/holm-music-card/issues/6)): new **Start the search** option (`search_mode`). *On Enter or the Search button* (`manual`) only queries Music Assistant once you have finished typing, ideal if Spotify or another service makes you wait ("rate limit"). *While typing* (default) now waits for a real pause and at least 2 letters, and never runs the same search twice. See [Search](#search).
- Card update only: refresh your browser (Ctrl+F5).

### What's new in 1.3.1

- 🔎 **Library search works again** ([#5](https://github.com/kaaribou/holm-music-card/issues/5)): the text typed in the search box wasn't passed to Music Assistant, so nothing happened. It now is, in the library as well as with the globe (search all services).
- 🧹 **No more duplicates** in search results when several services return the same item.

### What's new in 1.3.0

- 🌍 **The card speaks 8 languages**: English, French, German, Spanish, Italian, Dutch, Portuguese and Polish, editor included. It follows the language of your Home Assistant profile (English if your language isn't translated yet); the `language` option lets you force one.

---

## Requirements

> [!IMPORTANT]
> This card is a player **for Music Assistant only**. You need:
> - a **[Music Assistant](https://music-assistant.io/) 2.x** server (add-on or container);
> - the **Music Assistant** integration installed in Home Assistant (Settings → Devices & services);
> - **Home Assistant 2025.1** or newer.
>
> The players offered are the `media_player` entities created by the Music Assistant integration.

---

## Installation

### With HACS (recommended)

1. HACS → ⋮ menu → **Custom repositories**.
2. Add `https://github.com/kaaribou/holm-music-card`, category **Dashboard** (*Plugin*).
3. Search for **HOLM Music Card** → **Download**.
4. Reload the page (Ctrl + F5).

### Manually

1. Copy `dist/holm-music-card.js` to `config/www/community/holm-music-card/`.
2. **Settings → Dashboards → ⋮ → Resources → Add**: `/local/community/holm-music-card/holm-music-card.js`, type **JavaScript module**.
3. Reload the page.

---

## Configuration

Add the **HOLM Music** card from the card picker, choose your player: done. Everything else is set in the editor.

| Option | Description | Default |
|---|---|---|
| `language` | Language: `fr`, `en`, `de`, `es`, `it`, `nl`, `pt`, `pl` | the profile's |
| `entity` | Music Assistant player (**required**) | — |
| `mode` | `full` or `mini` (compact bar) | `full` |
| `artwork` | `square` (artwork) or `vinyl` (spinning vinyl) | `square` |
| `start_tab` | Tab on opening: `now`, `queue`, `library`, `speakers` | `now` |
| `dynamic_color` | Colours taken from the artwork | `true` |
| `accent` | Accent colour (if dynamic colours are off or there is no artwork) | `#26c6da` |
| `height` | Height of the full card (px) | `640` |
| `mini_prev` | Mini view: Previous button | `true` |
| `mini_volume` | Mini view: volume control | `true` |
| `library_types` | Library sections: `home`, `discover`, `playlist`, `album`, `artist`, `track`, `radio`, `podcast`, `audiobook` | `home, discover, playlist, album, artist, track, radio` |
| `discover_rows` | **Discover** rows, in order (see [Discover](#discover)) | Music Assistant's |
| `show_players` | **Speakers** tab | `true` |
| `players` | Players offered (empty = all Music Assistant ones) | all |
| `ma_url` / `ma_token` | Optional direct connection to Music Assistant: full queue and Discover (see [Full queue](#full-queue-direct-connection)) | — |
| `ma_image_url` | HTTPS address of Music Assistant artwork, for the library when Home Assistant is opened over HTTPS (see [Artwork](#artwork)) | — |
| `shelf_layout` | Home, Discover and search result rows: `row` (horizontal) or `grid` (2-line grid, then "See all"), see [Rows](#rows) | `row` |
| `search_mode` | Start the search: `auto` (while typing) or `manual` (on Enter or the Search button), see [Search](#search) | `auto` |

---

## Rows

**Home**, **Discover** and search results are shown as rows ("Recently played", "Playlists", "Trending"…) that scroll sideways ([#8](https://github.com/kaaribou/holm-music-card/issues/8)).

![Rows: arrows and "See all"](docs/images/rangees.png)

- **By finger** (phone, tablet): swipe the row left or right.
- **With a mouse** (desktop):
  - the **‹ › arrows** next to the title move one page; they are greyed out at the start or end of the row and only appear when the row is wider than the card;
  - you can also **grab the row** and drag it; a simple click on a cover still opens it.
- **"See all ›"** opens the whole row **as a vertical grid**, like the Playlists view, with the number of items; **Back** returns to Home.

!["See all" (left) and the grid Rows option (right)](docs/images/tout-voir-grille.png)

*On the left, a row opened with "See all"; on the right, the **Rows: Grid** option: each row shows 2 lines of covers, then "See all" for the rest.*

**Home and Discover rows** option (`shelf_layout`) in the editor, Library section: **Horizontal** (default) or **Grid**.

## Search

![Manual search, with the Search button](docs/images/recherche-manuelle.png)

In the **Library** tab, the top field searches your library; the **globe** 🌐 on the right extends the search to all your streaming services (Spotify, Deezer, Qobuz, TuneIn…).

**Start the search** (`search_mode`), in the editor (*Library and speakers* section):

- **While typing** (`auto`, default): the search starts on its own when you pause for about 0.7 s, from 2 letters. **Enter** starts it right away.
- **On Enter or the Search button** (`manual`): nothing is sent while you type; the search starts when you press **Enter** (or the *Search* key of the mobile keyboard) or the **arrow button** shown in the field. One single request per search: choose it if Spotify or another service makes you wait ("rate limit").

In both cases the same search is never run twice in a row, and clearing the field goes straight back to the library.

```yaml
type: custom:holm-music-card
entity: media_player.living_room
search_mode: manual
```

---

## Discover

![The Discover section](docs/images/decouvrir.png)

*Screenshot in French.* In the **Library** tab, the **Discover** 🧭 section (right after *Home*) shows the rows of Music Assistant's **Discover** page, with translated titles:

- **from your library**: in progress, recently played, recently added tracks and albums, random artists and albums, recent favourites, forgotten ("rediscover what you haven't heard in a while"), most played, never or rarely played…;
- **from your services**: smart playlists, trending podcasts, and suggestions from Spotify, Tidal, Qobuz, YouTube Music… depending on what you installed.

Each row scrolls horizontally. A tap opens the album, playlist, artist or podcast (with its episodes); the ▶ button on a cover plays it right away. The search field and the globe 🌐 work as on Home. Suggestions are kept for 5 minutes: reopening the section after that refreshes them.

**Which rows?** By default, the ones Music Assistant shows out of the box on its Discover page. To choose yourself, use **Discover rows** in the editor (*Library and speakers* section), or `discover_rows` in YAML, in the order you want:

```yaml
type: custom:holm-music-card
entity: media_player.living_room
discover_rows: [recently_played, forgotten_albums, random_albums, smart_playlists, itunes-top-podcasts]
```

| Identifier | Row |
|---|---|
| `in_progress` | In progress (started podcasts, audiobooks) |
| `recently_played` | Recently played |
| `recently_added_tracks` / `recently_added_albums` | Recently added tracks / albums |
| `random_artists` / `random_albums` | Random artists / albums |
| `recent_favorite_tracks` | Recently favorited tracks |
| `favorite_playlists` / `favorite_radio` | Favorite playlists / radio stations |
| `recent_artists` / `recent_tracks` | Recent artists / tracks |
| `forgotten_tracks` / `forgotten_albums` / `forgotten_artists` | Forgotten tracks / albums / artists |
| `most_played_tracks` / `most_played_albums` | Most played |
| `never_played_tracks` | Never / rarely played |
| `smart_playlists` | Smart playlists |
| `itunes-top-podcasts` | Trending podcasts |

Rows from a service have their own identifier: type it in the editor field.

> ℹ️ Discover uses the **direct connection** to Music Assistant: fill in **Direct connection to Music Assistant** in the editor (see below). Without a connection, the section says so. If you had already set the library sections, add *Discover* to **Library sections** to see it.

---

## Full queue (direct connection)

With nothing set, the card goes through Home Assistant's **Music Assistant integration**: the queue shows the **current and the next track**.

For the **full queue** (move, play next, remove, clear, save as playlist) and **Discover**, the card can connect directly to Music Assistant, add-on or separate server:

- in the editor, open **Direct connection to Music Assistant (optional)**;
- **Address** (`ma_url`): your Music Assistant server's, for example `http://192.168.1.10:8095`;
- **Token** (`ma_token`): created in Music Assistant → Settings → Profile → Access tokens.

> 🔒 The token is stored in the dashboard configuration: only fill it in on a dashboard reserved for your household.
>
> ⚠️ If Home Assistant is opened over **HTTPS** (remote access, Nabu Casa…), the browser refuses an `http://` address: you need an **HTTPS** address for Music Assistant (a reverse proxy, for example). Otherwise the card keeps the short queue.

---

## Artwork

Music Assistant serves artwork from its own server (for example `http://192.168.1.10:8095/imageproxy/…`). A browser cannot show it when Home Assistant is opened over **HTTPS** or **from outside**.

- **Artwork of the current track** (now playing, mini view, speakers): nothing to do, it goes through Home Assistant.
- **Library, search and full-queue artwork**: it comes from the Music Assistant server. Over HTTP on the local network it shows as is. Over **HTTPS**, in **Artwork (advanced)**, enter the HTTPS address of your Music Assistant server reachable by the browser (`ma_image_url`). Artwork already served over HTTPS by the service (Spotify, fanart.tv…) always shows.

## Colours

With **Colours from the artwork** (`dynamic_color`, on by default), the card takes two colours from the current track's artwork:

- the **background tint**: the gradient behind the player, the average colour of the artwork;
- the **accent colour**: the play button, the progress bar, the artist, the active chips (selected section, badge, "Play" button of item pages, lyrics); it is the most vivid colour of the artwork.

To keep the accent readable on the player's dark background:

- artwork **without a real colour** (black, white, grey) keeps the **card's accent colour** (`accent`, `#26c6da` by default, set in the editor);
- a colour that is **too dark or too light** is brought back to a medium lightness (a burgundy becomes a clear red);
- the **icon on the accent** (▶ of the play button, chip text) is **dark or white**, whichever contrasts best.

Without dynamic colours, the card uses the accent colour everywhere, with the same rule for the icon.

![Accent colours by artwork](docs/images/contraste.png)

*Top to bottom: black artwork (card accent), orange (accent from the artwork, dark icon), dark red (lightened red, white icon), white (card accent).*

---

## Use with HOLM Navbar Card

**[HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card)** uses this player for:

- the **mini player** above the navigation bar;
- the animated **music note** on a tab when a player is playing;
- the **“Playing now”** panel on long press (one mini player per speaker).

👉 If you use these bar features, **HOLM Music Card must be installed**.

![Playing players in the bar](docs/images/navbar-lecteurs.png)

---

## YAML examples

```yaml
# Full player
type: custom:holm-music-card
entity: media_player.living_room
artwork: vinyl
height: 680
```

```yaml
# Mini view
type: custom:holm-music-card
entity: media_player.living_room
mode: mini
```

```yaml
# Custom library, limited players
type: custom:holm-music-card
entity: media_player.living_room
start_tab: library
library_types: [home, playlist, album, radio, podcast]
players: [media_player.living_room, media_player.kitchen, media_player.office]
```

---

## FAQ / troubleshooting

| Problem | Solution |
|---|---|
| No player offered in the editor | The **Music Assistant** integration must be installed in Home Assistant; only its players are offered. |
| The queue only shows 2 tracks | Fill in the direct connection (Music Assistant address and token); over HTTPS the address must be HTTPS. |
| Typing in the library search does nothing | Fixed in 1.3.1: update the card and reload the page (Ctrl + F5). With `search_mode: manual`, press Enter or the arrow. |
| Spotify (or another service) makes you wait, "rate limit" in the Music Assistant logs | Set **Start the search** to *On Enter or the Search button* (`search_mode: manual`): one request per search. |
| The library is empty | Check that Music Assistant has synced your services (in the Music Assistant interface). |
| Favourite doesn't work | The track must come from a service that accepts favourites; with the direct connection, adding goes through Music Assistant. |
| No library artwork (empty squares) | Home Assistant is opened over HTTPS: set `ma_image_url` (see [Artwork](#artwork)). |
| The card is not in my language | Set `language` in the card, or open an issue to suggest a translation. |
| The new version doesn't show | Clear the cache (Ctrl + F5, or “Reload resources” in the mobile app). |

> Music Assistant is an independent project ([music-assistant.io](https://music-assistant.io/)).

---

## Say thanks?

Like the player? You can buy me a beer 🍺

[![Buy me a beer](https://img.shields.io/badge/Buy_me_a_beer-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/kaaribou)

---

## License

Code: **MIT** license — © kaaribou. See the [CHANGELOG](CHANGELOG.md) (in French).

Part of **HOLM — Home Orchestration & Living Management**: smart management and orchestration of the home.

Other projects: [Volets HOLM](https://github.com/kaaribou/volets-holm) · [Climat HOLM](https://github.com/kaaribou/climat-holm) · [Carburant HOLM](https://github.com/kaaribou/carburant-holm) · [Commandes à la maison HOLM](https://github.com/kaaribou/commandes-holm) · [HOLM LaMetric](https://github.com/kaaribou/lametric-holm) · [HOLM My Menu](https://github.com/kaaribou/holm-mymenu) · [HOLM Lektrico](https://github.com/kaaribou/lektrico-holm) · [HOLM GitHub](https://github.com/kaaribou/github-holm) · [HOLM Cars](https://github.com/kaaribou/holm-cars) · [HOLM HP/HC](https://github.com/kaaribou/holm-tarif) · [HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card) · [HOLM Climate Card](https://github.com/kaaribou/climate-card-holm) · [HOLM Sentinel Card](https://github.com/kaaribou/holm-sentinel-card) · [HOLM Security Card](https://github.com/kaaribou/holm-security-card) · [HOLM Recordings Card](https://github.com/kaaribou/holm-recordings-card) · [HOLM Covers Card](https://github.com/kaaribou/holm-covers-card) · [HOLM Runtime Card](https://github.com/kaaribou/holm-runtime-card) · [HOLM Power Flow Card](https://github.com/kaaribou/holm-power-flow-card) · [HOLM Energy Cards](https://github.com/kaaribou/holm-energy-cards) · [HOLM Radiator Card](https://github.com/kaaribou/holm-radiator-card) · [HOLM Floor Card](https://github.com/kaaribou/holm-floor-card) · [HOLM Ecojoko Card](https://github.com/kaaribou/holm-ecojoko-card) · [HOLM Smoke Card](https://github.com/kaaribou/holm-smoke-card) · [HOLM Family Card](https://github.com/kaaribou/holm-family-card) · [HOLM Live Power Card](https://github.com/kaaribou/holm-live-power-card) · [HOLM Solar Optimizer Card](https://github.com/kaaribou/holm-solar-optimizer-card) · [HOLM Govee Light Card](https://github.com/kaaribou/holm-govee-light-card) · [HOLM Leapmotor Card](https://github.com/kaaribou/holm-leapmotor-card). · [HOLM Bins](https://github.com/kaaribou/holm-bins) · [HOLM FX](https://github.com/kaaribou/holm-fx-card) · [HOLM Theme Editor](https://github.com/kaaribou/holm-theme)
