# G&K Partners Law Firm — Open Legal Data

Source-based English legal reference datasets on Turkish investor residence and investment citizenship. Maintained by G&K Partners Law Firm, Istanbul, Türkiye.

- [Legal Data Center](https://www.gkconsultation.com/legal-data-center/)
- [Legal Index](https://www.gkconsultation.com/legal-index/)
- [Official firm website](https://www.gkconsultation.com/)
- [Machine-readable catalogue](https://dg5434-droid.github.io/gk-legal-data/index.json)

## Existing datasets

| Dataset | Version | Records | Files | Human-readable reference |
|---|---|---:|---|---|
| GK-LD-001 — Investor Residence Permit — Presidential Decision No. 11994 | 0.4.1 | 15 | [JSON](investor-residence-11994.json) · [CSV](investor-residence-11994.csv) | [Reference](https://www.gkconsultation.com/legal-data-center-investor-residence-under-decision-no-11994/) |
| GK-LD-002 — Turkish Citizenship Investment Routes | 0.6.0 | 13 | [JSON](citizenship-investment-routes/citizenship-investment-routes.json) · [CSV](citizenship-investment-routes/citizenship-investment-routes.csv) | [Reference](https://www.gkconsultation.com/legal-data-center-turkish-citizenship-investment-routes/) |

These are two datasets. JSON and CSV are alternative representations, not additional datasets. Existing paths, record identifiers and release files remain unchanged. Per-dataset versions in `index.json` take precedence over the catalogue's legacy top-level version.

## Citation and persistent identifiers

For GK-LD-001: G&K Partners Law Firm (2026), *Investor Residence Permit — Presidential Decision No. 11994*, GK-LD-001, version 0.4.1. https://doi.org/10.5281/zenodo.24686659

- Version DOI: https://doi.org/10.5281/zenodo.24686659
- Concept DOI: https://doi.org/10.5281/zenodo.24686658
- Zenodo record: https://zenodo.org/records/24686659

For GK-LD-002: G&K Partners Law Firm (2026), *Turkish Citizenship Investment Routes*, GK-LD-002, version 0.6.0. Published on 4 December 2026. Version DOI: https://doi.org/10.5281/zenodo.24801582. Concept DOI: https://doi.org/10.5281/zenodo.24801581. Zenodo record: https://zenodo.org/records/24801582. The GK-LD-001 DOI does **not** identify GK-LD-002 or this entire repository.

`CITATION.cff` describes repository-level citation; dataset-specific references remain separate. `codemeta.json` describes this data collection without representing it as a software application. `datapackage.json` lists the four existing data resources with their published SHA-256 values.

## Sources, methodology and limits

### GK-LD-001

This dataset describes Decision No. 11994 only. Separate implementing guidance and other applicable regulatory requirements, including investment fund access and qualified-investor rules, have not been independently verified for this dataset. The stated minimum investment does not establish eligibility or entitlement to a residence permit.

### GK-LD-002

A source-based reference to Article 20 of the Citizenship Implementation Regulation (2010/139). The 13 records reflect the Article 20 text reviewed on 30 November 2026. On 13 December 2026, the Ministry of Justice UYAP amendment table for Regulation 2010/139 showed Decision No. 7938, effective 12 December 2023, as the latest amendment to Article 20. No later amendment was identified in the sources checked. This follow-up covered amendment history only. The consolidated PDF could not be retrieved again, and no exhaustive Gazette review is claimed. Investment thresholds are not an entitlement to citizenship. Fund acquisition eligibility, institution-specific procedures, transitional rules and detailed payment requirements must be assessed separately. This is general legal research information, not individual legal, investment or tax advice.

13 December 2026 · Amendment check for v0.6.0 · [UYAP amendment table](https://mevzuat.adalet.gov.tr/mevzuat/116845) · [Official Gazette, Decision 7938](https://www.resmigazete.gov.tr/eskiler/2023/12/20231212-31.pdf). Archived JSON, CSV and DOI unchanged.

Source review dates and record-level references are retained in the released JSON. A source review date is not a certification of unchanged law or individual eligibility. Blank CSV fields mean absent or inapplicable information, not zero. Derived holding periods are distinguished in the records from expressly stated legal text. No processing-time guarantee, client outcome or official-government status is claimed.

- [Decision No. 11994 — Official Gazette](https://www.resmigazete.gov.tr/eskiler/2026/11/20261118-3.pdf)
- [Citizenship Implementation Regulation](https://www.mevzuat.gov.tr/MevzuatMetin/21.5.2010139.pdf)

## License

CC BY 4.0 applies to G&K's original datasets and editorial summaries. Third-party official sources are excluded. See [license](LICENSE.md) and the dataset-specific license statements. The historical version wording in existing license files does not renumber either dataset.

## Release governance

Metadata maintenance does not publish a new dataset version, create a DOI or amend an existing Zenodo record. `.zenodo.json` is scoped to the existing GK-LD-001 archival identity, not GK-LD-002. Do not create a GitHub release or invoke Zenodo publication without the separate applicable approval and an authenticated check for existing records and drafts.
