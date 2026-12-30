# OverTilt Offline Maps

Pre-built offline vector map packs, dirt-track overlays, and curated overland POIs for the **OverTilt** Android navigation app.

> **Note:** Map binaries are hosted in [GitHub Releases](https://github.com/pistonslap-overland/overtilt-maps/releases) (`maps-v1`), not in the Git repository tree.

## Pack Contents

Each country pack consists of three files indexed by `catalog.json`:

* **`*-base.pmtiles`** — OpenMapTiles-schema vector base map.
* **`*-tracks.pmtiles`** — Custom low-zoom (`z10–z14`) unpaved road and dirt track overlay.
* **`*-pois.geojson`** — Curated overland POIs (fuel, medical, camp, water, shelter, food).

## Data Attribution & Licenses

Map data and tiles are generated using open data and open-source tooling:

* **Map Data:** © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors, available under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/).
* **Vector Tile Schema:** Based on [OpenMapTiles](https://openmaptiles.org/) (CC-BY 4.0).
* **Extracts & Build Pipeline:** Country extracts sourced from [Geofabrik](https://download.geofabrik.de/) and compiled with [Planetiler](https://github.com/onthegomap/planetiler) into [PMTiles](https://protomaps.com/docs/pmtiles).
