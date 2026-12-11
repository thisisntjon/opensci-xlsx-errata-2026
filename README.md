# OpenSci-XLSX Errata Census (2026) — Release v1.0.0

Complete 2024 to 2026 `CC-BY` and `CC0` PubMed Central supplementary Excel workbook census parsed deterministically from `s3://pmc-oa-opendata` (`PMC107`..`PMC138`). Part of the [Open Empirical Errata Ledger](https://simoneresearch.com/errata/opensci-xlsx/).

## Key Census Totals
- **Valid OOXML workbooks audited:** `273,303` across `110,112` articles and `2,875` journals (`16,910,446,906` cells, `140,778,087` formulas)
- **NLM MD5 parity:** `273,480 / 273,480` (`100%`) exact matches, `0` download failures, `30/30` random-sample manual precision
- **Defective workbooks:** `5,341` (`1.954%`, 95% CI `1.903%` to `2.007%`) across `4,488` articles (`4.076%`, 95% CI `3.961%` to `4.194%`)
- **Active unretracted proof:** Cross-join against live Crossref Retraction Watch (`74,590` rows, `65,542` unique DOIs) matched `4 / 110,112` CC-BY articles (`0 / 4` flagged), confirming `4,488 / 4,488` (`100%`) flagged articles are active unretracted literature (see `retraction_watch_proof.json`)
- **Orthogonality:** `95.39%` of flagged workbooks have zero gene-name-to-date mangling cells
- **Peer-reviewed vs preprints:** `1.931%` vs `3.138%` workbook rate (`z = -6.205`, `p = 5.48e-10`)
- **Benign exclusions:** `16.6M` benign error-like cells explicitly excluded (`12.56M` static `#N/A`, `2.34M` static SPSS `#NULL!`, `1.05M` `=NA()` chart-gap sentinels, `448K` trailing-row `#DIV/0!`)

## Full Parquet Release Assets
The full census Parquet tables (`workbooks.parquet`, `errata_cells.parquet`, `hazards.parquet`, `manifest_2024_2026.parquet`, `journal_scorecard_all.csv`, `exclusion_audit.json`, `SHA256SUMS_PARQUET.txt` — ~53 MB total) are attached directly to the [v1.0.0 GitHub Release](https://github.com/thisisntjon/opensci-xlsx-errata-2026/releases/tag/v1.0.0).

## Verify Any Record Live Against AWS S3
```bash
git clone https://github.com/thisisntjon/ssr-verify
PYTHONPATH=ssr-verify/src python -m ssr_verify check .
PYTHONPATH=ssr-verify/src python -m ssr_verify check-s3 PMC12132519.5/media-6.xlsx --md5 03be49625b00532db86bdd5a8ecee7d6
```

## Source Attribution & License
NIH NLM NCBI PubMed Central Article Datasets on AWS (`https://registry.opendata.aws/ncbi-pmc`) was accessed on 2026-12-10. Licensed under **CC-BY-4.0**. See `CITATION.cff`, `AI_COLOPHON.md`, and [simoneresearch.com/errata/opensci-xlsx/](https://simoneresearch.com/errata/opensci-xlsx/).
