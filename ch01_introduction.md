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
---

# CH01: Introduction to Statistics
> 我們在一生當中，常常需要根據不完整的資訊做決定, 而統計學的特點在於，它可以把不確定的程度量化，用精確的方式來表達。
> Statistics is the discipline of collecting, organizing, analyzing, and drawing inferences (推論) from data, built on 3 core pillars:

| Pillar | What It Does | Examples |
| :--- | :--- | :--- |
| **Descriptive Statistics** (描述統計) | Organize and summarize the data we have | Mean, median, mode, SD, graphs |
| **Probability** (機率) | Quantify uncertainty; bridge sample and population | Distributions, sampling variability |
| **Inferential Statistics** (推論統計) | Draw conclusions about a population from a sample | Confidence intervals, hypothesis testing, regression |



# The Joy of Stats
Hans Rosling (BBC): data can tell a story and change minds
> Using animated data visualization, Hans Rosling presents 200 years of changes in income and life expectancy across 200 countries in just four minutes.
[![The Joy of Stats](https://i.ytimg.com/vi/jbkSRLYSojo/mqdefault.jpg)](https://youtu.be/jbkSRLYSojo?si=KS22ivrWVbB7aFru)

# Origin and Development of Statistics
STAT with Nuwan (YouTube): where statistics came from
> This video traces the history of statistics, covering ancient censuses (人口普查), the birth of probability theory, the founding of modern statistics, and the development of AI.
[![Origin and Development of Statistics](https://i.ytimg.com/vi/mjKcVnqfkq4/mqdefault.jpg)](https://youtu.be/mjKcVnqfkq4?si=8xrfhvXa_C-vOxN_)

# History of Statistics

![tree node diagram](asset/image/ch01/history_of_statistics.png)

# 1654 — Pascal & Fermat: The Unfinished Gamble
**Real problem:** Two players stake 100 in total on a match: the first to win 3 rounds takes all. The match stops early at 2–1. How should the 100 be split fairly?

**Statistical idea:**
- Count the equally likely outcomes of the rounds that **could still be played**
- The chance that the trailing player (1 win) wins the match is 0.5 × 0.5 = 0.25, so the chance that the leader (2 wins) wins is 0.75 → fair split **75 : 25**, not 100 : 0 or 50 : 50
- Birth of probability and expected value

**Modern engineering use:** risk, reliability, and yield are probabilities


# 1662 — John Graunt: The London Bills of Mortality
**Real problem:** London published weekly lists of births and burials. Could these records reveal patterns in births, deaths, and disease?

**Statistical idea:**
- Graunt organized raw records into tables: counts by cause of death, age, and year
- He compared groups and looked for regular patterns hidden in many individual events
- Early descriptive statistics and frequency distributions

**Modern engineering use:** summarizing wafer measurements with tables, averages, and distributions


# 1850s — Florence Nightingale: Making Data Persuasive
**Real problem:** During the Crimean War, far more soldiers died from preventable diseases than from battle wounds. How could she convince officials to act?

**Statistical idea:** Data visualization turned numbers into an argument that decision-makers could see at a glance

**Modern engineering use:** charts that reveal patterns and support engineering decisions

![bg right:30% contain](asset/image/ch01/南丁格爾的統計圖.jpg)

# 1924 — Shewhart: Statistical Process Control
How do we know if a manufacturing process goes wrong?

**Real problem:** A film-thickness process with target 100 nm never gives exactly 100 nm every time.

**Statistical idea:** Process variation comes in two forms: common-cause (small random noise inherent in a stable process) and special-cause (unusual events that push it outside its normal range).

**Modern engineering use:** monitor processes with control charts to detect special causes and maintain stability

![bg right:30% contain](asset/image/ch01/shewhart_spc_preview.png)

# Commute Case: Two Routes

The **average (mean)** tells us where data are centered, but not how far they spread out. Two situations can share the same average yet carry very different risk.

Everyday commute — two routes to NYCU. You recorded your commute for 10 days on each route:
- Route A: 13, 14, 15, 16, 17, 14, 15, 16, 15, 15 → between 13 and 17 min
- Route B: 5, 8, 12, 30, 25, 6, 28, 10, 18, 8 → between 5 and 30 min

Both routes have the same mean: 15.0 min.

**Question:** Your exam starts in 20 minutes. Which route do you choose, and why?


# Two Routes: Same Mean, Different Risk
![h:380px](asset/image/ch01/commute_same_average.png)

- Route A: range = 17 − 13 = **4 min**, late on **0 of 10** days
- Route B: range = 30 − 5 = **25 min**, late on **3 of 10** days → same mean, but **choose Route A**


# Semiconductor Case: Two Deposition Tools
- A thin-film deposition (沉積) step targets **100 nm** thickness.
- Specification: LSL = 95 nm, USL = 105 nm. A wafer outside 95–105 nm is out of spec.

| Wafer | W01 | W02 | W03 | W04 | W05 | W06 | W07 | W08 | W09 | W10 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Tool A (nm) | 99.2 | 100.4 | 98.8 | 101.1 | 99.6 | 100.7 | 98.5 | 101.3 | 99.9 | 100.5 |
| Tool B (nm) | 92.0 | 93.5 | 99.0 | 100.5 | 108.0 | 98.0 | 101.5 | 107.5 | 100.0 | 100.0 |

**Both tools:** mean = 1000 ÷ 10 = **100.00 nm**, exactly on target. Are they equally good?


# Two Tools: Same Mean, Different Yield
![h:380px](asset/image/ch01/wafer_thickness_variability.png)

- Tool A: all 10 wafers in spec → **yield 100%**
- Tool B: 92.0, 93.5 too thin; 108.0, 107.5 too thick → 6 of 10 in spec → **yield 60%**


# When Does the Average Mislead?
**The mean is useful when...**
- We only need the **center** (e.g., average power use, mean thickness)
- The data are fairly **symmetric** and not dominated by extreme values

**The mean hides risk when...**
- The decision depends on **extremes** or **limits** (deadlines, spec limits, reliability)
- Two groups have the **same mean** but different **spread**, as with Route B and Tool B

**Engineering takeaway:** *Being on target on average does not mean the process is capable.* Always look at the average **and** the variability.


# Descriptive Statistics vs. Inferential Statistics 
| | Descriptive statistics | Inferential statistics |
| :--- | :--- | :--- |
| Goal | **Describe** the data we have | **Infer** about a larger group from sample data |
| Example | Tool A: mean 100.00 nm, 10/10 in spec | Tool A is better than Tool B for **all future** wafers |
| Tools | Tables, graphs, mean, range, SD | Confidence intervals, hypothesis tests, ANOVA |

**Population** = all wafers a tool will produce; **sample** = the 10 we measure.

# Summary
- Statistics developed from real problems: gambling, records, nursing, manufacturing
- The average describes the center, but variability decides risk, lateness, and yield
- Same mean ≠ same performance: Route B (3 of 10 days late) and Tool B (60% yield)
- Descriptive statistics summarize data
- Inferential statistics generalize from a sample to a population