# GeoEnv Hub: Environmental & Hazard Data Portal

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

**GeoEnv Hub is a client-side web portal that organizes open geological, meteorological, hydrological, and natural-hazard datasets from many providers into one catalog and map viewer.**

It is a static single-page application built for disaster-management analysts, climate researchers, and environmental professionals who otherwise have to move between many separate data portals.

---

## What it is

GeoEnv Hub is an interactive dashboard and data catalog that brings together information about geospatial datasets from global agencies such as NASA, ESA, NOAA, ECMWF, and JAXA.

Datasets are organized under an **L1–L4 layer architecture**:

- **L1: Spatial Base**: topography, bathymetry, administrative boundaries, coastlines, EEZs
- **L2: Meteorology & Climate**: temperature, rainfall, wind, climate reanalysis, forecasts
- **L3: Hydrology & Water**: river networks, basins, surface water, groundwater, discharge
- **L4: Environment & Hazards**: land cover, air quality, active fires, earthquakes, volcanic eruptions

## Pages

| Route | Page | What it shows |
| --- | --- | --- |
| `/` | Landing | Introduction and entry points |
| `/catalog` | Catalog | 24 datasets with provider, resolution, format, license, temporal coverage, and tags; details open in a drawer |
| `/map` | Map viewer | MapLibre GL JS map using OpenFreeMap tiles, with hazard alert areas drawn from the alerts data and popups on click |
| `/analysis` | Area of Interest analysis | Pick one of four preset regions (Coastal Odisha, Delhi NCR, Kerala Coast, Uttarakhand Hills) to view analysis results |
| `/alerts` | Alerts | List of hazard alerts with a mini map |
| `/about` | About | Data providers, their licenses, and project notes |

The app uses hash-based routing, so it can be hosted on any static file host.

## Current limitations

- **Alerts are sample data.** Alerts come from `public/data/alerts-mock.json` (6 sample alerts), not from a live feed.
- **AOI analysis is a demonstration.** The Analysis page uses precomputed mock results for the preset regions; the page itself notes this. Drawing a custom AOI is not implemented.
- **The catalog describes datasets; it does not download them.** Dataset metadata is bundled as static JSON in `public/data/`.
- **The production build currently fails** on `main` (see [Known issues](#known-issues)).

## Why it is useful

- **Less fragmentation:** dataset metadata from many providers is collected in one place, grouped by theme.
- **Provenance first:** each dataset lists its provider, resolution, license, and temporal coverage, so users can judge and trace the source.
- **No backend required:** the app is static, needs no API keys, and uses public map tiles.
- **Easy to host:** the production output is a static `dist/` folder.

## Tech stack

- React 19 with TypeScript
- Vite 8
- React Router 7 (hash router)
- MapLibre GL JS 5
- Tailwind CSS 4
- lucide-react icons, Inter font (`@fontsource/inter`)

## Running locally

Prerequisite: [Node.js](https://nodejs.org/) and npm.

```bash
git clone https://github.com/bunty615107/GeoEnv.git
cd GeoEnv
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check (`tsc -b`) and build to `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

The production build is a static site that can be served from GitHub Pages, Vercel, Netlify, or any basic web server.

### Known issues

On the current `main` branch, `npm run build` fails:

- `src/pages/MapPage.tsx` (around line 132) has a stray `else` block that causes a parse error.
- `src/contexts/CatalogContext.tsx` declares `getLayer` and `getProvider` twice.

These also stop the dev server from loading the affected modules, so they need to be fixed before the app runs correctly.

## Project layout

```
public/data/        Static JSON: layers, aspects, datasets, providers, sample alerts, mock analysis
src/pages/          Landing, Catalog, MapPage, Analysis, Alerts, About
src/components/     Layout (header, footer) and UI components
src/contexts/       Catalog and map state
src/lib/data.ts     Loaders for the static JSON data
docs/               Community submission notes
```

## Contributing

Contributions are welcome. Open an issue to report a bug or suggest a dataset, then fork the repository, create a branch, and open a pull request describing your change. See [docs/community-submissions.md](docs/community-submissions.md) for community submissions.

## License

GeoEnv Hub is released under the [MIT License](LICENSE). Map tiles are provided by OpenFreeMap (OpenStreetMap data, ODbL); individual datasets keep the licenses of their providers.
