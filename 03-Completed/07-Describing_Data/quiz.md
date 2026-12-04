# 📝 Quiz: 07 - Describing Data

36 questions covering types of data, center and spread, shape and outliers, comparing groups, and relationships and correlation. Mix of multiple choice, true/false, code-tracing, and short answer.

Try every question on your own first. The Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Types of Data

**1.** (Short Answer) What's the difference between a column's **dtype** and its **measurement scale**?
A dtype describes how Pandas stores data, while a measurement scale describes what the data actually means.

**2.** (Multiple Choice) Titanic's `Pclass` is stored as `1`, `2`, `3`. Its measurement scale is:
A) Nominal  B) Ordinal  C) Interval  D) Ratio
B) Ordinal

**3.** (Multiple Choice) Which scale has a true zero that means "none of it"?
A) Nominal  B) Ordinal  C) Interval  D) Ratio
D) Ratio

**4.** (True/False) Temperature in °C is ratio data, because 20°C is twice 10°C.
False

**5.** (Short Answer) Is "number of siblings aboard" discrete or continuous? How can you tell?
Discrete, because siblings are counted in whole numbers. You cannot have 2.5 siblings.

**6.** (Code Tracing) What prints?
```python
s = pd.Series([True, False, True, True])
print(s.mean())
```
0.75

**7.** (Short Answer) Why is `titanic['PassengerId'].mean()` meaningless, even though pandas computes it without complaint?
PassengerId is an identifier, not a numerical measurement. Calculating its average has no meaningful interpretation.

**8.** (Short Answer) What does `ordered=True` in `pd.CategoricalDtype([...], ordered=True)` let you do that a plain `str` column can't?
ordered=True allows Pandas to compare, sort, and rank categories according to a defined order instead of alphabetical order.

---

## Section B — Center and Spread

**9.** (Short Answer) Which is more robust to outliers, the mean or the median? Why?
The median is more robust because extreme values do not strongly affect the middle position.

**10.** (Code Tracing) What prints?
```python
s = pd.Series([2, 4, 4, 6, 100])
print(s.median(), s.mode()[0])
```
4.0 4

**11.** (Short Answer) A column's mean is much larger than its median. What does that suggest?
It suggests that the data is likely right-skewed, with large values pulling the mean upward.

**12.** (Multiple Choice) `pd.Series(data).std()` and `np.std(data)` give slightly different answers because:
A) NumPy rounds  B) pandas skips NaN  C) they use different default `ddof`  D) one is variance
C) they use different default `ddof`

**13.** (Short Answer) What's the IQR, and how do you compute it in pandas?
IQR is the difference between the 75th and 25th percentiles. It measures the spread of the middle 50% of the data.

**14.** (Short Answer) In `.describe()`, a column's `count` is 714 but the DataFrame has 891 rows. What does that tell you?
There are 714 non-missing values and 177 missing values in that column.

**15.** (Short Answer) You fill 177 missing ages with the median age. What happens to the standard deviation, and why?
The standard deviation decreases because filling missing values with the median adds values near the center, reducing the spread.

**16.** (Short Answer) Which spread statistic pairs naturally with the median, and which with the mean?
IQR pairs with the median, while standard deviation pairs with the mean.

---

## Section C — Shape and Outliers

**17.** (Multiple Choice) A column with `.skew()` of 4.8 is:
A) roughly symmetric  B) strongly left-skewed  C) strongly right-skewed  D) heavy-tailed but symmetric
C) strongly right-skewed

**18.** (Short Answer) Write the formulas for the lower and upper fences of the 1.5 × IQR rule.
```python
lower = Q1 - 1.5 * IQR
upper = Q3 + 1.5 * IQR
```

**19.** (Short Answer) On Titanic fares, the IQR rule flags 116 values but the |z| > 3 rule flags only 20. Why are z-scores less sensitive on a skewed column?
Extreme values increase the mean and standard deviation, making fewer values appear extreme using z-scores. The IQR rule uses quartiles, which are less affected by outliers.

**20.** (True/False) Any value flagged as an outlier should be removed before analysis.
False

**21.** (Short Answer) Name two things you can do with a real-but-extreme value instead of deleting it.
Apply a log transformation or cap extreme values at a selected percentile.

**22.** (Short Answer) Why can a value be an outlier within its group but not in the whole dataset (or the other way around)?
Different groups have different distributions and ranges. A value may be normal in the entire dataset but unusual within its own group, or vice versa.

---

## Section D — Comparing Groups

**23.** (Short Answer) More 3rd-class passengers survived than 2nd-class passengers, but 3rd class had the lower survival rate. How can both be true?
Third class had more passengers overall. Therefore, it could have more survivors while still having a lower percentage of survivors.

**24.** (Code Tracing) What does this compute?
```python
titanic.groupby('Sex')['Survived'].mean()
```
It calculates the survival rate for each sex by taking the mean of the Survived column.

**25.** (Multiple Choice) In `pd.crosstab(df['class'], df['Sex'], normalize='index')`, what adds up to 100%?
A) each row  B) each column  C) the whole table  D) nothing; it's counts
A) each row

**26.** (Short Answer) What's the difference between what `pd.crosstab()` and `pivot_table()` compute?
pd.crosstab() normally counts combinations of categories, while pivot_table() calculates statistics such as mean, median, or sum for combinations of groups.

**27.** (Short Answer) Why should a group summary always include the group's size?
Group size helps us judge how reliable a result is. Small groups can produce extreme rates because a few values have a large effect.

**28.** (Short Answer) Cherbourg passengers survived at a higher rate than other ports. Explain how ticket class could be a **confounder** here.
Cherbourg had more first-class passengers, who generally had higher survival rates. Therefore, passenger class may explain part of the relationship between boarding port and survival.

**29.** (Short Answer) What does `observed=True` do in a `groupby` on a categorical column?
observed=True includes only categorical groups that actually appear in the dataset.
---

## Section E — Relationships and Correlation

**30.** (Short Answer) Why is covariance hard to interpret on its own, and how does correlation fix that?
Covariance depends on the units of measurement, making its magnitude difficult to interpret. Correlation standardizes it to a value between -1 and 1.

**31.** (Multiple Choice) r = −0.85 means:
A) a weak negative linear relationship  B) a strong negative linear relationship  C) 85% of y is caused by x  D) no relationship
B) a strong negative linear relationship

**32.** (Short Answer) Give two situations where Spearman is a better choice than Pearson.
Spearman is better for ordinal data and curved relationships that consistently increase or decrease. It is also less sensitive to extreme outliers.

**33.** (True/False) If r = 0, the two columns have no relationship at all.
False

**34.** (Short Answer) Name three explanations for a correlation besides "A causes B."
Reverse causation (B causes A), a confounding variable, and coincidence.

**35.** (Short Answer) What is Anscombe's quartet, and what lesson does it teach?
Anscombe's quartet consists of four datasets with nearly identical summary statistics and correlations but very different patterns. It teaches us to visualize data instead of relying only on summary statistics.

**36.** (Short Answer) In the penguins data, bill length and depth correlate at −0.24 overall but +0.39 to +0.65 within each species. What's this called, and what causes it here?
This is called Simpson's paradox. Different penguin species have different bill shapes. Combining the species creates a negative correlation, even though each species has a positive correlation individually. Species is the confounding variable.

