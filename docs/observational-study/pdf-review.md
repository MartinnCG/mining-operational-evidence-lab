# Latest reviewed PDF: unresolved release defects

Source: six-page `MiningLab_Rolleston_S01(3).pdf`, inspected in the learning conversation. This review records an intermediate export, not approval of a final report. The PDF and editable PBIP are not backed up by this document.

| Finding | Evidence in the export | Required resolution |
|---|---|---|
| Incomplete model data | All pages carry "Some of the tables have incomplete or no data." | Identify failing tables/partitions and verify successful refresh. |
| Assignment calculation unavailable | Operational, Rolleston and Hail Creek cards show `--`. | Inspect source load, relationships and measures; do not coerce unexplained blanks to zero. |
| Empty visuals | Assignment matrix and case assignment charts have no data. | Verify the actual queries and visual filters after refresh. |
| LA6 correction not demonstrated | Blank visuals do not establish four-night coverage. | Reconcile distinct shift IDs and retain thermal support without unsupported daily precision. |
| Clipped outcomes | Selected Rolleston activity outcomes remain horizontally clipped. | Wrap or summarize text; essential PDF content must fit. |
| Editorial labels | Automatic subtitles still expose implementation field names. | Use clear English reader-facing labels. |
| Participant estimate lost | Hail Creek says blade count unavailable. | If relevant, retain Martin's recollection of more than 40 blades over three days as an estimate, not a verified count. |

Improvements visible in this export: Hail Creek shows its four activity records with readable outcome summaries; Rolleston labels six records as selected examples; cross-case evidence availability includes references.

Historical filtering progress: an earlier export incorrectly mixed Hail Creek IDs 9-12 into Rolleston. The subsequent visible rows separated them correctly. This does not validate every slicer state or hidden row in the current live model.

Acceptance requires source reconciliation, case/swing row-set checks and inspection of an actual refreshed render. Parseable PBIR/TMDL and geometry checks alone do not satisfy that requirement.
