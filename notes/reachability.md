# Reachability

Checked from the agent's shell (curl, Node fetch) on 2026-11-21. Not yet checked from the Chromebook.

| Host / URL | Result |
|---|---|
| `https://stars.optgeo.org/bvmap-koicha-hokkaido` (TileJSON) | 200, CORS echoes `Origin` |
| `https://stars.optgeo.org/bvmap` (TileJSON) | 200 |
| `https://stars.optgeo.org/overture_buildings` (TileJSON) | 200 |
| `https://cyberjapandata.gsi.go.jp/xyz/optimal_bvmap-v1/optimal_bvmap-v1.pmtiles` | 200; range requests work (pmtiles client read header and tiles) |
| `https://docs.overturemaps.org/` | 200 |

Notes:

- stars sends `cache-control: max-age=14400` (4 hours). Right after a tile swap, old data may remain.
- CORS on stars reflects the `Origin` header. `curl` without `Origin` shows no CORS header. Test with `-H "Origin: ..."`.
- Not yet tested: browser `fetch` from `https://dwg7.unopengis.org/cvalda/` (the future Pages origin). Localhost worked.
- The URLs above were given by hfu in chat on 2026-11-21 (`bvmap-koicha-hokkaido`, `overture_buildings`, `bvmap`). hfu called the Overture one a "style.json", but it is a TileJSON (not a style).

Added 2026-11-21 (stage 3):

| Host / URL | Result |
|---|---|
| `https://cyberjapandata.gsi.go.jp/xyz/seamlessphoto/{z}/{x}/{y}.jpg` (z16, z18 tiles near Niseko) | 200, `image/jpeg`, `access-control-allow-origin: *`; also loaded in the page |

## After release 1 (checked 2026-11-21, once PR #1 was merged)

- Pages build for `main` (commit d940a36): status `built`. The earlier `errored` status on the Pages record was from the build before `docs/` existed.
- `http://dwg7.unopengis.org/cvalda/` and `https://dwg7.unopengis.org/cvalda/`: 200, 1,829,124 bytes, byte-identical to `docs/index.html`; no external `<script src>` or stylesheet link. `cache-control: max-age=600`.
- Opened in the Browser pane at `https://dwg7.unopengis.org/cvalda/#map=16/42.8035/140.6797`: the hash was kept, the status line showed 239 Overture buildings in view and 207 added, 88 official and 165 added features rendered, no console errors.
- From the page origin `https://dwg7.unopengis.org`, `fetch` returned 200 for: the koicha TileJSON and a koicha z16 tile, an Overture z14 tile, the published style, and a seamlessphoto tile. So **CORS works from the Pages origin** for all four hosts' resources used.
- The Browser pane was in the background, so `requestAnimationFrame` was stalled (`map.loaded()` stayed false). The data and rendered-feature counts above come from queries, not from looking at the screen. A look at the live page by hfu is still worth doing.
- The HTTPS certificate covers `dwg7.unopengis.org` (approved, expires 2027-02-03, from the Pages API). `https_enforced` is false.

## After release 2 (stage 4, PR #2 merged; checked 2026-11-21)

- Pages build for `main` (commit c4a5491): `built`. `https://dwg7.unopengis.org/cvalda/` returned 200, 1,831,826 bytes, byte-identical to `main:docs/index.html`.
- Opened in the Browser pane (visible, `requestAnimationFrame` running) at `https://dwg7.unopengis.org/cvalda/#map=17.2/42.804/140.684`: three mode radio buttons; no console errors.
- Mode 1: "Overture buildings in view: 576. Added: 481. … covers 95% or more: 9." Same numbers as the local run.
- Mode 2 (overlay): official and Overture features rendered, slider hidden.
- Mode 3: "GSI building pieces in view: 391. Added: 314. … covers 95% or more: 7." Same numbers as the local run.
- Rendered-feature counts differ from the local run (e.g. 58 vs 110 official) because the pane was a different size; the status-line counts, which cover the tiles of the view, match.
- Not looked at by eye in this check; no screenshot was taken of the live page.

## After release 3 (stage 5, PR #3 merged; checked 2026-11-21)

- Pages build for `main` (commit 7979a71): `built`. `https://dwg7.unopengis.org/cvalda/` returned 200, 1,871,745 bytes, byte-identical to `main:docs/index.html`.
- Opened in the Browser pane (visible, `requestAnimationFrame` running) at `https://dwg7.unopengis.org/cvalda/#map=17.2/42.804/140.684`; no console errors.
- Status line: "Overture buildings in view: 576. Added: 481. … 9." (same as local).
- GeoJSON export (mode 1), click intercepted and the blob read back: 872 features = 391 official + 481 Overture, `attribution` has 2 entries, `parameters.mode` = `official-first`. Same as the local run.
- Panel Hide/Show: height 540 px → 38 px → back; label follows.
- Not checked on the live page: FlatGeobuf (checked locally only), modes 2 and 3 export, the real download dialog, QGIS.

## After release 4 (stage 6, PR #4 merged at 2026-11-22T03:22:47Z; checked 2026-11-22)

- Pages build for `main` (commit 5467688): `built`. `https://dwg7.unopengis.org/cvalda/` returned 200, 1,873,275 bytes, byte-identical to `main:docs/index.html`.
- Opened in the Browser pane at `https://dwg7.unopengis.org/cvalda/#map=17.2/42.804/140.684`; no console errors.
- Mode 1: "Overture buildings in view: 575. Added: 480. … 9." Mode 3: "GSI buildings in view: 325. Added: 265. … 4." These are the numbers after fusing (before: 576/481 and 391/314).
- Overlay GeoJSON export, read back in the page: 900 features = 325 official + 575 Overture; no repeated Overture `id`; the `note` says parts are fused. Same as the local run.
- The pane was in the background (`requestAnimationFrame` stalled), so the screen was **not looked at**; the numbers come from the status line and the export. Modes 1 and 3 exports and FlatGeobuf were not re-read on the live page.

## Nationwide `bvmap-koicha` (checked 2026-11-29, after a note from cafebabe)

cafebabe reported that a nationwide `bvmap-koicha` serves since 2026-11-27, that the published style reads it since 11-28 (hfu/stars#19), and that `-hokkaido` and `-tokyo` may be removed around 2026-12-18 (not certain; needs hfu's OK at that time). Checked here:

- `https://stars.optgeo.org/bvmap-koicha` (TileJSON): 200, minzoom 3, maxzoom 16, bounds [122.0, 17.0, 154.77, 46.0], attribution "国土地理院最適化ベクトルタイルを加工して作成". `BldA` z13–16, fields `vt_code`, `vt_lvorder` (same as `-hokkaido`).
- Tile `16/58378/24129`: 200, `application/vnd.maplibre-tile` (MLT), same as `-hokkaido`.
- Six tiles (z14–z16, Niseko, Kutchan, Sapporo, Abashiri) are **byte-identical** between `bvmap-koicha` and `bvmap-koicha-hokkaido`.
- The published style `bvmap-koicha-starlight` now has one source, `https://stars.optgeo.org/bvmap-koicha` (`encoding: "mlt"`), 125 layers, 10 `BldA` layers. So the page already draws the official layer from the nationwide source; only the Worker still reads `-hokkaido` (`OFFICIAL_URL` in `src/fusion.worker.ts`).
- Northern bound of the nationwide set is 46.0°N; whether it covers all of Hokkaido's islands was not checked tile by tile.

## Worker switched to the nationwide source (2026-11-30)

- `OFFICIAL_URL` in `src/fusion.worker.ts` is now `https://stars.optgeo.org/bvmap-koicha`. No other code referred to `-hokkaido`; the built `docs/index.html` holds no `bvmap-koicha-hokkaido` string.
- Three more tiles at the edges of Hokkaido (Wakkanai 16/58558/23467, Rebun 16/58443/23497, Nemuro 16/59270/23998) are byte-identical between the two sources. That makes nine tiles in all.
- Page (local build, Niseko station zoom 17.2, 1024×768): mode 1 "576 / Added 481 / 9", mode 3 "GSI buildings 325 / Added 264 / 4". The **live page before the switch** (still reading `-hokkaido`) gave the **same** numbers the same day. So the switch changes nothing here.
- The numbers differ by one from the 2026-11-22 check (575 / 480, and 265). The Overture tile set has the same build time (2026-03-28) and the koicha tiles are identical, so the cause is **not known**. A different pane size on 11-22 (a different set of tiles in view) is possible but was not recorded. Node (`scripts/verify-overture-join.mjs 58378 24129`) gives 576 for these four tiles today, three runs in a row.

## After release 5 (nationwide source, PR #5 merged at 2026-11-29T18:41:35Z; checked 2026-11-30)

- Pages build for `main` (commit 3623fca): `built`. The page returned 200, 1,873,266 bytes, byte-identical to `main:docs/index.html`. The published file names only `stars.optgeo.org/bvmap-koicha` (no `-hokkaido`).
- Live page, Niseko station zoom 17.2: mode 1 "576 / Added 481 / 9", mode 3 "GSI buildings 325 / Added 264 / 4" (same as before the switch); no console errors. The Worker's own requests are not listed by the Browser pane's network tool, so the source URL was checked in the published file, not on the wire.
- **Bug seen:** the export status line said "Zoom in to level 15 or more to export." at zoom 17.2 while the buttons were enabled. The hint text was only updated when export was off, so the start text stayed. Present since release 3 (stage 5). Fixed on branch `claude/cvalda-export-status`: the line now says "Ready. The file holds what the map shows now." when export is possible; the result of the last export ("Saved …") stays until the view changes. Checked locally: Ready → Saved (806 features = 325 GSI + 481 Overture) → still Saved after 2.5 s → zoom 14 shows the zoom hint → back at 17.2 shows Ready.
