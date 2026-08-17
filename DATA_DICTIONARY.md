# Data dictionary

## `included_reports.csv`

Each row represents one included report after removal of five exact duplicate database records. `Fresh ID` is an internal stable report identifier retained to preserve the audit trail. Empty or `NR` values indicate that the item was not reported or could not be determined from the available evidence; they must not be interpreted as evidence of absence.

Key fields include publication year and country; population and sample denominators; instrumental modality; view and input unit; automation class; task; algorithm; reference standard; validation design; performance reporting; external validation; explainability; evidence source; and extraction confidence.

## `reference_audit.csv`

One row per included report. `Status` records the final package-level verification outcome. A DOI can identify an individual article or, for certain conference abstracts, a supplement/proceedings container.

## `duplicate_resolution.csv`

Contains the nine repeated-DOI pairs reviewed during reconciliation. `Collapse` means that the second identifier was an exact duplicate database record. `Retain` means that the records represent distinct titled reports sharing a container DOI.

## `prisma_counts.csv`

Contains the reconciled screening and inclusion counts. The final study count is lower than the report count because three companion-report relationships were collapsed at the study-family level.
