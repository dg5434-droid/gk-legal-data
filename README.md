# G&K Partners Law Firm — Open Legal Data

Source-based English legal reference datasets on Turkish investor residence and investment citizenship. Maintained by G&K Partners Law Firm, Istanbul, Türkiye.

- [Legal Data Center](https://www.gkconsultation.com/legal-data-center/)
- [Legal Index](https://www.gkconsultation.com/legal-index/)
- [Official firm website](https://www.gkconsultation.com/)
- [Machine-readable catalogue](https://dg5434-droid.github.io/gk-legal-data/index.json)

**Review copy.** The [local catalogue](index.json) lists the proposed versions. GitHub Pages and archived DOIs refer to previously published data.

## Datasets (Staged Release Handover — 29 December 2026)

| Dataset | Staged Version | Prior Published Version (Zenodo) | Records | Files | Human-readable reference |
|---|---|---|---|---:|---|
| GK-LD-001 — Investor Residence Permit — Presidential Decision No. 11994 | `0.5.0` (**STAGED**) | `0.4.1` (`10.5281/zenodo.24686659`) | 15 | [JSON](investor-residence-11994.json) · [CSV](investor-residence-11994.csv) | [Reference](https://www.gkconsultation.com/legal-data-center-investor-residence-under-decision-no-11994/) |
| GK-LD-002 — Turkish Citizenship Investment Routes | `0.7.0` (**STAGED**) | `0.6.0` (`10.5281/zenodo.24801582`) | 13 | [JSON](citizenship-investment-routes/citizenship-investment-routes.json) · [CSV](citizenship-investment-routes/citizenship-investment-routes.csv) | [Reference](https://www.gkconsultation.com/legal-data-center-turkish-citizenship-investment-routes/) |

These are two datasets. JSON and CSV are alternative representations, not additional datasets. Existing paths and record identifiers remain unchanged. Per-dataset versions in `index.json` take precedence over legacy top-level fields.

## Citation and persistent identifiers (Strict DOI Separation)

> **Important DOI Governance Notice:** Versions `0.5.0` (GK-LD-001) and `0.7.0` (GK-LD-002) are marked **STAGED** pending GitHub release and Zenodo archiving. Existing Zenodo version DOIs identify **only** the previously archived versions (`0.4.1` and `0.6.0`) and are **not** attributed to the staged releases.

- **GK-LD-001 (Concept DOI — all versions):** https://doi.org/10.5281/zenodo.24686658
  - Prior archived `v0.4.1` Version DOI: https://doi.org/10.5281/zenodo.24686659
  - Staged `v0.5.0` Version DOI: *Pending Zenodo mint after GitHub release*
- **GK-LD-002 (Concept DOI — all versions):** https://doi.org/10.5281/zenodo.24801581
  - Prior archived `v0.6.0` Version DOI (published 4 December 2026): https://doi.org/10.5281/zenodo.24801582
  - Staged `v0.7.0` Version DOI: *Pending Zenodo mint after GitHub release*

`CITATION.cff` describes repository-level citation and links only the Concept DOIs plus clearly labeled prior archived versions. `codemeta.json` describes this data collection without representing it as a software application. `datapackage.json` lists the four data resources with their verified `2026-12-29` SHA-256 values and byte sizes.

## Sources, methodology and verification boundaries

### GK-LD-001 (`v0.5.0` — STAGED)
- **Direct Official Gazette PDF Verified (`2026-12-29`):** [https://www.resmigazete.gov.tr/eskiler/2026/11/20261118-3.pdf](https://www.resmigazete.gov.tr/eskiler/2026/11/20261118-3.pdf) (`HTTP 200 OK`, `180,082` bytes, 3 pages, `SHA-256: c9df852fd66992f01aa91de8c54137fdb1370b2542885b1822de49d725a7baa3`). All 15 substantive records visually verified against Articles 1–6 and Annex (`LİSTE`) of Decision No. 11994.
- **Verification Boundary:** Separate Ministry of Interior implementing rules under Article 3, individual bank onboarding protocols, and SPK qualified-investor fund-access criteria (`i-SPK.37.10` / `i-SPK.37.11`) lie outside Decision No. 11994 and require separate case-specific verification. Retention months (`18` / `30`) remain derived from Article 2.

### GK-LD-002 (`v0.7.0` — STAGED)
- **Statutory Basis:** Article 20 of the Citizenship Implementation Regulation (Decree No. 2010/139), latest identified statutory amendment: Presidential Decision No. 7938 (effective 12 December 2023; confirmed via [UYAP amendment table](https://mevzuat.adalet.gov.tr/mevzuat/116845) on 13 December 2026 and [Official Gazette Decision 7938](https://www.resmigazete.gov.tr/eskiler/2023/12/20231212-31.pdf)).
- **Verified Post-2023 Implementing Updates Integrated (`2026-12-29`):**
  - TCMB KKM discontinuation (corporate `15 Feb 2025`; individual `23 Aug 2025` Press Release `2025-45` excluding YUVAM) and formal repeal of Communiqués `2021/14` & `2021/16` via Communiqués `2026/1` & `2026/2` (`24 Jan 2026`); YUVAM `2022/7` carve-out subject to written bank confirmation.
  - TCMB Citizenship FX Instruction (`16 May 2022`, amended effective `1 Oct 2026`).
  - Presidential Decision No. `10041` (`9 Jul 2025`, Official Gazette No. `32951`): standard TL deposit/participation withholding tax (`17.5%` / `15%` / `10%`).
  - SPK Principle Decisions `i-SPK.37.10` (`75/1899`, `26 Oct 2026`: TRY 50M financial-asset / TRY 25M quarterly trading-volume criteria) and `i-SPK.37.11` (`88/2084`, `25 Nov 2026`: narrow GSYF carve-out for Laws No. `4691`/`5746` and pre-26 Oct 2026 commitments).
- **Verification Boundary:** Consolidated `mevzuat.gov.tr` PDF was not re-fetched directly on 29 December 2026; no exhaustive Official Gazette audit is claimed; unverified 2027 tariffs are excluded.

## Related G&K Partners Canonical Guides
- [Turkish Citizenship by Investment](https://www.gkconsultation.com/turkish-citizenship-by-investment/) · [Real Estate](https://www.gkconsultation.com/turkish-citizenship-by-investment/real-estate/) · [Bank Deposit](https://www.gkconsultation.com/turkish-citizenship-by-investment/bank-deposit/) · [Investment Funds (GYF & GSYF)](https://www.gkconsultation.com/turkish-citizenship-by-investment/investment-funds/) · [Fixed Capital](https://www.gkconsultation.com/turkish-citizenship-by-investment/fixed-capital/) · [Employment Creation](https://www.gkconsultation.com/turkish-citizenship-by-investment/employment-creation/)
- [Turkey Investor Residence Permit (Decision No. 11994)](https://www.gkconsultation.com/turkey-investor-residence-permit/) · [Turkish Citizenship Lawyer (Istanbul)](https://www.gkconsultation.com/turkish-citizenship-legal-representation/)

## License & Release Governance
CC BY 4.0 applies to G&K's original datasets and editorial summaries only; third-party official sources are excluded (see [LICENSE.md](LICENSE.md)). `.zenodo.json` remains scoped strictly to the existing GK-LD-001 archival identity. Do not create a GitHub release or mint a Zenodo DOI without separate release verification.
