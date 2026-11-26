# Clinical Trials Analysis

A data analysis project on public ClinicalTrials.gov data: who runs clinical research, which phases and conditions dominate, where trials happen, and how the field has grown.

![Dashboard](Dashboard_Full.jpg)

## Goal

Turn thousands of rows of registry data into a clear picture, delivered as an Excel workbook with live summary tables, native charts and a PivotTable.

## Data source

- **Source:** [ClinicalTrials.gov](https://clinicaltrials.gov) API v2 (public US government data).
- **Sample:** the 5,000 most recently updated studies, pulled on 26 November 2026.
- **Fields:** 22 per study (status, phase, conditions, sponsor, enrollment, dates, countries).
- **Caveat:** the sample is biased toward recent studies, so year-over-year counts reflect both real growth and the sampling method.
- **Tools:** data pulled and cleaned programmatically with AI assistance; the workbook, formulas and charts are in Excel.

## Cleaning steps

1. Standardized status and phase labels (Early Phase I, Phase I, Phase I/II, Phase II, Phase II/III, Phase III, Phase IV) and parsed three date fields into year columns.
2. Split multi-value fields (conditions, countries) into a primary value plus counts.
3. Classified studies with no phase as interventional (phase not applicable) or observational.
4. Converted enrollment to numeric and kept blanks as missing rather than zero.

## Key findings

- **Mostly academic research.** 71.8% of studies are led by universities, hospitals or individual investigators; industry sponsors 21.7%, and the remaining 6% are government bodies, NIH and research networks.
- **Completion beats recruitment.** 55.6% are completed, 15.7% are recruiting or about to recruit, and 15.4% have an "Unknown" status, a known registry data-quality gap.
- **Phase II is the busiest phase** (499 studies, plus 184 combined Phase I/II and Phase II/III).
- **Top conditions:** healthy volunteers (92), breast cancer (60), obesity (50), hypertension and stroke (32 each).
- **Geography:** the United States leads (1,450 studies, 29%), then China (435) and France (274), counted by each study's first-listed country. Egypt ranks 6th by lead country with 138 studies, ahead of the UK, Italy and Germany.
- **Reporting gap:** only 12.1% of studies have posted results, and the median study enrolls 69 participants.
- **Few global trials:** just 7.4% run in more than one country.

## Files

| File | Description |
|---|---|
| `ClinicalTrials_Portfolio_Analysis.xlsx` | Cleaned data, live summary tables, KPIs, a PivotTable (phase by status) and a dashboard with six native charts |
| `Portfolio_Writeup.docx` | Full project write-up |
| `Dashboard_Full.jpg` | Dashboard image |

## Next steps

- Pull the full registry export to remove the recency bias and measure true growth rates.
- Group free-text conditions into disease areas (oncology, cardiology, metabolic).
- Track the results-reporting rate by sponsor type.
- Rebuild the dashboard in Power BI.
