# Time Series Diagnostics and Decomposition

## Objective

The goal of this lab is to understand seasonal patterns, test stationarity, and identify structural changes in economic time series.

## Methodology

- I used log transformation to fix the STL decomposition of U.S. retail sales.
- I added a constant and a time trend to both the ADF and KPSS tests for log GDP.
- I used MSTL to separate daily and weekly patterns in simulated electricity demand.
- I used a moving block bootstrap to measure uncertainty in the GDP trend.
- I used PELT to detect structural breaks and tested stationarity within each regime.
- I tested the functions in the `decompose.py` module.

## Key Findings

- The seasonal swing ratio decreased from 2.18 to 0.90 after taking logs.
- The test results support treating log GDP as I(1), while GDP growth is stationary.
- MSTL estimated daily and weekly swings of 184.5 MW and 117.9 MW.
- The average width of the bootstrap band was 0.0072.
- PELT detected structural breaks after October 1, 1983, and January 1, 2000.
- All three GDP growth regimes were classified as stationary, but their means and standard deviations were different.
