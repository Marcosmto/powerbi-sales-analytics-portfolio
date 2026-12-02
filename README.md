# Power BI Sales Analytics Portfolio

Interactive **Power BI** dashboard for global sales performance analysis (2017–2019), including revenue, cost, profit margin, product categories, brands, and geographic breakdown.

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=white)
![DAX](https://img.shields.io/badge/DAX-Data%20Analysis-0078D4?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Portfolio%20Ready-brightgreen?style=for-the-badge)

---

## Project Overview

This project transforms raw transactional sales data into an executive-ready Power BI report. The goal is to support business decisions with clear metrics on **what sells**, **where**, **at what margin**, and **how performance evolves over time**.

| Item | Detail |
|------|--------|
| **Period** | June 2017 – August 2019 |
| **Grain** | One row = one sales line (product × customer × date) |
| **Source file** | `data/Vendas.xlsx` |
| **Power BI file** | `ProjetoVendas.pbix` |
| **Tools** | Power BI Desktop, Excel, DAX |

---

## Dataset Structure

| Column | Description |
|--------|-------------|
| Data da Venda | Sale date |
| Produto | Product name |
| Categoria | Product category |
| PrecoUnitario | Unit selling price |
| Custo Unitário | Unit cost |
| Marca | Brand |
| Qtd. Vendida | Quantity sold |
| Nome Cliente | Customer name |
| Localidade | Location (Country – Continent) |

**Main categories:** Games, Board Games, Sound Systems, Bluetooth Headphones, Fans, Camera Accessories, Smart Pens, and others.  
**Brands include:** Contoso, Litware, Hashtag Toys, Northwind Traders, Southridge Video, Wide World Importers.  
**Regions:** North America, South America, Europe, Asia, Africa, Australia.

---

## Business Questions Answered

1. What is total revenue, cost, and profit over the period?
2. Which categories and brands drive the highest revenue and margin?
3. How do sales evolve by year and month?
4. Which countries/continents perform best?
5. What is the average order size and profit per unit?

---

## Key Metrics (DAX Concepts)

Typical measures implemented in a sales model like this:

```dax
Revenue = SUMX(Sales, Sales[PrecoUnitario] * Sales[Qtd. Vendida])

Cost = SUMX(Sales, Sales[Custo Unitário] * Sales[Qtd. Vendida])

Profit = [Revenue] - [Cost]

Profit Margin % = DIVIDE([Profit], [Revenue])

Units Sold = SUM(Sales[Qtd. Vendida])
```

Additional analysis dimensions:

- Time intelligence (Year, Month, YTD)
- Category / Brand ranking
- Geographic hierarchy (Continent → Country)
- Top products and customers

---

## Repository Structure

```
powerbi-sales-analytics-portfolio/
├── README.md                 # This file
├── docs/
│   └── methodology.md        # Modeling approach & best practices
├── data/
│   └── README.md             # How to use the data files
├── screenshots/              # Dashboard screenshots (add your images here)
└── ProjetoVendas.pbix        # Power BI report (upload the file)
```

> **Note:** Binary files (`.pbix` / large `.xlsx`) should be uploaded via the GitHub web UI or Git LFS if needed. See [data/README.md](data/README.md).

---

## How to Open the Project

1. Clone or download this repository.
2. Open `ProjetoVendas.pbix` with **Power BI Desktop**.
3. If the data source path breaks, point it to `data/Vendas.xlsx` (or the sample data you place there).
4. Refresh the model and explore the report pages.

---

## Skills Demonstrated

- Data preparation and cleaning from Excel
- Star-schema oriented modeling mindset
- DAX measures for revenue, cost, profit, and margin
- Interactive visuals (cards, bar/line charts, maps or tables by region)
- Business storytelling for stakeholders and recruiters

---

## Author

**Marcos Monteiro**  
Espírito Santo, Brazil  

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Marcosmto)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/seu-perfil)
[![Email](https://img.shields.io/badge/Email-0078D4?style=for-the-badge&logo=microsoft-outlook&logoColor=white)](mailto:marcos.mto@outlook.com)

---

## Portfolio Context

This repository is part of my **data analytics & business intelligence portfolio**.  
It shows how I turn transactional sales data into actionable insights using Power BI.
