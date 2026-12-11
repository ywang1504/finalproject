# finalproject

**BST260 Final Project, Fall 2026 · Yi Wang**

This project investigates two questions using public health datasets
encountered in BST260. The planned analyses are described below and will
be presented as vignettes in this R package and on its [pkgdown
website](https://ywang1504.github.io/finalproject/). Each vignette will
document data sources, summarize the variables of interest, state the
investigative objective, and report findings and limitations.

## Project objectives

### 1. Missing data in NHANES

**Question:** Among adults aged 20 years and older, are age and recorded
sex associated with a missing response to the depressed-mood item?

Missing survey responses can bias results when the people who skip a
question differ from those who answer it. This analysis will describe
who is missing the depressed-mood item and examine how the composition
of the sample changes when incomplete records are dropped.

### 2. Water exposure type and waterborne outbreak size

**Question:** Among reported US waterborne disease outbreaks, does the
number of illnesses per outbreak differ between drinking water, treated
recreational water, and untreated recreational water?

Outbreak size is a key measure of public health impact. This analysis
will compare how large outbreaks tend to be across the three types of
water exposure.

## Data

| Dataset | Source | Access in R |
|----|----|----|
| NHANES | CDC National Health and Nutrition Examination Survey, 2009–2010 and 2011–2012 cycles, distributed in the NHANES R package. | `data("NHANES", package = "NHANES")` |
| waterborne | CDC outbreak records obtained through the CDC data API discussed in class and distributed in the finalproject R package. | `data("waterborne", package = "finalproject")` |

The NHANES dataset was resampled from the original survey records, so
some participant IDs repeat. The waterborne dataset contains multiple
transmission modes; this analysis will select records whose primary
transmission mode is Water.

Each vignette will give full provenance details, including inclusion
criteria, variable coding, and the number of records excluded at each
step.

## Planned methods

- **NHANES:** descriptive summaries of missingness by age group and sex;
  logistic regression for the probability of a missing response,
  adjusted for race/ethnicity and survey cycle; and a comparison of
  demographic distributions before and after excluding incomplete
  records.
- **waterborne:** descriptive comparison of outbreak sizes (means,
  medians, interquartile ranges, distributions) across exposure types;
  negative binomial regression adjusted for year, season, and US Census
  region; and a sensitivity analysis that excludes the largest outbreak.

## Outcomes

> Analyses are in progress. This section will be updated with the main
> findings and limitations of each vignette.

| Analysis                 | Main finding  | Key limitation |
|--------------------------|---------------|----------------|
| NHANES missing data      | *to be added* | *to be added*  |
| Waterborne outbreak size | *to be added* | *to be added*  |

## Vignettes

- **[Proposal](https://ywang1504.github.io/finalproject/articles/proposal.html):**
  the project plan submitted to the BST260 Teaching Team
- **NHANES missing data analysis:** *coming soon*
- **Waterborne outbreak size analysis:** *coming soon*

The proposal is available under **Articles** on the [project
website](https://ywang1504.github.io/finalproject/). The two analysis
vignettes will be added there when completed.

## Installation

``` r
# install.packages("devtools")
devtools::install_github("ywang1504/finalproject")
install.packages("NHANES")

library(finalproject)
data("waterborne", package = "finalproject")
```

## Reproducing the website

From the root of the repository:

``` r
pkgdown::build_site()
```

The site is built into the `docs/` folder and served by GitHub Pages
from the `main` branch.

## Author

Yi Wang, BST260, Harvard T.H. Chan School of Public Health, Fall 2026

This project was built from the
[bst260project-template](https://github.com/vjcitn/bst260project-template)
by Vincent Carey.
