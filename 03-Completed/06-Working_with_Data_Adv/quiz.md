# 📝 Quiz: 06 - Working with Data (Advanced)

47 questions covering Pandas Series/DataFrames, loading/exploring data, indexing/selection, cleaning, column operations, sorting/filtering/searching, grouping and combining tables, and a "going further" bonus. Mix of multiple choice, true/false, code-tracing, and short answer.

Try every question on your own first — the Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Series and DataFrames

**1.** (Short Answer) What's the difference between a Pandas `Series` and a `DataFrame`?
A Series is a one-dimensional collection of labeled values. A DataFrame is a two-dimensional table with rows and columns.

**2.** (Code Tracing) What prints?
```python
s = pd.Series({'a': 1, 'b': 2})
print(s['a'])
```
1

**3.** (Short Answer) What does `df.shape` return?
df.shape returns a tuple containing the number of rows and columns. (rows and columns)

**4.** (Short Answer) If you add two `Series` together and one has a label the other doesn't, what happens at that label?
The result at that label will be NaN because there is no matching value in the other Series.

**5.** (Short Answer) You have a list of dictionaries, one per student (the way you stored records in Module 03b). What does `pd.DataFrame(that_list)` turn each dictionary into?
Each dictionary becomes one row in the DataFrame, and its keys become column names.

**6.** (Code Tracing) What prints?
```python
scores = pd.Series([70, 95, 88])
print(scores[scores > 80].tolist())
```
[95,88]

---

## Section B — Loading and Exploring Data

**7.** (Multiple Choice) Which method shows summary statistics (mean, std, min/max) for numeric columns?
A) `.head()`  B) `.columns`  C) `.describe()`  D) `.shape`
C) `.describe()`

**8.** (Short Answer) What's the difference between what `.head()` and `.info()` each tell you about a DataFrame?
.head() displays the first five rows by default. .info() displays the DataFrame's structure, column names, data types, non-null counts, and memory usage.

**9.** (Short Answer) How do you count how many missing values are in *each column* of a DataFrame?
df.isnull().sum()

**10.** (Short Answer) What do `df.duplicated().sum()` and `df['col'].value_counts(dropna=False)` each tell you?
df.duplicated().sum() counts exact duplicate rows beyond their first occurrence. and df['col'].value_counts(dropna=False) counts how often each unique value appears, including missing values.

**11.** (Short Answer) Titanic's `Age` column holds whole numbers, but its dtype is `float64`. Why?
Traditional NumPy integer columns cannot store NaN, so Pandas uses float64 when numeric data contains missing values. Additionally, the Titanic dataset can contain fractional ages.
---

## Section C — Indexing and Selection

**12.** (Short Answer) What's the difference between `.loc[]` and `.iloc[]`?
.loc[] selects rows and columns using labels, while .iloc[] selects them using integer positions.

**13.** (Short Answer) Is `df.loc[0:4]` inclusive or exclusive of row `4`? What about `df.iloc[0:4]` and position `4`?
df.loc[0:4] Labels 0 through 4 Includes 4 
df.iloc[0:4]	Positions 0 through 3	do not includes 4

**14.** (Short Answer) What symbols does Pandas require for combining conditions when filtering a DataFrame (instead of the `and`/`or` keywords)?
&	AND 
\|	OR
~	NOT

**15.** (Short Answer) What does `df[df['Age'] < 10]` return?
It returns all rows where the passenger's age is less than 10.

**16.** (Short Answer) Rewrite `df[(df['Embarked'] == 'C') | (df['Embarked'] == 'Q')]` using `.isin()`. Does `df['Age'].between(13, 19)` include ages 13 and 19?
df[df['Embarked'].isin(['C', 'Q'])]

**17.** (Multiple Choice) Which one returns a `DataFrame` rather than a `Series`?
A) `df['Age']`  B) `df[['Age']]`  C) `df.Age`  D) `df.loc[0]`
B) `df[['Age']]`

**18.** (Short Answer) After `by_id = df.set_index('PassengerId')`, what does `by_id.loc[2]` select, and how is that different from `df.loc[2]`?
by_id.loc[2] selects the passenger whose PassengerId is 2. In contrast, df.loc[2] selects the row with the original index label 2, normally the third row with a default index.

**19.** (Code Tracing) After `by_id = titanic.set_index('PassengerId')`, do `by_id.loc[3]` and `by_id.iloc[3]` select the same passenger? Why or why not?
No, assuming the original Titanic dataset is ordered by passenger ID.
by_id.loc[3] selects PassengerId 3, while by_id.iloc[3] selects the fourth row, which is PassengerId 4 in that ordering.

**20.** (Short Answer) Write a filter for passengers who did **not** board at Southampton (`'S'`), using `~` and `.isin()`.
df[~df['Embarked'].isin(['S'])]
The ~ symbol reverses the Boolean condition. This also includes rows whose boarding port is missing.

**21.** (Short Answer) What's wrong with `df[df['Age'] < 10]['child'] = True`, and what should you write instead?
df.loc[df['Age'] < 10, 'child'] = True

---

## Section D — Cleaning

**22.** (Short Answer) What's the difference between `.dropna()` and `.fillna()`?
.dropna() removes rows or columns containing missing values. .fillna() replaces missing values with a specified value.

**23.** (Short Answer) What does `pd.to_numeric(col, errors='coerce')` do to a value like `'ninety'` in that column?
The value 'ninety' becomes NaN because it cannot be converted into a number.

**24.** (True/False) `NaN` and an empty string `""` are always treated identically by `.isnull()`.
False

**25.** (Short Answer) Two rows have the same `order_id` but different `amount`s. Does `df.drop_duplicates()` remove one of them? What would you write to keep only the last row for each `order_id`?
No. The rows have different amounts, so they are not exact duplicates. To keep the last row for each order ID:
```python
df.drop_duplicates(
    subset=['order_id'],
    keep='last'
)
```

**26.** (Short Answer) A survey stores missing ages as `-1`. Why is that a problem for `df['age'].mean()`, and how do you fix it?
Pandas treats -1 as a real age, which incorrectly lowers the average age. Replace it with NaN.
```python
df['age'] = df['age'].replace(-1, float('nan'))
```

**27.** (Short Answer) A date column holds `'2022-01-01'`, `'2022/03/01'`, and `'April 5, 2022'`. Why can `pd.to_datetime(col, errors='coerce')` turn two perfectly valid dates into `NaT`, and how do you fix it?
Pandas may infer the date format from the first value and fail to convert dates written in different formats.
Using format='mixed' to support multiple date formats.
```python
pd.to_datetime(
    col,
    errors='coerce',
    format='mixed'
)
```

**28.** (Short Answer) Why does `.astype('int64')` fail on a column with missing values, while `.astype('Int64')` works?
Lowercase int64 cannot store missing values. Uppercase Int64 is Pandas' nullable integer type, which supports missing values using pd.NA.

**29.** (Short Answer) Before deleting rows with a repeated `order_id`, why would you look at `df[df.duplicated(subset=['order_id'], keep=False)]` first?
We should inspect repeated order IDs before deleting them because they may contain different information, corrections, or valid transactions. This helps us decide which row should be kept instead of deleting important data.

---

## Section E — Column Operations, Sorting, Filtering, and Searching

**30.** (Short Answer) How do you create a new column that's the sum of two existing numeric columns?
df['total'] = df['column1'] + df['column2']

**31.** (Short Answer) What does `.apply()` do that you could also do with a `for` loop over rows — and why is `.apply()` usually preferred?
.apply() applies a function to each value or row without manually writing a for loop. It is often cleaner and more convenient, although vectorized operations are generally faster than .apply()

**32.** (Short Answer) What does `ascending=False` do inside `df.sort_values(by='score', ascending=False)`?
ascending=False sorts the scores from highest to lowest.

**33.** (Short Answer) What's the main advantage of `.query()` over bracket-based boolean filtering (`df[df['col'] > 5]`)?
.query() makes complex filtering conditions easier to read and write because it uses a string expression without repeatedly writing DataFrame and column brackets.

**34.** (Code Tracing) `bonus` is a brand-new column. What value do the rows with `score >= 80` get in it?
```python
df.loc[df['score'] < 80, 'bonus'] = 5
```
Rows with scores greater than or equal to 80 receive NaN because no value was assigned to them.

**35.** (Short Answer) To compute `price * qty` for every row, why should you write `df['price'] * df['qty']` instead of looping with `.iterrows()`? When *is* a loop (preferably `.itertuples()`) the right tool?
Whole-column multiplication is vectorized, which is generally faster and simpler than processing each row with .iterrows().
df['revenue'] = df['price'] * df['qty']
A loop is useful when processing requires complex row-specific logic, external operations, or actions that depend on previous rows. .itertuples() is generally faster than .iterrows().

**36.** (Short Answer) What do `case=False` and `na=False` each do in `df['name'].str.contains('an', case=False, na=False)`?
case=False makes the search case-insensitive.
na=False treats missing values as non-matches.

**37.** (Code Tracing) A student has `math = 95` and `average = 91`. What is their `award` after these three lines, and what would it be if the last two lines were swapped?
```python
df['award'] = 'None'
df.loc[df['average'] >= 85, 'award'] = 'Honor Roll'
df.loc[df['math'] >= 90, 'award'] = 'Math Star'
```
Original order :
Math Star
If the last two lines are swapped:
Honor Roll
Both conditions are true, so the last matching assignment overwrites the previous value.

**38.** (Short Answer) What does `pd.cut(df['score'], bins=[0, 70, 90, 101], labels=['Low', 'Mid', 'High'], right=False)` do, and why is it usually better than `.apply()` with an `if`/`elif` function for the same job?
pd.cut() is generally faster and easier to read than writing an .apply() function with multiple if and elif conditions.

**39.** (Short Answer) What's the difference between `df.query('math_score >= minimum')` and `df.query('math_score >= @minimum')`?
Without @, .query() treats minimum as a DataFrame column name. With @, it uses a Python variable defined outside the query.

**40.** (Code Tracing) What does each line return, and why are they different?
```python
books = pd.Series(['C++ Primer', 'C Programming'])
books.str.contains('C++').tolist()
books.str.contains('C++', regex=False).tolist()
```
books.str.contains('C++').tolist() output is [True, True]
books.str.contains('C++', regex=False).tolist() output is [True, False]

By default, .str.contains() treats the pattern as a regular expression. In modern Python, C++ is interpreted as a regex pattern matching one or more C characters using a possessive quantifier.
regex=False searches for the literal text C++.
Note: Older Python versions before 3.11 may raise a regular expression error for the first expression.

---

## Section F — Grouping and Combining

**41.** (Code Tracing) What does this return?
```python
df = pd.DataFrame({'team': ['A', 'B', 'A', 'B'], 'points': [10, 4, 20, 6]})
df.groupby('team')['points'].mean()
```
team
A    15.0
B     5.0
Name: points, dtype: float64

**42.** (Short Answer) Write a `groupby` with `.agg()` that gives, for each `team`, the number of rows and the total `points`, as columns named `games` and `total`.
```python
df.groupby('team').agg(
    games=('points', 'size'),
    total=('points', 'sum')
)
```

**43.** (Short Answer) When would you use `pd.concat()` instead of `.merge()`? What does `ignore_index=True` do?
pd.concat() combines DataFrames by stacking rows or columns. .merge() joins DataFrames using matching keys.
ignore_index=True creates new consecutive index labels starting from zero along the concatenation axis.

**44.** (Short Answer) In `orders.merge(prices, on='product_id', how='left')`, what happens to an order whose `product_id` isn't in `prices`? What would `how='inner'` do instead? And why does a merge on state codes fail when one table uses `'tx'` and the other uses `'TX'`?
A left merge keeps the order even if its product_id does not exist in the prices table. The missing price information becomes NaN.
An inner merge removes orders without matching product IDs.
State codes 'tx' and 'TX' do not match because string comparisons are case-sensitive. Standardize both columns before merging.

**45.** (Short Answer) In Titanic, `groupby('Pclass').size()` gives 216 for 1st class, but `groupby('Pclass')['Age'].count()` gives 186. Why are they different?
.size() counts every row in the group, while .count() counts only non-missing values in the selected column.

**46.** (Short Answer) `purchases` has 6 rows. After `purchases.merge(buyers, on='buyer_id', how='left')`, it has 8. What probably happened, and how can `validate=` protect you?
The buyers table probably contains duplicate buyer_id values that match purchases. This causes some purchase rows to appear multiple times after merging Using validate='many_to_one' to ensure that every buyer ID appears only once in the buyers table.

---

## Section G — Going Further (Bonus)

**47.** (Short Answer) What do the `usecols` and `nrows` arguments to `pd.read_csv()` do, and when would you reach for them?
usecols loads only specified columns, while nrows limits the number of rows loaded from a CSV file.  They are useful when working with large datasets because they reduce memory usage and loading time.

