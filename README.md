# 🛒 E-Commerce Analytics — End-to-End Data Engineering & BI Project

## 📌 Project Overview
A complete End-to-End Data Engineering and Business Intelligence solution built on the SuperStore Orders dataset (51,290 rows). The project covers the full data lifecycle from raw Excel source to an interactive Power BI dashboard.

## 🏗️ Architecture
Excel Source → SSIS (ETL) → SQL Server (ODS → STG → DWH) → SSAS Tabular → Power BI

## 🛠️ Technologies Used
- **SSIS** — ETL pipeline (3 packages: ODS, STG, DWH)
- **SQL Server** — Three-layer data architecture
- **SSAS Tabular** — Semantic model with DAX measures
- **Power BI** — Interactive 4-page dashboard (DirectQuery)
- **T-SQL / DAX** — Data transformation and analytics

## 📊 Data Warehouse Design
- Star Schema with 1 Fact table and 7 Dimension tables
- Role-Playing Dimension — DIM_Date used for both Order Date and Ship Date
- Snowflake elements — DIM_product → DIM_category, DIM_market → DIM_location

## 📈 Power BI Dashboard Pages
| Page | Key Visuals |
|------|-------------|
| Home | Data pipeline overview |
| Sales Overview | KPI Cards, Regional analysis, Monthly trend, Discount impact |
| Product Performance | Decomposition Tree, Sub-category trend, Product comparison |
| Customer Insights | Segment distribution, Ship mode analysis, Azure Maps |

## 📐 Key DAX Measures
- Total Sales / Total Profit / Profit Margin
- Sales Per Customer / Profit Per Order
- Sales This Month (TOTALMTD)
- Order Count / Customer Count / Product Count

## 📁 Repository Structure
E_commerce/
├── E_COMMERCE_SSIS/     — SSIS packages (ODS.dtsx, STG.dtsx, DWH.dtsx)
├── Ecommerce_SSAS/      — SSAS Tabular model (Model.bim)
├── e_commerce.pbix      — Power BI dashboard
└── ECommerce_Project_Documentation.docx

## 📊 Dataset
- Source: SuperStore Orders (Excel)
- Records: 51,290 rows × 21 columns
- Period: 2011 – 2014
- Markets: 7 global markets (US, EU, APAC, EMEA, LATAM, Canada, Africa)

---
NTI — Digital Egypt Youth Program — Data Engineering & Analytics Track — 2026
