
# Data Licensing and Attribution

## Overview

This project, *Income, Human Development, and Carbon Emissions*, integrates publicly available datasets from Our World in Data (OWID), the United Nations Development Programme (UNDP) and the World Bank. Original datasets are preserved in `data/raw/`, and their sources are documented in [data_sources.md](data_sources.md).

## 1. Our World in Data (OWID)

- **Dataset:** CO2 and Greenhouse Gas Emissions
- **Source:** https://github.com/owid/co2-data
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **License URL:** https://creativecommons.org/licenses/by/4.0/
- **Use in project:** Annual CO2 emissions per capita.

OWID-produced data may be reused and redistributed with appropriate attribution. Data obtained from third-party providers remains subject to the original providers' licensing terms. This project acknowledges OWID and the Global Carbon Project as sources of its emissions data.

## 2. United Nations Development Programme (UNDP)

- **Dataset:** Human Development Report 2025, Composite Indices Complete Time Series
- **Source:** https://hdr.undp.org/data-center/documentation-and-downloads
- **License:** Creative Commons Attribution 3.0 IGO (CC BY 3.0 IGO)
- **License URL:** https://creativecommons.org/licenses/by/3.0/igo/
- **Terms of use:** https://hdr.undp.org/copyright-and-terms-use
- **Use in project:** Annual Human Development Index values.

UNDP permits reuse and adaptation with appropriate attribution, identification of modifications and compliance with its published terms. This project uses the 2025 release as a fixed historical snapshot for reproducibility. HDI estimates may be revised in subsequent releases and should not be directly compared across different report editions without considering methodological changes.

## 3. World Bank

- **Dataset:** World Development Indicators
- **Source:** https://data.worldbank.org/
- **License:** Creative Commons Attribution 4.0 International (CC BY 4.0), subject to additional World Bank terms and applicable third-party exceptions.
- **License URL:** https://creativecommons.org/licenses/by/4.0/
- **Terms of use:** https://www.worldbank.org/ext/en/legal/terms-conditions/datasets
- **Use in project:** GDP per capita, urban population percentage, industry share of GDP and renewable energy consumption percentage.

The World Bank is acknowledged as the provider of these indicators. Any additional restrictions identified in the individual indicator metadata remain applicable.

## 4. Integrated Dataset

The integrated dataset combines information from all three providers. The project does not claim ownership of the original source data or replace the applicable source licenses.

Project modifications include variable selection, country-code standardization, data restructuring, filtering and integration using country-year identifiers. Missing observations are preserved rather than replaced with estimated values.

The cleaned and integrated datasets created by this project are licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0), as stated in the project [LICENSE](../LICENSE). The raw source files in `data/raw/` are not relicensed and remain subject to their original source-specific licensing and attribution requirements.

## 5. Ethical Data Handling

The project uses publicly available, country-level aggregate statistics rather than individual-level records. No personally identifiable information is collected or processed.

Original data snapshots are preserved separately from processed datasets. SHA-256 checksums, documented cleaning procedures and reproducible scripts support data integrity and transparency.

The analysis is descriptive and does not establish causal relationships between economic development, human development and carbon emissions.

## 6. Code Licensing

The software license for the original project scripts is documented separately in the repository's LICENSE file. This software license does not override the licensing conditions of third-party datasets or software dependencies.

## 7. Attribution

Users should acknowledge the original data providers, applicable underlying sources and the project contributors when reusing the integrated dataset. Additional source citations are provided in the project README and data source documentation.
