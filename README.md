# Ze'ev Malachi

Geospatial engineer moving into Earth observation and GeoAI. Nine years of national-scale GIS in Israel: the Survey of Israel (national tide-gauge network, coastal QA), Netivei Israel, and now Israel's national digital planning system at iPlan. M.A. in Geography and Environmental Studies (Geographic Information Technologies track), Bar-Ilan University.

I build reproducible raster and vector pipelines in Python, and I measure the output against data the pipeline never saw.

Most of the code in these repositories is written by AI coding agents. I set the problem, approve each design, decide what gets measured and approve each merge.

## Selected work

| Project | What it shows |
|---|---|
| [3D-hydrology](https://github.com/Zeevmala/3D-hydrology) | Stream network for Israel and its neighbours derived from the Copernicus GLO-30 DEM: 49.4 M cells on a 50 m EPSG:2039 grid, fill, D8 and upstream area in under a minute. 12 of 12 known destinations traced correctly; 86.5% of OpenStreetMap stream length lies within 100 m of a derived stream. [Live](https://zeevmala.github.io/3D-hydrology/?lang=en) |
| [3D](https://github.com/Zeevmala/3D) | A 3D map of Israel from open data: the Survey of Israel DEM as terrain tiles and 3.25 M Overture building footprints cut to PMTiles, with no tile service at runtime. [Live](https://zeevmala.github.io/3D/) |
| [world-population-globe](https://github.com/Zeevmala/world-population-globe) | About 8 billion people on the H3 grid at five resolutions, rolled up with DuckDB into Parquet tiles that the browser streams by zoom. [Live](https://zeevmala.github.io/world-population-globe/) |
| [meet-me-halfway](https://github.com/Zeevmala/meet-me-halfway) | A meeting point that is fair by travel time, driving, cycling or walking, for people who share one link. A Python service on OSRM and OpenStreetMap finds the point and stores no location; sessions run on Cloudflare Durable Objects. The first version is built and tested for two people in Israel and is not online yet. [Earlier version, live](https://meet-me-halfway-4ae79.web.app) |

## Next

**Israel coastline change.** Planned: how the Mediterranean shoreline moves from Rosh HaNikra to Zikim since 2017, from Sentinel-2, with a trained segmentation model measured against a water-index baseline, and transect rates with stated uncertainty. The data-ingest design is approved and the first code is written (CRS handling, area of interest, STAC search, COG reads); no scene has been processed yet. The repository is private for now.

## Also built

- [solelot](https://github.com/Zeevmala/solelot): about 3,600 battery collection points in Israel on one offline map, in Hebrew. [Live](https://zeevmala.github.io/solelot/)
- [bike-nav](https://github.com/Zeevmala/bike-nav): bicycle routing for Tel Aviv on self-hosted Valhalla, tested against golden routes. [Live preview, map only](https://zeevmala.github.io/bike-nav/)
- [surfs-up](https://github.com/Zeevmala/surfs-up): 131 surf breaks, each swell window checked against an elevation model. [Live](https://zeevmala.github.io/surfs-up/)
- [darkmap](https://github.com/Zeevmala/darkmap): night-sky brightness from NASA Black Marble VIIRS radiance through a single-scattering atmosphere (Garstang 1986). Tested on a synthetic fixture only; no real-data run yet.

## Tools

Python (NumPy, numba, rasterio, pyproj, Shapely, DuckDB, H3), PostGIS, ArcGIS Pro and Enterprise, QGIS. TypeScript with MapLibre GL JS and deck.gl. PMTiles, Parquet, Cloud-Optimized GeoTIFF. Routing with OSRM and Valhalla.

[LinkedIn](https://www.linkedin.com/in/zeev-malachi)
