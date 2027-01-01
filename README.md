# gT3DGen

glTF Model Editor & World Generation Webapp by Muse.

Three tools, one pipeline — model it, generate the world, play it:

| Path | App | What it does |
| --- | --- | --- |
| [`/mod`](https://gemquota.github.io/gT3DGen/mod/) | glTF Model Editor | View, edit, generate and export glTF models; free model library; procedural multi-biome world generation with settlements, roads and rivers |
| [`/eng`](https://gemquota.github.io/gT3DGen/eng/) | glTF Game Engine | Generic game sandbox: import generated worlds, populate with spawner rules, hand-tweak entities, play, export to Godot / Three.js / GLB |
| [`/map`](https://gemquota.github.io/gT3DGen/map/) | glTF World Gen X | Surreal world generation: geometry warp, infinite tiling, perspective FX, photo portals, experimental modes |

Landing page: https://gemquota.github.io/gT3DGen/

## Static builds

`docs/` contains static GitHub Pages builds of each app (`docs/mod/`, `docs/eng/`, `docs/map/`).
Where the original apps used a server-backed library (saved models, projects, worlds, photos),
these static builds store data locally in the browser instead; each app labels this where it applies.
No user data is included in this repository.

## Credits and licences

- KayKit Adventurers character models by Kay Lousberg (CC0), used in the Game Engine HQ theme.
- Free model library sources in the Model Editor retain their original licences and attribution in-app
  (including Poly Haven CC0 and other CC0 collections).
- Built with Three.js and Muse.
