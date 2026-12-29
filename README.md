# Workora Data Analytics – Task 6: A/B Testing & Hypothesis Testing

## Project Overview
This project evaluates a checkout improvement experiment for a fictional broadband company, Zephyrlink Fibre.

The objective is to compare the existing three-step checkout (Variant A) with a new one-page checkout with UPI shown first (Variant B).

## Dataset
- Total visitors: 34,995
- Experiment period: 6–26 October 2026
- Variant A: 17,534 visitors
- Variant B: 17,461 visitors

## Tools & Technologies
- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook

## Analysis Performed
- Data loading and preparation
- Sample Ratio Mismatch (SRM) check
- Conversion rate comparison
- Two-proportion z-test
- Chi-square test
- 95% confidence interval
- Cohen's h effect size
- Sample size and statistical power
- Novelty analysis
- Device and visitor-type segmentation
- Revenue per visitor guardrail analysis

## Key Results

| Metric | Variant A | Variant B |
|---|---:|---:|
| Visitors | 17,534 | 17,461 |
| Orders | 1,902 | 2,091 |
| Conversion rate | 10.85% | 11.98% |
| Revenue per visitor | ₹176.69 | ₹191.39 |
| Average order value | ₹1,628.86 | ₹1,598.19 |

- Conversion improvement: +1.1278 percentage points
- Relative conversion lift: +10.40%
- p-value: 0.0009
- 95% confidence interval: +0.4616 to +1.7939 percentage points
- Cohen's h: 0.0355
- Revenue per visitor improvement: +8.32%

## Recommendation
Launch Variant B based on the statistically significant conversion improvement and positive revenue-per-visitor result.

## Deliverables
1. Completed Jupyter Notebook
2. Decision Memo PDF
3. Experiment dataset

## Note
This is a fictional practice project created as part of the Workora Data Analytics Task 6 assignment. The dataset and findings are simulated and do not represent actual business performance.
