# VIRASATE RAJASTHAN

**Where Every Stone Holds a Story.**

A responsive, GitHub Pages-ready heritage exploration website with an interactive Rajasthan destination map, destination editorial panels, a travel estimate planner, a historical timeline and interactive Three.js architectural interpretation scenes.

## Run locally

This is a static website. No build step or API key is required.

1. Download and extract the project.
2. Open the folder in VS Code.
3. Start a local server (recommended):
   - VS Code: install/use **Live Server**, then right-click `index.html` → **Open with Live Server**.
   - Or run `python -m http.server 8000` from this folder and open `http://localhost:8000`.
4. Internet access is required for Google Fonts, Leaflet/OpenStreetMap tiles and the Three.js CDN script.

## Publish on GitHub Pages

1. Create a new GitHub repository, for example `virasate-rajasthan`.
2. Upload **all files and folders inside this project** (not just the ZIP).
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages settings.

## Included features

- Original architectural-arch brand emblem (no letter monogram).
- Eight destination cards and destination detail panels.
- Leaflet map with destination markers at approximate site coordinates.
- Three.js interactive architectural scene selector with drag rotation, zoom, auto-rotation and reset.
- Travel estimates from Banswara and Google Maps route links.
- Heritage timeline and responsive mobile navigation.
- Reference photographs are not included in this upload; add an `assets/` folder when those image files are available.

## Accuracy and transparency notes

- The 3D scenes are **stylised architectural interpretations** made from procedural geometry. They are not photogrammetric scans, exact replicas or substitutes for surveyed architectural models. Replace them with properly licensed, researched GLB/GLTF assets to achieve monument-level fidelity.
- The travel distances and durations are indicative planning estimates, not live routing results. Verify routes, road conditions, entry fees and opening hours before travel.
- The map markers use approximate coordinates for the listed attractions. Map tiles are provided by OpenStreetMap contributors and require internet access.
- Destination text is an introductory overview, not a fully referenced academic history. Folklore is explicitly separated from documented history.

## Project structure

```text
virasate-rajasthan/
├── index.html
├── styles.css
├── app.js
├── README.md
└── assets/
    ├── chittorgarh.webp
    ├── mount-abu.webp
    ├── mehrangarh.webp
    ├── udaipur.webp
    ├── sam-dunes.webp
    ├── junagarh.webp
    ├── nahargarh.webp
    └── kuldhara.webp
```

## Credits

Reference photographs supplied by the project owner. Map data © OpenStreetMap contributors. Third-party libraries: Leaflet and Three.js. Fonts: Google Fonts (Cormorant Garamond, Cinzel, DM Sans).