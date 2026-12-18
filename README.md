# Lumi 3D Viewer

Viewer 3D statis untuk semua 366 Lumi (data res 96; Lumi data identik di res 97/98).
Repo terpisah dari LumiDex — tombol "lihat full 3D" di LumiDex nantinya menaut ke sini.

## Deploy ke GitHub Pages
1. Buat repo baru (mis. `lumi-3d-viewer`), push seluruh isi folder ini ke branch `main`.
   Folder `shots/` hanya screenshot verifikasi — boleh dihapus sebelum push.
2. Settings → Pages → Source: Deploy from a branch → `main` / (root).
3. Situs live di `https://<user>.github.io/<repo>/`.

Tidak ada build step. three.js sudah vendored di `vendor/` (tanpa CDN).

## Deep link per Lumi
`https://<user>.github.io/<repo>/#/lumi/<id>` — contoh Boxmole: `#/lumi/104401`.
ID sama dengan dataset LumiDex, jadi tombol di halaman detail tinggal
`viewerBase + '#/lumi/' + lumi.id`.

## Isi
- `index.html` — viewer (picker pencarian nama/ID, orbit/zoom/pan, klip animasi
  + jeda/putar, putar otomatis, UI Bahasa Indonesia).
- `index.json` — daftar 366 Lumi (id, nama, tipe).
- `models/<id>.json.gz` — data per model, dimuat lazy saat dipilih saja
  (geometri per submesh + material/tekstur sendiri, tulang/bindpose/skin, klip).
- `vendor/three.module.js` + `three.core.js`.

## Ukuran
Total proyek ±76 MB (models ±73 MB untuk 366 file; median ±174 KB per model,
terbesar ±1,3 MB). Halaman awal hanya memuat index + three.js + 1 model.

## Catatan
- 97 Lumi bundle-nya tanpa klip animasi (preload/collab) → tampil pose diam,
  picker animasi nonaktif dengan keterangan. 8 Lumi punya klip tapi tanpa Idle
  → klip pertama yang dipakai.
- Starcolor belum termasuk di viewer ini; simulator Starcolor masih di
  Space `lumi-3d-viewer` (12 model). Bisa ditambahkan nanti dengan pola
  lazy-load XC per model yang sama.
- Shader toon adalah aproksimasi tampilan kartu di game, bukan persis sama.
