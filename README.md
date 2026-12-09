# Income, Human Development, and Carbon Emissions

A reproducible country-year dataset (195 countries, 1990–2023) that integrates CO₂ emissions, the Human Development Index and World Bank development indicators, with a documented curation workflow from acquisition through analysis.

## Contributors

- Ean Kim (GitHub: eankim09)
- Isa Chew (GitHub: isachew)
- Sarah Tzong (GitHub: sarahtzong)
- Abigail Matern (GitHub: aematern)

### Contribution statement

| Member | Contributions |
|---|---|
| Ean Kim | Drafted and revised the [project plan](ProjectPlan.md); wrote the documentation, timeline and plan-change sections of the [status report](StatusReport.md); wrote the analysis step ([`scripts/analyze_data.py`](scripts/analyze_data.py)) and its visualizations; added the analysis step to the workflow; wrote the Summary, Findings, and References sections of this report; initial README structure; data integration subsection; data license and metadata contact/creator updates |
| Isa Chew | Created and coordinated the repository, organized the status report and updated the timeline. Wrote lessons learned, future work and challenges section. Contributed to data cleaning section.
| Sarah Tzong | Data acquisition, SHA-256 verification and checksum manifest, pre- and post-integration quality assessments (including source-to-integrated reconciliation), cleaning, integration and workflow orchestration; LICENSE, data licensing documentation, data dictionary and metadata updates; Reproducing section; reproducibility testing |
| Abigail Matern | License and terms-of-use review, data validation, challenges section of status report, fully drafted the Data profile section and data quality section|

## Summary

Countries that grow richer and more developed have historically emitted more carbon dioxide. Whether that link is fixed, or whether development can continue while emissions fall, is one of the central questions in climate and development policy. Answering it requires data that no single provider publishes in one place: emissions come from climate datasets, human development from the United Nations, and income and economic structure from the World Bank. Each source uses its own file layout, country list and coverage, so the data must be acquired, checked, cleaned and joined before any comparison is possible. This project treats that curation work as the main product.

We ask three research questions:

1. How are per-capita CO₂ emissions related to GDP per capita and the Human Development Index (HDI) across countries from 1990 to 2023?
2. Among countries with very high human development, have per-capita emissions fallen while development continued to rise?
3. Do urbanization, industry share of GDP and renewable energy share help explain why countries at similar income levels have different per-capita emissions?

We integrated three sources: the Our World in Data (OWID) CO₂ and Greenhouse Gas Emissions dataset, the UNDP Human Development Report 2025 composite indices time series, and four World Bank World Development Indicators (GDP per capita, urban population share, industry share of GDP and renewable energy share). All three are linked on the same composite key: the ISO-3 country code and the calendar year.

The workflow follows a connected curation chain. Raw files are stored unchanged and checked with SHA-256 checksums. A pre-integration quality assessment measured accuracy, completeness, timeliness and consistency for each source and found the issues that shaped cleaning: regional aggregates mixed in with countries, 1,217 OWID rows without country codes, wide and long file layouts, and renewable energy data that ends in 2022. The cleaning step reshaped every source to a long country-year format, used UNDP's country list to remove aggregates, coerced types, applied range validation and kept missing values missing rather than estimating them. The integration step joined six cleaned indicator tables into one panel of 6,630 rows (195 countries × 34 years) and refused to run if any table was missing a key or had duplicates. A post-integration assessment confirmed that the join created no duplicates and no new missing values, and measured how many rows are usable for each research question. A descriptive analysis step then produced the results and charts. A single run-all script executes every step in order.

Our main findings are descriptive. Across 187 countries in 2023, CO₂ per capita rises strongly with both GDP per capita (Spearman ρ = 0.85) and HDI (ρ = 0.84), and the median country with very high human development emits about 31 times more per person than the median country with low human development. However, development and emissions are not locked together at the top: 47 of the 73 countries with very high HDI in 2023 raised their HDI while lowering per-capita emissions over the study period, and the median emissions of this group peaked in 2003 and have fallen by more than a third since. Within each income quartile, countries with a higher renewable energy share consistently emit less, while industry share matters most among the richest countries. These results are correlations and do not show cause and effect.

The project delivers a reusable integrated dataset with a data dictionary and machine-readable metadata, along with every script and intermediate output needed to reproduce it.

## Data profile

### Data lifecycle and organization
We organized this project around the DataONE lifecycle: Plan → Collect → Assure → Describe → Preserve → Integrate → Analyze, with one script and one output folder per stage.

1. Plan: We determined the research questions, datasets, roles, and time frames
   - Found in the project plan and status report
2. Collect: We used 6 source files and stored them unchanged
   - Found in [`scripts/acquire_data.py`](scripts/acquire_data.py) → [`data/raw/`](data/raw/)
3. Assure: We verified the integrity of the files, assessed their quality, then cleaned data
   - Found in [`scripts/verify_raw_data.py`](scripts/verify_raw_data.py), [`scripts/assess_data_quality.py`](scripts/assess_data_quality.py), → [`results/pre_integration_quality/`](results/pre_integration_quality/), [`scripts/clean_data.py`](scripts/clean_data.py) → [`data/cleaned/`](data/cleaned/), [`results/cleaning/`](results/cleaning/)
4. Describe: We documented variables, sources, and licensing
   - Found in the [`docs/data_dictionary.md`](docs/data_dictionary.md), schema.org metadata,[`docs/data_licenses.md`](docs/data_licenses.md)
5. Preserve: We kept the raw snapshots, checksums, licenses, and a release tag
   - Found in [`docs/raw_data_sha256.csv`](docs/raw_data_sha256.csv), [`LICENSE`](LICENSE), `final-project` release
6. Integrate: We joined 6 cleaned indicator tables on (iso3, year)
   - Found in [`scripts/integrate_data.py`](scripts/integrate_data.py) → [`data/integrated/`](data/integrated/)
7. Analyze: We produced descriptive results and charts
   - Found in [`scripts/analyze_data.py`](scripts/analyze_data.py) → [`results/analysis/`](results/analysis/)

Storage: The data is stored as flat CSV files rather than in a database. Every source reduces to the same observation unit, a country in a year, so one rectangular table per indicator is enough, and CSV files can be read by any tool, diffed in Git and archived easily. The repository is organized by stage:

Folders: 
- `data/raw/`: the 6 original files, never modified
- `data/cleaned/`: 6 cleaned long-format tables, one per indicator
- `data/integrated/`: the final country-year panel
- `scripts/`: 1 script per workflow step plus the orchestrator
- `results/`: quality, cleaning and analysis outputs, one subfolder per stage
- `docs/`: data dictionary, licensing and source documentation, and the checksum manifest

The raw files are committed directly to the repository.

### Source datasets
We used 3 providers, 6 files in total. All 6 are non-trivial in size (thousands of rows each) and were accessed on November 15 2026. 

### Dataset 1: Our World in Data, CO₂ and Greenhouse Gas Emissions
- File: [`data/raw/owid-co2-data.csv`](data/raw/owid-co2-data.csv).
- Structure: Long format, one row per entity per year with 56,269 rows × 79 columns, 1750–2025, 259 entities.
- Content: emissions, energy and related variables, compiled mainly from the Global Carbon Budget with processing by OWID. We use 1 variable, `co2_per_capita` (tonnes per person). Includes regions without ISO codes (1,217 rows in 1990–2023).
- Relevance: `co2_per_capita` is the outcome variable for all three RQs

### Dataset 2: UNDP Human Development Reports, Composite Indices Time Series
- File: [`data/raw/HDR25_Composite_indices_complete_time_series.csv`](data/raw/HDR25_Composite_indices_complete_time_series.csv).
- Structure: Wide format, 1 row per country or group and 1 column per indicator-year. 206 rows × 1,112 columns (`hdi_1990` … `hdi_2023`). Downloaded manually. Of these rows, 195 are countries
- Content: the Human Development Index (HDI), which is a 0-1 composite of education, health and living standards. We only used the annual HDI columns spanning from 1990-2023.
- Characteristics: File needs to be downloaded manually. We switched from the HDR stats annex, which does not provide values annually. This is the only source that covers HDI year by year.
- Relevance: This supplies us the human development measure for RQ1 and defines the very-high-HDI group (HDI ≥ 0.800) for RQ2. The 195 country codes serve as a standard country list for the entire project.

### Dataset 3: World Bank, World Development Indicators
- Files: [`gdp_per_capita.csv`](data/raw/gdp_per_capita.csv), [`urban_population.csv`](data/raw/urban_population.csv), [`industry_including_construction.csv`](data/raw/industry_including_construction.csv), [`renewable_energy_consumption.csv`](data/raw/renewable_energy_consumption.csv).
All can be found in [`data/raw/`](data/raw/)
- Structure: each file begins with 4 metadata lines, then 266 rows (countries and income group aggregates) and one column a year.
- Content: 4 indicators
  1. GDP/capita, `NY.GDP.PCAP.CD`, current US dollars used for income measure (RQ1, 3)
  2. Urban population, `SP.URB.TOTL.IN.ZS`, % of total population used for an explanatory factor (RQ3)
  3. Industry, including construction and value added, `NV.IND.TOTL.ZS`, % of GDP used as an explanatory factor (RQ3)
  4. Renewable energy consumption, `EG.FEC.RNEW.ZS`, % of total final energy consumption used also for an explanatory factor (RQ3)

Characteristics: the series of renewable energy series ends in 2022, and the industry share has the most gaps (see Data quality below).

### How the dataset relates to our questions:
The first research question relates the emissions (OWID) to the income (World Bank GDP/capita) and human development (UNDP HDI). The second question combines the emissions and HDI to see if very-high-HDI countries have lowered emissions while development continued. The third question asks whether industry share, urbanization, and renewable energy share (World Bank) explain emission differences between countries with similar incomes. No single source alone is able to answer these questions, but all 3 share the ISO-3 country code and calendar year, which makes a genuine join able to occur. 

### Integrated dataset
[`data/integrated/country_year_integrated.csv`](data/integrated/country_year_integrated.csv) contains 6,630 rows (195 countries × 34 years, 1990-2023), and 8 columns: the composite key 'iso3' and 'year', plus 'hdi', 'co2_per_capita', 'gdp_per_capita', 'urban_population_pct', 'industry_share_pct' and 'renewable_energy_pct'. Every country-year has its own row, even where indicators are missing. Missing values are left as blank cells. See the [data dictionary](docs/data_dictionary.md).

### Ethical and legal constraints
Personal data: All data are aggregated by country-level statistics. They have no individual-level records and no personally identifiable information, so no consent or privacy concerns arise.

Licenses and terms of use: We reviewed the terms for the sources before redistributing any file. They are documented in full in [`docs/data_licenses.md`](docs/data_licenses.md)

- Dataset 1: OWID CO2 was licensed by CC BY 4.0. The main obligations were to attribute OWID and the Global Carbon Project. Data from outside providers inside the file are under the original providers' terms.
- Dataset 2: UNDP HDR 2025 time series was licensed by CC BY 3.0 IGO and UNDP terms of use. The main obligations were to attribute UNDP and identify modifications to comply with UNDP's published terms
- Dataset 3: World Bank WDI was licensed by CC BY 4.0 and World Bank dataset terms. The main obligations are to attribute the World Bank, and any additional restriction in an indicator's metadata applies still.

We addressed the constraints as follows:
- Attribution: Every source is cited in References below and attribution is repeated in the license files.
- Redistribution: The raw files are committed to the GitHub unchanged and are not relicensed. They remain under the original terms, confirming the UNDP file could be redistributed was the longest of the license checks.
- Modifications: The cleaned and integrated datasets are derived works. We identify modifications (variable selection, standardizing country-codes, reshaping, filtering, and joining, preserving missing values) and license these derived dataset under CC BY 4.0, attributing to the original providers (see 'LICENSE'). The license does not override the terms of the data or of outside packages.

Interpretation constraints: GDP/capita is in current USD, not adjusted for purchasing power or inflation, so comparisons across years and countries are limited. The analysis is descriptive and observational. 


## Data quality

We assessed quality twice, before and after the integration, covering the four required dimensions: accuracy, completeness, timeliness and consistency.

Scripts: [`assess_data_quality.py`](scripts/assess_data_quality.py) → [`results/pre_integration_quality/`](results/pre_integration_quality/); [`assess_post_integration.py`](scripts/assess_post_integration.py) → [`results/post_integration_quality/`](results/post_integration_quality/). Before the assessments, [`scripts/verify_raw_data.py`](scripts/verify_raw_data.py) confirmed that all six raw files match the SHA-256 checksums in ([`verification_results.csv`](results/integrity/verification_results.csv)).

### Pre-integration assessment
The assessment was run on raw files that are unmodified, restricted to 1990-2023. It ran before the aggregates were removed, so it also describes the non-country rows.

- **Accuracy:** We screened indicators for negative values, HDI above 1, and percentages above 100. We found none of these in any of the 6 sources. These are screening checks but not proof that every value is accurate.
  
- **Completeness:** Missing values range from 0.38% (urban population) to 13.54% (industry share). The other sources fall between: GDP/capita 4.39%, renewable energy 8.96%, OWID CO2 9.00% and HDI 9.85%. Coverage also varies by country as only 141 of 195 countries have HDI in 1990.
  
- **Timeliness:** Files were downloaded on November 15 2026. HDI and OWID run through 2023, but the World Bank renewable energy series ends in 2022. Only 54 countries have a value in that last year. Renewable energy is therefore the limiting indicator for any analysis year.
  
- **Consistency:** No source contains country-year duplicate keys. The sources differ in structure, as OWID is long, UNDP is wide with over 1,000 columns, and the World Bank files have metadata lines. All of these sources mix aggregates with countries: over 1,200 OWID rows have no ISO-3 code, and the World Bank files contain over 250 entities including regional and income groups.
  
- **Integration feasibility:** All of the sources are joinable and complementary. They share the ISO-3 country code and calendar year as a common key, overlap across 1990-2023, and provide a different variable needed for our research questions. The assessment also showed what happened first: aggregates needed to be removed and the layouts had to be reshaped to a common long format. Those findings drove the cleaning steps below.


### Post-integration assessment

- **Accuracy:** We reconciled the indicators in the integrated table against its cleaned source table. All 6 indicators matched completely across all 6,630 country-year records, with no mismatched rows, so the join did not alter the values. One unusually high CO2 per capita observation was flagged, traced back to the original OWID files, found to match source, and retained. See [`source_reconciliation.csv`](results/post_integration_quality/source_reconciliation.csv) and [`quality_flags.csv`](results/post_integration_quality/quality_flags.csv).
  
- **Completeness:** 78.27% (5,189 of 6,630 records) have values for all 6 indicators. Missing values were preserved rather than imputed, so the usable sample differs by research question, which we measured in the [research question coverage output.](results/post_integration_quality/research_question_coverage.csv)
  
- **Timeliness:** The integrated dataset spans from 1990–2023. Renewable energy data ends in 2022, with limited coverage in that year, so RQ3 uses 2021 (see [`temporal_coverage.csv`](results/post_integration_quality/temporal_coverage.csv)).
  
- **Consistency:** The table has 6,630 unique keys for country-year with 195 countries and 34 years, with no duplicates.
  
**Evidence of successful integration:** Taken together, the results show that the claim that integration was reasonably successful is supported.
1. The key structure is exactly what it should be: a complete 195 by 34 grid with no duplicates, so the join neither dropped nor multiplied rows.
2. Reconciliation shows a perfect match for all 6 indicators, so no values changed
3. Integration introduced no additional missing values, so all gaps in the final table were already present in the cleaned sources
4. The singular outlier was traced to the source rather than to the join. [`scripts/integrate_data.py`](scripts/integrate_data.py) also does not run if any cleaned table is missing a key or has duplicates, so these properties are not just observed, but enforced.


## Data cleaning

To begin our data cleaning process, we had to focus on upholding consistency and accuracy when faced with issues during the data quality assessment. Especially since we were working with three datasets from three different sources, we had to account for differences in formatting and identifiers. One notable difference was when comparing the wide formats from the UNDP and World Bank datasets to the long format from OWID. We focused on 1990-2023 to ensure consistent timespans across sources. 

Additionally, we needed to confirm the accuracy of the data, since some sources did not group by country, and instead by region or income groups. To counteract this, we used the UNDP list of countries as a filter to ensure that the datasets had the same countries. Instead of estimating the missing values, we decided to leave them blank to avoid including inaccurate information.

All cleaning is in [`scripts/clean_data.py`](scripts/clean_data.py); audit in [`results/cleaning/cleaning_summary.csv`](results/cleaning/cleaning_summary.csv). Each step and the issue it fixes:

1. **Data format changes** We adjusted the UNDP and World Bank datasets to match the long format in the OWID dataset to promote consistent structures.
2. **Timeline Selection to 1990–2023** → We decided to limit the data between 1990-2023, to make sure that the datasets had data from the same time period
3. **Country list from UNDP** Using the UNDP list, we were able to identify the 195 countries and their country codes to separate the individual countries from other groupings.
4. **OWID and World Bank country codes** Using the country codes, we removed 2,169 OWID rows and 2,414 rows per World Bank file.
5. **World Bank indicator codes** We checked the indicator codes within the World Bank file to check that the correct data was selected for our analysis
6. **Convert values to numbers** Appropriate columns were chosen to be converted to numerics.
7. **Invalid values** We looked for potentially invalid values, such as negative values or any HDI values outside the 0-1 range, or percentages above 100. We did not find any invalid values.
8. **Duplicate checks** We looked for potential duplicates, such as duplicate countries in the same year, and we also did not find any duplicate values.
9. **Missing values** As mentioned previously, we decided to leave missing values instead of estimating a value to prevent inaccuracies.

As a result, we had six cleaned tables of 6,630 rows each, which [`integrate_data.py`](scripts/integrate_data.py) joins only if every key matches.

### Data integration

The six cleaned tables are joined by [`scripts/integrate_data.py`](scripts/integrate_data.py) into [`data/integrated/country_year_integrated.csv`](data/integrated/country_year_integrated.csv). This is a genuine join across sources on a shared composite key, not a concatenation: each source contributes different variables about the same country in the same year.

| Source table | Join key | Contributed column |
|---|---|---|
| [`hdi.csv`](data/cleaned/hdi.csv) (UNDP, reference grid) | `iso3`, `year` | `hdi` |
| [`co2_per_capita.csv`](data/cleaned/co2_per_capita.csv) (OWID) | `iso3`, `year` | `co2_per_capita` |
| [`gdp_per_capita.csv`](data/cleaned/gdp_per_capita.csv) (World Bank) | `iso3`, `year` | `gdp_per_capita` |
| [`urban_population_pct.csv`](data/cleaned/urban_population_pct.csv) (World Bank) | `iso3`, `year` | `urban_population_pct` |
| [`industry_share_pct.csv`](data/cleaned/industry_share_pct.csv) (World Bank) | `iso3`, `year` | `industry_share_pct` |
| [`renewable_energy_pct.csv`](data/cleaned/renewable_energy_pct.csv) (World Bank) | `iso3`, `year` | `renewable_energy_pct` |

The integration works in four steps:

1. **Validate each input.** Every cleaned table must have the expected columns, no missing or duplicate keys, and only years from 1990 to 2023.
2. **Use HDI as the reference grid.** The UNDP table defines the 195 countries × 34 years. Before joining, the script checks that every other table has exactly the same set of keys; any missing or extra key stops the workflow with an error.
3. **Join one-to-one.** Each table is merged onto the grid with a left join on (`iso3`, `year`), using pandas' `validate="one_to_one"` so a duplicated key cannot multiply rows.
4. **Check the result.** The script confirms 6,630 rows, 195 countries, every year from 1990 to 2023 and no duplicate keys, and records missing values before and after the join in [`integration_summary.csv`](results/integration/integration_summary.csv).

The join added no missing values to any indicator, and the post-integration check found that all 6,630 values for each of the six indicators match their cleaned source exactly ([`source_reconciliation.csv`](results/post_integration_quality/source_reconciliation.csv)). Because every source uses ISO-3 codes, no fuzzy matching on country names was needed.

## Findings

All results are produced by [`scripts/analyze_data.py`](scripts/analyze_data.py) and saved in [`results/analysis/`](results/analysis/); the key numbers are collected in [`analysis_summary.md`](results/analysis/analysis_summary.md). The analysis is descriptive: medians, counts and Spearman rank correlations.

### RQ1: Emissions, income and human development

![CO2 per capita vs GDP per capita, colored by HDI](results/analysis/rq1_co2_gdp_hdi.png)

In 2023, across 187 countries with all three variables, CO₂ per capita is strongly related to both GDP per capita (Spearman ρ = 0.854) and HDI (ρ = 0.843) ([`rq1_correlations.csv`](results/analysis/rq1_correlations.csv)). Median emissions rise at each HDI level ([`rq1_co2_by_hdi_group.csv`](results/analysis/rq1_co2_by_hdi_group.csv)):

| HDI group | Countries | Median CO₂ per capita (tonnes) |
|---|---:|---:|
| Low | 23 | 0.18 |
| Medium | 42 | 0.73 |
| High | 49 | 2.89 |
| Very high | 73 | 5.66 |

The chart also shows that the relationship flattens at the top: among the richest countries, emissions range widely, from about 3 to more than 30 tonnes per person, so high income does not determine a single level of emissions.

### RQ2: Very-high-HDI countries

![Median HDI and CO2 per capita for very-high-HDI countries](results/analysis/rq2_very_high_hdi_trend.png)

Of the 73 countries with very high HDI (≥ 0.800) in 2023, 47 (64%) increased their HDI and reduced CO₂ per capita between their first and last year of data ([`rq2_very_high_hdi_countries.csv`](results/analysis/rq2_very_high_hdi_countries.csv)). The median country raised HDI by 0.139 while cutting per-capita emissions by 15.5%. For the 61 countries with data in every year, median HDI rose steadily, while median CO₂ per capita peaked in 2003 at 9.01 tonnes and fell to 5.69 tonnes in 2023 ([`rq2_very_high_hdi_trend.csv`](results/analysis/rq2_very_high_hdi_trend.csv)). Some of the largest declines (Estonia −73%, Romania −56%) partly reflect the collapse of heavy industry after 1990, not only cleaner energy.

### RQ3: Differences at similar income levels

![Correlation of urbanization, industry and renewables with CO2, by income quartile](results/analysis/rq3_factors_by_income.png)

Using 2021 data for 184 countries split into GDP per capita quartiles ([`rq3_factors_by_income.csv`](results/analysis/rq3_factors_by_income.csv)), renewable energy share is the most consistent factor: in every quartile, countries with more renewable energy emit less (ρ from −0.50 to −0.79). In the lowest-income quartile, countries above the median renewable share emit 0.16 tonnes per person against 0.67 for those below. Industry share matters most among the richest countries (ρ = 0.55; 9.18 vs 5.36 tonnes). Urbanization has a weaker, less consistent relationship and is slightly negative in the third quartile.

### Overall

Taken together, the three questions give a consistent picture. Richer, more developed countries emit far more CO₂ per person, so development and emissions are strongly linked across countries (RQ1). But that link is not fixed over time: most very-high-HDI countries have kept improving human development while cutting per-capita emissions since the mid-2000s (RQ2). The energy mix appears to be the clearest difference between similar-income countries with high and low emissions (RQ3). Because these are correlations from observational data, they describe patterns that a causal study could test; they do not show that any single factor reduces emissions.

## Future work

**Lessons learned**

Throughout this project, one of the most important lessons was understanding the importance of data preparation that precedes analysis. While we initially planned to look more at the relationship between carbon emissions, income, and human development, the majority of our responsibilities were more related to combining and then analyzing our datasets. We first focused on finding and acquiring the data, assessing whether it fit our needs, and cleaning it for analysis and integration. Especially when working with different sources, we found that we needed to adapt to and work with different identifiers and overall structures. It helped us look more at the data lifecycle applications and the significance of data curation. 

Additionally, we noted how data quality assessments are integral to the success of the following data cleaning and integration steps. Instead of starting to immediately remove or modify missing/outlier observations, we also used our knowledge of data quality assessments to single out specific problems and find the most appropriate solution to deal with any abnormalities. To get through these challenges, UNDP's country identifiers were a great example of a reference for consistency. Since we decided to keep missing values instead of potentially inaccurately estimating them, we then had to consider these potential differences in data availability. 

Finally, the most impactful lesson would be that of data reproducibility. Since we had separated our acquisition, cleaning, integration, and analysis process scripts, this helped us outline a clearer workflow that others can use to follow, repeat, and monitor potential errors. Since we used SHA-256 checksums and data quality checks, it also helped us improve our data consistency.


**Future improvements**

In considering future improvements, we believe that there are several ways in which our project can be both improved and expanded on. Although we already had some checks implemented, we thought that our data quality assessment would be improved if we compared the GDP and population estimates used across the Our World in Data and World Bank databases for accuracy. Our current processes allowed for missing values and potential inconsistencies to be highlighted, but we believe that comparing the data among these resources would only further strengthen the data quality.

Additionally, we can also improve the way that the project is framed, such as how we measured economic development. While we decided to focus on GDP per capita in current USD, we thought that the analysis and takeaway from the project could be more meaningful if we instead accounted for changes in purchasing power, by using purchasing power parity, or inflation, by using inflation-adjusted GDP. Making these adjustments provides a new perspective and can ideally reveal more meaningful comparisons from different countries and over time.

We also hope to see more insight in terms of consumption-based carbon emissions, especially since this is a topic that is constantly highlighted in today's media and environmental concerns. While our current analysis shows us the total emissions produced, we believe that understanding the patterns and reasons behind those emissions can provide a more thorough understanding of the economic development and environmental impact. By consumption-based, it would show whether it's affected by importing/exporting as well.

Since the renewable energy observations were limited to 2022, our research question also relied on older data, and we think that more recent data or other sources can help further strengthen observations and applications. And while we focused more on description and correlation, this does not establish causation, we think that future expansions can also dig deeper into causal relationships. 

Finally, to improve the project organization and boost reproducibility, we hope to store our combined data in a database while keeping permanent copies of our original datasets on hand. This is so we can not only make our project easier to follow, but also verify and access it in the future.


## Challenges

After reflecting on our project, we would consider one of the main challenges to be related to the start of the project, with the acquisition of relevant datasets and information that can answer our research questions. The original UNDP Human Development Report that we planned on using did not have the HDI observations that we needed for our analysis, and because of this, we instead had to adjust our plans and use the complete UNDP Composite Indices Time Series instead. Since we had to download this manually, it added potential barriers to reproducibility, but we proactively prepared for that by keeping the original data and using SHA-256 checksums to monitor whether the files were unchanged. 

Once we were assessing the data quality and integration, we also faced challenges in terms of discrepancies between the country identifiers and other layout/formatting differences between the different data sources. To mitigate these issues, we decided to standardize the datasets and have a more consistent format by matching observations with different sources and using the UNDP country codes. 

As mentioned previously, missing data and potential outlier observations were not unexpected, but they did create a challenge in how to deal with them in our analysis. There were significant amounts of missing data, with an approximate missing industry share of 13.54%, and time range differences as well. Once again, we decided to keep the missing observations instead of making estimated assumptions and potentially using incorrect information. We also noted an extreme CO2 emissions observation, but we decided to keep the observation instead of immediately removing it, since its unique nature didn't necessarily make it incorrect. 

To support reproducibility, we performed various tests in a new Python environment, and we actually found that SciPy was missing from the declared dependencies. This ended up preventing the completeness of the project and interrupted calculations, therefore affecting the reproducibility. After discovering this issue, we added SciPy to requirements.txt and continued testing. Since the datasets we used could also potentially change, we also had our acquisition workflow use the original datasets and verify sameness with checksums. 

We also had to ensure licensing requirements were met. After finding data from all different sources and organizations, we then had to assess their licensing and redistribution restrictions and availability to make sure we could appropriately use them in our public repository.  

Lastly, we also had a challenge with the project coordination and timing of the project. While our timeline ended up allocating more time than originally expected, which led to adjusted projected dates and responsibilities, we were able to consider how this could be planned better in the future.


## Reproducing

The complete data curation and analysis workflow can be reproduced from a fresh copy of the repository without modifying any scripts or file paths. The workflow was successfully tested in a newly created Python 3.12 environment. Python 3.12 and Git must be installed before beginning.



### Step 1: Clone the Repository

Open Terminal and run the following commands individually. The `git clone` command automatically downloads the repository, so there is no need to manually download or extract a ZIP file from GitHub.

Navigate to the Downloads folder:

```bash
cd ~/Downloads
```

Clone the GitHub repository:

```bash
git clone https://github.com/isachew/seia-is477.git
```

Navigate into the project folder:

```bash
cd seia-is477
```

Check out the final submitted version of the project:

```bash
git checkout final-project
```

Confirm that you are in the correct directory:

```bash
ls
```

The directory should contain `README.md`, `requirements.txt`, `LICENSE`, `scripts/`, `data/`, `docs/` and `results/`.

All remaining commands must be executed from this directory.



### Step 2: Create a virtual environment

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

For Windows, activate the environment using `.venv\Scripts\activate`.

### Step 3: Install software dependencies

Install the packages specified in [requirements.txt](requirements.txt):

```bash
python -m pip install -r requirements.txt
```

The required packages include pandas, NumPy, openpyxl, Matplotlib and SciPy.

### Step 4: Execute the automated workflow

From the repository root, run:

```bash
python scripts/run_all.py
```

The [workflow orchestration script](scripts/run_all.py) executes seven separate scripts in the following order:

| Step | Script | Purpose |
|---|---|---|
| 1 | [acquire_data.py](scripts/acquire_data.py) | Retrieve missing original data snapshots and verify checksums |
| 2 | [verify_raw_data.py](scripts/verify_raw_data.py) | Verify raw data integrity |
| 3 | [assess_data_quality.py](scripts/assess_data_quality.py) | Assess pre-integration data quality |
| 4 | [clean_data.py](scripts/clean_data.py) | Clean and standardize source datasets |
| 5 | [integrate_data.py](scripts/integrate_data.py) | Integrate datasets using country-year keys |
| 6 | [assess_post_integration.py](scripts/assess_post_integration.py) | Assess integrated data quality and reconcile source values |
| 7 | [analyze_data.py](scripts/analyze_data.py) | Generate research findings and visualizations |

Successful execution concludes with:

`All processing steps completed successfully!`

The workflow regenerates the [cleaned datasets](data/cleaned/), [integrated dataset](data/integrated/) and [analysis and quality assessment results](results/).

### Step 5: Verify software dependencies

```bash
python -m pip check
```

The expected output is:

`No broken requirements found.`

### Data Acquisition and Integrity

The original six datasets are preserved in [data/raw/](data/raw/). If an original dataset is missing, the acquisition script automatically retrieves it from a fixed GitHub commit.

All raw datasets are verified against the original SHA-256 checksums stored in the [permanent checksum manifest](docs/raw_data_sha256.csv). The workflow stops if a checksum does not match.

Automated retrieval was tested by temporarily removing the GDP per capita dataset. The acquisition script successfully downloaded the original file and verified its checksum.

Updated OWID and World Bank data can optionally be downloaded using:

```bash
python scripts/acquire_data.py --refresh
```

Updated downloads are stored separately in `data/downloads/` and do not overwrite the original snapshots used for the reported findings.

Internet access is required to install software dependencies, retrieve missing snapshots or download updated source data.

### Reproducibility Validation

The complete workflow was successfully executed in a fresh Python 3.12 environment using the declared software dependencies. The test reproduced an integrated dataset containing 6,630 country-year records across 195 countries and 34 years.

Post-integration validation confirmed zero duplicate country-year keys and a 100% source-to-integrated reconciliation match across all six indicators. The workflow also successfully regenerated the findings and visualizations for all three research questions.


## References

### Data

- Global Carbon Budget (2025) and other sources – with major processing by Our World in Data. *Data on CO₂ and Greenhouse Gas Emissions* [Data set]. Our World in Data. https://github.com/owid/co2-data (accessed November 15, 2026). License: CC BY 4.0.
- United Nations Development Programme. (2025). *Human Development Report 2025: Composite indices complete time series, 1990–2023* [Data set]. https://hdr.undp.org/data-center/documentation-and-downloads (accessed November 15, 2026). License: CC BY 3.0 IGO.
- World Bank. (2026). *GDP per capita (current US$)* (NY.GDP.PCAP.CD) [Data set]. World Development Indicators. https://data.worldbank.org/indicator/NY.GDP.PCAP.CD (accessed November 15, 2026). License: CC BY 4.0.
- World Bank. (2026). *Urban population (% of total population)* (SP.URB.TOTL.IN.ZS) [Data set]. World Development Indicators. https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS (accessed November 15, 2026). License: CC BY 4.0.
- World Bank. (2026). *Industry (including construction), value added (% of GDP)* (NV.IND.TOTL.ZS) [Data set]. World Development Indicators. https://data.worldbank.org/indicator/NV.IND.TOTL.ZS (accessed November 15, 2026). License: CC BY 4.0.
- World Bank. (2026). *Renewable energy consumption (% of total final energy consumption)* (EG.FEC.RNEW.ZS) [Data set]. World Development Indicators. https://data.worldbank.org/indicator/EG.FEC.RNEW.ZS (accessed November 15, 2026). License: CC BY 4.0.

### Software

- Python Software Foundation. *Python* (version 3.12 or newer). https://www.python.org/
- The pandas development team. *pandas-dev/pandas: Pandas*. Zenodo. https://doi.org/10.5281/zenodo.3509134
- McKinney, W. (2010). Data structures for statistical computing in Python. *Proceedings of the 9th Python in Science Conference*, 56–61.
- Harris, C. R., et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362. https://doi.org/10.1038/s41586-020-2649-2
- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering*, 9(3), 90–95. https://doi.org/10.1109/MCSE.2007.55
- Virtanen, P., et al. (2020). SciPy 1.0: Fundamental algorithms for scientific computing in Python. *Nature Methods*, 17, 261–272. https://doi.org/10.1038/s41592-019-0686-2
- openpyxl development team. *openpyxl: A Python library to read/write Excel 2010 xlsx/xlsm files*. https://openpyxl.readthedocs.io/


### Methods

- Michener, W. K., & Jones, M. B. (2012). Ecoinformatics: Supporting ecology as a data-intensive science. *Trends in Ecology & Evolution*, 27(2), 85–93. https://doi.org/10.1016/j.tree.2011.11.016 (DataONE data lifecycle)
- United Nations Development Programme. *Human Development Report technical notes* (HDI group thresholds). https://hdr.undp.org/data-center/documentation-and-downloads
