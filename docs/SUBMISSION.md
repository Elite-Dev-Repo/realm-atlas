# Realm Atlas — submission draft


**Event:** Gnome Tavern Hackathon (DoraHacks) · open theme, no tracks
**Deadline:** 18 Dec 2026 01:00 UTC
**Live realm:** https://onyx.testnets.gno.land/r/g1yfw3upppgepahra50lkyrtthc95t0rvpwutmd5/atlasmap3
**Interactive map (primary visual):** https://realm-atlas.vercel.app
(PixiJS tile town; source `frontend/index.html` + vendored
`frontend/pixi.min.js`) — live and verified 16 Dec.
**Code:** https://github.com/Elite-Dev-Repo/realm-atlas
**Demo video:** realm-atlas-town-demo.mp4 (tile-town cut, 16 Dec;
upload link to be added after user testing). The earlier
realm-atlas-demo.mp4 shows the retired island map — do not use it.
**Payout wallet (GNOT):** g1xcky468cjjm4u7q9lgc9pk0xn0p4mf2m7kdee9
**Contact:** Telegram @only1deus · oyenekantomiwa2@gmail.com
**Country:** Nigeria · **KYC willing:** Yes · **New project:** started for this hackathon

## One-liner

Every realm on Gno.land as a building in one shared 2D tile town —
grouped by namespace into districts with roads, trees, water and name
tags, generated deterministically from its path, backed by a live
on-chain realm, and explorable in an animated browser map.

## The problem

Gno.land already hosts thousands of realms, but there is no sense of
place: discovery means knowing a path in advance or scrolling lists.
Realms have no neighbours, no landmarks, and no visible sign of life.
A shared map gives the ecosystem geography — somewhere to explore,
somewhere for an active realm to visibly grow, and a reason to visit
realms you would never have searched for.

## What it does

- **Seeds all 4,390 realms** from the Onyx testnet (snapshot
  16 Dec 2026) as buildings, grouped into **1,193 districts by
  namespace** — named namespaces first, largest first — separated by
  water channels and avenues, with grass/water/sand tiles, roads,
  trees, lamps and name tags over the major buildings.
- **Deterministic generation.** FNV-1a (64-bit) over the realm path,
  expanded with a splitmix64 stream, fixes each building's type
  (castle, tower, shop, cottage, house), biome (8 biomes with
  distinct palettes), colours and props. The same path always builds
  the same house. On-chain, the same hash also fixes the island
  position, coastline and peaks in the realm's ocean view.
- **On-chain realm** (live at the URL above, 4,391 islands charted)
  with rendered views — whole ocean, a leaderboard, and search —
  plus ways to take part: `Register` a realm, `Heartbeat` from your
  own realm to grow your island, `PlantFlag` as a visitor, `Tip`
  `ugnot` to an island's owner, `Rename` your island. All rendered
  views verified live 16 Dec: ocean, region (Sea 5,2, 83 islands),
  island, leaderboard and search return 200 with clickable links.
- **Reusable generator package** (`gno.land/p/g1yfw3upppgepahra50lkyrtthc95t0rvpwutmd5/atlas/v0`): pure
  functions, no state. Any realm can import it and render its own
  island or a map of others, agreeing with the atlas exactly.
- **Browser town** built on PixiJS (WebGL 2D): animated water,
  pan / zoom / pinch, path search with match tags and fly-to,
  biome filtering, building details, day/night toggle, clickable
  minimap, deep links (`#q=…`, `#realm=…`, `#night`), and
  click-a-building to open the real realm on Onyx. No build step
  and no external assets; the 4,390 paths are embedded in a compact
  namespace-dictionary encoding.

## How it works

1. Realm paths are pulled from the Onyx RPC (`abci_query`,
   `vm/qpaths?limit=10000`, prefix `gno.land/r/` as hex `data`),
   sorted and de-duplicated.
2. The generator package hashes each full path and derives position,
   biome, coastline and peaks from splitmix64 stream values. The
   JavaScript frontend mirrors the same constants with `BigInt`;
   test vectors in the README pin the agreement
   (`gno.land/r/demo/profile` → position 5930, 853, Sandbar).
3. On-chain, paths are loaded through `RegisterBatch` (up to 300 per
   call). Island radius grows with activity — heartbeats, flags and
   tips — so living realms become landmarks.
4. In the browser, districts are laid out by namespace and every
   building is generated from its path hash; only buildings in view
   are drawn, keeping pan and zoom smooth across all 4,390.

## Demo script (about 60 seconds, matches realm-atlas-town-demo.mp4)

1. Open the town: districts of buildings, name tags over the major
   ones — Router, Staker, Pool in the gnoswap district.
2. Search `tavern`: 234 buildings match; pick one and fly to it,
   then click through to the live realm on Onyx.
3. Toggle night: lamps and windows glow across the town.
4. Open the on-chain realm: ocean view, leaderboard, search; plant
   a flag / send a heartbeat and show the island grow; mention tips
   going straight to island owners.
5. Close on the package: any realm can import the generator and draw
   itself on the same chart.

## Tech

- Gno realm + pure Gno generator package (gno 0.9), Onyx testnet
  (`onyx-1`).
- PixiJS 7.4.2 frontend (vendored, MIT) with embedded realm data;
  procedural tile town, GPU-drawn, no external assets.
- FNV-1a 64-bit + splitmix64 deterministic generation, mirrored
  exactly across Gno and JavaScript.

## Limits and next steps

- The browser map is a snapshot; a live version would query
  `vm/qpaths` (or the realm's island list) on load and diff against
  the embedded data.
- Building size in the browser reflects path depth, not on-chain
  activity; reading activity from the realm would make the two views
  match fully.
- Possible extensions: roads between realms that call each other,
  seasonal events, district names voted on-chain, and a heartbeat
  helper package so realms can grow their buildings in one import.

## Pre-submission checklist

- [x] Realm deployed and rendering at the live URL above
- [ ] Generator package published at `gno.land/p/g1yfw3upppgepahra50lkyrtthc95t0rvpwutmd5/atlas/v0`
- [x] Snapshot loaded on-chain via `RegisterBatch`; 4,391 islands live
- [x] Tile-town frontend screenshot-verified locally (day, search,
      night); search, zoom and click-through verified
- [x] Town demo video recorded (realm-atlas-town-demo.mp4; upload
      link pending user test)
- [x] Push repo contents to github.com/Elite-Dev-Repo/realm-atlas
- [x] Deploy frontend to Vercel and check realm-atlas.vercel.app loads
- [x] Faucet top-up, redeploy realm fix as atlasmap3, update live URL
- [ ] User tests live map, then swap DoraHacks submission from CircleLedger
      before 18 Dec 01:00 UTC


## Walk the town (16 Dec upgrade)

- **Walkable avatar** — WASD / arrow keys move a traveller through town
  with camera follow, Shift to hurry, `E` to enter the nearest building,
  `F` to plant a flag. Drag still pans; search and minimap still travel.
- **Adena wallet connect** — connect in the browser, switch/add the Onyx
  testnet (`onyx-1`), then plant flags, send heartbeats and tip 0.1 GNOT
  to a building's owner straight from its panel. Every action is a
  `/vm.m_call` on the live `atlasmap3` realm, signed in Adena.
- **Live activity feed** — the town reads the realm's latest events and
  per-building activity/tips directly from the Onyx RPC
  (`vm/qrender`, `vm/qeval IslandInfo`), refreshing every 45 seconds.
- **Daily quest** — visit 5 districts and plant 1 flag; completion is
  stamped on-chain with a flag on the Atlas realm itself. Progress is
  kept per day in the browser.
- **Building interiors** — each panel shows a room scene by building
  kind, neighbours in the district, and live on-chain activity.
