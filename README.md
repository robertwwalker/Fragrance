# Fragrance

The live site reads `fragrances.csv` and `wear_log.csv` from this directory.

## Data maintenance

- Treat `fragrances.csv` as the canonical catalog and `wear_log.csv` as the canonical wear history.
- `fragrances.xlsx` and `fragrances (3).csv` are synchronized exports of the catalog for convenience.
- Preserve blank values when a source cannot verify a rating, performance estimate, or perfumer. Do not infer those fields from unrelated fragrances.
- After editing the CSV files, rebuild the site with `quarto render index.qmd journal.qmd`.
