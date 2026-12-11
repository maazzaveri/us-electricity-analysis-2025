# U.S. Residential Electricity: Prices & Usage Across States (2025)

Analysis of 2025 residential electricity sales, prices and household bills across all 50 states and DC, using monthly data from the U.S. Energy Information Administration (EIA).

**Tools:** Python · pandas · NumPy · Matplotlib · Plotly · Jupyter / Google Colab

---

## Research Questions
1. How do electricity sales and prices change month by month?
2. Which states and regions have the highest prices and sales?
3. Do households in high-price states use less electricity?
4. What do households actually pay each month?

## Data
- **Source:** U.S. EIA, *Sales to Ultimate Customers* (Form EIA-861M), 2025 — [eia.gov/electricity/data/eia861m](https://www.eia.gov/electricity/data/eia861m/)
- State-total rows only → **612 rows** (51 areas × 12 months), no missing values or duplicates

## Key Findings
- **Two yearly peaks:** July is highest (summer air conditioning) and January is second (winter heating); April and November are lowest.
- **Northeast is the most expensive region** (24.3¢/kWh); the South is the cheapest (14.9¢/kWh). Hawaii (40.4¢) and California (31.4¢) are the priciest states.
- **Higher prices go with lower usage:** strong negative correlation between price and usage per household (r = −0.75, R² = 0.57).
- **Average U.S. household bill: about $151/month.** Highest in Hawaii and Connecticut; lowest in New Mexico and Utah.
- **28 of 51 areas (50 states + DC) use more electricity in summer, 23 in winter.** Arizona (+116%) and Nevada (+108%) households use more than twice as much in summer; North Dakota uses 42% less.

## Visuals

### Average Electricity Price by State
![Price map](price-map.png)

### Summer vs. Winter Usage by State
![Summer vs winter map](summer-winter-map.png)

### Key Findings Summary
![Key findings](key-findings.png)

## How to Run
1. Download `sales_ult_cust_2025.xlsx` from the EIA link above.
2. Open the notebook in Jupyter or Google Colab.
3. Update `file_path` in the loading cell to point to the downloaded file.
4. Run all cells.

## Team
4-person team project for **IDS 400, University of Illinois Chicago**.

**My contributions:**
- Built the interactive **U.S. state map** (Plotly) showing average 2025 electricity prices by state, colored by Census region
- Created the **regional price analysis**, comparing sales-weighted average prices across the Northeast, West, Midwest and South
- Designed the **summer vs. winter usage map**, showing which states use more electricity in summer or winter (from −42% in North Dakota to +116% in Arizona)
- Built the **summary dashboard** of key findings, combining all four research questions in one figure
