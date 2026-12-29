# Changelog

## 2026-12-29 — Staged Dataset Updates (`GK-LD-001 v0.5.0` & `GK-LD-002 v0.7.0` — STAGED)

- **GK-LD-001 (`v0.4.1` → `v0.5.0` STAGED):**
  - Directly fetched and visually verified Official Gazette PDF `https://www.resmigazete.gov.tr/eskiler/2026/11/20261118-3.pdf` (`HTTP 200 OK`, `180,082` bytes, 3 pages, `SHA-256: c9df852fd66992f01aa91de8c54137fdb1370b2542885b1822de49d725a7baa3`) against all 15 records.
  - Updated `as_of`, `legal_reviewed_on`, and `source_checked_on` to `2026-12-29`; updated record-level `evidence_status` from uploaded-copy to direct-Official-Gazette-PDF verification; preserved prior `v0.4.1` attorney-supplied PDF hash (`54a24eae...`) in provenance notes.
  - Marked `status: "STAGED"`; preserved prior `v0.4.1` Zenodo DOI (`10.5281/zenodo.24686659`) strictly for `v0.4.1` (`version_doi: null` for `v0.5.0`).
- **GK-LD-002 (`v0.6.0` → `v0.7.0` STAGED):**
  - Updated `source_review_date`, `legal_reviewed_on`, and record-level `source_checked_on` to `2026-12-29`.
  - Integrated verified post-12 December 2023 implementing updates through end-2026: TCMB KKM termination (`15 Feb 2025` corporate; `23 Aug 2025` Press Release `2025-45` individual excluding YUVAM), formal repeal of Communiqués `2021/14` & `2021/16` via Communiqués `2026/1` & `2026/2` (`24 Jan 2026`), YUVAM `2022/7` carve-out caveat, TCMB Citizenship FX Instruction amended effective `1 Oct 2026`, Presidential Decision No. `10041` (`9 Jul 2025`, Official Gazette `32951` stopaj rates), and SPK Principle Decisions `i-SPK.37.10` (`75/1899`) & `i-SPK.37.11` (`88/2084`).
  - Synchronized both root and `citizenship-investment-routes/` JSON/CSV files and `dataset-schema.json`.
  - Marked `status: "STAGED"`; preserved prior `v0.6.0` Zenodo DOI (`10.5281/zenodo.24801582`) strictly for `v0.6.0` (`version_doi: null` for `v0.7.0`).
- **Catalogue, Metadata & Integrity:**
  - Updated `index.json`, `datapackage.json`, `codemeta.json`, `README.md`, `CITATION.cff`, and recomputed root and subdirectory `SHA256SUMS.txt`.
  - Added `PRIMARY_LEGAL_SOURCE_VERIFICATION_REPORT_2026-12-29.md` and `VERSION_DIFF_SUMMARY_2026-12-29.md` in handover bundle.

## 2026-12-29 — Repository documentation (`2ea5b27a48ccd790e2210c862181ce524afa3292`)

- Documented existing dataset versions and persistent identifiers (`CHANGELOG.md` added on `main`).
- No changes to dataset records, JSON/CSV files, checksums, or Zenodo releases in that commit.

## Existing published datasets (Zenodo Archived)

- GK-LD-001 — version `0.4.1`, 15 records. Version DOI: https://doi.org/10.5281/zenodo.24686659 (Concept DOI: https://doi.org/10.5281/zenodo.24686658).
- GK-LD-002 — version `0.6.0`, 13 records. Published 2026-12-04. Version DOI: https://doi.org/10.5281/zenodo.24801582 (Concept DOI: https://doi.org/10.5281/zenodo.24801581).
- 2026-12-13: GK-LD-002 amendment-history follow-up documented in README and catalogue; archived data unchanged.

See [README](README.md), [catalogue](index.json) and [license](LICENSE.md) for scope and limitations.
