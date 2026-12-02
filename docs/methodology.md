# Methodology

## 1. Data understanding

The source is a flat sales fact table with product attributes, customer, geography, quantity, unit price, and unit cost. Each row represents a sales line item.

## 2. Modeling approach

Recommended model shape for this dataset:

- **Fact table:** Sales (date, product, quantity, unit price, unit cost, customer, location)
- **Dimensions (logical):**
  - Date (calendar)
  - Product (name, category, brand)
  - Geography (country, continent parsed from `Localidade`)
  - Customer

In Power BI this can be implemented as:

1. A single fact table with calculated columns, or
2. A proper star schema after splitting attributes into dimension tables.

## 3. Calculated fields

| Field | Logic |
|-------|--------|
| Line Revenue | Unit Price × Quantity |
| Line Cost | Unit Cost × Quantity |
| Line Profit | Line Revenue − Line Cost |
| Margin % | Profit ÷ Revenue |

## 4. Visual design principles

- KPI cards on top (Revenue, Profit, Margin %, Units)
- Trend by month/year
- Rankings by category and brand
- Geographic performance
- Filters for period, category, brand, and region

## 5. Quality checks

- No negative quantities for sold units
- Unit price ≥ unit cost in most rows (margin sanity check)
- Dates within expected range (2017–2019)
- Consistent country–continent labels in `Localidade`
