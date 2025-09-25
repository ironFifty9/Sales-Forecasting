# Sales Trend Analysis and Forecasting

## Overview
Analyzed Superstore sales data from 2015–2018 to identify trends, seasonality, and forecast 2018 sales using time series analysis and SARIMA modeling. This project provides actionable insights for inventory planning, marketing strategies, and budgeting, showcasing data preprocessing, modeling, and visualization skills.

## Key Findings
- **Trends**: Sales show a slight upward trend with ~15–20% growth over 2015–2018.
- **Seasonality**: Strong Q4 peaks (Nov–Dec, ~£30,000–£40,000 monthly), with Q1 dips (Feb–Apr, ~£10,000–£15,000).
- **Categories**: Technology contributes ~50% of revenue, followed by Furniture (~30%) and Office Supplies (~20%) (see `visuals/category_pie.png`).
- **Regions**: West (~35%) and East (~30%) dominate sales, South (~15%) underperforms.
- **Forecast**: 2018 sales are expected to maintain seasonal patterns, with Q4 peaks (~£XX,XXX in Dec).
- **Model Performance**: SARIMA model achieved RMSE ~£12628.97 (~XX% of mean sales), effectively capturing seasonality.

## Business Recommendations
- **Inventory**: Prioritize Technology and Furniture stock for Q4 demand surges.
- **Marketing**: Launch targeted Q3 campaigns to boost Q4 sales, focusing on the South region to improve performance.
- **Budgeting**: Allocate higher Q4 budgets, anticipating ~£XX,XXX monthly sales in 2018.
- **Monitoring**: Compare actual 2018 sales to forecasts to refine future predictions.

## Visualizations
- **Tableau Dashboard**: Interactive dashboard with trends, seasonality, and forecasts (to be published at [https://public.tableau.com/views/SalesAnalysisandForecasting/SuperstoreSalesAnalysisandForecast?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link]).
- **Static Visuals**: Category sales breakdown (`visuals/category_pie.png`), with more plots (trends, forecasts) in `visuals/`.

## Tools Used
- Python (Pandas, Statsmodels, Seaborn, Matplotlib)
- Tableau Public (in progress)
- Jupyter Notebook

