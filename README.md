# TrailKeeper PWA

Upload the **contents** of this folder to the root of the `yekou3/TrailKeeper` GitHub repository. Enable Settings > Pages > Deploy from a branch > main > /(root). Visit https://yekou3.github.io/TrailKeeper/ .

## Features
- Import multiple GPX files or select a folder (folder picker works best in Chromium browsers).
- Display routes, select routes, distance and elevation profile.
- GPS current location with permission. No background GPS recording.
- Export selected GPX files using browser downloads.
- Remember selected route paths and dark mode using localStorage, but **not GPX file contents**. Re-select files after reload.
- No backend database and no uploaded personal GPX data.

## Limitations
- Browser cannot silently reopen local folders or overwrite source files on every platform.
- MBTiles import/offline tile rendering from the Android SQLite implementation is **not implemented**. Online OpenStreetMap tiles require network access.
- App shell caching works after first visit; Leaflet CDN and map tiles are not guaranteed offline.
- GPX parser handles trkpt/rtept/wpt but mixed track/route/waypoint documents may connect unrelated points; use separate GPX files for each route.
- Folder selection support varies by browser; use GPX files picker on iOS.
- GitHub Pages is public. GPX files selected locally are not uploaded.
