# Frustration Score

How the code builds the score. Back to the [README](../README.md).

The weights, the time windows and the data behind them are in the [README](../README.md#frustration-score).

In the code, each signal is scaled with min-max across all wards, with outliers clipped at the 99th percentile (`server/src/utils/frustrationScore.ts`). Ward area comes from the polygon area, with a floor of 0.5 km2.
