# 04 - IPL 2025 Performance Analytics Dashboard

Comprehensive IPL 2025 sports analytics dashboard evaluating match metrics, venue capabilities, and team performance indicators.

## Architecture & Data Modeling
- **Fact Tables:** `fact_match` (60 matches) and `fact_player` (201 player match records).
- **Dimension Tables:** `dim_team` (8 teams), `dim_player` (33 key players), `dim_venue` (10 venues).
- **Relational Integrity:** Mapped foreign keys (`Match_ID`, `Player_ID`, `Venue_ID`, `Team_ID`) in Excel Data Model.

## Dashboard Highlights
- **Dynamic Slicers:** Interactive filtering by Team, Match Venue, and Player Roles.
- **KPI Metrics:** Win/loss rates, venue capacity utilization, and cumulative runs per overs completed.

## Visual Preview

### Team Performance Dashboard
![IPL 2025 Team Performance Dashboard](../assets/ipl_2025_team_dashboard.png)

### Player Performance Dashboard
![IPL 2025 Player Performance Dashboard](../assets/ipl_2025_player_dashboard.png)