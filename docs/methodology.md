# Methodology overview

## Research question

The research asks whether observable price, turnover, volatility, and return-
distribution characteristics can help allocate between equity styles. The work
does not attempt to forecast the entire A-share market. Instead, it studies
relative allocation while maintaining a fixed aggregate equity exposure.

## Monthly size-style project

The monthly project compares large-cap and small-cap exposures, represented by
the SSE 50 and CSI 1000, with the CSI 800 used as the broad-market reference.
The experimental sequence includes:

- relative price and excess-performance series;
- turnover and volatility features;
- rolling historical percentile ranks;
- absolute, relative, and marginal signal definitions;
- discrete and continuous portfolio weights;
- alternative rebalancing and risk-control rules; and
- development, validation, and later-period checks in several notebooks.

## Weekly distribution-factor project

The later project extends the framework to weekly signals and two allocation
pairs: large-cap versus small-cap, and growth versus dividend. Five families of
rolling signals are studied:

- momentum;
- mean reversal;
- volatility;
- skewness; and
- kurtosis.

Single-signal results are followed by two-, three-, four-, and five-signal
voting combinations. Separate later-period notebooks examine whether the
relationships remain stable in more recent market conditions.

## Evaluation

The archived notebooks calculate combinations of annualized return or excess
return, annualized volatility, drawdown, Calmar-style ratios, and turnover.
These values should be interpreted only together with the notebook's benchmark,
sample window, and implementation assumptions. They are not presented as
forecasts of future performance.

## Reproducibility status

The archive preserves the original exploratory workflow. It is intentionally
not presented as a single production backtesting library. Raw Wind exports are
excluded for licensing reasons, so full reproduction requires equivalent
licensed or public index series and, where applicable, turnover series.

