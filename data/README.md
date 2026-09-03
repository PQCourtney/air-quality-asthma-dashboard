# Data

Raw data files are not stored in this repository. The Power BI `.pbix` file contains the imported model needed to view the finished dashboard, while this directory documents the public sources used to build it.

## Sources

### EPA AirData

- **Portal:** [EPA AirData download files](https://aqs.epa.gov/aqsweb/airdata/download_files.html)
- **Files used:** `annual_conc_by_monitor_YYYY.zip`
- **Years:** 2015 through 2024
- **Purpose:** Annual PM2.5 monitoring data used for county, state, and national trend calculations

Expected source files for a complete rebuild:

```text
annual_conc_by_monitor_2015.zip
annual_conc_by_monitor_2016.zip
annual_conc_by_monitor_2017.zip
annual_conc_by_monitor_2018.zip
annual_conc_by_monitor_2019.zip
annual_conc_by_monitor_2020.zip
annual_conc_by_monitor_2021.zip
annual_conc_by_monitor_2022.zip
annual_conc_by_monitor_2023.zip
annual_conc_by_monitor_2024.zip
```

### CDC PLACES

- **Portal:** [CDC PLACES Data Portal](https://www.cdc.gov/places/tools/data-portal.html)
- **Geographic level:** County
- **Measure used:** Current asthma prevalence among adults
- **Purpose:** County-level respiratory-health outcome used in the PM2.5/asthma comparison

Use the same PLACES release and measure definition documented in the project report when reproducing the analysis. PLACES releases can change source-year definitions and field names.

## Processing Summary

1. Append the annual EPA concentration files.
2. Filter the EPA data to PM2.5.
3. Standardize state and county fields.
4. Aggregate PM2.5 into county, state, and national views.
5. Reduce the PLACES data to state, county, and asthma prevalence.
6. Join the county PM2.5 summary to the asthma table by state and county.
7. Exclude non-comparable location rows used outside the intended 50-state analysis.
8. Create `County_State` labels and histogram bins.

Detailed steps are described in [`../docs/methodology.md`](../docs/methodology.md).

## Important Data Notes

- The annual PM2.5 source supports the 2015–2024 trend chart.
- The asthma value is treated as a county-level snapshot, not as an annual 2015–2024 series.
- The two sources are not perfectly aligned in timing or measurement method.
- Only counties that can be matched across both sources appear in the combined county analysis.
- The analysis is exploratory and ecological; it does not establish causation.

## Refreshing the PBIX

The repository's `.pbix` file should open with the imported data already available. A refresh may fail on another computer because Power Query source steps can retain local file paths.

To refresh:

1. Download the source files listed above.
2. Open the PBIX in Power BI Desktop.
3. Select **Transform data**.
4. Update the source-folder or file paths in Power Query.
5. Confirm the PLACES column names and measure definition match the original extract.
6. Select **Close & Apply** and test all slicers, bookmarks, and measures.

## Repository Policy

Do not commit large raw ZIP or CSV files unless there is a clear reproducibility need and their size is appropriate for GitHub. Keep this directory documentation-only by default.
