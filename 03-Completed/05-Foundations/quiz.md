# 📝 Quiz: 05 - Foundations

45 questions covering all 8 Foundations notebooks, in order: magic commands, Jupyter workflow, getting help, Markdown, files and paths, data I/O, plotting with NumPy, and timing. Mix of multiple choice, true/false, code-tracing, and short answer.

This is a conceptual self-check. For hands-on practice writing and running real code, see `Foundations_Quiz.ipynb` in this folder.

Try every question on your own first. The Answer Key is at the bottom, no peeking. If you're using an AI tutor, paste in *your answer* and ask it to check your reasoning rather than asking it to solve the question first.

---

## Section A — Magic Commands (01)

**1.** (Multiple Choice) Which magic command shows your current working directory?
A) `%pwd`  B) `%cd`  C) `%ls`  D) `%dir`
` A) %pwd `

**2.** (Short Answer) What's the difference between a line magic (`%pwd`), a cell magic (`%%writefile`), and a shell command (`!ls`)?
`A line magic (%) applies to one line, a cell magic (%%) applies to an entire cell, and a shell command (!) executes an operating system command.`

**3.** (Code Tracing) A folder contains only `a.csv` and `b.txt`. What kind of value is stored in `files`, and what does it contain?
```python
files = !ls
```
`A list-like object (SList) containing ['a.csv', 'b.txt'].`

**4.** (True/False) `%cd ..  # go up one folder` moves you to the parent folder.
`False`

**5.** (Short Answer) Inside a notebook, why should you install packages with `%pip install` instead of `!pip install`?
`%pip install installs packages into the current notebook's Python environment, while !pip install may use a different environment.`

**6.** (True/False) `%who` only shows variable *names*, while `%whos` also shows their types and a value summary.
`True`
---

## Section B — Jupyter Workflow (02)

**7.** (Multiple Choice) In Command mode, which keyboard shortcut inserts a new cell *below* the current one?
A) `A`  B) `B`  C) `D D`  D) `M`
`B) B `

**8.** (Short Answer) What's the practical difference between Command mode and Edit mode? You press `B` and the letter "b" appears in your code. What happened, and what should you press?
`Command mode manages cells, while Edit mode edits their contents. If B types a letter, I am in Edit mode. Press Esc to enter Command mode.`

**9.** (Code Tracing) What does this cell display when it runs?
```python
x = 5
x * 2
x * 3
```
`15`

**10.** (Short Answer) A cell near the bottom of a notebook shows `[7]`, and the cell above it shows `[9]`. What does that tell you?
`The bottom cell was executed before the cell above it.`

**11.** (True/False) If you delete the cell that created the variable `message`, `message` is removed from memory immediately.
`False`

**12.** (Short Answer) Why should you **Restart & Run All** before submitting a notebook?
`Restart & Run All clears memory and executes every cell from top to bottom to ensure the notebook works without errors.`

---

## Section C — Getting Help (03)

**13.** (Short Answer) `?` shows a docstring. What does `??` sometimes show that `?` doesn't, and why doesn't it always work?
`?? can show the source code of a function. It does not always work because some functions are compiled or their source code is unavailable.`

**14.** (Multiple Choice) The signature is `sorted(iterable, /, *, key=None, reverse=False)`. Which call is valid?
A) `sorted(iterable=nums)`  B) `sorted(nums, None, True)`  C) `sorted(nums, reverse=True)`  D) `sorted()`
`C) sorted(nums, reverse=True)`

**15.** (Code Tracing) What error does this raise, and what does it mean?
```python
numbers = [1, 2, 3]
numbers.mean()
```
`AttributeError, because Python lists do not have a .mean() method.`

**16.** (Short Answer) A long traceback fills the screen. Which line should you read first, and why?
`Read the last line first because it contains the error type and message explaining what went wrong.`

**17.** (Short Answer) What does `dir(obj)` give you that Tab completion doesn't?
`dir(obj) returns a list of attribute and method names that can be stored, inspected, and filtered using code, unlike interactive Tab completion.`

---

## Section D — Markdown (04)

**18.** (Short Answer) What's the Markdown syntax for a level-2 heading (like `## Section 2`)?
`## Section 2`

**19.** (Short Answer) How do you write **inline** LaTeX math in a Markdown cell, versus a **block** equation on its own line(s)?
`Use single dollar signs for inline math and double dollar signs for block math.`
`$x^2$

$$
x^2
$$`


**20.** (Short Answer) The Markdown text `The item costs $5 and the tax is $2.` renders strangely. Why, and how do you fix it?
`The item costs \$5 and the tax is \$2.`

**21.** (Short Answer) You typed two lines directly under each other in a Markdown cell, but they render as **one** line. Name two ways to fix it.
`Add two spaces at the end of the first line or insert a blank line between the two lines.`

**22.** (Short Answer) Why might you add narrative Markdown cells between code cells instead of just writing code comments?
`Markdown cells improve readability and organization by allowing headings, explanations, tables, and mathematical formulas.`

---

## Section E — Files and Paths (05)

**23.** (Code Tracing) What does this print?
```python
with open('x.txt', 'w', encoding='utf-8') as f:
    f.write('hi')

with open('x.txt', 'r', encoding='utf-8') as f:
    print(f.read())
```
`hi`

**24.** (Multiple Choice) Which file mode adds to the end of an existing file **without** erasing it?
A) `'r'`  B) `'w'`  C) `'a'`  D) `'x'`
`C) 'a'`

**25.** (Code Tracing) What does this print?
```python
from pathlib import Path
p = Path('data') / 'sales_2026.csv'
print(p.name, p.stem, p.suffix)
```
`sales_2026.csv sales_2026 .csv`

**26.** (Short Answer) Why is it good practice to use a relative path (like `'data/file.csv'`) instead of an absolute path (like `'C:/Users/yourname/...'`) in a notebook you'll share or submit?
`Relative paths make notebooks portable because they do not depend on a specific computer or username.`

**27.** (Code Tracing) `scores.csv` contains the two lines `Name,Score` and `Alice,90`. What does this print, and why might that cause a problem?
```python
import csv
with open('scores.csv', newline='', encoding='utf-8') as f:
    rows = list(csv.reader(f))
print(rows[1])
```
`['Alice', '90']`
`The score is a string instead of an integer, which can cause problems during mathematical calculations.`

**28.** (True/False) After saving `{'point': (3, 4)}` with `json.dump` and reading it back with `json.load`, you get back exactly the same dictionary.
`False`
---

## Section F — Data Input and Output (06)

**29.** (Short Answer) What does `pd.read_csv('file.csv')` return?
`A Pandas DataFrame containing the CSV data.`

**30.** (Multiple Choice) Which DataFrame method shows summary statistics (mean, standard deviation, min/max, etc.)?
A) `.head()`  B) `.info()`  C) `.describe()`  D) `.columns()`
`C) .describe()`

**31.** (Short Answer) You save a DataFrame with `df.to_csv('out.csv')`, read it back, and find an extra `Unnamed: 0` column. What caused it, and how do you prevent it?
`Pandas saved the index as an extra column. Prevent this using:`
```python
df.to_csv('out.csv', index=False)
```

**32.** (Short Answer) What does JSON written with `orient='records'` look like, and why is it usually the layout you want?
`orient='records' creates a JSON array of objects, where each object represents one row. This format is readable and commonly used for exchanging data.`
```python
[
    {"Name": "Alice", "Score": 90},
    {"Name": "John", "Score": 85}
]
```

**33.** (Short Answer) After `pd.read_csv`, the ZIP code `02108` shows up as `2108`. Why, and how do you fix it?
`Pandas interpreted the ZIP code as an integer and removed the leading zero. Read the ZIP column as a string.`
```python
pd.read_csv('file.csv', dtype={'ZIP': str})
```

**34.** (Short Answer) What does `pd.read_excel('file.xlsx', sheet_name=None)` return?
`A dictionary where the keys are Excel worksheet names and the values are DataFrames.`

---

## Section G — Plotting with NumPy and Matplotlib (07)

**35.** (Code Tracing) What do these two lines print?
```python
print([1, 2] * 2)
print(np.array([1, 2]) * 2)
```
`[1, 2, 1, 2]`
`[2 4]`

**36.** (Matching) Choose the best chart (line, bar, scatter, or histogram) for each question:
a) Which department sold the most? - Bar Chart
b) How did daily website visits change over a month? - Line Plot
c) Is there a relationship between price and units sold? - Scatter Plot
d) What is the distribution of customer order values? - Histogram

**37.** (Short Answer) A histogram and a bar chart both draw rectangles. What's the difference in what they show?
`A histogram shows the frequency of numerical values within intervals, while a bar chart compares separate categories.`

**38.** (Short Answer) You call `plt.show()` and then `plt.savefig('chart.png')`, and the saved image is blank. Why?
`plt.show() may close the current figure. Save the chart before displaying it.`

**39.** (Short Answer) On a box plot, what does the line **inside** the box represent, and what do the dots **beyond** the whiskers represent?
`The line inside the box represents the median, while the dots beyond the whiskers represent potential outliers.`
---

## Section H — Timing and Performance (08)

**40.** (Short Answer) What's the difference between `%time` and `%timeit`, and why is `%timeit` more trustworthy for comparisons?
`%time measures execution time once, while %timeit runs the code repeatedly. Repeated measurements provide more reliable results.`

**41.** (Short Answer) Why is a NumPy vectorized operation like `arr ** 2` usually much faster than a Python `for` loop doing the same calculation element by element?
`NumPy uses optimized compiled code and avoids the overhead of running a Python loop for each element.`

**42.** (True/False) A variable created inside a `%%timeit` cell is available in the cells after it.
`False`

**43.** (Short Answer) What's unfair about comparing `%timeit np.array(my_list) ** 2` against `%timeit arr ** 2` to decide whether squaring is fast?
`The first command includes array creation time, while the second only measures squaring. Create the array before timing to make the comparison fair.`

**44.** (Short Answer) Why is `[s / max(scores) for s in scores]` slow for large lists? How would you fix it, and roughly what happens to its runtime when the list doubles in size?
`The code repeatedly calculates max(scores) for every element. Calculate the maximum once and reuse it.`
```python
maximum = max(scores)

[s / maximum for s in scores]
```
`The original code is O(n^2), so its runtime roughly quadruples when the list doubles. The improved code is O(n), so its runtime roughly doubles.`

**45.** (Multiple Choice) What does `%prun` show you?
A) Only the total time of the cell  B) How much time was spent in each function called  C) How much memory each variable uses  D) The source code of a function
`B) How much time was spent in each function called`
