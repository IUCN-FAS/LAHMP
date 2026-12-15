# Back-port list: changes made in `data/*.json` and not in the Excel workbooks

Status: 2026-12-15, main at PR #10. Keep this file up to date with every data PR.

**Why this file exists.** The site reads `data/*.json`. Since April 2026 all corrections have been made in the JSON only. The Excel workbooks in `raw/` (and on SharePoint) do not contain them. They will be back-ported in one pass once A. Handley's revised workbooks (pressure × challenge matrix, definitions) are final. Until then, do not run `export/convert.py`.

## 1. `export/convert.py` is out of date (verified 2026-12-15)

Even with correct Excel files, running it today would break the site. It rebuilds `reference.json` and `indicators.json` from scratch and does not produce these fields, which the site uses:

| File | Fields not produced by `convert.py` |
| --- | --- |
| `reference.json` | `block2_land_uses`, `block31_crop_categories`, `block31_crops`, `block32_livestock`, `land_use_crosswalk`, `narrative_efg_by_land_use` |
| `indicators.json` | `level1/2/3_reference_link`, `level1/2/3_equipment`, `level1/2/3_seasonal_primary`, `level1/2/3_seasonal_secondary`, `abiotic_precursor_linkages` |
| other | `grid_index.json`, `metadata.json` are not produced |

Also: `pressure_to_challenge_mapping` and `challenge_to_service_mapping` are **derived from the practice matrix**, not read from a dedicated table. A new pressure × challenge matrix needs either a new reader in `convert.py` or a direct JSON import. Decision to take when the matrix is ready.

## 2. Changes to back-port

### 2.1 Practice codes in indicator B1/B2 links (`indicators.json`, PR #2 and earlier)

All B1/B2 codes were converted from the old profile numbering to the current catalogue. Full table: [`docs/practice_code_mapping.md`](practice_code_mapping.md). Excel: `LAHMP_Indicator_Linkage_Matrix_Populated.xlsx`, B1 and B2 columns.

### 2.2 New practice P44 (`practices.json`, PR #2 and #3)

Draft content, to be validated by the IUCN team. Excel: `LAHMP_Practice_Matrix.xlsx`, new row.

| Field | Value |
| --- | --- |
| p_code | P44 |
| name | Adapt mowing regimes: delayed first cut and sectional cutting |
| theme | Habitat and Landscape Management |
| rationale | Delaying the first cut of hay meadows, grass margins and mown inter-rows until after the main flowering and nesting period, and leaving uncut sections or rotating cutting dates, lets plants set seed and gives invertebrates, ground-nesting birds and small mammals time to complete key life stages. |
| approach_origins |  |
| block4_pressures | [19, 27] |
| block5_challenges | [19, 21, 23, 25, 33] |
| block6_services | [27, 28, 30] |
| hard_prerequisites | Mown grassland, hay meadow, mown field margin or mown inter-row present. |
| primary_applicability | ["Grassland", "Pasture", "Extensive Annual Cropland", "Intensive Annual Cropland", "Permanent Crops"] |
| transformative_applicability | [] |
| prescreen_question | null |
| applicable_scale | Field |
| relevant_efgs | ["T7.1", "T7.2", "T7.5"] |
| implementation_constraints | Later cutting lowers forage quality of the first cut; timing must be set for local flowering and nesting periods. |
| tape_mapping |  |
| field_observation_checklist | 1. Has the meadow, margin or inter-row been mown since the last visit? (Yes — note date / No) 2. Was the first cut after the locally agreed date? (Yes / No / Unknown) 3. Are uncut sections or refuges left at each cut? (Yes / No) |
| evidence_correct | First cut after the agreed date. Flowering plants setting seed before cutting. Uncut sections or refuges visible after each cut. |
| evidence_non_implementation | Whole area cut before or during the main flowering period. No uncut sections left. |

### 2.3 Reference links emptied or shortened (`indicators.json`, PR #7)

DOIs not found in Crossref, or pointing to an unrelated publication, were removed (checked 2026-12-15 against Crossref metadata only). Excel: reference link column of the level concerned.

| Profile | Name | Level | Before | After |
| --- | --- | --- | --- | --- |
| 1 | Soil bacteria and microbial communities | 1 | `https://doi.org/10.1016/j.apsoil.2017.10.021` | empty |
| 2 | Mycorrhizal fungi | 1 | `https://doi.org/10.2134/jeq2004.0355` | empty |
| 2 | Mycorrhizal fungi | 2 | `https://doi.org/10.1111/j.1469-8137.1980.tb04805.x ; https://doi.org/10.1023/A:1004347701584` | `https://doi.org/10.1023/A:1004347701584` |
| 3 | Nematodes | 3 | `https://doi.org/10.1016/S0929-1393(01)00063-1` | empty |
| 4 | Springtails | 1 | `https://doi.org/10.1023/A:1008637201199` | empty |
| 4 | Springtails | 3 | `https://doi.org/10.1016/j.agee.2004.02.009 (Parisi et al. 2005)` | empty |
| 5 | Oribatid mites | 1 | `No primary DOI for original Berlese protocol — see ISO 23611-2:2006` | empty |
| 5 | Oribatid mites | 2 | `https://doi.org/10.1016/j.agee.2004.02.009` | empty |
| 5 | Oribatid mites | 3 | `https://doi.org/10.2307/2404838 (van Straalen & Verhoef 1997)` | empty |
| 6 | Earthworms | 1 | `https://ldsf.thegrit.earth / https://ecdysis.bio/1000-farms` | `https://ldsf.thegrit.earth` |
| 6 | Earthworms | 3 | `https://doi.org/10.1111/1755-0998.12706` | empty |
| 7 | Terrestrial snails and slugs | 1 | `https://doi.org/10.1017/S000748530600728X` | empty |
| 7 | Terrestrial snails and slugs | 2 | `https://doi.org/10.1017/S000748530600728X` | empty |
| 7 | Terrestrial snails and slugs | 3 | `https://doi.org/10.1007/978-1-4615-0377-0` | empty |
| 8 | Ants | 1 | `https://doi.org/10.1111/j.1466-8238.2005.00156.x` | empty |
| 8 | Ants | 2 | `https://doi.org/10.1111/j.1466-8238.2005.00156.x` | empty |
| 8 | Ants | 3 | `https://doi.org/10.1023/A:1008643409877` | empty |
| 9 | Dung beetles | 1 | `https://doi.org/10.1111/j.1365-2435.2008.01396.x` | empty |
| 9 | Dung beetles | 2 | `https://doi.org/10.1111/j.1365-2435.2008.01396.x` | empty |
| 9 | Dung beetles | 3 | `https://doi.org/10.1111/j.1365-2435.2008.01396.x` | empty |
| 10 | Ground beetles and rove beetles | 1 | `https://doi.org/10.1078/1439-1791-00143` | empty |
| 11 | Spiders | 1 | `https://doi.org/10.1016/S0167-8809(99)00040-7` | empty |
| 11 | Spiders | 2 | `https://doi.org/10.1016/S0167-8809(99)00040-7` | empty |
| 11 | Spiders | 3 | `https://doi.org/10.1016/S0167-8809(99)00040-7` | empty |
| 12 | Parasitic wasps | 1 | `https://doi.org/10.1016/S0167-8809(99)00034-1` | empty |
| 12 | Parasitic wasps | 2 | `https://doi.org/10.1016/S0167-8809(99)00034-1` | empty |
| 12 | Parasitic wasps | 3 | `https://doi.org/10.1016/S0167-8809(99)00034-1` | empty |
| 15 | Butterflies and moths | 2 | `https://doi.org/10.1111/icad.12012` | empty |
| 16 | Grasshoppers and crickets (Orthoptera) | 2 | `https://doi.org/10.1111/j.1365-2664.2002.00683.x` | empty |
| 16 | Grasshoppers and crickets (Orthoptera) | 3 | `https://doi.org/10.3897/BDJ.4.e8050` | empty |
| 17 | Aquatic macroinvertebrates | 2 | `https://doi.org/10.1007/s10750-009-9736-7` | empty |
| 17 | Aquatic macroinvertebrates | 3 | `https://doi.org/10.1007/s10750-009-9736-7` | empty |
| 18 | Fish | 1 | `https://doi.org/10.1111/1755-0998.12300` | empty |
| 18 | Fish | 2 | `https://doi.org/10.1111/1755-0998.12300` | empty |
| 18 | Fish | 3 | `https://doi.org/10.1111/1755-0998.12300` | empty |
| 20 | Farmland birds | 3 | `https://doi.org/10.1016/S0006-3207(01)00145-X` | empty |
| 21 | Frogs and toads | 2 | `https://doi.org/10.1111/j.1365-2486.2009.02083.x` | empty |
| 21 | Frogs and toads | 3 | `https://doi.org/10.1126/science.1094672` | empty |
| 25 | Small carnivores | 1 | `https://doi.org/10.1017/9781108164344` | empty |
| 25 | Small carnivores | 2 | `https://doi.org/10.1111/2041-210X.12432` | empty |
| 25 | Small carnivores | 3 | `https://doi.org/10.1017/9781108164344` | empty |
| 26 | Birds of prey and owls | 1 | `https://doi.org/10.1017/CBO9780511565786` | empty |
| 26 | Birds of prey and owls | 2 | `https://doi.org/10.1017/CBO9780511565786` | empty |
| 26 | Birds of prey and owls | 3 | `https://doi.org/10.1017/CBO9780511565786` | empty |
| 27 | Arable field vegetation | 2 | `https://doi.org/10.1046/j.1365-2664.2003.00781.x` | empty |
| 29 | Field margin and uncropped boundary vegetation | 1 | `https://doi.org/10.1016/S0167-8809(02)00011-2` | empty |
| 29 | Field margin and uncropped boundary vegetation | 2 | `https://doi.org/10.1016/S0167-8809(02)00011-2` | empty |
| 30 | Hedgerow and woody boundary vegetation | 1 | `https://doi.org/10.1111/j.1365-2664.2000.00482.x` | empty |
| 30 | Hedgerow and woody boundary vegetation | 2 | `https://doi.org/10.1006/jema.2000.0370` | empty |
| 31 | Aquatic and riparian vegetation | 2 | `https://doi.org/10.1111/j.1365-2427.1999.tb01165.x` | empty |
| 31 | Aquatic and riparian vegetation | 3 | `https://doi.org/10.1016/j.scitotenv.2015.11.107` | empty |
| 35 | Invasive plant species | 3 | `https://doi.org/10.1007/s10530-010-9700-7` | empty |

### 2.4 New tables, not present in any workbook (`reference.json`)

| Key | PR | Content | Status |
| --- | --- | --- | --- |
| `land_use_crosswalk` | #5 | Block 2 land use → terms used in indicator and practice data | Proposal by Claude; merged by A. Handley, content not reviewed by the IUCN team |
| `narrative_efg_by_land_use` | #10 | Block 2 land use → EFGs named in the Step 4 narrative | Proposal by Claude, **not yet validated** |

Decide whether these stay hand-maintained in JSON or get their own sheet.

### 2.5 Manual JSON edits made by the former developer (before December 2026)

Listed in `CLAUDE.md`, "Known issues". Not yet in the Excel:

- B1/B2 linkages of draft profiles 14, 19, 22, 23, 37, 38.
- `F3.3` added to `relevant_efgs` of profiles 1, 6, 17, 18.
- P06 as B2 for profiles 10–13 and as B1 for profiles 1, 6; P36 as B2 for profiles 1, 2 and as B1 for profile 6. (Codes now in current numbering, see 2.1.)

## 3. Code-only changes (nothing to back-port)

PR #1 (prerequisite parsing), #3 (tooltips), #4 (prerequisites, pre-screen, hedgerow rule, keywords, convert guard), #6 (map pre-ticking), #8 (keyboard, labels), #9 (step 1 checks), and the narrative logic of #10 change `wizard.js`, `styles.css` or `index.html` only.
