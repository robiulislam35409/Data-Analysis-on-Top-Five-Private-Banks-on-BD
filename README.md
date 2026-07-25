# 🏦 Comparative Financial Performance Analysis — Bangladeshi Banking Sector (FY2021–FY2025)

A data-analyst style research report comparing the five-year financial performance of five major private commercial banks in Bangladesh: **BRAC Bank PLC, City Bank PLC, Eastern Bank PLC, Dutch-Bangla Bank PLC, and Prime Bank PLC**. The report is delivered as a formatted Word document (`.docx`) built on top of an Excel-based financial dataset and dashboard.

---

## 📄 About This Project

This project applies core financial-analytics techniques — **CAGR, Year-over-Year (YoY) growth, profitability ratios, asset-quality trends, earnings-quality analysis, and market-share analysis** — to publicly disclosed bank financials, in order to identify which banks are performing well and which show signs of weakness over FY2021–FY2025.

The output is a structured, report-style document suitable for a portfolio, an academic submission, or an investor/analyst briefing.

---

## 🎯 Objectives

1. Evaluate and compare the financial performance of the five banks using officially reported annual figures.
2. Measure growth trajectories of assets, deposits, and loans & advances via CAGR and YoY analysis.
3. Assess profitability through NPAT growth, EPS growth, ROA, and ROE.
4. Evaluate asset quality and credit risk exposure via NPL ratio trends.
5. Examine earnings quality by comparing NPAT growth against EPS growth (dilution effect).
6. Determine each bank's FY2025 market share by total assets.
7. Identify the best- and weakest-performing bank(s) using a composite view of growth, profitability, efficiency, and risk.
8. Provide data-driven observations useful to investors, depositors, regulators, and bank management.

---

## ❓ Research Questions

- Which bank recorded the highest growth in assets, deposits, and loans (FY2021–FY2025)?
- Which bank shows the strongest, most consistent profitability (ROA, ROE, NPAT growth)?
- Which bank has the best/worst NPL ratio trend?
- Is there a trade-off between growth and profitability/asset quality across the peer group?
- Which bank holds the largest market share, and does scale translate into superior returns?
- Where NPAT growth diverges from EPS growth, what does that imply about capital dilution?
- Are there visible signs of financial shock or deterioration in any bank/year?
- Which bank offers the strongest overall risk-adjusted performance?

---

## 🗂️ Data & Methodology

**Data source:** Audited annual reports (FY2021–FY2025) published on the official investor-relations pages of each bank — see [References](#-references) below. Metrics used: Total Assets, Total Deposits, Total Loans & Advances, Operating Profit, Net Profit After Tax (NPAT), Earnings Per Share (EPS), Return on Assets (ROA), Return on Equity (ROE), and Non-Performing Loan (NPL) Ratio.

**Techniques applied:**
| Technique | Purpose |
|---|---|
| CAGR (2021–2025) | Average annualized growth in assets, deposits, loans, NPAT, EPS |
| YoY Growth | Short-term momentum and single-year shocks |
| ROA / ROE | Profitability efficiency (FY2025) |
| NPL Ratio Trend | Asset quality / credit risk over 5 years |
| NPAT vs. EPS Gap | Earnings quality / dilution impact |
| Op. Profit ÷ Assets | Operational efficiency proxy |
| Market Share (Assets) | Relative scale within the peer group, FY2025 |

The underlying calculations (raw data, dashboard, pivot tables, and 18 charts) were built in Excel using `INDEX/MATCH`, `SUMIFS`, `IFERROR`, PivotTables, and Slicers; this report synthesizes those results into a written analysis.

---

## 🔑 Key Findings (Summary)

| Rank | Bank | Strength | Concern |
|---|---|---|---|
| 1 | **City Bank PLC** | Best ROA (1.70%) & ROE (24.40%); lowest, most stable NPL ratio | Smaller scale than BRAC |
| 2 | **BRAC Bank PLC** | Fastest growth (assets/deposits/loans/NPAT); largest market share (30.19%) | Wide NPAT–EPS gap (dilution) |
| 3 | **Prime Bank PLC** | Cleanest earnings quality; improving NPL trend | Smallest scale, slowest loan growth |
| 4 | **Eastern Bank PLC** | Stable, moderate all-round performer | Very weak EPS growth (2.97% CAGR) |
| 5 | **Dutch-Bangla Bank PLC** | Large legacy market share | Weakest growth; NPL ratio nearly doubled; FY2024 profit shock |

> Dutch-Bangla Bank PLC's FY2024 shows a clear red flag: NPAT fell 14.9% YoY, ROA collapsed to 0.70%, and the NPL ratio spiked to 7.70% — the weakest single-year performance recorded in the dataset.

---

## 📁 Repository Contents

| File | Description |
|---|---|
| `<a href://https://github.com/robiulislam35409/Data-Analysis-on-Top-Five-Private-Banks-on-BD/commit/76342f65e5333fe6a16b057e5ccc28a6a97df305#diff-eaaf9c76c4ec3d2d847a544003cd05bc35513fe95c0f5e69590bc866f2fb0b24` | Source workbook — Raw Data, Interactive Dashboard, Pivot Tables, and Analysis sheets with 18 charts |
| `<a href://https://github.com/robiulislam35409/Data-Analysis-on-Top-Five-Private-Banks-on-BD/commit/76342f65e5333fe6a16b057e5ccc28a6a97df305#diff-407ba5e23683e92e903df4a26f94c4230c2d6fa800850de968924fcce6fb416e` | Full written report: objectives, research questions, methodology, findings, ranking, recommendations, limitations, and references |

---

## 📑 Report Structure (Word Document)

1. Introduction & Background
2. Objectives of the Study
3. Research Questions
4. Data Source & Methodology
5. Growth Analysis (CAGR)
6. Profitability Analysis (ROA/ROE, NPAT vs. EPS)
7. Asset Quality (NPL Ratio Trend)
8. Efficiency & Market Share
9. Bank-wise Findings
10. Overall Ranking
11. Recommendations
12. Limitations of the Study
13. References

---

## 🛠️ Tools & Skills Used

- **Microsoft Excel** — `INDEX/MATCH`, `SUMIFS`, `IFERROR`, CAGR/YoY formulas, PivotTables, Slicers, dashboard design
- **Microsoft Word** — structured report writing, data tables, hyperlinked references
- Financial statement analysis · ratio analysis · comparative benchmarking

---

## ⚠️ Limitations

- Limited to five private commercial banks; excludes state-owned and foreign banks operating in Bangladesh.
- ROA/ROE compared only for FY2025; a full five-year ratio trend would add further depth.
- Based purely on quantitative, reported figures — governance, management quality, and macroeconomic context are not incorporated.
- Dutch-Bangla Bank PLC figures in the source dataset carry an extra decimal place, suggesting a possible unit/rounding difference; this does not change the direction of the findings but should be cross-checked against the original annual report.

---

## 📚 References

- **BRAC Bank PLC.** (2025). *Annual Reports, FY2021–FY2025.* https://www.legacy.bracbank.com/en/investor-relations
- **City Bank PLC.** (2025). *Annual Reports, FY2021–FY2025.* https://www.citybankplc.com/reports
- **Dutch-Bangla Bank PLC.** (2025). *Annual Reports, FY2021–FY2025.* https://www.dutchbanglabank.com/investor-relations/financial-statements.html
- **Eastern Bank PLC.** (2025). *Annual Reports, FY2021–FY2025.* https://www.ebl.com.bd/annual-reports
- **Prime Bank PLC.** (2025). *Annual Reports, FY2021–FY2025.* https://www.primebank.com.bd/annual-reports

---

## 📌 Disclaimer

This project is prepared for educational and portfolio purposes only. It does not constitute investment, credit, or financial advice. All figures are drawn from publicly available annual reports; readers should verify current data directly from each bank's official website before making any financial decisions.
