# 📝 Worksheet: 06 - Working with Data (Advanced)

Use this worksheet to reinforce Pandas Series/DataFrames and the core data-wrangling workflow: load, explore, select, clean, transform, sort/filter/search, group, and combine. Each section ends with an **🤖 Explain It** prompt — write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🐼 Section 1: Series and DataFrames

1. What's the difference between a Pandas `Series` and a `DataFrame`? How does a list of dictionaries (from Module 03) turn into one?  
   `Answer:` `A Series is a one-dimensional collection of labeled values, while a DataFrame is a two-dimensional table with rows and columns. When a list of dictionaries is converted into a DataFrame, each dictionary becomes a row and its keys become column names.`

2. If you add two `Series` together and a label appears in only one of them, what value do you get at that label, and why?  
   `Answer:` `We get NaN because Pandas matches values using their labels. If a label is missing from one Series, there is no matching value to add.`

---

### ✏️ Task: Series Basics

```python
# Create a Series from a dictionary mapping 4 of your classes to your grade in each.
# Print the Series, then print the average of all grades (hint: .mean()).
import pandas as pd

grades = pd.Series({
    'Data Structures': 90,
    'Data Science': 95,
    'Physical Geology': 85,
    '2D Design': 92
})

print(grades)
print('Average grade:', grades.mean())
```

### 🤖 Explain It

In your own words: how is a Pandas `Series` similar to a Python dictionary, and how is it similar to a list? What does it borrow from each?
A Series is similar to a dictionary because each value has a label, like a dictionary key. It is similar to a list because it stores an ordered collection of values that can be accessed by position. It combines labeled access with ordered data.

---

## 📂 Section 2: Loading and Exploring

3. What does `df.info()` tell you that `df.describe()` doesn't?  
   `Answer:` `df.info() shows column names, data types, non-null counts, and memory usage. df.describe() mainly shows statistical information such as mean, minimum, maximum, and standard deviation.`

4. If `df.isnull().sum()` shows `Age: 177`, what does that number mean?  
   `Answer:` `It means that 177 rows have missing values in the Age column.`

5. In `titanic.csv`, what does **one row** represent, and which column identifies each row?  
   `Answer:` `Each row represents one passenger on the Titanic. The PassengerId column uniquely identifies each passenger.`

---

### ✏️ Task: First Look at a Dataset

```python
# Load pokemon.csv.
# Print its shape, its columns, and .describe() for just the numeric columns.
# Which column has the most missing values, if any?
pokemon = pd.read_csv('pokemon.csv')

print('Shape:')
print(pokemon.shape)

print('\nColumns:')
print(pokemon.columns.tolist())

print('\nNumeric summary:')
print(pokemon.select_dtypes(include='number').describe())

print('\nMissing values:')
print(pokemon.isnull().sum())

missing = pokemon.isnull().sum()

if missing.max() > 0:
    print('Column with most missing values:', missing.idxmax())
    print('Missing values:', missing.max())
else:
    print('No missing values')
```

### 🤖 Explain It

In your own words: why is it worth running `.info()` and `.isnull().sum()` on a dataset *before* you start analyzing it, rather than jumping straight to the questions you actually care about?
It is important to check the dataset before analyzing it because some values may be missing or stored using the wrong data type. Using .info() and .isnull().sum() helps identify these problems early and prevents incorrect results.
---

## 🎯 Section 3: Indexing and Selection

6. Rewrite this using `.loc[]` instead of bracket + `.iloc[]` mixed together — or explain why you can't mix them the way it's written:
```python
df.iloc[df['Age'] < 10]  # this is actually broken — why?
```
   `Answer:` `.iloc[] uses integer positions, while the condition creates a labeled Boolean Series. We should use .loc[] instead.`
```python
df.iloc[df['Age'] < 10]  # this is actually broken — why?
```
7. What's wrong with `df[df['Age'] < 10 and df['Fare'] > 100]`, and how would you fix it?  
   `Answer:` `Python's and cannot compare entire Pandas Series element by element. We must use & and put each condition inside parentheses.`
```python
df[(df['Age'] < 10) & (df['Fare'] > 100)]
```

8. Rewrite `df[(df['Pclass'] == 1) | (df['Pclass'] == 2)]` with `.isin()`. Why is `.isin()` easier to read when there are five values to match instead of two?  
   `Answer:` `df[df['Pclass'].isin([1, 2])]` 
   `.isin() is easier to read because we can put all matching values into one list instead of writing multiple conditions with |.`

---

### ✏️ Task: Titanic Slicing

```python
# Using titanic.csv:
# 1. Select passengers in 3rd class (Pclass == 3) who survived (Survived == 1).
# 2. Of those, show only the Name, Age, and Fare columns.
# 3. Sort the result by Fare, descending.
titanic = pd.read_csv('titanic.csv')

result = titanic.loc[
    (titanic['Pclass'] == 3) &
    (titanic['Survived'] == 1),
    ['Name', 'Age', 'Fare']
]

result = result.sort_values('Fare', ascending=False)

print(result)
# Select the first five passengers using iloc
print(titanic.iloc[:5])
```

### 🤖 Explain It

In your own words: why does `df.iloc[df['Age'] < 10]` not work, when `df.loc[df['Age'] < 10]` and `df[df['Age'] < 10]` both do?
`.iloc[] selects rows using integer positions or positional Boolean arrays. The condition df['Age'] < 10 creates a Boolean Series with index labels. Both .loc[] and regular bracket filtering support this type of condition.`

---

## 🧼 Section 4: Cleaning

9. If a column has the values `['25', 'thirty', '35']`, what happens when you run `pd.to_numeric(col, errors='coerce')` on it?  
   `Answer:` `The values '25' and '35' are converted into numbers, while 'thirty' becomes NaN because it cannot be converted into a number.`

10. When would you choose `.dropna()` over `.fillna()`, and vice versa?  
   `Answer:` `I would use .dropna() when missing information is essential and the row cannot be used without it. I would use .fillna() when the row is still useful and the missing value can be replaced with a reasonable value or label.`

11. A survey stores missing ages as `-1`. Why is that *worse* for analysis than a blank (`NaN`), and what one-line fix turns them into real missing values?  
   `Answer:` `Pandas treats -1 as a real number, which can affect calculations such as the average age. Replacing it with a missing value prevents incorrect calculations.`
   `df['Age'] = df['Age'].replace(-1, float('nan'))`

12. Two rows share an `order_id` but have different amounts. Will `df.drop_duplicates()` remove one? What argument makes it compare only `order_id`?  
   `Answer:` `No, because the entire rows are not identical. We can use the subset argument to compare only the order_id column.`
   `df = df.drop_duplicates(subset=['order_id'])`

---

### ✏️ Task: Clean a Column

```python
# Using ufo.csv:
# 1. Check .isnull().sum() for the whole dataset.
# 2. Pick the column with the most missing values.
# 3. Decide (and justify in a comment) whether dropping or filling makes more
#    sense for that specific column, then do it.
ufo = pd.read_csv('ufo.csv')

print('Missing values:')
print(ufo.isnull().sum())

missing_column = ufo.isnull().sum().idxmax()

print('Column with most missing values:', missing_column)

# Keep the sightings instead of deleting entire rows.
# If the missing column contains text categories,
# replace missing values with Unknown.

if ufo[missing_column].isnull().sum() > 0:

    if pd.api.types.is_numeric_dtype(ufo[missing_column]):
        # Drop rows if the selected numeric field is required.
        ufo = ufo.dropna(subset=[missing_column])
    else:
        ufo[missing_column] = ufo[missing_column].fillna('Unknown')

print('\nMissing values after cleaning:')
print(ufo.isnull().sum())
```

### 🤖 Explain It

In your own words: why might dropping rows with missing data be a bad idea if a large fraction of your dataset has at least one missing value somewhere?
Dropping rows with missing values can remove a large amount of useful information. Even if one column is missing, the other columns may still contain important data. Filling missing values when appropriate allows us to keep more records for analysis.

---

## 🧱 Section 5: Column Operations, Sorting, and Filtering

13. What's the difference between `df.rename(columns={'a': 'b'})` and `df.columns = ['b', 'c', 'd']`?  
   `Answer:` `.rename() changes specific column names without changing the others. Assigning a list to df.columns replaces all column names, and the list must have the same length as the number of columns.`

14. Rewrite this bracket-filter as a `.query()` call:
```python
df[(df['math_score'] >= 80) & (df['science_score'] >= 80)]
```
   `Answer:` `df.query('math_score >= 80 and science_score >= 80')`

15. If `status` is a brand-new column, what do the rows with `score >= 70` contain after `df.loc[df['score'] < 70, 'status'] = 'review'`? How do you give every row a default first?  
   `Answer:` `Rows with scores of 70 or higher contain missing values because only rows with scores below 70 were assigned a value. We can give every row a default value first.`

---

### ✏️ Task: Build a Feature

```python
# Using students.csv:
# 1. Create a "total_score" column (math + science).
# 2. Sort by total_score, descending.
# 3. Print just the top 3 students' first_name and total_score.
students = pd.read_csv('students.csv')

students['total_score'] = (
    students['math_score'] + students['science_score']
)

top_students = students.sort_values(
    'total_score',
    ascending=False
)

print(top_students[['first_name', 'total_score']].head(3))
```

### ✏️ Task: Loop vs. Vectorized

```python
# Using students.csv:
# 1. Build a list of each student's total score with an .itertuples() loop.
# 2. Compute the same totals with one whole-column expression.
# 3. Confirm they match, then use %timeit to compare the two.
# Loop method
loop_totals = []

for student in students.itertuples():
    total = student.math_score + student.science_score
    loop_totals.append(total)

print(loop_totals)

# Vectorized method
vectorized_totals = (
    students['math_score'] + students['science_score']
)

print(vectorized_totals.tolist())

# Confirm both methods match
print(
    'Same results:',
    loop_totals == vectorized_totals.tolist()
)

```

### 🤖 Explain It

In your own words: what does "feature engineering" mean in the context of `total_score` or `average_score` — why create a new column instead of just computing the value fresh every time you need it?
Feature engineering means creating new useful columns from existing data. For example, adding math and science scores creates a total_score column. This makes the total easier to reuse for sorting, filtering, and analyzing students without calculating it again every time.

---

## 🧩 Section 6: Grouping and Combining

16. Describe the three steps of `df.groupby('Pclass')['Survived'].mean()` (split, apply, combine) in plain words. What does the result tell you?  
   `Answer:` `Split: Divide passengers into groups based on their passenger class.` 
   `Apply: Calculate the average of the Survived column for each group.`
   `Combine: Put the results together into one Series showing the survival rate for each class.`

17. What's the difference between `pd.concat()` and `.merge()`, and between a `'left'` and an `'inner'` merge?  
   `Answer:` `pd.concat() combines DataFrames by stacking rows or columns. .merge() combines DataFrames using matching values in a common column. A left merge keeps all rows from the left table, while an inner merge keeps only rows that match in both tables.`

---

### ✏️ Task: Survival by Group

```python
# Using titanic.csv:
# 1. Find the survival rate by Pclass, then by Pclass AND Sex together.
# 2. Use .agg() to show, per Embarked port: passengers, average Fare, survival rate.
# 3. .reset_index() the result and sort it by survival rate, highest first.
titanic = pd.read_csv('titanic.csv')

# 1. Survival rate by passenger class
print('Survival rate by class:')
print(titanic.groupby('Pclass')['Survived'].mean())

# Survival rate by class and sex
print('\nSurvival rate by class and sex:')
print(
    titanic.groupby(['Pclass', 'Sex'])['Survived'].mean()
)

# 2. Summary by Embarked port
port_summary = titanic.groupby('Embarked').agg(
    passengers=('PassengerId', 'count'),
    average_fare=('Fare', 'mean'),
    survival_rate=('Survived', 'mean')
).round(2)

# 3. Reset index and sort
port_summary = (
    port_summary
    .reset_index()
    .sort_values('survival_rate', ascending=False)
)

print(port_summary)
```

### ✏️ Task: Join Two Tables

```python
# Build a table of 5 students (student_id, name) and a table of 4 grades
# (student_id, grade), where one student has no grade.
# Merge them with how='left' and with how='inner'. How many rows does each give, and why?
students = pd.DataFrame([
    {'student_id': 1, 'name': 'Alex'},
    {'student_id': 2, 'name': 'John'},
    {'student_id': 3, 'name': 'Sara'},
    {'student_id': 4, 'name': 'Emma'},
    {'student_id': 5, 'name': 'David'}
])

grades = pd.DataFrame([
    {'student_id': 1, 'grade': 90},
    {'student_id': 2, 'grade': 85},
    {'student_id': 3, 'grade': 95},
    {'student_id': 4, 'grade': 88}
])

left_result = students.merge(
    grades,
    on='student_id',
    how='left'
)

inner_result = students.merge(
    grades,
    on='student_id',
    how='inner'
)

print('Left merge:')
print(left_result)
print('Rows:', len(left_result))

print('\nInner merge:')
print(inner_result)
print('Rows:', len(inner_result))
```

### 🤖 Explain It

In your own words: when you merge UFO sightings (state codes like `'tx'`) with populations (codes like `'TX'`), every state fails to match at first. Why, and what does that teach you about checking keys *before* you join?
The state codes do not match because lowercase and uppercase letters are treated differently. For example, 'tx' and 'TX' are different strings. Before merging, we should standardize the keys in both tables so that matching values use the same format.

---

## 🧾 Submit Checklist

- [x] I created a `Series` and a `DataFrame` from Python containers (a dictionary or a list of dictionaries).
- [x] I loaded a local CSV into a DataFrame and inspected it with `.info()` and `.describe()`.
- [x] I used both `.loc[]` and `.iloc[]` at least once each.
- [x] I filtered a DataFrame using a compound condition (`&` or `|`).
- [x] I cleaned at least one column with `.fillna()`, `.dropna()`, or `pd.to_numeric()`.
- [x] I created a new column and sorted by it.
- [x] I removed duplicate rows or replaced a placeholder value with `NaN`.
- [x] I filtered with `.isin()`, `.between()`, or `.str.contains()`.
- [x] I used a whole-column (vectorized) calculation instead of a row-by-row loop.
- [x] I summarized groups with `groupby()` (and `.agg()`), and combined tables with `pd.concat()` or `.merge()`.
- [x] I completed the "Explain It" prompts in my own words.
