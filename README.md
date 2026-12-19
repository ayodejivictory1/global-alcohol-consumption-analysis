# Global Alcohol Consumption Analysis

## Overview
This project explores country-level patterns in beverage servings and recorded pure alcohol consumption across **193 countries**. It investigates why alcohol intake and beverage preferences differ drastically worldwide due to geographic, social, religious, and economic factors, providing data-backed insights for public health policy, market strategy, and demographic profiling.

## Project Objectives
1. **Identify Global Consumption Outliers:** Determine national benchmarks and highlight countries with the highest and lowest total pure alcohol intake.
2. **Analyze Cultural & Religious Influence:** Evaluate how predominant religious beliefs affect overall consumption levels and beverage choices.
3. **Examine Beverage Category Preferences:** Map regional preferences across beer, wine, and spirit servings to identify market leaders.

## Dataset & Attributes
- **Source:** Secondary dataset sourced from global drinking habits records (Kaggle / WHO regional metrics).
- **Scope:** 193 countries.
- **Key Attributes:**
  - `country`: Country name
  - `beer_servings`: Annual beer servings per capita
  - `spirit_servings`: Annual spirit servings per capita
  - `wine_servings`: Annual wine servings per capita
  - `total_litres_of_pure_alcohol`: Total pure alcohol consumed in litres
  - `religion`: Predominant national religious demographic (`christian mostly`, `muslim mostly`, `jews`, `other`)

## Data Cleaning & Transformation (Power Query)
- **Header Standardization:** Verified and cleaned column headers (`country`, `beer_servings`, `spirit_servings`, `wine_servings`, `total_litres_of_pure_alcohol`, `religion`).
- **Data Type Checks:** Formatted numerical columns (`servings`, `litres`) as whole/decimal numbers and categorical columns (`country`, `religion`) as text.
- **Handling Missing & Zero Values:** Confirmed 100% valid / 0% error / 0% empty records across all columns and verified that zero values represent non-consuming nations rather than missing entries.
- **Categorical Normalization:** Cleaned the `religion` column values for accurate grouping across demographic categories.

## Key Headline KPIs
- **Total Countries:** 193
- **Average Pure Alcohol Intake:** 4.72 litres
- **Top Beer Country:** Namibia (376 servings)
- **Top Wine Country:** France (370 servings)

## Key Insights
- **Religion Is a Primary Driver:** Nations categorized as `"muslim mostly"` record near-zero alcohol intake (average ~1.5 on the chart) due to religious restrictions, whereas `"christian mostly"` nations exhibit the highest overall averages (5.9).
- **Distinct Category Leaders:**
  - **Beer Dominance:** Led by **Namibia** (376 servings) and **Czech Republic** (361 servings).
  - **Wine Dominance:** Led by **France** (370 servings) and **Portugal** (339 servings).
  - **Spirits Dominance:** Led by **Grenada** (438 servings) and **Belarus** (373 servings).
- **Geographic Clustering:** European nations dominate overall pure alcohol and wine consumption (with **Belarus**, **Lithuania**, **Andorra**, **Grenada**, **Czech Republic**, **France**, **Russian Federation**, **Ireland**, **Luxembourg**, and **Slovakia** leading the top 10), while Caribbean nations rank highest in spirit consumption per capita.

## Recommendations
1. **Targeted Public Health Campaigns:** Prioritize region-specific risks (such as high spirit intake in Eastern Europe/Caribbean vs. beer consumption in Central Europe).
2. **Cultural Sensitivity in Market Strategy:** Respect local demographic boundaries by avoiding expansion attempts in legally or religiously restricted markets while focusing on high-preference regions.
3. **Policy & Taxation Alignments:** Utilize category-specific excise taxes (e.g., on high-proof spirits) in high-intake nations to encourage lower overall alcohol consumption.

## Tools Used
- Microsoft Power BI (Power Query & Interactive Report View with `Country` and `Religion` filters)
- Microsoft Excel (Data inspection)
- Microsoft PowerPoint (Executive presentation deck)
-
