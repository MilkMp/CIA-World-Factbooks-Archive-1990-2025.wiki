# Structured Sub-Values (FieldValues)

The `FieldValues` table contains **1,775,588 machine-readable sub-values** parsed from the raw text in `CountryFields.Content`. This transforms free-text blobs like *"total: 78.5 years; male: 76.2 years; female: 80.9 years (2023 est.)"* into typed, queryable rows with numeric values and units.

---

## Why This Table Exists

`CountryFields.Content` stores the CIA's original text exactly as published. It is human-readable but not directly queryable for numeric analysis. You cannot easily:
- Sort countries by GDP
- Chart life expectancy trends over time
- Compare male vs. female literacy rates

The `FieldValues` table solves this by decomposing each text blob into individual sub-values with extracted numbers, units, and metadata.

---

## How It Works

**Input** (one row in CountryFields):
```
Life expectancy at birth:
  total population: 78.5 years
  male: 76.2 years
  female: 80.9 years (2023 est.)
```

**Output** (three rows in FieldValues):

| SubField | NumericVal | Units | DateEst | SourceFragment |
|----------|-----------|-------|---------|----------------|
| total population | 78.5 | years | 2023 est. | total population: 78.5 years |
| male | 76.2 | years | 2023 est. | male: 76.2 years |
| female | 80.9 | years | 2023 est. | female: 80.9 years (2023 est.) |

---

## Parsing Coverage

- **55 field-specific parsers** handle structured fields like Area, Population, GDP, Military expenditures, Life expectancy, Budget, Electricity, etc.
- **Generic fallback parser** handles unmapped fields by extracting any detectable numeric values
- **2,599 distinct sub-field labels** across all parsed values
- **97.6% coverage** of all CountryFields rows

---

## Key Columns

| Column | Use |
|--------|-----|
| `SubField` | The sub-field label (`total`, `male`, `female`, `land`, `water`, `commodities`, `partners`, etc.) |
| `NumericVal` | The extracted number, ready for sorting/charting. NULL for text-only values. |
| `Units` | Unit of measurement (`sq km`, `years`, `%`, `kWh`, `bbl/day`, `cu m`, etc.) |
| `TextVal` | Non-numeric text (e.g. country comparison descriptions, commodity lists) |
| `DateEst` | Estimation year if present (e.g. `2023 est.`, `FY2022`) |
| `Rank` | Global ranking if the CIA included one |
| `SourceFragment` | The exact text slice that produced this value -- for provenance and debugging |
| `IsComputed` | `0` = extracted directly from CIA text. `1` = derived by the parser (e.g. total life expectancy averaged from male/female in pre-1995 data) |

---

## Example Queries

### Life expectancy trend for a country:
```sql
SELECT c.Year, fv.SubField, fv.NumericVal, fv.Units
FROM FieldValues fv
JOIN CountryFields cf   ON fv.FieldID = cf.FieldID
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c         ON cf.CountryID = c.CountryID
JOIN MasterCountries mc  ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = 'Life expectancy at birth'
  AND fv.SubField = 'total population'
  AND mc.CanonicalName = 'Japan'
  AND fm.IsNoise = 0
ORDER BY c.Year;
```

### Rank countries by land area:
```sql
SELECT mc.CanonicalName, fv.NumericVal AS LandArea_sqkm
FROM FieldValues fv
JOIN CountryFields cf   ON fv.FieldID = cf.FieldID
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c         ON cf.CountryID = c.CountryID
JOIN MasterCountries mc  ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = 'Area'
  AND fv.SubField = 'land'
  AND c.Year = 2025
  AND fv.NumericVal IS NOT NULL
  AND fm.IsNoise = 0
ORDER BY fv.NumericVal DESC
LIMIT 20;
```

### Find all computed (derived) values:
```sql
SELECT cf.FieldName, fv.SubField, fv.NumericVal, fv.SourceFragment
FROM FieldValues fv
JOIN CountryFields cf ON fv.FieldID = cf.FieldID
WHERE fv.IsComputed = 1
LIMIT 20;
```

---

## Fields With Dedicated Parsers

The 55 field-specific parsers cover the most important Factbook fields, including:

- **Geography**: Area (land/water), Coastline, Elevation, Land use, Climate
- **People**: Population, Age structure, Life expectancy, Literacy, Urbanization, Birth/Death/Infant mortality rates
- **Economy**: GDP, GDP per capita, Budget, Public debt, Inflation, Unemployment, Exports/Imports
- **Energy**: Electricity production/consumption, Oil/Petroleum, Natural gas, CO2 emissions
- **Military**: Military expenditures, Personnel
- **Communications**: Telephones, Internet users, Broadband
- **Transportation**: Airports, Railways, Roadways, Waterways
