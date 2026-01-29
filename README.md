# SQL_Project
# E-commerce Email Engagement & User Acquisition Analysis

## SQL Techniques Used
* **Common Table Expressions (CTEs):** For structuring complex logic.
* **Window Functions:** `DENSE_RANK`, `SUM() OVER`.
* **Aggregations:** `COUNT(DISTINCT)`, `GROUP BY`.
* **Set Operators:** `UNION ALL`.
* **Joins:** `LEFT JOIN`, `INNER JOIN` on multiple keys.

## Description
This SQL script performs a comprehensive analysis of user account growth and email marketing performance across different countries. It aggregates data from multiple sources (accounts, sessions, email logs) to calculate key metrics such as account verification rates, unsubscribe rates, and email engagement (sent, opened, visited).

## Key Objectives
- **Data Aggregation:** Aggregates daily metrics for user acquisition and email activity.
- **Unified View:** Merges distinct datasets using `UNION ALL` to align account and email metrics.
- **Ranking & Trends:** Uses Window Functions (`DENSE_RANK`) to rank countries based on total user base and email volume.
- **Top Performance Filtering:** Filters the output to focus specifically on the top 10 performing regions.

## Technical Stack & Features
- **CTEs (Common Table Expressions):** Used to modularize logic into `account_metrics` and `email_metrics` for better readability.
- **Window Functions:** Applied `SUM() OVER` and `DENSE_RANK()` for running totals and ranking countries without collapsing rows.
- **Set Operations:** Utilized `UNION ALL` to combine disparate data sources (User Accounts vs. Email Logs).
- **Complex Joins:** Performed multi-level joins to link user actions with session parameters and geographical data.

## How It Works
1. **Extraction:** The query first separates account creation metrics and email interaction logs into two temporary tables (CTEs).
2. **Unification:** It merges these tables to align metrics by date, country, and user verification status.
3. **Ranking:** Using window functions, it calculates the total volume per country and assigns a performance rank.
4. **Filtering:** Finally, it returns data only for the top 10 countries leading in either account creation or email volume.
