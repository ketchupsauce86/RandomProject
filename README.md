# RandomProject

## Geometry Dash (`index.html`)

A single-file web build of Geometry Dash, with a small `progress-guard` script
added at the end of the page:

- **Progress always loads.** The original page saved your progress but restored
  it to the wrong folder, so every visit started from scratch (and then
  overwrote the old save). Saves are now put back where the game reads them.
- **Progress is stored twice.** Every save goes to IndexedDB *and* a
  localStorage copy that is written instantly, so closing the tab mid-save,
  a broken copy, or an unavailable database no longer loses anything. The newest
  readable copy is used on start-up.
- **Saves happen more often:** every few seconds during a pause in input, and
  whenever you switch tabs, close the page or move the pointer off it.
- **Everything is unlocked:** every icon for every gamemode (cube, ship, ball,
  UFO, wave, robot, spider, swing, jetpack), both colour sets and glow, trails,
  ship fire, death effects and the Mechanic's items. New players start with it
  all unlocked too.
- **Damaged copies repair themselves.** If one stored copy is missing, older or
  unreadable, it is rewritten from the good one on start-up. Saves are read the
  way the game reads them (up to the first NUL), so a stray byte after the
  data can no longer make a good save look broken.

### Online sections (Search, Featured, Daily, Weekly, Event, Gauntlets, Lists, Map Packs)

The game reaches the Geometry Dash servers through public relay servers. The
original loader gave up as soon as a relay refused a request (403, 404 or an
HTML error page), so most online sections failed even though another relay
would have answered. A small failover layer (the `native-fetch` script at the
top of `<body>` plus the second part of `progress-guard`) now:

- tries every relay until one gives a real answer, and remembers per request
  type which relay works so it goes first next time;
- retries once, after a short pause, any relay that failed in a way that can
  be temporary (network error, timeout, 429 or 5xx);
- downloads custom songs from the newer `geometrydashcontent.b-cdn.net` CDN,
  which the loader did not know about (so song downloads used to go nowhere);
- abandons an attempt only after 20 seconds *without progress*, so a large
  song on a slow connection keeps downloading.

Checked working: typed search and every quick search (Most Downloaded, Most
Liked, Trending, Recent, Magic, Awarded, Sent), Featured, Daily, Weekly, Event,
Gauntlets, Lists, Map Packs, downloading a level, downloading its song, and
playing it. Paths of Power is an offline menu and opens normally.

**Scores and Quests** still show nothing for a player without a Geometry Dash
account: the official server answers "-1" (refused) to the score upload and
quest requests when no account is logged in. Logging in to an account in the
game's settings may make them work (not tested here). Note that the login, like
everything online here, passes through the third-party relay servers.

### Toolbar: Fullscreen and New tab

Move the pointer to the top centre of the game, or tap the small pull-tab
there, to show a little toolbar. It hides itself again after a moment, and
clicks on it never reach the game.

- **Fullscreen** fills the screen with the game. Press it again, or Esc, to
  leave. Where the page isn't allowed to go fullscreen (inside a Google Sites
  embed, for example), the button opens the game in its own tab instead, and
  your first click or tap there goes fullscreen.
- **New tab** opens the game in a new `about:blank` tab. If nothing happens,
  allow pop-ups for the site and try again. An `about:blank` tab has no address
  of its own, so reloading it (F5) leaves it blank: close it and press New tab
  again instead.

### One copy plays at a time

When the game opens in a new tab, the older copy saves, steps aside and shows
"Playing in another tab" with a **Play here instead** button, so two copies can
never overwrite each other's progress.

- Your newest progress moves with you. The new tab receives the old tab's save
  before it starts, and while it plays, each save is copied back to the old
  tab's storage too. Play here instead swaps back with nothing lost.
- This also links a Google Sites embed with the direct link. Browsers give an
  embedded page its own separate storage, so the two would otherwise have
  separate saves.
- If the two saves belong to different players (for example a brand-new embed
  and your real save), the one with more progress (stars, then attempts) is
  kept. The other is not deleted: it is backed up in the `gd_save_backups`
  database.

### Put it on Google Sites

1. Find the page's link on GitHub under **Settings → Pages**. It looks like
   `https://ketchupsauce86.github.io/RandomProject/`. If Pages is off, choose
   **Deploy from a branch**, branch `main`, folder `/ (root)`, press Save and
   wait a minute or two.
2. In Google Sites choose **Insert → Embed**, keep the **By URL** tab, paste the
   link, pick **Whole page** if it asks, and press **Insert**.
3. Drag the embed's corner handles to make it big (a wide 16:9 shape works
   well), then **Publish**.

Instead of step 2 you can use the **Embed code** tab with this, after replacing
the link:

```html
<style>html,body{margin:0;height:100%;overflow:hidden}</style>
<iframe src="https://ketchupsauce86.github.io/RandomProject/"
        style="border:0;width:100%;height:100%;display:block"
        allow="fullscreen; autoplay; gamepad" allowfullscreen></iframe>
```

Google Sites doesn't let embeds go fullscreen, so on the site the Fullscreen
button opens the game in its own tab (see above).

Open `index.html` in a browser; the game data still streams from the pinned
`web-ports/geometry-dash` commit named in the page's `<base href>`.
