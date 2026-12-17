# ARCHÉO
Architectural Reasoning for Geographical & Environmental Origins.
Predicts where a building's architecture comes from (style → country → city), from a facade photo.

## Data pipeline
1. Wikidata SPARQL → `data/raw/wikidata_XX.csv` (8 countries)
2. `python build_manifest.py` → `data/manifest.csv` 
3. `python download_images.py` → `data/images/`