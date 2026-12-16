# Realm Atlas

A living 2D town of Gno.land. Every realm is a building on a tile plot
in its namespace's district — grass, water, sand and rock tiles, roads,
trees, lamps and name tags over the major buildings. Building type,
biome, colours and props are generated deterministically from the realm
path, so the same realm always builds the same house.

- **Live realm (Onyx testnet):**
  https://onyx.testnets.gno.land/r/g1yfw3upppgepahra50lkyrtthc95t0rvpwutmd5/atlasmap3
- **Interactive map (primary visual):** https://realm-atlas.vercel.app
  PixiJS tile-town map — pan, zoom, search, day/night, minimap;
  click a building to open its realm. (Goes live with the first
  Vercel deploy of this repo; until then run it locally as below.)
  Source: `frontend/index.html` + vendored `frontend/pixi.min.js`
  (PixiJS 7.4.2, MIT), no build step. Open it in a browser, or serve it:

  ```sh
  python3 -m http.server --directory frontend 8000
  # then visit http://localhost:8000
  ```

![Realm Atlas tile town](docs/screenshots/0-pixi-map.png)

![Realm Atlas at night](docs/screenshots/5-town-night.png)

## The map

The frontend charts a snapshot of **4,390 realm paths** across **1,193
namespaces** on the Onyx testnet (snapshot taken 16 Dec 2026; see
*Refreshing the data* below).

- All 4,390 projects are seeded as buildings, grouped into 1,193
  districts by namespace (named namespaces first, largest first),
  separated by water channels and avenues. District name tags show
  when zoomed out; building name tags appear over major buildings as
  you zoom in. Castles mark named shallow realms, towers mark large
  namespaces, shops and cottages fill the streets.
- Pan by dragging, zoom with the scroll wheel, pinch, or the `+` / `−`
  buttons; arrow keys pan, `/` focuses search, `N` toggles day/night,
  `Esc` clears. The minimap (bottom right) shows the whole world and
  the current viewport — click it to travel.
- Search matches any part of a realm path, tags every match in view,
  and flies to the building you pick. Deep links work too:
  `#q=tavern` opens with a search, `#realm=demo/profile` opens centred
  on one building, `#night` opens at night.
- Clicking a building selects it and opens its panel with an
  **Open realm** button; double-click (or `Enter`) opens
  `https://onyx.testnets.gno.land/r/<path>` directly.
- The legend filters by biome, and the readout tracks how many
  buildings are in view. Water animates gently and respects
  `prefers-reduced-motion`.

## How an island is derived

One algorithm, three homes: `atlas-pkg/v0/atlas.gno` (pure Gno package),
`realmatlas/atlas.gno` (the on-chain realm, which imports the package), and
`frontend/index.html` (JavaScript mirror using `BigInt`). All three
produce identical islands for the same path.

1. **Hash.** FNV-1a, 64-bit, over the bytes of the full path
   (`gno.land/r/...`), folded to a positive int64:
   offset basis `1469598103934665603`, prime `1099511628211`,
   mask `0x7fffffffffffffff`. These constants are part of the chart —
   changing any of them moves every island.
2. **Stream.** Pseudo-random values come from splitmix64 seeded with the
   hash: `stream(seed, n)` mixes `seed + n * 0x9e3779b97f4a7c15`.
3. **Position.** `x = stream(h, 1) % 10000`, `y = stream(h, 2) % 6000`.
   The world is a 10,000 × 6,000 plane split into a 10 × 6 grid of
   1,000 × 1,000 regions.
4. **Biome.** `stream(h, 3) % 8` picks one of Emerald Isle, Sandbar,
   Pinewood, Ember Rock, Frostcap, Lagoon, Mesa, Mirewood, each with its
   own sand / land / deep-land / accent palette.
5. **Coastline.** Ten vertices on a unit circle, each pushed in or out
   to 62–116% of the radius by `stream(h, 10+i)`, with a ¾ vertical
   squash for a top-down tilt.
6. **Peaks.** 1–4 markers from `stream(h, 30…)` inside the island.
7. **Size.** On-chain, radius grows with activity (heartbeats + flags +
   tips): a quiet realm starts at radius 14 and grows toward 90. The
   frontend snapshot has no activity data, so it draws shallow paths and
   named namespaces slightly larger for legibility; position, biome,
   coastline proportions and peaks are exact.

Test vector — all implementations agree on:

| Path | Hash | Position | Biome |
| --- | --- | --- | --- |
| `gno.land/r/demo/profile` | `7866436340584497117` | `5930, 853` | Sandbar |
| `gno.land/r/sys/users/init` | `8543665275934521633` | `7016, 2282` | Emerald Isle |

## The realm

`realmatlas/atlas.gno` renders the map on-chain and keeps it alive:

- `Render("")` — the whole ocean, region by region.
- `Render("region/X/Y")` — one sea, zoomed in (SVG islands).
- `Render("island/ID")` — land on one island.
- `Render("leaderboard")` — the great islands, ranked.
- `Render("search/TERM")` — chart a course to matching realms.

On gno.land these are reached with the usual render-path suffix, e.g.
`…/atlasmap3:region/3/2`, `…/atlasmap3:search/counter`.

Anyone can take part:

- `Register(path, name)` charts a realm as an island.
- `Heartbeat(path)` — a realm calls this to grow its own island.
- `PlantFlag(id)` leaves a visitor's flag and grows the island.
- `Tip(id)` sends attached `ugnot` straight to the island owner's
  address.
- `Rename(id, name)` lets an owner name their island.
- `RegisterBatch(paths)` charts up to 300 realms at once from a
  newline-separated list (restricted to the chart keeper, so the map
  cannot be flooded with junk). This is how the snapshot is loaded
  on-chain.

The generator package (`atlas-pkg/v0`, module
`gno.land/p/g1yfw3upppgepahra50lkyrtthc95t0rvpwutmd5/atlas/v0`) is pure
functions with no state: any realm can import it to render its own
island or a map of its neighbours.

## Snapshot contents

| | |
| --- | --- |
| Realm paths | 4,390 |
| Namespaces | 1,193 (1,102 `g1…` address namespaces, 91 named) |
| Regions occupied | all 60 (58–89 islands per region) |
| Biome spread | 520–596 islands per biome |

Path depth ranges from 1 to 7 segments; the most common final segments
are version markers (`v1`, `v0`, `v2`), then `counter`, `taproom`,
`hello` and `vault`.

## Refreshing the data

The snapshot comes from the Onyx RPC `abci_query` endpoint, query path
`vm/qpaths?limit=10000`, with the prefix `gno.land/r/` passed as
hex-encoded `data`:

```sh
curl -G "https://rpc.onyx.testnets.gno.land/abci_query" \
  --data-urlencode 'path="vm/qpaths?limit=10000"' \
  --data-urlencode 'data=0x676e6f2e6c616e642f722f'
```

(`676e6f2e6c616e642f722f` is `gno.land/r/` in hex.) Decode the response
value, keep the `gno.land/r/…` paths, sort and de-duplicate, then either
re-embed them in `frontend/index.html` (the `DATA` constant uses a
compact namespace-dictionary encoding: `DATA.o` lists namespaces,
`DATA.p` holds `[namespace index, remaining path]` pairs) or load them
on-chain through `RegisterBatch` in batches of up to 300.

## Layout

```
frontend/index.html   PixiJS interactive map (embedded data)
frontend/pixi.min.js  vendored PixiJS 7.4.2 (MIT)
realmatlas/           on-chain realm: Render views, Register, Heartbeat,
                      PlantFlag, Tip, Rename, RegisterBatch
atlas-pkg/v0/         pure island-generator package (hash, position,
                      biome, palette, coastline, peaks)
docs/SUBMISSION.md    submission draft
```

## Notes and limits

- The frontend is a snapshot: realms deployed after 16 Dec 2026 appear
  only after a refresh. The on-chain realm grows in real time through
  `Register` and `RegisterBatch`.
- The two views lay the same data out differently: the browser town
  groups buildings into namespace districts for browsing, while the
  on-chain ocean view places islands at their hash-derived positions.
  Building/island identity — type, biome, colours — comes from the
  same hash in both.
- Clicking a building opens the realm's page on Onyx; some charted
  realms render little or nothing there, which is a property of those
  realms, not of the chart.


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

### Adena network (Onyx testnet)
Click **Connect Adena** — the site asks Adena to add/switch to
Onyx Testnet (`onyx-1`) automatically; approve the prompts.
If Adena stays on Mainnet: open Adena > menu (☰) > Settings >
Network > add/select **Onyx Testnet**, chain ID `onyx-1`,
RPC `https://rpc.onyx.testnets.gno.land:443`, then reconnect.
The globe icon only shows site-connection status.
Actions use free test GNOT only.
