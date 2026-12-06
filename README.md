# Inverted

A 3D zero-gravity shooter that runs in the browser. You and 100 bots float inside a huge white box full of floating blocks. Swim through the air, propel yourself into fights, and when the lights flash red, gravity flips and everyone slams onto the ceiling to fight upside down. Red flying blocks zoom around the box and knock out anyone they touch, blue booster pads launch you across it, and every gun has infinite ammo. Last one floating wins, and every elimination heals you and adds shield. You start every match with the Mirror Fractal Guns and the Bouncer Ball. Vending machines on the floor and ceiling sell an RPG (5 elims), a Grenade Launcher vest (10 elims), the Mirror Fractal Guns (15 elims, two golden pistols that shoot bouncing light) and the Bouncer Ball armour (20 elims, Q to bounce around the box for 5 seconds, 1 minute to recharge) for the elims you have earned. They also sell a Paintball Gun (10 elims): full-auto paintballs in bright colours that splat on the walls and blocks.

**Play online:** https://ketchupsauce86.github.io/RandomProject/ (updates automatically about a minute after `main` changes; hard refresh with Ctrl+Shift+R to get the newest version).

**Storm Island**, the original battle royale, is back as a second mode (pick it on the home screen). Drop out of a neon private jet over a Glitched island, skydive, open your glider, loot chests for weapons and potions, and stay ahead of the storm as it closes in. 100 bots, last one standing wins.

**Geometry Dash** lives alongside it at https://ketchupsauce86.github.io/RandomProject/geometry-dash.html (see `GEOMETRY_DASH.md`).

Needs a keyboard and mouse. The **Armory** button shows every gun design, and its **Pickaxes** tab shows 100 pickaxes in 3D across ten themed sets. Most of them have been reforged into real weapons (dual blades, greatswords, reaper scythes, spears, battle axes and twin daggers) that keep their set's look, Christmas set included. The **Emote Lab** button (or the Locker's **Emotes** tab) plays every emote on your skin: drag to see it from any angle, scroll to zoom, pause, scrub and slow it down, and pick your quick emote for B. The 26 emotes made from the free Quaternius and Kenney packs bring their own props, like a rollercoaster, boxing gloves, a pogo stick and a royal throne. Open the **Locker** to equip a pickaxe or one of 68 skins in eight themes: Heroes & Villains, Anime, April Fools, Independence Day, August, Fall, Halloween and Christmas (Santa, Rudolph, Frosty, Krampus and more). Each one has its own body and 3D gear like capes, hats, hair, wings and halos, and a few bring something extra: a propeller beanie that spins, a firecracker with a lit fuse, a turkey's tail fan and a shark hood you peek out of. The bots wear them too. The Locker's **Sidekicks** tab has 133 original little companions in eleven themes (Pets, Aliens, Lab Creations, Bots & Drones, Deep Blue, Mythic, Spooky, Bugs & Critters, Elementals, Sweets & Snacks and Inverted), all built from three.js shapes in `sidekicks.js`. Your sidekick follows you into both modes: walkers trot beside your feet, flyers float by your shoulder, and they all blink, look around and cheer when you get an elimination. Turn on **Random each match** in the Locker to get a surprise pickaxe, skin or sidekick every match.

## Controls

| Key | Action |
| --- | --- |
| WASD | Swim toward where you look |
| Mouse | Look |
| Space / C | Swim up / down (Space jumps off the ceiling); on Storm Island: jump, leave the jet, open your glider |
| Shift | Propel forward fast (uses the stamina bar); sprint on the ceiling |
| C (on the ground) | Crouch (on Storm Island and on the ceiling) |
| Ctrl while sprinting | Slide |
| Left click | Shoot, swing pickaxe, drink a potion |
| Right click | Aim down sights |
| 1–9 / wheel | Switch slots |
| E | Use a vending machine; open a chest on Storm Island |
| Q | Bouncer Ball |
| R | Reload MF Guns |
| B | Emote (tap: the last one; hold: the emote wheel, move the mouse and let go; scroll for the second page) |

## Code

The game is written in **TypeScript** in `src/`, and bundled into `game.js`, which `index.html` loads. `game.js` is committed so GitHub Pages can serve the game as plain files, so rebuild it whenever you change `src/`:

```
npm install        # once: TypeScript and esbuild
npm run check      # type-check src/
npm run build      # bundle src/ into game.js
npm run watch      # rebuild on every save while you work
```

Other files:

- `skins.js`: the skins (`window.SKINS`).
- `pickaxes.js`: the pickaxes (`window.PICKAXES`).
- `ui.js`: the home screen polish: version badge, What's new list, a GLSL glitch-light layer and GSAP motion.
- `soldier.js`: the character rig, packed as base64 glTF.
- `moves.js`: the walk, sprint, crouch walk and swim (CC0, from Quaternius) and Kash's slide made in Blender, retargeted onto the rig by `tools/retarget_moves.py`.
- `packmoves.js`: whole-body emotes from the CC0 Quaternius and Kenney animation packs (`tools/pack_export_blender.py`, then `tools/retarget_moves.py`; see `CREDITS.md`).
- `version.js`: the version badge (see below).
- `news.js`: the News panel's announcements and the chapters its update log is grouped into.
- `sounds/` and `sounds.js`: recorded sound effects that replace synthesized ones (see below).

## Sounds

Every sound starts out synthesized in code (the `BANK` list in `src/game.ts`), and any of them can be swapped for a real recording. Put the file in `sounds/`, named after the bank sound it replaces, with a take number if you have several versions (the game picks one at random each time):

```
sounds/pistol-1.ogg   sounds/pistol-2.ogg   sounds/boom-1.ogg
```

Then list it for the game (no rebuild of `game.js` needed):

```
python3 tools/sound_manifest.py
```

This rewrites `sounds.js`. Recordings still get the game's 3D panning, distance muffling, reverb and random pitch, and are levelled to match the synth mix. If a file is missing or can't be decoded, the synthesized version plays instead. Use `.ogg` or `.mp3`, keep each file short and small, only use sounds you're allowed to share (CC0 is easiest), and credit them in `sounds/CREDITS.md`.

## Version

The version badge in the top-right corner of the home screen opens the **News** panel: announcements from `news.js`, then every release grouped into chapters, and the pause screen shows the version too. Every merged pull request is one release (v1.13.0 is the 13th). Before opening a pull request, stamp the next version:

```
python3 tools/stamp_version.py --next "Short title of this release"
```

This rewrites `version.js` from the game's git history.

## Built with

TypeScript, HTML and CSS, GLSL shaders (the glitch light on the home screen in `ui.js`), and Python (the version stamper). Libraries: three.js r128 for the 3D world (with its GLTFLoader and SkeletonUtils, loaded from cdnjs and jsDelivr) and GSAP for the home screen motion. esbuild bundles the TypeScript.

Most sound is synthesized live in the browser with the Web Audio API, with a few CC0 recordings from Kenney in `sounds/`. Each gun has its own layered shot, plus reload steps, distant echoes and bullet whizzes. Sounds in the world are panned left and right, muffled with distance, and arrive later from far away. When your health drops to 35 or below you hear your heartbeat, faster and louder the lower it gets. The home screen and pause screen have a volume slider.

Characters use the Soldier model and its Idle, Walk, Run and T-Pose motion-capture clips from the three.js examples (animations from Mixamo), packed into `soldier.js`. Thirteen emotes are CC0 animations from Quaternius (Universal Animation Library) and Kenney (Animated Characters), retargeted onto the same rig; credits are in `CREDITS.md`. Swimming, propelling, aiming, recoil and drinking are layered on top live, with two-bone inverse kinematics for the arms and legs.

**Graphics, parkour, building and stations (v1.72).** `src/gfx.ts` adds glow, soft corner shading, colour grading and edge smoothing with a Low to Ultra setting. Particles are moved by `c/particles.c`, compiled to WebAssembly with `tools/build_wasm.sh` into `particles.wasm.js`. Hurdle and climb by running or jumping at things, Z crawls, V dodge rolls, G builds. E uses campfires, workbenches, spell shrines and hover karts; there are parkour courses too. These moves use the Quaternius clips from `packmoves.js`.
