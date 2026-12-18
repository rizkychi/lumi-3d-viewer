# Lumi 3D Viewer

Static 3D viewer for all 366 Lumi (res 96 data; Lumi data identical in res 97/98),
with the Starcolor simulator. Separate repo from LumiDex — the "View 3D" button
on LumiDex detail pages deep-links here. English UI, consistent with LumiDex.

## Deploy to GitHub Pages
1. Push the contents of this folder to branch `main` of the viewer repo
   (`shots/` is verification screenshots only — safe to delete before pushing).
2. Settings → Pages → Source: Deploy from a branch → `main` / (root).
3. Live at `https://<user>.github.io/<repo>/`.

No build step. three.js is vendored in `vendor/` (no CDN).

## Deep link per Lumi
`https://<user>.github.io/<repo>/#/lumi/<id>` — e.g. Boxmole: `#/lumi/104401`.
IDs match the LumiDex dataset. Optional `?sc=<colorId>:<XCxx>` opens with a
Starcolor applied, e.g. `?sc=1010:XC04#/lumi/131501`.

## Contents
- `index.html` — viewer (search picker, orbit/zoom/pan, animation clips +
  pause/play, auto-rotate, Starcolor panel, English UI).
- `index.json` — 366 Lumi (id, name, types, `xc` = Starcolor availability).
- `models/<id>.json.gz` — per-model data, lazy-loaded on selection
  (per-submesh geometry with own material/texture, bones/bindposes/skin, clips).
- `models_xc/<id>.json.gz` — Starcolor (XC) variant mesh, lazy-loaded only
  when Starcolor is first used for that Lumi (327 files).
- `starcolor_data.js` — colors, heart sets, pattern textures, Prism Mirror pools.
- `vendor/three.module.js` + `three.core.js`.

## Starcolor
Random rolls use the real Prism Mirror pool weights (group 7; the Christmas
pool group 10 adds color 1019 at 1% during Dec 18–Jan 15 and is auto-checked
in that window). Manual picker: 22 colors (1021 unreleased) × 16 patterns.
Only the XC submeshes are recolored; the rest keeps its texture. 39 Lumi have
no XC mesh in the game data (mostly collabs, plus Lupilfer) — the simulator
is disabled with a note for those.

## Size
~165 MB total (models ~74 MB / 366 files, models_xc ~89 MB / 327 files).
The first page load fetches only the index, three.js, Starcolor data and
one model; XC data loads on demand.

## Notes
- 97 Lumi have no animation clips in their bundle (preload/collab) → static
  pose with a note. 8 Lumi have clips but no Idle → first clip is used.
- The toon/Starcolor shader is calibrated against in-game reference videos
  but remains an approximation, not an exact match.
