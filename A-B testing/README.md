# Mobile App Payment Screen A/B Testing & Product Performance Analysis

## Overview

This project investigates whether a redesigned payment screen can improve purchase conversion in a mobile application.

I conducted an A/B testing analysis to compare the performance of two payment screen versions over the period of October 1–28, 2026.

- **Variant A – Control Group:** Existing payment screen
- **Variant B – Treatment Group:** Redesigned payment screen

The main objective was to determine whether the new interface encourages more users to complete purchases and whether the redesign has a measurable impact on purchasing behavior.

The analysis goes beyond comparing conversion rates. It includes data quality validation, experiment allocation analysis, exploratory data analysis, user engagement analysis, statistical hypothesis testing, and outlier sensitivity analysis.

The final findings are translated into a product recommendation based on statistical evidence and business considerations.

## Business Problem

The payment screen is a critical stage of the mobile application purchase journey. Even small improvements in its design and usability may influence whether users complete a transaction.

However, an increase in conversion does not necessarily mean that the company generates more revenue or that customers spend more.

The product team needs to understand whether the redesigned payment screen provides a meaningful improvement over the existing version.

To investigate this, I focused on the following business questions:

- Does the redesigned payment screen increase purchase conversion?
- Is the difference between the two variants statistically significant?
- How are purchase amounts distributed across users?
- Is there a relationship between application engagement and spending?
- Does spending behavior differ between users of the existing and redesigned screens?
- How sensitive are spending-related conclusions to extreme transactions?
- Do the findings support rolling out the redesigned payment screen?

## Experiment Details

| Parameter | Description |
|---|---|
| Experiment type | A/B Testing |
| Experiment period | October 1–28, 2026 |
| Control group | Variant A |
| Treatment group | Variant B |
| Initial unique users | 12,000 |
| Final analyzed users | 11,760 |
| Significance level | 0.05 |
| Primary metric | Purchase conversion rate |
| Secondary metric | Total spending per purchasing user |

## Dataset Description

The project uses three datasets containing information about users, application sessions, and purchase transactions.

### 1. Users Dataset

`users.csv` contains user-level information and experimental group assignments.

| Column | Description |
|---|---|
| user_id | Unique user identifier |
| variant | Assigned experiment group (A or B) |
| signup_date | User registration date |
| country | User's country |
| device | User's device type |

### 2. Sessions Dataset

`sessions.csv` contains application session activity. Each row represents an individual session.

| Column | Description |
|---|---|
| user_id | User identifier |
| session_ts | Session timestamp |
| duration_sec | Session duration in seconds |

### 3. Purchases Dataset

`purchases.csv` contains purchase transaction records. Each row represents an individual purchase.

| Column | Description |
|---|---|
| user_id | User identifier |
| purchase_ts | Purchase timestamp |
| amount | Purchase amount in AZN |

The three datasets were connected through `user_id` to build a user-level view of application engagement and purchasing behavior.

## Tools and Technologies

- **Python** – Data analysis and statistical evaluation
- **Pandas** – Data cleaning, aggregation, and data manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **SciPy** – Statistical tests and correlation analysis
- **Statsmodels** – Two-proportion Z-test and confidence interval estimation
- **Jupyter Notebook** – Analysis and documentation

## Analytical Approach

The project follows a structured analytical workflow, from data validation to statistical evaluation and product recommendations.

### 1. Data Loading and Initial Inspection

I loaded the three CSV files into Pandas DataFrames and examined their structure, dimensions, data types, and sample records.

The initial datasets contained:

| Dataset | Rows | Columns |
|---|---:|---:|
| Users | 12,240 | 5 |
| Sessions | 88,020 | 3 |
| Purchases | 2,587 | 3 |

I also checked missing values and exact duplicate rows.

**Data quality findings:**

- No missing values were identified in the three datasets.
- No exact duplicate rows were found.
- However, further validation revealed that some user IDs appeared in both experimental variants.

This demonstrated why checking duplicate rows alone is not sufficient when validating experimental data.

### 2. Experiment Group Validation and Data Cleaning

A valid A/B test requires each user to belong to only one experimental group.

I grouped the users by `user_id` and counted the number of distinct variants assigned to each user. This allowed me to identify users appearing in both A and B.

I found 240 users assigned to both variants.

Since these users did not have an exclusive experimental assignment, I excluded them from the analysis.

To maintain consistency across datasets, I removed the same user IDs from:

- `users.csv`
- `sessions.csv`
- `purchases.csv`

**Data cleaning results:**

| Metric | Result |
|---|---:|
| Initial unique users | 12,000 |
| Users appearing in both variants | 240 |
| Users removed | 240 |
| Final unique users | 11,760 |
| Final Variant A users | 5,865 |
| Final Variant B users | 5,895 |

After cleaning, every analyzed user belonged to exactly one variant.

### 3. Experiment Allocation Validation

After cleaning the data, I evaluated whether users were distributed equally between the control and treatment groups.

I used a **Chi-square goodness-of-fit test** to compare the observed group sizes with the expected 50/50 allocation.

**Hypotheses:**

- H₀: Users are equally distributed between variants A and B.
- H₁: The distribution of users differs from a 50/50 allocation.

The expected number of users in each group was 5,880.

**Results:**

| Metric | Value |
|---|---:|
| Observed A users | 5,865 |
| Observed B users | 5,895 |
| Expected users per group | 5,880 |
| Chi-square statistic | 0.0765 |
| P-value | 0.7821 |

Since the p-value is greater than the significance level of 0.05, I failed to reject the null hypothesis.

There is no statistically significant evidence that the group allocation differs from the expected 50/50 distribution.

This confirms that the two groups have very similar sample sizes. However, equal group sizes alone do not establish that all user characteristics are balanced.

### 4. Exploratory Data Analysis: Purchase Amount Distribution

Before comparing spending behavior between variants, I examined the distribution of purchase amounts.

I calculated descriptive statistics, including:

- Mean and median
- Mode
- Standard deviation
- Variance
- Minimum and maximum values
- Quartiles

**Descriptive statistics:**

| Metric | Value |
|---|---:|
| Number of transactions | 2,531 |
| Mean purchase amount | 17.40 AZN |
| Median purchase amount | 10.19 AZN |
| Standard deviation | 132.06 |
| Variance | 17,440.57 |
| Minimum | 1.50 AZN |
| Maximum | 4,999.00 AZN |

The mean is considerably higher than the median, suggesting that some unusually large transactions influence the overall average.

To investigate this further, I calculated the skewness of the purchase amount distribution.
 
**Skewness: 29.96**

This indicates an extremely positively skewed (right-skewed) distribution.

I visualized the distribution using a histogram and examined potential outliers using a boxplot and the Interquartile Range (IQR) method.

**Outlier detection results:**

| Metric | Value |
|---|---:|
| Q1 | 6.675 AZN |
| Q3 | 15.685 AZN |
| IQR | 9.01 AZN |
| Lower boundary | -6.84 AZN |
| Upper boundary | 29.20 AZN |
| Potential outliers | 137 |
| Outlier percentage | 5.41% |

The largest transaction was 4,999 AZN.

I did not automatically remove these observations because an extreme purchase amount does not necessarily represent an incorrect record. Such values may reflect genuine purchasing behavior.

This distribution analysis was important when selecting an appropriate statistical method for comparing spending between the two variants.

### 5. User Engagement and Spending Correlation

I investigated whether users with more application sessions also tend to spend more.

First, I calculated the total number of sessions for each user. Then, I aggregated all purchase amounts to calculate each user's total spending.

I merged these metrics with the cleaned user dataset to create a user-level analytical table.

Users without purchase records were assigned zero spending, allowing the analysis to include all 11,760 users.

**User-level dataset:**

| Metric | Result |
|---|---:|
| Total users | 11,760 |
| Users without sessions | 0 |
| Users without purchases | 10,731 |

I used two correlation methods:

- **Pearson correlation:** Measures the strength and direction of a linear relationship.
- **Spearman correlation:** Measures the strength and direction of a monotonic relationship using ranked values.

**Correlation results:**

| Method | Correlation coefficient | P-value |
|---|---:|---:|
| Pearson | 0.0653 | 1.35 × 10⁻¹² |
| Spearman | 0.1717 | 1.57 × 10⁻⁷⁸ |

Both coefficients indicate a weak positive relationship between session count and total spending.

Although both p-values are very small, the correlation coefficients show that the relationships are weak in practical terms.

This means that users with more sessions tend to spend slightly more, but the relationship is not strong.

Importantly, correlation does not establish causation. The results do not demonstrate that increasing the number of sessions will directly cause users to spend more.

### 6. Conversion Rate Analysis

The primary objective of the experiment was to determine whether the redesigned payment screen improves purchase conversion.

I defined a converted user as someone who completed at least one purchase during the experiment.

Conversion rate was calculated as:

**Conversion Rate = Unique Purchasing Users / Total Users**

I compared the conversion rates of variants A and B using a **Two-Proportion Z-Test**.

**Hypotheses:**

- H₀: The conversion rates of variants A and B are equal.
- H₁: The conversion rates of variants A and B are different.

**Conversion results:**

| Metric | Variant A | Variant B |
|---|---:|---:|
| Total users | 5,865 | 5,895 |
| Converted users | 475 | 554 |
| Conversion rate | 8.10% | 9.40% |

**Statistical test results:**

| Metric | Result |
|---|---:|
| Z-statistic | -2.4925 |
| P-value | 0.0127 |
| Significance level | 0.05 |
| Absolute conversion improvement | +1.30 percentage points |
| Relative conversion improvement | Approximately 16.04% |

I also calculated a 95% confidence interval for the conversion rate difference (B − A).

**95% Confidence Interval:**

- Lower bound: 0.28 percentage points
- Upper bound: 2.32 percentage points

Since the p-value is below 0.05, I rejected the null hypothesis.

The results indicate a statistically significant difference between the two variants, with Variant B achieving a higher conversion rate.

The redesigned payment screen increased the observed conversion rate from 8.10% to 9.40%.

In relative terms, this represents an improvement of approximately 16.04% compared with the existing screen.

### 7. Spending Comparison Between Purchasing Users

After evaluating conversion, I investigated whether the amount spent by purchasing users differed between the two variants.

For this analysis, I calculated each purchasing user's total spending and separated the users into groups A and B.

I compared the following descriptive statistics:

- Number of purchasing users
- Mean spending
- Median spending
- Standard deviation
- Minimum and maximum spending

**Descriptive comparison:**

| Metric | Variant A | Variant B |
|---|---:|---:|
| Purchasing users | 475 | 554 |
| Mean spending | 55.63 AZN | 31.78 AZN |
| Median spending | 24.03 AZN | 26.26 AZN |
| Standard deviation | 307.36 | 24.35 |
| Minimum | 1.86 AZN | 1.50 AZN |
| Maximum | 5,082.54 AZN | 172.68 AZN |

The mean spending in Variant A is considerably higher than in Variant B. However, the median is slightly higher in Variant B.

The large difference between the mean and median in Variant A suggests that extreme transactions have a substantial influence on its average spending.

Because of the skewed spending data and extreme values, I used the **Mann–Whitney U test** to compare the spending distributions.

**Hypotheses:**

- H₀: Spending distributions among purchasing users are equal between variants A and B.
- H₁: Spending distributions differ between variants A and B.

**Test results:**

| Metric | Result |
|---|---:|
| Mann–Whitney U statistic | 125,480 |
| P-value | 0.1997 |

Since the p-value is greater than 0.05, I failed to reject the null hypothesis.

There is insufficient statistical evidence to conclude that spending distributions differ between purchasing users in the two variants.

This result does not mean that the distributions are proven to be identical. It means that the test did not provide sufficient evidence of a statistically significant difference.

### 8. Outlier Detection and Sensitivity Analysis

To understand how extreme spending values influenced the comparison, I applied the IQR method separately to purchasing users in each variant.

**Outlier detection results:**

| Metric | Variant A | Variant B |
|---|---:|---:|
| Q1 | 12.20 | 13.34 |
| Q3 | 40.52 | 42.05 |
| IQR | 28.32 | 28.71 |
| Lower boundary | -30.27 | -29.72 |
| Upper boundary | 82.99 | 85.12 |
| Potential outliers | 19 | 20 |
| Outlier percentage | 4.00% | 3.61% |

I then compared the descriptive statistics before and after excluding the potential outliers.

**Sensitivity analysis:**

| Metric | A Before | A After | B Before | B After |
|---|---:|---:|---:|---:|
| Mean | 55.63 | 27.12 | 31.78 | 29.01 |
| Median | 24.03 | 23.21 | 26.26 | 25.42 |
| Standard deviation | 307.36 | 18.67 | 24.35 | 19.71 |

The results show that removing potential outliers substantially reduced the mean and standard deviation, especially in Variant A.

I also repeated the Mann–Whitney U test after excluding the identified outliers.

| Analysis | P-value |
|---|---:|
| Original data | 0.1997 |
| Without potential outliers | 0.1425 |

The p-value remained above 0.05 in both cases.

Therefore, excluding potential outliers did not change the statistical conclusion.

I treated this as a sensitivity analysis rather than automatically removing extreme transactions from the primary analysis, because they may represent valid customer purchases.

---

## Key Findings

The main findings of the experiment are:

**1. Experiment allocation was balanced in terms of group size.**

After removing 240 users assigned to both variants, the final sample contained 5,865 users in A and 5,895 users in B. The Chi-square test did not identify a statistically significant deviation from the expected 50/50 allocation.

**2. The redesigned payment screen improved purchase conversion.**

Variant B achieved a conversion rate of 9.40%, compared with 8.10% in Variant A. The difference was statistically significant (p-value = 0.0127).

**3. Session count and spending have a weak positive relationship.**

Pearson and Spearman correlation coefficients were both positive, but their magnitudes indicate weak relationships.

**4. No statistically significant spending difference was detected among purchasing users.**

The Mann–Whitney U test returned a p-value of 0.1997. Therefore, there was insufficient evidence to conclude that spending distributions differed between the two variants.

**5. Extreme transactions strongly influenced average spending.**

Variant A contained an unusually large transaction of 5,082.54 AZN at the user-level aggregation stage. The sensitivity analysis showed that removing potential outliers reduced the mean substantially, but did not change the statistical conclusion.

---

## Product Recommendation

Based on the results, I would recommend considering a gradual rollout of the redesigned payment screen.

The strongest evidence in this experiment is the improvement in purchase conversion. Variant B increased the observed conversion rate by approximately 1.30 percentage points, and the difference was statistically significant.

However, the spending analysis did not establish a statistically significant difference between purchasing users.

Before a full rollout, I would investigate additional business and product metrics:

- Revenue per randomized user, including users with no purchases.
- Total revenue and profitability.
- Payment failure rates.
- Checkout abandonment rates.
- Technical performance and user experience.
- Results across different countries and device types.
- Whether the conversion improvement remains stable over a longer period.

The final decision should consider not only whether more users complete purchases, but also whether the redesigned payment screen creates sustainable business value.

## Limitations

Several limitations should be considered when interpreting the results:

- Excluding users assigned to both variants reduces the sample and may affect the original randomization if these users differ systematically from other users.
- Similar group sizes do not guarantee balance across country, device, or other user characteristics.
- The spending comparison includes only users who made a purchase. Since the decision to purchase may itself be influenced by the experiment, this comparison should not be interpreted as the causal effect of the new screen on spending for all randomized users.
- The Mann–Whitney U test evaluates differences in rank distributions; it is not automatically a direct test of median differences.
- The correlation analysis identifies associations, not causal relationships.
- Revenue per randomized user and profitability were not directly evaluated in this analysis.
- The experiment covers a limited period and may not capture longer-term effects.

## Conclusion

This project demonstrates how statistical analysis can be used to evaluate a product change and support evidence-based decision-making.

By validating experimental assignments, exploring user behavior, analyzing purchase distributions, measuring conversion, testing spending differences, and investigating outliers, I evaluated the performance of a redesigned mobile payment screen.

The results show that Variant B achieved a statistically significant improvement in purchase conversion. However, the analysis did not provide sufficient evidence of a difference in spending distributions among purchasing users.

Based on these findings, I recommend considering a gradual rollout of the redesigned screen while monitoring revenue, profitability, and payment experience metrics before making a full product-wide decision.
