# Field Name Mappings

Over 36 years, the CIA renamed fields silently and repeatedly. The `FieldNameMappings` table maps **1,132 raw field name variants** to **416 canonical names**, enabling consistent time-series queries across all editions.

---

## The Problem

Without mappings, querying a field like GDP over time breaks because the CIA changed the name:

- 1990s: `GDP`
- 2000s: `GDP (purchasing power parity)`
- 2020s: `Real GDP (purchasing power parity)`

The `FieldNameMappings` table normalizes all of these to a single canonical name, so one query pulls the full 36-year time series.

---

## Mapping Types

Each mapping is classified by the rule that produced it:

| MappingType | Count | Description |
|-------------|-------|-------------|
| `identity` | ~600 | Modern names unchanged (e.g. `Population` stays `Population`) |
| `dash_format` | ~50 | Dash normalization (e.g. `Airports-with paved runways` becomes `Airports - with paved runways`) |
| `known_rename` | ~160 | Documented CIA renames (e.g. `National product` to `Real GDP`) |
| `consolidation` | ~50 | Related fields merged under one parent (e.g. all Oil/Petroleum sub-fields) |
| `noise` | ~280 | Parser artifacts, sub-field labels from 1994, not real data fields |

---

## Notable Renames

| Old Name | New Name | Years |
|----------|----------|-------|
| National product | GDP (purchasing power parity) | 1990s to 2000s |
| GDP (purchasing power parity) | Real GDP (purchasing power parity) | ~2020 |
| Defense expenditures | Military expenditures | 1990s to 2000s |
| Telephones | Telephones - fixed lines / Telephones - mobile cellular | Split ~2000 |
| Illicit drugs | Illicit drugs (then removed) | Dropped ~2021 |

---

## Consolidation Groups

Some fields were consolidated under umbrella canonical names. Major groups:

- **Petroleum**: `Oil - production`, `Crude oil - production`, `Refined petroleum products - production`, etc.
- **Natural gas**: `Natural gas - production`, `Natural gas - consumption`, `Natural gas - exports`, etc.
- **Electricity**: `Electricity - production`, `Electricity - consumption`, `Electricity - from fossil fuels`, etc.

---

## How to Use Mappings in Queries

Always join through `FieldNameMappings` and filter `IsNoise = 0` to exclude parser artifacts:

```sql
SELECT c.Year, mc.CanonicalName AS Country, cf.Content
FROM CountryFields cf
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c           ON cf.CountryID = c.CountryID
JOIN MasterCountries mc    ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = 'Population'
  AND fm.IsNoise = 0
  AND mc.CanonicalName = 'China'
ORDER BY c.Year;
```

This returns China's population across all 36 years regardless of how the CIA named the field in any given edition.

---

## Useful Columns

- **FirstYear / LastYear**: When a variant was in use (e.g. `National product` was 1990-1994)
- **UseCount**: How many data rows use this variant (helps identify rare vs. common names)
- **ConsolidatedTo**: If a field was rolled into a broader group, this shows the parent
- **Notes**: Free-text rationale for the mapping decision
