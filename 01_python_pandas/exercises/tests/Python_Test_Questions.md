# Python and Pandas Test Questions

## Day 1 Test

### Question 1 of 8

What does this line do?

```python
import pandas as pd
```

Please explain it in your own words.

### Question 2 of 8

What is the purpose of this code?

```python
data = {
    "Vehicle Model": ["A1", "B1", "C1"],
    "UnitSold": [12, 10, 8],
    "Revenue": [360000, 300000, 240000]
}
```

Explain what `data`, the curly brackets `{}`, the column names, and the square brackets `[]` represent.

### Question 3 of 8

What does this line do?

```python
df = pd.DataFrame(data)
```

Also explain what `df` represents after this line runs.

### Question 4 of 8

If a DataFrame contains 5 rows and 4 columns, what will this code return?

```python
df.shape
```

What do the two numbers represent?

### Question 5 of 8

What information does this code provide?

```python
df.info()
```

Name at least three things it can show us.

### Question 6 of 8

Assume the DataFrame has a column named `Revenue`.

Write the Pandas code to calculate the total revenue.

Use this format:

```python
df[...].sum()
```

### Question 7 of 8

What is the difference between these two methods?

```python
df["Revenue"].mean()
```

and

```python
df["Revenue"].max()
```

Explain what each one calculates.

### Question 8 of 8

What does this code do?

```python
df[df["Revenue"] > 300000]
```

Explain:

1. What does `df["Revenue"] > 300000` produce?
2. What does the outer `df[...]` do?

---

## Day 2 Test

### Question 1 of 6

What does this code do?

```python
df2.groupby("Vehicle Model")["Revenue"].sum()
```

Explain the purpose of:

1. `groupby("Vehicle Model")`
2. `["Revenue"]`
3. `.sum()`

### Question 2 of 6

What would this code calculate?

```python
df2.groupby("Vehicle Model")["UnitSold"].sum()
```

What result would you expect for:

- A1
- B1
- C1

### Question 3 of 6

What would this code calculate?

```python
df2.groupby("Region")["Revenue"].sum()
```

Which region had the highest revenue, and which region had the lowest revenue?

### Question 4 of 6

Why did we create a second dataset with repeated vehicle models and regions for Day 2?

Explain why repeated categories are useful when using `groupby()`.

### Question 5 of 6

The regional revenue results were:

| Region | Revenue |
|---|---:|
| Noida | 960,000 |
| Delhi | 660,000 |
| Gurugram | 450,000 |
| Sonipat | 240,000 |

Write two business observations based on this result. One should mention the highest-performing region, and one should mention the lowest-performing region.

### Question 6 of 6

Sonipat has the lowest revenue in this dataset.

Can we conclude with certainty that the reason is poor promotion?

Explain why or why not.

---

## Day 3 Test

### Question 1 of 6

After grouping revenue by region, why did we use:

```python
reset_index()
```

Explain what changed in the result after using it.

### Question 2 of 6

What does this argument do?

```python
ascending=False
```

Why did we use it when sorting regional revenue?

### Question 3 of 6

What is Matplotlib, and what does `plt` represent when we write:

```python
import matplotlib.pyplot as plt
```

### Question 4 of 6

In this chart code:

```python
plt.bar(
    regional_revenue_df["Region"],
    regional_revenue_df["Revenue"]
)
```

What does each of these two parts represent?

1. `regional_revenue_df["Region"]`
2. `regional_revenue_df["Revenue"]`

### Question 5 of 6

Why did we divide `Revenue` by `100000` before creating the chart?

Explain what happens to a value such as `960000`.

### Question 6 of 6

What does this code do?

```python
plt.title("Revenue by Region")
plt.xlabel("Region")
plt.ylabel("Revenue (₹ Lakhs)")
plt.show()
```

Explain the purpose of each line.

---

## Day 4 Test

### Question 1 of 8

What is the difference between these three values in a Pandas DataFrame?

```python
None
```

```python
""
```

```python
0
```

Explain how Pandas generally interprets each one.

### Question 2 of 8

What does this code do?

```python
df3.isna().sum()
```

Explain the purpose of:

1. `isna()`
2. `sum()`

### Question 3 of 8

What does this code do?

```python
df3["City"] = df3["City"].fillna("Unknown")
```

Why did we use `"Unknown"` for the City column?

### Question 4 of 8

Why did we use the median to fill the missing Salary value instead of using `"Unknown"` or `0`?

Explain your answer.

### Question 5 of 8

What is a duplicate record?

How did we create an intentional duplicate row in `df4` for practice?

### Question 6 of 8

What is the difference between these two expressions?

```python
df4.duplicated()
```

and

```python
df4.duplicated().sum()
```

Explain what each one returns.

### Question 7 of 8

What does this method do?

```python
drop_duplicates()
```

Why did we use it when creating `df4_clean`?

### Question 8 of 8

Explain the purpose of each of these:

```python
df4_clean.dtypes
```

```python
df4_clean["Salary"].astype(int)
```

```python
pd.to_datetime(df4_clean["Join_Date"])
```
---

## Day 5 Test

### Question 1 of 8

What is Exploratory Data Analysis, or EDA?

Explain:

1. What is the purpose of EDA?
2. What types of things do we examine during EDA?

### Question 2 of 8

What information does this code provide?

```python
df4_clean.describe()
```

Name at least four types of information it can show.

### Question 3 of 8

What is the difference between the mean and the median?

Use the salary data from our exercise in your explanation.

### Question 4 of 8

What did this code help us find?

```python
df4_clean["Join_Date"].dt.year
```

And what result did we get for all five records?

### Question 5 of 8

What did this code help us find?

```python
df4_clean["Salary"].idxmax()
```

How did we use its result to identify the highest-paid employee?

### Question 6 of 8

What were the earliest and latest dates in the `Join_Date` column?

What period did the data cover?

### Question 7 of 8

Why is this dataset limited for analyzing a complete yearly trend?

What type of additional data would make the analysis stronger?

### Question 8 of 8

Based on the salary analysis, write one business observation that includes:

1. The average salary
2. The median salary
3. The highest-paid employee
4. One limitation of this salary analysis due to the small dataset size

---

## Day 6 Test

### Question 1 of 10

What was the objective of the EV Regional Sales Analysis project?

Mention at least three types of information analyzed in the project.

### Question 2 of 10

The EV dataset contained 10 rows and 7 columns.

What did these two numbers represent?

Also name at least four columns from the dataset.

### Question 3 of 10

Why did we convert the `Sale_Date` column using:

```python
pd.to_datetime()
```

What is the difference between storing a date as text and storing it as a proper date type?

### Question 4 of 10

What were the results of these calculations?

```python
ev_df["Revenue"].sum()
```

```python
ev_df["Units_Sold"].sum()
```

```python
ev_df["Customer_Rating"].mean()
```

### Question 5 of 10

What did this code calculate?

```python
ev_df.groupby("Region")["Revenue"].sum()
```

Which region generated the highest total revenue, and what was the amount?

### Question 6 of 10

What did this code calculate?

```python
ev_df.groupby("Vehicle_Model")["Units_Sold"].sum()
```

Which vehicle model sold the highest number of units?

### Question 7 of 10

Explain the difference between these two calculations:

```python
ev_df["Revenue"].idxmax()
```

and

```python
Region_Revenue.idxmax()
```

Why did they produce different results?

### Question 8 of 10

How did we create the `Revenue_Per_Unit` column?

What was the formula?

Which vehicle model had the highest average revenue per unit?

### Question 9 of 10

What were the average customer ratings for A1, B1, and C1?

Which model had the highest rating, and which had the lowest rating?

### Question 10 of 10

Write a business observation based on the regional revenue analysis.

Your answer should mention:

1. The highest-revenue region
2. The lowest-revenue region
3. One possible reason that needs investigation
4. One practical recommendation
