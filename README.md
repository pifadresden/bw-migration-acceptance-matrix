# Practical BW Migration Acceptance Test Matrix

A reusable starting point for defining acceptance checks when modernising a BW landscape. It is not a SAP-specific executable test framework and it does not assume that one particular migration route is correct. The goal is to make the acceptance criteria explicit, measurable and repeatable before implementation.

## 1. Test record

For each test, identify the business owner and technical owner, business definition, reference date, inputs, filters, expected output, observed output, tolerance, execution environment and evidence. Use an agreed frozen baseline; document intentional changes to business logic separately from defects.

| ID | Test | Example input / reference | Expected output | Acceptance rule |
|---|---|---|---|---|
| T01 | Source completeness | Source system and reference-day extract | Source row/record totals reconcile to staging | No unexplained differences |
| T02 | Business grain | Synthetic PO item and version keys | One row per agreed business key/version | Duplicate key count = 0 |
| T03 | Time semantics | Version updated on reference day | Current/as-of snapshots match definitions | All reference cases match |
| T04 | Currency logic | Synthetic EUR and USD values with agreed rate/date | Local and reporting currency reconcile separately | Agreed rounding tolerance; no unexplained difference |
| T05 | Units of measure | Synthetic order of 2 boxes, 10 pieces per box | Quantity reflects selected reporting unit | 20 pieces when converted; original unit retained |
| T06 | Reversals/corrections | Original quantity 10, reversal -3 | Net quantity 7 | Exact match |
| T07 | Delta/replay | Load same batch twice and one changed item | No duplication; changed value reflected once | Replay is idempotent where designed |
| T08 | Missing master data | Synthetic item with unmapped material group | Error or defined unknown-member behaviour | No silent loss |
| T09 | Authorisation | Two test roles with distinct organisational scope | Only authorised data is visible | No forbidden rows visible |
| T10 | Runtime baseline | Same variables, dataset and concurrency assumptions | Target runtime SLO met across agreed repeats | Measured according to agreed test procedure |
| T11 | Recovery | Simulated interruption after a load step | Documented restart and controlled recovery | No wrong or duplicated records |
| T12 | End-to-end report acceptance | Agreed business scenarios and relevant dimensions | Legacy/new figures reconcile or changes approved | Business owner signs off |

## 2. Synthetic reconciliation example

Original reference and new-model results are both compared at the same business grain first. The data below is invented for illustration; it is not customer or production data.

| purchasing_org | currency | old_net_value | new_net_value | delta |
|---|---|---:|---:|---:|
| A100 | EUR | 1250.00 | 1250.00 | 0.00 |
| B200 | EUR | 400.00 | 390.00 | -10.00 |
| C300 | EUR | 650.00 | 660.00 | 10.00 |
| **Total** | EUR | **2300.00** | **2300.00** | **0.00** |

The total agrees, but two organisational-level values do not. This is why reconciliation must run at relevant dimensions and not only over overall totals. A zero total difference does not prove that the migration preserves business semantics.

## 3. Decision log

- Check which differences are intentional and approved.
- Record root cause for each unexplained discrepancy and retest after correction.
- Keep quality and performance acceptance separate: one should not hide failure of the other.
- Define cutover criteria and fallback decisions with both the business and technical owners.

For a broader decision checklist, see [12 questions before starting a BW/4HANA migration](https://farrack.de/wissen/bw-migration-checkliste/) (German).

**Status:** AI-assisted draft template for professional review. Validate every pattern against the actual target architecture and business requirements before applying it. No proprietary SAP code or customer information is included.
