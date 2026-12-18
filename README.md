<a href="https://github.com/parrithi/equity-index-data-quality-analysis">
  <picture>
    <source media="(max-width: 680px)" srcset="https://raw.githubusercontent.com/parrithi/Parrithi/main/assets/equity-mobile.svg">
    <img width="100%" src="./assets/equity.svg" alt="Parrithi Ela · Equity index data analysis · MBA in Business Analytics and Finance · SQL, Excel and Power BI. After buybacks, promoter ownership rose by 32.1 basis points at Infosys in 2025, 11.6 at TCS in 2023 and 5.9 at Wipro in 2023.">
  </picture>
</a>

<p align="center">
  <strong>Open to entry-level Equity Index Data Analyst roles</strong> &nbsp; · &nbsp; Chennai, India &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/parrithi-ela-7033312b9/">LinkedIn</a> &nbsp; · &nbsp; <a href="mailto:parrithi1008@gmail.com">Email</a>
</p>

I’ve studied Indian equity markets independently for **over four years**, including futures and options (F&O). I’ve participated in share buybacks, applied for several IPOs and received allotments in multiple offerings.

I use **SQL and Excel** to investigate questions I encounter as an investor. **How can shareholders own fewer shares but a larger stake?**

## [Equity data analysis](https://github.com/parrithi/equity-index-data-quality-analysis) · Three Indian buybacks

Wipro’s promoters held 4.84% fewer shares after the buyback. The company’s total share count fell by 4.91%, so their stake rose by **5.9 basis points**.

I rebuilt the closing share counts for **Infosys, TCS and Wipro** from public filings. Each total matched the issuer’s reported balance. I also tested 18 simulated records in Excel and PostgreSQL. Both tools flagged the same 15 exceptions.

- **Share count reconciliation** · Omitting an employee allotment left my Infosys sample **223,060 shares short**. Both versions still showed **13.37%** promoter ownership after rounding.
- **Review dates** · The allotment took effect on 20 November 2025. Infosys disclosed it a day later. I kept the dates separate so a reviewer can check what was known at a given cutoff.
- **Free float** · I verified that non-promoters held 86.63% of Infosys. I would check for other restricted holdings before using that figure as free float.

[Read the three-page report](https://github.com/parrithi/equity-index-data-quality-analysis/blob/main/reports/Parrithi_Ela_Infosys_Buyback_Review.pdf) &nbsp; · &nbsp; [Excel workbook](https://github.com/parrithi/equity-index-data-quality-analysis/blob/main/workbook/Equity_Review.xlsx) &nbsp; · &nbsp; [PostgreSQL checks](https://github.com/parrithi/equity-index-data-quality-analysis/blob/main/sql/review.sql) &nbsp; · &nbsp; [Filing references](https://github.com/parrithi/equity-index-data-quality-analysis/blob/main/docs/evidence.md)

## More work in SQL

| Project | What I checked |
| :--- | :--- |
| [Sales data warehouse](https://github.com/parrithi/sql-data-warehouse-project) | Combined six CRM and ERP files in SQL Server and [checked for duplicate keys and unmatched sales](https://github.com/parrithi/sql-data-warehouse-project/blob/main/tests/quality_checks_gold.sql) across 27,659 orders. |
| [Conversion analysis](https://github.com/parrithi/sql-business-case-files/tree/main/cases/case-02-product-usage-funnel-analysis) | Two engaged users and two buyers suggested 100% conversion. [Matching user IDs](https://github.com/parrithi/sql-business-case-files/blob/main/cases/case-02-product-usage-funnel-analysis/queries/04_validate_funnel.sql) revealed just 50% in this sample. |
| [Query performance](https://github.com/parrithi/Spotify-Streaming-Analytics) | Used `EXPLAIN ANALYZE` to measure how indexing the artist column cut one PostgreSQL query from 12.401 ms to 0.151 ms. |

## Experience and education

**ATS Share Brokers · MBA Project Intern**  
I spoke with prospective clients about demat accounts. My MBA project used SQL, Excel and SPSS to study churn across 500 synthetic client records.

**Bonfiglioli Transmissions · Data Analyst Intern**  
I combined six production worksheets and built Excel PivotTables with slicers for weekly supply chain reports.

**Technical skills** · SQL (joins, CTEs, window functions) · Excel · Power BI (Power Query, DAX) · Python basics (pandas, NumPy)

**MBA in Business Analytics & Finance** · Crescent School of Business  
**B.E. in Mechanical Engineering** · Knowledge Institute of Technology
