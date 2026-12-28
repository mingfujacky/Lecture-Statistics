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

# CH03: Understanding Variability
<div class="fit">

- Explain why **variability (變異性)**, also called spread or dispersion, matters together with the average
- Compute the **range (全距)**: exclusive range and inclusive range
- Compute the **standard deviation (標準差)** $s$ and $\sigma$, and explain why we square deviations and divide by $n - 1$
- Compute the **variance (變異數)** $s^2$ and $\sigma^2$, and explain why SD is preferred for reporting
- Compare the range, the IQR, and the SD, and read a **box plot (盒鬚圖)**

</div>

# Why Variability Matters

<div class="fit tight">

Averages describe the **center**, but not how far the values **spread out**. Three groups, all with **mean = 4**:

- Group 1: 7, 6, 3, 3, 1 → $s$ = 2.45
- Group 2: 3, 4, 4, 5, 4 → $s$ = 0.71
- Group 3: 4, 4, 4, 4, 4 → $s$ = 0.00

![h:235px](asset/image/ch03/same_mean_different_spread.png)

> Variability measures how much the values differ from **the mean**.

</div>

# Three Measures of Variability
| Measure | Plain meaning | Uses |
| :--- | :--- | :--- |
| Range (全距) | Highest − lowest | Only the two extremes |
| Standard deviation (標準差) | Average distance from the mean | Every value |
| Variance (變異數) | Standard deviation squared | Every value |

- Together with an average, a measure of variability describes a distribution and shows how distributions differ
- The **standard deviation** is the most frequently used measure of variability

# The Range (全距)
The **range** is the simplest measure of variability: the distance from the lowest to the highest value.

$$
\text{Exclusive range} = h - l \qquad \text{Inclusive range} = h - l + 1
$$

- $h$ = highest value, $l$ = lowest value
- **Exclusive range** ($h - l$): the usual choice, most common in research articles
- **Inclusive range** ($h - l + 1$): counts both endpoints; used occasionally, mainly for whole-number scores

> Example: 98, 86, 77, 56, 48 → exclusive range = 98 − 48 = **50**; inclusive range = 50 + 1 = **51**

- The range is easy, but **imprecise**: it ignores every value between the lowest and the highest, and one extreme value changes it completely

# The Standard Deviation (標準差)
The **standard deviation** is the average distance of the values from the **mean**. A larger SD means the values are more spread out.

| | Sample | Population |
| :--- | :---: | :---: |
| Standard deviation | $s = \sqrt{\dfrac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n - 1}}$ | $\sigma = \sqrt{\dfrac{\sum_{i=1}^{N} (x_i - \mu)^2}{N}}$ |
| Size | $n$ | $N$ |
| Mean | $\bar{x}$ | $\mu$ |

- Use **$s$** when the data are a **sample** and we want to estimate the population SD
- Use **$\sigma$** when the data are the **entire population**

# Standard Deviation: Step by Step
<div class="fitter dense">

Scores: 5, 8, 5, 4, 6, 7, 8, 8, 3, 6 · $n = 10$ · $\bar{x} = 60 / 10 = 6$

| $x_i$ | 8 | 8 | 8 | 7 | 6 | 6 | 5 | 5 | 4 | 3 | Sum |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $x_i - \bar{x}$ | +2 | +2 | +2 | +1 | 0 | 0 | −1 | −1 | −2 | −3 | **0** |
| $(x_i - \bar{x})^2$ | 4 | 4 | 4 | 1 | 0 | 0 | 1 | 1 | 4 | 9 | **28** |

1. Compute the mean: $\bar{x} = 6$
2. Find each deviation $x_i - \bar{x}$ (their sum is 0)
3. Square each deviation and sum: $\sum (x_i - \bar{x})^2 = 28$
4. Divide by $n - 1$: $28 / 9 = 3.11$ ← this is the sample **variance**
5. Take the square root: $s = \sqrt{3.11} = 1.76$

> Each score differs from the mean by an average of **1.76** points.

</div>

# Why Square the Deviations?
![h:250px](asset/image/ch03/squared_deviations.png)

- **Why not just add the deviations?** Deviations from the mean always sum to **0**: positives and negatives cancel
- **Why square?** Squaring removes the negative signs, so the spread adds up (sum of squares = 28). Squaring also gives extra weight to large deviations
- **Why the square root at the end?** To return to the **original units** (points, seconds, nm)

# Why $n - 1$ Instead of $n$?
<div class="grid">
<div class="fit">

- A sample SD $s$ is used to **estimate** the population SD $\sigma$
- Deviations from the sample mean $\bar{x}$ are slightly smaller than deviations from the true $\mu$, so dividing by $n$ tends to **underestimate** $\sigma$
- Dividing by the smaller $n - 1$ makes $s$ a little larger and corrects this: $s^2$ becomes an **unbiased** estimate of $\sigma^2$
- Dividing by $n$ only describes the data in hand as a whole population

</div>
<div>

![w:600px](asset/image/ch03/n_vs_n_minus_1.png)

</div>

</div>

- As $n$ grows, $n - 1$ is almost the same as $n$, so the two results get closer (difference 0.38 → 0.01 → 0.0004)

# Sample vs. Population: Which Formula?
<div class="fit dense">

| Question | Use | Divide by | Excel | Python |
| :--- | :--- | :---: | :--- | :--- |
| Are these data a **sample** used to estimate a population? | $s$, $s^2$ | $n - 1$ | `STDEV.S`, `VAR.S` | `s.std()`, `s.var()` |
| Are these data the **entire population**? | $\sigma$, $\sigma^2$ | $N$ | `STDEV.P`, `VAR.P` | `s.std(ddof=0)`, `s.var(ddof=0)` |

</div>

> Scores 5, 8, 5, 4, 6, 7, 8, 8, 3, 6 (sum of squares = 28)
> Sample: $s = \sqrt{28/9} = 1.76$, $s^2 = 3.11$ · Population: $\sigma = \sqrt{28/10} = 1.67$, $\sigma^2 = 2.80$

- The result divided by $n$ is always **smaller** than the result divided by $n - 1$
- In engineering we usually measure a sample of wafers, so we normally report **$s$**

# The Variance (變異數)
The **variance** is the standard deviation **squared**: stop before the last step (the square root).

$$
s^2 = \frac{\sum_{i=1}^{n} (x_i - \bar{x})^2}{n - 1} \qquad \sigma^2 = \frac{\sum_{i=1}^{N} (x_i - \mu)^2}{N}
$$

> Example: $s = 1.76$ → $s^2 = 3.11$ (more precisely $1.7638^2 = 3.11$)
> 150 scores with SD = 2.34 → variance = $2.34^2 = 5.48$

- The variance is rarely reported by itself, because **squared units** are hard to interpret
- It is still important: many later statistical methods are built on the variance

# Standard Deviation vs. Variance

<div class="fitter dense">

- **Same:** both measure spread, and their formulas are almost identical
- **Different:** the SD is in the **original units**; the variance is in **squared units**

> Circuit-board assembly workers average 8.6 boards per hour, with $s = 1.59$.
> SD: a worker differs from the mean by about **1.59 boards** per hour.
> Variance: $1.59^2 = 2.53$ **boards squared** per hour. Which one is easier to understand?

| | Standard deviation | Variance |
| :--- | :---: | :---: |
| Symbol (sample / population) | $s$ / $\sigma$ | $s^2$ / $\sigma^2$ |
| Unit | original unit | squared unit |
| Typical use | reporting spread | formulas and later methods |

</div>

# Range, IQR, and SD: Which Spread Measure?
<div class="fit dense">

Etch times (CH02), sorted: 41, 42, 42, 42, 43, 43, 43, 44, 44, 45, **75**

| Measure | What it uses | All 11 wafers | Without W11 (75 s) |
| :--- | :--- | :---: | :---: |
| Range | lowest and highest only | 75 − 41 = **34** | 45 − 41 = **4** |
| IQR $= Q_3 - Q_1$ | middle 50% (CH02, `QUARTILE.INC`) | 44 − 42 = **2** | 43.75 − 42 = **1.75** |
| Sample SD ($s$) | every value's distance from the mean | **9.74** | **1.20** |

</div>

- **Range:** quick but driven by the two extremes
- **IQR:** spread of the middle 50%, **resistant to outliers** (CH02)
- **SD:** uses every value, but like the mean it is **sensitive to extreme values**
- When outliers exist, report the IQR next to the SD, or note the outlier

# Box Plot (盒鬚圖)
<div class="fitter tight">

A **box plot** draws the **five-number summary**: minimum, $Q_1$, median, $Q_3$, maximum.

![h:225px](asset/image/ch03/boxplot_variability.png)

- **Box** = $Q_1$ to $Q_3$, so the box width is the **IQR**; the line inside the box is the **median**
- **Whiskers** extend to the smallest and largest values **inside the fences** $Q_1 - 1.5 \times \text{IQR}$ and $Q_3 + 1.5 \times \text{IQR}$ (CH02 rule)
- **Outliers** beyond the fences are drawn as separate points: Tool A, W11 = 75 s
- Both tools have median = 43 s, but Tool A's box is narrow (IQR = 2 s) and Tool B's is wide (IQR = 10 s)
- Quartiles: `QUARTILE.EXC`, as in Excel box plots (other methods may differ slightly, see CH02)

</div>

# Semiconductor Case: Two Deposition Tools

Film thickness (nm), target 100 nm, spec limits **LSL = 95 nm**, **USL = 105 nm** (CH01 data)

<div class="grid">
<div>

![w:640px](asset/image/ch03/deposition_tools_spread.png)

</div>
<div class="fitter dense">

| Tool | Mean | Range | $s$ | $s^2$ | $\sigma$ | Yield |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Tool A | 100.00 | 2.8 | 0.96 | 0.92 | 0.91 | 100% |
| Tool B | 100.00 | 16.0 | 5.10 | 26.00 | 4.84 | 60% |

- Same mean, but Tool B's SD is about **5.3 times** Tool A's
- 4 of Tool B's 10 wafers are out of spec; all of Tool A's are in spec

</div>
</div>

# Excel Lab
[Download Excel Lab File (ch03_lab.xlsx)](https://github.com/mingfujacky/Lecture-Statistics/raw/main/asset/data/ch03_lab.xlsx)

<div class="fit dense">

Sheet **Data**: `Wafer_ID`, `Tool_A_nm` (column B), `Tool_B_nm` (column C), rows 2–11. Sheet **Summary**: worked results plus empty cells for practice.

| Measure | Tool A formula | Tool A | Tool B |
| :--- | :--- | :---: | :---: |
| Range | `=MAX(B2:B11)-MIN(B2:B11)` | 2.8 | 16.0 |
| Sample SD ($s$) | `=STDEV.S(B2:B11)` | 0.96 | 5.10 |
| Population SD ($\sigma$) | `=STDEV.P(B2:B11)` | 0.91 | 4.84 |
| Sample variance ($s^2$) | `=VAR.S(B2:B11)` | 0.92 | 26.00 |
| Population variance ($\sigma^2$) | `=VAR.P(B2:B11)` | 0.83 | 23.40 |

</div>

# Python Lab
[Open Notebook in Colab (ch03_lab.ipynb)](https://colab.research.google.com/github/mingfujacky/Lecture-Statistics/blob/main/asset/notebook/ch03_lab.ipynb)

```python
import pandas as pd

df = pd.read_excel("asset/data/ch03_lab.xlsx", sheet_name="Data")

for col in ["Tool_A_nm", "Tool_B_nm"]:
    s = df[col]
    print(col)
    print(f"  n = {len(s)}, mean = {s.mean():.2f}")
    print(f"  Range = {s.max() - s.min():.1f}")
    print(f"  Sample SD (s)      = {s.std():.2f}")          # ddof=1 (default) -> Sample SD (s)
    print(f"  Population SD      = {s.std(ddof=0):.2f}")    # Population SD
    print(f"  Sample var (s^2)   = {s.var():.2f}")          # Sample var (s^2)
    print(f"  Population var     = {s.var(ddof=0):.2f}")    # Population var
```

# Self-Assessment
<div class="fit">

**Q1.** A data set has highest value 98 and lowest value 48. Find the exclusive range and the inclusive range.

**Q2.** For the scores 5, 8, 5, 4, 6, 7, 8, 8, 3, 6, compute the sample standard deviation $s$ and the sample variance $s^2$ by hand.

**Q3.** Treat the same 10 scores as an entire population. Compute $\sigma$ and $\sigma^2$. Why is $\sigma$ smaller than $s$?

**Q4.** The variance of a set of scores is 36. What is the standard deviation? Can you tell what the range is?

**Q5.** Tool A and Tool B both have mean thickness 100.00 nm, but $s$ = 0.96 nm and 5.10 nm. What does this tell an engineer? For the 11 etch times, which spread measure changes most when the outlier W11 = 75 s is included, and which changes least?

</div>

# Answer Key & Explanations (Q1–Q2)
**Q1.** Exclusive range = $h - l$ = 98 − 48 = **50**. Inclusive range = $h - l + 1$ = **51**.

**Q2.** Mean $\bar{x} = 60 / 10 = 6$.
Deviations: +2, +2, +2, +1, 0, 0, −1, −1, −2, −3 (sum = 0).
Squared deviations: 4, 4, 4, 1, 0, 0, 1, 1, 4, 9 → sum = 28.
$s^2 = 28 / (10 - 1) = 28 / 9 =$ **3.11**; $s = \sqrt{3.11} =$ **1.76**.

# Answer Key & Explanations (Q3–Q4)
**Q3.** $\sigma^2 = 28 / 10 =$ **2.80**; $\sigma = \sqrt{2.80} =$ **1.67**.
$\sigma$ is smaller because the same sum of squares is divided by $N = 10$ instead of $n - 1 = 9$. Dividing by the larger number gives the smaller result.

**Q4.** SD = $\sqrt{36} =$ **6**. The range **cannot** be found from the variance or SD alone: the SD describes the average distance from the mean, not the distance between the lowest and highest values.

# Answer Key & Explanations (Q5)
**Q5.** Both tools are **on target on average**, but Tool B's thickness varies much more (SD about 5.3 times Tool A's). Tool B produced 4 wafers outside 95–105 nm (yield 60%), while Tool A had 100% yield. The engineer should reduce Tool B's variability, not just check its mean.

Etch times: **range** changes most (4 → 34 s) and **SD** also jumps (1.20 → 9.74 s); the **IQR** changes least (1.75 → 2 s) because it uses only the middle 50%.

# Summary & Next Week
<div class="fit">

- **Variability** (spread) complements the average: same mean does not mean same spread
- **Range** = $h - l$ (exclusive) or $h - l + 1$ (inclusive); simple but sensitive to extremes
- **Standard deviation**: average distance from the mean; sample $s$ divides by $n - 1$, population $\sigma$ divides by $N$
- Deviations sum to 0, so we **square** them; the **square root** returns to the original units
- **Variance** = SD squared ($s^2$, $\sigma^2$); SD is preferred for reporting because it keeps the original units
- **IQR** resists outliers; range and SD do not. A **box plot** shows the five-number summary, whiskers, and outliers at a glance
- **Next week:** visualizing and exploring data

</div>
