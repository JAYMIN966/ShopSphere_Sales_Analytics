# 🛒 ShopSphere – E-commerce Sales & Profitability Analysis

End-to-end data analytics project: **data cleaning (Python) → SQL analysis (PostgreSQL) → exploratory data analysis (Python) → Tableau dashboard → business recommendations**.

> **Business problem:** ShopSphere's sales keep growing, but management believes profit is declining. They suspect high discounts, loss-making products, or weak regions. This project tests each suspicion with data and recommends actions.

---

## 📌 Key Findings

| | Finding |
|---|---|
| 📈 | **Profit is not falling, but it isn't keeping up with sales.** Profit grew every year ($49.5K → $93.4K), but margin dropped from **13.4% (2016) to 12.7% (2017)** while sales grew +20%. |
| 💸 | **Discounts above 20% always lose money.** Only 13.9% of line items are discounted above 20%, but they lose **$135K**, almost half of total profit ($286K). |
| 🗺️ | **10 of 49 states lose money**, led by Texas (−$25.7K). Their line items average a **33.6% discount**, compared with **4.2%** in profitable states (r = −0.98). |
| 🪑 | **Furniture barely profits**: a 2.5% margin, versus ~17% for Technology and Office Supplies. **Tables** (−$17.7K), Bookcases and Supplies lose money overall. |
| 👥 | **The top 20% of customers generate 81% of profit.** Retention is strong (98.5% repeat customers). |
| 📅 | **Strong seasonality**: September, November and December bring in ~43% of yearly sales. |

<p align="center">
  <img src="visual/08_discount_vs_profit.png" width="90%" alt="Profit margin by discount level">
</p>
<p align="center">
  <img src="visual/07_state_discount_vs_margin.png" width="70%" alt="State discount vs margin">
</p>

---

## 💡 Recommendations

1. **Cap discounts at 20%.** Anything higher needs manager approval. This could recover up to **+$135K** in profit.
2. **Fix the 10 loss-making states**, starting with Texas, Ohio, Pennsylvania and Illinois, by reviewing their discount rules.
3. **Re-price or discontinue the Tables and Bookcases lines**, plus the 21 products that lost money on every sale.
4. **Stop deep discounts on Machines** (the Cubify 3D printers alone lost $12.7K).
5. **Protect the top 20% of customers** with a loyalty or account-manager program.
6. **Plan inventory and marketing around September, November and December.**

---

## 📂 Project Structure

```
ShopSphere_Sales_Analytics/
├── data/
│   ├── Sample_Superstore.csv                 # Raw dataset (9,994 rows × 19 columns)
│   └── Data Dictionary & Basic Data Profiling Report.pdf
├── notebook/
│   └── ShopSphere_EDA.ipynb                  # Step 1: data cleaning
├── cleaned_data/
│   └── Sample_Superstore_final.csv           # Cleaned dataset
├── SQL/
│   └── queries.sql                           # Step 2: table setup + 36 business queries
├── Final_EDA.ipynb                           # Step 3: full exploratory data analysis
├── visual/                                   # 12 charts exported from the EDA
├── tableau/
│   ├── ShopSphere_Dashboard.twb              # Step 4: Tableau workbook (3 dashboards)
│   ├── shopsphere_tableau.csv                # Tableau-ready data (ISO dates)
│   └── DASHBOARD_GUIDE.md                    # How each sheet and dashboard is built
└── Report/
    ├── E_commerce_Sales_and_Profitability_Analysis.pdf   # Problem statement & scope
    ├── Data_cleaning.pdf
    ├── Queries.pdf                           # SQL query results
    └── Final_Report.pdf                      # Step 5: insights & recommendations
```

---

## 🔄 Workflow

### 1. Data Cleaning ([notebook/ShopSphere_EDA.ipynb](notebook/ShopSphere_EDA.ipynb))
- Parsed **mixed date formats** (`11-08-2016` and `6/16/2016`) into one format, then checked that every order ships 0–7 days after it was placed.
- Removed non-breaking spaces and extra whitespace in product names.
- Fixed customer ID casing (`Dl-13600` → `DL-13600`).
- Converted column names to `snake_case`.
- Documented 1 duplicate line item. Large orders flagged as outliers were kept because they are real sales.

### 2. SQL Analysis ([SQL/queries.sql](SQL/queries.sql))
PostgreSQL table setup plus **36 queries** in 6 sections: KPIs, product performance, customers, regions, time trends, and discounts & shipping. The queries use CTEs, window functions (`RANK()`), `CASE` bucketing, `HAVING` and `CORR()`.

### 3. Exploratory Data Analysis ([Final_EDA.ipynb](Final_EDA.ipynb))
Distributions, outliers, KPIs and a correlation matrix, followed by one section for each business question, each with a chart and a written insight.

| | |
|---|---|
| ![](visual/02_yearly_sales_profit_margin.png) | ![](visual/03_category_sales_profit_margin.png) |
| ![](visual/04_subcategory_profit.png) | ![](visual/06_state_profit_top_bottom.png) |
| ![](visual/10_customers_segments.png) | ![](visual/12_monthly_seasonality.png) |

### 4. Tableau Dashboard ([tableau/](tableau/))
Three dashboards:
- **Executive Overview:** KPI tiles, monthly sales trend, margin by year, profit map by state, and profit by category and region.
- **Profit Leaks:** margin by discount level, profit by sub-category, loss-making states, and the top 10 loss-making products.
- **Customers and Shipping:** profit margin by segment and profit by shipping mode.

Open `ShopSphere_Dashboard.twb` in Tableau Desktop or Tableau Public, keeping the CSV in the same folder. See [DASHBOARD_GUIDE.md](tableau/DASHBOARD_GUIDE.md) for the calculated fields and how each sheet is built.

### 5. Final Report ([Report/Final_Report.pdf](Report/Final_Report.pdf))
Executive summary, answers to all 10 business questions, and recommendations.

---

## ❓ Business Questions Answered

1. Which product categories generate the highest sales? → **Technology** ($836K)
2. Which categories generate the highest profit? → **Technology** ($145K); Furniture only $18K
3. Which products consistently lose money? → **Tables, Bookcases, Supplies**; 21 products lost money on every sale
4. Which states generate the highest profit? → **California, New York, Washington**
5. Which states generate losses? → **10 states**, led by Texas, Ohio, Pennsylvania, Illinois
6. Does offering high discounts reduce profitability? → **Yes.** Every band above 20% loses money.
7. Who are our most valuable customers? → TC-20980, RB-19360, SC-20095… The top 20% of customers produce 81% of profit.
8. Which shipping mode performs best? → First Class has the best margin (13.9%); Standard Class has the most profit (by volume)
9. Which months generate the highest revenue? → **November** (best month: Nov 2017, $118K), December, September
10. What actions should management take? → See [Recommendations](#-recommendations)

---

## 🛠️ Tools & Skills
**Python** (pandas, NumPy, Matplotlib, Seaborn) · **SQL** (PostgreSQL) · **Tableau** · **Jupyter** · data cleaning · EDA · KPI design · data storytelling

## ▶️ How to Run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook notebook/ShopSphere_EDA.ipynb   # cleaning: rewrites cleaned_data/
jupyter notebook Final_EDA.ipynb                  # EDA: saves charts to visual/
```
Both notebooks work whether you start Jupyter from the project root or from their own folder.

**Dataset:** Sample Superstore (US retail orders, Jan 2014 – Dec 2017; 9,994 line items, 5,009 orders, 793 customers).
