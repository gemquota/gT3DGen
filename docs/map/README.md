# glTF World Gen X — `/map` (static build)

Static GitHub Pages export of the Muse space **glTF World Gen X**
(surreal procedural world generator), served at
https://gemquota.github.io/gT3DGen/map/ with relative asset paths.
Entry: `index.html`; bundle: `assets/index-*.js` + `assets/index-*.css`
(minified, ~1.0 MB total). No server, no account, no user data shipped.

## Persistence differs from the Muse space (honest label)

In the Muse space, saved worlds and Viewfinder photos are server actions
backed by a database + blob storage. This static build replaces them with
an in-browser shim (`api` in the bundle): worlds and photos are stored in
**IndexedDB on this origin/device only** (localStorage fallback if IndexedDB
is unavailable, where photos may hit the ~5 MB quota). Nothing syncs with
the Muse space or other devices, and clearing site data deletes saves.
The Save and Photo tabs say this in-app. Everything else — generation,
collections, presets, Lab mechanics, GLB / World Package v1 / heightmap /
world-JSON export — runs entirely client-side as in the space.

## Inspiration provenance

Experimental-mechanic ports (Lab tab + presets) are based on research into
Scanner Sombre, The Unfinished Swan, Proteus, Manifold Garden,
Antichamber, There Was the Moon, A Lullaby of Colors, Periphery Synthetic,
Mirror Drop, Glitchphobia, Hyperbolica, Superliminal and Viewfinder.
Identity corrections applied to preset names/blurbs:

- "Lullaby of Colors" is *A Lullaby of Colors* (andyman404, 2018) —
  procedural psychedelic fly-through, breathing colour cylinders, sphere
  portals, synesthesia. https://store.steampowered.com/app/992960/A_Lullaby_of_Colors_VR/
- Periphery Synthetic (shiftBacktick, 2024) is an accessible nonviolent
  metroidvania / interactive EP with fully synthesized audio, echolocation
  and terrain sonification — not dream-periphery rendering.
  https://shiftbacktick.io/all/periphery-synthetic-ep.html
  https://periphery-synthetic-ep.shiftbacktick.io/manual.html
- Mirror Drop (Ian Lilley, 2018) is analytic ray-traced primitives with
  extreme reflection/refraction/fisheye, not kaleidoscope symmetry.
  https://www.gamedeveloper.com/business/road-to-the-igf-ian-lilley-s-i-mirror-drop-i-
- "Glitchophobia" is *Glitchphobia* (Apply Damage): 2018 Epic MegaJam
  prototype; full version listed Q4 2026, mechanics beyond the
  designed-glitch premise undocumented — port is generic glitch systems,
  labelled as such. https://store.steampowered.com/app/1300880/Glitchphobia/
- There Was the Moon (Ben Lapid, 2020): eternal night, fixed moon, luminous
  brutalist monument, light logic puzzles.
  https://adventuregamers.com/games/there-was-the-moon

These are inspiration/mechanic ports, not affiliated with or endorsed by
those games' creators; no assets from them are included.

## Bundled libraries

- three.js (MIT) — rendering
- React / ReactDOM (MIT)
- TanStack Query (MIT)
- Tailwind CSS (MIT) — compiled into the CSS bundle

No binary assets are shipped; all files are UTF-8 text.
