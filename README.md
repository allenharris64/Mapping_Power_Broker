# Mapping the Power Broker

Maps the places in Robert Caro's *The Power Broker*: spaCy NER → GeoNames fuzzy geocoding → OpenStreetMap shapes in ArcGIS Pro. Provides an interactive reading guide with a slider to scan through all chapters.

**[See the interactive map here.](https://prattsavi.maps.arcgis.com/apps/instant/slider/index.html?appid=b08917ad92c24b948a160b75807c82db)**
## Overview

The pipeline runs in three notebooks:

1. **Cleaning and entity extraction** (`1_cleaning_PB1.0.ipynb`): cleans the scanned text and runs spaCy (`en_core_web_trf`) with an entity ruler to tag places, locations, facilities and people. Each mention keeps its chapter and paragraph.
2. **Geocoding** (`2_geocoding_PB_1.0.ipynb`): fuzzy-matches names to GeoNames (NY, NJ, CT and D.C.), checking New York first and using an alias table for variant spellings and nicknames. Ties go to the largest population. The output is `place_targets.csv`.
3. **GIS mapping** (`3_GIS_mapping_PB_1.0.ipynb`): finds matching roads, railways, waterways and areas in Geofabrik OpenStreetMap extracts, keeps the piece nearest City Hall, and loads points and shapes into ArcGIS Pro. They link back to the mentions in the text.

## Results

7,128 of 9,059 place mentions are located (79%), as 650 point names and 634 shape names.

## Limitations

- OCR errors from the scan stay in the text (for example, Cowanus for Gowanus).
- GeoNames and OpenStreetMap are 2026 data, so they don't show what existed at the time.
- Searching only four states misplaces some names (Ohio lands in upstate New York).

## Tools

Python, spaCy, rapidfuzz, GeoNames, OpenStreetMap (Geofabrik), ArcGIS Pro (arcpy).

## Data and attribution

Place data from [GeoNames](https://www.geonames.org/) (CC BY 4.0) and © OpenStreetMap contributors (ODbL), via Geofabrik. The book's text is not included in this repository.
