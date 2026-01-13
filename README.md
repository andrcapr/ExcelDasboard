# 📊 Automated Sales Data Dashboard

This project demonstrates a fully automated ETL (Extract, Transform, Load) pipeline using Excel and Power Query. It consolidates multiple data sources and calculates key business metrics automatically.

## ✨ Features

*   **Multi-File Integration:** Unifies data from `Orders`, `Countries`, and `Products`.
*   **Automated Cleaning:** Power Query handles Trimming, Duplicate Removal, and Blank Row filtering.
*   **Calculated Metrics:** Automatically generates:
    *   `Revenue`
    *   `Cost`
    *   `Profit`
    *   `Time of Shipping` (Lead Time)

## 📁 Repository Structure

*   `Orders dashboard.xlsm` - **Main Dashboard** (Open this first)
*   `Orders/` - Contains primary source: `Orders 2010-2017.csv`
*   `categorical data/` - Contains `countries.csv` and `products.csv`
*   `Orders 2017-2025.csv` - **Test File** (Use this to test automation)


## 🧪 Testing the Refresh Automation
1.  Open the dashboard and note the total sales/rows.
2.  Move `Orders 2017-2025.csv` into the `Orders/` folder.
3.  In the dashboard, click **Data > Refresh All**.
4.  The dashboard will automatically append the new 2017-2025 data, perform all cleaning steps, and update the visuals.

## ⚠️ Troubleshooting Refresh
If the dashboard only updates on the **second refresh**, ensure **Background Refresh** is disabled:
*   Right-click each query in the 'Queries & Connections' pane.
*   Select **Properties** and uncheck **Enable background refresh**. 
This forces Excel to wait for the data to fully load before updating the dashboard visuals.
---
*Developed by Andrei Caprioara*
