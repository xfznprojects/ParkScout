<div align="center">

# 🧭 ParkScout

### An interactive visitor map for any park — in a single HTML file

Points of interest, on-path walking routes and an optimized full-park tour, running
entirely in the browser. **No build step, no backend, no framework.**

[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![Leaflet](https://img.shields.io/badge/Leaflet-1.9-199900?logo=leaflet&logoColor=white)](https://leafletjs.com/)
[![OpenStreetMap](https://img.shields.io/badge/OpenStreetMap-data-7EBC6F?logo=openstreetmap&logoColor=white)](https://www.openstreetmap.org/)
[![No build](https://img.shields.io/badge/build-none_needed-2ea44f)](#-deploy-anywhere)
[![Deploy](https://img.shields.io/badge/deploy-Pages_·_Cloudflare_·_anywhere-F38020?logo=cloudflare&logoColor=white)](#-deploy-anywhere)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**[▶ Live demo](https://xfznprojects.github.io/ParkScout/)**

<img src="docs/screenshots/tour.jpg" alt="Optimized full-park tour with numbered stops" width="270" />&nbsp;&nbsp;
<img src="docs/screenshots/poi-sheet.jpg" alt="Point-of-interest sheet with photo and distance" width="270" />

</div>

---

## Overview

ParkScout turns a park, garden, campus or estate into a guided-visit experience visitors open
in their phone browser — no app install:

- **Tap a marker** → a bottom sheet with photos, a story, category and live distance.
- **"Show route"** → the shortest path to that spot **along the park's actual footpaths**, not a
  straight line — computed client-side with Dijkstra over real OpenStreetMap path data.
- **The tour button** → a full visiting loop past all 20 places, ordered by a travelling-salesman
  heuristic (nearest-neighbour construction + 2-opt refinement), with numbered stops, total
  distance and walking time.
- **Live location** → a pulsing blue dot, per-spot distances, and routes that start from wherever
  the visitor is standing.

The whole thing is one `index.html` (~68 KB), one JSON file of path data, and a handful of images.
The demo content is a real allotment-park layout in Amsterdam; swapping in your own park is
[three small steps](#-make-it-your-park).

## ✨ Highlights

| | |
| --- | --- |
| 🗺️ **One file** | All markup, styles and logic in a single `index.html`. View-source friendly; nothing to install or compile. |
| 🧭 **Real on-path routing** | Footpath network from OpenStreetMap → graph → Dijkstra shortest paths. Disconnected path segments are auto-bridged so every spot stays reachable. |
| 🚶 **Optimized full tour** | All-pairs leg matrix + nearest-neighbour + 2-opt produce a sensible walking loop past every POI, from the entrance or from your live position. |
| 📍 **Live location, politely** | The map recenters only when you ask it to — GPS updates never hijack panning, never slam the info sheet shut, and routes refresh only after real movement. |
| 🎫 **Polished POI sheets** | Photo hero, story card, category chips, live distance, and a route button — with staggered motion that respects `prefers-reduced-motion`. |
| 🛡️ **Fails gracefully** | Version-pinned, SRI-verified Leaflet; a data loader that retries after a failed fetch; transient toasts that can't get stuck; denied-permission handling that cleans up after itself. |
| 📱 **Mobile-first** | Bottom sheets, safe-area padding, 44 px touch targets, and a welcome dialog that explains location use before asking for it. |

## 🖼️ A tour

<table>
<tr>
<td width="50%"><img src="docs/screenshots/welcome.jpg" alt="Welcome dialog" /><br/><b>Welcome</b> — explains what the map does and why it wants location, before the browser ever prompts. Skippable.</td>
<td width="50%"><img src="docs/screenshots/map.jpg" alt="Park map with markers" /><br/><b>The park</b> — 20 emoji markers over OpenStreetMap tiles, clamped to the park bounds, with the visitor's live position.</td>
</tr>
</table>

## 🏗️ How it works

```mermaid
flowchart LR
  OSM["park-paths.json<br/>OpenStreetMap ways"] --> GRAPH["buildRouteGraph<br/>nodes + edges"]
  GRAPH --> CONNECT["connectRouteComponents<br/>bridge disconnected segments"]
  CONNECT --> DIJKSTRA["shortestRoute<br/>Dijkstra"]
  CONNECT --> MATRIX["all-pairs leg matrix"]
  MATRIX --> TSP["nearest-neighbour + 2-opt<br/>tour order"]
  POIS["pointsOfInterest[]<br/>name · story · photo · icon"] --> MARKERS["Leaflet markers<br/>+ bottom sheets"]
  DIJKSTRA --> ROUTE["route polyline + banner"]
  TSP --> TOURV["tour polyline + numbered stops"]
  GPS["geolocation watch"] --> DIST["live distances<br/>route refresh"]
```

Everything runs client-side. The only network dependencies are OpenStreetMap tiles and the
pinned Leaflet CDN files; the path graph and all content ship with the site.

## 🌳 Make it your park

1. **Points of interest** — edit the `pointsOfInterest` array at the top of the script in
   [index.html](index.html): name, coordinates, an emoji icon, a story (`<p>` paragraphs) and an
   optional photo (`<img>` first). Categories map from the emoji in `getPoiCategory`.
2. **Footpaths** — replace [park-paths.json](park-paths.json) with your park's paths. The format is
   a trimmed [Overpass API](https://overpass-turbo.eu/) result: an `entrance` coordinate plus
   `ways` with `[id, lat, lng]` node triples — the query
   `way["highway"~"path|footway|pedestrian|service"](around:500,LAT,LON)` gets you there.
3. **Text & images** — swap the title, welcome copy and photos (see
   [images/CREDITS.md](images/CREDITS.md) for the CC0 demo set).

## 🚀 Deploy anywhere

It's a static site — any web host works. Serving over HTTP(S) is required (the path data is
`fetch`ed, and geolocation needs a secure context).

**GitHub Pages** — included. Enable *Settings → Pages → Source: GitHub Actions* and the bundled
[workflow](.github/workflows/pages.yml) deploys on every push to `main`.

**Cloudflare Workers** — included. With [wrangler](https://developers.cloudflare.com/workers/wrangler/)
installed:

```bash
npx wrangler deploy      # uses wrangler.jsonc — static assets, no code
```

…or point Cloudflare Pages / Netlify / Vercel at the repo with no build command and `/` as the
output directory.

**Locally:**

```bash
python -m http.server 8000     # → http://localhost:8000
```

## 📁 Project structure

```
parkscout/
├── index.html            # the entire app — styles, markup, logic
├── park-paths.json       # footpath graph (OpenStreetMap extract) + entrance
├── images/               # POI photos (CC0) + CREDITS.md
├── wrangler.jsonc        # Cloudflare Workers static-asset deploy
└── .github/workflows/    # GitHub Pages deploy
```

## 🙏 Data & credits

- Map tiles and path data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
- Maps rendered with [Leaflet](https://leafletjs.com/).
- Demo photos are CC0 — see [images/CREDITS.md](images/CREDITS.md).

## 📄 License

[GPL-3.0](LICENSE) © xfznprojects

Free to use, modify, and share — but if you distribute ParkScout or anything built from it, your
version must stay open source under the same license, with credit to the original.
