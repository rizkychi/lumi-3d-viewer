# Lumi 3D Viewer

Interactive 3D viewer for all 366 Lumi from Lumi Master (res 96 bundles):
original models with skeleton animation, soft card-style shading, and a
Starcolor simulator with the real Prism Mirror pools.

## Use

- Search any Lumi by name or ID in the picker at the bottom.
- Drag to rotate, scroll/pinch to zoom, right-drag/two fingers to pan.
- Pick an animation clip, pause/play, toggle auto-rotate or wireframe.
- **Starcolor** opens the simulator: random rolls use the in-game Prism
  Mirror weights (Dec 18 – Jan 15 the Christmas pool applies, color 1019
  at 1%), or pick any of the 22 colors × 16 patterns manually.

Deep links open a Lumi directly, optionally with a Starcolor selection:

```
#/lumi/100101                  Capy
#/lumi/131501?sc=1019:XC04     Ennefox, Christmas color, triangle pattern
```

## Data notes

- `index.json` lists all 366 Lumi (id, name, types, Starcolor flag).
- `models/<id>.json.gz` is fetched lazily per Lumi; nothing heavy loads
  up front.
- 327 Lumi have a Starcolor (XC) variant in `models_xc/<id>.json.gz`.
  The other 39 have no Starcolor part in the game data, so the simulator
  is disabled for them.
- 97 Lumi ship without animation clips in their bundle and are shown in
  a static pose.

## Deploy

Static site, no build step. Push this folder to a repo and enable
GitHub Pages (Deploy from a branch → `main` / root).

To run locally, serve the folder over HTTP (model files are fetched, so
`file://` will not work):

```
python3 -m http.server 8000
```
