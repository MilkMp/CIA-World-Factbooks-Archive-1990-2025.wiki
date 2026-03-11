# ETL Pipeline

The archive was built by three separate pipelines -- one for each era of the CIA World Factbook -- plus post-processing steps for field standardization, entity classification, and structured value extraction.

---

## Pipeline Overview

```
Raw Sources                    Parsers                        Database
-----------                    -------                        --------
Gutenberg text (1990-2001) --> load_gutenberg_years.py -----> CountryFields
Wayback HTML   (2000-2020) --> build_archive.py -----------> CountryFields
GitHub JSON    (2021-2025) --> reload_json_years.py -------> CountryFields
                                                                |
CIA wfb-96.txt (1996 fix)  --> repair_1996_truncated.py ---> CountryFields (7 patched)
                                                                |
                              Post-processing                   v
                              build_field_mappings.py -------> FieldNameMappings
                              classify_entities.py ----------> MasterCountries.EntityType
                              parse_field_values.py ---------> FieldValues
                              validate_integrity.py ---------> (QA report)
                              export_to_sqlite.py -----------> factbook.db
```

---

## Pipeline 1: Text Parsing (1990-2001)

**Script:** `etl/load_gutenberg_years.py` (1,043 lines)

Parses plain-text editions from Project Gutenberg. Handles 4 distinct format variants that changed roughly every 2-3 years (see [Data Sources & Formats](Data-Sources-and-Formats) for details on each variant).

Key challenges:
- **Fuzzy country matching**: Handles aliases like "Burma" / "Myanmar", "Ivory Coast" / "Cote d'Ivoire"
- **1994 restructure**: Sub-fields appear at column 0 instead of indented; parser uses capitalization to distinguish parent fields from sub-fields
- **1996 repair**: Gutenberg's 1996 text was truncated for 7 countries (Venezuela, Armenia, Greece, Luxembourg, Malta, Monaco, Tuvalu). These were replaced with data parsed from the CIA's original `wfb-96.txt.gz`

---

## Pipeline 2: HTML Parsing (2000-2020)

**Script:** `etl/build_archive.py` (986 lines)

Downloads HTML zip archives from the Wayback Machine and parses 5 different HTML layout generations. Uses 17 verified Wayback Machine timestamps.

Key challenges:
- **5 layout generations**: Each CIA website redesign broke the previous parser
- **CDX API fallback**: When a direct download fails, the script queries the Wayback CDX API to find alternative snapshots
- **2001 corruption**: The HTML archive for 2001 was corrupted on the Wayback Machine, requiring a fallback to the Gutenberg text edition
- **Template filtering**: Each zip contains print pages, template pages, and other non-data HTML that must be filtered out

---

## Pipeline 3: JSON Loading (2021-2025)

**Script:** `etl/reload_json_years.py` (413 lines)

Clones the [factbook/cache.factbook.json](https://github.com/factbook/cache.factbook.json) GitHub repo and checks out year-end commits from git history. Parses 13 regional JSON directories per year.

Key challenges:
- **Embedded HTML**: JSON content fields sometimes contain HTML tags that need stripping
- **Git archaeology**: Finding the correct year-end commit snapshot for each edition

---

## Post-Processing

### Field Name Standardization
**Script:** `etl/build_field_mappings.py` (783 lines)

Maps 1,132 raw field name variants to 416 canonical names using a 7-rule priority system. See [Field Name Mappings](Field-Name-Mappings) for details.

### Entity Classification
**Script:** `etl/classify_entities.py` (283 lines)

Classifies 281 entities into 9 types (sovereign, territory, disputed, etc.) based on Dependency Status and Government Type fields, with 40+ hardcoded overrides for edge cases like oceans, the EU, and special territories.

### Structured Value Extraction
**Script:** `etl/structured_parsing/parse_field_values.py` (1,633 lines)

Decomposes 1,071,601 raw text fields into 1,775,588 typed sub-values using 55 field-specific parsers plus a generic fallback. See [Structured Sub-Values](Structured-Sub-Values) for details.

### Validation
**Script:** `etl/validate_integrity.py` (296 lines)

10 automated quality checks:
- Field count benchmarks per year
- US population and GDP spot checks against known ground truth
- Year-over-year consistency (no sudden drops/spikes in field counts)
- Source provenance verification
- NULL and empty field detection
- Unmapped field name gap analysis

---

## Scripts Summary

| Script | Lines | Years | Purpose |
|--------|-------|-------|---------|
| `load_gutenberg_years.py` | 1,043 | 1990-2001 | Text format parsing (4 variants) |
| `build_archive.py` | 986 | 2000-2020 | HTML parsing (5 layout generations) |
| `reload_json_years.py` | 413 | 2021-2025 | JSON loading from GitHub |
| `repair_1996_truncated.py` | 189 | 1996 | Patch 7 truncated countries from CIA original |
| `build_field_mappings.py` | 783 | All | Field name standardization (7 rules) |
| `classify_entities.py` | 283 | All | Entity type classification (9 types) |
| `parse_field_values.py` | 1,633 | All | Structured sub-value extraction (55 parsers) |
| `validate_integrity.py` | 296 | All | Data quality checks (10 tests) |
| `export_to_sqlite.py` | 269 | All | SQLite export with FTS5 index |
