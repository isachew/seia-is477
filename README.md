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
| Ean Kim | Drafted and revised the [project plan](ProjectPlan.md); wrote the documentation, timeline and plan-change sections of the [status report](StatusReport.md); wrote the analysis step ([`scripts/analyze_data.py`](scripts/analyze_data.py)) and its visualizations; added the analysis step to the workflow; wrote the Summary, Findings, Reproducing and References sections of this report; reproducibility testing. |
| Isa Chew | Created and coordinated the repository; organized the status report and updated the timeline; Future work and Challenges sections; GitHub releases. *(draft, Isa to confirm)* |
| Sarah Tzong | Data acquisition, SHA-256 verification, pre- and post-integration quality assessments, cleaning, integration and workflow orchestration; Data quality and Data cleaning sections. *(draft, Sarah to confirm)* |
| Abigail Matern | License and terms-of-use review, data dictionary and schema.org metadata; Data profile section and LICENSE. *(draft, Abigail to confirm)* |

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

*Draft outline (max 2000 words)*

### Data lifecycle and organization
- Relate the project to the DataONE lifecycle: Plan → Collect → Assure → Describe → Preserve → Integrate → Analyze, with one script and one output folder per stage.
- Storage: tabular CSV files (flat-file model, not a database) because every source reduces to one country-year unit. Folders: `data/raw/` (unchanged), `data/cleaned/`, `data/integrated/`, `scripts/`, `results/`, `docs/`.

### Dataset 1: Our World in Data, CO₂ and Greenhouse Gas Emissions
- File: [`data/raw/owid-co2-data.csv`](data/raw/owid-co2-data.csv). Long format, 56,269 rows × 79 columns, 1750–2025, 259 entities.
- We use `co2_per_capita` (tonnes per person). Includes regions without ISO codes (1,217 rows in 1990–2023). Outcome variable for all three RQs.

### Dataset 2: UNDP Human Development Reports, Composite Indices Time Series
- File: [`data/raw/HDR25_Composite_indices_complete_time_series.csv`](data/raw/HDR25_Composite_indices_complete_time_series.csv). Wide format, 206 rows × 1,112 columns (`hdi_1990` … `hdi_2023`). Downloaded manually.
- Replaced the statistical annex, which lacked annual values. Defines the 195-country list and the very-high-HDI group (HDI ≥ 0.800) for RQ2.

### Dataset 3: World Bank, World Development Indicators
- Files: [`gdp_per_capita.csv`](data/raw/gdp_per_capita.csv), [`urban_population.csv`](data/raw/urban_population.csv), [`industry_including_construction.csv`](data/raw/industry_including_construction.csv), [`renewable_energy_consumption.csv`](data/raw/renewable_energy_consumption.csv). Each: 4 metadata lines, then 266 rows (countries and aggregates) × one column per year.
- Indicators: `NY.GDP.PCAP.CD`, `SP.URB.TOTL.IN.ZS`, `NV.IND.TOTL.ZS`, `EG.FEC.RNEW.ZS`. GDP is the income measure (RQ1, RQ3); the other three explain differences in RQ3.

### Integrated dataset
- [`data/integrated/country_year_integrated.csv`](data/integrated/country_year_integrated.csv): 6,630 rows (195 countries × 34 years), key (`iso3`, `year`), 8 columns. See the [data dictionary](docs/data_dictionary.md).

### Ethical and legal constraints
- Country-level aggregate statistics only; no personal data.
- Licenses: OWID CC BY (underlying Global Carbon Project data credited), UNDP HDR CC BY 3.0 IGO, World Bank CC BY 4.0. All allow redistribution with attribution, so raw files are committed.
- Our code: MIT License ([`LICENSE`](LICENSE)). Integrated dataset: CC BY 4.0. Details in [`docs/data_licenses.md`](docs/data_licenses.md).
- GDP is in current US dollars; no causal claims.

## Data quality

*Draft outline (500–1000 words)*

Scripts: [`assess_data_quality.py`](scripts/assess_data_quality.py) → [`results/pre_integration_quality/`](results/pre_integration_quality/); [`assess_post_integration.py`](scripts/assess_post_integration.py) → [`results/post_integration_quality/`](results/post_integration_quality/). All six raw files pass the SHA-256 check ([`verification_results.csv`](results/integrity/verification_results.csv)).

### Pre-integration
- **Accuracy:** no negative values, no HDI above 1, no percentages above 100.
- **Completeness:** missing values from 0.38% (urban population) to 13.54% (industry share); only 141 of 195 countries have HDI in 1990.
- **Timeliness:** downloaded Nov 15, 2026; renewable energy ends in 2022 (54 countries that year); HDI ends in 2023.
- **Consistency:** no duplicate keys; different layouts (long vs wide); aggregates mixed in (1,217 OWID rows without codes; 266 World Bank entities).
- **Integration feasibility:** all sources share ISO-3 code + year at the country-year level, overlapping 1990–2023.

### Post-integration
- **Accuracy:** one flag, Kuwait 1991 at 364.9 t per person; same value in raw OWID file (likely 1991 oil fires); kept and documented.
- **Completeness:** CO₂ missing fell 9.00% → 1.22%, GDP 4.39% → 1.96% after removing aggregates. Usable rows: RQ1 88.4%, RQ2 89.2%, RQ3 83.7%.
- **Timeliness:** no 2023 renewable data, so RQ3 uses 2021.
- **Consistency:** one row per country-year, 0 duplicates.
- **Evidence integration worked:** all 6,630 keys kept and missing counts identical before and after the join ([`integration_summary.csv`](results/integration/integration_summary.csv)).

## Data cleaning

*Draft outline (max 1000 words)*

All cleaning is in [`scripts/clean_data.py`](scripts/clean_data.py); audit in [`results/cleaning/cleaning_summary.csv`](results/cleaning/cleaning_summary.csv). Each step and the issue it fixes:

1. **Reshape to long format** (UNDP and World Bank year columns; skip World Bank metadata lines) → consistency.
2. **Restrict to 1990–2023** → timeliness.
3. **Country list from UNDP** (codes of exactly three capital letters, 195 countries) → removes aggregates.
4. **Restrict OWID and World Bank to those codes** → removed 2,169 OWID rows and 2,414 rows per World Bank file.
5. **Validate World Bank indicator codes** → accuracy (wrong download stops the script).
6. **Convert values to numbers** → consistency.
7. **Range validation** (negative, HDI outside 0–1, % above 100 set to missing) → accuracy; 0 found.
8. **Duplicate-key check** → consistency; 0 found.
9. **Keep missing values missing** (no interpolation) → completeness; avoids invented values.

Result: six cleaned tables of 6,630 rows each, which [`integrate_data.py`](scripts/integrate_data.py) joins only if every key matches.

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

*Draft outline (500–1000 words)*

**Lessons learned**
- Most of the work happens before analysis: every source had its own layout and country list.
- Let the quality assessment drive cleaning; using UNDP as the country authority simplified everything.
- Scripts that stop on duplicates or missing keys prevent silent errors; checksums make downloads verifiable.
- Keeping missing values missing is honest but means choosing analysis years by coverage.

**Future work**
- Compare GDP and population across OWID and the World Bank as an accuracy check.
- Use inflation- or PPP-adjusted GDP instead of current US dollars.
- Add consumption-based emissions to see whether rich countries moved emissions abroad.
- Extend renewable energy coverage past 2022 with another source.
- Panel regression with country and year fixed effects.
- Archive source snapshots with a DOI (e.g. Zenodo) for long-term reproducibility.
- Validate ISO-3 codes against an official registry; consider SQLite for more indicators.

## Challenges

*Draft outline (500 words)*

- **Complete HDI data:** the HDR statistical annex lacked annual values; switched to the complete time series, which has to be downloaded by hand and is checked with SHA-256.
- **Countries vs aggregates:** all sources mix in regions and income groups (1,217 OWID rows without codes, 266 World Bank entities); solved by using UNDP's 195 country codes.
- **Different layouts:** long OWID file, 1,100+ column UNDP file, World Bank files with metadata lines.
- **Missing and late data:** industry share 13.54% missing; renewable energy ends in 2022; chose not to estimate.
- **Extreme value:** Kuwait 1991 traced back to the raw file and kept.
- **Licensing:** confirming terms took longer than planned, especially redistributing the UNDP file.
- **Reproducibility:** relative paths, committed data, declared dependencies, fresh-clone testing.
- **Schedule:** acquisition through integration ran about a week late; tasks were reassigned in the status report.

## Reproducing

These steps run the complete workflow on a fresh clone. They need Python 3.10 or newer and about 30 MB of disk space. No internet connection is needed: all input data is included in the repository.

1. **Clone the repository and check out the final release.**
   ```bash
   git clone https://github.com/isachew/seia-is477.git
   cd seia-is477
   git checkout final-project
   ```
2. **Create a virtual environment and install the dependencies** listed in [`requirements.txt`](requirements.txt).
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. **Run the whole workflow** from the repository root with [`scripts/run_all.py`](scripts/run_all.py):
   ```bash
   python scripts/run_all.py
   ```
   This runs the following scripts in order. Each one can also be run on its own.

   | Step | Script | Input | Output |
   |---|---|---|---|
   | 1. Verify raw data | [`verify_raw_data.py`](scripts/verify_raw_data.py) | `data/raw/` | [`results/integrity/`](results/integrity/) |
   | 2. Pre-integration quality | [`assess_data_quality.py`](scripts/assess_data_quality.py) | `data/raw/` | [`results/pre_integration_quality/`](results/pre_integration_quality/) |
   | 3. Clean | [`clean_data.py`](scripts/clean_data.py) | `data/raw/` | [`data/cleaned/`](data/cleaned/), [`results/cleaning/`](results/cleaning/) |
   | 4. Integrate | [`integrate_data.py`](scripts/integrate_data.py) | `data/cleaned/` | [`data/integrated/`](data/integrated/), [`results/integration/`](results/integration/) |
   | 5. Post-integration quality | [`assess_post_integration.py`](scripts/assess_post_integration.py) | `data/integrated/` | [`results/post_integration_quality/`](results/post_integration_quality/) |
   | 6. Analyze | [`analyze_data.py`](scripts/analyze_data.py) | `data/integrated/` | [`results/analysis/`](results/analysis/) |

   The run finishes with `All processing steps completed successfully!` and regenerates every file in `data/cleaned/`, `data/integrated/` and `results/`.

4. **(Optional) Re-download the source data.** [`scripts/acquire_data.py`](scripts/acquire_data.py) downloads fresh copies of the OWID file and the four World Bank indicators into `data/downloads/` and prints their SHA-256 checksums. Because the providers update these files in place, new downloads will usually differ from our snapshot, so the workflow uses the committed files in `data/raw/`, which match the checksums in [`observed_sha256.csv`](results/pre_integration_quality/observed_sha256.csv). The UNDP file must be downloaded by hand: go to https://hdr.undp.org/data-center/documentation-and-downloads, download the *Composite indices complete time series* CSV, and save it as `data/raw/HDR25_Composite_indices_complete_time_series.csv`.

## References

### Data

- Global Carbon Budget (2025) and other sources – with major processing by Our World in Data. *Data on CO₂ and Greenhouse Gas Emissions* [Data set]. Our World in Data. https://github.com/owid/co2-data (accessed November 15, 2026). License: CC BY 4.0.
- United Nations Development Programme. (2025). *Human Development Report 2025: Composite indices complete time series, 1990–2023* [Data set]. https://hdr.undp.org/data-center/documentation-and-downloads (accessed November 15, 2026). License: CC BY 3.0 IGO.
- World Bank. (2026). *GDP per capita (current US$)* (NY.GDP.PCAP.CD) [Data set]. World Development Indicators. https://data.worldbank.org/indicator/NY.GDP.PCAP.CD (accessed November 15, 2026). License: CC BY 4.0.
- World Bank. (2026). *Urban population (% of total population)* (SP.URB.TOTL.IN.ZS) [Data set]. World Development Indicators. https://data.worldbank.org/indicator/SP.URB.TOTL.IN.ZS (accessed November 15, 2026). License: CC BY 4.0.
- World Bank. (2026). *Industry (including construction), value added (% of GDP)* (NV.IND.TOTL.ZS) [Data set]. World Development Indicators. https://data.worldbank.org/indicator/NV.IND.TOTL.ZS (accessed November 15, 2026). License: CC BY 4.0.
- World Bank. (2026). *Renewable energy consumption (% of total final energy consumption)* (EG.FEC.RNEW.ZS) [Data set]. World Development Indicators. https://data.worldbank.org/indicator/EG.FEC.RNEW.ZS (accessed November 15, 2026). License: CC BY 4.0.

### Software

- Python Software Foundation. *Python* (version 3.10 or newer). https://www.python.org/
- The pandas development team. *pandas-dev/pandas: Pandas*. Zenodo. https://doi.org/10.5281/zenodo.3509134
- McKinney, W. (2010). Data structures for statistical computing in Python. *Proceedings of the 9th Python in Science Conference*, 56–61.
- Harris, C. R., et al. (2020). Array programming with NumPy. *Nature*, 585, 357–362. https://doi.org/10.1038/s41586-020-2649-2
- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering*, 9(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

### Methods

- Michener, W. K., & Jones, M. B. (2012). Ecoinformatics: Supporting ecology as a data-intensive science. *Trends in Ecology & Evolution*, 27(2), 85–93. https://doi.org/10.1016/j.tree.2011.11.016 (DataONE data lifecycle)
- United Nations Development Programme. *Human Development Report technical notes* (HDI group thresholds). https://hdr.undp.org/data-center/documentation-and-downloads
