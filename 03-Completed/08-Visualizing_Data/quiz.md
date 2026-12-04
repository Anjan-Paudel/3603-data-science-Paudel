# 📝 Quiz: 08 - Visualizing Data

36 questions covering object-oriented Matplotlib, plotting with pandas, Seaborn distributions, Seaborn relationships and categories, and choosing and designing charts. Mix of multiple choice, true/false, code-tracing, and short answer.

Try every question on your own first. The Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Matplotlib, Object-Oriented

**1.** (Short Answer) In `fig, ax = plt.subplots()`, what's the difference between `fig` and `ax`?
fig represents the entire figure or canvas, while ax represents an individual chart inside the figure.

**2.** (Short Answer) Why does the object-oriented style scale better than `plt.title()`/`plt.xlabel()` calls when a figure has several charts?
The object-oriented style lets us control each chart separately. This avoids accidentally changing the wrong chart when working with multiple subplots.

**3.** (Code Tracing) How many axes does this create, and how do you reach the bottom-right one?
```python
fig, axes = plt.subplots(2, 3)
```
It creates 6 axes. The bottom-right chart is accessed using axes[1, 2].

**4.** (Short Answer) What does `sharey=True` do, and why does it matter when comparing panels?
sharey=True makes the charts use the same y-axis scale, allowing a fair comparison between panels.

**5.** (Short Answer) When is a log-scale axis a good idea? What value can't it show?
A log scale is useful for highly skewed data or values with a large range. It cannot display zero or negative values on a standard logarithmic axis.

**6.** (Multiple Choice) Which formatter displays `0.25` on an axis as `25%`?
A) `StrMethodFormatter('{x:.0%}')`  B) `PercentFormatter(xmax=1)`  C) `PercentFormatter(xmax=100)`  D) `ax.set(percent=True)`
B) PercentFormatter(xmax=1)

**7.** (Short Answer) Why should you call `fig.savefig()` before `plt.show()`, and why `plt.close(fig)` inside a loop?
Saving before plt.show() prevents the figure from being cleared before saving. plt.close(fig) frees memory when creating multiple figures in a loop.

**8.** (Short Answer) In `ax.annotate('Peak', xy=(5, 10), xytext=(7, 12), arrowprops=...)`, what do `xy` and `xytext` each mean?
xy is the location of the point being labeled, while xytext is the location where the annotation text appears.

---

## Section B — Plotting with Pandas

**9.** (Short Answer) When pandas plots a DataFrame, what becomes the x-axis, and what becomes each line or set of bars?
The index becomes the x-axis labels, and each column becomes a separate line or set of bars.

**10.** (Code Tracing) What kind of chart does this draw, and what are the bar labels?
```python
titanic['Embarked'].value_counts().plot.barh()
```
It draws a horizontal bar chart showing passenger counts. The bar labels are the embarkation port codes C, Q, and S.

**11.** (Short Answer) You plot a `pivot_table` with classes as the index and sexes as the columns. How do you switch the chart to group by sex instead?
Transpose the table using .T before plotting.
```python
survival.T.plot.bar()
```

**12.** (Short Answer) What does a 100% stacked bar chart show, and which `crosstab` argument produces the right table for it?
A 100% stacked bar chart shows the proportion of each category within a group. Use normalize='index' in pd.crosstab().

**13.** (Short Answer) What's the difference between wide and long data? Which does pandas `.plot` expect, and which does Seaborn expect?
Wide data has separate columns for different groups, while long data has columns that identify groups and their values. Pandas plotting commonly uses wide data, while Seaborn commonly uses long data.

**14.** (Short Answer) Should you sort the bars of an ordinal category (like ticket class) by value? Why or why not?
No. Ordinal categories should remain in their natural order because the order has meaning.
---

## Section C — Seaborn: Distributions

**15.** (Short Answer) What's the difference between an axes-level and a figure-level Seaborn function? Give one example of each.
Axes-level functions draw on a specific chart, such as sns.histplot(). Figure-level functions create their own figure and panels, such as sns.displot().

**16.** (Short Answer) What does `hue='species'` do in `sns.histplot()`?
It separates the penguins by species and assigns a different color to each species.

**17.** (Multiple Choice) Two groups have 500 and 50 rows. To compare the **shapes** of their distributions, use:
A) `stat='count'`  B) `multiple='stack'`  C) `stat='percent', common_norm=False`  D) `binwidth=1`
C) `stat='percent', common_norm=False`

**18.** (Short Answer) Explain each part of a box plot: the box, the line inside it, the whiskers, and the dots.
The box represents the middle 50% of the data. The line inside represents the median. The whiskers extend to the most extreme values within the IQR fences, and the dots represent potential outliers.

**19.** (Short Answer) Name one thing a violin plot shows that a box plot hides, and one thing a strip plot shows that a violin hides.
A violin plot shows the distribution's shape and peaks. A strip plot shows individual data points that a violin plot hides.

**20.** (Short Answer) How do you read a group's median from an ECDF plot?
Find 0.5 on the y-axis and read the corresponding x-axis value where the group's curve first reaches it.

**21.** (True/False) A KDE curve always stays within the actual range of the data.
False

**22.** (Short Answer) Why does `showfliers=False` make sense when you draw a strip plot on top of a box plot?
The strip plot already displays every individual observation, so hiding the box plot's outlier dots prevents them from appearing twice.

---

## Section D — Seaborn: Relationships and Categories

**23.** (Short Answer) Name two ways to reduce overplotting in a scatter plot.
Use transparency with alpha and reduce the size of the points.

**24.** (Short Answer) In the penguins data, one `regplot` line through all the points slopes down, but one line per species slopes up. What's this called, and what's the lesson for fitting trend lines?
This is called Simpson's paradox. We should examine relationships within groups before trusting a single combined trend line.

**25.** (Short Answer) Why did the four Anscombe datasets get identical lines from `lmplot`?
The four Anscombe datasets have nearly identical regression slopes and intercepts, even though their actual data patterns are different.

**26.** (Short Answer) What's the difference between `countplot` and `barplot`?
countplot() counts observations in each category, while barplot() calculates a statistic, usually the mean, for each category.

**27.** (Multiple Choice) `sns.barplot(..., errorbar='sd')` draws error bars showing:
A) the 95% confidence interval  B) the standard error  C) one standard deviation of the individual values  D) the IQR
C) One standard deviation of the individual values

**28.** (Short Answer) What does Seaborn's default error bar on a `barplot` represent?
The default error bar represents a 95% confidence interval for the estimated mean.

**29.** (Short Answer) What does a `pointplot` with crossing or diverging lines tell you?
Crossing or diverging lines suggest an interaction, meaning the relationship between variables depends on the group.

**30.** (Short Answer) Should a correlation heatmap use a diverging or a sequential color map? What about a heatmap of survival rates? Why?
A correlation heatmap should use a diverging color map centered at zero. A survival rate heatmap should use a sequential color map because the values range from 0 to 1 without a meaningful midpoint.

---

## Section E — Choosing and Telling

**31.** (Short Answer) Why must bar charts start at zero, when line charts don't have to?
Bar charts represent values through length, so starting above zero can exaggerate differences. Line charts represent values through position and change, so they do not always need to start at zero.

**32.** (Short Answer) Name the chart you'd choose for each: (a) the distribution of one numeric column, (b) the mix of categories within each group, (c) the relationship between two numeric columns.
(a) Histogram
(b) 100% stacked bar chart
(c) Scatter plot

**33.** (Short Answer) What's a palette dictionary, and why use one across a whole report?
A palette dictionary assigns a specific color to each category. It keeps colors consistent across all charts in a report.

**34.** (Short Answer) Rewrite this descriptive title as a finding title: "Mean Body Mass by Species."
Gentoo Penguins Are Heavier Than Adelie and Chinstrap Penguins.

**35.** (True/False) Every bar in a bar chart should have its own distinct color.
False

**36.** (Short Answer) Give two reasons to look at a chart **and** the matching numbers, rather than just one of them.
Charts reveal patterns, outliers, and relationships that numbers may hide. Numbers provide exact values and help verify what we see in the charts.

