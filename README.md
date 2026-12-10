# Malé House Highlighter

A self-contained, mobile-friendly map for Malé that highlights houses from an
imported CSV/TXT list. Import request rows and tap a highlighted house to see
its details.

## Features

- Plot 7,445 Malé house points from the official MBS Stats Map data
- Satellite, OpenStreetMap and offline vector basemaps
- Road-name and ward labels
- Fuzzy, Dhivehi-aware house-name matching (`Aakaash` = `Aakaashge`)
- Import a simple house list (`HOUSE` column) or full request rows
- **Tap a red house** to see the imported CSV columns for that house
- Multiple requests at the same house are shown as separate cards in one popup
- Mobile bottom-sheet panel and touch-friendly controls

## Run locally

Open `male-house-highlighter.html` directly in a browser. There is no build
step.

- Satellite and street basemaps need an internet connection.
- The **Offline** basemap works without internet.

## Import a CSV

The file can be a `.csv` or `.txt`. If it has a header, the house name column
can be called `Address`, `House`, `HNAME`, `House Name` or `House_Name`.

Example request CSV:

```csv
No.,Date & Time,Name,Mobile Number,District,Address,Road
1209,08 Dec 23:55,mohamed maahin,9191966,Maafannu,town villa,aasari hingun
850,08 Dec 18:47,Fathimath Anooza,7776517,Maafannu,"Fairy villa dhekunubai ,",Ali rasgefaanu magu
```

After import:

- Matched houses turn red and the map zooms to them.
- Tap a red house to open its details popup.
- Duplicate rows for the same house are grouped as Request 1, 2, 3, ...
- Rows with a blank address are skipped.

A local-only sample file, `sample_request_details.csv`, is ignored by git but
can be recreated from the example above for testing.

## Deploy to GitHub Pages

The workflow in `.github/workflows/deploy-pages.yml` publishes the map whenever
`main` is updated.

1. Create a GitHub repository and push this folder to `main`.
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **GitHub Actions**.
4. Push to `main` (or run the workflow manually from the **Actions** tab).

The site will be available at:

```
https://<your-user>.github.io/<your-repo>/
```

The workflow copies `male-house-highlighter.html` to `index.html` in the
published artifact, so no rename or build tooling is required.

## Files

| File | Purpose |
|------|---------|
| `male-house-highlighter.html` | The complete app (embedded data, Leaflet, CSS and JS). |
| `male_houses.geojson` | Malé house points from the MBS Stats Map. |
| `male_basemap.geojson` | Malé island outline, wards and roads. |
| `.github/workflows/deploy-pages.yml` | GitHub Pages deployment workflow. |

## Data

House and basemap data come from the Maldives Bureau of Statistics official
Stats Map: <https://app.statisticsmaldives.gov.mv/gismaps/statsmap/>.

The dataset is a snapshot, so a few recently named houses may not be present.
