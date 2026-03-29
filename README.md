# 🚴 Adventure Works — Sales Performance & Strategic Insights

## Project Overview

This project was completed as part of the **Turing College** data analytics program. The analysis explores Adventure Works' sales performance across online and offline channels, product categories, regions, and discount strategies — covering fiscal years 2002 to 2004.

Two tailored presentations were prepared for different audiences:
- **Executive Leadership** — high-level strategic overview (~5 min)
- **Sales Department** — detailed tactical analysis (~10 min)

> ⚠️ **Note:** The Adventure Works database was provided by Turing College for educational purposes and is not available to third parties.

---

## Background & Task

The goal was to analyze sales data and present findings to two different stakeholders — Executive Leadership and the Sales Department. Each audience required a different level of detail, focus, and communication style, supported by a dedicated Tableau dashboard.

Key areas of analysis:
- Overall revenue, gross profit, and order volume trends (FY2002–FY2004)
- Online vs. offline channel performance
- Regional profitability breakdown
- Product category performance
- Discount strategy effectiveness
- Customer purchase behavior and sales reasons

---

## Key Findings

**Revenue & Profit Growth**
- In FY2004, revenue reached $52.75M — a 56% increase year-over-year
- Gross profit and order volumes grew 5.5× compared to FY2003

**Online vs. Offline**
- Online orders grew by 20%, now representing 92.14% of total order volume
- Despite high volume, offline channels still account for 68.77% of revenue — but are increasingly unprofitable
- Offline gross profit was negative for most of FY2004 across most categories

**Regional Performance**
- Australia led all regions with $1.65M gross profit
- US Northeast and Southeast consistently reported negative gross profit
- US Central was the only US in-store region with a modest positive result

**Product Categories**
- Bikes generated the most gross profit ($4.90M) — but only online; in-store bike sales were predominantly negative
- Accessories led in order volume (48.9K) with stable margins
- Components had no online sales channel

**Discount Effectiveness**
- Volume discounts on Accessories and Clothing were the most effective strategy
- Discontinued product discounts produced negative gross profit and minimal value
- New product discounts were negative in stores but turned overall profit positive during the period

**Customer Behavior**
- In FY2003, 64% of purchases were driven by promotions
- By FY2004, 75.5% of customers cited attractive pricing as the primary purchase driver

---

## SQL Queries

Four queries were used to extract and prepare the data. Full queries are also available in Google Sheets (link below).

<details>
<summary>1. Order Information with Regions and Channel Type</summary>

```sql
SELECT
  salesorderid,
  orderdate,
  salespersonid,
  CASE
    WHEN salesPersonid IS NULL THEN 'online'
    ELSE 'offline'
  END AS sales_type,
  territory.name AS region,
  territory.countryregioncode,
  territory.group
FROM `adwentureworks_db.salesorderheader` sales
JOIN `adwentureworks_db.salesterritory` territory
  ON sales.TerritoryID = territory.TerritoryID
```

</details>

<details>
<summary>2. Sales Order Products with Gross Profit</summary>

```sql
SELECT
  salesorder.salesorderid,
  salesorder.productid,
  salesorder.orderqty,
  salesorder.specialofferid,
  ROUND(LineTotal, 2) AS linetotal,
  ROUND(LineTotal - (product.standardcost * orderqty), 2) AS grossprofit,
  product.name AS product,
  prodcat.name AS product_category
FROM `adwentureworks_db.salesorderdetail` salesorder
LEFT JOIN `adwentureworks_db.product` product
  ON salesorder.productid = product.productid
JOIN `adwentureworks_db.productsubcategory` prodsub
  ON prodsub.productsubcategoryid = product.productsubcategoryid
JOIN `adwentureworks_db.productcategory` prodcat
  ON prodcat.productcategoryid = prodsub.productcategoryid
```

</details>

<details>
<summary>3. Discount Information</summary>

```sql
SELECT
  SpecialOfferID,
  Description,
  Type,
  StartDate,
  EndDate,
  DiscountPct
FROM `adwentureworks_db.specialoffer`
```

</details>

<details>
<summary>4. Order Reasons</summary>

```sql
SELECT
  salesheader.salesorderid,
  salesreason.name
FROM `adwentureworks_db.salesorderheader` salesheader
JOIN `adwentureworks_db.salesorderheadersalesreason` salesheaderreason
  ON salesheader.salesorderid = salesheaderreason.salesorderid
JOIN `adwentureworks_db.salesreason` salesreason
  ON salesreason.salesreasonid = salesheaderreason.salesreasonid
```

</details>

---

## Strategic Recommendations

1. **Invest in Online Sales** — consistent profitability and growing consumer preference make online channel expansion the clearest path to growth
2. **Restructure Physical Store Product Mix** — reduce underperforming in-store categories (especially Bikes) and focus on profitable items
3. **Expand Volume Discounts** — proven to be the most effective discount strategy across both channels
4. **Address Regional Underperformance** — investigate Australia's success factors and apply them to struggling US regions (Northeast, Southeast)
5. **Adapt Pricing Strategy** — shift from promotion-heavy messaging to competitive pricing, reflecting the dominant customer purchase driver in 2004

---

## Limitations

- Gross profit is calculated as `order line total - (standard cost × quantity)` — operating costs, shipping, and overheads are not included
- Sales reasons are only captured for online orders, limiting behavioral analysis for offline customers
- The dataset covers FY2002–FY2004 only; seasonal or longer-term trends cannot be fully assessed
- No external data (marketing spend, competitor pricing, economic context) is available to explain regional or channel anomalies

---

## Project Links

### Presentations
| Audience | Link |
|---|---|
| 📊 Executive Leadership | [Google Slides](https://docs.google.com/presentation/d/1WdhWW8W0qHY63IseuD-DJtj1eT_KTElNbVP5KokDfGs/edit?usp=sharing) |
| 📊 Sales Department | [Google Slides](https://docs.google.com/presentation/d/1YkAhZKFuvINkAXrwc7BNEom8Y_Vtrzlxw0uFR7sJKrc/edit?usp=sharing) |

### Tableau Dashboards
| Audience | Link |
|---|---|
| 📈 Executive Leadership | [Tableau Public](https://public.tableau.com/views/ExecutiveLeadershipAdventureWorksSalesPerformancedashboard/AdventureWorksRevenueandSalesPerformancedashboard?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) |
| 📈 Sales Department | [Tableau Public](https://public.tableau.com/views/SalesDepartmentAdventureWorksSalesPerformancedashboard_17271169874170/AdventureWorksRevenueandSalesPerformancedashboard?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link) |

### Data (Google Sheets)
| Dataset | Link |
|---|---|
| 🗂 Sales Order Products | [Google Sheets](https://docs.google.com/spreadsheets/d/1ZSEUKYBhRf1xxnsl08dobrImnGwEKY3VEAKZewi1bL0/edit?usp=sharing) |
| 🗂 Order Information | [Google Sheets](https://docs.google.com/spreadsheets/d/1pCHh66Ba8A8Ob0nitgsTVO76E35dhASlf8XVTYF8eRo/edit?usp=sharing) |
| 🗂 Discounts | [Google Sheets](https://docs.google.com/spreadsheets/d/1JOS8PWJ7auknn1vQI1o-hvJZ4FpvprMkk1eh97qRQGA/edit?usp=sharing) |
| 🗂 Order Reasons | [Google Sheets](https://docs.google.com/spreadsheets/d/1BoydC_M2iXJ5jNoqsvPpFz-lYUJ6UWMUX6cqIX_fqPU/edit?usp=sharing) |
| 🗂 SQL Queries | [Google Sheets](https://docs.google.com/spreadsheets/d/11uqm4Fzru3p_nKwVtvxo54-Uz08VG1h8z-vOdqaY5Ys/edit?usp=sharing) |

---

## Tools Used

| Tool | Purpose |
|---|---|
| Google BigQuery | SQL data extraction |
| Tableau Public | Dashboard & visualizations |
| Google Slides | Presentations |
| Google Sheets | Intermediate data storage |
