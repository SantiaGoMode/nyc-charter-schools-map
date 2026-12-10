# NYC Charter Schools Interactive Map

An interactive web map of all **423 New York City charter school campuses** (representing **285 distinct charter schools** across all five boroughs and 30 Community School Districts).

**Live Demo:** https://santiagomode.github.io/nyc-charter-schools-map/

## Features

- **All NYC Charter Schools:** Covers every charter campus across the Bronx (148), Brooklyn (136), Manhattan (78), Queens (50), and Staten Island (11), including all 54 Success Academy campuses.
- **Search & Multi-Filter:** Filter in real time by school name, street address, DBN, building code, borough, grade band (Pre-K, Elementary K–5, Middle 6–8, High School 9–12), and Community School District (CSD).
- **Color Modes & Clustering:** Color markers by Borough, Grade Level, or Highlight Success Academy; defaults to clustered view and toggles cleanly to all 423 individual pins rendered on WebGL.
- **Co-Located Campus Support:** Identifies shared buildings (33 NYC buildings housing 2–4 charter campuses) with in-popup switching between co-located schools.
- **Vector Basemap Switcher & CSV Export:** Uses WebGL vector tiles (MapLibre GL JS + OpenFreeMap) for fast, smooth zooming with `Streets` (default), `Light`, and `Satellite` views, plus one-click CSV export for any filtered subset.
- **Self-Contained:** `index.html` embeds the full dataset inline and uses free, no-API-key map tiles so it can also be opened directly as a local HTML file.

## Data Source

Campus locations, DBN/building codes, districts, and grade spans were sourced from the [New York City Charter School Center](https://nyccharterschools.org/find-a-charter-school/). Cleaned exports are included in `data/nyc-charter-schools.csv` and `data/nyc-charter-schools.json`.
