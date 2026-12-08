# Junior Data Analyst Interview Preparation

## Part 1: Technical Questions and Answers

### 1. What is the difference between INNER JOIN and LEFT JOIN in SQL?

An INNER JOIN returns only records that have matching values in both tables. A LEFT JOIN returns all records from the left table, including records without a match in the right table. Where no match exists, the right-table columns contain NULL values.

For example, when analysing mobile-money transactions, I can use a LEFT JOIN between users and transactions to retain all users, including those who have not made any transactions.

### 2. How do you handle missing data in a dataset?

First, I identify missing values using tools such as pandas `isnull()` and `isna()`. I then investigate why the values are missing and assess how important the affected columns are.

Depending on the situation, I may:
- Remove records if the missing data is minimal and removal is justified.
- Impute numerical values using the mean or median.
- Impute categorical values using the mode or an appropriate category.
- Keep missing values if they carry useful information.

I always document the treatment and validate the dataset afterwards to avoid introducing misleading results.

### 3. What is the difference between mean and median?

The mean is calculated by adding all values and dividing by the number of observations. The median is the middle value after arranging the observations in ascending order.

The mean is sensitive to extreme values, while the median is more resistant to outliers.

For example, when analysing mobile-money transaction amounts, I would consider using the median because a few very large transactions can significantly increase the mean.

### 4. What does a p-value mean in statistical analysis?

A p-value measures how compatible the observed data is with a specified null hypothesis, assuming that the null hypothesis is true.

A small p-value, commonly below 0.05, provides evidence against the null hypothesis. However, it does not measure the probability that the null hypothesis is true, nor does it automatically indicate that an effect is practically important.

I also consider the effect size and the context of the analysis before drawing conclusions.

### 5. How would you investigate a sudden drop in sales?

I would follow a structured approach:

1. Confirm the drop by checking the source data and comparing it with previous periods.
2. Check data quality for missing records, duplicates or incorrect dates.
3. Segment sales by product, branch, location and sales channel.
4. Examine possible causes such as pricing changes, stock shortages, seasonality or changes in customer behaviour.
5. Use visualisations and SQL queries to identify patterns.
6. Present the findings and recommend actions supported by the data.

I would avoid assuming the cause before completing the analysis.

---

## Part 2: Behavioural Questions — STAR Method

### 6. Tell me about a time you faced a difficult data problem.

**Situation:** During my PLP Data Analytics Capstone B project, I worked with the PaySim synthetic mobile-money transaction dataset containing more than 6.3 million records.

**Task:** I needed to inspect and validate the dataset, prepare it for analysis and investigate transaction fraud patterns.

**Action:** I used Python and pandas to perform data-quality checks, processed the dataset in chunks, and used SQLite and SQL for structured analysis. I also examined fraud distribution across transaction types and evaluated the existing fraud-flagging mechanism.

**Result:** I identified 8,213 fraudulent transactions and found that the existing flagging mechanism detected only 16 of them. This highlighted a major fraud-detection gap and provided evidence for recommendations to improve monitoring.

### 7. Tell me about a time you used data to identify an important issue.

**Situation:** In my PLP PesaPap Growth Analytics assignment, I worked with a dataset containing 3,000 users and 12,000 transaction records.

**Task:** I needed to validate the data and prepare reliable records for further fintech growth analysis.

**Action:** I used Python, pandas and SQL to check missing values, duplicate identifiers, unmatched users and transaction dates. I compared transaction dates against user signup dates to identify records that needed investigation.

**Result:** I identified 3,737 transactions dated before the corresponding users' signup dates and isolated 8,263 valid transactions for downstream analysis. This demonstrated the importance of data validation before making business decisions.

---

## Interview Preparation Tips

- Keep technical answers clear and use practical examples.
- Explain your reasoning rather than memorising definitions.
- Use the STAR structure for behavioural questions.
- Be honest about your level of experience.
- Explain your personal contribution to each project accurately.
- Practise speaking each answer naturally in approximately 1–2 minutes.

## Questions I Can Ask the Interviewer

1. What tools and technologies does your data analytics team use most frequently?
2. What would success look like for someone in this junior data analyst position during their first three months?
3. What opportunities are available for learning and professional development within the team?
