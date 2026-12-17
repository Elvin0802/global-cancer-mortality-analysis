# Global Cancer Mortality Analysis

A Power BI data analytics project exploring differences in age-standardized cancer mortality rates across countries, between males and females, and over time.

## Project Overview

This project analyzes cancer mortality trends using data from Our World in Data, based on the WHO Mortality Database.

The analysis focuses on:
- Cancer mortality trends by sex over time.
- Country-level comparisons of male and female mortality rates.
- Differences in mortality rates between males and females.

## Dashboard Preview

![Global Overview](dashboard.png)

## Dataset

- Records: 4,943
- Entities: 117
- Period: 1950–2024
- Indicators: Male and female cancer mortality rates.
- Unit: Deaths per 100,000 population.
- Metric: Age-standardized mortality rate.

## Methodology

The analysis uses average mortality rates for country-level comparisons.

The gender gap is calculated as:

`Sex_Gap = Men - Women`

Positive values indicate higher male mortality rates, while negative values indicate higher female mortality rates.

## Tools & Technologies

- Microsoft Power BI
- Microsoft Excel
- Power Query (M)
- DAX
- Data Cleaning and Exploratory Data Analysis

## Data Source

Our World in Data — Death rate from cancer by sex.

https://ourworldindata.org/grapher/death-rate-from-cancer-by-sex

Original source: WHO Mortality Database.

## Limitations

- Data coverage varies across countries and years.
- 2024 includes only 17 entities and does not represent complete global coverage.
- Country averages are equally weighted, not population-weighted global estimates.
- The analysis identifies statistical patterns and does not establish causal relationships.

## Project Status

Completed — Global Overview dashboard.
