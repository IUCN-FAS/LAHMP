# Practice code mapping in `data/indicators.json`

The B1/B2 practice links in `data/indicators.json` were extracted from the Word indicator profiles. Those profiles use an **older practice numbering** than `data/practices.json`. For example, P19 in the profiles is "Plant trees and restore woody vegetation"; P19 in `practices.json` is "Optimise irrigation efficiency". `data/abiotic.json` already uses the current numbering.

## Converted (2026-12-15, validated by A. Handley)

| Old code (profiles) | Meaning in profiles | Current code |
| --- | --- | --- |
| P10 | Agroforestry integration | P26 |
| P11 | Reduce or eliminate synthetic pesticides | P06 (except profile 9, see below) |
| P20 | Manage hedgerows and shelter belts | P31 |
| P21 | Reduce or eliminate synthetic nitrogen fertiliser | P05 |
| P23 | Wildflower and herb seeding | P30 |
| P25 | Green manure incorporation | P03 |

Unchanged meaning: P01–P05, P08, P17, P39. P12 is close but still to be confirmed.

## Still in the OLD numbering — do not read with the current catalogue

- **P13** (rotational grazing / livestock exclusion from water margins)
- **P14** (delay first cut)
- **P16** (buffer strips and riparian zone management)
- **P19** (plant trees and restore woody vegetation)
- **P11 in profile 9** (Dung beetles: targeted antiparasitic drug use; nearest current practice is P16, which would collide with old P16)

The current catalogue has no exact equivalent for these. They await a decision by the IUCN team.

The Excel sources in `raw/` still carry the old numbering. Do not run `export/convert.py` until they are aligned.
