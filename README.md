# GeoSight — Real-Time Field Inspector

A real-time field operations dashboard built with the **ArcGIS Maps SDK for JavaScript 4.30**.

Live agents are tracked on the map, incidents can be logged, and custom zones can be drawn — all using the ArcGIS Maps SDK GraphicsLayer, Symbols, and Geometry APIs.

---

## 🗺 Live Demo

👉 **[geosight.vercel.app](https://geosight.vercel.app)** *(update after deploy)*

---

## Why I Built This

Working as a Support Analyst II on ArcGIS Developer Products at Esri, I noticed that roughly 40% of JS SDK ticket volume was about one pattern: **syncing client-side edits and position updates with a live data source**.

Developers would struggle with:
- How to update `Graphic` positions without flickering
- How to keep trail polylines performant during frequent updates
- How to combine `GraphicsLayer` editing with polygon drawing in the same view

GeoSight is my proposed DX pattern for all three — under 300 lines of vanilla JS + ArcGIS SDK.

---

## SDK Features Demonstrated

| Feature | API Used |
|---|---|
| Map + MapView setup | `esri/Map`, `esri/views/MapView` |
| Live agent tracking | `GraphicsLayer` + `Graphic` updates |
| GPS trail rendering | `GraphicsLayer` + `SimpleLineSymbol` |
| Incident markers | `SimpleMarkerSymbol` (triangle style) |
| Zone drawing | `SimpleFillSymbol` + pointer events |
| Coordinate display | `view.toMap()` |
| Popups | `PopupTemplate` |
| Widgets | `Zoom`, `ScaleBar` |

---

## Running Locally

This is a single HTML file — no build step needed.

```bash
# Option 1: just open the file
open index.html

# Option 2: serve with any static server
npx serve .
# or
python -m http.server 8080
```

Then open `http://localhost:8080`

---

## Deploying to Vercel

```bash
npm i -g vercel
vercel
```

Or drag the folder into [vercel.com/new](https://vercel.com/new).

---

## Adding a Real ArcGIS API Key

The app uses Esri's public basemap which works without a key for development.  
For production or to access secured services:

1. Create a free account at [developers.arcgis.com](https://developers.arcgis.com)
2. Create an API key
3. Add this before the `require()` call in `index.html`:

```html
<script>
  esriConfig.apiKey = "YOUR_API_KEY_HERE";
</script>
```

---

## What's Next

- [ ] Connect to a real WebSocket server for live GPS data
- [ ] Add `FeatureLayer` for persistent incident storage
- [ ] OAuth login via ArcGIS Identity
- [ ] Export incidents as GeoJSON

---

## About

Built by **Ariful Islam** — Support Analyst II, ArcGIS Developer Products at Esri.  
Transitioning to Product Engineer role targeting the ArcGIS Maps SDK team.

- 📧 arifulislam.bsmrau@gmail.com  
- 🔗 [linkedin.com/in/arifulislam](https://linkedin.com/in/arifulislam)
- 🌐 [Portfolio](https://arifulislam.dev) *(update with your domain)*
