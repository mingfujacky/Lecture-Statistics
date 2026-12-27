---
marp: true
theme: default
class: default
size: 16:9
paginate: true
header: 國立陽明交通大學 電子與光子學士學位學程
headingDivider: 1
style: |
  section::after {
    content: attr(data-marpit-pagination) '/' attr(data-marpit-pagination-total);
  }
  
  .small-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .small-grid img {
    width: 50%;
  }
  .middle-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  .middle-grid img {
    width: 75%;
  }
  .grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 10px;
  }
  .grid img {
    width: 100%;
  }
  .red-text {
    color: red;
  }
  
  .blue-text {
    color: blue;  
  }

  .small-text {
    font-size: 0.50rem;
  }
  .fit {
    font-size: 0.86em;
  }
  .fit li {
    margin-bottom: 0.1em;
  }
  .fitter {
    font-size: 0.78em;
  }
  .fitter li, .fitter p {
    margin-top: 0.15em;
    margin-bottom: 0.15em;
  }
  .dense table {
    font-size: 0.8em;
    margin: 0.2em 0;
  }
  .dense th, .dense td {
    padding: 0.12em 0.5em;
  }
  .tight p, .tight li, .tight ul {
    margin-top: 0.12em;
    margin-bottom: 0.12em;
  }
  .tight img {
    margin: 0.05em 0;
  }
  .dense p {
    margin: 0.25em 0;
  }
---

# CH02: Computing and Understanding Averages
<div class="fit">

- Explain what an **average (平均)** is, and compute 3 common averages: mean, median, and mode
- Identify the **scale of measurement (測量尺度)**: nominal (名目尺度), ordinal (次序尺度), interval (等距尺度), or ratio (等比尺度)
- Introduce **stem-and-leaf diagram (幹葉圖)** that shows the shape of the data and keeps every value
- Compute the **interquartile range (IQR) (四分位距)** and flag outliers

</div>

# What Is an Average?
Average is also called **measures of central tendency** (集中趨勢量數). There are 3 types:

| Measure | Plain meaning | Key feature |
| --- | --- | --- |
| Mean (平均數) | Sum of all values ÷ number of values | Uses every value |
| Median (中位數) | Middle value after sorting | Depends on position |
| Mode (眾數) | Most frequent value | Works for categories |


# The Mean
| Concept | Sample | Population |
| :--- | :---: | :---: |
| Mean | $\bar{x}$ | $\mu$ |
| Size | $n$ | $N$ |
| Each individual value | $x_i$ | $x_i$ |
| Mean formula | $\bar{x} = \frac{\sum_{i=1}^{n} x_i}{n}$| $\mu = \frac{\sum_{i=1}^{N} x_i}{N}$ |

> Example — class size of 1st grade to 6th grade: 21, 24, 23, 22, 24, 25
>$$
>\bar{x} = \frac{21 + 24 + 23 + 22 + 24 + 25}{6} = \frac{139}{6} = 23.17
>$$

# The Weighted Mean (加權平均數)
- An observation ($x_i$) with a larger weight ($w_i$) has a greater influence on the weighted mean ($\bar{x}_w$).
- Weight represents how often it occurs (**frequency**) or how important it is (**importance**)

$$
\bar{x}_w = \frac{\sum_{i=1}^{n} w_i x_i}{\sum_{i=1}^{n} w_i}
$$

# Example of Weighted Mean
> 100 pilots took a flying proficiency test and their scores are summarized below:

| Score ($x_i$) | 97 | 94 | 92 | 91 | 90 | 89 | 78 | 60 | Total |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Frequency ($w_i$) | 4 | 11 | 12 | 21 | 30 | 12 | 9 | 1 | 100 |
| $w_i * x_i$ | 388 | 1034 | 1104 | 1911 | 2700 | 1068 | 702 | 60 | 8967 |

$$
\bar{x}_w = \frac{8967}{100} = 89.67
$$


# Weighted Mean in Engineering: Lot Yield
> 3 lots have different sizes. What is the overall yield of the 100 wafers?

<div class="grid">
<div>

| Lot | Wafers ($w_i$) | Yield ($x_i$) | Good $w_i * x_i$ |
| :--- | :---: | :---: | :---: |
| L1 | 20 | 100% | 20 |
| L2 | 30 | 90% | 27 |
| L3 | 50 | 80% | 40 |
| **Total** | **100** | | **87** |

</div>
<div>

- **Unweighted** mean of lot yields: (100 + 90 + 80) / 3 = **90%** — treats every lot as equal
- **Weighted** mean: 87 / 100 = **87%** — the true share of good wafers
- Unweighted is **too high**: the small 100% lot gets the same weight as the large 80% lot

</div>
</div>


# Stem-and-Leaf Diagram (幹葉圖)
<div class="fit">

> Stem-and-leaf diagram splits each number into a stem (leading digits) and a leaf (last digit).

<div class="grid">
<div>

**Steps**
1. Choose split: stem = tens, leaf = ones
2. List the stems in order, including empty stems
3. Write each value's leaf next to its stem
4. Sort the leaves in each row

</div>
<div>

**Etch times** 42, 43, 41, 44, 42, 43, 45, 42, 44, 43, 75

```text
Stem | Leaf
   4 | 1 2 2 2 3 3 3 4 4 5
   5 |
   6 |
   7 | 5
```

</div>
</div>

- The diagram shows the shape: 10 wafers sit at 41–45, stems 5 and 6 are empty, 1 wafer sits at 75
- Unlike a histogram, it keeps every raw value
- The leaves are already sorted to make it easy to find the median (6th of 11 values = 43)

</div>


# The Median (中位數)
The **median** is the middle value after **sorting**: 50% of values are above it and 50% below. 

> Odd $n$ — five household incomes: 135,456, 25,500, 32,456, 54,365, 37,668
→ sorted: 25,500, 32,456, 37,668, 54,365, 135,456
→ median = 37,668 (3rd of 5)

> Even $n$ — add 34,500
→ sorted: 25,500, 32,456, 34,500, 37,668, 54,365, 135,456
→ median = mean of the two middle values = (34,500 + 37,668) / 2 = 36,084

# Mean vs. Median: The Outlier Effect
![h:300px](asset/image/ch02/income_mean_vs_median.png)

> Mean = 57,089; Median = 37,668 → 57,089 is higher than 4 of the 5 incomes
> Not typical becuase 135,456 is an outlier (離群值)

> Mean is the middle of the values; Median is the middle of the positions.
> Outliers move the mean, not the median


# Interquartile Range (IQR, 四分位距)

<div class="fitter">

- The quartiles split the **sorted** data into four equal parts: $Q_1$ (25th percentile), $Q_2$ = median, $Q_3$ (75th percentile).
- $\text{IQR} = Q_3 - Q_1$: The IQR is the spread of the **middle 50%** of the data.

> Etch times, sorted: 41, 42, 42, 42, 43, <u>43</u>, 43, 44, 44, 45, 75 · median = 43

> Lower half (median is in data collection, median kept): 41, 42, <u>42</u>, <u>42</u>, 43, 43 → $Q_1$ = 42
> Upper half: 43, 43, <u>44</u>, <u>44</u>, 45, 75 → $Q_3$ = 44

> IQR = 44 − 42 = 2

</div>

# The 1.5 × IQR Outlier Rule

<div class="tight">

Flag a value as a possible **outlier** if it lies **outside the fences**:
$Q_1 - 1.5 \times \text{IQR} \quad \text{to} \quad Q_3 + 1.5 \times \text{IQR}$

![w:1040px](asset/image/ch02/iqr_and_outliers.png)

- $1.5 \times 2 = 3$ s → fences: 42 − 3 = 39 and 44 + 3 = 47
- W11 = 75 > 47 → outlier
- The other 10 wafers (41 ~ 45) are inside the fences

</div>


# The Mode (眾數)
The **mode** is the value that occurs most often.

> Political affiliation of 300 people, mode is Independents.

| Party | Democrats | Republicans | Independents |
| :--- | :---: | :---: | :---: |
| Number | 90 | 70 | 140 |

- Most common mistake: report the count (140) instead of the category (Independents)
- Bimodal (雙峰)
  > hair color: Red * 7, Blond * 12, Black * 45, Brown * 45 → Black and Brown tie → **two modes**


# Scales of Measurement (測量尺度)
Nominal (名義), Ordinal (次序), Interval (等距), Ratio (比率)

| Scale | Meaning | Semiconductor example | Average |
| :--- | :--- | :--- | :--- |
| **Nominal** | Categories; no order | Defect type | Mode |
| **Ordinal** | Ordered; gaps unknown | Wafer grade A > B > C | Median/mode |
| **Interval** | Equal gaps; no true zero | Temperature in °C | Mean/median |
| **Ratio** | Equal gaps + **true zero** | Film thickness (nm); defect count | Mean/median |

**Note:** 20 °C is **not** "twice as hot" as 10 °C, but 200 nm **is** twice 100 nm.


# When to Use What
![h:450px](asset/image/ch02/when_to_use_what.png)


# Semiconductor Case: Etch Time Outlier
Etch time (seconds) of **11 wafers** (`asset/data/ch02_etch_time.csv`):

| Wafer | W01 | W02 | W03 | W04 | W05 | W06 | W07 | W08 | W09 | W10 | W11 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Time | 42 | 43 | 41 | 44 | 42 | 43 | 45 | 42 | 44 | 43 | **75** |

![h:185px](asset/image/ch02/etch_time_outlier.png)

- Mean = 504 / 11 = 45.82, Median = 43, Modes = 42 and 43 (bimodal)
- Identify outlier: W11 (75) is far above the rest of the data.
- Remove outlier W11: Mean = 429 / 10 = 42.9, Median 43

# Hands-On Lab: Excel
[ch02_lab.xlsx](asset/data/ch02_lab.xlsx)


<div class="fitter">

Open `asset/data/ch02_etch_time.csv`: **A** = `Wafer_ID`, **B** = `Etch_Time_sec`; data in rows **2–12**.

- Mean, median, count: `=AVERAGE(B2:B12)` · `=MEDIAN(B2:B12)` · `=COUNT(B2:B12)`
- Mode, one value: `=MODE.SNGL(B2:B12)` · all modes: `=MODE.MULT(B2:B12)`
- Weighted mean, pilots (scores `E2:E9`, frequencies `F2:F9`): `=SUMPRODUCT(E2:E9,F2:F9)/SUM(F2:F9)`
- Weighted mean, lots (yields `E14:E16`, sizes `F14:F16`): `=SUMPRODUCT(E14:E16,F14:F16)/SUM(F14:F16)`
- Quartiles: `=QUARTILE.INC(B2:B12,1)` and `=QUARTILE.INC(B2:B12,3)` · compare `=QUARTILE.EXC(B2:B12,1)` and `=QUARTILE.EXC(B2:B12,3)`
- IQR: `=QUARTILE.INC(B2:B12,3)-QUARTILE.INC(B2:B12,1)` · upper fence: `=QUARTILE.INC(B2:B12,3)+1.5*(QUARTILE.INC(B2:B12,3)-QUARTILE.INC(B2:B12,1))`

**All modes:** type `MODE.MULT` in the top cell of a 2-cell range. Microsoft 365 spills both values; in older Excel, select both cells and press **Ctrl+Shift+Enter**.

</div>


# Lab: Expected Results (Check Your Work)

<div class="dense">

<div class="grid">
<div>

| Etch time | Expected |
| :--- | :---: |
| Count $n$ | 11 |
| Mean | 45.82 s |
| Median | 43 s |
| `MODE.SNGL` | 42 **or** 43 s |
| `MODE.MULT` | 42 s **and** 43 s |

</div>
<div>

| Weighted mean | Expected |
| :--- | :---: |
| Pilots | 89.67 |
| Lot yield, weighted | 87% |
| Lot yield, unweighted `=AVERAGE(E14:E16)` | 90% |

| Quartiles and IQR | Expected |
| :--- | :---: |
| `QUARTILE.INC` $Q_1$, $Q_3$ | 42 s, 44 s |
| `QUARTILE.EXC` $Q_1$, $Q_3$ | 42 s, 44 s |
| IQR = $Q_3 - Q_1$ | 2 s |
| Upper fence $Q_3 + 1.5 \times$ IQR | 47 s |

`MODE.SNGL` returns only **one** of the two modes.

</div>
</div>

**Discuss:** If `MODE.SNGL` shows only 42, is the data unimodal? How can you check?

</div>


# Optional Python Lab
<div class="grid">
<div>

~~~python
import csv
import statistics as st
import numpy as np

with open("data/ch02_lab.csv", newline="") as f:
    t = [int(row["Etch_Time_sec"]) for row in csv.DictReader(f)]

print(f"n = {len(t)}")
print(f"Mean   = {st.mean(t):.2f} s")
print(f"Median = {st.median(t):.1f} s")
print(f"Modes  = {st.multimode(t)}")

q1, q2, q3 = st.quantiles(t, n=4, method="inclusive")   # = QUARTILE.INC
e1, e2, e3 = st.quantiles(t, n=4, method="exclusive")   # = QUARTILE.EXC
iqr = q3 - q1
print(f"Q1, Q3 (INC) = {q1:.1f}, {q3:.1f} s")
print(f"Q1, Q3 (EXC) = {e1:.1f}, {e3:.1f} s")
print(f"IQR = {iqr:.1f} s; upper fence = {q3 + 1.5 * iqr:.1f} s")

values = [97, 94, 92, 91, 90, 89, 78, 60]   # pilot scores
freq   = [4, 11, 12, 21, 30, 12, 9, 1]      # how often each score occurs
print(f"Weighted mean (pilots) = {np.average(values, weights=freq):.2f}")
~~~

</div>
<div>

**Output:**
~~~text
n = 11
Mean   = 45.82 s
Median = 43.0 s
Modes  = [42, 43]
Q1, Q3 (INC) = 42.0, 44.0 s
Q1, Q3 (EXC) = 42.0, 44.0 s
IQR = 2.0 s; upper fence = 47.0 s
Weighted mean (pilots) = 89.67
~~~

- Run from the course folder so `data/ch02_etch_time.csv` is found
- `st.multimode` returns **all** modes, like `MODE.MULT`

</div>
</div>

# Self-Assessment

<div class="fit">

**Q1.** Compute the mean of the class sizes 18, 21, 24, 23, 22, 24, 25. Then show that the deviations from the mean add up to (about) zero.

**Q2.** Find the median of each data set:
(a) Rehabilitation days: 43, 34, 32, 12, 51, 6, 27
(b) Incomes: \$25,500, \$32,456, \$34,500, \$37,668, \$54,365, \$135,456

**Q3.** In a sample of 50 wafers, the defect types are: particle 26, scratch 15, void 9. A student says "the mode is 26." What is the correct mode, and what mistake did the student make?

**Q4.** For the 11 etch times (W11 = 75 s), which average best describes the **typical** etch time, and why? Which average should summarize the **most common defect type** on a wafer map?

**Q5.** Build the stem-and-leaf diagram of the 11 etch times. Then find $Q_1$, $Q_3$, and the IQR, and use the 1.5 × IQR rule to decide whether W11 (75 s) is an outlier.

</div>


# Answer Key & Explanations (Q1–Q2)
**Q1.** Sum = 157, $n$ = 7 → mean = 157 / 7 = **22.43**.
Deviations: −4.43, −1.43, +1.57, +0.57, −0.43, +1.57, +2.57.
Below the mean: −4.43 − 1.43 − 0.43 = **−6.29**; above: 1.57 + 0.57 + 1.57 + 2.57 = **+6.28**.
They cancel to about **0** (the 0.01 gap is rounding, because 22.43 is rounded).

**Q2.** (a) Sorted: 6, 12, 27, **32**, 34, 43, 51 → $n$ = 7 (odd) → median = **32 days**.
(b) $n$ = 6 (even), already sorted → middle two values \$34,500 and \$37,668 → median = (34,500 + 37,668) / 2 = **\$36,084**.


# Answer Key & Explanations (Q3–Q4)
**Q3.** Mode = **particle** (26 wafers). The student reported the **frequency** (26) instead of the **category** that occurs most often — the same mistake as answering "140" instead of "Independents."

**Q4.** **Median = 43 s.** Etch time is a ratio-scale measurement, but W11 (75 s) is an outlier that pulls the mean up to 45.82 s; the median is resistant to outliers.
Defect type is **nominal** (categories with no order) → only the **mode** makes sense; a "mean defect type" has no meaning.


# Answer Key & Explanations (Q5)
**Q5.** Stem-and-leaf (key: `4 | 2 = 42 s`):

```text
4 | 1 2 2 2 3 3 3 4 4 5
5 |
6 |
7 | 5
```

The empty stems 5 and 6 show a gap before `7 | 5` = 75 s.

- Sorted: 41, 42, 42, 42, 43, **43**, 43, 44, 44, 45, 75 → lower half 41, 42, 42, 42, 43, 43 → $Q_1$ = **42 s**; upper half 43, 43, 44, 44, 45, 75 → $Q_3$ = **44 s**
- IQR = 44 − 42 = **2 s**; 1.5 × IQR = 3 s → upper fence = 44 + 3 = **47 s** (lower fence = 42 − 3 = 39 s)
- 75 s > 47 s → **W11 is an outlier**


# Summary & Next Week

<div class="fit">

- An **average** is one value that represents a group: **mean**, **median**, or **mode**
- **Mean**: uses every value, balance point (deviations sum to 0), sensitive to outliers; use a **weighted mean** when group sizes differ
- **Stem-and-leaf diagram**: stem + leaf; shows the shape like a sideways bar chart and keeps every raw value
- **Median**: middle position after sorting; resistant to outliers
- **IQR** = $Q_3 - Q_1$: spread of the middle 50%; median + IQR resist outliers; the 1.5 × IQR rule flags outliers
- **Mode**: most frequent value; the only average for **nominal** data
- Choose by **scale of measurement** and **outliers**: categories → mode; outliers → median; otherwise → mean

**Week 3 (2027-03-05): Understanding Variability** — range, variance, and standard deviation.

**Bring your laptop** for the hands-on sessions.

</div>
