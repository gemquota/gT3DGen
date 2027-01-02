# glTF Game Engine — /eng (static build)

Static GitHub Pages export of the glTF Game Engine Muse space, served at
`https://gemquota.github.io/gT3DGen/eng/`. All asset paths are relative, so
it also works from any subpath or a local static server.

## What's here

- `index.html` — entry point (inline loading shell, then the bundle)
- `assets/index-*.js` — minified production bundle (React + Three.js + engine),
  ~1.20MB raw / ~342KB gzip initial download
- `assets/index-*.css` — Tailwind stylesheet
- `assets/{knight,barbarian,mage,rogue,rogue_hooded}-*.glb.b64` — the five
  KayKit character models as **base64 text assets**

Everything is UTF-8 text — no binary files. The GitHub snapshot push accepts
UTF-8 text only, so the KayKit GLBs are not shipped as binary `.glb` files:
each is base64-encoded (76-column wrapped) into a `.glb.b64` text asset. At
runtime the engine fetches `<name>.glb.b64` lazily, only when the KayKit
theme is used and per character nearest-first under a governor budget,
decodes it (`atob` → bytes, `glTF` magic checked) and parses it as the GLB.
Procedural models stand in until a character arrives, beyond the attach
cap/range, or if loading fails. The initial bundle therefore stays ~342KB
gzip; each character adds ~0.75–0.84MB of base64 text (~0.56–0.63MB decoded)
only when actually loaded.

Updated 2027-01-02: gesture grammar rework (1F slash tiers — flick quick /
slide standard / drag heavy at the swipe angle; 2F dodge — flick step, slide
roll, drag high jump; 3F defence — timed tap deflect, hold guard, flick
parry, slide feint, drag shield bash; two-hand chords are horizontal jumps —
dash, lunge, vault), facing-locked attacks (attacking maintains current
direction, never turns you), one visible slicing motion per swipe matching
the swipe angle, joystick inversion fix, combo timing (alternating L/R
flows, same-side repeats pay a reset), coach marks, export capability
matrix, mobile-safe initial profile, loading shell + bundle split.

Updated 2027-01-02 (later same day): gesture start bands — where a gesture
starts on the right side modifies the verb (top third Jump/aerial, middle
Stab/thrust, bottom Squat/low-defence; band locked at touch-start, finger
count still picks the family: 1F slash / 2F dodge / 3F defence / chords
horizontal jumps), tap-to-track target lock (amber marker + HP chip,
camera soft-bias, dodge relative to target, breaks on death/range), and
natural soft auto-target on attack (nearest enemy in range even facing
the wrong way, smooth capped turn + step-in, never a snap; mode
soft/lock-only/off in the Play tab).

Updated 2027-01-02 (band-guide visibility): the three gesture start bands
are visible by default (Clear) — darkened, tinted, hatched at a different
angle per band (45°/0°/−45°), 32px JUMP/STAB/SQUAT watermarks mid-band,
solid white boundary lines, and persistent ⬆ TOP · JUMP / † MID · STAB /
⬇ LOW · SQUAT right-edge labels; the band a gesture starts in lights up
with a ring at the touch point. Band guides Off/Faint/Clear in the Play
tab (an explicit Off from the earlier build carries over).

## Static shim: project persistence

The live space saves projects through server actions backed by a database.
This static build has no server, so the same save/load/delete/list calls are
shimmed onto this browser's **IndexedDB** (database `gt3dgen-eng`, store
`projects`), with the same document validation as the server (format marker,
name 1–80 chars, 2M-char cap). Projects saved by earlier static builds in
`localStorage` (key `gt3dgen-eng-projects-v1`) are migrated into IndexedDB on
first run. Differences, also labelled in the UI:

- Projects are **per-browser/per-device** and are **not synced** anywhere.
- Clearing site data deletes saved projects (and the device backups below).
- Browser storage quotas apply; a full store fails the save with an error
  instead of silently dropping it.
- Use **Export → project JSON** and **World → Import JSON** to move projects
  between devices, or to hand a world package between /mod, /map and /eng.

As in the live space, every Save also writes a device backup to a separate
IndexedDB store (`gltf-engine` / `project-backups`), listed under
World → Device backups, and a one-time nudge offers a portable project JSON
download.

Everything else — world generation, rules, entities, Play mode, gesture
combat, FX, and Godot / Three.js / GLB export — runs entirely client-side,
as in the live space. (The generated Three.js export template imports Three
from a CDN; that is inside the exported project, not a fetch this page
makes.)

## Credits

- HQ characters: [KayKit Adventurers](https://github.com/KayKit-Game-Assets/KayKit-Character-Pack-Adventures-1.0)
  by **Kay Lousberg**, CC0 1.0 — rigged/animated models pruned to the clips
  the engine maps, shipped here as base64 text assets (see above) and
  credited in the UI. Wildlife, props and buildings in that theme are
  procedural.
- Built with Three.js and React (bundled, minified).

## Excluded from this export

Server code and database, saved user projects, `node_modules`, the binary
`.glb` files (superseded by the `.glb.b64` text assets), and the Muse host
SDK chrome. No secrets or tokens are included.
