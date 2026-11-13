# Portfolio Release — QA Report

## Release artefacts

- `Transport_and_Logistics_Tracking_Portfolio.ipynb` — cleaned, privacy-conscious notebook with executed outputs.
- `README.md` — project overview, source notes, methodology, verified findings, limitations, setup, and portfolio presentation guidance.
- `requirements.txt` — runtime dependencies.

## Changes made

1. Preserved the original executed notebook; created a separate portfolio release copy.
2. Added a professional title, project scope, analytical conventions, data-protection notes, and run instructions.
3. Replaced hard-coded `/mnt/data/...` workbook references with a configurable `LOGISTICS_DATA_PATH` lookup and local-folder fallbacks.
4. Created a restricted analysis frame containing only fields used by the analysis.
5. Excluded driver names, phone fields, vehicle and booking identifiers, GPS coordinates, detailed location pings, timestamps, customer/supplier IDs, and other unused identifiers from the analysis frame.
6. Pseudonymised customer and supplier labels consistently and generalised origin/destination descriptions to city/state-level text where available.
7. Suppressed raw row previews from supplementary sheets while retaining their summary analyses.
8. Documented that estimated spend and HHI are based on assumed rates and modelled spend, not invoice data.
9. Documented missing-value treatment, status conflicts/unknowns, geography, provenance gaps, and other interpretation limits.
10. Added a README and this QA report.

## Execution and validation

- Notebook structure: **52 cells**, including **33 code cells**.
- Execution: all **33/33 code cells** were re-executed from a fresh kernel against the supplied workbook; the saved notebook contains **0 error outputs**.
- Workbook read: `Primary data` loaded successfully at **6,880 rows × 32 columns**; workbook contains 12 worksheets.
- Privacy-safe working frame: **6,880 rows × 9 columns**.
- Privacy scan of saved text outputs: no source driver mobile numbers, vehicle registration identifiers, booking IDs, customer IDs, or supplier IDs were found. The only substring matches for driver-name values were false positives within ordinary text/region labels (for example, `TAMIL` in `TAMIL NADU` and `UMMAR` within `SUMMARY`).
- Numeric phone-pattern scan: no 10-digit phone-number strings found in saved text outputs.
- Vehicle-registration-pattern scan: no matching registration strings found in saved text outputs.
- Reproducibility: notebook uses `LOGISTICS_DATA_PATH`, current-folder, `data/`, and `/mnt/data` lookup options rather than requiring the original hard-coded path.
- Visualisations: **9 chart/image outputs** are saved in the executed notebook; all code cells completed without recorded exceptions.
- Added **Appendix A — Raw Analytical Outputs** at the end of the notebook, consolidating the main raw result tables and numeric summaries (status cross-tabulation, modelled spend, pseudonymised customer/supplier aggregates, route and vehicle summaries, congestion/weather summaries, Q3 association outputs, distance bands, and data-quality tables).
- Updated the later regional/status analysis to reuse the privacy-safe working frame rather than reloading the unrestricted primary worksheet into `df`.
- Post-execution text-output scan: no 10-digit phone-number patterns detected; no notebook error outputs detected; appendix headings and terminal marker confirmed.

## Verified findings

- Shipments: 6,880.
- On-time: 2,524; delayed: 4,318; conflicting indicators: 24; unknown/missing status: 14.
- OTD: 36.89% of 6,842 recognised, non-conflicting records.
- Total modelled spend: 11,107,026.70 model units; not actual expenditure.
- Customer HHI: 1,773.08; supplier HHI: 581.43; calculated from modelled spend only.
- Congestion summary: average additional time of 87.7 minutes for Bangalore and 73.9 minutes for Mumbai.
- Q3 Spearman correlation between rating and on-time indicator: 0.6792 (p ≈ 2.26 × 10⁻⁹⁶).
- Missing distance values before imputation: 712; missing vehicle-type values: 769; median distance used: 160 km.
- Distance validation flagged 18 zero or negative values.

## Remaining limitations / release cautions

1. **Source data is not bundled.** The original workbook contains sensitive identifiers and its provenance/licence are not documented. The notebook can only be rerun by someone with authorised access to the workbook.
2. **Do not publish the original Excel workbook.** If public reproducibility is required, prepare and validate a separately anonymised dataset and confirm the right to redistribute it.
3. **Modelled cost is illustrative.** Rates are assumptions, missing distance is median-imputed, and unknown vehicle types use the default rate. Do not present the total as invoiced spend or savings.
4. **Geography is India-referenced.** Results are not Kenya-specific.
5. **Some source workbook labels and supplementary tables may be inconsistent.** Validate the source dictionary and underlying collection process before operational decisions.

## QA verdict

The updated notebook executed end-to-end against the supplied workbook and saved with all 33 code cells completed and no recorded execution errors. The raw analytical outputs appendix is present at the end of the notebook. The public-release copy avoids exposing the identified direct personal and vehicle identifiers in saved outputs. It is suitable as a portfolio demonstration **provided the original workbook is not published** and the README limitations are retained.
