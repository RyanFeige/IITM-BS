# Week 2: Describing Categorical Data, Charts, Best Practices & Spreadsheet Operations (COUNTIF, SUMIF, VLOOKUP)

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Statistics 1 (Statistics for Data Science I - BSMA1002)  
> **Playlist Reference:** [Statistics for Data Science 1](https://www.youtube.com/playlist?list=PLZ2ps__7DhBYrMs3zybOqr1DzMFCX49xG)  
> **Related Notes:** [[Week 1 - Statistics]], [[Week 3 - Statistics]], [[Week 4 - Statistics]]  
> **Target Audience:** Students & Data Science Learners (Explained in clear, intuitive words with complete conceptual rigor, responsive CSS/SVG diagrams, and practical examples)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#Introduction to Categorical Data in Exploratory Data Analysis (EDA)|Introduction to Categorical Data in Exploratory Data Analysis (EDA)]]
> 2. [[#W2_L1 Frequency Distributions for Categorical Data|W2_L1: Frequency Distributions for Categorical Data]]
> 3. [[#W2_L2 Graphical Representations of Categorical Data|W2_L2: Graphical Representations of Categorical Data]]
> 4. [[#W2_L3 Best Practices While Graphing Data — Part 1|W2_L3: Best Practices While Graphing Data — Part 1]]
> 5. [[#W2_L4 Best Practices While Graphing Data — Part 2|W2_L4: Best Practices While Graphing Data — Part 2]]
> 6. [[#W2_L5 Measures of Central Tendency for Categorical Data Mode & Median|W2_L5: Measures of Central Tendency for Categorical Data: Mode & Median]]
> 7. [[#W2_T1 Tutorial 1 — Problems on Charts and Tables|W2_T1: Tutorial 1 — Problems on Charts and Tables]]
> 8. [[#W2_T2 Tutorial 2 — Misleading Graphs in Practice|W2_T2: Tutorial 2 — Misleading Graphs in Practice]]
> 9. [[#W2_T3 Tutorial 3 — Conditional Aggregation in Google Sheets (`SUMIF`)|W2_T3: Tutorial 3 — Conditional Aggregation in Google Sheets (`SUMIF`)]]
> 10. [[#W2_T4 Tutorial 4 — Relational Lookups in Google Sheets (`VLOOKUP`)|W2_T4: Tutorial 4 — Relational Lookups in Google Sheets (`VLOOKUP`)]]
> 11. [[#Week 2 High-Yield Summary & Quick Revision Sheet|Week 2 High-Yield Summary & Quick Revision Sheet]]
> 12. [[#Practice Questions & Self-Assessment with Step-by-Step Solutions|Practice Questions & Self-Assessment with Step-by-Step Solutions]]

---

## Introduction to Categorical Data in Exploratory Data Analysis (EDA)

In [[Week 1 - Statistics]], we established the vocabulary of statistics: populations, samples, tabular data anatomy, and Stevens' four scales of measurement (Nominal, Ordinal, Interval, Ratio).

In **Week 2**, we begin **Exploratory Data Analysis (EDA)**. Our exclusive focus is on **Categorical (Qualitative) Data**. 

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 200" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-ov-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- Box 1: Raw Data -->
  <rect x="15" y="25" width="160" height="150" rx="10" fill="#94a3b8" fill-opacity="0.07" stroke="#94a3b8" stroke-width="1.6"/>
  <text x="95" y="52" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">1. Raw Data</text>
  <text x="95" y="74" fill="#94a3b8" font-size="11" text-anchor="middle">Unorganized Labels</text>
  <text x="95" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Nominal &amp; Ordinal</text>
  <text x="95" y="138" fill="#38bdf8" font-size="10.5" font-weight="600" text-anchor="middle">No Arithmetic Mean</text>

  <line x1="175" y1="100" x2="198" y2="100" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w2-ov-arr)"/>

  <!-- Box 2: Tabular Summaries -->
  <rect x="202" y="25" width="165" height="150" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="284" y="52" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">2. Tables</text>
  <text x="284" y="74" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Frequency Dist.</text>
  <text x="284" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Counts (fᵢ) &amp; Rel Freq</text>
  <text x="284" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Cumulative (Ordinal only)</text>
  <text x="284" y="142" fill="#38bdf8" font-size="10.5" font-weight="600" text-anchor="middle">=COUNTIF() / =SUMIF()</text>

  <line x1="367" y1="100" x2="390" y2="100" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w2-ov-arr)"/>

  <!-- Box 3: Visual Summaries -->
  <rect x="394" y="25" width="165" height="150" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.6"/>
  <text x="476" y="52" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">3. Visuals</text>
  <text x="476" y="74" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Honest Charts</text>
  <text x="476" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Bar, Pie &amp; Pareto Charts</text>
  <text x="476" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Area Principle &amp; Zero Base</text>
  <text x="476" y="142" fill="#a78bfa" font-size="10.5" font-weight="600" text-anchor="middle">No 3D / Truncation</text>

  <line x1="559" y1="100" x2="582" y2="100" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w2-ov-arr)"/>

  <!-- Box 4: Center & Insight -->
  <rect x="586" y="25" width="160" height="150" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.6"/>
  <text x="666" y="52" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">4. Summary</text>
  <text x="666" y="74" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Center &amp; Insights</text>
  <text x="666" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Mode (All Categorical)</text>
  <text x="666" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Median (50% Rule)</text>
  <text x="666" y="142" fill="#34d399" font-size="10.5" font-weight="600" text-anchor="middle">Decision Making</text>
</svg>
</div>

When data comes in the form of names, words, categories, or status codes, we cannot simply hit an "average" button. We need specific mathematical and visual tools to summarize, display, and describe the data without losing meaning or misleading our audience.

---

## W2_L1: Frequency Distributions for Categorical Data

### 2.1 Categorical Variables Recap: Nominal vs. Ordinal
Categorical variables place individual observations into distinct qualitative bins or classes:
* **Nominal Variables:** Categories without any intrinsic order or ranking.
  * *Examples:* Gender {Female, Male, Non-binary}, Blood Group {A, B, AB, O}, State of Residence {Tamil Nadu, Maharashtra, Delhi}, Preferred Programming Language {Python, Java, C++}.
  * *Permitted Operations:* Equality and inequality tests ($=, \neq$).
* **Ordinal Variables:** Categories that possess a natural, logical order or hierarchical progression.
  * *Examples:* Academic Grades {S, A, B, C, D, E, U}, Customer Feedback {Poor, Fair, Good, Excellent}, T-shirt Sizes {S, M, L, XL, XXL}, Socio-Economic Class {Low, Middle, High}.
  * *Permitted Operations:* Equality ($=, \neq$) and rank comparisons ($<, \le, >, \ge$).

---

### 2.2 Absolute Frequency and Sample Size
When raw data consists of an unorganized list of categorical entries, the first step is to count how many times each distinct category occurs.

* **Category ($C_i$):** A distinct value that the categorical variable can assume. If there are $k$ distinct categories, we label them $C_1, C_2, \dots, C_k$.
* **Absolute Frequency ($f_i$):** The number of observations in the dataset that fall into category $C_i$.
* **Sample Size ($n$ or $N$):** The total number of observations. It is the sum of the absolute frequencies across all $k$ categories:
  $$\sum_{i=1}^{k} f_i = f_1 + f_2 + \dots + f_k = n$$

> [!NOTE]
> Every observation must belong to **one and only one** category (mutually exclusive) and all observations must be accounted for (collectively exhaustive). Therefore, the sum of frequencies must equal the total count of observations.

---

### 2.3 Relative Frequency and Percentage Distributions
While raw counts ($f_i$) tell us the volume of observations, they make comparisons between groups of different sizes difficult. 

* *Scenario:* Class A has 25 students scoring grade 'A', and Class B has 40 students scoring grade 'A'. Did Class B perform better? 
* If Class A has 50 students total ($25/50 = 50\%$) and Class B has 200 students total ($40/200 = 20\%$), Class A actually had a far higher rate of top performance!
* To make fair comparisons, we normalize counts by computing the **Relative Frequency**.

#### Definitions and Formulas:
1. **Relative Frequency ($rf_i$ or $p_i$):** The fraction or proportion of the total sample belonging to category $C_i$:
   $$rf_i = \frac{f_i}{n} = \frac{\text{Frequency of Category } C_i}{\text{Total Number of Observations}}$$
   * Property: For every category, $0 \le rf_i \le 1$.
   * Sum Property: The sum of all relative frequencies is strictly equal to $1$:
     $$\sum_{i=1}^{k} rf_i = \sum_{i=1}^{k} \frac{f_i}{n} = \frac{1}{n}\sum_{i=1}^{k} f_i = \frac{n}{n} = 1$$

2. **Percentage ($P_i$):** The relative frequency expressed as a rate per hundred:
   $$P_i = rf_i \times 100\% = \left(\frac{f_i}{n}\right) \times 100\%$$
   * Sum Property: $\sum_{i=1}^{k} P_i = 100\%$.

#### Example Frequency Table: Survey of 200 Smartphone Users' Preferred OS

| Category ($C_i$) | Absolute Frequency ($f_i$) | Relative Frequency ($rf_i$) | Percentage ($P_i$) |
| :--- | :---: | :---: | :---: |
| Android | 130 | $\frac{130}{200} = 0.65$ | $65.0\%$ |
| iOS | 60 | $\frac{60}{200} = 0.30$ | $30.0\%$ |
| Other / Custom | 10 | $\frac{10}{200} = 0.05$ | $5.0\%$ |
| **Total** | $\mathbf{n = 200}$ | $\mathbf{1.00}$ | $\mathbf{100.0\%}$ |

---

### 2.4 Cumulative Frequency: Why It Works ONLY for Ordinal Data

* **Cumulative Frequency ($cf_i$):** The running total of frequencies accumulated from the first category up through category $C_i$:
  $$cf_i = \sum_{j=1}^{i} f_j = f_1 + f_2 + \dots + f_i$$
* **Cumulative Relative Frequency ($crf_i$):**
  $$crf_i = \sum_{j=1}^{i} rf_j = \frac{cf_i}{n}$$

> [!WARNING]
> **The Critical Statistical Rule on Cumulative Frequency:**  
> Cumulative frequency is **meaningful ONLY for Ordinal Data**.  
> It is **COMPLETELY MEANINGLESS for Nominal Data**!

#### Why can't we compute Cumulative Frequency for Nominal Data?
Consider blood groups: $\{O, A, B, AB\}$. There is no natural hierarchy. 
* If you write the order as $O, A, B, AB$, the cumulative frequency of "B" would include $O + A + B$.
* But if someone else lists them alphabetically as $A, AB, B, O$, the cumulative frequency of "B" includes $A + AB + B$.
* Because nominal categories can be arranged in any arbitrary order, cumulative sums change based on how you write them down. A statistic that depends on arbitrary ordering has zero scientific meaning.

#### Cumulative Frequency Table for Ordinal Data: Student Course Grades ($n = 500$)
Grades follow a natural progression: $S > A > B > C > D > E > U$. Sorting from highest to lowest:

| Grade ($C_i$) | Frequency ($f_i$) | Relative Frequency ($rf_i$) | Cumulative Frequency ($cf_i$) | Cumulative Rel. Freq. ($crf_i$) |
| :---: | :---: | :---: | :---: | :---: |
| **S** (Outstanding) | 50 | 0.10 | 50 | 0.10 (10%) |
| **A** (Excellent) | 125 | 0.25 | 175 | 0.35 (35%) |
| **B** (Very Good) | 150 | 0.30 | 325 | 0.65 (65%) |
| **C** (Good) | 100 | 0.20 | 425 | 0.85 (85%) |
| **D** (Satisfactory) | 50 | 0.10 | 475 | 0.95 (95%) |
| **E** (Pass) | 15 | 0.03 | 490 | 0.98 (98%) |
| **U** (Fail) | 10 | 0.02 | 500 | 1.00 (100%) |
| **Total** | **500** | **1.00** | — | — |

*Interpretation:* The cumulative relative frequency tells us immediately that $65\%$ of students earned a grade of B or higher, and $98\%$ of students passed the course.

---

### 2.5 Building Frequency Tables in Spreadsheets (`COUNTIF`)

In spreadsheets (Google Sheets or Microsoft Excel), building a frequency table from raw data is automated using the `=COUNTIF()` function.

| Row | Column A (Raw Data) | Column B (Category Label) | Column C (Frequency) | Column D (Relative Freq) |
| :---: | :--- | :--- | :--- | :--- |
| **1** | **Raw Data (Gender)** | **Category Label** | **Frequency** | **Relative Freq** |
| **2** | Female | Female | `=COUNTIF(A$2:A$101, B2)` | `=C2/SUM(C$2:C$3)` |
| **3** | Male | Male | `=COUNTIF(A$2:A$101, B3)` | `=C3/SUM(C$2:C$3)` |

#### Syntax:
```excel
=COUNTIF(range, criterion)
```
* `range`: The cell coordinates containing the raw data (e.g., `$A$2:$A$101`). Always use absolute dollar signs (`$`) so the range does not shift when dragging the formula down.
* `criterion`: The category value you are counting (e.g., `"Female"` or pointing to cell reference `B2`).

---

## W2_L2: Graphical Representations of Categorical Data

### 3.1 Tabular vs. Visual Summaries
* **Tables:** Best for looking up exact numbers, counts, and decimal values.
* **Charts & Graphs:** Best for perceiving patterns, relative sizes, dominant categories, and outliers at an intuitive glance.

For categorical data, the two standard graphical tools are **Bar Charts** and **Pie Charts**, along with their specialized enhancement, the **Pareto Chart**.

---

### 3.2 Bar Charts (Column Charts): Structure, Uniform Width & Gaps

A **Bar Chart** displays categories along one axis and frequencies (or relative frequencies) along the other axis.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 700 250" width="700" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-bar-ax" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.5"/>
    </marker>
    <marker id="w2-bar-gap" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#fbbf24"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="680" height="230" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="350" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Anatomy of an Honest Categorical Bar Chart</text>

  <!-- Axes -->
  <line x1="75" y1="195" x2="430" y2="195" stroke="currentColor" stroke-width="1.4" opacity="0.5" marker-end="url(#w2-bar-ax)"/>
  <line x1="75" y1="195" x2="75" y2="48" stroke="currentColor" stroke-width="1.4" opacity="0.5" marker-end="url(#w2-bar-ax)"/>
  <text x="64" y="199" fill="#34d399" font-size="11.5" font-weight="700" text-anchor="end">0</text>

  <!-- Uniform Bars with Discrete Gaps -->
  <rect x="110" y="75" width="60" height="120" rx="4" fill="#38bdf8" fill-opacity="0.25" stroke="#38bdf8" stroke-width="1.8"/>
  <text x="140" y="67" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">130</text>
  <text x="140" y="214" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">Android</text>

  <rect x="210" y="135" width="60" height="60" rx="4" fill="#a78bfa" fill-opacity="0.25" stroke="#a78bfa" stroke-width="1.8"/>
  <text x="240" y="127" fill="#a78bfa" font-size="11" font-weight="700" text-anchor="middle">60</text>
  <text x="240" y="214" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">iOS</text>

  <rect x="310" y="180" width="60" height="15" rx="3" fill="#34d399" fill-opacity="0.25" stroke="#34d399" stroke-width="1.8"/>
  <text x="340" y="172" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">10</text>
  <text x="340" y="214" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">Other</text>

  <!-- Gap Annotation -->
  <line x1="173" y1="165" x2="207" y2="165" stroke="#fbbf24" stroke-width="1.6"/>
  <text x="190" y="156" fill="#fbbf24" font-size="10" font-weight="700" text-anchor="middle">Gap</text>

  <!-- Checklist Card on Right -->
  <rect x="455" y="55" width="215" height="155" rx="8" fill="#38bdf8" fill-opacity="0.05" stroke="#38bdf8" stroke-opacity="0.3"/>
  <text x="562" y="77" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">4 Mandatory Rules</text>
  <text x="468" y="102" fill="currentColor" font-size="11">1. Uniform Width (all bars equal)</text>
  <text x="468" y="126" fill="#fbbf24" font-size="11" font-weight="600">2. Discrete Gaps (never touch)</text>
  <text x="468" y="150" fill="currentColor" font-size="11">3. Height ∝ Frequency</text>
  <text x="468" y="174" fill="#34d399" font-size="11" font-weight="600">4. Zero Baseline (starts at 0)</text>
  <text x="468" y="196" fill="#94a3b8" font-size="10">Bars touching = Histogram!</text>
</svg>
</div>

#### Vital Distinctions:
1. **Vertical vs. Horizontal Bar Charts:**
   * **Vertical Bar Chart (Column Chart):** Categories on the horizontal axis ($x$), frequency on the vertical axis ($y$). Ideal when category names are short.
   * **Horizontal Bar Chart:** Categories on the vertical axis ($y$), frequency on the horizontal axis ($x$). Ideal when category labels are long phrases, as it allows horizontal text without awkward diagonal tilting.
2. **Frequency vs. Relative Frequency Bar Charts:**
   * The visual profile (shape) of a frequency bar chart and a relative frequency bar chart for the same dataset is **strictly identical**. Only the tick mark numbers and axis label change (raw counts vs. proportions/percentages).
3. **Bar Chart vs. Histogram:**
   * A bar chart is for **categorical data**; its bars **do not touch** (separated by whitespace gaps).
   * A histogram is for **numerical continuous data**; its bars **touch each other** to reflect continuity across numerical bins.

---

### 3.3 Pie Charts: Central Angles and Proportions of a Whole

A **Pie Chart** is a circle divided into radial sectors (slices), where the circle represents the total sample ($100\%$ or $1.0$), and each slice represents a category.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 640 245" width="640" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="620" height="225" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="320" y="34" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Preferred Programming Language (n = 200)</text>

  <!-- Pie Slices centered at (165, 130), r = 75 -->
  <!-- Python: 50% (180 deg: top to bottom right half) -->
  <path d="M 165 130 L 165 55 A 75 75 0 0 1 165 205 Z" fill="#38bdf8" fill-opacity="0.75" stroke="currentColor" stroke-opacity="0.2" stroke-width="1.5"/>
  <!-- Java: 25% (90 deg: bottom to left) -->
  <path d="M 165 130 L 165 205 A 75 75 0 0 1 90 130 Z" fill="#34d399" fill-opacity="0.75" stroke="currentColor" stroke-opacity="0.2" stroke-width="1.5"/>
  <!-- C++: 15% (54 deg: left up to 324 deg -> x=165-75*sin(36)=120.9, y=130-75*cos(36)=69.3) -->
  <path d="M 165 130 L 90 130 A 75 75 0 0 1 120.9 69.3 Z" fill="#a78bfa" fill-opacity="0.75" stroke="currentColor" stroke-opacity="0.2" stroke-width="1.5"/>
  <!-- JavaScript: 10% (36 deg: from (120.9, 69.3) back to (165, 55)) -->
  <path d="M 165 130 L 120.9 69.3 A 75 75 0 0 1 165 55 Z" fill="#fbbf24" fill-opacity="0.75" stroke="currentColor" stroke-opacity="0.2" stroke-width="1.5"/>

  <!-- Slice Labels -->
  <text x="202" y="135" fill="#0f172a" font-size="12" font-weight="700" text-anchor="middle">50%</text>
  <text x="133" y="166" fill="#0f172a" font-size="11.5" font-weight="700" text-anchor="middle">25%</text>
  <text x="122" y="110" fill="#0f172a" font-size="10.5" font-weight="700" text-anchor="middle">15%</text>

  <!-- Legend & Exact Central Angles -->
  <rect x="295" y="55" width="310" height="150" rx="8" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.12"/>
  <text x="450" y="77" fill="currentColor" font-size="12" font-weight="700" text-anchor="middle">Central Angles (θᵢ = rfᵢ × 360°)</text>

  <rect x="315" y="92" width="14" height="14" rx="3" fill="#38bdf8"/>
  <text x="338" y="103" fill="currentColor" font-size="11.5">Python: 100 / 200 (50%) → <tspan font-weight="700" fill="#38bdf8">180°</tspan></text>

  <rect x="315" y="118" width="14" height="14" rx="3" fill="#34d399"/>
  <text x="338" y="129" fill="currentColor" font-size="11.5">Java: 50 / 200 (25%) → <tspan font-weight="700" fill="#34d399">90°</tspan></text>

  <rect x="315" y="144" width="14" height="14" rx="3" fill="#a78bfa"/>
  <text x="338" y="155" fill="currentColor" font-size="11.5">C++: 30 / 200 (15%) → <tspan font-weight="700" fill="#a78bfa">54°</tspan></text>

  <rect x="315" y="170" width="14" height="14" rx="3" fill="#fbbf24"/>
  <text x="338" y="181" fill="currentColor" font-size="11.5">JavaScript: 20 / 200 (10%) → <tspan font-weight="700" fill="#fbbf24">36°</tspan></text>
</svg>
</div>

#### The Geometry of Slice Angles:
A full circle contains $360^\circ$. The central angle ($\theta_i$) allocated to category $C_i$ is directly proportional to its relative frequency:
$$\theta_i = rf_i \times 360^\circ = \left(\frac{f_i}{n}\right) \times 360^\circ = \left(\frac{P_i}{100}\right) \times 360^\circ$$

#### Verification Condition:
The sum of all central angles in a pie chart must equal exactly $360^\circ$:
$$\sum_{i=1}^{k} \theta_i = \sum_{i=1}^{k} (rf_i \times 360^\circ) = 360^\circ \sum_{i=1}^{k} rf_i = 360^\circ \times 1 = 360^\circ$$

#### Worked Example: Central Angle Calculation
Suppose in a college survey of $n = 1,200$ students, $f = 300$ choose Basketball as their favorite sport.
$$\text{Relative Frequency } rf = \frac{300}{1200} = 0.25 \quad (25\%)$$
$$\text{Central Angle } \theta = 0.25 \times 360^\circ = 90^\circ$$
The slice for Basketball will form a perfect right angle ($90^\circ$).

---

### 3.4 When to Use vs. Avoid Pie Charts

While widely used in media and business presentations, pie charts have severe perceptual limitations:

| Evaluation | Condition / Scenario | Justification |
| :--- | :--- | :--- |
| **When to USE a Pie Chart** | Small number of categories ($3$ to $6$) with clear parts-of-a-whole message. | Slices are distinct and easily readable; viewers immediately grasp how the total pie is divided. |
| **When to AVOID a Pie Chart** | More than $6$ or $7$ categories. | Leads to cluttered, thin slivers that cannot be labeled clearly. |
| **When to AVOID a Pie Chart** | Categories have very similar sizes (e.g., $24\%$, $25\%$, $26\%$). | The human eye is notoriously bad at judging slight differences in angles and areas; linear heights in a bar chart are much easier to distinguish. |
| **When to NEVER use a Pie Chart** | Categories do not sum to $100\%$ (e.g., "Check all that apply" surveys). | Slices must represent mutually exclusive parts of a single whole. |
| **When to NEVER use a Pie Chart** | Ordinal data where ranking must be preserved. | A circle is round and has no start or end; an ordinal progression gets lost in a circle. |

> [!TIP]
> **Data Science Rule of Thumb:** When in doubt, prefer a **Bar Chart** over a Pie Chart. Quantitative linear comparisons along a shared axis are cognitively easier and far more accurate for human perception than angular comparisons.

---

### 3.5 Pareto Charts: The 80/20 Rule & The Sorting Rule

Named after the Italian economist **Vilfredo Pareto**, a **Pareto Chart** is a specialized bar chart where categories are arranged in **descending order of frequency** (from highest to lowest), combined with a **cumulative percentage curve** plotted on a secondary axis.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 700 245" width="700" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="680" height="225" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="350" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Pareto Chart: Descending Bars + Cumulative % Line (80/20 Rule)</text>

  <!-- Left Y-axis (Counts), Right Y-axis (Cumulative %), Bottom X-axis -->
  <line x1="75" y1="190" x2="545" y2="190" stroke="currentColor" stroke-width="1.3" opacity="0.4"/>
  <line x1="75" y1="190" x2="75" y2="50" stroke="currentColor" stroke-width="1.3" opacity="0.4"/>
  <line x1="545" y1="190" x2="545" y2="50" stroke="#fbbf24" stroke-width="1.3" opacity="0.6"/>

  <text x="65" y="194" fill="#94a3b8" font-size="10" text-anchor="end">0</text>
  <text x="555" y="56" fill="#fbbf24" font-size="10" font-weight="700">100%</text>
  <text x="555" y="84" fill="#f43f5e" font-size="10" font-weight="700">80%</text>

  <!-- 80% Dashed Reference Line -->
  <line x1="75" y1="80" x2="545" y2="80" stroke="#f43f5e" stroke-width="1.4" stroke-dasharray="5,4"/>

  <!-- Descending Bars -->
  <rect x="100" y="75" width="60" height="115" rx="3" fill="#38bdf8" fill-opacity="0.3" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="130" y="207" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Bug A (50%)</text>

  <rect x="195" y="121" width="60" height="69" rx="3" fill="#38bdf8" fill-opacity="0.25" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="225" y="207" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Bug B (30%)</text>

  <rect x="290" y="156" width="60" height="34" rx="3" fill="#94a3b8" fill-opacity="0.25" stroke="#94a3b8" stroke-width="1.4"/>
  <text x="320" y="207" fill="#94a3b8" font-size="10.5" text-anchor="middle">Bug C (12%)</text>

  <rect x="385" y="175" width="60" height="15" rx="3" fill="#94a3b8" fill-opacity="0.2" stroke="#94a3b8" stroke-width="1.4"/>
  <text x="415" y="207" fill="#94a3b8" font-size="10.5" text-anchor="middle">Bug D (5%)</text>

  <rect x="470" y="182" width="60" height="8" rx="2" fill="#94a3b8" fill-opacity="0.2" stroke="#94a3b8" stroke-width="1.4"/>
  <text x="500" y="207" fill="#94a3b8" font-size="10.5" text-anchor="middle">Other (3%)</text>

  <!-- Cumulative Curve (50% -> y=121, 80% -> y=80, 92% -> y=63, 97% -> y=56, 100% -> y=52) -->
  <polyline points="130,121 225,80 320,63 415,56 500,52" fill="none" stroke="#fbbf24" stroke-width="2.5"/>
  <circle cx="130" cy="121" r="4" fill="#fbbf24"/>
  <circle cx="225" cy="80" r="5" fill="#f43f5e"/>
  <circle cx="320" cy="63" r="4" fill="#fbbf24"/>
  <circle cx="415" cy="56" r="4" fill="#fbbf24"/>
  <circle cx="500" cy="52" r="4" fill="#fbbf24"/>

  <text x="232" y="70" fill="#f43f5e" font-size="10.5" font-weight="700">Vital Few = 80%!</text>
  <text x="615" y="110" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">Nominal Only!</text>
  <text x="615" y="128" fill="#94a3b8" font-size="10" text-anchor="middle">Never sort</text>
  <text x="615" y="142" fill="#94a3b8" font-size="10" text-anchor="middle">Ordinal data</text>
</svg>
</div>

#### The Pareto Principle (The 80/20 Rule):
In many business and engineering systems, roughly $80\%$ of consequences, defects, or costs come from $20\%$ of causes.
* *Example in Quality Assurance:* A software company records bug reports. Out of 30 distinct bug types, sorting them reveals that just 3 bug types account for $82\%$ of all system crashes. Fixing those 3 bug types solves the majority of problems.

#### The Fundamental Pareto Sorting Rule:
> [!IMPORTANT]
> * **Nominal Data:** You **SHOULD** sort categories from highest to lowest frequency to construct a Pareto chart. Because nominal categories have no intrinsic order, arranging them by frequency makes the most common category (the mode) instantly recognizable.
> * **Ordinal Data:** You **MUST NEVER** sort categories by frequency! Ordinal categories have an inherent logical order (e.g., *Very Dissatisfied $\to$ Dissatisfied $\to$ Neutral $\to$ Satisfied $\to$ Very Satisfied*). Sorting them by frequency scrambles that logical order and destroys the meaning of the data.

---

## W2_L3: Best Practices While Graphing Data — Part 1

Visualizations are powerful communication tools, but poorly designed charts can unintentionally confuse or deliberately manipulate viewers.

### 4.1 The Area Principle: The Foundation of Honest Visualization

The single most foundational law of descriptive statistical visualization is the **Area Principle**:

> [!IMPORTANT]
> **The Area Principle:**  
> The physical area of each graphic element used to represent data must be **strictly proportional** to the numeric value or frequency it represents.

$$\frac{\text{Area of Visual Element for Category } A}{\text{Area of Visual Element for Category } B} = \frac{\text{Value / Frequency of Category } A}{\text{Value / Frequency of Category } B}$$

In a 2D bar chart with uniform bar widths ($w$), the area of a rectangle is:
$$\text{Area} = \text{Width} \times \text{Height} = w \times h$$
Since $w$ is constant for all bars:
$$\text{Area} \propto h$$
Because height $h$ equals frequency $f$, area is directly proportional to frequency ($\text{Area} \propto f$). The Area Principle is fully satisfied.

---

### 4.2 The Multi-Dimensional Scaling Trap (Icons & Pictograms)

A frequent violation of the Area Principle occurs when graphic designers replace simple bars with icons or pictures (pictograms), such as money bags, people, fuel barrels, or houses.

#### The Mathematical Trap:
Suppose Company A earned ₹10 Crores and Company B earned ₹20 Crores. The actual ratio of revenue is:
$$\frac{\text{Revenue}_B}{\text{Revenue}_A} = \frac{20}{10} = 2$$

To show this, a designer draws an icon of a money bag for Company A, and makes the money bag for Company B twice as tall ($2\times$ height).
* But when an image is scaled up proportionally on a page or screen, **both its height AND width scale together**:
  $$\text{Height}_B = 2 \times \text{Height}_A, \quad \text{Width}_B = 2 \times \text{Width}_A$$
* The **area** occupied by the visual icon becomes:
  $$\text{Area}_B = \text{Height}_B \times \text{Width}_B = (2 \times \text{Height}_A) \times (2 \times \text{Width}_A) = 4 \times \text{Area}_A$$
* The human eye registers the surface area of the bag, not just its vertical height. Viewers perceive Company B as **four times ($4\times$)** larger, even though the true data difference is only **two times ($2\times$)**!

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 210" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Card 1: 1D Honest Bar -->
  <rect x="15" y="15" width="220" height="180" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.5"/>
  <text x="125" y="38" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">1D Scaling (HONEST)</text>
  <rect x="65" y="105" width="35" height="45" rx="3" fill="#34d399" fill-opacity="0.4" stroke="#34d399" stroke-width="1.5"/>
  <rect x="145" y="60" width="35" height="90" rx="3" fill="#34d399" fill-opacity="0.7" stroke="#34d399" stroke-width="1.5"/>
  <text x="82" y="166" fill="currentColor" font-size="10.5" text-anchor="middle">1× (10 Cr)</text>
  <text x="162" y="166" fill="currentColor" font-size="10.5" text-anchor="middle">2× Height</text>
  <text x="125" y="184" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Area = 2× (True Data)</text>

  <!-- Card 2: 2D Icon Trap -->
  <rect x="260" y="15" width="220" height="180" rx="10" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="370" y="38" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">2D Icon Trap (DECEPTIVE)</text>
  <rect x="290" y="110" width="38" height="38" rx="4" fill="#fbbf24" fill-opacity="0.4" stroke="#fbbf24" stroke-width="1.5"/>
  <rect x="360" y="72" width="76" height="76" rx="6" fill="#fbbf24" fill-opacity="0.7" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="309" y="166" fill="currentColor" font-size="10.5" text-anchor="middle">1×1</text>
  <text x="398" y="166" fill="currentColor" font-size="10.5" text-anchor="middle">2× Width &amp; Height</text>
  <text x="370" y="184" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">Area = 2² = 4× (+100% Lie!)</text>

  <!-- Card 3: 3D Volume Trap -->
  <rect x="505" y="15" width="220" height="180" rx="10" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="615" y="38" fill="#f43f5e" font-size="12" font-weight="700" text-anchor="middle">3D Volume (EXTREME LIE)</text>
  <!-- Small cube -->
  <rect x="530" y="118" width="28" height="28" fill="#f43f5e" fill-opacity="0.4" stroke="#f43f5e" stroke-width="1.4"/>
  <polygon points="530,118 540,110 568,110 558,118" fill="#f43f5e" fill-opacity="0.6" stroke="#f43f5e" stroke-width="1.2"/>
  <polygon points="558,118 568,110 568,138 558,146" fill="#f43f5e" fill-opacity="0.3" stroke="#f43f5e" stroke-width="1.2"/>
  <!-- Double-edge cube -->
  <rect x="595" y="90" width="56" height="56" fill="#f43f5e" fill-opacity="0.6" stroke="#f43f5e" stroke-width="1.4"/>
  <polygon points="595,90 613,74 669,74 651,90" fill="#f43f5e" fill-opacity="0.8" stroke="#f43f5e" stroke-width="1.2"/>
  <polygon points="651,90 669,74 669,130 651,146" fill="#f43f5e" fill-opacity="0.4" stroke="#f43f5e" stroke-width="1.2"/>
  <text x="545" y="166" fill="currentColor" font-size="10.5" text-anchor="middle">1×1×1</text>
  <text x="628" y="166" fill="currentColor" font-size="10.5" text-anchor="middle">2×2×2 Cube</text>
  <text x="615" y="184" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Volume = 2³ = 8× (+300% Lie!)</text>
</svg>
</div>

If the designer renders the icon as a 3D object (like an oil barrel or coin stack), volume scales by the cube ($2^3 = 8$). A twofold increase looks **eight times** bigger! This is a severe violation of the Area Principle.

---

### 4.3 Matching Graph Types to Data Characteristics

To ensure clarity and accuracy, match your chart choice to the data structure:

| Data Characteristic | Recommended Visual Format | Format to Avoid | Reason |
| :--- | :--- | :--- | :--- |
| **Nominal (Few categories, 2–5)** | Bar Chart or Pie Chart | High-dimensional bubbles | Simple, clean, parts-of-a-whole visible. |
| **Nominal (Many categories, >7)** | Horizontal Bar Chart (Sorted Pareto) | Pie Chart | Slices become indistinguishable; horizontal bars allow readable labels. |
| **Ordinal Data (Any count)** | Bar Chart (Ordered naturally) | Pie Chart, Frequency-Sorted Bar | Circular charts break linear ranking; sorting by frequency destroys the ordinal sequence. |
| **Multi-Response Survey Data** | Bar Chart (Percentages) | Pie Chart | Total sums exceed $100\%$, violating the definition of a pie. |

---

## W2_L4: Best Practices While Graphing Data — Part 2

### 5.1 The Baseline Rule: Why Bar Charts MUST Start at Zero

> [!CAUTION]
> **The Baseline Rule:**  
> For any bar chart or column chart, the numerical axis representing frequency or value **MUST ALWAYS start at zero ($0$)**.

Unlike line charts (which track trends over time and can zoom in on small variations), a bar chart relies on the **total length of the bar** to represent quantity.

When you look at a bar, your brain compares the physical height of one bar against another. That cognitive comparison only works if the bars start from a shared zero baseline.

---

### 5.2 Truncated Graphs and Visual Exaggeration

A **Truncated Graph** (also called a broken or clipped axis graph) is one where the vertical axis starts at a non-zero value, chopping off the bottom portion of the bars.

#### Demonstrating the Distortion:
Consider tax rates under two competing proposals:
* Proposal A: $35\%$
* Proposal B: $39\%$
The actual percentage difference is modest:
$$\frac{39 - 35}{35} = \frac{4}{35} \approx 11.4\% \text{ increase}$$

| Chart Setup | Axis Starts At | Bar Height A ($35$) | Bar Height B ($39$) | Visual Ratio of Bar B to Bar A |
| :--- | :---: | :---: | :---: | :---: |
| **Honest Chart** | **0** | $35\text{ units}$ | $39\text{ units}$ | $\frac{39}{35} \approx 1.11 \implies \mathbf{11\% \text{ taller}}$ |
| **Truncated Chart** | **34** | $35 - 34 = 1\text{ unit}$ | $39 - 34 = 5\text{ units}$ | $\frac{5}{1} = 5.00 \implies \mathbf{400\% \text{ taller (5x)}}$ |

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 215" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Left: Honest Zero Baseline -->
  <rect x="15" y="15" width="335" height="185" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.5"/>
  <text x="182" y="38" fill="#34d399" font-size="12.5" font-weight="700" text-anchor="middle">HONEST CHART (Baseline = 0)</text>
  <line x1="70" y1="165" x2="310" y2="165" stroke="currentColor" stroke-width="1.2" opacity="0.5"/>
  <line x1="70" y1="165" x2="70" y2="55" stroke="currentColor" stroke-width="1.2" opacity="0.5"/>
  <text x="62" y="168" fill="#34d399" font-size="11" font-weight="700" text-anchor="end">0%</text>
  <text x="62" y="68" fill="#94a3b8" font-size="10" text-anchor="end">40%</text>
  <rect x="115" y="78" width="55" height="87" rx="3" fill="#38bdf8" fill-opacity="0.45" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="142" y="72" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">35%</text>
  <rect x="205" y="68" width="55" height="97" rx="3" fill="#34d399" fill-opacity="0.45" stroke="#34d399" stroke-width="1.5"/>
  <text x="232" y="62" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">39%</text>
  <text x="182" y="186" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Realistic: B is only 11% taller than A</text>

  <!-- Right: Truncated Baseline -->
  <rect x="370" y="15" width="335" height="185" rx="10" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="537" y="38" fill="#f43f5e" font-size="12.5" font-weight="700" text-anchor="middle">TRUNCATED CHART (Baseline = 34%)</text>
  <line x1="425" y1="165" x2="665" y2="165" stroke="currentColor" stroke-width="1.2" opacity="0.5"/>
  <line x1="425" y1="165" x2="425" y2="55" stroke="currentColor" stroke-width="1.2" opacity="0.5"/>
  <text x="417" y="168" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="end">34%</text>
  <text x="417" y="68" fill="#94a3b8" font-size="10" text-anchor="end">40%</text>
  <rect x="470" y="145" width="55" height="20" rx="2" fill="#38bdf8" fill-opacity="0.45" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="497" y="139" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">35%</text>
  <rect x="560" y="65" width="55" height="100" rx="3" fill="#f43f5e" fill-opacity="0.55" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="587" y="59" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">39%</text>
  <text x="537" y="186" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Deceptive: B looks 5× (400%) taller!</text>
</svg>
</div>

By starting the axis at $34$ instead of $0$, Proposal B appears **five times larger** than Proposal A! This is a common tactic in misleading advertisements and sensationalized news reporting.

#### What if a break in the axis is genuinely required?
In rare cases where values are huge and differences are tiny, if an axis break is used:
1. It must be explicitly marked with an unambiguous **break symbol** (a jagged zigzag line $\approx$ or double slash $/ /$) on the axis.
2. The bars themselves must feature the break line.
3. In general, prefer a **dot plot** or a **data table** over a broken-axis bar chart.

---

### 5.3 Perspective Distortion: 3D Bar Charts and Tilted Pie Charts

Software programs often offer options for "3D Bar Charts" or "3D Tilted Pie Charts" to make slides look modern. From a statistical perspective, **3D effects should never be used on 2D data**.

#### Why 3D Pie Charts Lie:
* When a 3D pie chart is tilted back in perspective:
  * Slices in the **foreground (front)** appear wider, closer, and physically larger due to perspective foreshortening.
  * Slices in the **background (back)** appear smaller and compressed.
* A slice representing $25\%$ placed in the front can physically take up more pixels than a $35\%$ slice placed in the back.
* The added 3D "depth rim" gives foreground slices extra visible area, directly violating the Area Principle.

---

### 5.4 Category Ordering Rules: Nominal vs. Ordinal

The order in which categories appear along an axis conveys meaning:

1. **For Nominal Data:**
   * Categories have no natural order.
   * If left in random or raw order, the chart looks cluttered and hard to read.
   * **Best Practice:** Order categories by **descending frequency (Pareto order)** so viewers can immediately see the most common items. If there is a natural alphabetical convention (such as listing all 28 Indian states for easy lookup), alphabetical ordering is also acceptable.
2. **For Ordinal Data:**
   * Categories have an intrinsic order (*Low $\to$ Medium $\to$ High* or *Strongly Disagree $\to \dots \to$ Strongly Agree*).
   * **Strict Rule:** ALWAYS display them in their **natural ordered sequence**. Never reorder ordinal categories by frequency.

---

### 5.5 Percentage Sum Integrity and Rounding Discrepancies

When presenting relative frequencies or percentages:
* **The Sum Rule:** All categories in a categorical distribution must be mutually exclusive and collectively exhaustive. Their percentages must sum to $100\%$ ($1.00$).
* **Rounding Discrepancy:**
  * When rounded to one decimal place, individual category percentages may sum to $99.9\%$ or $100.1\%$.
  * *Example:* Three categories each with a true proportion of $1/3 \approx 33.333\%$. Rounded to one decimal, each is $33.3\%$. Their sum is:
    $$33.3\% + 33.3\% + 33.3\% = 99.9\%$$
  * *Best Practice:* Add an honest explanatory footnote:  
    *"Percentages may not sum to exactly 100% due to rounding."*  
    Never arbitrarily change numbers to force a round 100% without documentation.

---

### 5.6 Chartjunk & Edward Tufte's Data-to-Ink Ratio

Pioneered by statistician **Edward Tufte**, the concept of **Chartjunk** refers to visual elements in a graph that do not contribute to communicating the data:

* **Examples of Chartjunk:**
  * Heavy, dark gridlines that distract from the data bars.
  * Decorative background images or textures.
  * Gradient color fills that have no statistical meaning.
  * Redundant 3D bevels, drop shadows, and artificial lighting effects.
* **The Data-to-Ink Ratio Principle:**
  $$\text{Data-to-Ink Ratio} = \frac{\text{Ink used to display data}}{\text{Total ink used in the graphic}}$$
  * A graph should maximize the data-to-ink ratio. Good statistical design is clean, readable, and lets the data speak without decorative clutter.

---

## W2_L5: Measures of Central Tendency for Categorical Data: Mode & Median

A measure of central tendency provides a single representative value that summarizes an entire distribution.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 170" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Mean -->
  <rect x="15" y="15" width="225" height="140" rx="10" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="127" y="42" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">MEAN (Average)</text>
  <text x="127" y="68" fill="currentColor" font-size="11" text-anchor="middle">Requires +, ÷ Arithmetic</text>
  <text x="127" y="90" fill="#94a3b8" font-size="10.5" text-anchor="middle">Interval &amp; Ratio Scales</text>
  <text x="127" y="128" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">INVALID for Categorical</text>

  <!-- Median -->
  <rect x="257" y="15" width="225" height="140" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="369" y="42" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">MEDIAN (Middle Rank)</text>
  <text x="369" y="68" fill="currentColor" font-size="11" text-anchor="middle">Requires Natural Order (&lt;, &gt;)</text>
  <text x="369" y="90" fill="#94a3b8" font-size="10.5" text-anchor="middle">50% Cumulative Threshold</text>
  <text x="369" y="128" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">VALID for Ordinal &amp; Numeric</text>

  <!-- Mode -->
  <rect x="500" y="15" width="225" height="140" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.5"/>
  <text x="612" y="42" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">MODE (Most Common)</text>
  <text x="612" y="68" fill="currentColor" font-size="11" text-anchor="middle">Requires Equality (=, ≠) Only</text>
  <text x="612" y="90" fill="#94a3b8" font-size="10.5" text-anchor="middle">Category Label (not count!)</text>
  <text x="612" y="128" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">ALL Data Types (Universal)</text>
</svg>
</div>

---

### 6.1 Why Mean Cannot Be Calculated for Categorical Data

The arithmetic mean requires adding all values and dividing by the total count:
$$\bar{x} = \frac{\sum x_i}{n}$$
* **Why it fails on categorical data:** You cannot add "Red" + "Blue" + "Green". Addition is not defined for qualitative labels.
* **The Numerical Code Trap:**
  * Datasets often represent categorical variables with numeric codes:
    $$\text{Gender: } 1 = \text{Female}, \quad 2 = \text{Male}$$
  * If a sample has 60 females and 40 males, computing an average:
    $$\text{Mean} = \frac{(60 \times 1) + (40 \times 2)}{100} = \frac{60 + 80}{100} = 1.4$$
  * A value of $1.4$ is meaningless. A person cannot be "1.4". The numbers 1 and 2 are arbitrary identification labels, not quantities.
  * **Rule:** The arithmetic mean is **never valid** for categorical data.

---

### 6.2 The Mode: Definition, Universality & Modality Types

* **Definition:** The **Mode** is the category that appears with the **highest absolute frequency** (the most frequent category).
* **Universality:** The mode is the **ONLY** measure of central tendency applicable to **Nominal Data**. It can also be used for Ordinal and Numerical data.
* **Key Characteristic:** The mode is always a **category label**, not its frequency count!
  * If the category "Python" appears 80 times (more than any other language), the mode is **"Python"**, NOT 80.

#### Modality Classifications:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 155" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Unimodal -->
  <rect x="10" y="15" width="175" height="125" rx="8" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.4"/>
  <rect x="52" y="75" width="16" height="25" fill="#94a3b8" opacity="0.5"/>
  <rect x="88" y="45" width="16" height="55" fill="#38bdf8"/>
  <rect x="124" y="70" width="16" height="30" fill="#94a3b8" opacity="0.5"/>
  <text x="97" y="120" fill="currentColor" font-size="11.5" font-weight="700" text-anchor="middle">Unimodal (1 Peak)</text>

  <!-- Bimodal -->
  <rect x="198" y="15" width="175" height="125" rx="8" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.4"/>
  <rect x="240" y="45" width="16" height="55" fill="#34d399"/>
  <rect x="276" y="78" width="16" height="22" fill="#94a3b8" opacity="0.5"/>
  <rect x="312" y="45" width="16" height="55" fill="#34d399"/>
  <text x="285" y="120" fill="currentColor" font-size="11.5" font-weight="700" text-anchor="middle">Bimodal (2 Peaks)</text>

  <!-- Multimodal -->
  <rect x="386" y="15" width="175" height="125" rx="8" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.4"/>
  <rect x="415" y="48" width="14" height="52" fill="#a78bfa"/>
  <rect x="442" y="78" width="14" height="22" fill="#94a3b8" opacity="0.5"/>
  <rect x="469" y="48" width="14" height="52" fill="#a78bfa"/>
  <rect x="496" y="78" width="14" height="22" fill="#94a3b8" opacity="0.5"/>
  <rect x="523" y="48" width="14" height="52" fill="#a78bfa"/>
  <text x="473" y="120" fill="currentColor" font-size="11.5" font-weight="700" text-anchor="middle">Multimodal (3+ Peaks)</text>

  <!-- No Mode -->
  <rect x="574" y="15" width="175" height="125" rx="8" fill="#94a3b8" fill-opacity="0.06" stroke="#94a3b8" stroke-width="1.4"/>
  <rect x="616" y="60" width="16" height="40" fill="#94a3b8" opacity="0.7"/>
  <rect x="652" y="60" width="16" height="40" fill="#94a3b8" opacity="0.7"/>
  <rect x="688" y="60" width="16" height="40" fill="#94a3b8" opacity="0.7"/>
  <text x="661" y="120" fill="currentColor" font-size="11.5" font-weight="700" text-anchor="middle">No Mode (All Equal)</text>
</svg>
</div>

1. **Unimodal:** Exactly one category has the maximum frequency.
   * *Example:* Frequencies {A: 10, B: 25, C: 15} $\implies$ Mode = **B**.
2. **Bimodal:** Two distinct categories tie for the highest frequency.
   * *Example:* Frequencies {A: 30, B: 30, C: 12} $\implies$ Modes = **A and B**.
3. **Multimodal:** Three or more categories tie for the highest frequency.
4. **No Mode:** If all categories have the exact same frequency, there is no single category that stands out.
   * *Example:* Frequencies {A: 20, B: 20, C: 20} $\implies$ **No Mode**.

---

### 6.3 The Median: The Requirement of Natural Order

* **Definition:** The **Median** is the value of the middle observation when the data points are arranged in ascending or descending order.
* **Prerequisite:** To identify a "middle" value, the data **must have an inherent order** ($<$ or $>$).

> [!IMPORTANT]
> * **Nominal Data:** The median is **UNDEFINED / MEANINGLESS**. Because nominal categories (like blood groups or cities) have no natural order, sorting them is arbitrary, so any "middle" element depends entirely on how you wrote the list.
> * **Ordinal Data:** The median is **WELL-DEFINED and highly useful**. Because ordinal categories (like grades or satisfaction levels) have a natural hierarchy, a genuine middle observation exists.

---

### 6.4 Computing the Median for Ordinal Data (Odd vs. Even Sample Size)

Let a dataset of size $n$ consist of ordinal observations arranged in sorted order:
$$x_{(1)} \le x_{(2)} \le x_{(3)} \le \dots \le x_{(n)}$$

#### Case 1: When $n$ is Odd
The median is the observation located at the exact middle index:
$$\text{Position of Median} = \frac{n + 1}{2}$$
$$\text{Median} = x_{\left(\frac{n+1}{2}\right)}$$

*Worked Example (Odd $n$):*  
Nine customers rate a service on an ordinal scale: {Poor, Fair, Good, Very Good, Excellent}.  
The sorted responses ($n = 9$):
$$x = [\text{Poor, Fair, Fair, Good, \underline{Good}, Good, Very Good, Very Good, Excellent}]$$
$$\text{Position} = \frac{9 + 1}{2} = 5\text{th observation}$$
The 5th observation is **Good**.  
$$\text{Median} = \mathbf{Good}$$

---

#### Case 2: When $n$ is Even
When $n$ is even, there is no single middle point. There are two central positions:
$$\text{Position 1} = \frac{n}{2}, \quad \text{Position 2} = \frac{n}{2} + 1$$

In numerical data, you would average the two numbers: $(x_1 + x_2) / 2$. But for ordinal data, you cannot compute an arithmetic average of two labels (e.g., what is the average of "Good" and "Very Good"?).

* **Sub-case 2A: Both middle observations are the SAME category:**
  * If $x_{(n/2)}$ and $x_{(n/2 + 1)}$ share the same category, that category is unambiguously the median!
  * *Example:* $n = 10$. Position 5 is "Good", Position 6 is "Good".  
    $$\text{Median} = \mathbf{Good}$$
* **Sub-case 2B: The two middle observations are DIFFERENT categories:**
  * *Example:* Position 5 is "Fair", Position 6 is "Good".
  * Because we cannot add and divide categories, we report:
    1. The median lies between the two categories: **"Between Fair and Good"**, OR
    2. Both categories are cited as the median range, OR
    3. We apply the **Cumulative Relative Frequency Threshold Rule** ($50\%$ threshold), which determines the first category that covers at least half the sample.

---

### 6.5 The 50% Cumulative Relative Frequency Threshold Method

The standard, robust method taught in IIT Madras Statistics 1 to find the median of ordinal data from a frequency table is the **50% Cumulative Relative Frequency Threshold Rule**:

> [!TIP]
> **The 50% Rule for Ordinal Median:**  
> The **Median** is the **first category whose cumulative relative frequency reaches or exceeds 0.50 (50%)**.

$$\text{Median} = C_k \quad \text{such that} \quad crf_{k-1} < 0.50 \quad \text{and} \quad crf_k \ge 0.50$$

#### Step-by-Step Walkthrough:
Consider a satisfaction survey with $n = 250$ participants:

| Category ($C_i$) (Natural Order) | Frequency ($f_i$) | Relative Frequency ($rf_i$) | Cumulative Rel. Freq. ($crf_i$) |
| :--- | :---: | :---: | :---: |
| Very Dissatisfied | 25 | 0.10 (10%) | 0.10 (10%) |
| Dissatisfied | 50 | 0.20 (20%) | 0.30 (30%) |
| **Neutral** | **85** | **0.34 (34%)** | **0.64 (64%) $\leftarrow$ Crosses 50%!** |
| Satisfied | 65 | 0.26 (26%) | 0.90 (90%) |
| Very Satisfied | 25 | 0.10 (10%) | 1.00 (100%) |

* At "Dissatisfied", cumulative percentage is $30\%$, which is $< 50\%$.
* At "Neutral", cumulative percentage jumps to $64\%$, which is $\ge 50\%$.
* Therefore, the middle observation (both 125th and 126th out of 250) falls in the "Neutral" group.
* $$\text{Median} = \mathbf{Neutral}$$

---

### 6.6 Master Summary: Central Tendency across Measurement Scales

| Scale of Measurement | Mode | Median | Mean |
| :--- | :---: | :---: | :---: |
| **Nominal** | **VALID** (Only option) | Meaningless | Meaningless |
| **Ordinal** | **VALID** | **VALID** (Preferred) | Meaningless |
| **Interval** | **VALID** | **VALID** | **VALID** (Preferred) |
| **Ratio** | **VALID** | **VALID** | **VALID** (Preferred) |

---

## W2_T1: Tutorial 1 — Problems on Charts and Tables

This tutorial focuses on numerical problem-solving using frequency distributions, relative frequencies, and angle conversions.

### 7.1 Reconstructing Incomplete Frequency & Relative Frequency Tables

In statistical exams and real-world tasks, you frequently encounter tables where some cells are missing. You can reconstruct missing values using the mathematical properties of frequency distributions:

1. $\sum f_i = n$
2. $rf_i = \frac{f_i}{n} \implies f_i = rf_i \times n$
3. $n = \frac{f_i}{rf_i}$
4. $\sum rf_i = 1.00$
5. $\theta_i = rf_i \times 360^\circ$

---

### 7.2 Converting Between Counts, Percentages, and Pie Chart Angles

#### Conversion Formulas:
$$\text{Angle } \theta_i = \left(\frac{f_i}{n}\right) \times 360^\circ = rf_i \times 360^\circ$$
$$\text{Relative Frequency } rf_i = \frac{\theta_i}{360^\circ}$$
$$\text{Absolute Count } f_i = \left(\frac{\theta_i}{360^\circ}\right) \times n$$

---

### 7.3 Detailed Problem Walkthroughs (Song Genres & Ratings)

#### Problem 1: Music Streaming Library (Incomplete Table)
A music streaming platform analyzes a playlist of $n = 400$ songs categorized by genre. Fill in the missing values ($A, B, C, D, E$):

| Genre | Frequency ($f_i$) | Relative Frequency ($rf_i$) | Pie Slice Angle ($\theta_i$) |
| :--- | :---: | :---: | :---: |
| Pop | 160 | $A$ | $B$ |
| Rock | $C$ | $0.25$ | $90^\circ$ |
| Classical | 40 | $0.10$ | $D$ |
| Electronic | $E$ | $0.15$ | $54^\circ$ |
| Hip-Hop | 20 | $0.05$ | $18^\circ$ |
| **Total** | **400** | **1.00** | **360°** |

**Step-by-step Solution:**
1. **Find $A$ (Relative frequency of Pop):**
   $$A = \frac{f_{\text{Pop}}}{n} = \frac{160}{400} = \mathbf{0.40}$$
2. **Find $B$ (Angle of Pop):**
   $$B = rf_{\text{Pop}} \times 360^\circ = 0.40 \times 360^\circ = \mathbf{144^\circ}$$
3. **Find $C$ (Frequency of Rock):**
   $$C = rf_{\text{Rock}} \times n = 0.25 \times 400 = \mathbf{100}$$
4. **Find $D$ (Angle of Classical):**
   $$D = rf_{\text{Classical}} \times 360^\circ = 0.10 \times 360^\circ = \mathbf{36^\circ}$$
5. **Find $E$ (Frequency of Electronic):**
   $$E = rf_{\text{Electronic}} \times n = 0.15 \times 400 = \mathbf{60}$$
6. **Cross-Check Verification:**
   * Frequency sum: $160 + 100 + 40 + 60 + 20 = 400$ (Matches $n$).
   * Relative Frequency sum: $0.40 + 0.25 + 0.10 + 0.15 + 0.05 = 1.00$ (Matches 1.0).
   * Angle sum: $144^\circ + 90^\circ + 36^\circ + 54^\circ + 18^\circ = 360^\circ$ (Matches 360°).

---

#### Problem 2: Finding Mode and Median from a Frequency Table
A university course records the following evaluation feedback from 80 students:

| Response Rating ($C_i$) | Frequency ($f_i$) | Relative Frequency ($rf_i$) | Cumulative Relative Frequency ($crf_i$) |
| :--- | :---: | :---: | :---: |
| 1 - Poor | 8 | $0.10$ | $0.10$ |
| 2 - Average | 16 | $0.20$ | $0.30$ |
| 3 - Good | 32 | $0.40$ | $0.70$ |
| 4 - Very Good | 16 | $0.20$ | $0.90$ |
| 5 - Excellent | 8 | $0.10$ | $1.00$ |

1. **Find the Mode:**
   * The highest frequency is $32$, which corresponds to the category **"3 - Good"**.
   * Mode = **3 - Good** (Unimodal distribution).
2. **Find the Median:**
   * Using the $50\%$ cumulative threshold method:
   * Up to "2 - Average", cumulative relative frequency is $0.30$ ($30\% < 50\%$).
   * At "3 - Good", cumulative relative frequency reaches $0.70$ ($70\% \ge 50\%$).
   * Median = **3 - Good**.

---

## W2_T2: Tutorial 2 — Misleading Graphs in Practice

Tutorial 2 covers the critical evaluation of visualizations to detect bias, technical flaws, and deceptive designs.

### 8.1 Deconstructing Real-World Visual Distortions

Data graphics can deceive in five predictable ways:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 155" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="15" width="140" height="125" rx="8" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.4"/>
  <text x="80" y="45" fill="#f43f5e" font-size="11.5" font-weight="700" text-anchor="middle">1. Truncated Axis</text>
  <text x="80" y="75" fill="#94a3b8" font-size="10" text-anchor="middle">Baseline ≠ 0</text>
  <text x="80" y="95" fill="#94a3b8" font-size="10" text-anchor="middle">Exaggerates gaps</text>

  <rect x="160" y="15" width="140" height="125" rx="8" fill="#f59e0b" fill-opacity="0.06" stroke="#f59e0b" stroke-width="1.4"/>
  <text x="230" y="45" fill="#f59e0b" font-size="11.5" font-weight="700" text-anchor="middle">2. 3D Tilting</text>
  <text x="230" y="75" fill="#94a3b8" font-size="10" text-anchor="middle">Foreshortening</text>
  <text x="230" y="95" fill="#94a3b8" font-size="10" text-anchor="middle">Front looks huge</text>

  <rect x="310" y="15" width="140" height="125" rx="8" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.4"/>
  <text x="380" y="45" fill="#fbbf24" font-size="11.5" font-weight="700" text-anchor="middle">3. Pictograms</text>
  <text x="380" y="75" fill="#94a3b8" font-size="10" text-anchor="middle">2D/3D icon scale</text>
  <text x="380" y="95" fill="#94a3b8" font-size="10" text-anchor="middle">Squares/cubes area</text>

  <rect x="460" y="15" width="140" height="125" rx="8" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.4"/>
  <text x="530" y="45" fill="#a78bfa" font-size="11.5" font-weight="700" text-anchor="middle">4. Bad Ordering</text>
  <text x="530" y="75" fill="#94a3b8" font-size="10" text-anchor="middle">Scrambled Ordinal</text>
  <text x="530" y="95" fill="#94a3b8" font-size="10" text-anchor="middle">Breaks rank logic</text>

  <rect x="610" y="15" width="140" height="125" rx="8" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.4"/>
  <text x="680" y="45" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="middle">5. Invalid Pie</text>
  <text x="680" y="75" fill="#94a3b8" font-size="10" text-anchor="middle">Sum ≠ 100%</text>
  <text x="680" y="95" fill="#94a3b8" font-size="10" text-anchor="middle">Overlapping groups</text>
</svg>
</div>

---

### 8.2 Spotting Non-Zero Baselines and Broken Axes

* **The Tell-tale Sign:** Look at the origin where the horizontal and vertical axes meet. If the number is anything other than $0$ (e.g., starts at $50, 90, 1000$), the graph is truncated.
* **Why it matters:** It visually amplifies slight variations into dramatic cliffs or spikes.
* **How to fix it:** Redraw the chart with the vertical axis starting at $0$. Small differences will immediately settle into their realistic, proportional perspective.

---

### 8.3 The Pictogram Area Expansion Trap

* **The Problem:** Replacing rectangular bars with graphics (e.g., money bags, people, fuel tanks).
* **The Violation:** If quantity doubles, both height and width of the image are scaled by 2, causing the visible surface area to increase by $2^2 = 4\times$. If drawn with 3D volume, it increases by $2^3 = 8\times$.
* **How to fix it:** If icons must be used for presentation, use a **unit pictograph** (repeated identical icons of fixed size). For example, draw 1 small bag for ₹10 Cr, and 2 identical small bags side-by-side for ₹20 Cr. This keeps total visual area strictly proportional to the data.

---

### 8.4 Audit Checklist for Evaluating Statistical Graphs

Use this 6-point checklist to audit any chart or infographic:

| Check # | Audit Question | Correct Condition | Red Flag / Violation |
| :---: | :--- | :--- | :--- |
| **1** | Does the bar chart vertical axis start at zero? | Starts strictly at $0$. | Starts at a non-zero number (e.g., 50, 90%). |
| **2** | Is the Area Principle respected? | Area $\propto$ Frequency. | 2D/3D scaling of icons, varying bar widths. |
| **3** | Are pie chart slices summing to 100%? | Total sum $= 100\%$ ($360^\circ$). | Sum $\neq 100\%$ or multiple answers allowed. |
| **4** | Is the chart free of 3D distortion? | Clean, flat 2D projection. | Tilted perspective, foreground magnification. |
| **5** | Are categories ordered logically? | Natural order for Ordinal; Pareto for Nominal. | Ordinal categories sorted by frequency. |
| **6** | Is the data-to-ink ratio optimized? | Clean lines, clear labels, minimal decoration. | Distracting backgrounds, heavy grids, chartjunk. |

---

## W2_T3: Tutorial 3 — Conditional Aggregation in Google Sheets (`SUMIF`)

### 9.1 Purpose: When to Use `SUMIF` vs. `COUNTIF` vs. `SUM`

Spreadsheet calculations often require aggregating subsets of data based on category labels:

* **`SUM(range)`:** Adds up every number in a range, with no filtering.
* **`COUNTIF(range, criterion)`:** Counts the number of cells that meet a condition (used to build **Frequency Tables**).
* **`SUMIF(range, criterion, sum_range)`:** Adds values from a numerical column **only when a related categorical column meets a specific condition**.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 190" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-sum-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.5"/>
    </marker>
  </defs>

  <rect x="230" y="12" width="280" height="36" rx="8" fill="#38bdf8" fill-opacity="0.1" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="370" y="34" fill="#38bdf8" font-size="12.5" font-weight="700" text-anchor="middle">What is your aggregation goal?</text>

  <path d="M 270 48 L 125 85" fill="none" stroke="currentColor" opacity="0.4" stroke-width="1.5" marker-end="url(#w2-sum-arr)"/>
  <path d="M 370 48 L 370 85" fill="none" stroke="currentColor" opacity="0.4" stroke-width="1.5" marker-end="url(#w2-sum-arr)"/>
  <path d="M 470 48 L 615 85" fill="none" stroke="currentColor" opacity="0.4" stroke-width="1.5" marker-end="url(#w2-sum-arr)"/>

  <!-- SUM -->
  <rect x="15" y="90" width="220" height="85" rx="8" fill="#94a3b8" fill-opacity="0.06" stroke="#94a3b8" stroke-width="1.4"/>
  <text x="125" y="114" fill="currentColor" font-size="12" font-weight="700" text-anchor="middle">SUM(range)</text>
  <text x="125" y="135" fill="#94a3b8" font-size="10.5" text-anchor="middle">Add ALL numeric cells</text>
  <text x="125" y="152" fill="#94a3b8" font-size="10.5" text-anchor="middle">Unconditional total</text>

  <!-- COUNTIF -->
  <rect x="260" y="90" width="220" height="85" rx="8" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.4"/>
  <text x="370" y="114" fill="#a78bfa" font-size="12" font-weight="700" text-anchor="middle">COUNTIF(range, crit)</text>
  <text x="370" y="135" fill="currentColor" font-size="10.5" text-anchor="middle">Count matching cells</text>
  <text x="370" y="152" fill="#a78bfa" font-size="10.5" font-weight="600" text-anchor="middle">Builds Frequency Tables</text>

  <!-- SUMIF -->
  <rect x="505" y="90" width="220" height="85" rx="8" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.4"/>
  <text x="615" y="114" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">SUMIF(range, crit, sum)</text>
  <text x="615" y="135" fill="currentColor" font-size="10.5" text-anchor="middle">Sum numerical col FOR</text>
  <text x="615" y="152" fill="#34d399" font-size="10.5" font-weight="600" text-anchor="middle">a specific category</text>
</svg>
</div>

---

### 9.2 Detailed Syntax: `=SUMIF(range, criterion, [sum_range])`

```excel
=SUMIF(range, criterion, [sum_range])
```

#### Parameters:
1. **`range` (Criterion Evaluation Range):**  
   The column or cell block tested against your condition (e.g., `$A$2:$A$100`, containing categories like Department or City).
2. **`criterion` (Condition / Filter):**  
   The condition that must be met. Can be:
   * A fixed text string: `"Electronics"`, `"Passed"`.
   * A numerical condition in quotes: `">100"`, `"<=50"`, `"=0"`.
   * A cell reference: `E2`, `$E$2`.
3. **`[sum_range]` (Optional Numerical Sum Range):**  
   The actual column containing numbers to be added (e.g., `$C$2:$C$100`, containing Revenue or Salary).  
   * *Note:* If `[sum_range]` is omitted, Google Sheets will sum the cells in the first `range` parameter.

---

### 9.3 Text Filters, Numerical Comparisons, and Cell References

* **Filtering by Exact Text:**
  ```excel
  =SUMIF($A$2:$A$50, "South", $B$2:$B$50)
  ```
  *(Sums all sales in column B where the region in column A is "South".)*
* **Filtering by Cell Reference (Best practice for dragging formulas):**
  ```excel
  =SUMIF($A$2:$A$50, D2, $B$2:$B$50)
  ```
  *(Cell D2 contains the category name. As you drag the formula down, D2 becomes D3, D4, etc.)*
* **Numerical Comparison Operators:**
  ```excel
  =SUMIF($B$2:$B$50, ">50000", $B$2:$B$50)
  ```
  *(Sums all transactions in column B that exceed ₹50,000.)*

---

### 9.4 Practical Spreadsheet Implementation

Consider an inventory sheet:

| Row | Column A (Department) | Column B (Items Sold) | Column C (Total Revenue ₹) |
| :---: | :--- | :---: | :---: |
| **1** | **Department** | **Items Sold** | **Total Revenue** |
| **2** | Books | 15 | 4,500 |
| **3** | Electronics | 4 | 80,000 |
| **4** | Clothing | 20 | 12,000 |
| **5** | Books | 30 | 9,000 |
| **6** | Electronics | 6 | 120,000 |

To compute the total revenue generated exclusively by the **Books** department:
```excel
=SUMIF($A$2:$A$6, "Books", $C$2:$C$6)
```
* **Execution:** Google Sheets checks Column A. Rows 2 and 5 match `"Books"`. It adds the corresponding values from Column C ($4,500 + 9,000$):
* **Result:** `13,500`.

---

## W2_T4: Tutorial 4 — Relational Lookups in Google Sheets (`VLOOKUP`)

### 10.1 The Role of Lookups in Data Pipelines

In real-world data science, information is often split across multiple tables:
* One table contains Student Roll Numbers and Test Scores.
* A separate master table maps Score Ranges to Letter Grades.
* Another table maps Student Roll Numbers to Student Names and Contact Info.

Rather than manually matching records across tables, the **`VLOOKUP` (Vertical Lookup)** function searches for an identifier down the rows of a table and retrieves related data from the same row.

---

### 10.2 Syntax: `=VLOOKUP(search_key, range, index, [is_sorted])`

```excel
=VLOOKUP(search_key, range, index, [is_sorted])
```

#### The Four Parameters:
1. **`search_key`:** The value you want to look up (e.g., a student ID in cell `D2`, or a product code `"P105"`).
2. **`range`:** The reference table where the search is conducted (e.g., `$A$2:$C$100`).
3. **`index`:** The column number in `range` from which to return data, counting from the left.
   * The leftmost column of `range` is **Column 1**.
   * The second column is **Column 2**, and so on.
4. **`[is_sorted]` (Exact vs. Approximate Match):** A boolean flag (`TRUE` or `FALSE`):
   * **`FALSE` (or `0`):** Requires an **EXACT match**. If the exact key is not found, returns `#N/A`.
   * **`TRUE` (or `1`):** Allows an **APPROXIMATE match**. Assumes the lookup column is sorted in ascending order. Finds the largest value less than or equal to `search_key`.

---

### 10.3 The Golden Rule: Search Key MUST Be in the Leftmost Column

> [!CAUTION]
> **The Golden Rule of `VLOOKUP`:**  
> The `search_key` MUST ALWAYS exist in the **FIRST (leftmost) column** of your defined `range`.

* `VLOOKUP` searches *only* down column 1 of the given range, and looks *only* to the right.
* If your product IDs are in Column B and prices are in Column A, `VLOOKUP` cannot look backward to Column A if your range is `A2:B100`! You must either rearrange columns or define the range starting at the search column.

---

### 10.4 Exact Match (`FALSE`) vs. Approximate Range Match (`TRUE`)

Choosing the wrong `is_sorted` argument is the single most common spreadsheet error:

| Feature | `is_sorted = FALSE` (or `0`) | `is_sorted = TRUE` (or `1`) |
| :--- | :--- | :--- |
| **Search Mechanism** | Searches for the exact character/numeric match. | Finds the closest value $\le$ search key. |
| **Table Sorting Required?** | **NO**. Table can be in any random order. | **YES!** Column 1 must be strictly sorted ascending. |
| **Default in Sheets/Excel** | Not default (must explicitly type `FALSE`). | Default setting if omitted. |
| **Primary Use Cases** | Product catalogs, PIN codes, Employee IDs, Phone numbers. | Tax slabs, commission brackets, letter grade cutoffs. |

#### Case A: Exact Match Example (`FALSE`)
Master Table in `$A$2:$B$5`:

| Column A (Roll No) | Column B (Student Name) |
| :---: | :--- |
| 101 | Aarav |
| 102 | Bhavna |
| 103 | Chetan |
| 104 | Divya |

In cell `E2`, to look up the name for Roll Number in `D2`:
```excel
=VLOOKUP(D2, $A$2:$B$5, 2, FALSE)
```
If `D2` is `103`, the formula returns `"Chetan"`. If `D2` is `105`, it returns `#N/A` (Not Available).

#### Case B: Approximate Match Example (`TRUE`)
Grade Cutoff Table in `$A$2:$B$6` (must be sorted ascending!):

| Column A (Minimum Marks) | Column B (Assigned Grade) |
| :---: | :---: |
| 0 | U |
| 40 | P |
| 60 | C |
| 75 | B |
| 90 | A |

In cell `D2`, a student has scored `82` marks. To find their grade:
```excel
=VLOOKUP(D2, $A$2:$B$6, 2, TRUE)
```
* **Execution:** Google Sheets scans Column A: $0 \le 82$, $40 \le 82$, $60 \le 82$, $75 \le 82$, but $90 > 82$.
* It steps back to the largest value less than or equal to 82, which is $75$.
* It returns the corresponding value from Column 2: **"B"**.

---

### 10.5 Common Bugs, `#N/A` Errors, and Table Range Locking (`$`)

1. **Forgetting Absolute Reference Signs (`$`):**
   * *Buggy:* `=VLOOKUP(D2, A2:B5, 2, FALSE)`
   * When dragged down to row 3, the table range shifts down to `A3:B6`. Row 2 disappears from the search area!
   * *Fix:* Always lock your master table with dollar signs: `$A$2:$B$5`.
2. **Forgetting the `FALSE` parameter:**
   * If you write `=VLOOKUP(D2, $A$2:$B$5, 2)`, the fourth argument defaults to `TRUE`. If your master table is not sorted alphabetically, it will return incorrect names without warning!
3. **Leading / Trailing Whitespace:**
   * If `search_key` has a hidden space (`"101 "`), it will not match `"101"`, throwing an `#N/A` error. Use `=TRIM()` to clean up whitespace.

---

## Week 2 High-Yield Summary & Quick Revision Sheet

> [!IMPORTANT]
> **Week 2 Core Insights at a Glance:**
> 1. **Categorical Data Types:**
>    * **Nominal:** Unordered groups ($=, \neq$). Measure of center: **Mode** only.
>    * **Ordinal:** Ordered groups ($<, >$). Measures of center: **Mode** and **Median**.
> 2. **Frequency Metrics:**
>    * Absolute frequency: $f_i$ (raw count). $\sum f_i = n$.
>    * Relative frequency: $rf_i = f_i / n$. $\sum rf_i = 1.00$.
>    * Percentage: $P_i = rf_i \times 100\%$. $\sum P_i = 100\%$.
>    * **Cumulative Frequency:** Meaningful **ONLY for Ordinal data**. Meaningless for Nominal data.
> 3. **The Area Principle:**
>    * The visual area of a graphic element must be strictly proportional to the data value.
>    * Avoid scaling icons in 2D/3D (pictograms), which square or cube the perceived size.
> 4. **Bar Chart vs. Pie Chart Rules:**
>    * Bar charts: Bars must have uniform width and **never touch** (separated by spaces).
>    * The vertical axis on a bar chart **MUST start at zero ($0$)**. Truncated baselines mislead.
>    * Pie charts: Slices must sum to $360^\circ$ and $100\%$. Central angle $\theta_i = rf_i \times 360^\circ$. Use only for 3–6 categories.
>    * **Pareto Chart:** Bar chart sorted in descending order of frequency + cumulative line. Apply **only to Nominal data**, never to Ordinal data.
> 5. **Mode and Median Rules:**
>    * Arithmetic **Mean is impossible** for categorical data.
>    * **Mode:** The most frequent category. Applies to all categorical data.
>    * **Median for Ordinal Data:** The first category where cumulative relative frequency reaches or exceeds $50\%$ ($0.50$).
> 6. **Spreadsheet Functions:**
>    * `=COUNTIF(range, criterion)`: Counts occurrences matching a condition.
>    * `=SUMIF(range, criterion, sum_range)`: Adds numbers in `sum_range` where `range` meets `criterion`.
>    * `=VLOOKUP(search_key, range, index, is_sorted)`: Looks up `search_key` in the first column of `range` and returns the item from column `index`. Use `FALSE` for exact match, `TRUE` for sorted numeric range brackets.

---

## Practice Questions & Self-Assessment with Step-by-Step Solutions

### Question 1: Incomplete Table, Relative Frequency & Pie Chart Angles
A tech company audits customer support ticket categories across $n = 500$ reported issues. Fill in the missing values ($A, B, C, D, E$):

| Issue Category | Frequency ($f_i$) | Relative Frequency ($rf_i$) | Percentage ($P_i$) | Pie Chart Angle ($\theta_i$) |
| :--- | :---: | :---: | :---: | :---: |
| Login Failure | 175 | $A$ | $35\%$ | $B$ |
| Billing Error | $C$ | $0.20$ | $20\%$ | $72^\circ$ |
| Feature Request | 75 | $0.15$ | $15\%$ | $D$ |
| UI Bug | 100 | $E$ | $20\%$ | $72^\circ$ |
| Account Cancellation | 50 | $0.10$ | $10\%$ | $36^\circ$ |
| **Total** | **500** | **1.00** | **100%** | **360°** |

**Solution:**
1. **Calculate $A$ (Relative frequency of Login Failure):**
   $$A = \frac{f_1}{n} = \frac{175}{500} = \mathbf{0.35}$$
2. **Calculate $B$ (Pie slice angle for Login Failure):**
   $$B = rf_1 \times 360^\circ = 0.35 \times 360^\circ = \mathbf{126^\circ}$$
3. **Calculate $C$ (Frequency of Billing Error):**
   $$C = rf_2 \times n = 0.20 \times 500 = \mathbf{100}$$
4. **Calculate $D$ (Pie slice angle for Feature Request):**
   $$D = rf_3 \times 360^\circ = 0.15 \times 360^\circ = \mathbf{54^\circ}$$
5. **Calculate $E$ (Relative frequency of UI Bug):**
   $$E = \frac{f_4}{n} = \frac{100}{500} = \mathbf{0.20}$$
6. **Verification:**
   * Frequency sum: $175 + 100 + 75 + 100 + 50 = 500$.
   * Angle sum: $126^\circ + 72^\circ + 54^\circ + 72^\circ + 36^\circ = 360^\circ$.

---

### Question 2: Median and Mode of an Ordinal Dataset
A hotel collects feedback ratings from $n = 160$ guests on an ordinal scale: {1-Terrible, 2-Poor, 3-Average, 4-Good, 5-Excellent}. The data is summarized below:

| Rating ($C_i$) | Frequency ($f_i$) |
| :---: | :---: |
| 1 - Terrible | 16 |
| 2 - Poor | 24 |
| 3 - Average | 48 |
| 4 - Good | 56 |
| 5 - Excellent | 16 |

1. Identify the **Mode** of the ratings.
2. Construct the Cumulative Frequency and Cumulative Relative Frequency distributions.
3. Determine the **Median** rating using the $50\%$ cumulative relative frequency threshold rule.

**Solution:**
1. **Finding the Mode:**
   * The highest frequency is $56$, corresponding to **4 - Good**.
   * Mode = **4 - Good**.

2. **Constructing the Cumulative Distribution Table:**

| Rating ($C_i$) | Frequency ($f_i$) | Relative Frequency ($rf_i = f_i/160$) | Cumulative Freq ($cf_i$) | Cumulative Rel. Freq ($crf_i$) |
| :---: | :---: | :---: | :---: | :---: |
| 1 - Terrible | 16 | $16/160 = 0.10$ | 16 | $0.10$ ($10\%$) |
| 2 - Poor | 24 | $24/160 = 0.15$ | 40 | $0.25$ ($25\%$) |
| 3 - Average | 48 | $48/160 = 0.30$ | 88 | $0.55$ ($55\%$) |
| 4 - Good | 56 | $56/160 = 0.35$ | 144 | $0.90$ ($90\%$) |
| 5 - Excellent | 16 | $16/160 = 0.10$ | 160 | $1.00$ ($100\%$) |

3. **Finding the Median:**
   * Looking down the Cumulative Relative Frequency column ($crf_i$):
     * At Category 2 (Poor), $crf = 0.25 < 0.50$.
     * At Category 3 (Average), $crf = 0.55 \ge 0.50$.
   * The $50\%$ threshold ($80\text{th}$ and $81\text{st}$ observation out of 160) is reached inside Category 3.
   * Median = **3 - Average**.

---

### Question 3: Spotting Visual Fallacies
An advertisement displays a bar chart comparing customer satisfaction for Brand X ($92\%$) and Brand Y ($88\%$). The bar for Brand X is drawn at a physical height of $8\text{ cm}$, while the bar for Brand Y is drawn at a physical height of $2\text{ cm}$.

1. Explain why this bar chart is misleading and identify the specific rule violated.
2. Determine at what value the vertical axis was started to create this visual distortion.
3. What would be the correct physical height of Brand Y's bar if Brand X is $8\text{ cm}$ tall and the vertical axis honestly starts at $0\%$?

**Solution:**
1. **Violation:**
   * The chart violates the **Baseline Rule** and the **Area Principle**.
   * The true ratio of satisfaction is $92 / 88 \approx 1.045$ ($4.5\%$ higher).
   * But visually, the ratio of bar heights is $8\text{ cm} / 2\text{ cm} = 4.0$ ($300\%$ higher / 4 times larger).
   * This indicates a **truncated axis** that cuts off the bottom of the bars to exaggerate a tiny difference.

2. **Finding the Axis Start Value ($y_0$):**
   * The drawn height of a bar is proportional to $(\text{Value} - y_0)$, where $y_0$ is the axis starting point:
     $$\frac{92 - y_0}{88 - y_0} = \frac{8}{2} = 4$$
     $$92 - y_0 = 4(88 - y_0)$$
     $$92 - y_0 = 352 - 4y_0$$
     $$3y_0 = 352 - 92 = 260$$
     $$y_0 = \frac{260}{3} \approx 86.67\%$$
   * The vertical axis started at approximately **$86.7\%$** instead of $0\%$.

3. **Calculating the Honest Bar Height:**
   * When the axis starts honestly at $0\%$, bar heights are directly proportional to the raw values:
     $$\frac{\text{Height}_Y}{\text{Height}_X} = \frac{88}{92}$$
     $$\text{Height}_Y = 8\text{ cm} \times \left(\frac{88}{92}\right) \approx \mathbf{7.65\text{ cm}}$$
   * On an honest chart, Brand Y ($7.65\text{ cm}$) looks almost as tall as Brand X ($8.0\text{ cm}$), visually reflecting the genuine close performance of both brands.

---

### Question 4: Spreadsheet Engineering (`SUMIF` & `VLOOKUP`)
You are building an automated analytics sheet for an e-commerce store:

* **Sheet 1 (`Orders`):**
  * Column A (`A2:A200`): Order ID
  * Column B (`B2:B200`): Product Code (e.g., `"P01"`, `"P02"`, `"P03"`)
  * Column C (`C2:C200`): Quantity Ordered
* **Sheet 2 (`Products`):**
  * Column A (`A2:A10`): Product Code
  * Column B (`B2:B10`): Unit Price (₹)
  * Column C (`C2:C10`): Product Category (`"Electronics"`, `"Apparel"`, `"Grocery"`)

1. In Sheet 1 (`Orders`), you create Column D to pull the **Unit Price** for each order from Sheet 2. Write the formula for cell `D2` ready to be dragged down to `D200`.
2. In Sheet 1 (`Orders`), Column E computes Total Revenue for each order using `=C2 * D2`. You want to find the total revenue generated exclusively across all orders where the Product Code is `"P01"`. Write the `SUMIF` formula.
3. What will happen if someone sorts Sheet 2 randomly and you wrote `=VLOOKUP(B2, Products!$A$2:$C$10, 2)` without the fourth argument?

**Solution:**
1. **`VLOOKUP` Formula for `D2`:**
   ```excel
   =VLOOKUP(B2, Products!$A$2:$B$10, 2, FALSE)
   ```
   * `B2` is the relative search key (Product Code).
   * `Products!$A$2:$B$10` is the locked absolute range containing the lookup table.
   * `2` is the index of Unit Price in that range.
   * `FALSE` enforces an **exact match**.

2. **`SUMIF` Formula for Product `"P01"` Revenue:**
   ```excel
   =SUMIF($B$2:$B$200, "P01", $E$2:$E$200)
   ```
   * `$B$2:$B$200` is the range of Product Codes.
   * `"P01"` is the criterion (or link to a cell containing `"P01"`).
   * `$E$2:$E$200` is the sum range containing Total Revenue.

3. **Consequence of Omitting the Fourth Parameter:**
   * If omitted, Google Sheets defaults the fourth parameter to `TRUE` (approximate match).
   * Approximate match requires the first column of the lookup table to be sorted alphabetically or numerically in ascending order.
   * Because Sheet 2 was sorted randomly, `VLOOKUP` with `TRUE` will traverse the binary search tree incorrectly, returning the wrong price for orders or throwing unexpected `#N/A` errors, corrupting all revenue figures silently.
