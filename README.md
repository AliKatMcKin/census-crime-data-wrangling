# Census + Crime Data Wrangling

Combining state-level crime statistics with American Community Survey economic data to test whether states with lower income and higher poverty see higher property crime rates.

**Stack:** Python · pandas · requests · matplotlib
**Scope:** 50 states, 2010 to 2019, 510 rows across 16 variables after joining

---

## Overview

The analytical question is straightforward. The work is in getting two unrelated datasets into a state where the question can be asked at all.

**Research question:** Do states with lower income and higher poverty tend to have higher crime rates?

This project is primarily about data quality. Two sources, collected by different organizations using different methods, had to be assessed, cleaned, and joined before any analysis was possible. Every issue found is documented with how it was detected, why it mattered, and how it was resolved.

## Data Sources

Two datasets gathered by two different methods, as required by the project brief and as is typical in practice.

| Dataset | Source | Method | Contents |
|---|---|---|---|
| US Estimated Crime Rates | Kaggle | Manual CSV download | State-level crime statistics, 1979 to 2019 |
| American Community Survey | US Census Bureau | REST API | Median household income, poverty rate, unemployment rate by state and year |

API variable codes were renamed to readable names at the gathering stage. The Census Bureau returns fields like `DP03_0062E`, which makes every subsequent assessment and cleaning step harder to follow if left as-is.

## Data Quality Issues Found and Resolved

| # | Issue | Type | Resolution |
|---|---|---|---|
| 1 | `unemployment_rate`, `poverty_rate`, and `median_household_income` stored as strings | Quality | Converted income to integer, rates to float. Values looked numeric under `.head()` and only `.dtypes` revealed the problem. |
| 2 | `caveats` column holding collection metadata | Quality | Dropped. Appeared to be entirely null on inspection; `.info()` showed 71 non-null strings, all collection notes rather than observations. |
| 3 | 41 national summary rows mixed into 2,075 state-level rows | Tidiness | Removed. Two observational units in one table violates tidy data principles. Identified by null `state_abbr`. |
| 4 | Separate `rape_revised` and `rape_legacy` columns, 1,908 nulls between them | Tidiness | Merged into `rape_incidents` using `.combine_first()`. |

### On issue 4

The FBI broadened its definition of rape in 2013, which is why the source contains two columns rather than one. Records before the change sit in `rape_legacy` and records after sit in `rape_revised`. `.combine_first()` prioritizes the revised value where both exist, so the merged column reflects the modernized criteria rather than whichever value happened to be present.

This is recorded in the reflection as the decision most worth revisiting. Merging across a definitional change makes the column continuous at the cost of comparability across the 2013 boundary.

## Joining

The datasets were joined with an inner join on `state_name` and `year`, which together form a unique identifier in both.

`state_abbr` was dropped as redundant, and the Census `NAME` field was renamed to `state_name` so the key columns matched. Puerto Rico appears in the ACS data but has no matching crime records, so the inner join drops it. All 50 states are retained.

Raw copies of both datasets were preserved before cleaning so the originals remain available for comparison.

## Findings

![Property crime compared to poverty rate](images/poverty_vs_property_crime.png)

As poverty rate increases, property crime per 100,000 residents increases. The relationship is not linear and there is substantial spread, but the direction is consistent across the range.

![Property crime compared to median household income](images/income_vs_property_crime.png)

As median household income increases, property crime per 100,000 residents decreases. The trend holds across most of the data with a visible cluster of high-crime outliers at higher income levels.

Both relationships are correlational. Neither identifies a causal effect, and neither controls for population density, urbanization, or reporting differences between states.

## Limitations

- The window is limited to 2010 through 2019, so recent trends are not represented.
- Only property crime is compared against economic indicators. Other crime categories may behave differently.
- Unemployment rate was collected but not analyzed.
- Merging the two rape columns across a definitional change is a compromise. Whether combining them was the right call is worth further investigation.
- Crime reporting practices vary by state, which affects comparability independently of actual crime rates.

## Repository Structure

```
├── Data_Wrangling_Project.ipynb        # Full gather, assess, clean, and analysis workflow
├── crime_data_raw.csv                  # Kaggle source, unmodified
├── census_data_raw.csv                 # ACS API response, unmodified
├── crime_data_clean.csv
├── census_data_clean.csv
├── crime_census_combined_clean.csv     # Joined dataset, 510 rows
└── images/                             # Exported charts
```

CSVs sit at the repository root because the notebook reads them from its own directory.

## Setup and Usage

```bash
git clone https://github.com/AliKatMcKin/census-crime-data-wrangling.git
cd census-crime-data-wrangling
pip install pandas requests matplotlib jupyter
jupyter notebook Data_Wrangling_Project.ipynb
```

The cleaned datasets are included, so the notebook can be read without re-running the API calls.

## Attribution

Project structure and requirements were provided as part of the Udacity/WGU Data Wrangling curriculum. Dataset selection, research question, API integration, quality assessment, cleaning decisions, and analysis are my own work.

*Completed for D497 Data Wrangling, BS in Data Analytics, Western Governors University. Author: Alissa McKinney.*
