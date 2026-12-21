# Hog Profit Squeeze Analysis

**Are U.S. hog farmers heading into a profit squeeze?**

I used USDA hog and corn data from 2016 to 2026 to answer this question. I cleaned the data in Excel and built three Tableau dashboards that tell the story in order: where hogs are raised, what happened to supply and prices, and what it means for farm profit.

**Tools:** Microsoft Excel (data cleaning and preparation), Tableau (dashboards)  
**Data:** USDA National Agricultural Statistics Service (NASS) Quick Stats, 2016 to 2026  
**Audience:** pork producers, farm lenders and agricultural planners  
**Project report:** [3-page summary (PDF)](docs/Hog_Profit_Squeeze_Project_Report.pdf)

---

## Why I chose this project

Before my master's degree, I worked as a swine genetic production technician on a hog farm in Indiana. I saw how much a farm's income depends on things it cannot control, like hog prices and feed costs. In late 2026, industry reports warned of a margin squeeze: hog prices were falling while feed costs were rising. I wanted to see what the data says.

Feed is the biggest cost of raising a hog, and corn is the main ingredient. The industry uses the **hog-to-corn price ratio** (hog price ÷ corn price) as a quick check of whether raising hogs pays. A higher ratio means better margins. A lower ratio means the margin is being squeezed.

## Key findings

1. **Supply is steady, but margins are not.** Hog inventory stayed between about 71 and 77 million head, and slaughter between about 117 and 131 million a year. The hog-to-corn ratio moved a lot.
2. **The squeeze is back.** The ratio was lowest in April 2023 (8.5), when corn was expensive, and highest in August 2025 (20.2). By October 2026 it had fallen to **12.9**, below its 10-year average of about 13.9.
3. **Production is highly concentrated.** Iowa holds **33.5%** of U.S. hogs. The top 3 states hold about 56% and the top 10 about 88%.
4. **Corn drives the story.** Hog prices ranged from $47.10 per cwt (2020) to $73.00 (2022), and corn from $3.36 per bushel (2017) to $6.76 (2022). A change in corn price moves the margin even when hog numbers do not change.

## Recommendations

- **Producers:** watch the ratio every month, not just the hog price. When the ratio is high, consider locking in hog prices or feed costs.
- **Farm lenders:** use the ratio as an early warning. If it stays below its 10-year average for several months, review borrowers' cash flow and feed plans.
- **Planners:** plan for concentration risk in Iowa, Minnesota and North Carolina, because a disease outbreak or plant shutdown there affects the whole country.

**Limitation:** the ratio only includes corn. It leaves out soybean meal, labor, energy, vet costs and buildings, so it is an early warning sign, not an exact profit number. Next time I would add those costs and pork export data.

## Storyboard

I planned the story before opening Tableau.

![Storyboard](images/storyboard.png)

## The three dashboards

| Dashboard | Question it answers | Charts |
| --- | --- | --- |
| 1. Where hogs are raised | Is hog production concentrated in a few states? | Map of hogs by state; top 10 states with share of U.S. hogs |
| 2. Steady supply, swinging prices | Has supply stayed steady while prices moved? | Hog inventory and slaughter; hog price and corn price |
| 3. The profit squeeze | Are farmers heading into a profit squeeze? | Monthly hog-to-corn ratio with the 10-year average line |

Calculated fields in Tableau:

| Field | Formula |
| --- | --- |
| Hog-to-Corn Ratio | `SUM([Hog Price]) / SUM([Corn Price])` |
| Share of U.S. Hogs | `SUM([Hog Inventory]) / SUM({FIXED [Year] : SUM([Hog Inventory])})` |
| Iowa Highlight | `IF [State] = "IOWA" THEN "Iowa" ELSE "Other" END` |

I used a FIXED LOD expression for the state share so the U.S. total is calculated before the top-10 filter runs. Otherwise every share would look too big.

## How I prepared the data in Excel

- Downloaded 3 CSV files from USDA Quick Stats: national hog data (inventory, price, slaughter), national corn price, and hog inventory by state.
- Kept the raw data on separate sheets and built clean tables with formulas, so the original is always there to check.
- Removed unneeded columns, converted text numbers to real numbers, and left USDA withheld values "(D)" blank instead of 0.
- Built yearly and monthly tables with `SUMIFS`, `YEAR`, `TEXT`, `UPPER` and `EDATE` to line up hog and corn prices by month (January 2016 to October 2026).
- Found and fixed double counting: before 2024, USDA listed small states individually **and** as "OTHER STATES." I removed the duplicate rows for 2016–2023. State totals now match the national total exactly or within 0.21%.
- Checked results against the source, for example: October 2026 ratio = $57.60 ÷ $4.47 = 12.9.

## Files

| File | What it is |
| --- | --- |
| [`data/raw/`](data/raw) | The 3 original USDA Quick Stats downloads (CSV) |
| [`data/Hog_Profit_Squeeze_Data.xlsx`](data/Hog_Profit_Squeeze_Data.xlsx) | Raw and cleaned data: National_Annual, Monthly and State_Inventory tables |
| [`tableau/Hog_Profit_Squeeze_Dashboards.twbx`](tableau/Hog_Profit_Squeeze_Dashboards.twbx) | Tableau packaged workbook with the 3 dashboards |
| [`docs/Hog_Profit_Squeeze_Project_Report.pdf`](docs/Hog_Profit_Squeeze_Project_Report.pdf) | Project report (3 pages): why and how I chose the project, question, audience, data, analysis, findings and recommendations |
| [`docs/Hog_Profit_Squeeze_Report.pdf`](docs/Hog_Profit_Squeeze_Report.pdf) | Detailed step-by-step report: every data preparation and dashboard step |
| [`docs/Storyboard.pdf`](docs/Storyboard.pdf) | Storyboard |

To view the dashboards, download the `.twbx` file and open it in Tableau Desktop or the free Tableau Reader.

## Skills shown

Finding and downloading public government data · cleaning messy CSV data in Excel · `SUMIFS` summary tables · joining two data sources by year and month · checking results against the source · storyboarding · Tableau calculated fields and LOD expressions · reference lines, filters and navigation buttons · turning analysis into recommendations

## Data source

U.S. Department of Agriculture, National Agricultural Statistics Service. (2026). *Quick Stats* [Data set]. https://quickstats.nass.usda.gov/

---

**Salasaba Simpson** · M.S. Business Analytics, Webster University
[LinkedIn](https://www.linkedin.com/in/salasaba-simpson-jerry) · [Portfolio](https://salasabasimpson.github.io)
