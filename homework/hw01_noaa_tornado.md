# Homework 1: NOAA Tornado Width and Severity

**National Yang Ming Chiao Tung University**  
**Post-baccalaureate Program in Electronics and Photonics**  
**Engineering Statistics (520010) · 115-2**

| Item | Detail |
| :--- | :--- |
| Assignment | Homework 1 |
| Placement | After Week 4 (CH01–CH04: data and sampling, central tendency, variability and box plots, visualizing data) |
| Total | **100 points** |
| Tools | Excel **and** Python / Pandas |
| Due | As announced by the instructor |
| Case | Real NOAA tornado records, 2023 and most of 2024, from *Grokking Statistics*, Chapter 2 |

## Learning objectives

After completing this homework, you should be able to:

1. Describe where a real public dataset comes from, and name limitations that the numbers themselves do not show.
2. Explain why an official database can still be treated as a **sample**.
3. Compute and interpret the mean, median, sample standard deviation, quartiles, and IQR.
4. Recognize **right skew**, and choose median + IQR rather than mean + SD when a long tail distorts the mean and the SD.
5. Use a histogram, including a check of the number of bins, and a grouped box plot.
6. Compare groups with `COUNTIF`, conditional quartiles, and Pandas `groupby`.
7. Explain why a small group's IQR can look "more consistent" just because the sample is small.

## Dataset overview

The file contains **3,210 tornado records** and **36 columns** from the NOAA Storm Events Database. The records run from **2023-01-02 11:47** to **2024-11-20 17:00**. Every row is a tornado event.

NOAA is an authoritative weather source, but the records are assembled from a mix of sources: weather radar, local weather stations, storm surveys, and manual reports from spotters, emergency managers, and the public. A recorded width or rating is therefore a documented observation, not a perfect measurement of every tornado that occurred.

Two columns are central to this homework:

| Column | Meaning |
| :--- | :--- |
| `TOR_WIDTH` | Maximum tornado path width, in **yards** |
| `TOR_F_SCALE` | Enhanced Fujita rating. **EF0** is the least severe rated category and **EF5** is the most destructive. **EFU** means the rating is **undefined**: there was not enough evidence to assign an EF rating. This extract has **no EF5** records. |

Other useful columns:

| Column | Meaning |
| :--- | :--- |
| `EVENT_ID` | Unique event identifier |
| `BEGIN_DATETIME` | Start date and time |
| `STATE_ABBR` | State abbreviation |
| `TOR_LENGTH` | Path length, in miles |
| `SOURCE` | Who reported the event |
| `INJURIES_DIRECT` | Direct injuries |
| `DEATHS_DIRECT` | Direct deaths |
| `DAMAGE_PROPERTY_NUM` | Estimated property damage, in US dollars |

The original column names in this extract are `BEGIN_DATETIME`, `STATE_ABBR`, and `DAMAGE_PROPERTY_NUM`.

## Files and links

| File | Local path | Online copy |
| :--- | :--- | :--- |
| Excel starter workbook | [asset/data/hw01_noaa_tornado.xlsx](../asset/data/hw01_noaa_tornado.xlsx) | [GitHub raw Excel](https://github.com/mingfujacky/Lecture-Statistics/raw/main/asset/data/hw01_noaa_tornado.xlsx) |
| Python starter notebook | [asset/notebook/hw01_noaa_tornado.ipynb](../asset/notebook/hw01_noaa_tornado.ipynb) | [Open in Colab](https://colab.research.google.com/github/mingfujacky/Lecture-Statistics/blob/main/asset/notebook/hw01_noaa_tornado.ipynb) |

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mingfujacky/Lecture-Statistics/blob/main/asset/notebook/hw01_noaa_tornado.ipynb)

The GitHub and Colab links point to the course repository paths prepared for this homework. They will work after the files are published there. Until then, use the local files.

### Excel workbook sheets

| Sheet | What to do |
| :--- | :--- |
| `README` | Read the instructions and the data dictionary |
| `tornado_data` | All 3,210 rows and all 36 columns. Do not overwrite this sheet |
| `Part2_Overall` | Fill the yellow cells for the overall `TOR_WIDTH` summaries |
| `Part3_By_EF_Scale` | Fill the yellow cells for `TOR_WIDTH` grouped by `TOR_F_SCALE` |

### Conventions used for grading

- Quartiles: **inclusive** rule, Excel `QUARTILE.INC`, Pandas `quantile` default (`linear`).
- Standard deviation: **sample** standard deviation, Excel `STDEV.S`, Pandas `std(ddof=1)`.
- Group order: `EFU`, `EF0`, `EF1`, `EF2`, `EF3`, `EF4`.
- Round reported means and standard deviations to **2 decimal places**. Counts are integers. Quartiles in this dataset are whole numbers or end in `.5`.

## Part 1 — Understanding real-world data and bias (20 points)

Answer in complete sentences. A short paragraph for each question is enough.

**1.1 (7 points).** The NOAA records come from radar, weather stations, storm surveys, and manual reports. Give **two limitations** of this collection process. For each limitation, say how it could affect a study of tornado width or severity.

**1.2 (7 points).** This is an official NOAA extract, and it contains 3,210 recorded tornadoes. Why should we still treat these data as a **sample**, rather than as the complete population of all tornadoes? Mention both the time window and the fact that not every tornado is equally likely to be observed and recorded.

**1.3 (6 points).** There are **EFU** records. EFU means the Enhanced Fujita rating is undefined. Should these rows be deleted, kept as their own group, or merged into EF0? State your choice and give one reason. Also say whether `TOR_WIDTH` is missing for EFU records. Check the data before you answer that last part.

## Part 2 — Overall distribution and skewness (30 points)

Use **both** Excel and Python.

**2.1 (10 points).** In Excel, on `Part2_Overall`, compute for `TOR_WIDTH`:

- count
- minimum
- maximum
- mean
- median
- sample standard deviation
- Q1 (25th percentile)
- Q3 (75th percentile)
- IQR = Q3 − Q1

**2.2 (8 points).** In the Python notebook, compute the same nine quantities with Pandas. Record the Python results next to the Excel results. They should agree.

**2.3 (6 points).** The mean and the median of `TOR_WIDTH` are far apart. Explain why. Use the words **right-skewed** or **long right tail**, and say which statistic is pulled by the widest tornadoes.

**2.4 (6 points).** Which pair better summarizes overall `TOR_WIDTH`: **mean + sample SD**, or **median + IQR**? Justify your choice in two or three sentences.

## Part 3 — Visualization and comparison by severity (30 points)

**3.1 Histogram (10 points).** Draw a histogram of `TOR_WIDTH` with **20 bins** and another with **60 bins**, in Excel and in Python. Mark or state the mean and the median if you can. Explain the tradeoff: what does a smaller number of bins hide, and what can a larger number of bins make harder to read?

**3.2 Grouped table (12 points).** Group `TOR_WIDTH` by `TOR_F_SCALE`. For `EFU`, `EF0`, `EF1`, `EF2`, `EF3`, and `EF4`, report:

- count
- Q1
- median
- Q3
- IQR

Use Excel (`COUNTIF`, a PivotTable for counts, and `QUARTILE.INC` with `FILTER` or an `IF` array formula) **and** Pandas `groupby`. Keep EFU as its own group.

Excel 365 examples:

```excel
=COUNTIF(tornado_data!$H$2:$H$3211,"EF0")
=MEDIAN(FILTER(tornado_data!$Y$2:$Y$3211,tornado_data!$H$2:$H$3211="EF0"))
=QUARTILE.INC(FILTER(tornado_data!$Y$2:$Y$3211,tornado_data!$H$2:$H$3211="EF0"),1)
=QUARTILE.INC(FILTER(tornado_data!$Y$2:$Y$3211,tornado_data!$H$2:$H$3211="EF0"),3)
```

If your Excel version does not support `FILTER`, use the array form and confirm it as an array formula if Excel requires Ctrl+Shift+Enter:

```excel
=MEDIAN(IF(tornado_data!$H$2:$H$3211="EF0",tornado_data!$Y$2:$Y$3211))
=QUARTILE.INC(IF(tornado_data!$H$2:$H$3211="EF0",tornado_data!$Y$2:$Y$3211),1)
```

**3.3 Grouped box plot (8 points).** Create a box plot of `TOR_WIDTH` by `TOR_F_SCALE`, ordered `EFU`, `EF0`, `EF1`, `EF2`, `EF3`, `EF4`. Show the sample size **n** for each group. If the narrower groups are hard to read on a linear scale, add a log-scale version or a zoomed view, and label the scale you used. In two or three sentences, describe how the median width changes as the EF rating increases.

## Part 4 — Critical thinking: the EF4 small-sample trap (20 points)

**4.1 (14 points).** Look at the IQR of EF3 and the IQR of EF4. The EF4 IQR is smaller than the EF3 IQR. Explain why this does **not** prove that EF4 tornadoes are more consistent in width. Your answer must refer to:

- the sample size **n** of EF4 and of EF3
- sampling variability: a spread computed from a very small group can change a lot if a few different tornadoes had been observed

You may list the seven EF4 widths to support your answer.

**4.2 (6 points).** Write a brief reflection, about 80–120 words, comparing Excel and Python on this 3,210-row dataset. Mention one task that felt clearer in Excel and one task that felt clearer in Python, such as formulas, PivotTables, `groupby`, or charts.

## Submission guidelines

Submit all three of the following:

1. Your completed Excel workbook, based on `hw01_noaa_tornado.xlsx`.
2. Your completed Python notebook, based on `hw01_noaa_tornado.ipynb`, with the code cells run.
3. Your written answers to Parts 1–4. You may write them in the notebook Markdown cells or in a separate Markdown or PDF file.

Use of AI tools follows the course policy: you may use AI to clarify a concept, look up an Excel formula, or debug Python, but you must check the result yourself and briefly state how you used the tool.

Late assignments are not accepted, as stated in the syllabus.

## Grading rubric

| Part | Item | Points |
| :--- | :--- | ---: |
| 1 | 1.1 Data sources and limitations | 7 |
| 1 | 1.2 Why the NOAA extract is still a sample | 7 |
| 1 | 1.3 How to handle EFU | 6 |
| 2 | 2.1 Excel overall statistics | 10 |
| 2 | 2.2 Python overall statistics, matching Excel | 8 |
| 2 | 2.3 Why the mean and median differ | 6 |
| 2 | 2.4 Mean + SD versus median + IQR | 6 |
| 3 | 3.1 Histograms with 20 and 60 bins, plus the bin tradeoff | 10 |
| 3 | 3.2 Grouped table by EF scale, Excel and Python | 12 |
| 3 | 3.3 Grouped box plot with sample sizes, plus interpretation | 8 |
| 4 | 4.1 EF4 small-sample explanation | 14 |
| 4 | 4.2 Excel versus Python reflection | 6 |
| | **Total** | **100** |

Numerical answers are graded against the inclusive-quartile results. A small rounding difference is acceptable if the method is correct. Using `QUARTILE.EXC` can change some group quartiles, so state the quartile rule if your software uses a different one.
