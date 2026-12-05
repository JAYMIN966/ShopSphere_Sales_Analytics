# ShopSphere – Tableau Dashboard Guide

## Files
| File | What it is |
|---|---|
| `shopsphere_tableau.csv` | Cleaned data with ISO dates (`YYYY-MM-DD`), so Tableau never confuses day and month |
| `ShopSphere_Dashboard.twb` | Ready-made workbook: 16 sheets and 3 dashboards. Open it with Tableau Desktop or Tableau Public. |

**Option A:** open `ShopSphere_Dashboard.twb` (keep the CSV in the same folder).
If Tableau asks where the data is, point it to `shopsphere_tableau.csv`.

**Option B:** build it yourself in about 45 minutes with the steps below. It's the same result, and you'll be able to explain every chart.

---

## 1. Connect
Connect → **Text file** → `tableau/shopsphere_tableau.csv`.
On the Data Source page, check that:
- `order_date` and `ship_date` show as **Date** (calendar icon)
- `state` has the geographic role **State/Province** (click the Abc icon → Geographic Role)
- `discount` → Default Properties → Number Format → **Percentage, 0 decimals**
- `sales` and `profit` → Default Properties → Number Format → **Currency, 0 decimals**

## 2. Calculated fields (Analysis → Create Calculated Field)
| Name | Formula | Why |
|---|---|---|
| **Profit Margin** | `SUM([profit]) / SUM([sales])` | Weighted margin. Format as % with 1 decimal. |
| **Profit or Loss** | `IF SUM([profit]) >= 0 THEN "Profit" ELSE "Loss" END` | Colors bars blue or red |
| **Discount Band** | `IF [discount] = 0 THEN "0%"`<br>`ELSEIF [discount] <= 0.2 THEN "1-20%"`<br>`ELSEIF [discount] <= 0.4 THEN "21-40%"`<br>`ELSEIF [discount] <= 0.6 THEN "41-60%"`<br>`ELSE ">60%" END` | Groups discounts into levels |
| **Shipping Days** | `DATEDIFF('day', [order_date], [ship_date])` | Delivery speed |

Colors: edit the colors of **Profit or Loss** → Profit = `#2a78d6` (blue), Loss = `#e34948` (red). Use the same colors everywhere.

## 3. Sheets
| Sheet | Columns | Rows | Marks |
|---|---|---|---|
| KPI Sales / Profit / Margin / Orders / Discount | – | – | Text: `SUM(sales)` / `SUM(profit)` / `Profit Margin` / `COUNTD(order_id)` / `AVG(discount)`. Font size 26, bold. |
| Monthly Sales Trend | `MONTH(order_date)` (continuous, green pill) | `SUM(sales)` | Line |
| Margin by Year | `YEAR(order_date)` | `Profit Margin` | Line, label on |
| Profit by Category | `SUM(profit)` | `category` (sort descending) | Bar, Color = Profit or Loss, label on |
| Profit by Region | `Profit Margin` | `region` | Bar, label on |
| Profit Map | double-click `state` | – | Map (filled), Color = `SUM(profit)`, Red-Blue Diverging palette, centered at 0 |
| Margin by Discount | `Discount Band` | `Profit Margin` | Bar, Color = Profit or Loss, label on |
| Profit by Sub-Category | `SUM(profit)` | `sub_category` (sort descending) | Bar, Color = Profit or Loss |
| Loss-Making States | `SUM(profit)` | `state` | Bar. Filter state → Condition → `SUM([profit]) < 0` (shows the 10 states). |
| Top 10 Loss Products | `SUM(profit)` | `product_name` | Bar. Filter product_name → Top → **Bottom 10 by SUM(profit)**. |
| Profit by Segment | `Profit Margin` | `segment` | Bar, label on |
| Profit by Ship Mode | `SUM(profit)` | `ship_mode` | Bar, label on |

## 4. Dashboards (size: Fixed, 1400 × 900)
**1. Executive Overview**: answers "what is happening?"
```
| Title: ShopSphere - Executive Overview                             |
| Sales | Profit | Margin | Orders | Avg Discount        (KPI row)   |
| Monthly Sales Trend (62%)          | Margin by Year (38%)          |
| Profit Map (62%)                   | Profit by Category            |
|                                    | Profit by Region              |
```
**2. Profit Leaks**: answers "why is profit lagging behind sales?"
```
| Margin by Discount                 | Profit by Sub-Category        |
| Loss-Making States | Top 10 Loss Products                          |
```
**3. Customers and Shipping**: Profit by Segment | Profit by Ship Mode

## 5. Interactivity (2 minutes, do this after opening)
1. On a sheet, right-click `region` → **Show Filter**. On the filter card, choose ▾ → **Apply to Worksheets → All Using This Data Source**. Repeat for `YEAR(order_date)` and `category`.
2. On each dashboard, add those filter cards to the top (Dashboard → Objects, or the sheet's ▾ → Filters).
3. Dashboard → Actions → Add Action → **Filter**. Source: Profit Map; Run on: Select. Now clicking a state filters the other charts.

## 6. Publish (for your GitHub / portfolio)
File → Save to **Tableau Public** → copy the link into your README.
