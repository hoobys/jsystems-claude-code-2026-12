# Complaints Policy

Company rules for warranty complaints. These rules are injected into the decision prompts and are binding for every AI step. Source: the "Gwarancja i zwroty" and "Znane problemy" sections of the product cards in `course-materials/exercise-data/kb/`.

All dates are counted against the configured business date (default 2026-07-01). Dates are always computed by code, never by a model.

## CMP-1 Warranty period

The consumer warranty lasts 24 months from the purchase date. The warranty is valid through the same calendar day 24 months later (purchase 2024-07-01 → covered through 2026-07-01). A complaint filed after that day is **rejected**; a paid repair may be offered.

All customers in the PoC are treated as consumers. The 12-month B2B warranty on the cards is not applied (the data has no B2B flag).

## CMP-2 User-caused mechanical damage

Mechanical damage caused by the user (drops, cracks, impacts, liquid or pressure damage beyond the specification) is not covered. Such a complaint is **rejected**; a paid repair may be offered.

## CMP-3 Known issues

A complaint whose symptoms match a known issue listed on the product card is decided by the outcome the card gives for that issue (register below).

- A **qualifying** known issue, within the warranty and without user-caused damage, is **accepted**: repair or replacement under warranty as stated on the card.
- A **non-qualifying** known issue is **rejected** with the explanation from the card (for example: fixed by a firmware update, within the norm, mechanical damage).
- A purchase-date condition in the register is a proxy for the production batch named on the card; code evaluates it from the purchase date.

### Known-issue register

| Product (DB id) | Card | Known issue | Qualifies | Outcome | Purchase-date condition |
|---|---|---|---|---|---|
| Nexon X15 (1) | `nexon-x15.md` | Accelerated battery degradation: below 60% capacity within 6 months, sudden shutdowns at 20-30% indicated charge | yes | Battery or device replacement under warranty | Purchased on or after 2025-10-01 (batches 2025-Q4 and 2026) |
| Nexon X15 Creator (12) | `nexon-x15-creator.md` | Not affected by the X15 battery issue (different 80 Wh cell) | no | Battery complaints follow CMP-4, not CMP-3 | - |
| Aurix ProBook 14 (3) | `aurix-probook-14.md` | Occasional OLED flicker at 90 Hz after driver 31.0.101 | no | Not a hardware defect; fixed by a firmware update | - |
| Aurix View 27Q (8) | `aurix-view-27q.md` | Up to 3 dead subpixels | no | Within the ISO norm; not a defect | - |
| Pixelon P9 Pro (5) | `pixelon-p9-pro.md` | Back glass cracks after a drop from below 1 m | no | Mechanical damage (CMP-2); paid repair possible | - |
| SonicWave ANC 700 (9) | `sonicwave-anc-700.md` | Right earcup crackling with ANC on | yes | Replacement with a new unit | Purchased on or before 2024-10-31 (first batches) |
| Velar Watch 2 (10) | `velar-watch-2.md` | Damage after scuba diving (5 ATM seal) | no | Not covered by warranty (CMP-2) | - |
| Nexon X13 Air (2) | `nexon-x13-air.md` | No serial defects; hinges sensitive to opening the lid by a corner | no | Hinge damage from opening by a corner is user-caused (CMP-2) | - |
| Nexon Tab S8 (7) | `nexon-tab-s8.md` | No serial defects; stylus sold separately | - | - | - |
| Pixelon P9 Lite (6), PrimeLink AX6 Router (11), Velar Slim 17 (4) | card per product | No serial defects | - | - | - |

Products without a card (48 of 60) have no known-issue information; CMP-4 applies.

## CMP-4 Other defects within the warranty

A defect that is not a known issue, within the warranty and without user-caused damage, is **accepted** for service diagnosis when the description and the image are consistent with a manufacturing defect. When they are inconsistent or insufficient, the case goes to the support agent or the customer is asked for more information.

## CMP-5 Damaged in transport

"Damaged in transport" is a seller-side fault. CMP-2 does not apply. The case always goes to a manual decision by the support agent; the AI proposal is shown only as a hint.

## CMP-6 Reason categories

| Category | Rules applied |
|---|---|
| battery issue | CMP-1 to CMP-4 |
| connectivity issues | CMP-1 to CMP-4 |
| manufacturing defect | CMP-1 to CMP-4 |
| performance issues | CMP-1 to CMP-4 |
| screen defect | CMP-1 to CMP-4 |
| damaged in transport | CMP-1, CMP-5 |
