# Excel PivotTables, Charts & Dashboard Design Guide

Reference notes covering PivotTable structure, chart selection, and interactive reporting workflows (Excel Phases 4-5).

## PivotTable Structure & Summarization
- **Core Zones:** Drag fields into **Rows**, **Columns**, **Values**, and **Filters** based on the reporting question.
- **Value Field Settings:** Switch aggregations (`Sum`, `Count`, `Average`, `Min`, `Max`) and apply clear number/currency formatting.
- **Grouping & Calculated Fields:** Group dates by Month/Quarter/Year or numbers into ranges, and add Calculated Fields (such as margin or variance) where needed.
- **Drill-Down & Layout:** Double-click summary cells to inspect underlying records, and use Tabular or Compact layout with renamed headers for clean presentation.

## Chart Types & Secondary Axis Rules
- **Comparison & Trends:** Use Column/Bar charts for category comparisons, Line charts for trends over time, and Pie/100% Stacked charts only when category counts are small.
- **Combo Charts & Secondary Axis:** Pair two different data types or scales (for example, revenue/volume bars with a rate or percentage line) on a secondary axis so smaller series do not flatten visually.
- **Analytical & Statistical Views:** Use Waterfall charts for step-by-step bridges, Treemaps/Sunburst for hierarchical/part-to-whole shares, and Histograms/Box Plots for distribution and spread.

## Interactive Dashboards & Slicers
- **Slicers & Report Connections:** Add Slicers for one-click visual filtering and link a single Slicer across multiple PivotTables via **Report Connections**.
- **Dynamic Controls:** Pair Data Validation drop-downs with lookup/conditional formulas or Sparklines (`Line`, `Column`, `Win/Loss`) for compact dashboard rows.