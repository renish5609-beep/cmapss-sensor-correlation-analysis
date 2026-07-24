# cmapss-sensor-correlation-analysis
CMAPSS Turbofan Engine Sensor Correlation Analysis

This repository contains the Python/Google Colab notebook used to conduct the statistical analysis presented in the manuscript:

"Using Correlation Analysis of the NASA CMAPSS Dataset to Identify the Primary Sensor Indicators of Turbofan Engine Degradation"

Overview

This study performs a correlation-based statistical analysis of the NASA CMAPSS FD001 dataset to identify and rank sensor degradation indicators using Pearson correlation coefficients. Sensors are screened for zero variance, ranked by correlation strength with Remaining Useful Life (RUL), and classified by degradation directionality.

Contents
notebook.ipynb — Full analysis pipeline including data loading, RUL calculation, zero-variance sensor screening, Pearson correlation analysis, sensor ranking, degradation direction classification, and figure generation
Dataset

This analysis uses the NASA CMAPSS Turbofan Engine Degradation Simulation Dataset, publicly available at the NASA Prognostics Data Repository: https://ti.arc.nasa.gov/tech/dash/groups/pcoe/prognostic-data-repository/

Requirements
Python 3
pandas
matplotlib
seaborn
numpy
Author

Renish Joshi
University of North Texas
