# glTF Model Editor — `/mod`

Static GitHub Pages build of the glTF Editor (model editor + world
generator + free model library), served at
<https://gemquota.github.io/gT3DGen/mod/> with relative asset paths.

## What differs from the Muse space

- **Saved library is browser-local.** The live space stores saved models
  server-side. This static build has no server, so the same
  list/save/tags/delete actions run against **IndexedDB in your
  browser** (`gt3dgen-mod-library`). Saved models persist per
  browser/device only, are never uploaded, and do not sync with the
  Muse space. Clearing site data deletes them; download GLBs you want
  to keep. If IndexedDB is unavailable (e.g. some private modes), the
  library falls back to in-memory for the session.
- Everything else runs client-side as in the space: editing, procedural
  generators, world generation (including world-package JSON export for
  the Game Engine at `/eng`), and GLB/glTF download.
- External services are called directly from your browser, same as the
  space: free model catalogs (Mint, Poly Haven, Shooter Asset Library,
  Khronos samples), Poly Pizza (your own free API key, kept in
  localStorage), AI generation via Hugging Face Spaces (TRELLIS.2,
  Hunyuan3D-2.1; optional HF token kept in localStorage), and
  Pollinations for reference images/textures. Their availability,
  quotas and licences apply.

## Licences & attribution

Model catalogs keep their per-model licence/author labels in the UI —
check them before shipping anything:

- Mint free low-poly collection (Kenney + Quaternius) — CC0.
- Poly Haven — CC0.
- Shooter Asset Library (Kenney + Quaternius packs) — CC0.
- Khronos glTF Sample Assets — per-model licences.
- Poly Pizza — CC0/CC-BY per model; CC-BY requires author credit.
- Kenney, Quaternius, KayKit — CC0 (most packs).
- TRELLIS.2 — MIT. Hunyuan3D-2.1 — Tencent Community licence
  (excludes EU/UK/Korea, MAU cap); badge shown in the UI.

Bundled libraries: React, three.js, TanStack Query, lucide-react,
Tailwind CSS (MIT).
