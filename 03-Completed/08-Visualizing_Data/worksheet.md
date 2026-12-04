# 📝 Worksheet: 08 - Visualizing Data

Use this worksheet to reinforce object-oriented Matplotlib, pandas plotting, Seaborn, and chart design. Each section ends with an **🤖 Explain It** prompt. Write your explanation in your own words, then (optionally) paste it into an AI tutor and ask it to point out anything you got wrong or left out.

---

## 🖼️ Section 1: Matplotlib, Object-Oriented

1. What's the difference between `plt.title('X')` and `ax.set_title('X')`? When does the difference matter?  
   `Answer:` `plt.title() changes the current chart's title, while ax.set_title() changes the title of a specific chart. This matters when working with multiple charts in one figure.`

2. You're comparing three histograms in a 1 × 3 figure. Name two settings that make the panels fair to compare.  
   `Answer:` `Use shared axes and the same histogram bin boundaries so the panels can be compared fairly.`

---

### ✏️ Task: A Reusable Chart Function

```python
# Write plot_distribution(ax, series, title, unit) that draws a histogram on ax,
# marks the mean and median with vertical lines, and labels everything.
# Use it to build a 2 x 2 figure of Titanic Age, Fare (log scale!), SibSp, and Parch.
# Save the figure with fig.savefig().
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from matplotlib.ticker import PercentFormatter

titanic = pd.read_csv('titanic.csv')

def plot_distribution(ax, series, title, unit):
    values = series.dropna()

    bins = 25
    if ax.get_xscale() == 'log':
        values = values[values > 0]
        bins = np.geomspace(values.min(), values.max(), 26)

    ax.hist(values, bins=bins, edgecolor='white')
    ax.axvline(values.mean(), color='red', label='Mean')
    ax.axvline(values.median(), color='green', label='Median')

    ax.set(title=title, xlabel=unit, ylabel='Count')
    ax.legend()

fig, axes = plt.subplots(
    2, 2, figsize=(12, 8), layout='constrained'
)

plot_distribution(axes[0, 0], titanic['Age'], 'Age', 'Years')

axes[0, 1].set_xscale('log')
plot_distribution(axes[0, 1], titanic['Fare'],
                  'Fare (Positive Fares Only)', 'Fare (£)')

plot_distribution(axes[1, 0], titanic['SibSp'],
                  'Siblings and Spouses', 'Count')

plot_distribution(axes[1, 1], titanic['Parch'],
                  'Parents and Children', 'Count')

fig.suptitle('Titanic Distributions')
fig.savefig('worksheet_distributions.png', dpi=150)
plt.show()
```

### 🤖 Explain It

In your own words: why is a function that takes an `ax` argument more useful than a function that calls `plt.` directly?
A function that takes an ax argument can draw on any specific chart. This makes it easier to reuse the same function in different figures and subplots.

---

## 🐼 Section 2: Plotting with Pandas

3. When you call `.plot.bar()` on a DataFrame, what does the index become, and what do the columns become?  
   `Answer:` `The index becomes the category labels on the x-axis, and each column becomes a separate series of bars.`

4. Give one example of wide data and the same data in long form.  
   `Answer:` `Wide data has separate columns for male and female survival rates. Long data has one column for sex and another column for survival rate.`

---

### ✏️ Task: Summary Table to Chart

```python
# Using pokemon.csv:
# 1. Build a crosstab of Generation vs. Legendary, normalized by row.
# 2. Plot it as a 100% stacked bar chart with a percent-formatted axis.
# 3. Melt the (un-normalized) crosstab into long form with columns Generation, Legendary, count.\
poke = pd.read_csv('pokemon.csv')

counts = pd.crosstab(
    poke['Generation'], poke['Legendary']
)

shares = pd.crosstab(
    poke['Generation'],
    poke['Legendary'],
    normalize='index'
)

ax = shares.plot.bar(stacked=True, rot=0)

ax.yaxis.set_major_formatter(PercentFormatter(xmax=1))

ax.set(
    title='Legendary Share by Generation',
    xlabel='Generation',
    ylabel='Percentage',
    ylim=(0, 1)
)

plt.show()

long_data = counts.reset_index().melt(
    id_vars='Generation',
    var_name='Legendary',
    value_name='count'
)

print(long_data)
```

### 🤖 Explain It

In your own words: when would you plot with pandas `.plot`, and when would you switch to Seaborn?
I would use pandas plotting when I already have a summary table. I would use Seaborn when working directly with raw data and comparing distributions or relationships between groups.

---

## 🌊 Section 3: Seaborn Distributions

5. Why can a histogram with `hue` and raw counts be misleading when the groups are very different sizes? What's the fix?  
   `Answer:` `Larger groups can dominate a histogram because they have more observations. Using stat='density' or stat='percent' with common_norm=False makes the comparison fairer.`

6. Explain how a box plot's whiskers and dots connect to the 1.5 × IQR rule from Module 07.  
   `Answer:` `The whiskers extend to the most extreme values inside the 1.5 × IQR fences. The dots represent values outside those fences, which are considered potential outliers.`

---

### ✏️ Task: Compare Distributions Four Ways

```python
# Using penguins.csv, for flipper_length_mm by species, make a 2 x 2 figure:
# a step histogram with hue, a KDE with hue, a box plot, and a violin plot.
# Use the same species order and the same colors in every panel.
penguins = pd.read_csv('penguins.csv')

penguins = penguins.dropna(subset=[
    'bill_length_mm', 'bill_depth_mm',
    'flipper_length_mm', 'body_mass_g'
])

species = ['Adelie', 'Chinstrap', 'Gentoo']

colors = dict(zip(
    species, sns.color_palette('colorblind', 3)
))

fig, axes = plt.subplots(
    2, 2, figsize=(12, 9), layout='constrained'
)

sns.histplot(
    data=penguins, x='flipper_length_mm',
    hue='species', hue_order=species,
    palette=colors, element='step',
    ax=axes[0, 0]
)

axes[0, 0].set_title('Histogram')

sns.kdeplot(
    data=penguins, x='flipper_length_mm',
    hue='species', hue_order=species,
    palette=colors, common_norm=False,
    cut=0, ax=axes[0, 1]
)

axes[0, 1].set_title('KDE')

sns.boxplot(
    data=penguins, x='species',
    y='flipper_length_mm', hue='species',
    order=species, palette=colors,
    legend=False, ax=axes[1, 0]
)

axes[1, 0].set_title('Box Plot')

sns.violinplot(
    data=penguins, x='species',
    y='flipper_length_mm', hue='species',
    order=species, palette=colors,
    legend=False, cut=0, ax=axes[1, 1]
)

axes[1, 1].set_title('Violin Plot')

fig.suptitle('Flipper Length by Species')
plt.show()
```

### 🤖 Explain It

In your own words: the overall penguin body-mass histogram looked like one lumpy pile, and its skew was only 0.47. What did coloring by species reveal, and why couldn't the skew statistic reveal it?
Coloring by species revealed that Gentoo penguins were much heavier than Adelie and Chinstrap penguins. Skewness only describes the overall asymmetry and cannot identify separate groups within the data.

---

## 🔍 Section 4: Seaborn Relationships and Categories

7. What do the error bars on a default `sns.barplot()` mean? How would `errorbar='sd'` change them?  
   `Answer:` `The default error bars show a 95% confidence interval for the mean. Using errorbar='sd' shows one standard deviation above and below the mean, which represents the spread of individual values.`

8. Why should you color a scatter plot by group before adding a trend line?  
   `Answer:` `Coloring by group helps reveal different relationships within groups. A single trend line can hide these relationships or even show the opposite direction.`

---

### ✏️ Task: Reveal the Paradox

```python
# Using penguins.csv:
# 1. Draw one regplot of bill_length_mm vs. bill_depth_mm for all penguins.
# 2. Draw one regplot per species on a second panel, with r in each label.
# 3. Give each panel a title that states what it shows.
fig, axes = plt.subplots(
    1, 2, figsize=(13, 5),
    sharex=True, sharey=True,
    layout='constrained'
)

sns.regplot(
    data=penguins,
    x='bill_length_mm',
    y='bill_depth_mm',
    color='gray',
    ax=axes[0]
)

r_all = penguins['bill_length_mm'].corr(
    penguins['bill_depth_mm']
)

axes[0].set_title(
    f'Combined: Negative Relationship (r={r_all:.3f})'
)

for name in species:

    group = penguins[penguins['species'] == name]

    r = group['bill_length_mm'].corr(
        group['bill_depth_mm']
    )

    sns.regplot(
        data=group,
        x='bill_length_mm',
        y='bill_depth_mm',
        color=colors[name],
        label=f'{name} (r={r:.3f})',
        ax=axes[1]
    )

axes[1].set_title('Positive Relationship Within Each Species')
axes[1].legend()

plt.show()
```

### 🤖 Explain It

In your own words: explain Simpson's paradox to someone who has never heard of it, using your chart from the task above.
Simpson's paradox happens when a relationship reverses after combining different groups. In the penguin data, the overall correlation is negative at -0.235, but each species has a positive correlation. Combining species with different bill shapes creates this reversal.

---

## 🗣️ Section 5: Choosing and Telling

9. Name three things a bar chart's y-axis can do to mislead a reader.  
   `Answer:` `Starting the y-axis above zero, using different axis scales for comparable charts, and using uneven or misleading tick intervals.`

10. What's the difference between a descriptive title and a finding title? Write one of each for the same chart.  
    `Answer:` `A descriptive title describes what the chart contains, while a finding title tells the reader the main result.`
    `Descriptive title: Median Fare by Port.`
    `Finding title: Cherbourg Passengers Paid the Highest Median Fare.`

---

### ✏️ Task: Makeover

```python
# Start with: titanic.groupby('Embarked')['Fare'].mean().plot.bar()
# Redesign it with the notebook 05 checklist: the right statistic for skewed data,
# readable port names, sorted bars, a highlight color, bar labels, and a finding title.
# Save the before and after versions.
# Before
ax = titanic.groupby('Embarked')['Fare'].mean().plot.bar()

ax.figure.savefig(
    'worksheet_makeover_before.png',
    dpi=150, bbox_inches='tight'
)

plt.show()

# After
fares = titanic.groupby('Embarked')['Fare'].median()

fares = fares.rename(index={
    'C': 'Cherbourg',
    'Q': 'Queenstown',
    'S': 'Southampton'
}).sort_values()

highest = fares.idxmax()

colors = [
    'tab:orange' if port == highest else 'lightgray'
    for port in fares.index
]

fig, ax = plt.subplots(figsize=(8, 5))

bars = ax.barh(fares.index, fares.values, color=colors)

ax.bar_label(
    bars,
    labels=[f'£{v:.2f}' for v in fares],
    padding=3
)

ax.set(
    title=f'{highest} Passengers Paid the Highest Median Fare',
    xlabel='Median Fare (£)',
    ylabel='Port',
    xlim=(0, fares.max() * 1.25)
)

ax.spines[['top', 'right']].set_visible(False)

fig.savefig(
    'worksheet_makeover_after.png',
    dpi=150, bbox_inches='tight'
)

plt.show()
```

### 🤖 Explain It

In your own words: what's the difference between a chart made for exploration and a chart made for communication? Why do they need different amounts of polish?
Exploration charts help me discover patterns quickly. Communication charts are made to explain a specific finding to other people. They need clearer titles, labels, honest scales, and fewer unnecessary decorations.

---

## 🧾 Submit Checklist

- [x] I built a multi-panel Matplotlib figure with `fig, ax`, shared axes, and `fig.savefig()`.
- [x] I used a log scale, a reference line, and a tick formatter where they helped.
- [x] I turned a pandas summary table into a chart, and reshaped data between wide and long.
- [x] I compared distributions across groups fairly (`common_norm=False`, shared axes, sample sizes).
- [x] I showed a relationship with a scatter plot colored by group, and explained my error bars.
- [x] I redesigned a default chart using the checklist, with a finding title.
- [x] I completed the "Explain It" prompts in my own words.
