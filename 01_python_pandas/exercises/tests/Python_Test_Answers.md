# Python and Pandas Test Answers

## Day 1 Answers

### Answer 1

The line:

```python
import pandas as pd
```

imports the Pandas library and gives it the short alias `pd`, so Pandas functions can be used by writing `pd`.

### Answer 2

`data` stores the information in a dictionary.

- Curly brackets `{}` contain the dictionary.
- The column names are dictionary keys.
- Square brackets `[]` contain lists of values.
- Values in the same position form one row.

This code creates a dictionary, not yet a DataFrame.

### Answer 3

The line:

```python
df = pd.DataFrame(data)
```

converts the dictionary called `data` into a Pandas DataFrame.

`df` represents the DataFrame and is the name assigned to the table.

### Answer 4

For a DataFrame with 5 rows and 4 columns:

```python
df.shape
```

returns:

```text
(5, 4)
```

The order is:

```text
(rows, columns)
```

Therefore:

- `5` represents the number of rows.
- `4` represents the number of columns.

### Answer 5

`df.info()` provides a technical summary of the DataFrame, including:

- Number of rows
- Number of columns
- Column names
- Non-null values
- Data types
- Memory usage

### Answer 6

```python
df["Revenue"].sum()
```

This selects the Revenue column and adds all its values.

### Answer 7

```python
df["Revenue"].mean()
```

calculates the arithmetic average of the Revenue column.

```python
df["Revenue"].max()
```

finds the largest value in the Revenue column.

### Answer 8

```python
df["Revenue"] > 300000
```

creates a Boolean Series containing `True` or `False` for each row.

The outer:

```python
df[...]
```

displays only the complete rows where the condition is `True`.

### Day 1 Result

Score: 12/15 — 80%

---

## Day 2 Answers

### Answer 1

```python
df2.groupby("Vehicle Model")["Revenue"].sum()
```

- `groupby("Vehicle Model")` groups the records according to vehicle model.
- `["Revenue"]` selects the Revenue column.
- `.sum()` adds the revenue values for each vehicle model.

### Answer 2

```python
df2.groupby("Vehicle Model")["UnitSold"].sum()
```

groups the data by vehicle model and calculates the total units sold for each model.

Expected results:

- A1: 30 units
- B1: 25 units
- C1: 22 units

### Answer 3

```python
df2.groupby("Region")["Revenue"].sum()
```

groups the data by region and calculates total revenue for each region.

- Noida: 960,000 — highest revenue
- Sonipat: 240,000 — lowest revenue

### Answer 4

The first dataset had each vehicle model only once, so grouping would not demonstrate much.

Repeated categories allow `groupby()` to combine multiple records and calculate meaningful category-level totals.

### Answer 5

Noida generated the highest revenue at 960,000, while Sonipat generated the lowest revenue at 240,000.

The business should maintain product availability and dealer support in Noida. For Sonipat, it should investigate demand, vehicle availability, dealer performance, pricing, and promotional activity before deciding on further action.

### Answer 6

We cannot conclude with certainty that poor promotion is the reason for Sonipat’s lower revenue.

Other factors may include:

- Vehicle availability
- Dealer performance
- Customer demand
- Pricing
- Product mix
- Promotional activity

More data and investigation are needed before making a final conclusion.

### Day 2 Result

Score: 11/12 — 92%

---

## Day 3 Answers

### Answer 1

After grouping data, the grouping field may become the index of the result.

`reset_index()` converts that index back into a normal DataFrame column.

### Answer 2

`ascending=False` sorts the rows from highest to lowest based on the selected values.

We used it to display the regions from highest revenue to lowest revenue.

### Answer 3

Matplotlib is a Python library used to create charts and visualizations.

`plt` is the short alias for `matplotlib.pyplot`.

### Answer 4

```python
regional_revenue_df["Region"]
```

provides the category names on the horizontal axis.

```python
regional_revenue_df["Revenue"]
```

provides the numerical values that determine the bar heights.

### Answer 5

We divided Revenue by `100000` to convert rupees into lakhs.

For example:

```text
960000 ÷ 100000 = 9.6 lakhs
```

This made the chart easier to read in an Indian business context.

### Answer 6

```python
plt.title("Revenue by Region")
```

adds a title to the chart.

```python
plt.xlabel("Region")
```

labels the horizontal axis.

```python
plt.ylabel("Revenue (₹ Lakhs)")
```

labels the vertical axis.

```python
plt.show()
```

displays the chart.

### Day 3 Result

Score: 10/12 — 83%

---

## Day 4 Answers

### Answer 1

- `None` represents a missing or unknown value.
- `""` is an empty text string. It looks blank, but Pandas may not automatically treat it as missing.
- `0` is a real numerical value equal to zero, not automatically a missing value.

### Answer 2

`isna()` checks each cell for a missing value and returns `True` or `False`.

`sum()` counts the `True` values and gives the total number of missing values in each column.

### Answer 3

```python
df3["City"] = df3["City"].fillna("Unknown")
```

replaces missing values in the City column with `"Unknown"`.

We used `"Unknown"` because City is a text column and the actual city was not available.

### Answer 4

Salary is a numerical column, so `"Unknown"` would not be suitable.

A value of `0` means zero salary, not missing salary.

The median provides a central value based on the other salaries and is often safer than the average when values may contain unusually high or low amounts.

### Answer 5

A duplicate record is a complete row that appears more than once with the same values.

For practice, we copied the cleaned `df3` DataFrame and added a copy of its first row to create `df4`.

### Answer 6

```python
df4.duplicated()
```

returns a Boolean Series:

- `True` for duplicate rows
- `False` for non-duplicate rows

```python
df4.duplicated().sum()
```

counts the `True` values and returns the total number of duplicate rows.

### Answer 7

```python
drop_duplicates()
```

removes repeated rows from a DataFrame.

We used it to create `df4_clean` without duplicate employee records, so the same record would not be counted twice.

### Answer 8

```python
df4_clean.dtypes
```

shows the data type of every column.

```python
df4_clean["Salary"].astype(int)
```

converts the Salary column to an integer type.

```python
pd.to_datetime(df4_clean["Join_Date"])
```

converts the Join_Date column from text into a proper date-time type.

### Day 4 Result

Score: 14/16 — 87.5%

---

## Day 5 Answers

### Answer 1

Exploratory Data Analysis, or EDA, is the process of examining, summarizing, and understanding a dataset before drawing conclusions or making business decisions.

During EDA, we examine:

- Number of rows and columns
- Column names and data types
- Missing values and duplicates
- Average, minimum, maximum, and median values
- Patterns and trends
- Differences between groups
- Unusual or extreme values
- Limitations of the dataset

### Answer 2

```python
df4_clean.describe()
```

provides a statistical summary of numerical columns.

It can show:

- Count
- Mean
- Standard deviation
- Minimum value
- 25th percentile
- Median
- 75th percentile
- Maximum value

It also included summary information for `Join_Date` because it had been converted to a proper date type.

### Answer 3

The mean is the arithmetic average. It is calculated by adding all values and dividing the total by the number of values.

The median is the middle value after arranging the values in order.

In our salary data:

- Mean salary: 52,900
- Median salary: 52,500

The median can be more useful when the data contains unusually high or low values because it is less affected by extreme values.

### Answer 4

```python
df4_clean["Join_Date"].dt.year
```

extracts the year from the `Join_Date` column.

All five records returned:

```text
2023
```

### Answer 5

```python
df4_clean["Salary"].idxmax()
```

finds the index of the row containing the highest salary.

We used that index with `.loc`:

```python
df4_clean.loc[highest_salary_index, ["Employee", "Salary"]]
```

This identified:

```text
Employee: Arjan
Salary: 65000
```

### Answer 6

The earliest joining date was:

```text
2023-01-15
```

The latest joining date was:

```text
2023-05-12
```

The data covered approximately five months, from January to May 2023.

### Answer 7

The dataset was limited for analyzing a complete yearly trend because it covered only five months of data.

To analyze a complete calendar year, the remaining seven months would be needed. Data from multiple complete years would be even more useful for identifying seasonal and yearly patterns.

### Answer 8

The average salary was 52,900 and the median salary was 52,500. Arjan was the highest-paid employee with a salary of 65,000.

However, the analysis was based on only five employees, so it may not represent the wider organization. The data also covered only five months, from January to May 2023, which limits yearly and seasonal analysis.

### Day 5 Result

Score: 12/16 — 75%

### Important Corrections

- `describe()` provides statistical summaries; it does not show the DataFrame schema.
- Mean and median are different values.
- The median salary was 52,500.
- 55,000 was the 75th percentile.
- `idxmax()` finds the row index of the maximum value.
- A small sample size is also a limitation, not only a short date range.
---

## Day 6 Answers

### Answer 1

The objective was to analyze EV sales data using Python and Pandas.

The project examined regional revenue, units sold by vehicle model, revenue per unit, customer ratings by model, and sale dates.

### Answer 2

The dataset contained 10 rows and 7 columns.

- The 10 rows represented individual sales records.
- The 7 columns represented fields recorded for each sale.

Examples of columns include `Region`, `Vehicle_Model`, `Units_Sold`, and `Revenue`.

### Answer 3

`pd.to_datetime()` converted `Sale_Date` from text into a proper date type.

A text date is treated as ordinary characters and may not work correctly in date calculations. A proper date type can be sorted chronologically and used to extract years and months or calculate date differences.

### Answer 4

The results were:

- Total revenue: 4,020,000
- Total units sold: 130
- Average customer rating: 4.24

### Answer 5

The code grouped sales by region and calculated total revenue for each region.

Delhi generated the highest total revenue:

```text
1,450,000
```

This is equal to 14.5 lakhs.

### Answer 6

The code grouped sales by vehicle model and calculated total units sold for each model.

A1 sold the highest number of units:

```text
71 units
```

### Answer 7

```python
ev_df["Revenue"].idxmax()
```

finds the index of the row containing the highest individual sale.

```python
Region_Revenue.idxmax()
```

finds the index label with the highest value in the grouped regional revenue result.

The original DataFrame uses row numbers as index labels, while the grouped Series uses region names as index labels. Therefore, the second expression returns:

```text
Delhi
```

### Answer 8

The calculated column was created using:

```python
ev_df["Revenue_Per_Unit"] = (
    ev_df["Revenue"] / ev_df["Units_Sold"]
)
```

The formula was:

```text
Revenue per unit = Revenue ÷ Units Sold
```

B1 had the highest average revenue per unit at 35,000.

### Answer 9

The average customer ratings were:

- A1: 4.34
- B1: 4.25
- C1: approximately 4.07

A1 had the highest average rating, while C1 had the lowest.

### Answer 10

Delhi generated the highest revenue at 14.5 lakhs, while Sonipat generated the lowest revenue at 4.2 lakhs. The business should investigate whether Sonipat’s lower performance is related to vehicle demand, product availability, dealer performance, pricing, or promotional activity. After identifying the main cause, the business could consider targeted dealer support or promotional activity.

### Day 6 Result

Score: 17.5/20 — 87.5%

### Important corrections

- Average customer ratings were analyzed by vehicle model, not by region.
- Ten rows represented ten sales records, and seven columns represented seven fields.
- `Region_Revenue.idxmax()` returned a region name because region names were the Series index labels.
- A low-revenue result is a finding, not an explanation of its cause.
- Recommendations should follow investigation of the underlying factors.
