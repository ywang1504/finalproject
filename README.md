---
editor_options:
  markdown:
    wrap: 72
---

# finalproject

**BST260 Final Project, Fall 2026 · Yi Wang**

Welcome to my BST260 final project! I used two datasets from the Centers
for Disease Control and Prevention (CDC) to explore how missing
responses and unusually large outbreaks shape the conclusions I can draw
from public health data.

## Explore the project

Choose a question that interests you, or start with the [project
proposal](https://ywang1504.github.io/finalproject/articles/proposal.html)
to see how I planned both studies.

-   [Missing mental health responses in
    NHANES](https://ywang1504.github.io/finalproject/articles/nhanes-missing-data.html)
    — See which groups were less represented after I excluded records
    with a missing response to a question about depressed mood.
-   [Water exposure type and reported outbreak
    size](https://ywang1504.github.io/finalproject/articles/waterborne-outbreak-size.html)
    — See how one outbreak in Wisconsin changed the comparison between
    drinking water and recreational water.

Both analyses on the [project
website](https://ywang1504.github.io/finalproject/) include R code,
tables, figures, findings, and limitations.

## Project objectives

### 1. Missing data in NHANES

Among adults aged 20 years and older in the NHANES dataset provided in
the NHANES R package, are age and recorded sex associated with a missing
response to the depressed-mood item?

I also examined how excluding records with missing responses changed the
sample's demographic composition.

### 2. Water exposure type and waterborne outbreak size

Among reported US waterborne disease outbreaks, does the number of
illnesses per outbreak differ between drinking water, treated
recreational water, and untreated recreational water exposures?

I repeated the comparison without the largest outbreak to measure its
influence on the results.

## Outcomes

| Analysis | Main findings | Key limitation |
|----|----|----|
| NHANES | The depressed-mood item was missing in 794 of 7,235 adult records (11.0%). The adjusted probability peaked in the mid-30s. Men had lower adjusted odds of missingness than women (OR 0.63, 95% CI 0.51–0.78). Deletion changed the share of each demographic group by at most 1.55 percentage points. | The data cannot show whether unreported symptoms affected participation. |
| Waterborne outbreaks | Across 2,700 outbreaks, median illness counts were 14 for drinking water, 8 for treated recreational water and 10 for untreated recreational water. Excluding the 1993 Wisconsin outbreak lowered the drinking-water mean from 467.8 to 146.6 while leaving the median at 14. | The adjusted models underestimated variability, so the estimated mean ratios are exploratory. |

## Data

| Dataset | Source | Access in R |
|----|----|----|
| NHANES | CDC National Health and Nutrition Examination Survey, 2009–2010 and 2011–2012 cycles, distributed in the NHANES R package. | `data("NHANES", package = "NHANES")` |
| waterborne | CDC outbreak records obtained through the CDC data API discussed in class and distributed in the finalproject R package. | `data("waterborne", package = "finalproject")` |

## Methods

**NHANES.** I compared response availability by age and recorded sex,
then fitted a logistic regression adjusting for race/ethnicity and
survey cycle. I clustered standard errors by participant ID because the
NHANES package resampled records. I compared age, sex, race/ethnicity,
education and income relative to the poverty threshold before and after
deletion.

**Waterborne outbreaks.** I selected US reports with water as the
primary transmission mode and one of the three exposure types. I
compared means, medians and interquartile ranges, then fitted negative
binomial models adjusting for year, season and US Census region. The
models included 2,679 outbreaks with a region assignment.

## Installation

``` r
install.packages("devtools")
devtools::install_github("ywang1504/finalproject", dependencies = TRUE)
```

## Reproducing the website

With Quarto installed, run the following in R from the repository root.

``` r
pkgdown::build_site()
```

GitHub Pages serves the site from the `docs/` folder on the `main`
branch.

## Author

Yi Wang, BST260, Harvard T.H. Chan School of Public Health, Fall 2026

This project was built from the
[bst260project-template](https://github.com/vjcitn/bst260project-template)
by Vincent Carey.
