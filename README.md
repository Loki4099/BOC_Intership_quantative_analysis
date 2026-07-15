# Quantitative Style Rotation Research

This repository documents quantitative strategy research completed during a
research internship at BOC International Securities. It focuses on systematic
allocation across Chinese equity styles rather than on forecasting the broad
market direction.

The repository has two layers:

- **Selected research** gives recruiters and reviewers a short path through two
  representative strategy-development projects.
- **Research archive** preserves the full experimental record, including factor
  prototypes, parameter studies, robustness checks, and alternative signals.

## Selected research

### 1. Monthly size-style rotation

The first project studies monthly allocation between large-cap and small-cap
equity styles. It constructs signals from turnover, volatility, relative
performance, and historical percentiles, then evaluates allocation rules
against a broad-market benchmark.

Representative notebook:
[`high_excess_volatility_percentile.ipynb`](research_archive/monthly_style_rotation/correct_strage/basic/high_excess_volatility_percentile.ipynb)

### 2. Distribution-aware weekly rotation

The second project studies weekly rotation between large-cap/small-cap and
growth/dividend styles. It compares momentum, reversal, volatility, skewness,
and kurtosis signals and tests voting-based multi-signal combinations.

Representative notebooks:

- [`size-style five-signal model`](research_archive/distribution_and_signal_tests/%E5%8A%A8%E9%87%8F_%E5%8F%8D%E8%BD%AC_%E5%81%8F%E5%BA%A6_%E5%B3%B0%E5%BA%A6_%E6%B3%A2%E5%8A%A8%E7%8E%87%E6%B5%8B%E8%AF%95/%E5%A4%A7%E5%B0%8F%E7%9B%98/vote_%E5%A4%A7%E5%B0%8F%E7%9B%98_5/mom_reversion_skewness_kurtosis_volatility.ipynb)
- [`growth-dividend five-signal model`](research_archive/distribution_and_signal_tests/%E5%8A%A8%E9%87%8F_%E5%8F%8D%E8%BD%AC_%E5%81%8F%E5%BA%A6_%E5%B3%B0%E5%BA%A6_%E6%B3%A2%E5%8A%A8%E7%8E%87%E6%B5%8B%E8%AF%95/%E6%88%90%E9%95%BF%E7%BA%A2%E5%88%A9/vote_%E6%88%90%E9%95%BF%E7%BA%A2%E5%88%A9_5/mom_reversion_skewness_kurtosis_volatility2.ipynb)

## Research workflow

Across the two projects, the work covered:

1. cleaning and aligning daily index and turnover time series;
2. constructing single-factor signals and percentile-based features;
3. combining signals through rules and voting mechanisms;
4. implementing monthly and weekly portfolio rebalancing;
5. testing alternative parameters, sub-periods, and risk-control overlays; and
6. comparing strategies using return, volatility, drawdown, and turnover.

Performance figures are intentionally not highlighted on this landing page.
They are specific to the historical sample, market regime, benchmark, and
implementation assumptions documented in the research materials.

## Repository map

```text
docs/original_reports/                 Author-created reports and presentation
research_archive/monthly_style_rotation/
                                       Monthly strategy development history
research_archive/distribution_and_signal_tests/
                                       Weekly factors and combination tests
data/README.md                         Data availability and reproduction notes
```

## Data availability

The original market data was exported from Wind and is not redistributed in
this public repository. See [`data/README.md`](data/README.md) for the required
schema and instructions for substituting licensed or public data.

## Important limitations

- This repository is a personal research portfolio, not an official publication
  of BOC International Securities.
- The material is for research and educational purposes only and is not
  investment advice.
- Historical backtests are sensitive to the chosen sample, benchmark,
  rebalancing convention, and transaction-cost assumptions.
- Experimental notebooks are retained to show the research process; they are
  not all intended as production-quality software.

## Author

Tianqi Lu

