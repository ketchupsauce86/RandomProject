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

Open `index.html` in a browser; the game data still streams from the pinned
`web-ports/geometry-dash` commit named in the page's `<base href>`.
