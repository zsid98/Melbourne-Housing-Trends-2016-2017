# Melbourne Housing Trends 2016-2017

## Overview
Interactive 5-page Power BI report examining 2016-2017 Melbourne property sales through rolling-median trends, geographic/property-mix mapping, suburb drill-throughs, and Key Influencers drivers. Shows that fluctuations in the market-wide median price track closely with changes in the share of sales coming from below-median suburbs, outer regions, and unit/duplex stock, with July 2017 representing the sharpest example before house share rebounded in August–September.

## Data Source
- **Dataset:** Melbourne Housing Snapshot
- **Source:** Snapshot of Tony Pino's Melbourne Housing Dataset
- **Format:** CSV
- **Period:** 2016-2017
- **Files Used:**
  - melb_data.csv
 - **Source:** https://www.kaggle.com/datasets/dansbecker/melbourne-housing-snapshot

## Objectives
- Transform a flat CSV dataset into a clean star schema with a central fact table (`DimProperties`) and core dimension tables (`DimDate`, `DimLocation`, `DimHousingType`).
- Build reusable DAX measures in a dedicated `_Measures` table for time-intelligence, rolling trends, mix-shift share, and conditional map formatting (such as `3-Month Rolling Median Price`, `YoY Median Sale Price %`, and `Map Price Color Value`).
- Design an interactive 5-page Power BI report covering executive trends, geographic/property-type composition, suburb-level drill-throughs, price/year built distributions, and key price drivers.
- Demonstrate how monthly median price fluctuations are driven primarily by volume-share shifts across lower-priced suburbs, regions, and housing types—most notably during the July 2017 dip and August rebound.

## Data Preparation
The source flat CSV file was transformed into a star schema in Power Query with minimal data cleaning required:
- **Date and Type Standardization:** Parsed text-formatted sale dates (`dd/mm/yyyy`) using the Australian locale (`en-AU`) and standardized numeric, currency, and categorical data types.
- **Data Cleaning:** Removed the `CouncilArea` column due to missing/inconsistent values that fragmented the location hierarchy, and filtered out an erroneous `1196` `YearBuilt` outlier record.
- **Dimensional Modeling:** Normalized the flat dataset into a central fact table (`DimProperties`, grain: one row per property sale with a generated surrogate ID) linked to core dimension tables (`DimDate`, `DimLocation` at the suburb–region level, and `DimHousingType`).

## Data Model
The dataset was modeled using a star schema with `FactProperties` as the central fact table (grain: one row per property sale) and `DimAgent`, `DimDate`, `DimHousingType`, `DimLocation`, and `DimMethod` as dimension tables. Analysis focused primarily on `DimDate`, `DimLocation`, and `DimHousingType`.

<img width="1313" height="790" alt="image" src="https://github.com/user-attachments/assets/28944b97-c251-48da-a0c8-27218e2553dc" />


## Key DAX Measures (`_Measures`)
- **Core and Time Intelligence:** `Median Price`, `2016 Median Price`, `2017 Median Price`, `YoY Median Sale Price %`, `Total Sales Volume`, `Total Dollar Volume`
- **Trend and Mix-Shift Analysis:** `3-Month Rolling Median Price`, `% Sales in Below-Median Regions`, `% Sales in Below-Median Suburbs`
- **Small-Sample Map Threshold (`Map Price Color Value`):** Suppresses price color shading (rendering neutral gray) for suburbs with fewer than 10 recorded sales so low-volume outliers do not skew geographic comparisons.

## 5-Page Report
- **Executive Overview:** Tracks monthly sales and pricing trends across 2016–2017, using bookmarks and a bookmark navigator to toggle between *Median Price vs. 3-Month Rolling Median Price* and *Sales Volume vs. 3-Month Rolling Median Price* to smooth monthly volatility and data gaps. Paired alongside a line chart tracking the share of sales in below-median regions and suburbs, top-level KPI cards (*Total Sales Volume*, *Total Dollar Volume*, *Median Price*), and a housing-type summary table (*Median Price*, *% of Volume*, *Median Year Built*).
- **Geographic and Property Mix Trends:** Features a suburb-level bubble map (*Suburbs by Sales Volume and Median Price*) that aggregates individual sales by suburb to reduce visual noise and grays out low-volume suburbs (<10 sales). Includes a `Region > Suburb` matrix (*2016 Median Price*, *2017 Median Price*, *YoY % Change*, *Volume*, and *% of Volume*) and a 100% stacked column chart highlighting regional housing-type composition.
- **Suburb (Drill-Through):** Displays granular metrics for any suburb selected via drill-through, including suburb and region headers, KPI cards (*Median Distance from CBD* and *Average Rooms*), a suburb-level *Median vs. 3-Month Rolling Median Price* trend chart, a housing-type breakdown table (*Median Price*, *Volume*, *Median Year Built*, *Oldest*, and *Newest*), and sale price and `YearBuilt` histograms.
- **Price and Year Built Distribution:** Presents full-market histograms for *Sale Price* and *Year Built* distributions, each paired with three summary KPI cards (*Min*, *Max*, and *Median*).
- **Price Influencers and Key Takeaways:** Uses the *Key Influencers* visual (analyzing individual property `Price`) alongside an executive takeaways callout card and two 100% stacked composition charts (*Sales Share by Room Count* and *Sales Share by Housing Type*). Demonstrates why high-impact individual attributes (`4+` or `1-room` properties) carry too little volume weight to steer the monthly median on their own, whereas geographic and `House` vs. `Unit/Duplex` mix shifts drive overall price swings.

## Key Insights

- **Geography Is the Primary Price Driver:** Suburb and region location rank #1 for both upward and downward price impact and explain the bulk of monthly market swings.
- **High-Impact Room Counts Have Low Volume Weight:** `4+ room` homes (`25%` of sales) and `1-room` units (`5%` of sales) strongly shift *individual* property prices, but neither holds enough market share to move the overall monthly median on its own (`4+ room` share even rose during the mid-2017 price dip).
- **Geographic Volume Share Drives Monthly Swings:** Across the 2016-2017 timeline, dips in the market-wide median consistently align with spikes in the share of sales from below-median suburbs and regions—peaking in **July 2017 (`$755k`)**, when below-median suburbs (`59.6%`), below-median regions (`64.7%`), and `Unit/Duplex` volume surged together before `House` share climbed to `85%–90%` in August–September (`~$1M`).
- **Regional Inventory Composition Differs Sharply:** While inner metropolitan regions contain a mix of houses, townhouses, and units/duplexes, outer non-metropolitan regions (`Northern Victoria`, `Eastern Victoria`, and `Western Victoria`) consist almost exclusively of houses.

## Tools Used
- Power BI
- Power Query
