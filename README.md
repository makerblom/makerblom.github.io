# Max Åkerblom – GIS portfolio

Portfolio of GIS, remote sensing and cartography projects made with open data.

**Live site:** https://makerblom.github.io

## Projects

| Project | Method | Tools |
|---|---|---|
| [Flood susceptibility in Keuruu](https://makerblom.github.io/projects/keuruu-flood.html) | Weighted overlay of terrain, hydrology, land cover and soil factors | QGIS, GRASS GIS, Whitebox Workflows, GDAL |
| [Summer vegetation in Helsinki, 2018 vs 2025](https://makerblom.github.io/projects/helsinki-ndvi.html) ([code](https://github.com/makerblom/helsinki-ndvi)) | Sentinel-2 NDVI composites and change detection | R, with Claude (Anthropic) as an AI assistant |
| [Access to green space in Helsinki](https://makerblom.github.io/projects/helsinki-green-access.html) | Walking-distance network analysis | QGIS, QuickOSM, SQL |

## Tools and skills

- **GIS:** QGIS, ArcGIS Pro, GRASS GIS, Whitebox Workflows, GDAL
- **Remote sensing:** satellite and drone imagery, NDVI, land use change, Agisoft
- **Programming and data:** R, Python, statistics
- **Cartography:** thematic maps, print and web map design

## About the site

Plain HTML and CSS with a little JavaScript, hosted on GitHub Pages. No build step.

```
index.html      Home page
projects/       One page per project
assets/css/     Styles
assets/img/     Map images, one folder per project
```

## Data sources

National Land Survey of Finland, SYKE, GTK, Copernicus Sentinel-2, Statistics Finland, the City of Helsinki, HSY and © OpenStreetMap contributors.
