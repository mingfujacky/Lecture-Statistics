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

# CH05: Understanding Correlation
<div class="fit">

- Draw and read a **scatterplot (散布圖)** of paired data
- Compute and interpret the **Pearson correlation coefficient (皮爾森相關係數)** $r$
- Read a **correlation matrix (相關矩陣)**; interpret $r^2$, the **coefficient of determination (決定係數)**
- Explain why **correlation does not imply causation**
- Compute a **partial correlation (偏相關)**
- Choose the appropriate correlation coefficient for the types of data

</div>

# From One Variable to Two
<div class="fit dense">

| Earlier chapters | This chapter |
| :--- | :--- |
| **One variable (單變量)**: center, spread, and shape | **Two variables (雙變量)**: how do they change together? |
| Example: mean film thickness of 100 nm | Example: do longer deposition times go with thicker films? |
| Each case: one measurement | Each case: one **pair** of measurements $(X, Y)$ |

- A **correlation coefficient (相關係數)** summarizes the **direction** and **strength** of a relationship
- The **Pearson product-moment correlation** $r_{XY}$ measures a **linear** relationship between two quantitative variables
- Its value is always between $-1$ and $+1$

> Correlation describes a **group**: a general tendency, not a rule for every case.

</div>

# Positive and Negative Correlations
<div class="fit tight">

![w:1120px](asset/image/ch05/correlation_directions.png)

- **Positive (direct):** $X$ and $Y$ tend to **increase together**, like deposition time and thickness
- **Negative (indirect):** as $X$ increases, $Y$ tends to **decrease**, like resistance and current at fixed voltage
- $r$ near $0$: little or no **linear** relationship. Above: illustrative data
- **Sign** = direction; $|r|$ = strength. **Negative** does not mean weak or bad

</div>

# Raw Data: Ten Paired Observations
<div class="fit dense">

Ten participants each provide two scores. **Keep each participant's values together.**

| Participant | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | Sum |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $X$ | 2 | 4 | 5 | 6 | 4 | 7 | 8 | 5 | 6 | 7 | **54** |
| $Y$ | 3 | 2 | 6 | 5 | 3 | 6 | 5 | 4 | 4 | 5 | **43** |

- Participant 1: $(X, Y) = (2, 3)$. Participant 2: $(X, Y) = (4, 2)$
- $n = 10$ pairs; $X$ ranges from 2 to 8, and $Y$ ranges from 2 to 6
- Mean of $X$: $\bar{x} = 54 / 10 = 5.4$. Mean of $Y$: $\bar{y} = 43 / 10 = 4.3$

> Look at the table: do participants with a high $X$ tend to have a high $Y$? It is easier to answer after drawing a picture.

</div>

# Scatterplots (散布圖)
<div class="grid">
<div>

![w:590px](asset/image/ch05/paired_data_scatter.png)

</div>
<div class="fit">

1. Put $X$ on the **horizontal** axis and $Y$ on the **vertical** axis
2. Label both axes and choose scales that include all values
3. Draw **one point for each pair**: $(2, 3)$ goes 2 units across and 3 units up
4. Look for **direction**, **strength**, **shape**, and **outliers**

These points tend to rise from lower left to upper right: a **positive** relationship.

</div>
</div>

# From Deviations to Correlation
<div class="grid">
<div>

![w:560px](asset/image/ch05/covariance_quadrants.png)

</div>
<div class="fitter tight">

In CH03, each deviation $x_i - \bar{x}$ was **squared**. Now **multiply** the two deviations of each pair.

$$
s_{xy} = \frac{\sum (x_i-\bar{x})(y_i-\bar{y})}{n-1}
$$

- **Covariance (共變異數)** $s_{xy}$: positive if the deviations usually have the same sign; negative if they usually have opposite signs
- Covariance depends on the **units**. Divide by both standard deviations to standardize it:

$$
r = \frac{s_{xy}}{s_x s_y}
$$

- Pearson $r$ has **no units** and stays between $-1$ and $+1$. Numbers in the figure are participant IDs

</div>
</div>

# Pearson Correlation: Step by Step
<div class="fitter dense tight">

| Participant | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | Sum |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $X$ | 2 | 4 | 5 | 6 | 4 | 7 | 8 | 5 | 6 | 7 | **54** |
| $Y$ | 3 | 2 | 6 | 5 | 3 | 6 | 5 | 4 | 4 | 5 | **43** |
| $X^2$ | 4 | 16 | 25 | 36 | 16 | 49 | 64 | 25 | 36 | 49 | **320** |
| $Y^2$ | 9 | 4 | 36 | 25 | 9 | 36 | 25 | 16 | 16 | 25 | **201** |
| $XY$ | 6 | 8 | 30 | 30 | 12 | 42 | 40 | 20 | 24 | 35 | **247** |

**Equivalent formula** using only the totals:

$$
r = \frac{n\sum XY - \sum X\sum Y}{\sqrt{[n\sum X^2-(\sum X)^2][n\sum Y^2-(\sum Y)^2]}}
= \frac{10(247)-(54)(43)}{\sqrt{[10(320)-54^2][10(201)-43^2]}}
$$

$$
r = \frac{148}{\sqrt{284 \times 161}} = \frac{148}{213.83} = \mathbf{0.692}
$$

Check by deviations: $\sum (x_i-\bar{x})(y_i-\bar{y}) = 14.8$, $\sum (x_i-\bar{x})^2 = 28.4$, $\sum (y_i-\bar{y})^2 = 16.1$, so $r = 14.8 / \sqrt{28.4 \times 16.1} = 0.692$.

</div>

# Conditions and Restricted Range
<div class="fit dense tight">

**Before interpreting Pearson $r$, draw a scatterplot and check:**

- The data are **paired**: both values come from the same person, wafer, or lot
- Both variables are **quantitative**, and the relationship is approximately **linear**
- Both variables **vary**: if one is constant, the denominator is 0 and $r$ is **undefined**
- Look for **outliers**, which can change $r$ a great deal

**Restricted range (全距受限):** with only a narrow part of the possible values, $|r|$ is often smaller.

| Simulated deposition data | Deposition time | $n$ | Pearson $r$ |
| :--- | :--- | :---: | :---: |
| All original lots | 10–21 min | 12 | 0.976 |
| Narrow range only | 12–14 min | 3 | 0.500 |

- Collect data that cover the range you want to study, and measure precisely

</div>

# Nonlinear Relationships and Outliers
<div class="fit tight">

![w:1120px](asset/image/ch05/nonlinear_outliers.png)

- **Left:** $Y=X^2$ is a perfectly predictable **curve**, but Pearson $r=0$: no linear trend
- **Right:** adding the simulated point $(9,1)$ changes $r$ from **0.692** to **0.124**
- Investigate an **outlier (離群值)** before removing it: it may be an error or a real problem

</div>

# The Correlation Matrix (相關矩陣)
<div class="fit dense">

A **correlation matrix** shows the correlation for every pair among several variables.

| | Income | Education | Attitude | Vote |
| :--- | :---: | :---: | :---: | :---: |
| **Income** | 1.00 | **0.574** | −0.080 | −0.291 |
| **Education** | **0.574** | 1.00 | −0.149 | −0.199 |
| **Attitude** | −0.080 | −0.149 | 1.00 | −0.169 |
| **Vote** | −0.291 | −0.199 | −0.169 | 1.00 |

- **Diagonal:** every variable correlates perfectly with itself, so each value is **1.00**
- **Symmetric:** $r_{XY} = r_{YX}$. Income and education: **0.574**, the strongest relationship here
- Number of distinct pairs for $k$ variables: $k(k-1)/2$. For $k = 4$: $4 \times 3 / 2 =$ **6**
- Income and vote: **−0.291**; in this sample, higher income tends to go with a lower chance of voting

</div>

# Interpreting $r$ and $r^2$
<div class="fitter dense tight">

<div class="grid">
<div>

| $\lvert r\rvert$ | Rough interpretation |
| :---: | :--- |
| 0.8 to 1.0 | Very strong |
| 0.6 to 0.8 | Strong |
| 0.4 to 0.6 | Moderate |
| 0.2 to 0.4 | Weak |
| 0.0 to 0.2 | Weak or none |

</div>
<div>

- **Coefficient of determination** $r^2$: fraction of the variance in one variable explained by a linear relationship with the other
- **Unexplained fraction**: $1-r^2$ (coefficient of alienation)
- Ten paired scores: $r=0.692$ → $r^2=0.479$; unexplained = **0.521**
- The strength labels are only a rough guide

</div>
</div>

![w:1000px](asset/image/ch05/shared_variance_r2.png)

</div>

# Correlation Does Not Imply Causation
<div class="fit tight">

Ten cities: ice cream and crime have **$r=0.743$**. Should the city ban ice cream?

![w:1120px](asset/image/ch05/ice_cream_confounding.png)

- **Confounding variable (干擾變數):** warm weather can increase both ice cream sales and crime
- Other explanations: **reverse causation** ($Y$ affects $X$) or **coincidence**
- **Residual (殘差):** observed value − value expected from temperature (plotted on the right)

</div>

# Partial Correlation (偏相關)
<div class="fitter dense tight">

**Partial correlation** measures the linear relationship between $X$ and $Y$ after removing the linear effect of a third variable $Z$.

$X$ = ice cream, $Y$ = crime rate, $Z$ = outside temperature:
$r_{XY} = 0.743$, $r_{XZ} = 0.704$, $r_{YZ} = 0.655$

$$
r_{XY\cdot Z} = \frac{r_{XY}-r_{XZ}r_{YZ}}{\sqrt{(1-r_{XZ}^2)(1-r_{YZ}^2)}}
= \frac{0.743-(0.704)(0.655)}{\sqrt{(1-0.704^2)(1-0.655^2)}} = \mathbf{0.525}
$$

| | Correlation | Squared correlation |
| :--- | :---: | :---: |
| Ice cream and crime | 0.743 | 0.552 (55.2%) |
| Controlling for temperature | 0.525 | 0.276 (27.6%) |

- The relationship becomes **weaker**, but it does **not** disappear completely
- The same result is the Pearson correlation between the two sets of **residuals**

</div>

# Choosing a Correlation Coefficient
<div class="fit dense">

| Coefficient | Variable $X$ | Variable $Y$ | Semiconductor example |
| :--- | :--- | :--- | :--- |
| **Pearson** $r$ | Quantitative | Quantitative | Deposition time and film thickness |
| **Spearman** $\rho$ | Ordinal (ranked) | Ordinal (ranked) | Surface-quality grade and reliability rating |
| **Point-biserial** | Binary | Quantitative | Tool (A or B) and film thickness |
| **Phi** $\phi$ | Binary | Binary | Shift (day or night) and test result (pass or fail) |

- **Spearman (史皮爾曼等級相關):** convert values to ranks, then compute Pearson $r$ on the ranks. It measures a **monotonic** relationship: $Y$ tends to move consistently in one direction as $X$ increases
- **Tied values** receive the average of their ranks. Encode a binary variable as **0** and **1**; Pearson's formula then also gives point-biserial and phi
- For nominal variables with **more than two** categories, use other methods for categorical data, such as a chi-square test

</div>

# Semiconductor Case: Raw Data
<div class="fitter dense tight">

**Simulated example data:** 12 wafer lots. Each row keeps all measurements of the same lot together.

<table style="width:100%;">
<thead><tr><th style="text-align:left;padding:2px 10px;">Lot</th><th style="text-align:center;padding:2px 10px;">Time (min)</th><th style="text-align:center;padding:2px 10px;">Thickness (nm)</th><th style="text-align:center;padding:2px 10px;">Energy (kWh)</th><th style="text-align:center;padding:2px 10px;">Wafers processed</th><th style="text-align:center;padding:2px 10px;">Defective wafers</th></tr></thead>
<tr><td style="text-align:left;padding:2px 10px;">W01</td><td style="text-align:center;padding:2px 10px;">10</td><td style="text-align:center;padding:2px 10px;">61</td><td style="text-align:center;padding:2px 10px;">53</td><td style="text-align:center;padding:2px 10px;">46</td><td style="text-align:center;padding:2px 10px;">15</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W02</td><td style="text-align:center;padding:2px 10px;">11</td><td style="text-align:center;padding:2px 10px;">60</td><td style="text-align:center;padding:2px 10px;">40</td><td style="text-align:center;padding:2px 10px;">26</td><td style="text-align:center;padding:2px 10px;">10</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W03</td><td style="text-align:center;padding:2px 10px;">12</td><td style="text-align:center;padding:2px 10px;">65</td><td style="text-align:center;padding:2px 10px;">39</td><td style="text-align:center;padding:2px 10px;">18</td><td style="text-align:center;padding:2px 10px;">6</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W04</td><td style="text-align:center;padding:2px 10px;">13</td><td style="text-align:center;padding:2px 10px;">69</td><td style="text-align:center;padding:2px 10px;">69</td><td style="text-align:center;padding:2px 10px;">39</td><td style="text-align:center;padding:2px 10px;">13</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W05</td><td style="text-align:center;padding:2px 10px;">14</td><td style="text-align:center;padding:2px 10px;">67</td><td style="text-align:center;padding:2px 10px;">49</td><td style="text-align:center;padding:2px 10px;">45</td><td style="text-align:center;padding:2px 10px;">13</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W06</td><td style="text-align:center;padding:2px 10px;">15</td><td style="text-align:center;padding:2px 10px;">74</td><td style="text-align:center;padding:2px 10px;">38</td><td style="text-align:center;padding:2px 10px;">21</td><td style="text-align:center;padding:2px 10px;">7</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W07</td><td style="text-align:center;padding:2px 10px;">16</td><td style="text-align:center;padding:2px 10px;">73</td><td style="text-align:center;padding:2px 10px;">39</td><td style="text-align:center;padding:2px 10px;">25</td><td style="text-align:center;padding:2px 10px;">9</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W08</td><td style="text-align:center;padding:2px 10px;">17</td><td style="text-align:center;padding:2px 10px;">78</td><td style="text-align:center;padding:2px 10px;">21</td><td style="text-align:center;padding:2px 10px;">13</td><td style="text-align:center;padding:2px 10px;">4</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W09</td><td style="text-align:center;padding:2px 10px;">18</td><td style="text-align:center;padding:2px 10px;">76</td><td style="text-align:center;padding:2px 10px;">67</td><td style="text-align:center;padding:2px 10px;">49</td><td style="text-align:center;padding:2px 10px;">16</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W10</td><td style="text-align:center;padding:2px 10px;">19</td><td style="text-align:center;padding:2px 10px;">82</td><td style="text-align:center;padding:2px 10px;">63</td><td style="text-align:center;padding:2px 10px;">49</td><td style="text-align:center;padding:2px 10px;">18</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W11</td><td style="text-align:center;padding:2px 10px;">20</td><td style="text-align:center;padding:2px 10px;">85</td><td style="text-align:center;padding:2px 10px;">56</td><td style="text-align:center;padding:2px 10px;">38</td><td style="text-align:center;padding:2px 10px;">11</td></tr>
<tr><td style="text-align:left;padding:2px 10px;">W12</td><td style="text-align:center;padding:2px 10px;">21</td><td style="text-align:center;padding:2px 10px;">84</td><td style="text-align:center;padding:2px 10px;">39</td><td style="text-align:center;padding:2px 10px;">33</td><td style="text-align:center;padding:2px 10px;">13</td></tr>
</table>

</div>

# <span style="font-size:0.76em;">Semiconductor Case: Deposition Time and Thickness</span>
<div class="fitter dense tight">

![w:1100px](asset/image/ch05/semiconductor_deposition.png)

| Simulated data | Pearson $r$ | $r^2$ | Spearman $\rho$ |
| :--- | :---: | :---: | :---: |
| Original 12 lots | 0.976 | 0.952 | 0.965 |
| With outlier W13 (22 min, 55 nm) | 0.502 | 0.252 | 0.544 |

One unusual lot changes a very strong relationship into a moderate one. **Investigate W13.**

</div>

# Semiconductor Case: A Hidden Third Variable
<div class="fit tight">

![w:1100px](asset/image/ch05/semiconductor_confounding.png)

- *Simulated data.* Energy and defective wafers appear strongly related: **$r=0.822$**
- Larger lots use more energy (**0.858**) and have more defective wafers (**0.959**)
- Controlling for wafers processed: **partial $r=-0.007$**, nearly zero
- This does **not** show that reducing energy use would reduce defective wafers

</div>

# Excel Lab
[Download Excel Lab File (ch05_lab.xlsx)](https://github.com/mingfujacky/Lecture-Statistics/raw/main/asset/data/ch05_lab.xlsx)

<div class="fitter dense tight">

**paired_scores**: $X$ in B2:B11, $Y$ in C2:C11. Worked answers are on **Summary**; semiconductor sheets contain simulated data.

1. **Pearson $r$ and $r^2$**: `=CORREL(paired_scores!B2:B11,paired_scores!C2:C11)` → 0.692. `=RSQ(paired_scores!C2:C11,paired_scores!B2:B11)` → 0.479
2. **Scatterplot**: select B1:C11 → **Insert → Scatter** (markers only); add axis titles
3. **Correlation matrix**: on **Summary**, enter `=CORREL(...)` for each pair of variables, or use **Data → Data Analysis → Correlation**
4. **Spearman**: on **Summary**, H6 `=RANK.AVG(paired_scores!B2,paired_scores!$B$2:$B$11,1)`. Fill down to H15; do the same in I6:I15 for column C. Then `=CORREL(H6:H15,I6:I15)` → 0.712
5. **Partial correlation**: **Summary** B18:D18 contain $r_{XY}$, $r_{XZ}$, $r_{YZ}$. In E18 enter `=(B18-C18*D18)/SQRT((1-C18^2)*(1-D18^2))` → 0.525
6. **Outlier**: on **semiconductor_deposition**, compare rows 2–13 (original) with rows 2–14 (including W13)

</div>

# Python Lab

[Open Notebook in Colab (ch05_lab.ipynb)](https://colab.research.google.com/github/mingfujacky/Lecture-Statistics/blob/main/asset/notebook/ch05_lab.ipynb)

[Open Notebook in VS Code (ch05_lab.ipynb)](asset/notebook/ch05_lab.ipynb)

# Self-Assessment
<div class="fitter dense tight">

**Q1.** Order from **weakest to strongest**: $0.36$, $-0.82$, $0.65$, $-0.20$.

**Q2.** Five simulated wafers: $X=1,2,3,4,5$ (process setting), $Y=10,8,9,6,7$ (defect count). Compute Pearson $r$ by hand and interpret it.

<div class="grid" style="align-items:center; gap:20px;">
<div>

**Q3.** (a) If $r^2=0.64$, find the possible values of $r$ and the unexplained fraction.

(b) In this simulated data, which two **different** variables are most strongly related? How many distinct variable pairs are there?

</div>
<div>

| | Energy | Wafers | Defects |
| :--- | :---: | :---: | :---: |
| **Energy** | 1.00 | 0.858 | 0.822 |
| **Wafers** | 0.858 | 1.00 | 0.959 |
| **Defects** | 0.822 | 0.959 | 1.00 |

Wafers = wafers processed; Defects = defective wafers.

</div>
</div>

**Q4.** Choose Pearson, Spearman, point-biserial, or phi: (a) chamber temperature and etch rate; (b) scratch severity (low, medium, high) and inspection priority rank; (c) tool A or B and film thickness; (d) day or night shift and pass or fail.

**Q5.** (a) Why did $r$ fall from 0.976 to 0.502 with W13, and should W13 be deleted immediately? (b) Would reducing energy necessarily reduce defective wafers? (c) Yield rises and then falls with temperature, but $r\approx0$. Are they unrelated?

</div>

# Answer Key & Explanations (Q1–Q2)
<div class="fitter dense tight">

**Q1.** Compare absolute values: **$-0.20$, $0.36$, $0.65$, $-0.82$**. The sign shows direction only; $-0.82$ is the strongest relationship.

**Q2.** $\bar{x} = 15/5 = 3$ and $\bar{y} = 40/5 = 8$.

| $X$ | $Y$ | $X-\bar{x}$ | $Y-\bar{y}$ | $(X-\bar{x})(Y-\bar{y})$ | $(X-\bar{x})^2$ | $(Y-\bar{y})^2$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 10 | −2 | 2 | −4 | 4 | 4 |
| 2 | 8 | −1 | 0 | 0 | 1 | 0 |
| 3 | 9 | 0 | 1 | 0 | 0 | 1 |
| 4 | 6 | 1 | −2 | −2 | 1 | 4 |
| 5 | 7 | 2 | −1 | −2 | 4 | 1 |
| **15** | **40** | **0** | **0** | **−8** | **10** | **10** |

$$
r=\frac{\sum(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum(x_i-\bar{x})^2\sum(y_i-\bar{y})^2}}
=\frac{-8}{\sqrt{10\times10}}=-\mathbf{0.80}
$$

A **very strong negative** linear relationship: higher settings tend to have fewer defects. $r^2 = 0.64$, so 64% of the variance in defect count is explained by the linear relationship.

</div>

# Answer Key & Explanations (Q3–Q4)
<div class="fit">

**Q3.** (a) $r = \sqrt{0.64} = +0.80$ or $r = -\sqrt{0.64} = -0.80$, because both $(+0.80)^2$ and $(-0.80)^2$ equal $0.64$. Squaring removes the sign; use the scatterplot to find the direction. Both values are **very strong**.

Unexplained fraction: $1 - 0.64 =$ **0.36 (36%)**.

(b) The strongest relationship is between **wafers processed and defective wafers**: **0.959**. Ignore the diagonal values of 1.00. With $k=3$ variables, there are $3 \times 2 / 2 =$ **3** distinct pairs.

**Q4.**

- (a) **Pearson**: both variables are quantitative; check that the relationship is linear
- (b) **Spearman**: both variables are ordinal (ordered categories or ranks)
- (c) **Point-biserial**: one binary variable and one quantitative variable
- (d) **Phi**: both variables are binary

</div>

# Answer Key & Explanations (Q5)
<div class="fit">

**Q5.** (a) W13 has the longest deposition time but the smallest thickness, which goes **against** the positive trend. Large deviations receive a large weight in Pearson $r$. **Do not delete it immediately**: check for a measurement or recording error, and check whether the process actually failed. Report any exclusion and the reason.

(b) **No.** Energy and defective wafers are correlated because both increase with the **number of wafers processed**. The partial correlation is **$-0.007$**, nearly zero. Comparing defect rates (defective wafers divided by wafers processed) helps account for lot size. A controlled experiment would provide stronger evidence about cause and effect.

(c) **No.** The yield curve is a **nonlinear** relationship. Pearson $r$ measures only linear association, so a value near zero can still hide a strong curved pattern. Always inspect the **scatterplot**.

</div>

# Summary
<div class="fit">

- A **scatterplot (散布圖)** shows the direction, strength, and shape of paired data; draw it **before** computing $r$
- **Pearson $r$** ranges from $-1$ to $+1$ and measures a **linear** relationship; it is covariance divided by both standard deviations
- The **sign** gives direction; $|r|$ gives strength. **$r^2$** is the explained fraction of variance, and **$1-r^2$** is unexplained
- Pearson $r$ can miss **curved** relationships and is affected by **outliers** and **restricted ranges**
- **Correlation does not imply causation.** **Partial correlation** controls for a third variable
- Choose **Pearson**, **Spearman**, **point-biserial**, or **phi** according to the types of variables

</div>
