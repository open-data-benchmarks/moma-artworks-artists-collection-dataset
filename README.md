# Museum of Modern Art (MoMA) Artworks & Artists Collection Dataset

> Complete MoMA catalog of 150K+ artworks and 15K+ artists with dimensions, mediums, nationalities, and acquisition dates — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-145,324-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`145,324` total rows, `4.9 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/moma-artworks-artists-collection-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `artworks.parquet` | 130,233 | 4.73 MB | [Download Parquet](https://github.com/open-data-benchmarks/moma-artworks-artists-collectio |
| `artists.parquet` | 15,091 | 0.19 MB | [Download Parquet](https://github.com/open-data-benchmarks/moma-artworks-artists-collectio |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `artworks.parquet` | 130,233 | 4.73 MB | Artwork ID, Title, Artist ID, Name, Date |
| `artists.parquet` | 15,091 | 0.19 MB | Artist ID, Name, Nationality, Gender, Birth Year |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/moma-artworks-artists-collection-dataset/releases/download/v2026.12/artworks.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("artworks.parquet")
```

## Schema Preview (`artworks.parquet`)

| Column | Parquet Type |
| --- | --- |
| `Artwork ID` | `VARCHAR` |
| `Title` | `VARCHAR` |
| `Artist ID` | `VARCHAR` |
| `Name` | `VARCHAR` |
| `Date` | `VARCHAR` |
| `Medium` | `VARCHAR` |
| `Dimensions` | `VARCHAR` |
| `Acquisition Date` | `VARCHAR` |
| `Credit` | `VARCHAR` |
| `Catalogue` | `VARCHAR` |
| `Department` | `VARCHAR` |
| `Classification` | `VARCHAR` |
| `Object Number` | `VARCHAR` |
| `Diameter (cm)` | `VARCHAR` |
| `Circumference (cm)` | `VARCHAR` |
| `Height (cm)` | `VARCHAR` |
| `Length (cm)` | `VARCHAR` |
| `Width (cm)` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-moma-d&utm_source=github&utm_medium=dataset&utm_campaign=moma-artworks-artists-collection-dataset) for structured `pinterest` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset momanyc/museum-collection and original public platform records) and enriched with reproducible refresh tooling._
