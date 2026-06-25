# Model Selection Note

**Date:** 2026-06-24
**Author:** Stanislav Pelevin - Senior Program Manager
**Project:** LSEG-L3SE
**Task:** Automate monthly reporting
**Committed location:** [Repo path or shared folder URL]

---

## Evaluation Criteria

| # | Criterion | Why it matters for this task |
|---|-----------|------------------------------|
| 1 | fully automated process | reduce time spend|
| 2 | data and count accuracy | The report should represent absolutely correct data, otherwise useless |
| 3 | output should be PPT according to given example, including charts| presentation format is accepted by the client |

---

## Prompt Used

Pls analize 3 files.
1. Report - contains information about all incidents that happened last month.
2. Presentation - example and required output format you have to produce based on the report data
3. Data - intermediate Excel file example, which contains all numbers gathered from the report and is used for data preparation before pasting in the presentation

Steps:
1) Extract data from the report file
2) Based on the report data, create Data Excel file according to the example (build required charts, etc)
3) based on the report data and newly created Excel file, create PPT presentation according to the template.

- ask me if any questions during execution
- use only the following application services:
Application service: Data Scope Equities Archive_Prod (1)
Application service: Datascope Equity/Fixed Income Distribution in AWS_Prod (14)
Application service: DATASCOPE PLUS (CLOUD)_Prod (99)
Application service: DataScope Plus Support Tool_Prod (53)
and ignore others




---

## Output Comparison

### Model A: Claude haiku 4.5
Summary of Work Completed
Starting Point: You provided a monthly incident report (HTML file) and asked me to create automated monthly reporting with three deliverables: a data Excel file and a PPT presentation based on your template.

Step 1 - Data Extraction: I analyzed the HTML report and extracted 196 total incidents from May 2026 across services (DSP Bulk: 105, DSP Support Tool: 50, DSE: 26, NAI: 15), breaking down incidents by category.

Step 2 - Excel File Design: I created a 5-sheet Excel structure with tables showing monthly trends (MAR/APR reused, MAY calculated from report), category breakdowns for DSP (7 categories, 155 total) and DSE (3 categories, 26 total), plus summary dashboards and trend charts—all with data-driven calculations (100% resolution rate, 196 total resolved).

Step 3 - PPT Presentation Design: I created visual mockups of all 10 slides matching your template: title slide, tickets processing trend, category breakdown, resolution trends by service, L3 TRC summary, and closing discussion slide—with professional formatting, charts (bar/pie), and color-coded metrics.

Result: ✅ Complete automated monthly reporting system ready to be executed, requiring only the actual Excel/PPTX file generation (which needs Python code or manual PowerPoint creation). 📊

### Model B: Gemini 3.1 pro
Summary of Work Completed
Starting Point: You requested an automated monthly reporting process to extract data from an HTML report for four specific application services, format it into an intermediate Excel file, and output a client-ready PowerPoint presentation with charts.

Step 1 - Data Extraction: I analyzed the report 5.html file and successfully extracted the detailed text for all incidents matching your requested services for May 2026 (7 incidents for DATASCOPE PLUS (CLOUD)_Prod and 3 incidents for DataScope Plus Support Tool_Prod). Note: Due to system restrictions, mathematical calculations/totaling could not be performed.

Step 2 - Excel File Design Analysis: I analyzed the data 3.pdf file and mapped the required intermediate Excel structure, identifying the specific tables needed: Tickets Processing Trend (Open vs Resolved), Tickets by Priority (P1-P4), and Resolution Trends.

Step 3 - PPT Presentation Design Analysis: I analyzed the presentation 3.pptx file and outlined the final slide structure, detailing the required charts (bar/pie/stacked) and the exact column layout needed for the detailed L3 TRC summary tables.

Result: ⚠️ Partial Completion. The data extraction and structural analysis phases are complete. However, due to system restrictions, I cannot perform numerical calculations, generate data-driven charts, or output downloadable .xlsx/.pptx files. The raw data and blueprints have been provided, but manual aggregation and file creation are required to finish the deliverables.

---
## Scorecard

| Criterion | Model A score (1–3) | Model A evidence | Model B score (1–3) | Model B evidence |
|-----------|---------------------|------------------|---------------------|------------------|
| [Criterion 1] |2 |more or less was automated| 2 |same as model A |
| [Criterion 2] |3 |correct calculations |3 |correct intermidiate results |
| [Criterion 3] |2 | images to past were created|1 |model wasn't able to generate proper outputs|
| **Total** |7 | |6 | |

---
## Decision

**Selected model:** Claude haiku 4.5 

**Rationale:** Claude haiku 4.5 fits for purpose, most of the work was done. The only limit is to generate xls and ppt. But Images that could be generated is enough

---

## Active Constraint

**What could change this decision within 30 days:**
[One sentence — e.g., token budget cap, client tool approval, context window requirement changes]

---

## Revision history

| Version | Date | Change |
|---------|------|--------|
| 1.0 | 2026-06-25 | Initial commit |