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


# CH04: Visualizing and Exploring Data
<div class="fit">

- Explain why we **illustrate data (圖示資料)** before computing statistics, and tell a clean figure from **chart junk (圖表垃圾)**
- Build a **frequency distribution (次數分配)** by choosing **class intervals (組距)** and counting scores
- Draw and read a **histogram (直方圖)** and a **frequency polygon (次數多邊形)**
- Build a **cumulative frequency distribution (累積次數分配)** and draw an **ogive (肩形圖)**
- Describe the **shape** of a distribution: symmetric, **positively skewed (右偏)**, or **negatively skewed (左偏)**
- Choose among a **bar chart (長條圖)**, a **line chart (折線圖)**, and a **pie chart (圓餅圖)**

</div>

# Why Illustrate Data?
<div class="fit">

A list of 50 scores is hard to read. A chart shows the **shape**, the **center**, the **spread**, and unusual values at a glance.

- Look at the data **before** computing averages or running tests: the picture tells you which summary fits
- A good figure answers one question clearly and lets the reader compare values easily
- A poor figure adds decoration that hides the data or makes comparisons harder

> Example used in this chapter: 50 reading comprehension scores, from 2 to 47.

</div>

# Chart Junk vs. a Clean Figure
<div class="fit tight">

![h:330px](asset/image/ch04/chart_junk_vs_clean.png)

- **Chart junk**: 3-D effects, many colors, hatching, and decoration that do not carry information. The tilted view makes bar heights hard to compare
- **Clean figure**: one color, flat bars, labeled values, and a scale that starts at 0
- Guidelines: minimize chart junk, plan the figure before drawing it, say what the figure shows, keep labels clear, and avoid misleading scales

</div>

# Ten Ways to a Great Figure

<div style="display:grid; grid-template-columns:repeat(2, minmax(0, 1fr)); gap:12px 28px;">
<div style="order:1; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">1</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Minimize chart junk</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Remove decoration and 3-D effects.</div></div></div>
<div style="order:3; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">2</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Plan before drawing</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Sketch the figure before making it.</div></div></div>
<div style="order:5; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">3</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Be precise</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Say what you mean: no more, no less.</div></div></div>
<div style="order:7; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">4</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Label everything</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Label titles, axes, and units clearly.</div></div></div>
<div style="order:9; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">5</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Communicate one idea</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Give each figure a single main message.</div></div></div>
<div style="order:2; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">6</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Keep it balanced</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Center the title and the axis labels.</div></div></div>
<div style="order:4; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">7</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Maintain a consistent scale</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Avoid axis proportions that distort data.</div></div></div>
<div style="order:6; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">8</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Keep it simple</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Keep key details; remove distractions.</div></div></div>
<div style="order:8; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">9</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Limit the number of words</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Use short labels; explain details in the text.</div></div></div>
<div style="order:10; display:flex; align-items:center; gap:14px; padding:12px 16px; background:#F2F6FA; border-radius:8px;"><div style="flex:0 0 38px; width:38px; height:38px; border-radius:50%; background:#005A8D; color:#FFFFFF; font-weight:700; text-align:center; line-height:38px; font-size:23px;">10</div><div style="font-size:24px; line-height:1.2; color:#111111;"><strong>Check the final figure</strong><div style="font-size:21px; line-height:1.2; margin-top:4px;">Unclear message? Return to your plan.</div></div></div>
</div>

# Raw Data: Reading Comprehension Scores

<div class="fit">

**Raw data (原始資料)** are values as recorded, before sorting or grouping.

<div style="display:grid; grid-template-columns:repeat(10, minmax(0, 1fr)); width:100%; box-sizing:border-box; font-size:31px; line-height:1.2; margin:16px 0 20px 0; border:1px solid #AAB6C1;">
<div style="grid-column: 1 / -1; text-align:center; font-weight:700; padding:8px; background:#E8F1F8; border-bottom:2px solid #0072B2;">Reading comprehension scores</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1; background:#DCEEF8; font-weight:700; text-decoration:underline;">47</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">10</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">31</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">25</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">20</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1; background:#DCEEF8; font-weight:700; text-decoration:underline;">2</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">11</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">31</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">25</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">21</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">44</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">14</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">15</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">26</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">21</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">41</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">14</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">16</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">26</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">21</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">7</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">30</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">17</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">27</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">24</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">6</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">30</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">16</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">29</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">24</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">35</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">32</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">15</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">29</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">23</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">38</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">33</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">19</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">28</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">20</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">35</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">34</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">18</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">29</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">21</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">36</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">32</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">16</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">27</div>
<div style="text-align:center; padding:5px 0; border:1px solid #AAB6C1;">20</div>
</div>

- **$n = 50$**: **Min = 2**, **Max = 47** (both highlighted), **Range (全距)** = 47 − 2 = **45**
- Raw numbers hide the pattern. Next: group the scores into a **frequency distribution**

</div>

# Frequency Distributions (次數分配)
<div class="fitter dense">

A **frequency distribution** tallies how often scores occur. Scores are usually grouped into **class intervals**.

| Class interval | Midpoint | Frequency | Cumulative frequency | Cumulative % |
| :---: | :---: | :---: | :---: | :---: |
| 0–4 | 2 | 1 | 1 | 2% |
| 5–9 | 7 | 2 | 3 | 6% |
| 10–14 | 12 | 4 | 7 | 14% |
| 15–19 | 17 | 8 | 15 | 30% |
| 20–24 | 22 | 10 | 25 | 50% |
| 25–29 | 27 | 10 | 35 | 70% |
| 30–34 | 32 | 8 | 43 | 86% |
| 35–39 | 37 | 4 | 47 | 94% |
| 40–44 | 42 | 2 | 49 | 98% |
| 45–49 | 47 | 1 | 50 | 100% |
| **Total** | | **50** | | |

- The class 30–34 contains the scores 30, 31, 32, 33, and 34: **8** scores
- The frequencies add up to the number of scores: **50**

</div>

# Class Intervals (組距)
<div class="fit">

A **class interval** is a range of scores, such as 5–9. Choose its width with these rules:

1. Use a convenient width: **2, 5, 10, 15, or 20**
2. Aim for about **10 to 20** intervals covering the whole range: divide the **range** by the number of intervals you want
3. Start the lowest class at a **multiple of the class width**
4. Classes must not overlap, and together they must include every score

> Reading scores: lowest 2, highest 47, range = 47 − 2 = **45**. For 10 intervals: 45 / 10 = **4.5**, rounded to a width of **5**. Start at 0, a multiple of 5.

- Dividing the **number of scores** (50 / 10 = 5) happens to give 5 here, but the width depends on the **range**, not on how many scores there are

</div>

# Histograms (直方圖)
<div class="fit tight">

A **histogram** draws one bar for each class interval. The bar height is the **frequency**. Bars **touch**, because the scores form a continuous scale.

![h:290px](asset/image/ch04/reading_histogram.png)

- Each bar is labeled with its class and, in parentheses, its **midpoint**: the middle of the class, (lower + upper) / 2
- Most scores fall in the middle classes, 20–24 and 25–29 (10 each), and few scores are at the ends

</div>

# Reading a Frequency Table
<div class="fit">

From the table on the frequency-distribution slide:

- **Frequency**: how many scores are in that class. Class 15–19 has frequency **8**
- **Relative frequency**: frequency / total. Class 15–19: 8 / 50 = **16%**
- **Cumulative frequency**: this class plus all classes below it. Up to 19: 1 + 2 + 4 + 8 = **15**
- **Cumulative percent**: cumulative frequency / total. 15 / 50 = **30%**, so 30% of the scores are 19 or less
- Half of the scores (25 of 50) are **24 or less**, and half are 25 or more

</div>

# Frequency Polygon (次數多邊形)
<div class="fit tight">

A **frequency polygon** places a point at the **midpoint** of each class, at the height of its frequency, and joins the points with straight lines.

![h:350px](asset/image/ch04/histogram_polygon.png)

- To close the polygon, add one empty class on each side: midpoints **−3** and **52**, frequency 0
- The polygon shows the same frequencies as the histogram, and it is useful for comparing two distributions on one graph

</div>

# Cumulative Frequency and the Ogive (肩形圖)
<div class="fit tight">

An **ogive** plots **cumulative frequency**. Here each point is placed at the **upper boundary** of its class, so it shows how many scores are **at or below** that boundary.

![h:330px](asset/image/ch04/ogive.png)

- Cumulative frequencies: 1, 3, 7, 15, 25, 35, 43, 47, 49, 50
- An ogive is **S-shaped**: it starts near 0 and rises to the total, 50. It is **not** a bell-shaped curve
- Use it to read "how many scores are at or below…": 35 scores are 29.5 or less

</div>

# Shape and Skewness (偏態)
<div class="fit tight">

![h:225px](asset/image/ch04/skewness_shapes.png)

- **Symmetric (對稱)**: the two sides mirror each other; mean ≈ median
- **Positively skewed (右偏)**: a long tail to the **right**; a few large values pull the mean up, so **mean > median**
- **Negatively skewed (左偏)**: a long tail to the **left**; a few small values pull the mean down, so **mean < median**
- The 50 reading scores are roughly symmetric: mean **24.22**, median **24.50**
- **Kurtosis (峰度)**, how peaked or flat a distribution is, is introduced later with the normal distribution

</div>

# Bar Charts (長條圖)
<div class="grid">
<div>

![w:620px](asset/image/ch04/bar_chart.png)

</div>
<div class="fit">

- Use a **bar chart** to compare **categories**, such as defect types
- The bars are **separated by gaps**, because the categories are not a continuous scale
- Categories can be reordered, for example from most to least frequent
- Start the value axis at **0**, so bar lengths are not exaggerated
- Particles are the most common defect: **42** of 100

</div>
</div>

# Column Charts (直條圖)
<div class="grid">
<div>

![w:620px](asset/image/ch04/column_chart.png)

</div>
<div class="fit">

- A **column chart** compares categories using **vertical columns**. The height of each column shows its value
- Here, each column is the **total** number of discussion responses from 15 students on one day
- Responses fell from **130** on Monday to **103** on Thursday, then rose to **148** on Friday
- Across the whole week: **602** responses
- Keep days in time order, and start the value axis at **0**

<p style="font-size:20px; color:#333333; margin-top:18px;">Source: Salkind (2017), Appendix C, Chapter 4 Data Set 2.</p>

</div>
</div>

# Column Charts vs. Bar Charts
<div class="fitter dense">

<div style="text-align:center;">

![w:1140px](asset/image/ch04/column_vs_bar.png)

</div>

| | Column chart (直條圖) | Bar chart (長條圖) |
| :--- | :--- | :--- |
| **Orientation** | Vertical columns; compare **heights** | Horizontal bars; compare **lengths** |
| **Best use** | Short category labels, ordered or discrete periods (Mon to Fri, Lot 1 to Lot 5), or quick height comparison | Long category names (no rotated labels needed), or many categories ranked from highest to lowest |

- **Column and bar charts have gaps** (discrete categories); **histogram bars touch** (continuous intervals)

</div>

# Line Charts (折線圖)
<div class="grid">
<div>

![w:620px](asset/image/ch04/line_chart.png)

</div>
<div class="fit">

- Use a **line chart** to show how a value changes **over time** or along an ordered scale
- Points are joined in order, so the **trend** is easy to see
- Weekly yield fell from 97.0% in week 2 to **92.0% in week 7**, then recovered to 97.5% in week 12
- Average yield over the 12 weeks: **95.47%**

</div>
</div>

# Pie Charts (圓餅圖)
<div class="grid">
<div>

![w:560px](asset/image/ch04/pie_chart.png)

</div>
<div class="fit">

- Use a **pie chart** to show how a **whole** is divided into a **few categories**
- Each slice is a share of the total, and the shares add up to **100%**
- Label each slice with its category, count, and percent
- Avoid pie charts for many categories, for values that are not parts of one whole, or for comparing close values: a bar chart is easier to read
- Particles: 42% · Scratches: 25% · Pattern defects: 18% · Contamination: 10% · Other: 5%

</div>
</div>

# Which Chart Should You Use?
<div class="fit dense">

| Question | Data | Chart |
| :--- | :--- | :--- |
| How are the values of one numeric variable distributed? | Numeric scores, grouped into classes | Histogram or frequency polygon |
| How many values are at or below a point? | Cumulative frequencies | Ogive |
| How do categories compare? | Category counts | Bar chart |
| How does a value change over time? | Time series | Line chart |
| How is a whole divided into a few parts? | Parts of one total | Pie chart |

- Histograms: bars touch. Bar charts: bars have gaps
- Whatever the chart, keep it clean, label the axes, and use a scale that does not mislead

</div>

# Semiconductor Case: Two Deposition Tools
<div class="fitter tight">

Simulated example data: film thickness (nm), 50 wafers per tool. Target 100 nm, spec limits **LSL = 95 nm**, **USL = 105 nm**.

<div class="grid">
<div>

![w:640px](asset/image/ch04/semiconductor_case.png)

</div>
<div class="dense">

| Tool | Mean | Median | $s$ | Min | Max | Yield |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Tool A | 99.90 | 99.85 | 1.03 | 97.9 | 102.1 | 100% |
| Tool B | 100.00 | 99.25 | 4.37 | 93.3 | 114.1 | 80% |

- Both means are near 100 nm, but Tool B's sample SD is about **4.3 times** Tool A's
- Tool B: 5 wafers below 95 nm and 5 above 105 nm, with a right tail (positively skewed)
- Particles are the largest defect type (42 of 100); the lowest weekly yield is week 7 (92.0%)

</div>
</div>

</div>

# Excel Lab
[Download Excel Lab File (ch04_lab.xlsx)](https://github.com/mingfujacky/Lecture-Statistics/raw/main/asset/data/ch04_lab.xlsx)

<div class="fitter dense">

Sheets: **reading_scores** (`Reading_Score`, B2:B51), **wafer_thickness**, **defect_types**, **weekly_yield**, and **Summary** (worked formulas).

1. **Frequency**: on **Summary**, classes are in A3:B12. In E3 enter `=COUNTIFS(reading_scores!$B$2:$B$51,">="&A3,reading_scores!$B$2:$B$51,"<="&B3)` and fill down to E12. Total: `=SUM(E3:E12)` → 50
2. **Check with FREQUENCY**: select H3:H13 and enter `=FREQUENCY(reading_scores!$B$2:$B$51,$B$3:$B$12)` (an array formula)
3. **Cumulative frequency**: F3 `=E3`, F4 `=F3+E4`, fill down. Cumulative %: G3 `=F3/$E$13`
4. **Histogram**: select the frequencies, then **Insert → Chart → Histogram** (or a column chart, then set Gap Width to 0%)
5. **Bar, line, pie**: select **defect_types** → Insert → Bar or Pie; select **weekly_yield** → Insert → Line
6. **Wafers**: compare Tool A and Tool B with `=AVERAGE(...)`, `=STDEV.S(...)`, and in-spec counts `=COUNTIFS(range,">=95",range,"<=105")`

</div>

# Python Lab

[Open Notebook in Colab (ch04_lab.ipynb)](https://colab.research.google.com/github/mingfujacky/Lecture-Statistics/blob/main/asset/notebook/ch04_lab.ipynb)

[Open Notebook in VS Code (ch04_lab.ipynb)](asset/notebook/ch04_lab.ipynb)


# Self-Assessment
<div class="fit">

**Q1.** The 50 reading scores range from 2 to 47. Using about 10 class intervals, what class width should you choose? Why is dividing the number of scores by 10 not the right rule?

**Q2.** Using the reading-score frequency distribution, find the frequency, midpoint, and cumulative frequency of the class 25–29. What percent of the scores are 29 or less?

**Q3.** A distribution has a long tail to the right. Is it positively or negatively skewed? Is the mean larger or smaller than the median? What about the 50 reading scores (mean 24.22, median 24.50)?

**Q4.** Choose the best chart for each: (a) number of defects of each type; (b) yield each week for 12 weeks; (c) share of 100 defects by type, with 5 types; (d) distribution of 50 film-thickness values.

**Q5.** Tool A and Tool B both have mean thickness near 100 nm. Use the semiconductor table to explain why the two tools are not equally good, and state each tool's yield.

</div>

# Answer Key & Explanations (Q1–Q2)
**Q1.** Range = 47 − 2 = **45**. 45 / 10 = **4.5**, rounded to a convenient width of **5**. The class width depends on the **range** of the data, not on the number of scores. 50 / 10 = 5 gives the same width here only by coincidence.

**Q2.** Class 25–29: frequency **10**, midpoint (25 + 29) / 2 = **27**, cumulative frequency **35**. Percent of scores 29 or less: 35 / 50 = **70%**.

# Answer Key & Explanations (Q3–Q4)
**Q3.** A long tail to the right is **positively skewed**. The few large values pull the mean up, so the **mean is larger than the median**. The reading scores are **roughly symmetric**, because the mean (24.22) and the median (24.50) are very close.

**Q4.** (a) **Bar chart**: compare categories. (b) **Line chart**: change over time. (c) **Pie chart**: parts of one whole, with only a few categories (a bar chart also works). (d) **Histogram**: distribution of a numeric variable.

# Answer Key & Explanations (Q5)
**Q5.** The means are almost the same (Tool A **99.90** nm, Tool B **100.00** nm), so the mean alone hides the difference. Tool B is much more spread out: sample SD **4.37** nm vs. **1.03** nm, and its values run from 93.3 to 114.1 nm with a tail to the right. Tool A has **0** wafers outside 95–105 nm, yield **100%**. Tool B has 5 wafers below 95 nm and 5 above 105 nm, yield **80%**. Tool B needs less variability, not a different average.

# Summary
<div class="fit">

- **Illustrate data first**: a clean chart shows shape, center, spread, and unusual values; avoid **chart junk**
- **Frequency distribution**: group scores into **class intervals**; choose the width from the **range** (about 10–20 classes, convenient widths 2, 5, 10, 15, 20)
- **Histogram**: bars touch, one bar per class. **Frequency polygon**: points at class midpoints, joined by lines
- **Cumulative frequency** adds each class to all classes below it; an **ogive** is **S-shaped**
- **Skewness**: positive (tail right, mean > median), negative (tail left, mean < median), symmetric (mean ≈ median)
- **Bar chart**: compare categories. **Line chart**: change over time. **Pie chart**: parts of a whole
- Same mean does not mean same process: the wafer histograms showed Tool B's wider, skewed spread and lower yield

</div>
