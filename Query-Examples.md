# Query Examples

Ready-to-use SQL queries for common analysis tasks. All queries work with the SQLite database (`factbook.db`).

---

## Basic Pattern

Most queries follow this join pattern:

```sql
SELECT c.Year, mc.CanonicalName, cf.Content
FROM CountryFields cf
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c           ON cf.CountryID = c.CountryID
JOIN MasterCountries mc    ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = '<field name>'
  AND fm.IsNoise = 0
  AND mc.CanonicalName = '<country name>'
ORDER BY c.Year;
```

**Always filter `fm.IsNoise = 0`** to exclude parser artifacts. **Always join through `FieldNameMappings`** to get consistent results across years.

---

## 1. Population Time Series

```sql
SELECT c.Year, mc.CanonicalName AS Country, cf.Content AS Population
FROM CountryFields cf
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c          ON cf.CountryID = c.CountryID
JOIN MasterCountries mc   ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = 'Population'
  AND mc.CanonicalName = 'United States'
  AND fm.IsNoise = 0
ORDER BY c.Year;
```

---

## 2. GDP Comparison Across G7

```sql
SELECT c.Year, mc.CanonicalName AS Country, cf.Content AS GDP_PerCapita
FROM CountryFields cf
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c          ON cf.CountryID = c.CountryID
JOIN MasterCountries mc   ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = 'Real GDP per capita'
  AND mc.CanonicalName IN (
      'United States', 'United Kingdom', 'France',
      'Germany', 'Italy', 'Japan', 'Canada'
  )
  AND fm.IsNoise = 0
ORDER BY c.Year, mc.CanonicalName;
```

---

## 3. Military Expenditures Trend

```sql
SELECT c.Year, mc.CanonicalName AS Country,
       fv.NumericVal AS Pct_GDP, fv.DateEst
FROM FieldValues fv
JOIN CountryFields cf   ON fv.FieldID = cf.FieldID
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c         ON cf.CountryID = c.CountryID
JOIN MasterCountries mc  ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = 'Military expenditures'
  AND fv.SubField LIKE '%GDP%'
  AND mc.CanonicalName = 'Russia'
  AND fm.IsNoise = 0
ORDER BY c.Year;
```

---

## 4. Entity Type Breakdown

```sql
SELECT EntityType, COUNT(*) AS Count,
       GROUP_CONCAT(CanonicalName, ', ') AS Examples
FROM MasterCountries
GROUP BY EntityType
ORDER BY Count DESC;
```

---

## 5. Countries That Appear and Disappear

```sql
SELECT mc.CanonicalName, mc.EntityType,
       MIN(c.Year) AS FirstYear, MAX(c.Year) AS LastYear,
       COUNT(DISTINCT c.Year) AS YearsPresent
FROM MasterCountries mc
JOIN Countries c ON c.MasterCountryID = mc.MasterCountryID
GROUP BY mc.MasterCountryID, mc.CanonicalName, mc.EntityType
HAVING COUNT(DISTINCT c.Year) < 36
ORDER BY FirstYear, mc.CanonicalName;
```

---

## 6. Full-Text Search

```sql
SELECT c.Year, c.Name, cf.FieldName,
       SUBSTR(cf.Content, 1, 200) AS Preview
FROM CountryFieldsFTS fts
JOIN CountryFields cf ON fts.rowid = cf.FieldID
JOIN Countries c      ON cf.CountryID = c.CountryID
WHERE CountryFieldsFTS MATCH 'nuclear weapons'
ORDER BY c.Year DESC
LIMIT 20;
```

---

## 7. Top 20 Countries by Land Area (2025)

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

---

## 8. Life Expectancy by Gender Over Time

```sql
SELECT c.Year,
       MAX(CASE WHEN fv.SubField = 'male' THEN fv.NumericVal END) AS Male,
       MAX(CASE WHEN fv.SubField = 'female' THEN fv.NumericVal END) AS Female
FROM FieldValues fv
JOIN CountryFields cf   ON fv.FieldID = cf.FieldID
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c         ON cf.CountryID = c.CountryID
JOIN MasterCountries mc  ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = 'Life expectancy at birth'
  AND fv.SubField IN ('male', 'female')
  AND mc.CanonicalName = 'Japan'
  AND fm.IsNoise = 0
GROUP BY c.Year
ORDER BY c.Year;
```

---

## 9. Field Name Evolution

See how a field's name changed over the decades:

```sql
SELECT fm.OriginalName, fm.CanonicalName, fm.MappingType,
       fm.FirstYear, fm.LastYear, fm.UseCount
FROM FieldNameMappings fm
WHERE fm.CanonicalName = 'Real GDP (purchasing power parity)'
  AND fm.IsNoise = 0
ORDER BY fm.FirstYear;
```

---

## 10. Internet Users Growth

```sql
SELECT c.Year, mc.CanonicalName AS Country,
       fv.NumericVal, fv.Units
FROM FieldValues fv
JOIN CountryFields cf   ON fv.FieldID = cf.FieldID
JOIN FieldNameMappings fm ON cf.FieldName = fm.OriginalName
JOIN Countries c         ON cf.CountryID = c.CountryID
JOIN MasterCountries mc  ON c.MasterCountryID = mc.MasterCountryID
WHERE fm.CanonicalName = 'Internet users'
  AND fv.SubField = 'total'
  AND mc.CanonicalName = 'China'
  AND fv.NumericVal IS NOT NULL
  AND fm.IsNoise = 0
ORDER BY c.Year;
```

---

## Tips

- **Always use `FieldNameMappings`**: Direct queries on `cf.FieldName` will miss years where the CIA used a different name
- **Filter `IsNoise = 0`**: Excludes ~280 parser artifacts and sub-field labels from the 1994 format
- **Use `FieldValues` for numeric queries**: `CountryFields.Content` is raw text; `FieldValues.NumericVal` is pre-extracted
- **Check `IsComputed`**: Values with `IsComputed = 1` were derived by the parser, not directly stated in the CIA source
- **FTS5 syntax**: Use `AND`, `OR`, `NOT`, and quotes for phrase search (e.g. `"ballistic missile" AND nuclear`)
