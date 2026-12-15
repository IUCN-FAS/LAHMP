# Practice code mapping in `data/indicators.json`

The B1/B2 practice links in `data/indicators.json` were extracted from the Word indicator profiles. Those profiles use an **older practice numbering** than `data/practices.json`. For example, P19 in the profiles is "Plant trees and restore woody vegetation"; P19 in `practices.json` is "Optimise irrigation efficiency". `data/abiotic.json` already used the current numbering.

As of 2026-12-15, every code in `data/indicators.json` uses the **current** numbering. Decisions were validated by A. Handley; the mappings themselves are proposals by Claude, based on the wording in each profile.

## One-to-one mappings

| Old code (profiles) | Meaning in profiles | Current code |
| --- | --- | --- |
| P10 | Agroforestry integration | P26 |
| P11 | Reduce or eliminate synthetic pesticides | P06; profile 9 (targeted antiparasitic drug use): P16 |
| P14 | Delay first cut | **P44** (new practice, draft — see below) |
| P20 | Manage hedgerows and shelter belts | P31 |
| P21 | Reduce or eliminate synthetic nitrogen fertiliser | P05 |
| P23 | Wildflower and herb seeding | P30 |
| P25 | Green manure incorporation | P03 |

Unchanged meaning: P01–P05, P08, P12, P17, P39.

## Context-dependent mappings (by profile)

| Old code | Profiles | Current code |
| --- | --- | --- |
| P13 grazing | 6, 7, 8, 9, 16, 28, 32, 33, 34, 37 | P21 |
| P13 livestock exclusion from water margins | 17, 18, 21, 31, 38 | P18 |
| P16 buffer strips, field side | 10, 11, 12, 15, 16, 19, 20, 22, 28, 29, 30, 33, 34 | P30 |
| P16 buffer strips, water side | 17, 18, 25, 31, 38 | P33 |
| P19 tree planting | 19, 30 | P31 |
| P19 tree planting | 33, 34, 37 | P29 |
| P19 tree planting | 18, 21, 31, 38 | P18 |
| P19 structures, log piles, nest sites | 23, 24, 26 | P32 |

**Inferred, no wording in the profile** (draft profiles 37 and 38, and P16 in profiles 19 and 22): mapped by indicator type (aquatic or terrestrial). These need checking.

## P44 — new practice (draft)

"Adapt mowing regimes: delayed first cut and sectional cutting" was added to `data/practices.json`. The current catalogue had no practice for it. Its rationale, Block 4/5/6 links, applicability and checklist are a **draft by Claude** and must be validated by the IUCN team. It also needs adding to `raw/LAHMP_Practice_Matrix.xlsx`.

The Excel sources in `raw/` still carry the old numbering. Do not run `export/convert.py` until they are aligned.
