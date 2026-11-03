# Observational study: backup and validation status

Updated: 4 November 2026. This is a documentation checkpoint from the reviewed conversation and accessible artifacts, not a fresh SQL or Desktop validation.

## What is preserved here

- Existing Rolleston S01-S03 learning scripts, preserved as historical artifacts.
- The complete `rolleston_analytics_spec_v1.json` retrieved from its saved version 2 (modified 28 October 2026).
- Companion [report quality controls](../../specs/report-quality-controls.json), including the LA6 correction and export acceptance gates.
- The [PDF review and outstanding defects](pdf-review.md).

The report is a retrospective observational study of personal TA/support participation. It is distinct from this repository's original synthetic handover-contract experiments. Neither is an official contractor record or an employer-approved system.

## Historical verification

Martin supplied successful SSMS results from the development database. A local agent subsequently reported matching live DAX results. These are historical pre-correction counts, not a claim about the current database:

| Case/swing | Shifts | Activity IDs | Links | Dependency entries | Contexts |
|---|---:|---:|---:|---:|---:|
| Rolleston S01 | 10 | 8 | 12 | 5 | 5 |
| Hail Creek | 9 | 4 | 9 | 0 | 5 |
| Rolleston S02 | 9 | 8 | 10 | 1 | 5 |
| Rolleston S03 | 10 | 4 | 14 | 5 | 8 |
| Total | 38 | 24 | 45 | 11 | 23 |

Manual integrity checks returned no duplicate keys, orphans, cross-case links, or unassigned activities/shifts at that point. Structural integrity did not prove semantic correctness: the LA6 temporal assignment problem was identified later.

The local agent reported an evidence matrix of 36 selected narrative units, not 36 independent operational events. The actual CSV and local PBIP are not included in this checkpoint.

## Confirmed correction: LA6

Martin described four nights in LA6. Thermal assistance belonged to the same work front; specific nights of thermal support were not established. The historical load distributes thermal support across shifts 6-9. That mapping must not be treated as four additional nights, four measured interventions, or confirmed daily presence.

The SQL scripts remain historical backups. No corrective SQL migration was executed during this GitHub update. Reconcile the local source and report before claiming the correction is complete.

## Report implementation versus validation

The local agent reported six pages, English editorial fields and case-filter fixes. Earlier model queries matched historical counts. The latest reviewed export, `MiningLab_Rolleston_S01(3).pdf`, then showed an incomplete-data warning, blank assignment KPIs and empty assignment visuals. This is a regression and an unresolved release blocker, not a finished stakeholder deliverable.

Checkpoint hashes reported by the local agent include `10729d4`, `c4aad49`, `6f65522`, `c29dfdd`, `d12a0f3` and `9948976`. They are provenance references only: this update does not import those local commits or their file trees.

## Still needed for a complete recoverable backup

1. The current PBIP together with its entire Report and SemanticModel directories.
2. A current development schema-and-data export, including Hail Creek and any later loaded cases.
3. The actual evidence matrix, review corrections and local study documents.
4. Any pending local patches and a manifest identifying the active version.
5. Successful refresh, post-correction SQL/DAX results and a legible new PDF.

Later Rolleston and Saraji captures are outside the four-case snapshot above. They must be incorporated from their source records; their absence from this snapshot does not mean no later fieldwork occurred.

## Next execution block

Resolve incomplete model tables first, apply source-backed LA6 corrections and audit equivalent patterns elsewhere, reconcile data and visual row sets, then finish export layout. Do not restore old totals artificially or hide blanks with zero.
