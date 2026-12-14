# Colorado Household Ownership, Income, and Age (2010–2024)

A data science project that looks at how home prices, age, population and income relate to home ownership across Colorado's 64 counties. It combines U.S. Census renter and owner data with Zillow home values and Colorado state demographic data, then compares three 5-year windows: **2010–2014**, **2015–2019** and **2020–2024**.

## Research Questions

1. **How do home prices relate to owning vs. renting?**


   *Hypothesis:* as home prices rose, more people would rent instead of owning.
3. **How does home ownership relate to age?**

   
   *Hypothesis:* counties with an older average age would have higher ownership rates.

## Key Findings

- **Home values more than doubled** in Colorado between 2010 and 2024. Prices bottomed out around 2012 after the financial crisis and climbed steadily after that, with a small dip after COVID.
- **Ownership did not fall as prices rose.** The median county ownership rate went up about 2 points over 15 years, and the number of owner households grew faster than renter households in the most recent period. This went against the first hypothesis.
- **County-level price growth didn't predict ownership change.** Counties where values rose the most (resort counties like Pitkin and San Miguel) did not gain more owners. Pitkin actually lost some.
- **Older counties own more.** There is a clear positive relationship between a county's average age and its ownership rate, and that relationship held almost unchanged across all three periods. This supports the second hypothesis.
- **Change in age and population growth were not strong predictors.** Counties that aged faster or grew faster did not see bigger shifts in ownership; the overall age of a county mattered more than how much it changed.
- **Geography:** ownership gains were concentrated in population centers, while many rural counties lost ownership. The eastern plains had the smallest home value increases and the lowest incomes. The Denver suburbs (Douglas, Elbert) had the highest incomes.

## Data Sources

| Dataset | Source | Used for |
|---|---|---|
| ACS 5-Year Estimates (table B25003) | [U.S. Census Bureau API](https://www.census.gov/data/developers/data-sets/acs-5year.html) | Total, owner-occupied and renter-occupied households by county |
| Zillow Home Value Index (ZHVI), county level | [Zillow Research](https://www.zillow.com/research/data/) | Monthly typical home values |
| Median household income by county (2020–2024) | [NIH HDPulse](https://hdpulse.nimhd.nih.gov/data-portal/social/table?demo=00011&demo_options=income_3&race=00&race_options=race_9_old_DNA_APM&sex=0&sex_options=sexboth_1&socialtopic=030&socialtopic_options=social_6&statefips=08&statefips_options=area_states) | County income map |
| Population forecast by county | [Colorado State Demography Office](https://demography.dola.colorado.gov/assets/html/county.html) | Average population per 5-year window |
| Mean age by county | [Colorado State Demography Office](https://demography.dola.colorado.gov/assets/html/county.html) | Average age per 5-year window |

The Census 5-year dataset was used instead of the 1-year version because the 1-year data only covers counties with more than 65,000 people. This also limits the analysis to 2010 onward.

## Methodology

1. **Gather:** pull ACS data for Colorado (state FIPS `08`) for all counties for the three 5-year windows via the Census API, and load the four CSV files.
2. **Clean:** standardize county FIPS codes to a 3-digit format (plus a `8###` `county_id` for mapping), drop statewide summary rows, and convert numeric strings to numbers.
3. **Aggregate:** average the yearly or monthly Zillow, age and population data into the same three 5-year windows as the Census data, then reshape them to long format.
4. **Merge:** join everything onto the Census data by county and window, giving one 192-row table (64 counties × 3 windows).
5. **Compare:** build a 15-year change table (2020–2024 minus 2010–2014) for ownership rate, home value, age and population.
6. **Visualize:** line charts, histograms and regression plots (Matplotlib and Seaborn), plus interactive county choropleth maps (Altair) for change in ownership, home value, age, and 2020–2024 income.

## Repository Contents

```
├── housing_data_project_final.ipynb                               # main notebook
├── HDPulse_data_export.csv                                        # income data (NIH)
├── forecast1yrcounty.csv                                          # population forecast (CO Demography Office)
├── meanage.csv                                                    # mean age (CO Demography Office)
└── County_zhvi_uc_sfrcondo_tier_0.33_0.67_sm_sa_month.csv         # Zillow home values
```

## Running the Notebook

### Requirements

- Python 3.9+
- Jupyter Notebook or JupyterLab

```bash
pip install pandas numpy matplotlib seaborn altair vega_datasets requests
```

### Setup

1. Get a free Census API key at <https://api.census.gov/data/key_signup.html>.
2. In the imports cell, set your key (don't commit it to GitHub):
   ```python
   census_key = "YOUR_KEY_HERE"
   ```
   or load it from an environment variable:
   ```python
   import os
   census_key = os.environ["CENSUS_API_KEY"]
   ```
3. Put the four CSV files in the same folder as the notebook. A few of them were lightly edited after download (the HDPulse export was trimmed to county rows only, and the header rows in the state files are skipped with `header=`), so fresh downloads may need the same cleanup.
4. Run all cells in order.

> **Note:** The Altair maps are interactive and won't render in GitHub's notebook preview. Open the notebook in Jupyter (or [nbviewer](https://nbviewer.org/)) to see them.

## Limitations

- The analysis uses 5-year averages, so there are only three data points per county, which shows broad trends rather than year-to-year changes.
- The Census ACS 5-year data used here starts in 2010, so earlier years aren't included.
- Zillow didn't have enough sales data for 7 small counties, so they show up as gaps in home value results.
- Income data is only available for 2020–2024.
- Small counties (e.g., Mineral, Gilpin, Lake) can show large percentage swings from small changes in household counts.

## Future Work

One open question is whether ownership stayed high because many buyers locked in low-rate mortgages before COVID. Answering that would take mortgage and interest-rate data, plus a longer time range from other sources.

## Author

Simon Spillane, University of Colorado
