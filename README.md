# IPL Analytics Dashboard - Power BI Project

This repository contains the dataset processing scripts, structured data model, and detailed specifications for building a professional, executive-level **IPL (Indian Premier League) Analytics Dashboard** in Power BI.

---

## Project Folder Structure

```
IPL-Analytics/
│
├── Data/
│   ├── Fact_Matches.csv
│   ├── Fact_Deliveries.csv
│   ├── Dim_Date.csv
│   ├── Dim_Team.csv
│   ├── Dim_Player.csv
│   └── Dim_Venue.csv
│
├── scripts/
│   ├── process_data.py
│   ├── verify_totals.py
│   └── calculate_insights.py
│
├── PowerBI/
│   └── README_Setup.md
│
└── README.md
```

---

## Data Schema (Star Schema)

The dashboard is built on a clean **Star Schema** to ensure high performance and straightforward DAX calculations.

### Fact Tables
- **`Fact_Matches`**: Core match metrics (Result margins, target runs, super overs).
- **`Fact_Deliveries`**: Detailed ball-by-ball events (runs, wickets, extras, batsman/bowler details).

### Dimension Tables
- **`Dim_Team`**: Unified franchise directory. Rebranded franchises (e.g., Delhi Daredevils ➔ Delhi Capitals; Kings XI Punjab ➔ Punjab Kings) have been consolidated for historic trend consistency.
- **`Dim_Player`**: Player catalog (741 players) consolidated from batting, bowling, fielding, and Player of the Match columns.
- **`Dim_Venue`**: Unique venues (40 stadiums) cleaned of city suffixes and spelling inconsistencies, linked to their corresponding cities.
- **`Dim_Date`**: Full calendar table with year, quarter, month, month name, day of week, and day name attributes.

---

## Key DAX Measures Included
- **`Total Runs`**: Sum of overall runs.
- **`Total Wickets`**: Strict bowler wickets (excluding run outs/retirements).
- **`Win %`**: Wins relative to total matches played.
- **`Batting Strike Rate`**: Runs per 100 legal deliveries faced.
- **`Economy Rate`**: Average runs conceded per over (6 legal balls).
- **`Average First Innings Score`**: Venue-wise average total when batting first.
- **`Orange Cap` / `Purple Cap`**: Dynamic leader titles.

*For full formulas, see the [Power BI Setup Manual](file:///d:/power%20bi%20(IPL)/PowerBI/README_Setup.md).*

---

## Data-Driven Insights

The following insights are automatically highlighted in the dashboard and were extracted via data profiling:

1. **Best Performing Franchise**: 
   - **Gujarat Titans** has the highest overall win percentage at **62.22%** (45 matches). 
   - Among legacy franchises, **Chennai Super Kings** leads with a **57.98%** win rate (138 wins in 238 matches), followed closely by **Mumbai Indians** at **55.17%**.
2. **Most Consistent Team**: **Chennai Super Kings** (consistently qualifying for playoffs and securing 5 championships).
3. **Best Batter (All-Time)**: **Virat Kohli** with **8,014 runs**, leading all run-scorers.
4. **Best Bowler (All-Time)**: **Yuzvendra Chahal** with **205 wickets**.
5. **Highest Scoring Venue**: **Arun Jaitley Stadium (Delhi)** with an average first innings score of **199.06 runs** (followed by **M. Chinnaswamy Stadium, Bengaluru** at **196.21 runs**).
6. **Best Chase**: **Punjab Kings** chased down **262 runs** against Kolkata Knight Riders on **April 26, 2024** (the highest successful run chase in T20 history).
7. **Highest Partnership**: **229 runs** by **Virat Kohli** and **AB de Villiers** for Royal Challengers Bengaluru vs Gujarat Lions in 2016.
8. **Most Successful Toss Decision**: **Fielding First** leads to victory **53.55%** of the time (377 wins out of 704 matches), compared to **45.27%** when choosing to bat first.

---

## Setup Instructions

1. Run the ETL pipeline to generate the structured files:
   ```bash
   python scripts/process_data.py
   ```
2. Verify the processed files:
   ```bash
   python scripts/verify_totals.py
   ```
3. Open Power BI Desktop, import the CSVs from `Data/`, and model relationships as described in the [Power BI Setup Manual](file:///d:/power%20bi%20(IPL)/PowerBI/README_Setup.md).
