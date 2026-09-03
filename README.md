# Air Quality and Asthma in the United States

**An interactive Power BI dashboard integrating EPA PM2.5 monitoring data and CDC PLACES asthma-prevalence estimates to explore environmental-health patterns across U.S. counties and states.**

![Air Quality and Asthma Dashboard](images/dashboard_overview.png)

## Project Overview

This project explores the relationship between **fine particulate matter (PM2.5)** and **adult asthma prevalence** across the United States.

Using Power BI, I combined annual air-quality monitoring data from the **U.S. Environmental Protection Agency (EPA)** with county-level asthma-prevalence estimates from the **CDC PLACES** program. The dashboard allows users to examine the data from multiple perspectives, including:

* PM2.5 trends over time
* County-level PM2.5 and asthma relationships
* Geographic patterns across states
* Distribution of county-level values
* Counties with the highest observed PM2.5 or asthma-prevalence values

The analysis is exploratory and ecological. It is intended to identify broad patterns and associations rather than establish a causal relationship between PM2.5 exposure and asthma.

### Project Files

- [**Download Power BI Dashboard (.pbix)**](dashboard/air_quality_asthma_dashboard.pbix)
- [**Read Final Report (.pdf)**](reports/final_report.pdf)
- [**View Methodology**](docs/methodology.md)
- [**View Data Dictionary**](docs/data_dictionary.md)
- [**View Data Documentation**](data/README.md)

---

## Interactive Dashboard

The dashboard includes dynamic state and county selection, metric switching, geographic filtering, and filter-aware PM2.5 trend comparisons.

![Interactive Power BI Dashboard Demonstration](images/dashboard_demo.gif)

### Interactive Features

* **State slicer** for exploring individual states
* **County slicer** for drilling into counties within the selected geography
* **Asthma / PM2.5 controls** for switching dashboard views
* **Dynamic PM2.5 trend chart** comparing:

  * Selected County
  * Selected State
  * United States
* **Dynamic chart titles** that adapt to active geographic selections
* **Filter-aware DAX measures** that preserve the appropriate county, state, and national contexts
* **Interactive maps**
* **Distribution histograms**
* **Top-10 county rankings**
* **County-level PM2.5 vs. asthma scatterplot**

---

## Key Findings

The dashboard did **not** reveal a simple pattern in which counties with higher PM2.5 concentrations consistently had higher asthma prevalence.

Several broader patterns emerged:

* The county-level scatterplot showed a **weak negative ecological association** between PM2.5 concentration and asthma prevalence in the matched dataset.
* Higher PM2.5 values were more noticeable in portions of the **western United States** and some more industrial regions.
* Higher estimated asthma prevalence appeared in portions of **Appalachia and the Northeast**.
* The geographic patterns of PM2.5 and asthma prevalence did **not closely overlap**.
* The results suggest that asthma prevalence cannot be explained by PM2.5 exposure alone and is likely influenced by a wider set of environmental, demographic, behavioral, and healthcare-related factors.

These results should be interpreted as **exploratory geographic associations**, not evidence that PM2.5 causes—or protects against—asthma.

---

## PM2.5 Trends

![PM2.5 Trend Comparison](images/pm25_trends.png)

Annual EPA data from **2015 through 2024** supports a dynamic comparison between the selected county, selected state, and the United States.

The chart is designed so that each geographic series responds differently to filter context:

* **Selected County** responds to the active county, state, and year.
* **Selected State** responds to the active state and year while ignoring the county filter.
* **United States** responds to year while ignoring county and state filters.

If no single county or state is selected, the corresponding line is omitted rather than replaced with an arbitrary default location.

The chart also includes a **9.0 µg/m³ annual PM2.5 reference line** for context. This line is not intended to represent a formal EPA regulatory attainment calculation, which uses the applicable multi-year design-value methodology.

---

## County-Level PM2.5 and Asthma Relationship

![PM2.5 vs Asthma Prevalence by County](images/county_scatterplot.png)

Each point represents a county for which usable EPA-derived PM2.5 data and CDC PLACES asthma data could be matched.

The scatterplot compares:

* **X-axis:** County-level PM2.5 concentration summary
* **Y-axis:** Estimated adult asthma prevalence
* **Reference lines:** Average PM2.5 and asthma prevalence within the current filter context
* **Trend line:** Overall direction of the county-level association

The scatterplot is an **ecological comparison**. It does not measure individual exposure or individual asthma risk.

---

## Geographic Patterns

![PM2.5 Exposure and Asthma Prevalence Maps](images/geographic_patterns.png)

The state-level maps provide a geographic comparison of the two variables.

The maps highlight an important result of the project: areas with relatively higher PM2.5 concentrations do not necessarily correspond to the areas with the highest estimated asthma prevalence.

This difference reinforces the importance of considering other factors that may influence respiratory health.

---

## Data Sources

| Source                                    | Data Used                                              | Purpose                                                          |
| ----------------------------------------- | ------------------------------------------------------ | ---------------------------------------------------------------- |
| **U.S. EPA AirData / Air Quality System** | Annual PM2.5 concentration-by-monitor data, 2015–2024  | County, state, and national PM2.5 trend and summary calculations |
| **CDC PLACES**                            | County-level current adult asthma-prevalence estimates | County-level respiratory-health comparison                       |

### EPA AirData

Source: [EPA AirData Download Files](https://aqs.epa.gov/aqsweb/airdata/download_files.html)

Annual concentration-by-monitor files from **2015 through 2024** were combined and processed in Power Query.

### CDC PLACES

Source: [CDC PLACES Data Portal](https://www.cdc.gov/places/tools/data-portal.html)

The asthma variable is treated as a **county-level cross-sectional estimate**, not as a continuous 2015–2024 annual time series.

Because the EPA and CDC datasets differ in both methodology and timing, comparisons between the two should be interpreted cautiously.

For additional source and refresh information, see [`data/README.md`](data/README.md).

---

## Data Preparation

Data preparation was completed primarily in **Power Query** within Power BI.

The major workflow included:

1. Importing and appending EPA annual concentration files from 2015–2024.
2. Filtering the EPA records to PM2.5.
3. Standardizing state and county fields.
4. Removing locations outside the intended 50-state analysis.
5. Creating annual county, state, and national PM2.5 views.
6. Creating county-level PM2.5 summary values for the cross-sectional analysis.
7. Reducing CDC PLACES data to the required state, county, and asthma-prevalence fields.
8. Matching PM2.5 and asthma data by state and county.
9. Creating a unique `County_State` geographic identifier.
10. Creating bins, helper tables, DAX measures, and visualization-specific logic.

The time-series model and county-level PM2.5/asthma model were intentionally kept separate because they answer different analytical questions.

A complete description of the workflow is available in [`docs/methodology.md`](docs/methodology.md).

---

## Technical Highlights

### Power Query

Power Query was used for:

* Combining annual source files
* Filtering pollutant records
* Geographic cleaning
* Data type standardization
* County-level aggregation
* State and national aggregation
* Joining EPA-derived and CDC datasets
* Preparing staging and analytical tables

### DAX

Custom DAX measures support the dynamic PM2.5 trend chart.

Key measures include:

* `Selected_County_PM25`
* `Selected_State_PM25`
* `US_PM25`
* `PM25_Line_Value`
* `Line_Chart_Title`

A disconnected `Line_Series` helper table acts as the line-chart legend and allows `PM25_Line_Value` to dispatch the appropriate measure for each series.

Filter-removal logic is used so that:

* County selection does not incorrectly alter the state series.
* County or state selection does not incorrectly alter the U.S. series.
* Missing geographic selections return blank rather than an arbitrary default.

### Power BI Features

The report also uses:

* Slicers
* Bookmarks
* Buttons
* Dynamic titles
* Visual-level filters
* Top-N filtering
* Reference lines
* Histograms
* Filled maps
* Interactive cross-filtering

---

## Data Model

The project contains separate tables for longitudinal PM2.5 analysis and the cross-sectional asthma comparison.

Important tables include:

| Table                   | Purpose                                             |
| ----------------------- | --------------------------------------------------- |
| `PM25_Final`            | Annual county, state, and U.S. PM2.5 trend analysis |
| `PM25_Asthma_By_County` | Matched county-level PM2.5 and asthma analysis      |
| `PM25_Avg_By_County`    | PM2.5 county-summary staging query                  |
| `PLACES_County_Data...` | CDC PLACES asthma staging query                     |
| `PM25_State_National`   | Intermediate state/national PM2.5 summaries         |
| `PM25_US`               | U.S. PM2.5 yearly summary                           |
| `State_Dim`             | State slicer dimension                              |
| `Line_Series`           | Disconnected trend-chart series table               |
| `Select Metric`         | Helper logic for dashboard metric switching         |

See [`docs/data_dictionary.md`](docs/data_dictionary.md) for detailed field and measure definitions.

---

## Important Limitations

Several limitations should be considered when interpreting the dashboard:

* **Ecological analysis:** Geographic associations do not establish individual-level relationships or causation.
* **Different data methodologies:** EPA PM2.5 values come from environmental monitoring systems, while CDC PLACES values are model-based population estimates.
* **Temporal differences:** The PM2.5 dataset supports annual analysis from 2015–2024, while asthma prevalence is treated as a county-level cross-sectional estimate.
* **Monitoring coverage:** EPA monitoring stations are not distributed uniformly across all counties.
* **County aggregation:** County averages may conceal substantial neighborhood-level variation.
* **State aggregation:** State-level maps further simplify local geographic differences.
* **Unmeasured confounding:** Smoking, genetics, housing conditions, occupational exposure, healthcare access, income, climate, and other pollutants may influence asthma prevalence.
* **Matched-county coverage:** Only counties with usable information in both sources are included in the combined PM2.5/asthma analysis.
* **Descriptive averages:** Unless explicitly identified otherwise, geographic averages should not be interpreted as population-weighted estimates.

---

## Repository Structure

```text
air-quality-asthma-dashboard/
│
├── README.md
│
├── dashboard/
│   └── air_quality_asthma_dashboard.pbix
│
├── images/
│   ├── dashboard_overview.png
│   ├── dashboard_demo.gif
│   ├── pm25_trends.png
│   ├── county_scatterplot.png
│   └── geographic_patterns.png
│
├── reports/
│   └── final_report.pdf
│
├── docs/
│   ├── methodology.md
│   └── data_dictionary.md
│
└── data/
    └── README.md
```

Raw EPA and CDC source files are not stored in the repository. The `.pbix` file contains the imported data model needed to view the completed dashboard.

---

## Opening the Dashboard

1. Download [`dashboard/air_quality_asthma_dashboard.pbix`](dashboard/air_quality_asthma_dashboard.pbix).
2. Open the file using **Microsoft Power BI Desktop**.
3. Navigate to the main dashboard page.
4. Use the **state** and **county** slicers to explore geographic patterns.
5. Use the **Asthma %** and **PM2.5** controls to switch between metric-specific views.
6. Explore the dedicated report pages for larger versions of individual visualizations.

The imported model should be available when the PBIX is opened.

Refreshing the dataset on another computer may require downloading the original source files and updating local Power Query file paths. See [`data/README.md`](data/README.md) for details.

---

## Tools and Technologies

* **Power BI Desktop**
* **Power Query**
* **DAX**
* **EPA AirData / Air Quality System**
* **CDC PLACES**
* Data cleaning
* Data modeling
* Data visualization
* Exploratory environmental-health analysis

---

## Documentation

Additional project documentation is available here:

* [Methodology](docs/methodology.md)
* [Data Dictionary](docs/data_dictionary.md)
* [Data Sources and Refresh Notes](data/README.md)
* [Final Project Report](reports/final_report.pdf)

---

## Author

**Peyton Courtney**

Data analytics project exploring the intersection of environmental exposure, public health, data modeling, and interactive visualization.

---

## Disclaimer

This dashboard is intended for **exploratory and educational analysis**. Results should not be interpreted as medical guidance, individual exposure estimates, regulatory determinations, or evidence of a causal relationship between PM2.5 and asthma prevalence.
