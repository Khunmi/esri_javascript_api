# ESRI JavaScript API Webmap

A lightweight Esri ArcGIS JavaScript API (4.20) webmap that visualizes DMA boundaries, zone boundaries, transmission lines, deep tube wells, and DMA chambers from local GeoJSON files.

## Features
- Basemap (streets-navigation-vector) with a toggle to hybrid imagery
- Layer list and legend
- Search, locate, compass, scale bar, and editor widgets
- Popups and labels for key assets
- Symbology driven by attribute values (status, diameter, chamber type)

## Project Structure
- `webmap.html`
  Single-page app containing the map, layers, and widget configuration.
- `files/`
  Local GeoJSON data used by the map.

## Data Layers
The map reads these GeoJSON files from `files/`:
- `all_dma.geojson`: DMA boundary polygons with status-based symbology
- `zone_boundary.geojson`: Zone outlines with zone labels
- `saidabaad_transmisson_lines.geojson`: Transmission lines styled by diameter
- `ptw.geojson`: Deep tube well points
- `ice.geojson`: DMA chamber points styled by type

Fields referenced by the app:
- DMA boundaries: `status1`, `dma_id`, `area_acre`, `project`, `status`, `nrw`
- Zone boundaries: `name`
- Transmission lines: `tl_diameter`, `tl_label`, `tl_material`
- Deep tube wells: `ptw_id`, `ptw_location`, `ptw_dma_id`, `ptw_zone_id`, `ptw_scada`, `ptw_chlorine`
- DMA chambers: `ice_type`, `ice_id`, `ice_location`, `ice_dma_id`, `ice_zone_id`, `import_reading`, `export_reading`

## Requirements
- A local web server (Apache, XAMPP, or similar). Loading GeoJSON via `file://` will be blocked by the browser.
- Internet access to load the ArcGIS JS API assets from `https://js.arcgis.com/4.20/`.

## Quick Start (XAMPP)
1. Place this repo folder under your Apache `htdocs` directory.
1. Start Apache.
1. Open the map in your browser, for example:
   - `http://localhost/esri_jv_api/esri_javascript_api/webmap.html`

If your htdocs root is different, adjust the URL accordingly.

## Configuration Guide
Common tweaks live near the top of the script in `webmap.html`:
- Map center and zoom: `MAP_CENTER`, `MAP_ZOOM`
- Basemap: `basemap` in the `Map` constructor
- Layer file paths: `LAYER_URLS`
- Symbology: each layer renderer inside `create*Layer` functions
- Popups and labels: `popupTemplate` and `labelingInfo` per layer

## Troubleshooting
- Blank map or missing layers: confirm Apache is running and the `files/` directory is next to `webmap.html`.
- CORS errors: serve over `http://localhost` instead of opening the HTML file directly.
- Incorrect symbology: verify attribute names in the GeoJSON match the field names referenced in the code.
