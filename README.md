# EV Charging Network Expansion in France

**Territorial Data Analysis | Electric Vehicle Charging Infrastructure | France**

## Project Overview

The growth of electric vehicles is increasing the demand for charging infrastructure across France. However, the availability of charging points varies significantly between territories and does not always reflect the potential demand.

This project supports a company operating in the electric vehicle charging sector in identifying French municipalities with the potential for new charging infrastructure or reinforcement of existing facilities.

The analysis combines public datasets on charging infrastructure, rechargeable vehicle registrations and municipal population.

**Business objective:** identify and prioritize up to 10 municipalities for further investigation and potential expansion of the company's charging network.

## Business Questions

- Where is the demand for electric vehicle charging growing?
- How does existing charging infrastructure compare with the rechargeable vehicle fleet?
- Which municipalities show potential for new infrastructure?
- Which municipalities may benefit from strengthening their existing charging network?
- What are the limitations of the available data when making investment decisions?

## Data Sources

The analysis uses three public data sources:

| Source | Description |
|---|---|
| IRVE | Existing charging infrastructure and charging points |
| VEHICULES | Rechargeable vehicle fleet and its historical evolution |
| INSEE | Municipal population and geographical reference data |

The municipal INSEE code is used as the main key for combining datasets.

The analysis covers 34,900 municipalities and uses historical vehicle data from December 2020 to August 2026.

## Methodology

The project follows several analytical stages:

1. **Data exploration** — examination of source structure, variables, granularity and reference periods.
2. **Data quality assessment** — identification of missing values, unmatched municipal codes and potential counting issues.
3. **Data preparation** — cleaning, transformation and consolidation using Python and Pandas.
4. **Data integration** — joining datasets at municipal level using INSEE codes.
5. **Indicator construction** — calculation of demand, infrastructure coverage and vehicle fleet growth indicators.
6. **Municipality prioritization** — development of a comparative scoring methodology.
7. **Visualization and recommendations** — presentation of findings through an interactive dashboard and a concise analytical report.

## Key Indicators

The analysis includes:

- Number of rechargeable electric vehicles.
- Total vehicle fleet and electric vehicle share.
- Number of registered charging points and stations.
- Electric vehicles per charging point.
- Electric vehicles per 1,000 inhabitants.
- Charging point power: mean and median.
- Absolute growth of the rechargeable vehicle fleet.
- Regional distribution of vehicles and charging infrastructure.

## Prioritization Method

The final selection includes two groups of five municipalities.

**1. Strengthening existing IRVE infrastructure**

Municipalities with registered charging infrastructure, assessed in relation to electric vehicle demand, fleet growth and existing charging capacity.

**2. Potential development of new IRVE infrastructure**

Municipalities with an identified rechargeable vehicle fleet but no charging infrastructure recorded in the IRVE dataset used for this analysis.

The prioritization method combines percentile ranks calculated separately within each group. Three components are equally weighted:

- Electric vehicle fleet size.
- Absolute growth of the electric vehicle fleet.
- An infrastructure or demand indicator appropriate to the group.

The resulting scores are exploratory ranking indicators, not investment probabilities. Scores from the two groups are not directly comparable.

## Final Selection — 10 Priority Municipalities

| Municipality | Region | Electric Vehicles | Registered Charging Points | Priority |
|---|---|---:|---:|---|
| Poissy | Île-de-France | 32,110 | 60 | Strengthen |
| Villers-Cotterêts | Hauts-de-France | 11,318 | 6 | Strengthen |
| Lucciana | Corsica | 8,198 | 22 | Strengthen |
| Clichy | Île-de-France | 9,685 | 35 | Strengthen |
| Noisy-le-Grand | Île-de-France | 16,135 | 78 | Strengthen |
| Saint-Julien-du-Sault | Bourgogne-Franche-Comté | 488 | 0 | Potential development |
| Bussy-Saint-Martin | Île-de-France | 236 | 0 | Potential development |
| Échenevex | Auvergne-Rhône-Alpes | 254 | 0 | Potential development |
| Gragnague | Occitanie | 242 | 0 | Potential development |
| Fontenay-sur-Eure | Centre-Val de Loire | 221 | 0 | Potential development |

*Zero registered charging points means no corresponding IRVE data was recorded in the dataset used. It does not prove that physical charging infrastructure is absent.*

## National Findings

Key results from the municipal consolidation:

- **34,900** municipalities analysed.
- **69.29 million** inhabitants.
- **2,754,478** rechargeable electric vehicles.
- **175,229** registered charging points.
- **53,370** registered IRVE stations.
- **3.82%** electric vehicles in the total vehicle fleet.
- **15.72** electric vehicles per registered charging point.
- **44.68 kW** mean charging point power.
- **22 kW** median charging point power.

Historical data shows an increase from 414,963 rechargeable vehicles in December 2020 to 2,756,518 in August 2026, representing growth of approximately 564.28%.

## Deliverables

The repository contains the main project deliverables:

- `dashboard_irve_corrige.html` — interactive dashboard.
- `Synthese_Brief_14_IRVE.pdf` — executive analytical summary.
- `Brief_14_Notebook_structure_finale.ipynb` — Python analysis and calculations.
- `selection_finale_10.csv` — final selection of 10 priority municipalities.

## Tools and Technologies

- **Python** — data analysis and preparation.
- **Pandas** — data cleaning, transformation and aggregation.
- **SQL** — data querying and analytical operations.
- **Google BigQuery** — data storage and SQL analysis.
- **Looker Studio** — reporting and data visualization.
- **HTML, JavaScript and Chart.js** — interactive dashboard presentation.

## Limitations and Recommendations

The absence of registered IRVE data does not necessarily mean that charging stations are physically absent. It may reflect incomplete data coverage.

A total of 320 municipal codes could not be matched to the INSEE reference dataset. In August 2026, these unmatched records represented 2,040 electric vehicles. They remain included in the national historical total but are excluded from regional allocation when no reliable geographical match is available.

Consequently, the municipal consolidation (2,754,478 vehicles) and the historical national total (2,756,518 vehicles) have different perimeters.

The selected municipalities represent an analytical shortlist, not a final investment decision.

Before implementation, further investigation is required, including:

- Field verification of existing charging infrastructure.
- Local traffic and charging demand.
- Electricity grid capacity.
- Site accessibility and land availability.
- Economic feasibility and investment costs.

## Project Conclusion

This project demonstrates how multiple public datasets can be combined to support territorial decision-making.

By connecting electric vehicle demand, infrastructure availability, population and historical growth, the analysis provides a structured approach to identifying municipalities that deserve further investigation for charging network expansion.
