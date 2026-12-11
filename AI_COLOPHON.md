# AI Engineering Colophon (OpenSci-XLSX-Errata-2026)

- **Zero-LLM Data Generation:** All `16.91B` cells across `273,303` valid `CC BY`/`CC0` OOXML workbooks were parsed strictly deterministically by Python stdlib `zipfile` + `xml.etree.ElementTree` (zero macro execution, zero LLM classification).
- **AI Assistance:** AI assisted in authoring the multi-process streaming runner, unit tests, PII redaction patterns, and analysis scripts. Unit tests caught a real regex word-boundary bug (`Sample_ID`), and manual spot-checking caught relative `/personal/` SharePoint paths and `t="str"` cached-formula classification before finalization.
- **Integrity:** `273,480 / 273,480` (`100%`) NLM MD5 matches, `0` license violations, `0` PII leaks, `30/30` manual random-sample precision, and `4,488 / 4,488` (`100%`) verified active unretracted against Crossref's `74,590`-row Retraction Watch CSV.
- **Source Attribution:** NIH NLM NCBI PubMed Central (PMC) Article Datasets on AWS was accessed on 2026-12-10 from https://registry.opendata.aws/ncbi-pmc.
