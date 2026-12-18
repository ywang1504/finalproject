# Missing Mental Health Responses in NHANES

## Research question & Objectives

Among adults aged 20 years and older in the NHANES dataset provided in
the NHANES R package, are age and recorded sex associated with a missing
response to the depressed-mood item?

My primary objective was to assess how the probability of a missing
response varied by age and recorded sex after adjusting for
race/ethnicity and survey cycle. I also examined how excluding records
with missing responses changed the demographic and socioeconomic
composition of the sample.

## Data provenance

The National Center for Health Statistics at the CDC conducted the
2009–2010 and 2011–2012 National Health and Nutrition Examination Survey
(NHANES). The NHANES R package resampled records from these cycles, so
some participant IDs appear more than once.

The depression screener files DPQ_F and DPQ_G contain item DPQ020, which
asks how often participants felt down, depressed or hopeless in the
previous two weeks. The public files cover adults aged 18 and older. I
coded the package variable Depressed as missing (1) when no answer was
recorded and observed (0) for every recorded answer, including “None.”

``` r
data("NHANES", package = "NHANES")
adult <- subset(NHANES, Age >= 20)
adult$missing <- is.na(adult$Depressed)
adult$age_group <- cut(adult$Age, c(20, 40, 60, Inf), right = FALSE,
                       labels = c("20–39", "40–59", "60+"))
```

``` r
print(packageVersion("NHANES"))
```

    [1] '2.1.4'

``` r
print(c(total = nrow(NHANES), 
        under_20 = sum(NHANES$Age < 20, na.rm = TRUE),
        missing_age = sum(is.na(NHANES$Age)), adult_records = nrow(adult),
        participants = length(unique(adult$ID))))
```

            total      under_20   missing_age adult_records  participants
            10000          2765             0          7235          4654 

I used the 10,000 records in NHANES version 2.1.4. I restricted the
sample to ages 20 and older because education was recorded for this age
range. All records had age information. Excluding 2,765 records below
age 20 left **7,235 records from 4,654 participants**. The survey groups
everyone aged 80 or older at age 80.

## Descriptive statistics

``` r
print(c(missing = sum(adult$missing), retained = sum(!adult$missing),
        missing_pct = 100 * mean(adult$missing)))
```

        missing    retained missing_pct
      794.00000  6441.00000    10.97443 

The depressed-mood response was missing in **794 records (11.0%)**. The
following table shows the missing response rate within each group and
the proportion of the sample each group represented before and after I
excluded records with missing responses.

``` r
group_summary <- function(x, label) {
  counts <- table(ifelse(is.na(x), "Missing", as.character(x)), adult$missing)
  total <- rowSums(counts)
  kept <- counts[, "FALSE"]
  lost <- counts[, "TRUE"]
  data.frame(Variable = label, Group = rownames(counts), Records = total,
             Missing = lost, Missing_pct = 100 * lost / total,
             Before_pct = 100 * total / sum(total),
             After_pct = 100 * kept / sum(kept))}
```

``` r
groups <- rbind(group_summary(adult$age_group, "Age"),
                group_summary(adult$Sex, "Sex"),
                group_summary(adult$Race1, "Race/ethnicity"),
                group_summary(adult$Education, "Education"),
                group_summary(adult$SurveyYr, "Survey cycle"))
knitr::kable(groups, digits = 1, row.names = FALSE,
             col.names = c("Variable", "Group", "Records", "Missing",
                           "Missing (%)", "Before (%)", "After (%)"))
```

| Variable       | Group          | Records | Missing | Missing (%) | Before (%) | After (%) |
|:---------------|:---------------|--------:|--------:|------------:|-----------:|----------:|
| Age            | 20–39          |    2694 |     364 |        13.5 |       37.2 |      36.2 |
| Age            | 40–59          |    2702 |     280 |        10.4 |       37.3 |      37.6 |
| Age            | 60+            |    1839 |     150 |         8.2 |       25.4 |      26.2 |
| Sex            | female         |    3683 |     485 |        13.2 |       50.9 |      49.7 |
| Sex            | male           |    3552 |     309 |         8.7 |       49.1 |      50.3 |
| Race/ethnicity | Black          |     821 |     134 |        16.3 |       11.3 |      10.7 |
| Race/ethnicity | Hispanic       |     416 |      64 |        15.4 |        5.7 |       5.5 |
| Race/ethnicity | Mexican        |     601 |      80 |        13.3 |        8.3 |       8.1 |
| Race/ethnicity | Other          |     548 |      84 |        15.3 |        7.6 |       7.2 |
| Race/ethnicity | White          |    4849 |     432 |         8.9 |       67.0 |      68.6 |
| Education      | 8th Grade      |     451 |      99 |        22.0 |        6.2 |       5.5 |
| Education      | 9 - 11th Grade |     888 |     113 |        12.7 |       12.3 |      12.0 |
| Education      | College Grad   |    2098 |     203 |         9.7 |       29.0 |      29.4 |
| Education      | High School    |    1517 |     153 |        10.1 |       21.0 |      21.2 |
| Education      | Missing        |      14 |       3 |        21.4 |        0.2 |       0.2 |
| Education      | Some College   |    2267 |     223 |         9.8 |       31.3 |      31.7 |
| Survey cycle   | 2009_10        |    3648 |     426 |        11.7 |       50.4 |      50.0 |
| Survey cycle   | 2011_12        |    3587 |     368 |        10.3 |       49.6 |      50.0 |

Missing response rates were highest among adults aged 20–39 (13.5%),
followed by those aged 40–59 (10.4%) and those aged 60 or older (8.2%).
Women had a higher missing response rate than men (13.2% vs. 8.7%).

``` r
change <- groups$After_pct - groups$Before_pct
largest_shift <- groups[which.max(abs(change)), c("Group", "Before_pct", "After_pct")]
print(round(change[groups$Group == "20–39"], 2))
```

    [1] -1.06

``` r
print(largest_shift, row.names = FALSE, digits = 4)
```

     Group Before_pct After_pct
     White      67.02     68.58

I retained 6,441 records. The proportion of women fell from 50.9% to
49.7%, and the proportion of adults aged 20–39 fell by 1.06 percentage
points. The largest change was in the proportion of records classified
as White, which rose from 67.02% to 68.58%.

I compared age and family income relative to the poverty threshold using
available values in each sample.

``` r
compare_samples <- function(x, label) {
  values <- list(All = x, Retained = x[!adult$missing])
  data.frame(Variable = label, Sample = names(values),
             Observed = sapply(values, function(z) sum(!is.na(z))),
             Mean = sapply(values, mean, na.rm = TRUE),
             Median = sapply(values, median, na.rm = TRUE),
             IQR = sapply(values, IQR, na.rm = TRUE))
}

comparison <- rbind(compare_samples(adult$Age, "Age"),
                    compare_samples(adult$Poverty, "Income-to-poverty ratio"))
knitr::kable(comparison, digits = 2, row.names = FALSE)
```

| Variable                | Sample   | Observed |  Mean | Median |   IQR |
|:------------------------|:---------|---------:|------:|-------:|------:|
| Age                     | All      |     7235 | 47.17 |  46.00 | 27.00 |
| Age                     | Retained |     6441 | 47.50 |  47.00 | 27.00 |
| Income-to-poverty ratio | All      |     6698 |  2.94 |   2.91 |  3.64 |
| Income-to-poverty ratio | Retained |     6026 |  2.99 |   3.00 |  3.61 |

The retained sample was slightly older on average (47.50 vs. 47.17
years) and had a slightly higher mean income-to-poverty ratio (2.99
vs. 2.94). The interquartile ranges changed little for either variable.

## Findings

I included age and recorded sex together in a logistic regression, with
women as the reference group. I modeled age in years with a natural
spline to allow the relationship to vary across adulthood. I adjusted
for race/ethnicity and survey cycle as categorical variables and
clustered standard errors by participant ID.

``` r
model_data <- subset(adult, complete.cases(ID, Age, Sex, Race1, SurveyYr))
model_data$Sex <- relevel(model_data$Sex, ref = "female")
fit <- glm(missing ~ splines::ns(Age, df = 3) + Sex + Race1 + SurveyYr,
           family = binomial(), data = model_data)
V <- sandwich::vcovCL(fit, cluster = model_data$ID, type = "HC1")
```

``` r
b <- coef(fit)["Sexmale"]
se <- sqrt(V["Sexmale", "Sexmale"])
ci <- exp(b + c(-1, 1) * qnorm(0.975) * se)

age_terms <- grep("^splines", names(coef(fit)))
age_coef <- coef(fit)[age_terms]
wald <- sum(age_coef * solve(V[age_terms, age_terms], age_coef))
age_p <- pchisq(wald, df = length(age_terms), lower.tail = FALSE)
```

``` r
print(colSums(is.na(adult[c("Sex", "Race1", "SurveyYr")])))
```

         Sex    Race1 SurveyYr
           0        0        0 

``` r
print(c(records = nobs(fit), odds_ratio = round(exp(unname(b)), 2),
        lower_95 = round(ci[1], 2), upper_95 = round(ci[2], 2)))
```

       records odds_ratio   lower_95   upper_95
       7235.00       0.63       0.51       0.78 

``` r
print(age_p)
```

    [1] 1.409668e-06

Sex, race/ethnicity and survey cycle were complete for all 7,235 adult
records. Men had lower adjusted odds of a missing response than women
**(odds ratio 0.63, 95% CI 0.51–0.78)**. Age was also associated with
missingness (joint Wald test, p \< 0.001).

The curves average predictions over the same distribution of
race/ethnicity and survey cycle at each age and sex.

``` r
grid <- expand.grid(Age = seq(20, 80, 2), Sex = levels(model_data$Sex))
grid$percent <- mapply(function(age, sex) {
  new_data <- transform(model_data, Age = age, Sex = sex)
  100 * mean(predict(fit, newdata = new_data, type = "response"))
}, grid$Age, as.character(grid$Sex))
```

``` r
library(ggplot2)
ggplot(grid, aes(Age, percent, colour = Sex)) +
  geom_line() +
  labs(x = "Age (years)", y = "Adjusted probability of a missing response (%)") +
  theme_minimal()
```

![](nhanes-missing-data_files/figure-html/unnamed-chunk-12-1.png)

The adjusted probability of a missing response showed a nonlinear
relationship with age. For both men and women, the predicted probability
increased from age 20 to the mid-30s, declined to its lowest point
around age 60, and then increased again.

Women consistently had a higher predicted probability of missing
responses than men across all ages. At age 36, the predicted probability
was approximately 18% for women and 12% for men, compared with 8% and
5%, respectively, at age 60.

These patterns suggest that excluding records with missing responses may
disproportionately reduce the representation of women and adults in
their mid-30s.

## Conclusion

Both age and recorded sex were associated with missing responses to the
depressed-mood item. Women were more likely than men to have missing
responses, and the probability of missingness varied with age. Although
excluding missing responses resulted in relatively small changes in the
demographic composition of the sample, some demographic groups became
less represented.

## Limitations

The recoded data do not distinguish all reasons for a missing response.
Small demographic shifts could still conceal differences in depressive
symptoms between respondents and nonrespondents. The estimates describe
this resampled dataset. National estimates would require the original
survey design and weights.
