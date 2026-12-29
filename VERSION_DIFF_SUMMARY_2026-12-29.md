# Version Diff Summary (`v0.4.1 → v0.5.0 STAGED` & `v0.6.0 → v0.7.0 STAGED`)

## 1. GK-LD-001 (`investor-residence-11994.json` & `.csv`): `0.4.1` → `0.5.0` (`STAGED`)
| Field / Aspect | Prior (`v0.4.1`) | New (`v0.5.0 STAGED`) |
|---|---|---|
| `version` | `0.4.1` | `0.5.0` |
| `status` | `APPROVED_FOR_PUBLIC_RELEASE` | `STAGED` |
| `as_of` / `legal_reviewed_on` / `source_checked_on` | `2026-11-30` | `2026-12-29` |
| `source_document_sha256` | `54a24eae...` *(attorney-supplied copy)* | `c9df852fd66992f01aa91de8c54137fdb1370b2542885b1822de49d725a7baa3` *(live Official Gazette PDF, `180,082` bytes)* |
| Record `evidence_status` | `UPLOADED_PRIMARY_TEXT_*` | `DIRECT_OFFICIAL_GAZETTE_PDF_VERIFIED*` |
| Substantive rules (`15` records) | Unchanged | Unchanged (`15` records, exact JSON↔CSV parity) |
| Zenodo DOI | `10.5281/zenodo.24686659` (`v0.4.1`) | `version_doi: null` (`STAGED`); Concept DOI `10.5281/zenodo.24686658` preserved |
| JSON SHA-256 | `b8353bb3...` | `0336a665313cba458dc9c7ac7ccecb3e24d060280741bfa5e24fff2e743edc62` |
| CSV SHA-256 | `5b81d883...` | `4ee53304d5bcd6356d5202fa2c30bfee92a92c2f8b7aa05d3aa5dd4ddd370e04` |

## 2. GK-LD-002 (`citizenship-investment-routes.json` & `.csv` — root & subdir): `0.6.0` → `0.7.0` (`STAGED`)
| Field / Aspect | Prior (`v0.6.0`) | New (`v0.7.0 STAGED`) |
|---|---|---|
| `version` | `0.6.0` | `0.7.0` |
| `status` | `APPROVED_FOR_RELEASE_SCOPE_LIMITED` | `STAGED` |
| `source_review_date` / `legal_reviewed_on` / `source_checked_on` | `2026-11-30` | `2026-12-29` |
| `related_existing_pages` | 1 pillar URL | 6 canonical G&K route URLs (pillar + real estate + bank deposit + investment funds + fixed capital + employment creation) |
| `C-deposit` & `C-fx-sale` limitations | Generic Art. 20(10) note | Added verified 2025–2026 TCMB KKM termination & repeal (`2026/1–2`), YUVAM `2022/7` carve-out, `1 Oct 2026` FX instruction amendment, Decision No. `10041` stopaj (`17.5%/15%/10%`) |
| `C-reif` & `C-vcif` limitations | General 26 Oct / 25 Nov SPK note | Added exact SPK decision numbers `i-SPK.37.10` (`75/1899`) & `i-SPK.37.11` (`88/2084`) + Laws No. `4691`/`5746` scope |
| Record count & thresholds (`13` records) | Unchanged | Unchanged (`13` records, exact JSON↔CSV parity, root & subdir synchronized) |
| Zenodo DOI | `10.5281/zenodo.24801582` (`v0.6.0`) | `version_doi: null` (`STAGED`); Concept DOI `10.5281/zenodo.24801581` preserved |
| JSON SHA-256 | `3769965c...` | `7ca0fe20960ce4d44e44f8887e158233e972d390fae77d60a055143cf391a0ef` |
| CSV SHA-256 | `b048f5bb...` | `b14521c951c3f332645b5faa167da44532c4d12e4672d9de404f3ed257a8dd00` |

## 3. Repository Metadata & Governance Files Updated
- `index.json`: Updated to `GK-LD-001 v0.5.0` & `GK-LD-002 v0.7.0` (`STAGED`), refreshed SHA-256 hashes, segregated `prior_version_doi` from `doi: null`.
- `datapackage.json`: Refreshed `bytes`, `hash`, `dataset_version`, `release_status: "STAGED"`, removed old `v0.6.0` `doi` from staged `v0.7.0` resources.
- `codemeta.json`: Updated `version` to `0.5.0-staged` / `0.7.0-staged`, replaced `sameAs` old version DOIs with `isBasedOn` prior DOIs and retained Concept DOIs in `citation`.
- `dataset-schema.json` & `citizenship-investment-routes/dataset-schema.json`: Updated to `0.7.0`, `dateModified: "2026-12-29"`.
- `README.md`, `CITATION.cff`, `CHANGELOG.md`: Updated for staged release handover & strict DOI separation.
- `SHA256SUMS.txt` (root & `citizenship-investment-routes/`): Recomputed byte-exact SHA-256 manifests.
- **Unchanged by design:** `.nojekyll`, `LICENSE.md`, `citizenship-investment-routes/LICENSE.md`, `.zenodo.json` (kept strictly scoped to prior `GK-LD-001` archival identity until release manager authorizes Zenodo update), `index.html`, `citizenship-investment-routes/index.html`.
- **Pending external actions (for ChatGPT / repository owner):** Review staged files → commit & push to `dg5434-droid/gk-legal-data` → create GitHub releases when ready → mint new Zenodo version DOIs → backfill minted DOIs into `index.json`, `datapackage.json`, `codemeta.json`, `CITATION.cff`, and `README.md`.
