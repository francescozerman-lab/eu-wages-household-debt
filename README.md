# EU Wages, Low-Pay Incidence & Household Debt (Eurostat)

End-to-end data analytics project comparing European Union countries across average wages, statutory minimum wages, low-wage earner shares, and household debt-to-income ratios using **Eurostat** data, **Google BigQuery (SQL)**, and **Tableau Public**.

## Live Dashboard
* **Tableau Public:** https://public.tableau.com:9443/views/EUWagesHouseholdDebt/EUWagesHouseholdDebt?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link

![EU Wages & Household Debt Dashboard](tableau/EU%20Wages%20%26%20Household%20Debt.png)

## Project Structure
* `sql/mart_eu_wages_debt.sql` — Data cleaning, standardization & analytical mart query
* `data/eu_analytics.csv` — Exported analytical dataset used for Tableau visualization
* `tableau/EU Wages & Household Debt.png` — Full interactive dashboard preview
* `README.md` — Project documentation and overview

## Data Pipeline & Methodology
1. **Source Data (Eurostat):** Multi-domain Eurostat indicators covering average earnings (`nama_10_fte`), statutory minimum wages (`earn_mw_cur`, annualized to 12 months), low-wage earners (`earn_ses_pub1s`), and household debt relative to gross disposable income (`nasa_10_ki`).
2. **Data Transformation (`mart_eu_wages_debt` in BigQuery):**
   * Standardized inconsistent country identifiers and labels across SDMX-CSV source tables using an internal country dimension mapping (`EU27` / `EU27_2020`, ISO codes, and English labels).
   * Normalized time periods (`year`) via regex extraction to ensure clean cross-metric joins and filtering from 2015 onward.
   * Built comparative benchmark fields against EU27 reference values (percentage salary gaps, percentage-point debt differences, year-over-year salary growth, and minimum-to-average wage ratios).
3. **Visualization & Interactivity (Tableau Public):**
   * **EU Salary Gap Map:** Diverging choropleth map highlighting countries above and below the EU salary benchmark, with rich tooltips.
   * **Salaries vs. Household Debt:** Scatter plot comparing average annual salary (`EUR`) against household debt-to-income (`%`) by country.
   * **Minimum vs. Average Wages:** Ranked side-by-side comparison showing average annual pay alongside 12-month minimum wages (and highlighting countries without a statutory national minimum wage).
   * **Cross-Filtering:** Clicking a country updates related views, and year filtering keeps the analysis synchronized.

## Key Insights to Highlight
* **Structural Wage Dispersion:** Clear gaps persist across EU member states in average compensation and statutory minimum wage floors.
* **Wage vs. Debt Context:** High nominal salaries do not always map 1-to-1 to lower household debt-to-income ratios, making multi-metric comparisons essential.
* **Data Completeness Nuances:** Several EU countries (such as Italy, Denmark, Finland, Sweden, and Austria) do not enforce a statutory national minimum wage, and certain series have reporting gaps in specific years—explicitly preserved rather than hidden.

## Next Improvements
* Add a dedicated KPI banner and dynamic year selector directly on the dashboard canvas.
* Incorporate purchasing power standard (PPS) comparisons alongside nominal EUR figures.

