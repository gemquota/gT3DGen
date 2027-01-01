# glTF Game Engine — /eng (static build)

Static GitHub Pages export of the glTF Game Engine Muse space, served at
`https://gemquota.github.io/gT3DGen/eng/`. All asset paths are relative, so
it also works from any subpath or a local static server.

## What's here

- `index.html` — entry point
- `assets/index-*.js` — minified production bundle (React + Three.js + engine)
- `assets/index-*.css` — Tailwind stylesheet

Everything is UTF-8 text. The five KayKit character models are embedded in
the JS bundle as base64 (pruned GLBs), so there are no binary files and no
runtime model fetches.

Updated 2027-01-02: facing-locked attacks (attacking maintains current
direction, never turns you), one visible slicing motion per swipe matching
the swipe angle; joystick inversion fix, sword directional swipe combo
(alternating L/R flows, same-side repeats pay a reset), tap lunge.

## Static shim: project persistence

The live space saves projects through server actions backed by a database.
This static build has no server, so the same save/load/delete/list calls are
shimmed onto this browser's `localStorage` (key `gt3dgen-eng-projects-v1`),
with the same document validation as the server (format marker, name limits,
2M-char cap). Differences, also labelled in the UI:

- Projects are **per-browser/per-device** and are **not synced** anywhere.
- Clearing site data deletes saved projects.
- Browser storage quotas apply; a full store fails the save with an error
  instead of silently dropping it.
- Use **Export → project JSON** and **World → Import JSON** to move projects
  between devices, or to hand a world package between /mod, /map and /eng.

Everything else — world generation, rules, entities, Play mode, FX, and
Godot / Three.js / GLB export — runs entirely client-side, as in the live
space. (The generated Three.js export template imports Three from a CDN;
that is inside the exported project, not a fetch this page makes.)

## Credits

- HQ characters: [KayKit Adventurers](https://github.com/KayKit-Game-Assets/KayKit-Character-Pack-Adventures-1.0)
  by **Kay Lousberg**, CC0 1.0 — rigged/animated models pruned to the clips
  the engine maps and embedded base64. Wildlife, props and buildings in that
  theme are procedural.
- Built with Three.js and React (bundled, minified).

## Excluded from this export

Server code and database, saved user projects, `node_modules`, the source
`.glb` files (superseded by the embedded base64 copies), and the Muse host
SDK chrome. No secrets or tokens are included.
