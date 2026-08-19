# Urban Mobility & Economic Productivity Analysis

## Project Overview

Urban congestion can affect travel efficiency, productivity, and quality of life. This project analyzes the relationship between **urban mobility and economic performance** using 2024 traffic and economic indicators for major cities.

The analysis combines traffic data from the **TomTom Traffic Index** with urban economic indicators from **OECD Cities** to identify cities where transportation infrastructure investment may have the greatest potential impact.

## Business Questions

This analysis focuses on three key questions:

- Which cities combine high traffic congestion with relatively low economic productivity?
- Which cities show stronger combined mobility and economic performance?
- What patterns emerge between congestion, travel times, and GDP per capita?

## Data Sources

Two datasets were integrated:

**TomTom Traffic Index**
- Traffic congestion
- Traffic index
- Traffic jam length
- Number of traffic jams
- Travel time per 10 km
- Congestion delay

**OECD Cities**
- GDP per capita
- Unemployment rate
- PM2.5 air pollution
- Population

The analysis was filtered to **2024** and consolidated to city-year level before combining both sources.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- Data Cleaning
- Data Aggregation
- Data Visualization
- Exploratory Data Analysis (EDA)

## Data Preparation

The workflow included:

1. Loading and exploring both datasets.
2. Standardizing column names using `snake_case`.
3. Converting date fields to `datetime`.
4. Cleaning numeric fields and correcting decimal and percentage formats.
5. Filtering traffic and economic data to 2024.
6. Aggregating multiple traffic observations into annual city-level averages.
7. Standardizing geographic identifiers.
8. Combining traffic and economic information using an **INNER JOIN**.
9. Exporting a clean analytical dataset for further analysis.

## Key Insights

### 1. Traffic Congestion Varies Significantly Across Cities

The city-level analysis reveals substantial differences in average congestion levels. Some metropolitan areas experience considerably greater traffic delays than others, highlighting potential opportunities for targeted transportation investment.

![Congestion Ranking](images/congestion_ranking_2024.png)

### 2. Economic Productivity Also Differs Across the Sample

GDP per capita varies across the analyzed cities, allowing mobility conditions to be evaluated alongside economic productivity rather than in isolation.

![GDP per Capita Distribution](images/gdp_per_capita_distribution_2024.png)

### 3. High Congestion Does Not Automatically Mean Higher Productivity

Comparing congestion with GDP per capita shows that the relationship is not uniform across cities. Some cities experience substantial congestion without correspondingly high economic productivity.

This suggests that traffic congestion alone should not be used as an investment criterion. Mobility indicators should be evaluated together with economic and demographic conditions.

![Congestion vs GDP per Capita](images/congestion_vs_gdp_2024.png)

## Business Interpretation

Cities combining **high congestion and comparatively lower economic productivity** may represent important candidates for further transportation infrastructure assessment.

For a development institution, these cities warrant deeper evaluation because persistent mobility inefficiencies can increase travel costs, reduce accessibility, and potentially constrain economic activity.

However, the observed relationships are exploratory and should not be interpreted as causal. Additional variables such as infrastructure quality, public transportation coverage, commuting patterns, investment levels, and geographic characteristics would be required before making final investment decisions.

## Recommendations

- Prioritize deeper analysis of cities displaying both elevated congestion and weaker economic indicators.
- Evaluate transportation investment opportunities using multiple mobility metrics rather than congestion alone.
- Incorporate unemployment, population, environmental indicators, and public transportation coverage into future analyses.
- Conduct longitudinal analysis across multiple years to determine whether mobility improvements are associated with changes in economic performance.
- Validate potential investment priorities with additional infrastructure and socioeconomic data before allocating capital.

## Repository Structure

```text
urban-mobility-economic-productivity/
│
├── data/
│   └── ladb_mobility_economy_2024_clean.csv
│
├── images/
│   ├── congestion_ranking_2024.png
│   ├── congestion_vs_gdp_2024.png
│   └── gdp_per_capita_distribution_2024.png
│
├── urban_mobility_economic_analysis.ipynb
└── README.md
```

## Skills Demonstrated

This project demonstrates practical experience in:

**Python · Pandas · Data Cleaning · Data Transformation · Data Aggregation · Dataset Integration · Exploratory Data Analysis · Data Visualization · Business Analysis · Analytical Communication**

## Project Files

The repository includes the complete Jupyter Notebook containing the analytical workflow, the cleaned 2024 dataset used for the final analysis, and portfolio-ready visualizations summarizing the principal findings.
