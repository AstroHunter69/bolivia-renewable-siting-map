# Bolivia Renewable Siting ML Map

Interactive map for a machine-learning renewable-energy siting project in
Bolivia.

The map shows the top 50 model-ranked candidate cells for:

- solar PV, shown in yellow
- wind energy, shown in red
- clustered opportunity zones

Each cell can be clicked to inspect its suitability score, resource value, and
distance to transmission and roads.

## Live Site

After GitHub Pages is enabled, the map will be available at:

```text
https://YOUR_USERNAME.github.io/bolivia-renewable-siting-map/
```

## Files

- `index.html` - interactive Leaflet map
- `report.html` - supporting ML report
- `bolivia_ml_suitability_preview.png` - static ML suitability map
- `bolivia_ml_opportunity_zones.png` - static opportunity-zones map

## Notes

The map uses Leaflet and OpenStreetMap tiles from public CDNs, so visitors need
internet access for the basemap to load.
