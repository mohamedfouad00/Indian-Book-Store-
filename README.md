# Indian Book Store Commercial & Profitability Analytics

![Status](https://img.shields.io/badge/Status-Completed-0F6B5B?style=for-the-badge&logo=github&logoColor=white)
![Tools](https://img.shields.io/badge/Tools-Power%20BI%20%7C%20Excel-C68B00?style=for-the-badge&logo=microsoftpowerbi&logoColor=white)
![Database](https://img.shields.io/badge/Database-SQL%20Server-2E3436?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![Language](https://img.shields.io/badge/Language-Python-1E847F?style=for-the-badge&logo=python&logoColor=white)

An end-to-end commercial analytics solution evaluating **176,221 book units sold**, **₹39,345 in revenue**, and **₹11,804 in net profit (30% margin)** across an Indian online book store (Flipkart bestsellers dataset) — uncovering SKU Pareto concentration, delivery-speed profit leverage, rating-vs-margin anomalies, and competitive-exam publisher dominance using Python, SQL Server, Power BI, and Excel.

---

## Project Overview

This project converts raw e-commerce book catalog and sales data into an actionable retail BI suite designed for merchandising, pricing, and fulfillment teams to balance unit volume with per-SKU profit density.

**Key Metrics:**
- **176,221** Total Units Sold
- **₹39,345** Total Revenue
- **₹27,542** Total Cost (**70%** Cost Ratio)
- **₹11,804** Net Profit (**30%** Profit Margin)
- **4.41 / 5.0** Average Customer Rating
- **49%** Share of Total Net Profit Driven by **Today Delivery**

---

## Navigation Pane

- **New to this project?** → [Getting Started](#getting-started)
- **Want dashboards?** → [Dashboards](#dashboards)
- **Looking for insights?** → [Key Insights](#key-insights)
- **Want SQL analysis?** → [SQL Queries](#sql-queries)
- **Want strategic takeaways?** → [Business Recommendations](#business-recommendations)
- **Need tech details?** → [Tech Stack](#tech-stack)
- **Looking for the executive report?** → [Reference Resources](#reference-resources)
- **Contact information?** → [Support & Contact](#support--contact)

---

## Key Insights

### 1. Top Profit-Generating Titles vs. High-Volume Traffic Drivers

**Top SKUs by Net Profit**

| Book Title | Publisher / Format | Revenue (₹) | Cost (₹) | Net Profit (₹) | Rating |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **IAS Samanya Adhyayan Notes (UPSC)** | Paperback, Hindi, ToppersNotes | ₹5,645 | ₹3,951.50 | **₹1,693.50** | 4.20 |
| **Tintin Paperback Boxed Set (23 Titles)** | Paperback, Multi | ₹4,540 | ₹3,178.00 | **₹1,362.00** | 4.30 |
| **B D Chaurasia's Human Anatomy (4 Vol)** | Paperback, BD Chaurasia | ₹2,236 | ₹1,565.20 | **₹670.80** | 4.60 |
| **Junior Teacher Contractual (JTC)** | Paperback, Odia, i care panel | ₹920 | ₹644.00 | **₹276.00** | 4.20 |
| **Indian Polity** | English, Paperback, Laxmikanth M | ₹759 | ₹531.30 | **₹227.70** | 4.60 |

**Top Volume Traffic Drivers (Pareto Effect):**
- **Lucent GK:** 56,305 units · **Math Concept King:** 26,148 units · **My First Picture Library:** 16,149 units · **Complete Arithmetic:** 9,925 units

**Insight:** High-unit-volume bestsellers act primarily as customer acquisition and traffic magnets on thin per-unit margins, whereas specialized **UPSC/SSC exam sets and medical reference bundles** drive the highest absolute profit density per sale.

---

### 2. Delivery Speed as a Profit Lever

| Delivery Type | Units Sold | Net Profit (₹) | Share of Total Profit | Strategic Role |
| :--- | :---: | :---: | :---: | :--- |
| **Today Delivery** | 59,851 | **₹5,787** | **49.0%** | Core profit engine — urgency beats discounting |
| **Not Important** | 102,576 | ₹5,179 | 43.9% | High-volume baseline fulfillment |
| **Hot Deals** | 13,794 | ₹837 | 7.1% | Discount-heavy, low profit yield |

**Insight:** **Today Delivery** generates nearly **half (49%) of total net profit** from just 34% of total units — proving that students preparing for competitive exams pay a clear premium for immediate availability over promotional discounts.

---

### 3. Rating vs. Profitability Paradox

| Rating Tier | Units Sold | Revenue (₹) | Net Profit (₹) | Commercial Takeaway |
| :--- | :---: | :---: | :---: | :--- |
| **Medium Rating** | **148,603** | ~₹23,000 | **₹6,797** | Primary scale & revenue backbone |
| **Low Rating** | 4,931 | ~₹9,000 | **₹2,804** | **Highest profit per unit** — niche demand with weak competition |
| **High Rating** | 22,687 | ~₹7,000 | ₹2,202 | Strong brand equity, competitive pricing |

**Insight:** Customer rating alone does not predict commercial margin. Low-rated niche titles generate **₹2,804 profit from only 4,931 units** — signaling inelastic exam-prep demand where quality upgrades can protect long-term brand trust without sacrificing pricing power.

---

### 4. Publisher & Category Positioning

Top profit-contributing publishers & segments:
- **Pinnacle Hindi:** ₹1,954 profit
- **Toppers Notes:** ₹1,693 profit
- **BD Chaurasia:** ₹671 profit
- **Study IQ:** ₹664 profit
- **Adda247:** ₹601 profit

**Insight:** Hindi-medium government exam preparation titles (UPSC, SSC, Banking, Teaching) form the commercial backbone of the store — establishing a clear niche identity as a **competitive exam specialist**.

---

## Dashboards

### 1. Executive Overview Dashboard (Power BI)
![Main Dashboard](Dashboards/Main.png)

**Purpose:** High-level profitability, customer rating, and fulfillment mix overview
**Key Metrics:** Total Profit (₹11,804), Total Cost (₹27,542), Total Units Sold (176,221), Avg Rating (4.4), Top Rated Types & Books, Top 5 Titles Revenue/Cost/Profit comparison, Rating Status & Delivery Type Revenue donuts

---

### 2. Granular SKU Profitability Table (Power BI)
![Table Dashboard](Dashboards/Table.png)

**Purpose:** SKU-level financial audit allowing managers to sort and compare Revenue, Cost, Profit, and Rating side by side across publishers and titles
**Key Metrics:** Publisher Revenue/Cost/Profit/Units grouped bar comparison + interactive full-catalog financial matrix totaling ₹39,345 revenue and ₹11,803.50 profit

---

### 3. Excel Interactive Dashboard
![Excel Dashboard](Dashboards/Excel.png)

**Purpose:** Self-service retail analytics view with dynamic rating and delivery slicers
**Features:** Total Qty (176,221), Net Profit (30% / ₹11,804) & Total Cost (70% / ₹27,542) gauge rings, High vs. Low Rating KPI tiles, Publisher Profit breakdown, Rating & Delivery donut charts, and Top Profitable Books bar chart

---

### 4. Executive Insights Report (PDF)
📄 **[Performance Insights, Strategic Growth & Business Opportunities Report (PDF)](Performance%20Insights,%20Strategic%20Growth%20&%20Business%20Opportunities%20Report.pdf)**

**Purpose:** Management-ready commercial review detailing Pareto SKU dynamics, delivery speed profitability, rating anomalies, and merchandising recommendations

---

## SQL Queries

### 1. SKU Pareto Revenue & Profit Concentration (Window Functions)
```sql
SELECT TOP (15)
    Item,
    Type                                                   AS Publisher_Format,
    SUM(Quantity)                                          AS Units_Sold,
    SUM(Revenue)                                           AS Total_Revenue,
    SUM(Profit)                                            AS Total_Profit,
    ROUND(SUM(Profit) * 100.0 / SUM(SUM(Profit)) OVER (), 2) AS Profit_Share_Pct,
    ROUND(SUM(Profit) * 1.0 / NULLIF(SUM(Quantity), 0), 2) AS Profit_Per_Unit
FROM Book_Store_Sales
GROUP BY Item, Type
ORDER BY Total_Profit DESC;
```
**Output:** Separates high-profit-density exam bundles (IAS Samanya Adhyayan, Tintin Boxed Set, BD Chaurasia) from thin-margin volume drivers.

---

### 2. Delivery Speed Profit Leverage
```sql
SELECT
    Delivery_Type,
    SUM(Quantity)                                          AS Units_Sold,
    SUM(Revenue)                                           AS Total_Revenue,
    SUM(Profit)                                            AS Total_Profit,
    ROUND(SUM(Profit) * 100.0 / SUM(SUM(Profit)) OVER (), 2) AS Profit_Share_Pct,
    ROUND(SUM(Profit) * 1.0 / NULLIF(SUM(Quantity), 0), 3) AS Profit_Per_Unit
FROM Book_Store_Sales
GROUP BY Delivery_Type
ORDER BY Total_Profit DESC;
```
**Output:** Confirms Today Delivery drives 49% of total profit (₹5,787) while Hot Deals contribute just 7.1% (₹837).

---

### 3. Rating Tier Profitability & Unit Economics
```sql
SELECT
    Rating_Status,
    SUM(Quantity)                                          AS Units_Sold,
    SUM(Revenue)                                           AS Total_Revenue,
    SUM(Profit)                                            AS Total_Profit,
    ROUND(SUM(Profit) * 1.0 / NULLIF(SUM(Quantity), 0), 3) AS Profit_Per_Unit,
    RANK() OVER (ORDER BY SUM(Profit) * 1.0 / NULLIF(SUM(Quantity), 0) DESC) AS Margin_Density_Rank
FROM Book_Store_Sales
GROUP BY Rating_Status
ORDER BY Total_Profit DESC;
```
**Output:** Reveals Low-Rated titles rank #1 in profit per unit despite lowest unit volume (4,931 units / ₹2,804 profit).

---

### 4. Publisher Profit Ranking (CTE + Cumulative Share)
```sql
WITH Publisher_Summary AS (
    SELECT
        Type                                               AS Publisher_Segment,
        SUM(Quantity)                                      AS Units_Sold,
        SUM(Revenue)                                       AS Revenue,
        SUM(Profit)                                        AS Profit
    FROM Book_Store_Sales
    GROUP BY Type
)
SELECT TOP (10)
    Publisher_Segment,
    Units_Sold,
    Revenue,
    Profit,
    ROUND(Profit * 100.0 / SUM(Profit) OVER (), 2)         AS Profit_Share_Pct,
    RANK() OVER (ORDER BY Profit DESC)                     AS Profit_Rank
FROM Publisher_Summary
ORDER BY Profit DESC;
```
**Output:** Highlights Hindi competitive exam publishers (Pinnacle Hindi, Toppers Notes, Study IQ, Adda247) as core profit engines.

---

## Business Recommendations

1. **Expand Hindi Competitive Exam Inventory:** Deepen stock in high-margin UPSC, SSC, Banking, and Teaching titles from top profit publishers (`Pinnacle Hindi`, `Toppers Notes`, `Study IQ`, `Adda247`).
2. **Use Volume Leaders for Cross-Sell Bundles:** Pair high-traffic titles (`Lucent GK`, `Math Concept King`) with higher-margin study sets (e.g., *SSC Math + Reasoning + GS* bundles) to lift basket profitability.
3. **Prioritize Today Delivery on High-Margin Exam SKUs:** Allocate fast-delivery fulfillment slots strategically to urgent exam-prep books where speed drives 49% of net profit.
4. **Restructure Hot Deals Pricing:** Audit discount-heavy Hot Deals (₹837 profit across 13,794 units) to prevent unnecessary margin erosion.
5. **Track Profit-per-Unit & Upgrade Low-Rated High-Margin Listings:** Introduce `Profit_Per_Unit` as a primary merchandising KPI and improve listing/content quality on profitable low-rated books to safeguard long-term customer trust.

---

## Tech Stack

| Component | Technology |
| :--- | :--- |
| **Data Cleaning & EDA** | Python (`pandas`, `numpy`, `matplotlib`, `seaborn`) |
| **Dashboards** | Power BI Desktop (Multi-page navigation, DAX KPIs) |
| **Self-Service BI** | Microsoft Excel (Power Query, Pivot Tables, Macros, Slicers) |
| **Database / Queries** | SQL Server (T-SQL) |
| **Executive Reporting** | Executive Insights PDF Report |

---

## Getting Started

```bash
git clone https://github.com/mohamedfouad00/Indian-Book-Store-.git
cd Indian-Book-Store-
```

1. Open [`Python Project.ipynb`](Python%20Project.ipynb) to reproduce data cleaning, profit/cost engineering, and exploratory charts.
2. Explore the dashboard views in `Dashboards/` (`Main.png`, `Table.png`, `Excel.png`).
3. Review the full executive report in [`Performance Insights, Strategic Growth & Business Opportunities Report.pdf`](Performance%20Insights,%20Strategic%20Growth%20&%20Business%20Opportunities%20Report.pdf).

---

## Project Structure

```text
Indian-Book-Store-/
├── Dashboards/
│   ├── Main.png
│   ├── Table.png
│   └── Excel.png
├── Python Project.ipynb
├── Performance Insights, Strategic Growth & Business Opportunities Report.pdf
└── README.md
```

---

## Reference Resources

- [Executive Insights & Strategic Growth Report (PDF)](Performance%20Insights,%20Strategic%20Growth%20&%20Business%20Opportunities%20Report.pdf)
- [Python EDA & Data Cleaning Notebook](Python%20Project.ipynb)

---

## Support & Contact

**Project Author:** Mohamed Fouad  
**Role:** BI & Analytics Engineer  
**Email:** m.fouad.business002@gmail.com  
**LinkedIn:** [Mohamed Fouad](https://linkedin.com/in/mohamed-fouad-88608424b)  
**GitHub:** [@mohamedfouad00](https://github.com/mohamedfouad00)

---

## License

This project is provided as-is for educational and business analytical purposes.

---

**Last Updated:** 2026  
**Dataset:** Indian Online Book Store Bestsellers (176,221 units sold)
