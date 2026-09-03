# Data Dictionary

## Scope

This dictionary documents the main analytical tables, fields, helper tables, and measures used by the Power BI dashboard. Raw EPA source files contain many additional monitoring and metadata fields that are not exposed in the final report model.

## Main Analytical Tables

### `PM25_Final`

Annual PM2.5 trend table used for county, state, and United States comparisons.

| Field | Type | Unit | Description |
|---|---|---:|---|
| `Year` | Whole number | Year | Calendar year of the annual PM2.5 observation or aggregate. |
| `State Name` | Text | — | State associated with the observation. May be blank or generalized for national rows, depending on the query structure. |
| `County Name` | Text | — | County associated with county-level records. Not used for state or national records. |
| `County_State` | Text | — | Unique display label created by joining county and state, such as `Guilford, North Carolina`. |
| `Region` | Text | — | Geographic level used to distinguish county, state, and national records. |
| `PM25` | Decimal number | µg/m³ | Annual PM2.5 concentration value used in the trend chart. |
| `PM25 (bins)` | Grouped category | µg/m³ ranges | Power BI bin field used for PM2.5 distribution visuals. |

### `PM25_Asthma_By_County`

County-level merged table used for cross-sectional PM2.5 and asthma comparisons.

| Field | Type | Unit | Description |
|---|---|---:|---|
| `State Name` | Text | — | U.S. state name. |
| `County Name` | Text | — | County name. |
| `County_State` | Text | — | Combined county/state label used to uniquely identify counties. |
| `PM25` | Decimal number | µg/m³ | County-level PM2.5 summary value used for the cross-sectional analysis. |
| `Asthma %` | Decimal number | Percent | CDC PLACES model-based estimate of current asthma prevalence among adults. |
| PM2.5 bin field | Grouped category | µg/m³ ranges | Binned version of PM2.5 used in histogram visuals. Exact display name may vary in the model. |
| Asthma bin field | Grouped category | Percentage-point ranges | Binned version of asthma prevalence used in histogram visuals. Exact display name may vary in the model. |

**Grain:** One record per county that was successfully matched between the EPA-derived county summary and CDC PLACES data.

**Important:** This table is a cross-sectional county comparison. It does not represent annual asthma observations from 2015–2024.

## Source and Staging Queries

### `annual_conc_by_monitor 2015-2024`

Combined EPA annual concentration-by-monitor source query.

| Field group | Description |
|---|---|
| Geographic identifiers | State, county, and monitoring-location fields inherited from EPA AirData. |
| Pollutant fields | Parameter or pollutant identifiers used to isolate PM2.5. |
| Concentration fields | Annual concentration statistic selected for the analysis. |
| Year | Year associated with each annual source file. |

### `PLACES_County_Data...`

Staging query containing the county-level CDC PLACES asthma extract.

| Field | Type | Unit | Description |
|---|---|---:|---|
| `State Name` | Text | — | Standardized state name. |
| `County Name` | Text | — | Standardized county name. |
| `Asthma %` | Decimal number | Percent | County-level asthma prevalence estimate used in the final model. |

This query feeds the merged county table. Its load may be disabled while the query remains available as a transformation dependency.

### `PM25_Avg_By_County`

Staging query containing county-level PM2.5 summary values before the asthma merge.

| Field | Type | Unit | Description |
|---|---|---:|---|
| `State Name` | Text | — | Standardized state name. |
| `County Name` | Text | — | Standardized county name. |
| `PM25` or equivalent summary field | Decimal number | µg/m³ | County-level PM2.5 summary used in the cross-sectional join. |

This query feeds `PM25_Asthma_By_County`. Its load may be disabled while the query remains available as a transformation dependency.

### `PM25_State_National`

Intermediate table used to create state-level and/or national PM2.5 summaries by year.

### `PM25_US`

Intermediate table or summary query containing United States PM2.5 values by year.

## Dimension and Helper Tables

### `State_Dim`

| Field | Type | Description |
|---|---|---|
| `State Name` | Text | Distinct valid state names used in the state slicer. Non-comparable locations are excluded. |

### `Line_Series`

Disconnected helper table used as the line-chart legend and measure dispatcher.

| Field | Type | Allowed values |
|---|---|---|
| `Series` | Text | `Selected County`, `Selected State`, `United States` |

### `Select Metric`

Field parameter or disconnected helper table used by the PM2.5/asthma metric-selection buttons or bookmark logic.

## Measures

### `Selected_County_PM25`

Returns the PM2.5 value for the single county selected in the county slicer. Returns blank when no single county is selected.

### `Selected_State_PM25`

Returns the PM2.5 value for the single selected state. The measure removes county filters so a county selection does not alter the state series. Returns blank when no single state is selected.

### `US_PM25`

Returns the United States PM2.5 value for the current year context. The measure removes state and county filters so geographic slicers do not alter the national series.

### `PM25_Line_Value`

Dispatcher measure used by the trend chart. It reads `Line_Series[Series]` and returns one of the following:

- `Selected_County_PM25`
- `Selected_State_PM25`
- `US_PM25`

### `Line_Chart_Title`

Dynamic text measure that displays the selected county and/or state in the trend-chart title. Missing selections are omitted rather than replaced by a hard-coded default.

### Legacy or development measures

The model may still contain earlier development measures, such as a Guilford-specific PM2.5 measure. These are not required by the current dynamic county/state implementation and may be hidden or removed if they are no longer referenced.

## Visual-Level Calculations and Reference Values

| Item | Unit | Description |
|---|---:|---|
| Average PM2.5 reference line | µg/m³ | Average PM2.5 within the visual's current filter context. |
| Average asthma reference line | Percent | Average asthma prevalence within the visual's current filter context. |
| PM2.5 standard reference line | µg/m³ | Contextual line at 9.0 µg/m³. It is not a regulatory attainment calculation. |
| Top-10 ranking | Rank | Visual-level filter that displays the ten counties with the highest selected measure. |

## Interpretation Notes

- `PM25` values are environmental monitoring summaries, not individual exposure measurements.
- `Asthma %` is a model-based population estimate, not an individual diagnosis field.
- County-level results are ecological and should not be interpreted as individual-level risk.
- State and national averages may be affected by the underlying geographic and monitor coverage.
- The asthma estimate is not used as an annual trend series in this dashboard.
