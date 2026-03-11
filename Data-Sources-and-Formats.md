# Data Sources & Formats

The CIA World Factbook changed format **at least 10 times** between 1990 and 2025. Each format variant required its own parser.

---

## Source Summary

| Years | Source | Format | Method |
|-------|--------|--------|--------|
| 1990-1995, 1997-1999 | [Project Gutenberg](https://www.gutenberg.org/) | Plain text | 4 format variants across the decade |
| 1996 | [CIA original](https://web.archive.org/web/19970528151800id_/http://www.odci.gov:80/cia/publications/nsolo/wfb-96.txt.gz) + Gutenberg | Plain text | CIA's own text file from Wayback Machine (replaced truncated Gutenberg data for 7 countries) |
| 2000 | [Wayback Machine](https://web.archive.org/) | HTML | Zip download + classic format parser |
| 2001 | Project Gutenberg | Plain text | Text fallback (HTML zip was corrupted on the Wayback Machine) |
| 2002-2020 | Wayback Machine | HTML | Zip archives from cia.gov, 5 parser generations |
| 2021-2025 | [factbook/cache.factbook.json](https://github.com/factbook/cache.factbook.json) | JSON | Git history with year-end commit snapshots |

---

## Text Format Variants (1990-2001)

### 1990 -- `old` format
```
Country: Afghanistan

- Geography

  Total area: 647,500 km2
  Land area: 647,500 km2
```
Headers use `Country: Name`, sections use `- Section`, fields are indented with `Field: value`.

### 1991 -- `tagged` format
```
_@_Afghanistan
_*_Geography
_#_Total area: 647,500 km2
```
Machine-readable tagged markers: `_@_` for country, `_*_` for section, `_#_` for field.

### 1992 -- `colon` format
```
:Afghanistan Geography
Total area: 647,500 km2
```
Colon prefix for country-section header, fields on subsequent lines.

### 1993-1994 -- `asterisk` / `atsign` format
```
*Afghanistan, Geography        (1993)
@Afghanistan, Geography        (1994)
Area:
  total area: 647,500 km2
  land area: 647,500 km2
```
Asterisk (1993) or at-sign (1994) prefix. Multi-line fields with indented sub-values. In 1994, the CIA restructured their internal database -- sub-fields appear at column 0 instead of indented, requiring special handling.

### 1995-2000 -- `atsign` format
```
@Afghanistan:Geography
Area: total area: 647,500 km2; land area: 647,500 km2
```
`@Country:Section` headers with inline field values separated by semicolons.

### 2001 -- `equals` format
```
@Afghanistan
Afghanistan Geography
Area: total area: 647,500 km2; land area: 647,500 km2
```
Tab-separated headers. Used as a text fallback when the 2001 HTML archive was found to be corrupted.

---

## HTML Layout Generations (2000-2020)

| Years | Layout | Key HTML Pattern |
|-------|--------|------------------|
| 2000 | Classic | `<b>FieldName:</b>` inline with section anchors |
| 2001-2008 | Table | `<td class="FieldLabel">` in table rows |
| 2009-2014 | Collapsible | `<div class="CollapsiblePanel">` JavaScript widgets |
| 2015-2017 | Accordion | `<h2 class="question">` expand/collapse sections |
| 2018-2020 | Anchor | `<li id="...">` modern anchor-based layout |

Each layout generation broke the previous parser. A parser that worked on 2006 data would produce garbage on 2010 data.

---

## JSON Era (2021-2025)

The final 5 years used structured JSON from the [factbook/cache.factbook.json](https://github.com/factbook/cache.factbook.json) GitHub repository. Year-end commit snapshots were checked out from git history. JSON content fields sometimes contained embedded HTML which was stripped during parsing.

---

## Year-by-Year Field Counts

| Year | Source | Countries | Fields |
|------|--------|-----------|--------|
| 1990 | Text | 249 | 15,750 |
| 1991 | Text | 247 | 14,903 |
| 1992 | Text | 264 | 17,372 |
| 1993 | Text | 266 | 18,509 |
| 1994 | Text | 266 | 28,633 |
| 1995 | Text | 266 | 19,599 |
| 1996 | Text | 266 | 21,118 |
| 1997 | Text | 266 | 23,405 |
| 1998 | Text | 266 | 23,524 |
| 1999 | Text | 266 | 25,178 |
| 2000 | HTML | 267 | 25,724 |
| 2001 | Text | 265 | 27,281 |
| 2002 | HTML | 268 | 27,430 |
| 2003 | HTML | 268 | 28,676 |
| 2004 | HTML | 271 | 28,958 |
| 2005 | HTML | 271 | 28,728 |
| 2006 | HTML | 274 | 28,962 |
| 2007 | HTML | 266 | 29,103 |
| 2008 | HTML | 263 | 30,755 |
| 2009 | HTML | 260 | 30,818 |
| 2010 | HTML | 262 | 30,805 |
| 2011 | HTML | 263 | 33,635 |
| 2012 | HTML | 271 | 35,192 |
| 2013 | HTML | 269 | 36,731 |
| 2014 | HTML | 268 | 36,680 |
| 2015 | HTML | 268 | 36,870 |
| 2016 | HTML | 268 | 36,804 |
| 2017 | HTML | 268 | 37,046 |
| 2018 | HTML | 268 | 37,285 |
| 2019 | HTML | 268 | 37,394 |
| 2020 | HTML | 268 | 36,687 |
| 2021 | JSON | 260 | 39,714 |
| 2022 | JSON | 260 | 37,344 |
| 2023 | JSON | 260 | 37,558 |
| 2024 | JSON | 260 | 34,838 |
| 2025 | JSON | 260 | 32,594 |

The jump in 1994 (28,633 fields vs. 19,599 in 1995) reflects the CIA's internal database restructure that year, which exposed sub-fields as top-level entries.
