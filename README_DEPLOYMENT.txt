# WRATI-GIS v0.3.0 — Phase 2 build
Open `index.html` via a static web server (not file://), with `data.json` in the same folder.
For GitHub Pages: upload index.html, data.json, and workbook to the repository root or `/docs`.
External libraries: Leaflet 1.9.4, Chart.js, OpenStreetMap tiles (internet required).
Important limitations:
- 70/80 measurement values remain null; no chart-digitization estimates are fabricated.
- Only TS1 upstream and TS10 downstream are source-explicit. TS2–TS9 are unclassified.
- Air monitoring entries are shown as metadata only; no map markers because verified coordinates are absent.
- River line geometry is omitted because no validated river polyline was supplied.
- Pollution Index values are transcribed separately from Table 3; source contradictions are disclosed.
This is a static interactive WebGIS build, not a real-time monitoring system.
