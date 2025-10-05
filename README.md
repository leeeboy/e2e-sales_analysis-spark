# Sales Data Analysis & Visualization using Spark & Databricks

## 📌 Project Overview

This project focuses on analyzing and visualizing sales data using **PySpark on Databricks**. The objective was to generate actionable insights by identifying key performance indicators (KPIs) related to sales patterns, customer behavior, and product performance.

## 🎯 Goals

* Compute **total amount spent** by:

  * Quarter
  * Customer
  * Food category
  * Country
* Analyze **quantity sold** for each product.
* Provide interactive **visualizations** to present the KPIs clearly.

## 📂 Datasets

* **sales.txt** – Contains transactional sales records.
* **menu.txt** – Contains product menu information (categories, items, etc.).

Both datasets were ingested into **Databricks** and processed with **PySpark** to compute the KPIs.

## ⚙️ Tools & Technologies

* **Databricks** (for big data processing & collaboration)
* **PySpark** (for data transformation & KPI calculations)
* **HTML Visualization** (for presenting results)

## 📊 Visualizations

The visualizations are generated and saved in an HTML file:

* **`sales-analysis.html`** → Open this file in a web browser to view the KPI dashboards and charts.

## 🚀 How to Run

1. Upload `sales.txt` and `menu.txt` into your Databricks workspace.
2. Run the PySpark scripts to process the data and compute KPIs.
