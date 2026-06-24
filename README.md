# TIMSS Dissertation Source Code and Data

This repository contains the R Markdown source code and TIMSS data files used for my dissertation analysis.

## Project Overview

This dissertation examines the relationship between students' mathematics attitudes, home support, and mathematics achievement using TIMSS data.

The analysis includes:

- item-level visualisations of student questionnaire variables
- construction of student attitude and home support indices
- survey-weighted regression models
- comparisons across TIMSS datasets, including grade-level and cycle-level comparisons

## Source Code Files

The main R Markdown source code files are:

- `Model_compare.Rmd`  
  Contains the code for comparing survey-weighted regression models.

- `Compare.Rmd`  
  Contains the code for comparing TIMSS datasets, including comparisons between 2019 Grade 4, 2019 Grade 8, and 2023 Grade 4.

- `Final_model.Rmd`  
  Contains the code for preparing and running the final regression models.

- `Item-Level Visualisations.Rmd`  
  Contains the code for item-level visualisations of student attitude and home support variables.

## Data Files

The TIMSS public-use data files used in this analysis are included in this repository for reproducibility checking.

The analysis uses the following data files:

- `asgnzlm7.sav` — TIMSS 2019 New Zealand Grade 4 student data
- `bsgnzlm7.sav` — TIMSS 2019 New Zealand Grade 8 student data
- `asgnzlm8.sav` — TIMSS 2023 New Zealand Grade 4 student data

These `.sav` files are placed in the same working directory as the R Markdown files.

## Expected Folder Structure

```text
timss-dissertation-code/
├── README.md
├── Model_compare.Rmd
├── Compare.Rmd
├── Final_model.Rmd
├── Item-Level Visualisations.Rmd
├── asgnzlm7.sav
├── bsgnzlm7.sav
└── asgnzlm8.sav
```

## Required R Packages

The code uses R and several R packages, including:

- `tidyverse`
- `haven`
- `dplyr`
- `ggplot2`
- `survey`
- `mitools`
- `EdSurvey`
- `labelled`

Please install the required packages before running or knitting the R Markdown files.

## Reproducibility Instructions

To reproduce the analysis:

1. Download or clone this repository.
2. Open the repository folder in RStudio.
3. Make sure the three `.sav` files are in the same working directory as the R Markdown files.
4. Open the relevant `.Rmd` file.
5. Run or knit the R Markdown file.

The R Markdown files can be run in the following order:

1. `Model_compare.Rmd`
2. `Compare.Rmd`
3. `Final_model.Rmd`
4. `Item-Level Visualisations.Rmd`

## Notes

This repository is intended for dissertation submission and reproducibility checking.

Temporary R files and local environment files are not included, such as:

- `.RData`
- `.Rhistory`
- `.Rproj.user/`

