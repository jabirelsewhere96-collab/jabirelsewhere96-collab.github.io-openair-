# Openair: free music streaming website

**Live site: <https://jabirelsewhere96-collab.github.io/jabirelsewhere96-collab.github.io-openair-/>**

Openair is a music streaming web app with no account, no ads and no paywall. It has two parts:

- **Free music**: about 77,000 albums from the
  [Netlabels collection](https://archive.org/details/netlabels) on the Internet Archive. Independent
  labels publish these under Creative Commons and other free licenses, so every song can be
  streamed in full, legally.
- **Malayalam**: the top Malayalam songs and albums from Apple Music India, with search by film,
  singer or composer. These songs are copyrighted, so they play as Apple's **official 30-second
  previews**. A **Full song** button opens the complete track on Spotify, YouTube or JioSaavn.

It's a static site: plain HTML, CSS and JavaScript with no build step, no server and no API keys.

| Desktop | Phone |
| --- | --- |
| ![Openair's Malayalam page on a desktop browser](screenshot.jpg) | ![Openair's home page on a phone](screenshot-mobile.jpg) |

## Features

- **Home** has time-of-day greetings, "Top Malayalam albums", "Trending this week", "All-time favorites" and genre rows
- **Malayalam** page with Apple Music India's top 100 songs and albums, artist shortcuts and search
  (Apple allows about 20 searches a minute per visitor, so search runs only when you press Search)
- **Search** across albums, artists and genres, plus a "Browse all" genre grid
- **Genre pages** can be sorted by most played, trending or newest, with "Load more"
- **Album pages** show the cover, tracklist, license badge, tags, description and "More by this artist"
- **Artist pages** list all of an artist's releases
- **Player** with play/pause, next/previous, seek, volume, mute, shuffle, and repeat (off/all/one)
- **Queue** with Play next, Add to queue, jump to a song, remove a song and clear
- **Liked Songs** and **playlists** (create, rename, delete, add and remove songs)
- **Recently played**, and your last queue and position come back after a page reload
- **Full-screen "Now playing" view**
- **Lock-screen and media-key controls** via the Media Session API
- **Light/dark theme** that follows the system and can be toggled
- **Mobile layout** with a bottom tab bar and mini-player; on desktop, a sidebar and queue panel
- **Keyboard shortcuts**: `Space` play/pause, `←/→` seek, `Shift+←/→` previous/next,
  `Shift+↑/↓` volume, `M` mute, `L` like, `Q` queue, `/` search
- Right-click any song for its menu

Likes, playlists and history are saved in the visitor's browser (`localStorage`) and never leave
it. There are no ads, cookies or trackers. To play music, the browser loads songs and covers from
archive.org and itunes.apple.com, and the font from Google Fonts.

## Run it locally

Any static file server works. From this folder:

```bash
python3 -m http.server 8080
```

Then open <http://localhost:8080>.

(Opening `index.html` straight from disk won't work, because browsers block ES modules on `file://`.)

## How it's deployed

This repo publishes itself to GitHub Pages with GitHub Actions
(`.github/workflows/pages.yml`). Every push to `main` updates the live site in about a minute.
You can watch each deploy in the repo's **Actions** tab.

One-time setup, already done for this repo: *Settings → Pages → Source: **GitHub Actions***.

Other free hosts also work, because there's no build step: on **Netlify** or **Cloudflare Pages**,
connect the repo with no build command and `/` as the publish directory.

The app uses hash URLs (`#/album/...`), so you don't need any server rewrite rules.

## Project structure

```
index.html        App shell: sidebar, top bar, player bar, now-playing view, icon sprite
css/styles.css    All styling: theme tokens, layout, components, mobile breakpoints
js/api.js         Internet Archive client: search, album and track parsing, genres, licenses
js/apple.js       Malayalam music from Apple's iTunes catalog: charts, search, albums, previews
js/player.js      Audio engine: queue, shuffle, repeat, media session, session restore
js/store.js       Persistent state: likes, playlists, history, settings
js/app.js         Router, pages, menus, dialogs and player UI
og-image.png      Link-preview image for WhatsApp, Facebook, X and Telegram (1200×630)
apple-touch-icon.png  Icon used when the site is added to a phone's home screen
.github/workflows/pages.yml  Deploys the site to GitHub Pages on every push to main
```

## Customizing

- **Name and colors**: change "Openair" in `index.html` and `js/app.js`. Colors are CSS variables
  at the top of `css/styles.css` (`--accent`, `--bg`, `--panel`, …).
- **Web address**: if you rename the repo or add a custom domain, update the `canonical`,
  `og:url`, `og:image` and `twitter:image` URLs at the top of `index.html`, so link previews keep working.
- **Malayalam artists**: edit `ML_ARTISTS` in `js/apple.js`.
- **Genres**: edit the `GENRES` list in `js/api.js`. Each genre is just an Internet Archive subject query.
- **Home rows**: edit `HOME_SHELVES` in `js/app.js`.
- **Catalog filter**: `BASE_QUERY` in `js/api.js` controls what counts as music. It currently
  excludes spoken word, podcasts and label discography dumps.

## Licensing and credits

- **Free albums**: each album page shows its license (e.g. *CC BY-NC-SA 3.0*) and links to its
  source page on archive.org. Streaming and linking are fine under these licenses. Many are
  **NonCommercial**, so if you add ads or a paywall, first filter the catalog to licenses that
  allow commercial use.
- **Malayalam songs** are © their labels. Openair only plays the 30-second previews and artwork
  that Apple publishes to promote them, credits Apple Music and links back to it. Don't host or
  download full copyrighted songs. Check Apple's terms before running ads next to the previews.
- Openair isn't affiliated with the Internet Archive, Apple, Spotify, YouTube or JioSaavn. Please
  keep the source links, and consider [donating to the Internet Archive](https://archive.org/donate)
  if your site gets real traffic.
- **Openair's own code** has no license file yet, so by default others may not reuse it. Add a
  `LICENSE` file (MIT is a common choice) if you want people to be able to.

## Ideas for next steps

- User accounts with cloud sync for playlists (e.g. Supabase or Firebase)
- Let artists upload their own music (needs storage plus a backend)
- Make it an installable PWA with offline caching for liked songs
- Add other free catalogs, e.g. Jamendo (needs a free API key)
