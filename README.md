# 👗 Myntra E-Commerce Commercial & Operations Intelligence Platform
### Enterprise-Grade Power BI Sales Analytics & Supply Chain Diagnostics System

[![Power BI](https://img.shields.io/badge/Power_BI-Desktop_2024-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![DAX](https://img.shields.io/badge/DAX-Advanced_Modeling-0078D4?logo=microsoft)](https://learn.microsoft.com/en-us/dax/)
[![Power Query](https://img.shields.io/badge/Power_Query-M_Engine-2BA84A)](https://learn.microsoft.com/en-us/power-query/)
[![Python](https://img.shields.io/badge/Python-3.11_Audit_ETL-3776AB?logo=python&logoColor=white)](https://python.org)
[![Author](https://img.shields.io/badge/Author-Rudhiyansh_Sandanshiv-blue)](#)
[![Institute](https://img.shields.io/badge/Institute-Red_%26_White_Skill_Education-darkred)](#)

---

## 🎥 Project Explanation Video (Google Drive)

> 💡 **Note:** Click the link below to watch the complete walkthrough explaining the Myntra data model, Power Query mixed-date cleaning, DAX revenue & return metrics, and two-page dashboard insights.

* 🔗 **Google Drive Video Link:** **[▶️ Click Here to Watch Project Explanation Video on Google Drive](https://drive.google.com/drive/folders/13aJkdDN4d52KEeoGK7JKL3vEvTTXH70U?usp=drive_link)**

---

## 📌 Executive Summary

The **Myntra Commercial & Supply Chain Intelligence Platform** is an enterprise-grade, two-page Business Intelligence solution developed in Microsoft Power BI. Analyzing **180,000 pan-India customer orders** across **2,500 distinct SKUs** and **1.75 Million warehouse inventory units**, this project transforms complex e-commerce data streams into executive decision portals.

Built by **Rudhiyansh Sandanshiv** as an advanced portfolio project, this system models commercial revenue realization (GMV ₹144.20 Cr vs. Net Realized Revenue ₹118.90 Cr), fulfillment pipeline dynamics, reverse-logistics exposure (24.97% return rate), and warehouse SKU sizing distributions.

---

## 📸 Executive Dashboard Showcase

The dashboard features a **Luxury Light Executive UI Pattern** with full-width branded headers, soft neumorphic cards, integrated SVG watermarks, and smooth two-way interactive page navigation.

### 📑 Page 1: Executive Sales Overview (Commercial Velocity)
*Focus: Revenue velocity, customer acquisition, payment split, category demand, and top brand market share.*

![Page 1: Sales Overview](screenshots/dashboard_page1_sales_overview.jpg)

### 📦 Page 2: Operations & Supply Chain View (Logistics & Inventory)
*Focus: Warehouse sizing allocation, fulfillment pipeline status, category return risk diagnostics, and SKU performance matrix.*

![Page 2: Operations View](screenshots/dashboard_page2_operations_view.jpg)

---

## 🏗️ Enterprise Data Architecture & Star Schema

To ensure optimal in-memory VertiPaq performance, eliminate circular references, and avoid grain mismatch between orders and warehouse stock, the project implements a clean **Star Schema**:

```mermaid
erDiagram
    Dim_Product ||--o{ Fact_Orders : "SKU (1 to Many)"
    Dim_Product ||--o{ Fact_Inventory : "SKU (1 to Many)"

    Dim_Product {
        string SKU PK
        string Product_Name
        string Brand_Name
        string Category
        string Gender
        string Season
        decimal Base_Price
        decimal Web_Rating
        int Review_Count
    }

    Fact_Orders {
        string Order_ID PK
        string SKU FK
        date Order_Date
        int Quantity
        decimal Selling_Price
        decimal Gross_Merchandise_Value
        decimal Discount
        decimal Net_Revenue
        string Payment_Mode
        string Order_Status
        string City_Tier
        string Return_Flag
    }

    Fact_Inventory {
        string SKU FK
        string Size
        int Stock_Units
    }
```

### 1. Data Grain & Schema Specifications
* **`Fact_Orders` (180,000 Rows)**: Order transaction level grain containing order timestamps, quantities, discounts, realization values, and fulfillment stages.
* **`Dim_Product` (2,500 SKUs)**: Conforming product dimension created by merging the master catalog with web catalog ratings and customer reviews.
* **`Fact_Inventory` (12,500 Rows)**: Normalized warehouse stock grain created by unpivoting size columns (`XS`, `S`, `M`, `L`, `XL`) into tall attribute-value rows (`Size`, `Stock_Units`).
* **Relationships**: Single-directional `1:*` relationships from `Dim_Product[SKU]` to `Fact_Orders[SKU]` and `Fact_Inventory[SKU]`, eliminating many-to-many ambiguity and maximizing column compression.

---

## ⚙️ Power Query (M Engine) Engineering Challenges & Fixes

### 1. Mixed International Date Format Parsing
* **Technical Hurdle**: Raw transaction data contained mixed date formats (`YYYY-MM-DD` for 174,677 rows, `MM/DD/YYYY` for 2,632 rows, and `DD-MM-YYYY` for 2,691 rows). Applying a standard locale conversion produced `DataFormat.Error` crashes.
* **Engineered Solution**: Authored custom M conditional logic using `Text.Contains` to dynamically parse slash-separated US dates vs dash-separated UK/ISO dates:
```powerquery
= Table.AddColumn(#"Previous_Step", "Order_Date_Clean", each 
    if Text.Contains([Order_Date], "/") then 
        Date.FromText([Order_Date], "en-US") 
    else 
        Date.FromText([Order_Date], "en-GB"), 
    type date
)
```

### 2. Elimination of Circular Enumeration Dependency
* **Technical Hurdle**: Creating `Fact_Inventory` as a Power Query **Reference** to `Dim_Product` caused an evaluation crash (`There weren't enough elements in the enumeration to complete the operation`) when size columns were subsequently removed in `Dim_Product`.
* **Engineered Solution**: Isolated `Fact_Inventory` as an independent source query directly from `myntra_product_catalog.csv`. Selected only `SKU`, `XS`, `S`, `M`, `L`, `XL`, and applied `Table.UnpivotOtherColumns`, creating a standalone, tall inventory fact table without circular dependencies.

---

## 🧮 DAX Production Formula Dictionary

All business calculations are centralized inside a dedicated `Key Measures` container for enterprise governance and maintainability:

| Measure Name | DAX Expression | Business Context & Audited Metric |
| :--- | :--- | :--- |
| **Total Orders** | `DISTINCTCOUNT('Fact_Orders'[Order_ID])` | Total pan-India transaction volume (**180,000 orders**) |
| **Total GMV** | `SUM('Fact_Orders'[Gross_Merchandise_Value])` | Pre-discount catalog merchandise value (**₹144.20 Crore**) |
| **Total Discount** | `SUM('Fact_Orders'[Discount])` | Promotional value conceded to customers (**₹25.30 Crore**, 17.54% margin) |
| **Total Net Revenue** | `SUM('Fact_Orders'[Net_Revenue])` | Realized gross billing revenue (**₹118.90 Crore**) |
| **Average Order Value (AOV)** | `DIVIDE([Total Net Revenue], [Total Orders], 0)` | Average basket size value (**₹6,605.29 per order**) |
| **Returned Orders** | `CALCULATE([Total Orders], 'Fact_Orders'[Order_Status] = "Returned")` | Order volume returned via reverse logistics (**44,953 orders**) |
| **Return Rate %** | `DIVIDE([Returned Orders], [Total Orders], 0)` | Core operational friction metric (**24.97%**) |
| **Delivered Orders** | `CALCULATE([Total Orders], 'Fact_Orders'[Order_Status] = "Delivered")` | Successfully realized customer fulfillment (**44,951 orders**) |
| **Delivery Success Rate %** | `DIVIDE([Delivered Orders], [Total Orders], 0)` | Delivery fulfillment realization rate (**24.97%**) |
| **Total Stock Units** | `SUM('Fact_Inventory'[Stock_Units])` | Warehouse inventory available across all sizes (**1,745,414 units**) |
| **Average Product Rating** | `AVERAGE('Dim_Product'[Web_Rating])` | Customer satisfaction benchmark across 2,500 SKUs (**4.08 / 5.00 ★**) |

---

## 📊 Detailed Visual Architecture & Navigation

```
+----------------------------------------------------------------------------------------------------+
|                                    MYNTRA TWO-WAY NAVIGATION APP                                    |
+----------------------------------------------------------------------------------------------------+
|                                                                                                    |
|    [PAGE 1: SALES OVERVIEW]  ──────( Click "Operations View ➔" )──────►  [PAGE 2: OPERATIONS VIEW]  |
|               ▲                                                                        │           |
|               └────────────────( Click "← Sales Overview" )────────────────────────────┘           |
|                                                                                                    |
+----------------------------------------------------------------------------------------------------+
```

### 📑 Page 1: Sales Overview (Executive Commercial Lens)
* **Branded Header**: Myntra corporate branding with dynamic navigation button (`Operations View ➔`) linked to Page 2.
* **Interactive Slicers Row (Y: 56, H: 32)**:
  * `City_Tier`: Multi-select horizontal tiles (`Tier 1`, `Tier 2`, `Tier 3`)
  * `Gender`: Department tiles (`Beauty`, `Kids`, `Men`, `Women`)
  * `Category`: Product line tiles (`Face Wash`, `Handbags`, `Heels`, `Jeans`, `Kids Wear`, etc.)
* **Executive KPI Cards (Y: 90, H: 78)**:
  * Total Net Revenue: **₹1.19bn** (₹118.90 Cr)
  * Total Orders: **180K**
  * Average Order Value: **₹6.61K**
  * Overall Return Rate %: **25.0%**
* **Analytical Visuals**:
  * *Monthly Revenue Velocity & Seasonality*: Area/Line chart tracking month-over-month billing velocity (January to December).
  * *Revenue Share by Payment Method*: Donut chart evaluating turnover split across Credit Card, Debit Card, COD, UPI, and Wallet.
  * *Net Revenue by Product Category*: Clustered column chart with direct data labels comparing top revenue drivers.
  * *Top 7 Performing Brands*: Horizontal bar chart ranking market leaders (Nike: ₹13.11 Cr, Puma: ₹12.38 Cr, HRX: ₹12.50 Cr, US Polo: ₹12.27 Cr, H&M: ₹12.13 Cr, Zara: ₹11.46 Cr).

---

### 📦 Page 2: Operations View (Supply Chain & Inventory Lens)
* **Branded Header**: Supply chain monitoring banner with reverse navigation button (`← Sales Overview`) linked back to Page 1.
* **Dropdown Slicers Row (Y: 56, H: 32)**:
  * `Season`: Clean dropdown filter (`Summer`, `Winter`, `Festive`, `Spring`)
  * `Category`: Clean dropdown filter (`Apparel`, `Footwear`, `Beauty`, `Accessories`)
  * `Order Status`: Status selector (`Delivered`, `Returned`, `Shipped`, `Cancelled`)
* **Operational KPI Cards (Y: 90, H: 78)**:
  * Delivered Orders: **45K** (44,951 orders)
  * Delivery Success %: **24.97%**
  * Total Warehouse Stock: **1.75M Units** (1,745,414 units)
  * Average Product Rating: **4.08 ★**
* **Diagnostic Visuals**:
  * *Size-Wise Warehouse Stock*: Clustered column chart tracking inventory depth across sizes (`XS: 250K`, `S: 372K`, `M: 497K`, `L: 377K`, `XL: 249K`).
  * *Order Fulfillment Status*: Donut breakdown of the fulfillment pipeline (`Delivered`, `Shipped`, `Processing`, `Cancelled`, `Returned`).
  * *Return Rate % by Category*: Horizontal diagnostic bar chart highlighting high-return merchandise.
  * *Top Products Revenue Matrix*: High-density executive table visual breaking down SKU-level performance (`Product Name`, `Brand Name`, `Category`, `Total Orders`, `Total Net Revenue`).

---

## 💡 Strategic Business Insights & Executive Recommendations

```
====================================================================================================
1. REVERSE LOGISTICS & COD FRICTION:
   An overall return rate of 24.97% represents over ₹29.7 Crore of merchandise in reverse transit.
   Cash on Delivery (COD) orders exhibited the highest return frequency (25.42%), driven by zero
   upfront financial commitment and impulse buying.
   Recommendation: Incentivize prepaid checkout with an instant 2% discount on UPI payments.

2. FIT-DEPENDENT SIZING DISCREPANCIES:
   Apparel categories requiring exact body fit—specifically T-Shirts (25.42%), Dresses (25.42%),
   and Heels (25.37%)—account for the bulk of returns. Non-fit items (Perfume: 24.64%, Shirts: 24.40%)
   exhibit noticeably lower return rates.
   Recommendation: Deploy brand-comparative AI sizing recommendation widgets on product pages.

3. SIZING INVENTORY BELL CURVE:
   Warehouse inventory follows a standard torso distribution with Size M accounting for 28.5%
   (497K units), followed by S and L (~21% each). However, extreme sizes (XS and XL) tie up
   ~500,000 units in working capital.
   Recommendation: Shift procurement to high-frequency, smaller lot reordering for XS and XL.

4. GEOGRAPHIC EXPANSION MOMENTUM:
   Tier 2 cities generate 49.97% of total orders (89,951 orders, ₹59.33 Cr revenue), proving that
   non-metro markets are Myntra's primary commercial growth engine.
   Recommendation: Prioritize regional mini-fulfillment centers in Tier 2 logistics hubs.
====================================================================================================
```

---

## 📁 Repository Directory Layout

```text
C:\Power BI Projects\project 2\
├── Myntra Dashboard.pbix                    # Master Production Power BI File (2 Pages)
├── README.md                                # Comprehensive Portfolio Documentation
├── Myntra_Executive_Light_Theme.json        # Page 1 Custom Executive Theme JSON
├── Myntra_Theme_Page2.json                  # Page 2 Operations Custom Theme JSON
├── Backgrounds\                             # Exact Canvas Backgrounds used in PBIX
│   ├── Background_Page1_Sales_Overview.png
│   └── Background_Page2_Operations_View.png
├── Page_Guides\                             # Visual Layout Guides (X, Y, W, H only)
│   ├── Page1_Sales_Overview_Guide.png
│   └── Page2_Operations_View_Guide.png
├── Dataset\                                 # Raw Transaction & Catalog CSV Datasets
│   ├── myntra_orders_master.csv
│   ├── myntra_product_catalog.csv
│   └── myntra_web_catalog.csv
└── screenshots\                             # Final Report Screenshots
    ├── dashboard_page1_sales_overview.jpg
    └── dashboard_page2_operations_view.jpg
```

---

## 👨‍💻 Author & Project Credits

* **Author**: **Rudhiyansh Sandanshiv**
* **Program**: Senior Business Intelligence & Data Analytics Specialization
* **Institute**: Red & White Skill Education
* **Tools**: Microsoft Power BI Desktop, Power Query M, DAX, Python 3.11, GitHub
