# 📝 Worksheet: 07 - Describing Data

Use this worksheet to reinforce the descriptive workflow: what each column means, what's typical, how much it varies, what's unusual, how groups differ, and which columns move together. Each section ends with an **🤖 Explain It** prompt. Write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🏷️ Section 1: Types of Data

1. Classify each as nominal, ordinal, interval, or ratio: `zip code`, `t-shirt size (S/M/L/XL)`, `year of birth`, `monthly rent`.  
   `Answer:` `Zip code: Nominal. T-shirt size: Ordinal. Year of birth: Interval. Monthly rent: Ratio.`

2. A column has dtype `int64` and only 4 distinct values. Name two things it might really be, and how you'd decide.  
   `Answer:` `It could be a customer rating or a count of family members. I would check what the values represent to determine the measurement scale.`

---

### ✏️ Task: Record the Meaning

```python
# Using titanic.csv:
# 1. Convert Embarked to 'category' and map C/Q/S to 'Cherbourg'/'Queenstown'/'Southampton'.
# 2. Create an ordered 'class' column (3rd < 2nd < 1st).
# 3. Print the share of passengers above 3rd class, using a comparison on 'class'.
import pandas as pd
import numpy as np

titanic = pd.read_csv('titanic.csv')

titanic['Embarked'] = titanic['Embarked'].map({
    'C': 'Cherbourg',
    'Q': 'Queenstown',
    'S': 'Southampton'
}).astype('category')

order = pd.CategoricalDtype(
    ['3rd', '2nd', '1st'], ordered=True
)

titanic['class'] = titanic['Pclass'].map({
    1: '1st', 2: '2nd', 3: '3rd'
}).astype(order)

print(f"Share above 3rd class: {(titanic['class'] > '3rd').mean():.2%}")
```

### 🤖 Explain It

In your own words: why does it matter whether a variable is nominal or ordinal before you compute anything with it? What could go wrong if you averaged an ordinal column's codes?
Nominal data has no order, while ordinal data has a meaningful order. Averaging ordinal codes can be misleading because the gaps between categories may not be equal.

---

## 🎯 Section 2: Center and Spread

3. Why is the median usually reported for house prices instead of the mean?  
   `Answer:` `The median is less affected by extremely expensive houses and better represents a typical house price.`

4. You compute a standard deviation with pandas and get 14.53, and a classmate uses NumPy and gets 14.52. Who's wrong?  
   `Answer:` `Neither is wrong. Pandas uses ddof=1, while NumPy uses ddof=0. They give the same result when the same data and ddof are used.`

---

### ✏️ Task: Compare Center and Spread

```python
# Using pokemon.csv:
# For Attack, print the mean, median, std, and IQR.
# Then do the same for Legendary Pokémon only.
# Which group is more spread out, by std and by IQR? Do the two measures agree?
poke = pd.read_csv('pokemon.csv')

attack = poke['Attack']
legendary = poke.loc[poke['Legendary'], 'Attack']

for name, s in [('All', attack), ('Legendary', legendary)]:
    print(name)
    print('Mean:', s.mean())
    print('Median:', s.median())
    print('Std:', s.std())
    print('IQR:', s.quantile(0.75) - s.quantile(0.25))

print('More spread by std:',
      'All' if attack.std() > legendary.std() else 'Legendary')

all_iqr = attack.quantile(0.75) - attack.quantile(0.25)
leg_iqr = legendary.quantile(0.75) - legendary.quantile(0.25)

print('More spread by IQR:',
      'All' if all_iqr > leg_iqr else 'Legendary')
```

### 🤖 Explain It

In your own words: two classes have the same average exam score, but very different standard deviations. Describe what being a student in each class might be like.
A class with a smaller standard deviation has students with similar scores. A class with a larger standard deviation has students with more varied scores, even though both classes have the same average.

---

## 📐 Section 3: Shape and Outliers

5. A column has mean 50, median 38, and `.skew()` of 2.1. Describe its shape.  
   `Answer:` `The data is strongly right-skewed because the mean is higher than the median and the skewness is 2.1.`

6. Name one situation where you **should** remove an outlier, and one where you shouldn't.  
   `Answer:` `I would remove an incorrect value, such as an age of 250. I would keep a real extreme value, such as an expensive Titanic ticket.`

---

### ✏️ Task: Outlier Report

```python
# Using penguins.csv (drop the 2 rows with no measurements first):
# 1. Write or copy iqr_fences(series, k=1.5).
# 2. Count outliers in body_mass_g overall, then within each species.
# 3. Print the flagged rows. Are any of them impossible values?
penguins = pd.read_csv('penguins.csv')

clean = penguins.dropna(subset=[
    'bill_length_mm', 'bill_depth_mm',
    'flipper_length_mm', 'body_mass_g'
])

def iqr_fences(series, k=1.5):
    q1 = series.quantile(0.25)
    q3 = series.quantile(0.75)
    iqr = q3 - q1
    return q1 - k * iqr, q3 + k * iqr

low, high = iqr_fences(clean['body_mass_g'])

flagged = clean[
    (clean['body_mass_g'] < low) |
    (clean['body_mass_g'] > high)
]

print('Overall outliers:', len(flagged))
print(flagged)

for species, group in clean.groupby('species'):
    low, high = iqr_fences(group['body_mass_g'])

    flagged = group[
        (group['body_mass_g'] < low) |
        (group['body_mass_g'] > high)
    ]

    print(species, 'Outliers:', len(flagged))
    print(flagged)
```

### 🤖 Explain It

In your own words: explain to a classmate why "outlier" and "error" aren't the same thing, using an example from the Titanic fares.
An outlier is an unusual value, not necessarily an error. Some Titanic passengers paid very expensive fares, but those fares were real and should not be removed just because they were unusual.

---

## 👥 Section 4: Comparing Groups

7. When should you compare groups with counts, and when with rates?  
   `Answer:` `Counts compare the total number of events. Rates are better when groups have different sizes because they compare proportions.`

8. What's the difference between `normalize='index'` and `normalize='columns'` in `pd.crosstab()`? Write a question each one answers.  
   `Answer:` `normalize='index' calculates percentages within each row, such as the percentage of women in each passenger class. normalize='columns' calculates percentages within each column, such as the percentage of all women belonging to each class.`

---

### ✏️ Task: Survival Table

```python
# Using titanic.csv:
# 1. Bin Age into child (0-12), teen (13-18), adult (19-60), senior (61+) with pd.cut().
# 2. Build a pivot_table of survival rate with age group as rows and Sex as columns.
# 3. Add the group sizes (a second pivot_table with aggfunc='size').
# Which cell has the highest rate? Is its group big enough to trust?
titanic = pd.read_csv('titanic.csv')

titanic['age_group'] = pd.cut(
    titanic['Age'],
    bins=[0, 12, 18, 60, float('inf')],
    labels=['child', 'teen', 'adult', 'senior'],
    include_lowest=True
)

rates = titanic.pivot_table(
    values='Survived',
    index='age_group',
    columns='Sex',
    aggfunc='mean',
    observed=True
)

sizes = titanic.pivot_table(
    index='age_group',
    columns='Sex',
    aggfunc='size',
    observed=True
)

print((rates * 100).round(2))
print(sizes)

highest = rates.stack().idxmax()

print('Highest survival group:', highest)
print('Survival rate:', rates.loc[highest] * 100)
print('Group size:', sizes.loc[highest])
```

### 🤖 Explain It

In your own words: what's a confounder? Describe one in the Titanic data, and how you'd check for it with a table.
A confounder is another variable that may explain a relationship. For example, passenger class affects survival and differs by boarding port. I would use a pivot table to compare survival rates within each passenger class.

---

## 🔗 Section 5: Relationships and Correlation

9. When would you use Spearman instead of Pearson?  
   `Answer:` `I would use Spearman for ordinal data, data with outliers, or curved relationships that consistently increase or decrease. Pearson is better for linear relationships.`

10. A news story says "cities with more ice-cream sales have more drownings." Give a likely confounder.  
    `Answer:` `Hot weather is a likely confounder because people buy more ice cream and go swimming more often during hot weather.`

---

### ✏️ Task: Correlation Report

```python
# Using pokemon.csv:
# 1. Compute the Pearson and Spearman correlation matrices of the six stats.
# 2. List the three strongest pairs (use the upper triangle).
# 3. Recompute r(Attack, Defense) for Legendary and non-Legendary separately.
poke = pd.read_csv('pokemon.csv')

stats = [
    'HP', 'Attack', 'Defense',
    'Sp. Atk', 'Sp. Def', 'Speed'
]

pearson = poke[stats].corr(method='pearson')
spearman = poke[stats].corr(method='spearman')

print(pearson.round(3))
print(spearman.round(3))

mask = np.triu(
    np.ones(pearson.shape, dtype=bool), k=1
)

for name, matrix in [('Pearson', pearson), ('Spearman', spearman)]:
    pairs = matrix.where(mask).stack().dropna()
    print(name)
    print(pairs.sort_values(key=abs, ascending=False).head(3))

for legendary, group in poke.groupby('Legendary'):
    print(legendary, group['Attack'].corr(group['Defense']))

# Non-Legendary correlation: 0.437
# Legendary correlation: -0.211
```

### 🤖 Explain It

In your own words: Anscombe's four datasets all have r = 0.82. What does that teach you about reporting a correlation without a plot? What's the danger of a single summary number?
Anscombe's four datasets have nearly identical correlations but different patterns. This shows that one summary number cannot describe everything. A plot can reveal outliers and relationships that correlation alone may hide.

---

## 🧾 Submit Checklist

- [x] I built a data dictionary that separates dtype from measurement scale.
- [x] I used an ordered category and computed a proportion from a boolean column.
- [x] I reported center and spread that fit a column's shape, and explained `ddof`.
- [x] I flagged outliers with the IQR rule, inspected them, and decided what to do with them.
- [x] I compared groups with sizes and rates, using a crosstab and a pivot table.
- [x] I computed Pearson and Spearman correlations and explained a possible confounder.
- [x] I completed the "Explain It" prompts in my own words.
