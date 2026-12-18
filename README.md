# Sales & Revenue Analysis Dashboard

Interactive dashboard to analyze sales and revenue data. Built with HTML, CSS, JavaScript, Chart.js and SheetJS. No server or install needed.

## Features
- Import data from **CSV or Excel (.xlsx/.xls)** (drag and drop or file picker). Database data can be exported to CSV and imported.
- **KPIs**: total revenue, orders, units sold, average order value, profit margin, month-over-month change
- **Charts**: monthly revenue trend, revenue by category, revenue by region
- **Top-performing products** table with revenue share
- **Filters and slicers**: date range, region and category slicers, reset button
- Light and dark theme, works on mobile

## Run
Open `index.html` in a browser. It loads with sample data (`sales_data.csv`, 969 orders).

## Data format
Columns (names are matched flexibly): `Order ID, Date, Region, Category, Product, Quantity, Unit Price, Revenue, Profit`.
Required: Date, Region, Category, Product, and Revenue (or Quantity + Unit Price). Profit is optional.

## Deploy (GitHub Pages)
Push the files, then Settings > Pages > Deploy from branch `main` / root. The dashboard is live at `https://<username>.github.io/<repo>/`.
