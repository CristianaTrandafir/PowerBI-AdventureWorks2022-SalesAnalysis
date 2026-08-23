# AdventureWorks2022 Sales Performance Analysis  
Power BI Project • Data & Business Analytics

##  Project Overview
This Power BI report analyzes sales performance using the **AdventureWorks2022** SQL database.  
Data was imported directly from SQL Server, cleaned in **Power Query**, modeled using a **star‑schema**, and enriched with custom **DAX measures** to evaluate:

- yearly sales performance  
- top‑performing sales territories  
- best‑selling product categories  
- customer behavior and profitability  
- time‑based trends (MTD, QTD, YTD, MoM)

The goal of the project is to identify:
1. **Which year achieved the highest sales performance**  
2. **Which territory generated the strongest revenue**  
3. **Which product category delivered the best results**  

---

##  Data Sources & Tables Used
The project uses the **Sales schema** from AdventureWorks2022, complemented by key dimension tables to enable a complete business analysis.

### **Fact Table**
- **SalesOrderDetail** – granular sales transactions  
- **SalesOrderHeader** – order-level information  

### **Dimension Tables**
- **Customer** – customer profiles and demographics  
- **Person** – customer names and contact details  
- **Product** – product-level attributes  
- **ProductCategory** – high-level product grouping  
- **ProductSubcategory** – detailed product segmentation  
- **SalesTerritory** – geographic sales regions  

These tables were selected because they provide a complete view of the sales lifecycle:  
**customer → product → order → territory → performance over time**.

---

##  Data Modeling
A clean **star schema** was built:

- **FactSales** (SalesOrderDetail + SalesOrderHeader merged)
- **DimCustomer**
- **DimProduct**
- **DimProductCategory**
- **DimProductSubcategory**
- **DimSalesTerritory**
- **DimDate** (custom DAX calendar table)

Relationships:
- One-to-many between dimensions and fact  
- Date table marked as **Date Table**  
- Hidden unused columns for clarity  

This structure ensures fast performance, accurate aggregations, and intuitive reporting.

---

## DAX Measures Summary
Key measures created:

### **Sales Performance**
- `TotalSales`
- `TotalOrders`
- `TotalQuantity`
- `AverageOrderValue`

### **Profitability**
- `TotalCost`
- `TotalProfit`
- `ProfitMargin%`

### **Customer Insights**
- `CustomerCount`
- `OrderFrequency`
- `AverageUnitPrice`

### **Time Intelligence**
- `SalesMTD`
- `SalesQTD`
- `SalesYTD`
- `SalesMoM%`
- `SalesYoY%`

These measures power all visuals and business conclusions.

---

##  Visuals Included
The report contains multiple pages with interactive visuals:

### **1. Sales Overview**
- Line chart: **SalesYTD trend by year**
- Column chart: **TotalSales by month**
- KPI cards: **TotalSales, TotalOrders, ProfitMargin%**

### **2. Product Performance**
- Bar chart: **Top Product Categories by Sales**
- Bar chart: **Top Subcategories (Mountain Bikes, Road Bikes, Touring Bikes)**
- Scatter plot: **AverageUnitPrice vs Quantity Sold**
- KPI: **Best-performing category**

### **3. Territory Analysis**
- Map visual: **Sales by Territory**
- Bar chart: **Territory performance comparison**
- KPI: **Top-performing region**

### **4. Time Intelligence**
- Line + column chart: **MTD vs YTD**
- Column chart: **QTD performance**
- KPI cards: **MoM% and YoY%**

### **5. Customer Insights**
- Sankey chart (MAQ Software): **Customer → Product flow**
- Segment analysis: **CustomerCount by category**

---

##  Key Business Insights
Based on the measures and visuals:

- **2013** is the strongest sales year, driven by high demand for **Mountain Bikes**.  
- **North America** is the top-performing territory, consistently outperforming Europe and Pacific.  
- **Mountain Bikes** dominate product sales, generating the highest revenue and profit margin.  
- Monthly trends show recurring peaks in **May, June, and September**, supporting seasonal inventory planning.  
- Customer behavior indicates strong repeat purchases in bike categories, especially high-value models.

---

## 🧩 Skills Demonstrated
This project highlights core competencies expected from a **Data Analyst / Business Analyst**:

- SQL data extraction  
- Power Query data cleaning  
- Star-schema data modeling  
- DAX measure creation  
- Time intelligence analysis  
- KPI design and storytelling  
- Interactive dashboards  
- Business insight generation  
- Professional documentation  

