# Introduction

The file `dff_tools.py` contains several functions that can help with the analysis of dF/F traces. In general, almost all functions take a `data` variable that corresponds to the dF/F traces of neurons, each row being a cell with the columns as time. This wiki is in addition to the (detailed) documentation of each function.

## `calc_dff` and `calc_dff_batch`
Functions that facilitate cell-by-cell dF/F calculation. A list of files can be presented to `_batch`, and if these files have corresponding CaImAn-results files, the returned dF/F matrix will be derived from there. Else, it will calculate its own dF/F metric.

## `locate_spike_peakutils`
Uses the `peakutils` package to analyze the fluorescent trace of dF/F matrices. The threshold and minimal distance between subsequent peaks can be controlled. The result is a matrix with a similar shape to that of the raw data, containing 1 wherever a peak was detected, and 0 otherwise.

## `scatter_spikes`
Creates a scatter plot in which each cell's dF/F is a row, and the detected peaks are shown as dots on the individual traces. The method requires both the raw dF/F data and the spike timing data that was calculated using the `locate_spike` method.

## `plot_mean_vals`
Computes a mean rolling window across all cells. Input data can either be the raw dF/F trace, creating an output of the mean dF/F value over time for an "average" cell, or the spike timings matrix, creating the rolling mean spike rate over the entire FOV.