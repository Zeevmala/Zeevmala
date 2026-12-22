# Ze'ev Malachi

Geospatial engineer moving into Earth observation and GeoAI. Nine years of national-scale GIS in Israel: the Survey of Israel (national tide-gauge network, coastal QA), Netivei Israel, and now Israel's national digital planning system at iPlan. M.A. in Geography and Environmental Studies (Geographic Information Technologies track), Bar-Ilan University.

I build reproducible raster and vector pipelines in Python, and I measure the output against data the pipeline never saw.

## Selected work

| Project | What it shows |
|---|---|
| [3D-hydrology](https://github.com/Zeevmala/3D-hydrology) | Stream network for Israel and its neighbours derived from the Copernicus GLO-30 DEM: 49.4 M cells on a 50 m EPSG:2039 grid, fill, D8 and upstream area in under a minute. 12 of 12 known destinations traced correctly; 86.5% of OpenStreetMap stream length lies within 100 m of a derived stream. |
| [darkmap](https://github.com/Zeevmala/darkmap) | Night-sky brightness from NASA Black Marble VIIRS radiance, propagated through a single-scattering atmosphere (Garstang 1986) as an FFT convolution in latitude bands. Tested on a synthetic fixture; the real-data run and calibration are next. |
| [world-population-globe](https://github.com/Zeevmala/world-population-globe) | About 8 billion people on the H3 grid at five resolutions, rolled up with DuckDB into Parquet tiles that the browser streams by zoom. [Live](https://zeevmala.github.io/world-population-globe/) |
| [3D](https://github.com/Zeevmala/3D) | A 3D map of Israel from open data: the Survey of Israel DEM as terrain tiles and 3.25 M Overture building footprints cut to PMTiles, with no tile service at runtime. |

## In progress

**Israel coastline change.** Planned: how the Mediterranean shoreline moves from Rosh HaNikra to Zikim since 2017, from Sentinel-2, with a trained segmentation model measured against a water-index baseline, and transect rates with stated uncertainty. The data-ingest design is approved and the first code is written (CRS handling, area of interest, STAC search, COG reads); no scene has been processed yet. The repository is private for now.

## Also built

- [solelot](https://github.com/Zeevmala/solelot): about 3,600 battery collection points in Israel on one offline map, in Hebrew. [Live](https://zeevmala.github.io/solelot/)
- [bike-nav](https://github.com/Zeevmala/bike-nav): bicycle routing for Tel Aviv on self-hosted Valhalla, tested against golden routes.
- [surfs-up](https://github.com/Zeevmala/surfs-up): 131 surf breaks, each swell window checked against an elevation model.
- [meet-me-halfway](https://github.com/Zeevmala/meet-me-halfway): a live midpoint for up to five people.

## Tools

Python (NumPy, numba, rasterio, pyproj, Shapely, DuckDB, H3), PostGIS, ArcGIS Pro and Enterprise, QGIS. TypeScript with MapLibre GL JS and deck.gl. PMTiles, Parquet, Cloud-Optimized GeoTIFF.

[LinkedIn](https://www.linkedin.com/in/zeev-malachi)
