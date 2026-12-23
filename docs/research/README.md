# Pack4Brand Research Library

Research evidence and source data, dated 2026-12-05 unless otherwise stated.

## Repository files

The research tables have been migrated as 14 CSV files. The original workbooks/files are retained in the user's local backup; the repository uses CSV as the working, machine-readable dataset.

### Competitor analysis
- `Competitor_Analysis_竞品数据库.csv` — competitor records.
- `Competitor_Analysis_重点对比.csv` — selected competitor comparison.
- `Competitor_Analysis_说明.csv` — dataset notes.

### Keyword research
- `Keyword_Research_关键词数据库.csv` — keyword candidates and available metrics.
- `Keyword_Research_SERP观察.csv` — SERP observations.
- `Keyword_Research_已有数值.csv` — subset with available numeric values.
- `Keyword_Research_说明.csv` — dataset notes.

### Keyword clusters and page planning
- `Keyword_Clusters_主题集群.csv` — topic clusters.
- `Keyword_Clusters_页面规划.csv` — proposed page mapping.
- `Keyword_Clusters_执行优先级.csv` — execution priority.
- `Keyword_Clusters_说明.csv` — dataset notes.

### Source register
- `Source_Register_来源登记.csv` — source records.
- `Source_Register_引用索引.csv` — citation/reference index.
- `Source_Register_说明.csv` — dataset notes.

## Interpretation rules

- These are dated research deliverables, not live supplier confirmations.
- Candidate product categories, market rankings, buyer volume ranges and SEO priorities are hypotheses unless separately verified.
- Keyword data is incomplete: most volume/KD/CPC values are N/A; the UK values must not be generalized to other countries.
- SERP observations were proxy observations, not direct Google screenshot audits.
- The research recommends validation of landed cost, margin, samples, QC and fulfilment before expanding traffic or pages.

## Migration status

- The 14 CSV files listed above are present in `docs/research/` on the repository's default branch.
- The user reports removing the original research files from Notion and retaining a local backup. The Notion research page currently still displays 14 CSV attachments with filenames matching the GitHub copies; no Notion attachments have been deleted in this migration step.
- The original Excel workbooks are not duplicated in this repository. The CSV working copies are the repository versions.
- Four narrative research documents are now present: `Market_Research.md`, `Customer_Research.md`, `SEO_Content_Strategy.md`, and `Executive_Summary.md`. The separate `DESIGN_-figma.md` design-specification file was intentionally not transferred because it is not needed; the canonical design standard is `docs/design-context.md`.
