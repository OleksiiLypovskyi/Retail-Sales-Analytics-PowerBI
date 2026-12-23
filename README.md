# Retail Sales Analytics Dashboard (Power BI)

## Overview
An interactive multi-page Power BI report built to analyze retail sales performance, plan-vs-actual execution, year-over-year comparisons, inventory balances, and customer segments across 12 stores (Kyiv, Dnipro, and Kharkiv).

- **Interface language:** Ukrainian
- **Domain:** Retail & Sales Reporting
- **Context:** Portfolio / training BI project (certificate project, Laba)

## Tools & Stack
- **Power BI Desktop:** Power Query (data cleansing, shaping), star-schema modeling, DAX measures (SPLY, shares, variances)
- **Source format:** Tabular exports (stores, products, plans, expenses, customers)

## Report Pages
1. **Navigation / Overview:** Filter controls (year, date range, store hierarchy, currency switcher: UAH, USD, EUR) and page routing.
2. **Sales Dynamics (Валюта / Товар):** Monthly sales trends across brands (Adidas, Nike, Puma, Reebok) and categories (Footwear, Outerwear, Headwear, Underwear, Accessories).
3. **Plan-vs-Fact (План-факт):** Planned vs. actual sales, net profit, and store-level expenses (payroll, utilities, supplies, other costs).
4. **Historical Statistics (Статистика за минулі роки):** Year-over-year tracking using SPLY metrics and revenue shares by city and store.
5. **Customer Analytics (Клієнти):** Top 20 customers, average check trends, and demographic slicers (age group, gender, occupation, channel).
6. **Inventory (Залишки товарів):** Stock balance breakdown by store and category.

## Preview
- Exported report: [Project.pdf](./Project.pdf)
- Certificate: [Laba_PowerBI_Certificate.pdf](./Laba_PowerBI_Certificate.pdf)

## Key Takeaways
- **City concentration:** Kyiv stores account for roughly 57.5% of total revenue in the reported view, ahead of Kharkiv and Dnipro.
- **Multi-dimension tracking:** Combines commercial KPIs (revenue, SPLY, shares) with operational cost tables in one navigation flow.
- **Known limitations:** Exported PDF views reflect static filter states and include minor formatting/label quirks inherited from the course template.
