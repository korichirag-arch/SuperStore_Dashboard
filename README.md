# 📊 Superstore Sales Dashboard — Power BI

An interactive Power BI report built on the **Sample - Superstore** dataset. It cleans the raw CSV with Power Query and turns it into a dark-themed, two-page dashboard. The dashboard tracks sales, profit, quantity and discount across regions, categories and cities.<img width="1455" height="844" alt="Screenshot 2026-12-18 110820" src="https://github.com/user-attachments/assets/dc6f0910-017b-42f7-9745-da20db5c2416" />


---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Dataset](#-dataset)
3. [Data Preparation (Power Query)](#-data-preparation-power-query)
4. [Data Model](#-data-model)
5. [Report Pages & Visuals](#-report-pages--visuals)
6. [Interactivity](#-interactivity)
7. [Theme & Layout](#-theme--layout)
8. [Screenshots](#-screenshots)
9. [Key Insights](#-key-insights)
10. [How to Open](#-how-to-open)
11. [Repository Structure](#-repository-structure)
12. [Tools Used](#-tools-used)
13. [Author](#-author)

---

## 🎯 Project Overview
The goal of this project is to analyze retail performance and answer questions like:
- Which **regions** and **categories** generate the most sales and profit?
- Which **cities and states** contribute most to profit?
- How do **discounts** relate to overall performance?
- Which customers and products sit behind the numbers (drill-down on the *Order Details* page)?

## 📂 Dataset
| Item | Details |
|---|---|
| Name | Sample - Superstore |
| Format | CSV (21 columns) |
| Key fields | Order Date, Ship Date, Ship Mode, Customer, Segment, City, State, Region, Category, Sub Category, Product, Sales, Quantity, Discount, Profit |

## 🛠 Data Preparation (Power Query)
The raw CSV was cleaned in Power Query with **8 transformation steps**:

| # | Step | Purpose |
|---|---|---|
| 1 | Promote headers | Use the first row as column names |
| 2 | Change column types | Set text, whole number, decimal and date types for all 21 columns |
| 3 | Rename column | `Sub-Category` → `Sub Category` |
| 4 | Trim text | Remove extra spaces from `Product Name` |
| 5 | Filter rows | Exclude the `Home Office` segment (`Segment <> "Home Office"`) |
| 6 | Split column by delimiter | Split `Order ID` on `-` into `Order ID.1`, `Order ID.2`, `Order ID.3` |
| 7 | Change column types | Set types on the three new Order ID columns |
| 8 | Remove columns | Drop `Row ID`, `Country`, `Postal Code` |

## 🧩 Data Model
- **Fact table:** `Sample - Superstore`
- **Date tables:** auto date/time tables for `Order Date` and `Ship Date`
- **Relationships:** `Order Date → Date (M:1)`, `Ship Date → Date (M:1)`, both single-direction
- **Measure:** `Total Sales`

## 📈 Report Pages & Visuals

### Page 1 — Dashboard
| Visual | Type | Fields |
|---|---|---|
| Sum of Sales | KPI Card | Sales (Sum) |
| Sum of Profit | KPI Card | Profit (Sum) |
| Sum of Quantity | KPI Card | Quantity (Sum) |
| Average of Discount | KPI Card | Discount (Average) |
| Sales by Category | Clustered Bar Chart | Category, Sales |
| Profit by Region | Clustered Bar Chart | Region, Profit |
| Sales by Category & Region | Column Chart | Category, Region (legend), Sales |
| Profit by City & State | Pie Chart | City, State, Profit |
| Category filter | Slicer (dropdown) | Category |
| Region filter | Slicer (dropdown) | Region |
| Logo | Image | Branding |

### Page 2 — Order Details
A detailed table for drill-through analysis. Columns: Customer ID, Customer Name, Region, Category, Sub Category, State, Product Name, Product ID, Quantity, Profit and Sales.

## 🎛 Interactivity
- **2 slicers:** Region and Category.
- **Filter pane configured:**
  - Page-level filter on **Ship Mode** (Standard Class and Second Class).
  - Visual-level filter on the Category bar chart.
- **Cross-filtering:** selecting a bar, column or pie slice filters the related visuals. Examples:
  - Region slicer ↔ Pie chart ↔ Column chart ↔ KPI cards
  - Category slicer ↔ Pie chart ↔ Column chart ↔ KPI cards
  - Column chart / bar chart selection ↔ KPI cards and pie chart
- **Edit interactions:** some visuals are set to *No filter*, for example Sales by Category does not react to the slicers. This keeps those visuals stable as reference charts.

## 🎨 Theme & Layout
- Built-in **Dark theme** (`ReportThemeDark`) on top of the Fluent 2 base theme.
- 2 pages, 1920 × 1080, Fit-to-page.
- Layout: KPI cards in the header row, slicers and charts in a consistent grid, logo top-left.

## 💡 Key Insights
> Fill these in with the actual numbers from your dashboard.

- Top region by sales: **_____**
- Most profitable category: **_____**
- Average discount: **_____ %**
- Cities or states with negative profit: **_____**

## ▶️ How to Open
1. Install **Power BI Desktop** (free, Windows).
2. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
3. Open `SuperStore.pbix`.
4. If Power BI shows a *data source error*, go to **Home → Transform data → Data source settings → Change Source** and point to your local `Sample - Superstore.csv`.
   (The original path was `D:\DataSets\Sample - Superstore.csv`.)

## 📁 Repository Structure
```
├── SuperStore.pbix
├── Sample - Superstore.csv
├── README.md
└── screenshots/
    ├── dashboard.png
    ├── order-details.png
    ├── power-query.png
    └── data-model.png
```

## 🧰 Tools Used
- Power BI Desktop
- Power Query (M)
- DAX
- Git & GitHub

## 👤 Author
**Chirag Kori**
---
