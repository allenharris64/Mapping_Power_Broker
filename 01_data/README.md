# Data

This folder describes the data behind *Mapping the Power Broker*: the sources, the files the pipeline creates, and what is not included.

## Sources

### 1. GeoNames (points)
- **What:** A public gazetteer of place names with coordinates and population.
- **Coverage used:** New York, New Jersey, Connecticut and Washington, D.C., filtered by `admin1_code`.
- **Used in:** Notebooks 1 and 2 (the gazetteer is cleaned, then names are fuzzy-matched to it).
- **Source:** https://www.geonames.org/ (file: `US.zip`, downloaded `9/29/2026`)
- **License:** CC BY 4.0. Attribution required.
- Not included: The files are too large for GitHub. Download them from the link above.

### 3. OpenStreetMap via Geofabrik (shapes)
- **What:** Named roads, railways, waterways and areas, from the Geofabrik state extracts (free-layer GeoPackages, `.gpkg`).
- **Coverage used:** New York, New Jersey, Connecticut and D.C., current to 2026. New York is searched first, and the other three only for names not yet found.
- **Used in:** Notebook 3 (run in ArcGIS Pro with `arcpy`).
- **Source:** https://download.geofabrik.de/north-america/us.html (downloaded `12/2/2026`)
- **License:** © OpenStreetMap contributors, ODbL. Attribution required.
- **Not included:** The `.gpkg` files are too large for GitHub. Download them from the link above.

### 4. The Power Broker text file
- **What:** The text file of The Power Broker
- **Used in:** Notebook 1 (processed using spaCy) 
- **Source:** Reach out to author for further information. 



## Files the pipeline creates

| File | Made by | What it holds |
|---|---|---|
| `power-broker-entity-mentions-trf12.4.csv` | Notebook 1 | One row per entity mention: chapter, paragraph, text, label |
| `fuzzy.csv` | Notebook 2 | Each name matched to a GeoNames place, with coordinates |
| `place_targets.csv` | Notebook 2 | Names to look for in the OSM files (`name`, `mention_key`, `mentions`, `key`, `order`) |
| `osm_shapes.gdb` | Notebook 3 | Merged shapes in WGS 84: `osm_polygon` and `osm_line` |
| `place_mentions.csv` | Notebook 3 | Mentions joined to places, so each shape links back to the text |

## Counts

- 7,128 of 9,059 place mentions located (79%)
- 650 names as points and 634 as shapes
- 616 of 1,490 distinct names fuzzy-matched to GeoNames, covering 5,785 of 9,056 mentions

## Known limits

- OCR errors stay in the text.
- GeoNames and OSM are 2026 data, so they don't show what existed when the book is set.
- Searching only four states misplaces some names (Ohio lands in upstate New York).

## Citation and attribution

Contains information from GeoNames (CC BY 4.0) and © OpenStreetMap contributors (ODbL).
