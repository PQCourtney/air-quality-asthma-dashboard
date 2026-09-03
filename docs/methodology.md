# Methodology

## Project Overview

This project uses Power BI to explore the relationship between fine particulate matter (PM2.5) and adult asthma prevalence across U.S. counties and states. The dashboard combines annual air-quality monitoring data from the U.S. Environmental Protection Agency (EPA) with county-level asthma prevalence estimates from the Centers for Disease Control and Prevention (CDC) PLACES program.

The dashboard is intended for exploratory analysis. It compares trends, distributions, geographic patterns, and high-value counties, but it does not attempt to establish a causal relationship between PM2.5 exposure and asthma.

## Research Questions

1. How do PM2.5 levels relate to asthma prevalence across U.S. counties?
2. How do PM2.5 patterns compare across a selected county, its state, and the United States over time?
3. Do PM2.5 and asthma prevalence show similar geographic patterns?
4. Which counties appear at the upper end of the observed PM2.5 and asthma distributions?

## Data Sources

### EPA Air Quality System / AirData

- **Source:** [EPA AirData download files](https://aqs.epa.gov/aqsweb/airdata/download_files.html)
- **Files used:** Annual concentration-by-monitor files for 2015–2024
- **Primary variable:** Annual PM2.5 concentration
- **Unit:** Micrograms per cubic meter (µg/m³)
- **Geographic fields:** State and county identifiers/names
- **Temporal field:** Year

EPA AirData contains measurements collected at outdoor monitoring sites. The dashboard uses these records to create annual PM2.5 views at county, state, and national levels.

### CDC PLACES

- **Source:** [CDC PLACES Data Portal](https://www.cdc.gov/places/tools/data-portal.html)
- **Dataset used:** County-level PLACES release used in the original project
- **Primary variable:** Current asthma prevalence among adults
- **Unit:** Percent of adults
- **Geographic fields:** State and county

CDC PLACES values are model-based small-area estimates. In this project, the asthma field is treated as a county-level cross-sectional estimate rather than as an annual time series.

## Data Preparation

Data preparation was completed in Power Query within Power BI.

### 1. Combine annual EPA files

The annual EPA concentration files for 2015–2024 were imported and appended into a single query. The year field was retained so PM2.5 trends could be analyzed over time.

### 2. Filter to PM2.5

The combined EPA data was filtered to the PM2.5 pollutant and the concentration field used by the dashboard. Unneeded pollutant records and fields were removed.

### 3. Clean geographic fields

State and county names were standardized and trimmed. Rows representing locations outside the intended 50-state U.S. analysis were removed, including:

- Country of Mexico
- Puerto Rico
- Virgin Islands

A combined `County_State` field was created to distinguish counties with the same name in different states.

### 4. Create geographic PM2.5 summaries

PM2.5 values were aggregated into the geographic views needed by the dashboard:

- County by year
- State by year
- United States by year
- County-level summary values used in the cross-sectional PM2.5/asthma comparison

The annual trend model and the county-level comparison model were kept separate because they answer different questions.

### 5. Prepare the asthma data

The CDC PLACES query was reduced to the fields required for the analysis:

- `State Name`
- `County Name`
- `Asthma %`

The asthma value is used as a county-level prevalence estimate. It is not treated as a 2015–2024 yearly series.

### 6. Merge PM2.5 and asthma data

The county-level PM2.5 summary was joined to the PLACES asthma table using state and county. The resulting `PM25_Asthma_By_County` table contains one analytical record per matched county and supports the following visuals:

- PM2.5 versus asthma scatterplot
- County histograms
- State maps
- Top-10 county charts

Counties without a usable match in both sources are not represented in the combined analysis.

### 7. Create bins and helper tables

Binned fields were created for histogram views. Additional helper tables were created for interactivity:

- `State_Dim` supplies the state slicer.
- `Line_Series` supplies the three PM2.5 trend series.
- `Select Metric` supports the asthma/PM2.5 view controls.

## Power BI Measures and Filter Logic

The PM2.5 trend chart compares three series:

- **Selected County** — responds to the selected county, state, and year.
- **Selected State** — responds to the selected state and year but ignores the county filter.
- **United States** — responds to year but ignores state and county filters.

The principal measures are:

- `Selected_County_PM25`
- `Selected_State_PM25`
- `US_PM25`
- `PM25_Line_Value`
- `Line_Chart_Title`

`PM25_Line_Value` uses the disconnected `Line_Series` table to return the appropriate measure for each legend series. The title measure reads the current slicer selections and adapts the chart title. When no single county or state is selected, the corresponding line returns blank rather than displaying an arbitrary default location.

## Dashboard Design

The dashboard uses consistent visual encoding:

- Red represents PM2.5.
- Blue represents asthma prevalence.
- Reference lines provide context for averages and thresholds.
- State and county slicers support geographic exploration.
- Buttons and bookmarks switch between PM2.5 and asthma views.
- Related visuals are grouped to reduce eye travel.

The dashboard includes:

- Dynamic PM2.5 trend chart
- County-level PM2.5 versus asthma scatterplot
- PM2.5 and asthma histograms
- State-level maps
- Top-10 county bar charts

## EPA Reference Line

The PM2.5 trend chart includes a 9.0 µg/m³ reference line corresponding to the current primary annual PM2.5 National Ambient Air Quality Standard. This line is included only as contextual guidance. Formal regulatory attainment is based on the applicable EPA design-value method, including a three-year average, rather than on a single annual dashboard value.

## Limitations

1. **The analysis is ecological and noncausal.** County-level patterns cannot establish that PM2.5 caused asthma prevalence differences.
2. **The sources are not perfectly time-aligned.** EPA monitoring records and CDC PLACES estimates are produced using different methods and time frames.
3. **PLACES values are modeled estimates.** They are not direct counts of every resident with asthma.
4. **Monitor coverage varies.** Counties with more or differently located monitors may be represented differently from counties with sparse monitoring.
5. **Aggregation hides local variation.** County and state averages may conceal neighborhood-level differences and proximity to pollution sources.
6. **The dashboard does not include major confounders.** Asthma prevalence may also be associated with smoking, housing conditions, genetics, occupational exposure, healthcare access, income, climate, and other pollutants.
7. **Summary averages are descriptive.** Unless explicitly documented otherwise, dashboard averages should not be interpreted as population-weighted estimates.
8. **Matched-county analysis reduces coverage.** The PM2.5/asthma comparison includes only counties present and usable in both datasets.

## Reproducibility

The `.pbix` file contains the imported model and can be opened without the original raw files. Refreshing the model may require downloading the source data again and updating local file paths in Power Query.

See [`../data/README.md`](../data/README.md) for source and refresh notes, and [`data_dictionary.md`](data_dictionary.md) for field definitions.
