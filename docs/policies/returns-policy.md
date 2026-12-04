# Returns Policy

Company rules for consumer returns (withdrawal from purchase). These rules are injected into the decision prompts and are binding for every AI step. Source: the "Gwarancja i zwroty" section shared by all product cards in `course-materials/exercise-data/kb/`.

All dates are counted against the configured business date (default 2026-07-01). The purchase date is day 0. Dates are always computed by code, never by a model.

## RET-1 Return window

A consumer may return a product without giving a reason within 14 days of purchase. Day 14 is the last eligible day; day 15 and later are outside the window.

- Outside the window, a return is **rejected**. The customer may file a complaint instead if the product is defective.

## RET-2 Condition of the product

A return is accepted only when the device:

- shows no signs of use,
- is complete (all items that were in the box),
- is in its original box.

Product-specific notes from the cards apply. Example: for Nexon Tab S8 the stylus is sold separately, so a missing stylus is not a missing item.

## RET-3 Outcome by condition (within the window)

| Condition shown by the image and description | Proposal | Who decides |
|---|---|---|
| No signs of use, nothing indicates missing items or packaging | accepted | AI proposal, confirmed by the support agent |
| Light signs of use or missing non-essential packaging | partial refund | Always the support agent (manual decision) |
| Clear signs of use or damage | rejected | AI proposal, confirmed by the support agent |
| Condition cannot be judged from the image | ask the customer for more information | Support agent |

Completeness and the original box are verified by the service centre when the device is received; the decision message lists this as a next step.

## RET-4 Wrong item delivered

"Wrong item delivered" is a seller-side fault, not a consumer withdrawal. RET-1 and RET-2 do not apply. The case always goes to a manual decision by the support agent; the AI proposal is shown only as a hint.

## RET-5 Reason categories

| Category | Rules applied |
|---|---|
| changed mind | RET-1, RET-2, RET-3 |
| does not meet expectations | RET-1, RET-2, RET-3 |
| wrong item delivered | RET-4 |
