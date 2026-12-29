# Primary Legal Source Verification Report (29 December 2026)

- **Prepared for:** `dg5434-droid/gk-legal-data` Handover (`GK-LD-001 v0.5.0 STAGED` & `GK-LD-002 v0.7.0 STAGED`)
- **Verification Date:** 29 December 2026
- **Scope Rule:** Only directly verified primary or authoritative regulatory facts are included. Unverified 2027 tariffs and unverified agency circulars are explicitly excluded.

---

## 1. GK-LD-001 (`v0.5.0` — STAGED) — Presidential Decision No. 11994
- **Primary Source URL:** `https://www.resmigazete.gov.tr/eskiler/2026/11/20261118-3.pdf`
- **Direct Fetch Status:** **`HTTP 200 OK`** (`application/pdf`, `180,082` bytes, `3` pages)
- **Live Official Gazette PDF SHA-256:** `c9df852fd66992f01aa91de8c54137fdb1370b2542885b1822de49d725a7baa3`
- **Prior v0.4.1 Attorney-Supplied PDF SHA-256:** `54a24eae94f74568e00f7e45b1f9bcbd72d003318dfaad7fa997331bc2c02ea2` *(different binary encoding/extract; substantive legal text confirmed identical across all 3 pages)*
- **Page-by-Page Visual Verification:**
  - **Page 1:** Official Gazette *18 Kasım 2026 ÇARŞAMBA, Sayı: 33434*, Presidential Decision *Karar Sayısı: 11994*, dated *17 Kasım 2026*, enacting *Yabancı Yatırımcılara Düzenlenecek İkamet İzinlerine Dair Karar* under Art. 31 of Law No. 6458.
  - **Page 2:** Articles 1–6 verified verbatim: Art. 1 (non-working foreign investors, foreign spouse, minor or dependent foreign children; Law No. 6458 Art. 31(1)(j) & 31(5)); Art. 2(1)(a) bank deposits (`BDDK`), (b) government debt instruments (`Hazine ve Maliye Bakanlığı`), (c) GYF/GSYF units (`SPK`), (ç) BES contributions (`SEDDK`), each with holding condition *"ikamet izni süresinin yarısı süresince"*; Art. 3 (Ministry of Interior implementing rules); Art. 4 (explicit exclusion from Law No. 5901 Art. 12 exceptional citizenship); Art. 5 (effective on publication); Art. 6 (execution by Minister of Interior).
  - **Page 3 (`LİSTE`):** Row 1: `En az 150.000 ABD Doları veya karşılığı döviz tutarı` → `3 yıl`; Row 2: `En az 200.000 ABD Doları veya karşılığı döviz tutarı` → `5 yıl`.
- **Verification Boundaries (Open / Unverified Externals):**
  - Ministry of Interior implementing rules under Article 3 have not been independently verified as a published single circular (`implementation_guidance_status: NOT_INDEPENDENTLY_VERIFIED`).
  - Retention months (`18` and `30`) remain explicitly marked as derived from Article 2 (`permit_years * 12 / 2`).
  - SPK qualified-investor rules (`i-SPK.37.10` / `i-SPK.37.11`) are capital-markets rules external to Decision No. 11994.

---

## 2. GK-LD-002 (`v0.7.0` — STAGED) — Regulation No. 2010/139 Article 20 & 2025–2026 Implementing Updates
- **Statutory Text Baseline:** Citizenship Implementation Regulation (Decree No. 2010/139), Article 20 (`https://www.mevzuat.gov.tr/MevzuatMetin/21.5.2010139.pdf`, reviewed 30 Nov 2026, PDF pp. 7–8).
- **Statutory Amendment History:** Ministry of Justice UYAP amendment table (`https://mevzuat.adalet.gov.tr/mevzuat/116845`, checked 13 Dec 2026) and Official Gazette Decision No. 7938 (`https://www.resmigazete.gov.tr/eskiler/2023/12/20231212-31.pdf`, effective 12 Dec 2023) confirmed as latest statutory amendment to Article 20 in checked sources.
- **Verified Post-12 December 2023 Implementing & Regulatory Updates (Through 29 December 2026):**
  1. **TCMB KKM Termination & Repeal:** Corporate KKM ended `15 February 2025`; individual KKM ended `23 August 2025` (`TCMB Press Release 2025-45`, explicitly excluding YUVAM); Communiqués No. `2026/1` and `2026/2` (Official Gazette, `24 January 2026`) repealed FX-to-TL Communiqué No. `2021/14` and Gold-to-TL Communiqué No. `2021/16`. YUVAM Communiqué No. `2022/7` remains in force for eligible natural persons subject to written depository-bank confirmation.
  2. **TCMB Citizenship FX Instruction:** Dated `16 May 2022` (Articles 4, 6–9), amended effective `1 October 2026` (settlement in USD/EUR/GBP/CHF, 11:00 a.m. TCMB buying rate, same-bank rule, irreversibility).
  3. **TL Deposit/Participation Withholding Tax (*Stopaj*):** Presidential Decision No. `10041` (Official Gazette No. `32951`, `9 July 2025`): `17.5%` (sight/notice & ≤6 months), `15%` (>6 months to ≤1 year), `10%` (>1 year).
  4. **SPK Qualified-Investor Thresholds (GYF / GSYF):** SPK Principle Decision `i-SPK.37.10` (`75/1899`, `26 October 2026`: TRY 50M financial-asset / TRY 25M quarterly trading-volume criteria; removal of `i-SPK.37.7` fund exception) and `i-SPK.37.11` (`88/2084`, `25 November 2026`, SPK Bulletin `2026/85`: narrow GSYF exception for Laws No. `4691`/`5746` R&D obligations and pre-26 October 2026 commitments).
- **Verification Boundaries (Explicitly Uncompleted / Excluded):**
  - Consolidated `mevzuat.gov.tr` PDF (`21.5.2010139.pdf`) was **not** re-fetched directly on 29 December 2026; no exhaustive Official Gazette scan is claimed.
  - **2027 official tariffs / fee schedules** are NOT yet published/verified and are strictly excluded.
  - **Zenodo Version DOIs** for `v0.5.0` and `v0.7.0` have NOT been minted yet; prior version DOIs (`24686659` & `24801582`) are strictly segregated from the staged releases.

---

## 3. Data Integrity & Checksum Verification (`2026-12-29`)
- `investor-residence-11994.json` (`15` records, `16106` bytes): `SHA-256 = 0336a665313cba458dc9c7ac7ccecb3e24d060280741bfa5e24fff2e743edc62`
- `investor-residence-11994.csv` (`15` data rows, `17` cols, `7144` bytes): `SHA-256 = 4ee53304d5bcd6356d5202fa2c30bfee92a92c2f8b7aa05d3aa5dd4ddd370e04`
- `citizenship-investment-routes/citizenship-investment-routes.json` & root mirror (`13` records, `28565` bytes): `SHA-256 = 7ca0fe20960ce4d44e44f8887e158233e972d390fae77d60a055143cf391a0ef`
- `citizenship-investment-routes/citizenship-investment-routes.csv` & root mirror (`13` data rows, `16` cols, `18497` bytes): `SHA-256 = b14521c951c3f332645b5faa167da44532c4d12e4672d9de404f3ed257a8dd00`
