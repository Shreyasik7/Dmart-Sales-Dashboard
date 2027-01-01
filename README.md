# DMart Sales Analysis: Excel Dashboard

An interactive Excel dashboard that analyzes DMart sales data by category, region, city, payment mode and month.

![Dashboard preview](dashboard-preview.png)

## Project Overview

The workbook takes a sales dataset through three stages:

| Sheet | Purpose |
|---|---|
| **Raw Data** | Imported source dataset |
| **Pivot Tables** | Analysis and summaries |
| **Dashboard** | Interactive visualizations and KPIs |

## Objectives

- Track key sales, profit and order metrics in one view
- Compare sales across categories, regions and payment modes
- Follow the monthly sales trend
- Identify the top 3 cities by profit
- Filter the analysis by region and year

## Dataset

`Dmart_dataset.xlsx` holds **15,345 orders** dated January 2023 to December 2024, with no missing values or duplicate rows in its 12 data columns.

| Column | Description |
|---|---|
| `order_id` | Unique order identifier |
| `region` | East, North, South, West |
| `category` | Clothing, Electronics, Grocery, Home Care, Personal Care |
| `sales` | Order sales value |
| `discount` | Discount rate (0 to 0.5) |
| `quantity` | Units in the order |
| `order_date`, `delivery_date` | Order and delivery dates |
| `customer_type` | Member, New, Regular |
| `payment_mode` | Card, Cash, UPI |
| `profit` | Order profit |
| `city` | One of six cities |

## Tools and Techniques

- Microsoft Excel
- Pivot Tables for summarizing data
- Column, doughnut and line charts
- Slicers for filtering
- KPI cards and navigation buttons for dashboard design

## Key Features

- **Region** and **Year** slicers
- **Dataset** and **Pivot** navigation buttons
- Five KPI cards
- Single-screen layout

## Dashboard Highlights

Figures cover all regions, 2023 and 2024.

**KPIs**

| Total Sales (before discount) | Total Profit | Average Discount | Units Sold | Total Orders |
|---|---|---|---|---|
| 39.26M | 6.87M | 25.04% | 76,831 | 15,345 |

The sales charts show **sales after discount** (29.39M in total), calculated as `sales × (1 − discount)`.

**Observations**

- **Categories:** Sales after discount are closely matched, from Clothing (5.73M) to Electronics (5.98M).
- **Regions:** Shares are balanced: North 26%, South 25%, West 25%, East 24%.
- **Payment modes:** Card (9.83M), Cash (9.80M) and UPI (9.76M) are nearly equal.
- **Monthly trend:** Combined across both years, January is highest (2.60M) and April is lowest (2.32M).
- **Year on year:** Sales after discount rose about 1.4%, from 14.59M (2023) to 14.80M (2024).
- **Top cities by profit:** Chennai, Delhi and Mumbai, each about 1.16M.

## How to Use

1. Download or clone this repository.
2. Open `Dmart_Dashboard.xlsx` in desktop Microsoft Excel.
3. Go to the **Dashboard** sheet.
4. Select a region or year in the slicers. Use the clear-filter icon to reset.
5. Use the **Dataset** and **Pivot** buttons to view the underlying sheets.

## Author

**Shreyasi**

## Disclaimer

This is a portfolio project for learning purposes. It is not affiliated with or endorsed by DMart.
