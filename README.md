# Energy Consumption & Sustainability

## Business Problem

[2-sentence description of the business problem this analysis solves and why it matters to the organisation.]

## Dataset

- **Source:** [Our World in Data — Energy — https://ourworldindata.org/energy]
- **Size:** [number of rows and columns]
- **Date range:** [YYYY to YYYY]

## Key Insights

- [Finding 1 with a specific number]
- [Finding 2 with a specific number]
- [Finding 3 with a specific number]
- [Finding 4 — optional]
- [Finding 5 — optional]

## Technical Stack

- **Tool:** Power BI Desktop
- **Data Prep:** [Python / SQL / Power Query — delete what doesn't apply]
- **Key DAX:** [List notable measures, e.g. CALCULATE, SAMEPERIODLASTYEAR, RANKX]
- **Features:** [e.g. Row-Level Security, Drillthrough pages, Bookmarks, Decomposition Tree]

## Screenshots

![Overview Dashboard](screenshots/overview.png)

## How to Run

1. Download the dataset from [Our World in Data](https://ourworldindata.org/energy)
2. Run `python python/prep.py` to clean and export to `data/cleaned.csv`
3. Open `report/report.pbix` in Power BI Desktop
4. In Power BI: Home → Transform Data → Data Source Settings → update path to `data/cleaned.csv`
5. Click Refresh
