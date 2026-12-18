# Water Exposure Type and Reported Outbreak Size

## Research question & Objectives

Among reported US waterborne disease outbreaks, does the number of
illnesses per outbreak differ between drinking water, treated
recreational water, and untreated recreational water exposures?

My primary objective was to compare the distribution of outbreak sizes
across the three water exposure groups and assess how much the largest
outbreak influenced the comparison. I also explored whether differences
in mean outbreak size persisted after adjusting for year, season, and US
Census region.

## Data provenance

The CDC National Outbreak Reporting System compiles outbreak reports
from public health agencies. The waterborne dataset in the finalproject
R package contains reports from the CDC data API, dataset 5xkq-dg7x. I
used the bundled records, which include several transmission modes. Each
record represents one reported outbreak.

``` r
data("waterborne", package = "finalproject")
field <- function(records, name) {
  vapply(records, function(x) {
    if (is.null(x[[name]])) NA_character_ else x[[name]]
  }, character(1))
}

records <- waterborne[which(field(waterborne, "primary_mode") == "Water")]
```

``` r
water <- data.frame(
  year = as.numeric(field(records, "year")),
  month = as.numeric(field(records, "month")),
  state = field(records, "state"),
  exposure = field(records, "water_exposure"),
  illnesses = as.numeric(field(records, "illnesses"))
)
```

``` r
print(c(total = length(waterborne), waterborne = nrow(water),
        first_year = min(water$year), last_year = max(water$year)))
```

         total waterborne first_year  last_year
         66713       3106       1971       2023 

Of 66,713 records in the waterborne dataset, 3,106 listed water as the
primary transmission mode. These reports covered 1971–2023. I retained
reports from US states, the District of Columbia and US territories,
along with multistate reports.

``` r
jurisdictions <- c(state.name, "District of Columbia", "Guam", "Northern Mariana Islands",
                   "Puerto Rico", "Virgin Islands", "Multistate")
us <- subset(water, state %in% jurisdictions)
types <- c("Drinking water", "Recreational water -- treated",
           "Recreational water -- untreated")
us$group <- factor(us$exposure, levels = types,
                   labels = c("Drinking", "Treated recreational", "Untreated recreational"))
```

``` r
excluded <- us$exposure[is.na(us$group)]
print(c(outside_US = nrow(water) - nrow(us), excluded_exposures = length(excluded)))
```

            outside_US excluded_exposures
                     2                404 

``` r
reasons <- ifelse(grepl(";", excluded), "Multiple exposures", excluded)
reasons[is.na(excluded) | excluded == ""] <- "Missing exposure"
categories <- c("Multiple exposures", "Other/Environmental water",
                "Undetermined water", "Missing exposure")
knitr::kable(data.frame(Reason = categories,
                        Excluded = as.integer(table(factor(reasons, levels = categories)))))
```

| Reason                    | Excluded |
|:--------------------------|---------:|
| Multiple exposures        |       32 |
| Other/Environmental water |      180 |
| Undetermined water        |      192 |
| Missing exposure          |        0 |

I excluded two reports from Palau and the Marshall Islands and 404 US
reports that could not be assigned to one of the three exposure groups.
I then checked that each remaining illness count was an integer of at
least two.

``` r
selected <- subset(us, !is.na(group))
outbreaks <- subset(selected, is.finite(illnesses) & illnesses >= 2 &
                      illnesses == floor(illnesses))
```

## Descriptive statistics

``` r
missing_counts <- sum(is.na(selected$illnesses))
print(c(eligible = nrow(selected), missing = missing_counts,
        invalid = nrow(selected) - missing_counts - nrow(outbreaks),
        included = nrow(outbreaks)))
```

    eligible  missing  invalid included
        2700        0        0     2700 

All 2,700 eligible outbreaks had valid illness counts. The table
summarizes illnesses per outbreak by water exposure type.

``` r
sizes <- split(outbreaks$illnesses, outbreaks$group)
summary_table <- data.frame(
  Exposure = names(sizes),
  Outbreaks = lengths(sizes),
  Mean = sapply(sizes, mean),
  Median = sapply(sizes, median),
  IQR = sapply(sizes, IQR),
  Maximum = sapply(sizes, max)
)
knitr::kable(summary_table, digits = 1, row.names = FALSE)
```

| Exposure               | Outbreaks |  Mean | Median | IQR | Maximum |
|:-----------------------|----------:|------:|-------:|----:|--------:|
| Drinking               |      1254 | 467.8 |     14 |  57 |  403000 |
| Treated recreational   |      1085 |  44.5 |      8 |  19 |    5697 |
| Untreated recreational |       361 |  40.9 |     10 |  29 |    1341 |

Among the 2,700 outbreaks, drinking water accounted for the largest
number of reported outbreaks (1,254), followed by treated recreational
water (1,085) and untreated recreational water (361).

Drinking-water outbreaks had the highest median number of illnesses
(14), compared with 8 for treated recreational water and 10 for
untreated recreational water. They also showed the greatest variability,
with an IQR of 57, compared with 19 and 29, respectively.

In all three groups, the mean substantially exceeded the median,
suggesting that a few large outbreaks pulled the average upward.

``` r
library(ggplot2)
ggplot(outbreaks, aes(group, illnesses)) +
  geom_boxplot(width = 0.55, outlier.size = 1.2) +
  scale_y_log10(labels = function(x) format(x, big.mark = ",", scientific = FALSE)) +
  labs(x = NULL, y = "Illnesses per outbreak (log scale)") +
  theme_minimal() +
  theme(plot.margin = margin(10, 12, 12, 12))
```

![](waterborne-outbreak-size_files/figure-html/unnamed-chunk-9-1.png)

The boxes overlap, indicating that many outbreaks were similar in size
across the three groups. Even on a logarithmic scale, one drinking-water
outbreak stood far above the others. I therefore compared the
drinking-water mean and median with and without this outbreak.

``` r
largest <- outbreaks[which.max(outbreaks$illnesses), ]
share <- 100 * largest$illnesses / sum(outbreaks$illnesses)
drinking <- sizes[["Drinking"]]
other_drinking <- drinking[-which.max(drinking)]
print(largest[c("year", "state", "illnesses")], row.names = FALSE)
```

     year     state illnesses
     1993 Wisconsin    403000

``` r
print(c(share_pct = round(share, 1), mean_without_largest = round(mean(other_drinking), 1),
        median_without_largest = median(other_drinking)))
```

                 share_pct   mean_without_largest median_without_largest
                      62.0                  146.6                   14.0 

## Findings

The 1993 Wisconsin drinking-water outbreak accounted for 403,000
illnesses, or **62.0%** of all illnesses in the study sample.

I retained this outbreak in the primary analysis. When I excluded it in
a sensitivity analysis, the drinking-water mean fell from **467.8 to
146.6** illnesses per outbreak, while the median stayed at **14**. The
median therefore gave a more stable measure of typical outbreak size.
Even after exclusion, drinking water had the highest mean and median of
the three groups.

### Exploratory adjusted comparison

I fitted a negative binomial model to compare mean outbreak sizes with
drinking water as the reference. I used a natural spline for year and
categorical terms for season and US Census region. I derived season from
month and mapped states to regions using the R state dataset, assigning
the District of Columbia to the South.

``` r
regions <- setNames(as.character(state.region), state.name)
regions["District of Columbia"] <- "South"
outbreaks$region <- regions[outbreaks$state]
seasons <- c("Winter", "Winter", "Spring", "Spring", "Spring", "Summer",
             "Summer", "Summer", "Autumn", "Autumn", "Autumn", "Winter")
outbreaks$season <- seasons[outbreaks$month]
model_data <- subset(outbreaks, complete.cases(year, season, region))
print(c(included = nrow(model_data), excluded = nrow(outbreaks) - nrow(model_data)))
```

    included excluded
        2679       21 

The adjusted analysis included 2,679 outbreaks. I kept the 21
territorial and multistate reports without a single Census region in the
descriptive comparison. I repeated the model without the largest
outbreak, keeping the same spline basis.

``` r
model_data$trend <- splines::ns(model_data$year, df = 3)
fit_model <- function(d) {
  mgcv::gam(illnesses ~ group + trend + season + region,
            family = mgcv::nb(), method = "ML", data = d)
}

reduced <- model_data[-which.max(model_data$illnesses), ]
full_fit <- fit_model(model_data)
reduced_fit <- fit_model(reduced)
```

``` r
dispersion <- function(fit) {
  sum(residuals(fit, type = "pearson")^2) / df.residual(fit)
}
print(round(c(full = dispersion(full_fit), reduced = dispersion(reduced_fit)), 1))
```

       full reduced
       20.8     8.2 

The Pearson dispersion ratio fell from 20.8 to 8.2 after exclusion. Both
values greatly exceed one, so I based the main findings on the observed
distributions. I report the fitted ratios as an exploratory check, with
95% confidence intervals clustered by state. A ratio of 1 indicates
equal adjusted means.

``` r
mean_ratios <- function(fit, d, sample) {
  theta <- fit$family$getTheta(TRUE)
  model <- glm(formula(fit), data = d, family = mgcv::negbin(theta), start = coef(fit))
  V <- sandwich::vcovCL(model, cluster = d$state, type = "HC1")

  i <- grep("^group", names(coef(model)))
  b <- coef(model)[i]
  se <- sqrt(diag(V)[i])
  states <- length(unique(d$state))
  margin <- qt(0.975, states - 1) * se
  data.frame(Sample = sample, Exposure = levels(d$group)[-1],
             Ratio = exp(b), Lower = exp(b - margin), Upper = exp(b + margin))
}
```

``` r
ratios <- rbind(mean_ratios(full_fit, model_data, "All eligible"),
                mean_ratios(reduced_fit, reduced, "Largest excluded"))
knitr::kable(ratios, digits = 2, row.names = FALSE)
```

| Sample           | Exposure               | Ratio | Lower | Upper |
|:-----------------|:-----------------------|------:|------:|------:|
| All eligible     | Treated recreational   |  0.45 |  0.19 |  1.09 |
| All eligible     | Untreated recreational |  0.50 |  0.23 |  1.07 |
| Largest excluded | Treated recreational   |  0.77 |  0.59 |  1.01 |
| Largest excluded | Untreated recreational |  0.78 |  0.51 |  1.18 |

After excluding the largest outbreak, the estimated ratio rose from
**0.45 to 0.77** for treated recreational water and from **0.50 to
0.78** for untreated recreational water. Both comparisons moved closer
to 1. All four confidence intervals included 1, leaving substantial
uncertainty about the differences in adjusted means.

## Conclusion

Drinking-water outbreaks had a higher median number of reported
illnesses than both types of recreational-water outbreaks. However, the
mean outbreak size was strongly influenced by a single large outbreak.
After adjustment, the evidence for differences in mean outbreak size
remained inconclusive.

## Limitations

The models underestimated variability in outbreak size, even after
excluding the largest event. Reporting practices and pathogens may
differ across settings. Estimating individual infection risk would
require the number of people exposed to each water type.
