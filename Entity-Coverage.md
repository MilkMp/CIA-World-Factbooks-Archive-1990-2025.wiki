# Entity Coverage

The archive tracks **281 entities** across 36 years. Not all entities appear every year -- countries are born, dissolve, merge, and change names over time.

---

## Entity Types

| Type | Count | Description |
|------|-------|-------------|
| `sovereign` | 190 | Independent nations (e.g. United States, China, Brazil) |
| `territory` | 67 | Dependent territories (e.g. Guam, Bermuda, French Polynesia) |
| `misc` | 7 | Non-country entries (e.g. World, European Union, oceans) |
| `disputed` | 6 | Contested territories (e.g. West Bank, Gaza Strip, Paracel Islands) |
| `freely_associated` | 3 | Freely associated states (e.g. Palau, Marshall Islands, Micronesia) |
| `crown_dependency` | 3 | Crown dependencies (e.g. Jersey, Guernsey, Isle of Man) |
| `special_admin` | 2 | Special administrative regions (Hong Kong, Macau) |
| `dissolved` | 2 | States that no longer exist (e.g. Serbia and Montenegro) |
| `antarctic` | 1 | Antarctica |

---

## Coverage Over Time

The number of tracked entities changed as the geopolitical landscape shifted:

- **1990-1991**: ~247-249 entities (pre-Soviet collapse)
- **1992-1993**: Jump to 264-266 as post-Soviet states appear
- **2000s**: Peak around 268-274 entities
- **2021-2025**: Stabilized at 260 entities (JSON era)

### Notable Appearances and Disappearances

**Entities that appear mid-archive:**
- Post-Soviet states (1992+): Estonia, Latvia, Lithuania, Kazakhstan, Ukraine, etc.
- Post-Yugoslav states (1992+): Croatia, Slovenia, Bosnia, etc.
- Eritrea (1993+): After independence from Ethiopia
- Timor-Leste (2002+): After independence from Indonesia
- South Sudan (2011+): After independence from Sudan
- Kosovo: Appears in later editions

**Entities that disappear:**
- Soviet Union: Present in 1990-1991, gone by 1992
- Yugoslavia: Dissolves through the 1990s
- Serbia and Montenegro: Splits into separate entries (2006)
- Netherlands Antilles: Dissolved 2010

---

## Querying Entity Coverage

### Find all years an entity appears:
```sql
SELECT c.Year, c.Name, c.Code, c.Source
FROM Countries c
JOIN MasterCountries mc ON c.MasterCountryID = mc.MasterCountryID
WHERE mc.CanonicalName = 'Soviet Union'
ORDER BY c.Year;
```

### Find entities by type:
```sql
SELECT CanonicalName, EntityType, ISOAlpha2
FROM MasterCountries
WHERE EntityType = 'dissolved'
ORDER BY CanonicalName;
```

### Find entities that appear in fewer than 36 years:
```sql
SELECT mc.CanonicalName, mc.EntityType,
       MIN(c.Year) AS FirstYear, MAX(c.Year) AS LastYear,
       COUNT(DISTINCT c.Year) AS YearsPresent
FROM MasterCountries mc
JOIN Countries c ON c.MasterCountryID = mc.MasterCountryID
GROUP BY mc.MasterCountryID, mc.CanonicalName, mc.EntityType
HAVING COUNT(DISTINCT c.Year) < 36
ORDER BY YearsPresent;
```

---

## FIPS vs. ISO Codes

The CIA World Factbook uses **FIPS 10-4** country codes (stored in `Countries.Code` and `MasterCountries.CanonicalCode`), not ISO 3166. Some notable differences:

| Entity | FIPS | ISO |
|--------|------|-----|
| China | `CH` | `CN` |
| Germany | `GM` | `DE` |
| Japan | `JA` | `JP` |
| South Korea | `KS` | `KR` |
| Switzerland | `SZ` | `CH` |

The `ISOCountryCodes` reference table and `MasterCountries.ISOAlpha2` column provide ISO mappings for cross-referencing with other datasets.
