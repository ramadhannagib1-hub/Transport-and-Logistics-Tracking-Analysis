# Transportation & Logistics Tracking — Portfolio Project

## Project overview

This project analyses a user-provided transportation and logistics workbook to demonstrate practical data-analysis skills across shipment delivery performance, route patterns, vehicle mix, modelled transport spend, customer ratings, congestion, and operational data quality.

The main analytical question is: **What does the supplied tracking data reveal about delivery reliability and potential logistics cost or process improvement opportunities?**

The notebook is an exploratory portfolio case study, not an audited operational assessment.

## Business problem

Logistics teams need reliable delivery-status reporting and visibility into the lanes and operating conditions associated with delays. They also need defensible cost information before negotiating carrier rates. This project demonstrates how a tracking workbook can be cleaned, analysed, and translated into practical questions for procurement and logistics teams.

## Dataset and provenance

- **Source file:** `Transportation_and_Logistics_Tracking_Dataset.xlsx`, supplied by the project owner for this analysis.
- **Workbook structure:** 12 worksheets — `Primary data`, `Refined`, and `Q1` through `Q10`.
- **Primary data sheet:** 6,880 shipment records and 32 source columns.
- **Geography:** the workbook contains Indian city/state references. Findings describe this workbook sample and are not Kenyan operational benchmarks.
- **Provenance limitation:** the workbook itself does not identify a publisher, collection methodology, source organisation, or reuse licence. Those details should be confirmed before public redistribution.
- **Data availability:** the original workbook is deliberately **not included** in this release. The source contains driver names, phone-number fields, vehicle and booking identifiers, GPS/location details, and customer/supplier identifiers. Obtain permission and create a properly anonymised dataset before sharing data publicly.

The notebook reads the original workbook locally and builds a privacy-safe analysis frame in memory. It drops direct identifiers and unused sensitive fields, masks customer/supplier labels, and generalises origin/destination text to the final city/state components where available. Raw row previews from supplementary worksheets are suppressed in the public notebook.

## Tools and techniques

- Python 3
- pandas and NumPy for data preparation and analysis
- Matplotlib and Seaborn for visualisation
- SciPy for statistical tests
- Jupyter Notebook for the reproducible workflow
- Excel workbook ingestion through pandas/openpyxl

Analysis techniques include exploratory data analysis, missing-value treatment, delivery-status classification, route and vehicle aggregation, scenario-based cost estimation, spend-share HHI calculations, regional summaries, congestion comparisons, rating analysis, Spearman correlation, and a chi-square test of independence.

## Workflow

1. Load the `Primary data` worksheet and check its structure.
2. Retain the fields needed for the analysis and remove direct identifiers from the working frame.
3. Generalise facility-level route descriptions and pseudonymise customer/supplier labels.
4. Review missing values and preserve unknown delivery outcomes rather than assuming they are delays.
5. Estimate transport spend using explicitly assumed vehicle-type rates.
6. Analyse modelled spend by customer, supplier, vehicle type, and route; calculate sample spend-share HHI.
7. Derive delivery status from the two source flags and calculate on-time delivery among recognised, non-conflicting records.
8. Explore supplementary workbook summaries for congestion, weather, regional measures, and customer ratings.
9. Run data-quality checks and interpret results with the limitations below.

## Key verified findings

All values below were checked against a fresh execution of the portfolio notebook using the supplied workbook.

### Delivery reliability

- **6,880** shipment records were present in `Primary data`.
- **2,524** records were classified as on-time and **4,318** as delayed.
- **24** records had conflicting source indicators (both on-time and delayed flags set); **14** had neither recognised flag.
- The on-time delivery rate was **36.89%** among **6,842 recognised, non-conflicting** records. Conflicting and unknown records were excluded from the denominator.

### Modelled transport spend

- The notebook calculated total **modelled** spend of **11,107,026.70 model units** using distance multiplied by assumed vehicle-type rates.
- The assumed rates in the notebook are 3.5 for heavy commercial vehicle categories, 2.5 for medium categories, 1.5 for light categories, and 2.0 as the default. The workbook does not establish a verified currency or invoice basis for these assumptions.
- The customer spend-share HHI was **1,773.08** and supplier spend-share HHI was **581.43**. These describe concentration within this modelled sample only; they do not establish market-wide competition or supplier bargaining power.
- The five highest modelled-spend origin/destination groupings in the privacy-safe frame were: Gurgaon, Haryana → Kanchipuram, Tamil Nadu; Ahmedabad, Gujarat → Kanchipuram, Tamil Nadu; Pune, Maharashtra → Kanchipuram, Tamil Nadu; Kanchipuram, Tamil Nadu → Ahmedabad, Gujarat; and Kanchipuram, Tamil Nadu → Jhajjar, Haryana. These are prioritisation signals for validation, not verified high-cost lanes.

### Operating conditions and customer ratings

- In the workbook's city-level congestion summary, average delivery time increased by **87.7 minutes in Bangalore** and **73.9 minutes in Mumbai** between the no-congestion and congestion columns.
- In supplementary sheet `Q3`, customer rating and the binary on-time indicator had a positive Spearman rank correlation of **0.6792** (p-value approximately **2.26 × 10⁻⁹⁶**). This is an association in the supplied summary data, not evidence that delivery timing alone causes a rating change.

### Data quality

- The primary sheet had **712 missing distance values** and **769 missing vehicle-type values** before cleaning.
- The notebook fills missing distance with the observed median (**160 km**) and fills missing vehicle type as `Unknown`. The cost model then applies the default assumed rate to unknown vehicle categories. Consequently, modelled spend includes imputed inputs and must be treated as illustrative.
- The validation section flagged **18 zero or negative distance values** for review; they were not silently removed.

## Recommendations and next steps

1. **Improve delivery-status governance.** Reconcile the 24 conflicting records and 14 unknown records against source events before using the OTD rate for service-level reporting.
2. **Investigate delay patterns by route and operating context.** Use carrier, route, city, departure-time, and exception-level data to identify root causes; validate the city congestion summaries with a larger, consistently collected sample.
3. **Validate transport costs before procurement decisions.** Replace assumed rates with actual invoices, fuel surcharges, tolls, accessorial charges, vehicle class, and shipment-level contract terms before ranking suppliers or negotiating rates.
4. **Review high modelled-spend lanes.** Treat the lane ranking as a hypothesis list and compare equivalent distance, vehicle type, load, and service requirements before considering consolidation or dedicated contracts.
5. **Improve data completeness.** Investigate missing distances, missing vehicle types, and zero/negative distances; avoid relying on imputed records for operational or commercial decisions.
6. **Use customer ratings as a monitoring signal.** Track rating and delivery outcomes together, while testing other factors before making causal claims.

## Limitations

- The source publisher, collection methodology, licence, and full data dictionary are not documented in the workbook.
- The workbook contains multiple supplementary summaries whose collection methods and comparability are not independently verified.
- Cost rates are assumptions; there are no invoice-level charges in the primary sheet. The estimated-spend total is not actual expenditure, and any percentage saving scenario is not a realised saving.
- Median imputation and default vehicle rates affect modelled spend.
- Delivery status depends on two source flags; conflicting and missing values are reported separately.
- Some location strings may be inconsistent or malformed. City/state generalisation is a privacy measure, not a full geocoding validation.
- Correlation and chi-square results describe association, not causation.
- The workbook is India-referenced and should not be used to claim results for Kenyan logistics operations.

## How to run

### 1. Install dependencies

```bash
python -m pip install pandas numpy matplotlib seaborn scipy openpyxl jupyter ipykernel
```

### 2. Provide the workbook locally

For local use, place `Transportation_and_Logistics_Tracking_Dataset.xlsx` in the same folder as the notebook, or in a `data/` subfolder. Alternatively, set `LOGISTICS_DATA_PATH` to the full path of the workbook.

**Windows PowerShell:**

```powershell
$env:LOGISTICS_DATA_PATH = "C:\path\to\Transportation_and_Logistics_Tracking_Dataset.xlsx"
```

**macOS/Linux:**

```bash
export LOGISTICS_DATA_PATH="/path/to/Transportation_and_Logistics_Tracking_Dataset.xlsx"
```

### 3. Run the notebook

```bash
jupyter notebook Transport_and_Logistics_Tracking_Portfolio.ipynb
```

Run all cells from top to bottom. The notebook will raise a clear `FileNotFoundError` if it cannot locate the workbook. The final section, **Appendix A — Raw Analytical Outputs**, consolidates the principal result tables and numeric outputs (with pseudonymised labels and without raw personal records) for convenient review. Charts remain alongside their analysis sections.

## Portfolio presentation notes

Suggested CV/portfolio description:

> Analysed a 6,880-record transportation tracking dataset using Python, pandas, NumPy, Matplotlib and Seaborn. Built delivery-status quality checks, on-time performance metrics, route and vehicle summaries, scenario-based transport cost estimates, spend-share concentration measures, and congestion/customer-rating analyses. Applied privacy-safe transformations and documented the assumptions and limitations of the cost model.

When discussing this project in an interview:

- Explain how you separated delayed, on-time, conflicting, and unknown statuses.
- Be explicit that spend was modelled from assumed rates, not calculated from invoices.
- Describe how you removed identifiers and pseudonymised entity labels before producing a public notebook.
- Explain what additional data you would request from a procurement/logistics team to validate cost and supplier recommendations.

Do not upload the original workbook to a public repository unless you have confirmed permission, licensing, and adequate anonymisation.

