# ProjectPhil-tours

Tour data files for [Phil's Tours](https://github.com/1davidhensley/ProjectPhil), a GPS-triggered audio tour app.

## What's here

This repo hosts `.tour` files as GitHub Release assets. The Phil's Tours app downloads these files on demand — no tours are bundled in the APK.

**Current release:** [tours-v2.0](https://github.com/1davidhensley/ProjectPhil-tours/releases/tag/tours-v2.0)

| Tour | Zones | Size | Description |
|------|-------|------|-------------|
| `wallingford.tour` | 12 | 3 MB | Seattle suburbs road trip |
| `seattle.tour` | 33 | 70 MB | Pioneer Square to Mount Rainier |
| `london.tour` | 30 | 64 MB | Tower of London to Greenwich |
| `paris.tour` | 30 | 59 MB | Notre-Dame to Versailles |
| `nyc.tour` | 30 | 66 MB | Statue of Liberty to Grand Army Plaza |
| `la.tour` | 30 | 67 MB | El Pueblo to Angels Flight |
| `zoo-to-boeing.tour` | 39 | 39 MB | Woodland Park Zoo to Boeing Field |

## .tour file format

Each `.tour` file is JSON containing zone metadata and base64-encoded MP3 audio:

```json
{
  "title": "Seattle",
  "version": 2,
  "zones": [
    {
      "id": 1,
      "name": "Pike Place Market",
      "lat": 47.6097,
      "lng": -122.3425,
      "radius": 200,
      "narration": "Welcome to Pike Place Market...",
      "audio": "<base64-encoded MP3>"
    }
  ]
}
```

## Why a separate repo?

The main app repo is private. GitHub doesn't serve Release assets from private repos without authentication. This public repo allows the app to download tour files with simple unauthenticated HTTP requests. See [ARCHITECTURE.md ADR-003](https://github.com/1davidhensley/ProjectPhil) in the main repo for the full decision record.

## Download URLs

The app uses this URL pattern:
```
https://github.com/1davidhensley/ProjectPhil-tours/releases/download/tours-v2.0/{filename}
```

For example:
```
https://github.com/1davidhensley/ProjectPhil-tours/releases/download/tours-v2.0/wallingford.tour
```
