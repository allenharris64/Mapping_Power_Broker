# Code

Three notebooks that run in order. Each one reads the files the one before it wrote.

| Step | Notebook | Runs in | Output |
|---|---|---|---|
| 1 | `1_cleaning_PB_1.0.ipynb` | `[Google Colab / Jupyter]` | Mentions table, cleaned gazetteer |
| 2 | `2_geocoding_PB_1.0.ipynb` | `[Google Colab / Jupyter]` | Fuzzy matches, `place_targets.csv` |
| 3 | `3_GIS_mapping_PB_1.0.ipynb` | **ArcGIS Pro** (Python notebook) | `osm_shapes.gdb`, points and shapes on the map |

## 1. Cleaning and entity extraction

Cleans the scanned book text and the GeoNames gazetteer, then finds the place names in the text.

- Runs spaCy (`en_core_web_trf`) with an **entity ruler** placed before the `ner` step. The ruler gives the model direction up front and merges variant spellings, such as BronxWhitestone and Whitestone Bridge, into one name.
- Tags places (GPE), locations (LOC), facilities (FAC) and people (PERSON). PERSON is not geocoded.
- Keeps the chapter and paragraph with every mention, so each shape can link back to the text later.
- A full spaCy run takes about an hour.

**Needs:** the book text (not in this repo) and the GeoNames file for NY, NJ, CT and D.C.
**Writes:** `power-broker-entity-mentions-trf12.4.csv` and the cleaned gazetteer.

## 2. Geocoding

Matches each place name to a GeoNames point and prepares the list of names to look up in OpenStreetMap.

- Builds an **alias table** from the entity ruler patterns, so nicknames and variant spellings still match (for example, Gotham is looked up as New York City).
- Fuzzy-matches names with `rapidfuzz` (`fuzz.ratio`, cutoff 85).
- Searches New York first. New Jersey, Connecticut and D.C. are searched only for names not yet found, and each name is searched in its own state's pool.
- Ties between same-named places go to the largest population.
- Writes `place_targets.csv` (`name`, `mention_key`, `mentions`, `key`, `order`), the list of shapes to look for in step 3.

**Needs:** the outputs of step 1.
**Writes:** `fuzzy.csv` and `place_targets.csv`.

## 3. GIS mapping (ArcGIS Pro)

Finds shapes for the matched names in OpenStreetMap and loads everything into ArcGIS Pro.

- Reads the Geofabrik `.gpkg` files with `arcpy.da.Walk` and `arcpy.da.SearchCursor`, projected to UTM 18N (EPSG 32618) so distances are in meters.
- Collects every OSM feature whose name matches a target in `place_targets.csv`. New York is searched first, and the other states only for names not yet found.
- Merges the pieces of each place into one shape with `nearest_cluster`. It starts from the piece nearest City Hall (40.7128, -74.0060) and joins pieces within 200 m. If a name has both a polygon and a line, the polygon wins.
- Saves the result to `osm_shapes.gdb` as `osm_polygon` and `osm_line` (WGS 84).
- Builds the map layers: points, shapes, "points without an OSM shape", and a by-chapter map.
- Joins mentions to places (`mention_places`), so each shape can be linked back to where it appears in the book.

**Needs:** `place_targets.csv`, the fuzzy-match output, and the Geofabrik `.gpkg` files (see `data/README.md`).
**Writes:** `osm_shapes.gdb`.

## Requirements

- Python 3 with `spacy`, `rapidfuzz` and `pandas`
- spaCy model: `python -m spacy download en_core_web_trf`
- ArcGIS Pro with `arcpy` (step 3 only)
- Data: see [`../data/README.md`](../data/README.md)

## Running it

1. Put the input data where each notebook expects it. The paths are set in the first cells, so change them to match your folders.
2. Run the notebooks in order, restarting the kernel between them.
3. If a notebook says `path` or another name is not defined after a restart, rerun its imports cell first.
