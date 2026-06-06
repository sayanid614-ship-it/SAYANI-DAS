# Statistical Analysis Report

## 1. Sales and Quantity Sold - Descriptive Statistics

| Metric | Sales | Quantity Sold |
|--------|-------|---------------|
| Mean | 535.27 | 31.56 |
| Standard Error | 15.82 | 0.68 |
| Median | 522.47 | 32.32 |
| Mode | 619.42 | 25.66 |
| Standard Deviation | 158.24 | 6.79 |
| Sample Variance | 25039.01 | 46.08 |
| Kurtosis | -0.12 | -0.84 |
| Skewness | 0.24 | -0.08 |
| Range | 723.41 | 27.78 |
| Minimum | 167.05 | 15.18 |
| Maximum | 890.46 | 42.96 |
| Sum | 53526.93 | 3155.92 |
| Count | 100.00 | 100.00 |

---

## 2. t-Test: Two-Sample Assuming Equal Variances (Male vs Female)

| Metric | Male | Female |
|--------|------|--------|
| Mean | 0.29 | 0.29 |
| Variance | 0.00 | 0.00 |
| Observations | 50 | 50 |
| Pooled Variance | 0.0039169 | |
| Hypothesized Mean Difference | 0 | |
| df | 98 | |
| t Stat | 0.047672 | |
| P(T<=t) one-tail | 0.4810373 | |
| t Critical one-tail | 1.6605512 | |
| P(T<=t) two-tail | 0.96 | |
| t Critical two-tail | 1.98 | |

**Interpretation:** There is no statistically significant difference between male and female samples (p-value = 0.96 > 0.05).

---

## 3. t-Test: Paired Two Sample for Means (This Year PM vs Previous Year PM)

| Metric | This Year PM | Previous Year PM |
|--------|--------------|-----------------|
| Mean | 0.29 | 0.21 |
| Variance | 0.00 | 0.01 |
| Observations | 100.00 | 100.00 |
| Pearson Correlation | 0.13 | |
| Hypothesized Mean Difference | 0.00 | |
| df | 99.00 | |
| t Stat | 7.21 | |
| P(T<=t) one-tail | 0.00 | |
| t Critical one-tail | 1.66 | |
| P(T<=t) two-tail | 0.00 | |
| t Critical two-tail | 1.98 | |

**Interpretation:** There is a statistically significant difference between this year's PM and previous year's PM (p-value = 0.00 < 0.05). This year shows significantly higher values than the previous year.

---

## Summary of Findings

1. **Sales Analysis:** Mean sales of $535.27 with a standard deviation of $158.24, indicating moderate variability. The data is approximately normally distributed (skewness = 0.24).

2. **Quantity Sold:** Average quantity of 31.56 units with consistent measurements (SD = 6.79).

3. **Gender Comparison:** No significant difference in the measured variable between males and females.

4. **Year-over-Year Comparison:** Significant improvement observed this year compared to the previous year, with mean values increasing from 0.21 to 0.29.
