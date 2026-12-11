# Benign Exclusions (OpenSci-XLSX-Errata-2026)

Over 16.6 million benign error-like cells were explicitly excluded from Tier-1 errata counts:
- `12,556,264` static `#N/A` cells (`2,203` workbooks, no formula)
- `2,339,998` static SPSS `#NULL!` cells (`432` workbooks, no formula)
- `1,052,528` intentional `=NA()` and non-lookup `IF(..., NA())` chart-gap sentinels (`76` workbooks)
- `448,103` empty trailing-row `#DIV/0!` cells (`455` workbooks)
- `156,134` non-`CC BY`/`CC0` workbooks and `3,370` oversize `>25 MB` workbooks are excluded and logged in `exclusion_audit.json`.
