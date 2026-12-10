# NYC subway stations and stormwater flooding: a story map

A scrolling story map built with Leaflet. It shows which subway station entrances fall inside the NYC Stormwater Flood Maps (four scenarios) and compares the median household income around exposed and non-exposed stations. The last section is an interactive explorer: choose a storm scenario and a flood depth, filter stations by nearby income with a slider, and see the share of flooded stations update by income group.

## Files

- `index.html`: the page
- `data/`: produced by the export cell in the analysis notebook
  - `stations.geojson`, `tracts.geojson`
  - `flood_limited_current.geojson`, `flood_moderate_current.geojson`, `flood_moderate_2050.geojson`, `flood_extreme_2080.geojson`
  - `results.json`, `meta.json`

## Publish with GitHub Pages

1. Put `index.html` and the `data/` folder at the top level of a public repository.
2. Settings → Pages → Build and deployment → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
3. The site appears at `https://<username>.github.io/<repository>/` after a minute or two.

## Preview locally

Browsers block data loading when `index.html` is opened directly from disk. Run a local server instead:

```
python -m http.server 8000
```

then open http://localhost:8000.

## Sources

MTA Subway Stations and Entrances (data.ny.gov); NYC Stormwater Flood Maps (NYC Open Data); U.S. Census Bureau ACS 2020–2024 5-year estimates (B19013, B01003); basemap by Esri.
