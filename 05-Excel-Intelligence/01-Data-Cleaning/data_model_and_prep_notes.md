# Dimensional Sales Modeling & Star Schema Prep

Documentation of the relational schema connecting `fct_Sales` with dimension tables (`dim_Customer`, `dim_Date`, and `dim_Product`).

## Data Model Architecture
- **Fact Table (`fct_Sales`):** Transaction-level metrics (Sales Volume, Quantity, Unit Price) linked via Foreign Keys.
- **Dimension Tables:**
  - `dim_Customer`: `CustomerID`, `Name`, `City`, `Region` (North, West, South coverage).
  - `dim_Date`: Standard calendar table (`Date`, `Year`, `Month`, `MonthNo`, `Quarter`, `YearMonth`).
  - `dim_Product`: `ProductID`, `ProductName`, `Category`, `Subcategory`, `Cost`.

## Transformation Logic
- Normalized string casing across customer names and product categories.
- Mapped 1-to-Many ($1:\text{M}$) relationships from dimensions to `fct_Sales` using Power Pivot Data Model.