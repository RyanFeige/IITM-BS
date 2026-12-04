# Week 4: Association Between Two Variables — Contingency Tables, Scatter Plots, Covariance, Correlation, Fitting a Line & Point-Biserial Correlation

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Statistics 1 (Statistics for Data Science I - BSMA1002)  
> **Playlist Reference:** [Statistics for Data Science 1](https://www.youtube.com/playlist?list=PLZ2ps__7DhBYrMs3zybOqr1DzMFCX49xG)  
> **Related Notes:** [[Week 1 - Statistics]], [[Week 2 - Statistics]], [[Week 3 - Statistics]]  
> **Target Audience:** Students & Data Science Learners (Written in plain, easy-to-understand words with full mathematical rigor, step-by-step arithmetic proofs, responsive CSS/SVG diagrams, and real-world IITM problem breakdowns)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#1. Introduction to Bivariate Data Analysis & Week 4 Roadmap|1. Introduction to Bivariate Data Analysis & Week 4 Roadmap]]
> 2. [[#2. W4_L1 Course Review & Transition to Bivariate Analysis|2. W4_L1: Course Review & Transition to Bivariate Analysis]]
> 3. [[#3. W4_L2 Association Between Two Categorical Variables — Introduction|3. W4_L2: Association Between Two Categorical Variables — Introduction]]
> 4. [[#4. W4_L3 Association Between Two Categorical Variables — Relative Frequencies & Visualizations|4. W4_L3: Association Between Two Categorical Variables — Relative Frequencies & Visualizations]]
> 5. [[#5. W4_L4 Association Between Two Numerical Variables — Scatter Plots|5. W4_L4: Association Between Two Numerical Variables — Scatter Plots]]
> 6. [[#6. W4_L5 Describing Association in Scatter Plots|6. W4_L5: Describing Association in Scatter Plots]]
> 7. [[#7. W4_L6 Association Between Two Numerical Variables — Covariance|7. W4_L6: Association Between Two Numerical Variables — Covariance]]
> 8. [[#8. W4_L7 Association Between Two Numerical Variables — Pearson's Correlation Coefficient|8. W4_L7: Association Between Two Numerical Variables — Pearson's Correlation Coefficient]]
> 9. [[#9. W4_L8 Fitting a Line — Simple Linear Regression & $R^2$|9. W4_L8: Fitting a Line — Simple Linear Regression & $R^2$]]
> 10. [[#10. W4_L9 Association Between Categorical & Numerical Variables|10. W4_L9: Association Between Categorical & Numerical Variables]]
> 11. [[#11. W4_T1 Tutorial 1 — Tabular Categorical Data College Charity Donations|11. W4_T1: Tutorial 1 — Tabular Categorical Data: College Charity Donations]]
> 12. [[#12. W4_T2 Tutorial 2 — Sample Correlation Temperature (in Kelvin) & Beach Visitors|12. W4_T2: Tutorial 2 — Sample Correlation: Temperature (in Kelvin) & Beach Visitors]]
> 13. [[#13. W4_T3 Tutorial 3 — Interpreting Scatter Plots & Correlation Coefficient|13. W4_T3: Tutorial 3 — Interpreting Scatter Plots & Correlation Coefficient]]
> 14. [[#14. Week 4 Spreadsheet Masterclass Google Sheets & Excel Statistical Functions|14. Week 4 Spreadsheet Masterclass: Google Sheets & Excel Statistical Functions]]
> 15. [[#15. Week 4 High-Yield Summary & Quick Revision Formula Sheet|15. Week 4 High-Yield Summary & Quick Revision Formula Sheet]]
> 16. [[#16. Practice Questions & Self-Assessment with Step-by-Step Solutions|16. Practice Questions & Self-Assessment with Step-by-Step Solutions]]

---

## 1. Introduction to Bivariate Data Analysis & Week 4 Roadmap

In **[[Week 1 - Statistics|Week 1]], [[Week 2 - Statistics|Week 2]], and [[Week 3 - Statistics|Week 3]]**, we focused on **Univariate Analysis** — examining a single variable at a time:
- In Week 2, we counted categories, plotted bar/pie charts, and found the mode and median of categorical variables.
- In Week 3, we computed the mean, median, mode, range, variance, standard deviation, quartiles, and box plots of numerical variables.

However, real-world data science is almost never about single variables in isolation. We do not just ask: *"What is the average salary?"* or *"What is the distribution of years of experience?"* Instead, we ask:
> **"Does salary increase as years of experience increase?"**  
> **"Does a patient's blood pressure decrease when given a higher dosage of medication?"**  
> **"Is there an association between a student's economic background and their academic grade?"**

When we observe and analyze **two variables simultaneously** on each individual or observation, we enter the domain of **Bivariate Analysis**. The primary goal of bivariate analysis is to determine whether an **association** (relationship) exists between the two variables, understand the **nature and direction** of that association, and **quantify its strength**.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 220" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w4-ov-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.5"/>
    </marker>
  </defs>

  <!-- Root -->
  <rect x="200" y="10" width="360" height="36" rx="8" fill="#38bdf8" fill-opacity="0.1" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="380" y="32" fill="#38bdf8" font-size="12.5" font-weight="700" text-anchor="middle">Bivariate Analysis: Examining Two Variables Together</text>

  <!-- Arrows -->
  <path d="M 275 46 L 130 76" fill="none" stroke="currentColor" opacity="0.4" stroke-width="1.5" marker-end="url(#w4-ov-arr)"/>
  <path d="M 380 46 L 380 76" fill="none" stroke="currentColor" opacity="0.4" stroke-width="1.5" marker-end="url(#w4-ov-arr)"/>
  <path d="M 485 46 L 630 76" fill="none" stroke="currentColor" opacity="0.4" stroke-width="1.5" marker-end="url(#w4-ov-arr)"/>

  <!-- Branch 1: Cat vs Cat -->
  <rect x="15" y="80" width="230" height="125" rx="10" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="130" y="103" fill="#fbbf24" font-size="12.5" font-weight="700" text-anchor="middle">1. Categorical vs. Categorical</text>
  <text x="130" y="126" fill="currentColor" font-size="10.5" text-anchor="middle">• Contingency (Two-Way) Tables</text>
  <text x="130" y="145" fill="currentColor" font-size="10.5" text-anchor="middle">• Row &amp; Col Relative Frequencies</text>
  <text x="130" y="164" fill="currentColor" font-size="10.5" text-anchor="middle">• 100% Stacked Bar Charts</text>
  <text x="130" y="190" fill="#fbbf24" font-size="10.5" font-weight="600" text-anchor="middle">Independence Test</text>

  <!-- Branch 2: Num vs Num -->
  <rect x="265" y="80" width="230" height="125" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="380" y="103" fill="#38bdf8" font-size="12.5" font-weight="700" text-anchor="middle">2. Numerical vs. Numerical</text>
  <text x="380" y="126" fill="currentColor" font-size="10.5" text-anchor="middle">• Scatter Plots (DFSO Framework)</text>
  <text x="380" y="145" fill="currentColor" font-size="10.5" text-anchor="middle">• Covariance (sₓᵧ) &amp; Pearson r</text>
  <text x="380" y="164" fill="currentColor" font-size="10.5" text-anchor="middle">• OLS Best-Fit Line ŷ = mx + c</text>
  <text x="380" y="190" fill="#38bdf8" font-size="10.5" font-weight="600" text-anchor="middle">Coefficient of Determ. (R²)</text>

  <!-- Branch 3: Cat vs Num -->
  <rect x="515" y="80" width="230" height="125" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.5"/>
  <text x="630" y="103" fill="#34d399" font-size="12.5" font-weight="700" text-anchor="middle">3. Categorical vs. Numerical</text>
  <text x="630" y="126" fill="currentColor" font-size="10.5" text-anchor="middle">• Side-by-Side Box Plots</text>
  <text x="630" y="145" fill="currentColor" font-size="10.5" text-anchor="middle">• Grouped Means &amp; Spreads</text>
  <text x="630" y="164" fill="currentColor" font-size="10.5" text-anchor="middle">• Binary Encoding (0 vs 1)</text>
  <text x="630" y="190" fill="#34d399" font-size="10.5" font-weight="600" text-anchor="middle">Point-Biserial Corr. (r_pb)</text>
</svg>
</div>

---

## 2. W4_L1: Course Review & Transition to Bivariate Analysis

### 2.1 The Univariate Limitations: Why One Variable Isn't Enough
Univariate statistics summarizes the **central tendency** and **spread** of an individual attribute:
- **Categorical Data:** Summarized by frequency tables, relative frequency, mode, and median (for ordinal data).
- **Numerical Data:** Summarized by mean ($\bar{x}$), median, variance ($s^2$), standard deviation ($s$), and interquartile range ($IQR$).

> [!NOTE]
> **The Univariate Blindspot:**  
> A univariate summary tells us *how each variable behaves on its own*, but it gives **zero information** about how the two variables co-vary or interact. Two variables could be completely independent, or one could perfectly predict the other, and their univariate summaries would look identical!

### 2.2 Defining Bivariate Data & Variable Roles (Explanatory vs. Response)
In bivariate data, each experimental unit or observation provides an ordered pair of measurements:
$$(x_1, y_1), (x_2, y_2), \dots, (x_n, y_n)$$

When analyzing relationships, we often assign distinct roles to the two variables:

| Role | Alternative Names | Typical Axis | Definition & Purpose |
| :--- | :--- | :---: | :--- |
| **Explanatory Variable** | Independent Variable, Predictor, Input, Feature | **Horizontal ($x$-axis)** | The variable that is hypothesized to explain, influence, or predict changes in the other variable. |
| **Response Variable** | Dependent Variable, Outcome, Target, Output | **Vertical ($y$-axis)** | The variable whose outcome we wish to explain, predict, or measure in response to changes in the explanatory variable. |

*Examples:*
1. **Study Hours ($X$) $\to$ Exam Score ($Y$):** We hypothesize that spending more hours studying ($X$) explains higher exam scores ($Y$).
2. **Advertising Budget ($X$) $\to$ Product Sales ($Y$):** Spending more money on ads ($X$) influences sales volume ($Y$).
3. **Height vs. Weight:** Either can be viewed as explanatory depending on context, but conventionally height is plotted on the $x$-axis to predict weight on the $y$-axis.

> [!IMPORTANT]
> When neither variable naturally acts as a predictor or cause (for example, comparing a student's score in Physics to their score in Mathematics), the choice of which variable is $X$ and which is $Y$ is arbitrary.

### 2.3 The Three Bivariate Settings
Depending on the measurement scales of the two variables (recalling Stevens' NOIR taxonomy from [[Week 1 - Statistics]]), bivariate analysis splits into three distinct analytical branches:

| Variable 1 \ Variable 2 | Categorical | Numerical |
| :--- | :---: | :---: |
| **Categorical** | **Case 1:** Contingency Tables & 100% Stacked Bars | **Case 3:** Side-by-Side Box Plots & Point-Biserial ($r_{pb}$) |
| **Numerical** | **Case 3:** Side-by-Side Box Plots & Point-Biserial ($r_{pb}$) | **Case 2:** Scatter Plots, Covariance, Pearson $r$, OLS Line |

1. **Case 1: Both variables are Categorical** $\to$ Analyzed using **Contingency Tables**, **Row/Column Relative Frequencies**, and **100% Stacked Bar Charts** (Lectures W4_L2 & W4_L3).
2. **Case 2: Both variables are Numerical** $\to$ Analyzed using **Scatter Plots**, **Covariance**, **Pearson's Correlation Coefficient ($r$)**, and **Linear Trendlines** (Lectures W4_L4 through W4_L8).
3. **Case 3: One Categorical and One Numerical variable** $\to$ Analyzed using **Side-by-Side Box Plots**, **Grouped Means/Variances**, and **Point-Biserial Correlation ($r_{pb}$)** (Lecture W4_L9).

---

## 3. W4_L2: Association Between Two Categorical Variables — Introduction

### 3.1 The Concept of Association
Two categorical variables are said to be **associated** (or dependent) if knowing the category of one variable provides useful information about the likely category of the other variable.

- **Independent (No Association):** The proportion of individuals falling into categories of Variable $Y$ is identical regardless of which category of Variable $X$ they belong to.
- **Associated (Dependent):** The distribution of Variable $Y$ changes markedly across different categories of Variable $X$.

### 3.2 Contingency Tables (Two-Way Tables / Cross-Tabulations)
The primary mathematical tool to organize bivariate categorical data is the **Contingency Table** (also known as a **Two-Way Table** or **Cross-Tabulation**).

Suppose Variable $X$ has $r$ categories (forming $r$ rows) and Variable $Y$ has $c$ categories (forming $c$ columns). The resulting table is called an **$r \times c$ contingency table**:

| Variable $X$ \ Variable $Y$ | Category $C_1$ | Category $C_2$ | $\dots$ | Category $C_c$ | **Row Total (Marginal)** |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Category $R_1$** | $f_{11}$ | $f_{12}$ | $\dots$ | $f_{1c}$ | $R_1$ |
| **Category $R_2$** | $f_{21}$ | $f_{22}$ | $\dots$ | $f_{2c}$ | $R_2$ |
| $\vdots$ | $\vdots$ | $\vdots$ | $\ddots$ | $\vdots$ | $\vdots$ |
| **Category $R_r$** | $f_{r1}$ | $f_{r2}$ | $\dots$ | $f_{rc}$ | $R_r$ |
| **Column Total (Marginal)** | $C_1$ | $C_2$ | $\dots$ | $C_c$ | **Grand Total ($n$)** |

### 3.3 Marginal vs. Joint Frequencies
Inside a contingency table, we distinguish between two types of counts:

1. **Joint Frequencies ($f_{ij}$):**
   - The values inside the internal cells of the table.
   - Represents the count of individuals who *simultaneously* satisfy row category $R_i$ **AND** column category $C_j$.
   - Example: The count of students who are in the "Staff" category *and* selected "High Interest".

2. **Marginal Frequencies ($R_i$ and $C_j$):**
   - The values located in the rightmost margin (Row Totals $R_i$) and the bottom margin (Column Totals $C_j$).
   - They represent univariate frequency distributions of one variable ignoring the other.
   - Row Marginals: $R_i = \sum_{j=1}^c f_{ij}$
   - Column Marginals: $C_j = \sum_{i=1}^r f_{ij}$

3. **Grand Total ($n$):**
   - The total number of observations in the dataset.
   - Equal to the sum of all row marginals, the sum of all column marginals, and the sum of all joint frequencies:
     $$n = \sum_{i=1}^r R_i = \sum_{j=1}^c C_j = \sum_{i=1}^r \sum_{j=1}^c f_{ij}$$

### 3.4 The Golden Rule: Association $\neq$ Causation
One of the most essential principles in all of data science and statistics is:
$$\textbf{Association does NOT imply Causation!}$$

Just because two variables are statistically associated does **not** mean changes in Variable $X$ cause changes in Variable $Y$.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 205" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w4-cau-grn" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#34d399"/>
    </marker>
    <marker id="w4-cau-amb" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#fbbf24"/>
    </marker>
  </defs>

  <!-- Left Panel: Direct Causation -->
  <rect x="15" y="15" width="280" height="175" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.5"/>
  <text x="155" y="38" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">Direct Causation</text>
  <text x="155" y="54" fill="#94a3b8" font-size="10" text-anchor="middle">(Rarely proven by observation alone)</text>

  <rect x="35" y="90" width="85" height="44" rx="6" fill="#34d399" fill-opacity="0.14" stroke="#34d399"/>
  <text x="77" y="116" fill="currentColor" font-size="11.5" font-weight="700" text-anchor="middle">Variable X</text>

  <line x1="125" y1="112" x2="185" y2="112" stroke="#34d399" stroke-width="2" marker-end="url(#w4-cau-grn)"/>
  <text x="155" y="102" fill="#34d399" font-size="10.5" font-weight="700" text-anchor="middle">Causes</text>

  <rect x="190" y="90" width="85" height="44" rx="6" fill="#34d399" fill-opacity="0.14" stroke="#34d399"/>
  <text x="232" y="116" fill="currentColor" font-size="11.5" font-weight="700" text-anchor="middle">Variable Y</text>

  <!-- Right Panel: Confounding / Lurking Variable -->
  <rect x="320" y="15" width="405" height="175" rx="10" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="522" y="38" fill="#f43f5e" font-size="12" font-weight="700" text-anchor="middle">Confounding / Lurking Variable (Spurious Link)</text>

  <!-- Z box at top -->
  <rect x="415" y="54" width="215" height="36" rx="6" fill="#fbbf24" fill-opacity="0.15" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="522" y="76" fill="#fbbf24" font-size="11.5" font-weight="700" text-anchor="middle">Lurking Z: Summer Heat</text>

  <!-- Arrows from Z to X and Y -->
  <line x1="470" y1="90" x2="415" y2="128" stroke="#fbbf24" stroke-width="1.8" marker-end="url(#w4-cau-amb)"/>
  <line x1="575" y1="90" x2="630" y2="128" stroke="#fbbf24" stroke-width="1.8" marker-end="url(#w4-cau-amb)"/>
  <text x="425" y="110" fill="#fbbf24" font-size="10" font-weight="600" text-anchor="end">Drives</text>
  <text x="620" y="110" fill="#fbbf24" font-size="10" font-weight="600" text-anchor="start">Drives</text>

  <!-- X and Y boxes -->
  <rect x="340" y="132" width="125" height="42" rx="6" fill="#38bdf8" fill-opacity="0.12" stroke="#38bdf8"/>
  <text x="402" y="150" fill="currentColor" font-size="11" font-weight="700" text-anchor="middle">Ice Cream Sales (X)</text>
  <text x="402" y="165" fill="#94a3b8" font-size="9.5" text-anchor="middle">Increases in summer</text>

  <rect x="580" y="132" width="125" height="42" rx="6" fill="#38bdf8" fill-opacity="0.12" stroke="#38bdf8"/>
  <text x="642" y="150" fill="currentColor" font-size="11" font-weight="700" text-anchor="middle">Pool Drownings (Y)</text>
  <text x="642" y="165" fill="#94a3b8" font-size="9.5" text-anchor="middle">Increases in summer</text>

  <!-- Dashed Spurious Line -->
  <line x1="468" y1="153" x2="577" y2="153" stroke="#f43f5e" stroke-width="1.8" stroke-dasharray="4,3"/>
  <text x="522" y="146" fill="#f43f5e" font-size="9.5" font-weight="700" text-anchor="middle">Spurious Assoc.</text>
</svg>
</div>

#### Why Association Can Occur Without Causation:
1. **Lurking / Confounding Variables:** A third unmeasured variable affects both variables simultaneously.  
   *Classic Example:* There is a strong positive association between monthly ice cream sales and swimming pool drowning deaths. Does buying ice cream cause drowning? No! A confounding variable — **summer temperature** — causes people to buy more ice cream and also causes more people to swim in pools.
2. **Reverse Causality:** We assume $X \to Y$, but in reality $Y \to X$.
3. **Coincidence / Spurious Correlation:** In large datasets, two completely unrelated variables can appear strongly associated purely by random chance.

---

## 4. W4_L3: Association Between Two Categorical Variables — Relative Frequencies & Visualizations

Raw cell counts ($f_{ij}$) in a contingency table can be misleading because the sample sizes of different groups are often drastically unequal. To make meaningful comparisons, we convert counts into **Relative Frequencies (Percentages)**.

### 4.1 Overall, Row, and Column Relative Frequencies

There are three distinct ways to compute relative frequencies from a contingency table:

1. **Overall Relative Frequency:**
   $$\text{Overall } rf_{ij} = \frac{f_{ij}}{n}$$
   - What proportion of the *entire population/sample* falls into cell $(i, j)$?
   - The sum of all overall relative frequencies across the whole table equals $1.0$ (or $100\%$).

2. **Row Relative Frequency (Conditional on Row Category $R_i$):**
   $$\text{Row } rf_{ij} = \frac{f_{ij}}{R_i}$$
   - Of all the individuals belonging to row category $R_i$, what fraction falls into column category $C_j$?
   - **Crucial Rule:** Each row sums to $1.0$ (or $100\%$).
   - Used when Variable $X$ (the rows) is considered the **explanatory variable**.

3. **Column Relative Frequency (Conditional on Column Category $C_j$):**
   $$\text{Column } rf_{ij} = \frac{f_{ij}}{C_j}$$
   - Of all the individuals belonging to column category $C_j$, what fraction falls into row category $R_i$?
   - **Crucial Rule:** Each column sums to $1.0$ (or $100\%$).
   - Used when Variable $Y$ (the columns) is considered the **explanatory variable**.

### 4.2 The Formal Criterion for Statistical Independence

How do we decide definitively whether two categorical variables are associated?
We compare **conditional distributions** (row relative frequencies or column relative frequencies):

> [!IMPORTANT]
> **The Test for Association:**
> - **NO Association (Independence):** If the row relative frequencies are **identical (or very similar)** across all rows, then knowing which row category an individual belongs to tells you nothing new about their column category. The variables are independent!
> - **ASSOCIATION Exists (Dependence):** If the row relative frequencies **differ significantly** from one row to another, the probability of falling into a column category depends upon which row category the individual belongs to. The variables are associated!

Equivalently, under statistical independence, each joint relative frequency equals the product of its marginals:
$$\text{Under Independence: } \frac{f_{ij}}{n} \approx \left(\frac{R_i}{n}\right) \times \left(\frac{C_j}{n}\right) \implies f_{ij} \approx \frac{R_i \times C_j}{n}$$

### 4.3 Graphical Displays: Clustered vs. Stacked vs. 100% Stacked Bar Charts

To visually display bivariate categorical data, standard univariate bar charts are extended into three formats:

| Chart Type | Visual Structure | Primary Strength | Limitation |
| :--- | :--- | :--- | :--- |
| **Clustered Bar Chart** (Side-by-Side) | Groups of bars placed next to each other for each category of $X$. | Excellent for comparing raw counts within and between groups. | Difficult to compare relative percentages when group totals differ widely. |
| **Stacked Bar Chart** (Segmented by Count) | Single bar for each category of $X$, subdivided into colored segments proportional to raw count. | Shows both the total size of each row group and its internal component breakdown. | Hard to compare segment proportions because bar tops start at different heights. |
| **100% Stacked Bar Chart** (Segmented by Percentage) | Every bar is stretched to exactly $100\%$ height; segments represent **Row Relative Frequencies**. | **The Gold Standard for Detecting Association!** Flat dividers mean no association; jumping dividers reveal association instantly. | Completely hides the absolute sample sizes of the groups. |

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 220" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Left: Independent (Flat Dividers) -->
  <rect x="15" y="15" width="335" height="190" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.5"/>
  <text x="182" y="38" fill="#34d399" font-size="12.5" font-weight="700" text-anchor="middle">NO ASSOCIATION (Independent)</text>
  <text x="182" y="54" fill="#94a3b8" font-size="10" text-anchor="middle">Flat horizontal dividers (same proportions)</text>

  <!-- Bar A (60% / 40%) -->
  <rect x="95" y="68" width="55" height="44" fill="#38bdf8" fill-opacity="0.6" stroke="#38bdf8"/>
  <rect x="95" y="112" width="55" height="66" fill="#34d399" fill-opacity="0.6" stroke="#34d399"/>
  <text x="122" y="148" fill="#0f172a" font-size="10.5" font-weight="700" text-anchor="middle">60%</text>
  <text x="122" y="94" fill="#0f172a" font-size="10.5" font-weight="700" text-anchor="middle">40%</text>
  <text x="122" y="194" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Group A</text>

  <!-- Bar B (60% / 40%) -->
  <rect x="215" y="68" width="55" height="44" fill="#38bdf8" fill-opacity="0.6" stroke="#38bdf8"/>
  <rect x="215" y="112" width="55" height="66" fill="#34d399" fill-opacity="0.6" stroke="#34d399"/>
  <text x="242" y="148" fill="#0f172a" font-size="10.5" font-weight="700" text-anchor="middle">60%</text>
  <text x="242" y="94" fill="#0f172a" font-size="10.5" font-weight="700" text-anchor="middle">40%</text>
  <text x="242" y="194" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Group B</text>

  <!-- Flat Connector Line -->
  <line x1="150" y1="112" x2="215" y2="112" stroke="#fbbf24" stroke-width="2" stroke-dasharray="4,3"/>

  <!-- Right: Associated (Slanted Dividers) -->
  <rect x="370" y="15" width="335" height="190" rx="10" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="537" y="38" fill="#f43f5e" font-size="12.5" font-weight="700" text-anchor="middle">ASSOCIATION EXISTS (Dependent)</text>
  <text x="537" y="54" fill="#94a3b8" font-size="10" text-anchor="middle">Slanted / changing dividers (different rates)</text>

  <!-- Bar A (30% / 70%) -->
  <rect x="450" y="68" width="55" height="77" fill="#38bdf8" fill-opacity="0.6" stroke="#38bdf8"/>
  <rect x="450" y="145" width="55" height="33" fill="#f43f5e" fill-opacity="0.6" stroke="#f43f5e"/>
  <text x="477" y="166" fill="#0f172a" font-size="10.5" font-weight="700" text-anchor="middle">30%</text>
  <text x="477" y="110" fill="#0f172a" font-size="10.5" font-weight="700" text-anchor="middle">70%</text>
  <text x="477" y="194" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Group A</text>

  <!-- Bar B (75% / 25%) -->
  <rect x="570" y="68" width="55" height="28" fill="#38bdf8" fill-opacity="0.6" stroke="#38bdf8"/>
  <rect x="570" y="96" width="55" height="82" fill="#f43f5e" fill-opacity="0.6" stroke="#f43f5e"/>
  <text x="597" y="142" fill="#0f172a" font-size="10.5" font-weight="700" text-anchor="middle">75%</text>
  <text x="597" y="86" fill="#0f172a" font-size="10.5" font-weight="700" text-anchor="middle">25%</text>
  <text x="597" y="194" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Group B</text>

  <!-- Slanted Connector Line -->
  <line x1="505" y1="145" x2="570" y2="96" stroke="#fbbf24" stroke-width="2" stroke-dasharray="4,3"/>
</svg>
</div>

### 4.4 Complete Worked Example: Student Economic Background vs. Performance
Let us examine an authentic IITM dataset evaluating $n = 651$ students classified by **Economic Condition** (Good vs. Poor) and **Academic Performance / Intelligence** (Dull, Average, Bright).

#### Step 1: Raw Contingency Table (Counts $f_{ij}$)

| Economic Condition \ Performance | Dull | Average | Bright | **Row Total ($R_i$)** |
| :--- | :---: | :---: | :---: | :---: |
| **Good** | 48 | 196 | 96 | **340** |
| **Poor** | 62 | 185 | 64 | **311** |
| **Column Total ($C_j$)** | **110** | **381** | **160** | **Grand Total $n = 651$** |

#### Step 2: Compute Overall Relative Frequencies ($f_{ij} / n$)
- Proportion of total students who are Good economic condition AND Bright: $\frac{96}{651} \approx 0.1475$ ($14.75\%$).
- Proportion of total students who are Poor economic condition AND Dull: $\frac{62}{651} \approx 0.0952$ ($9.52\%$).

#### Step 3: Compute Row Relative Frequencies (Conditional on Economic Condition)
Dividing each cell by its row total:

$$\text{For Good Students } (R_1 = 340):$$
- Dull: $\frac{48}{340} = 14.12\%$
- Average: $\frac{196}{340} = 57.65\%$
- Bright: $\frac{96}{340} = 28.24\%$
- *Row Sum:* $14.12\% + 57.65\% + 28.24\% = 100.00\%$

$$\text{For Poor Students } (R_2 = 311):$$
- Dull: $\frac{62}{311} = 19.94\%$
- Average: $\frac{185}{311} = 59.49\%$
- Bright: $\frac{64}{311} = 20.58\%$
- *Row Sum:* $19.94\% + 59.49\% + 20.58\% = 100.00\%$

#### Step 4: Compare Conditional Distributions to Test for Association
Let us put the row percentages side by side:

| Category | Good Economic Condition | Poor Economic Condition | Marginal Baseline ($\frac{C_j}{n}$) |
| :--- | :---: | :---: | :---: |
| **Dull** | $\mathbf{14.12\%}$ | $\mathbf{19.94\%}$ | $16.90\%$ |
| **Average** | $57.65\%$ | $59.49\%$ | $58.53\%$ |
| **Bright** | $\mathbf{28.24\%}$ | $\mathbf{20.58\%}$ | $24.58\%$ |

> [!NOTE]
> **Statistical Conclusion:**  
> Notice that among students with "Good" economic conditions, **$28.24\%$** are classified as Bright, whereas among students with "Poor" economic conditions, only **$20.58\%$** are classified as Bright. Conversely, Dull students make up **$19.94\%$** of the Poor group, compared to only **$14.12\%$** of the Good group.  
> Because the conditional percentage distributions differ between the two economic groups, **an association exists between Economic Condition and Academic Performance**.

---

## 5. W4_L4: Association Between Two Numerical Variables — Scatter Plots

When both variables are quantitative (numerical: interval or ratio scale), tabular summaries become cumbersome because numerical variables typically take many unique values. Instead, we use the **Scatter Plot**.

### 5.1 The Cartesian Coordinate Representation of Pairs $(x_i, y_i)$
In a scatter plot, the two-dimensional Cartesian plane is used:
- Every individual observation is plotted as an isolated point with coordinates $(x_i, y_i)$.
- The horizontal coordinate represents the value of Variable $X$ for that unit.
- The vertical coordinate represents the value of Variable $Y$ for that unit.
- A dataset of $n$ observations produces a cloud of $n$ points on the screen.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 540 240" width="540" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="st-ax-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.5"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="520" height="220" rx="8" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="270" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Cartesian Coordinate Representation of Bivariate Data</text>

  <!-- Axes -->
  <line x1="60" y1="180" x2="480" y2="180" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#st-ax-arr)"/>
  <line x1="80" y1="195" x2="80" y2="55" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#st-ax-arr)"/>
  <text x="485" y="184" fill="currentColor" opacity="0.7" font-size="11" text-anchor="end">X (Explanatory)</text>
  <text x="80" y="48" fill="currentColor" opacity="0.7" font-size="11" text-anchor="middle">Y (Response)</text>

  <!-- Cloud of points -->
  <circle cx="120" cy="165" r="4" fill="#38bdf8" opacity="0.8"/>
  <circle cx="160" cy="150" r="4" fill="#38bdf8" opacity="0.8"/>
  <circle cx="190" cy="155" r="4" fill="#38bdf8" opacity="0.8"/>
  <circle cx="220" cy="135" r="4" fill="#38bdf8" opacity="0.8"/>
  <circle cx="250" cy="140" r="4" fill="#38bdf8" opacity="0.8"/>
  <circle cx="280" cy="115" r="4" fill="#38bdf8" opacity="0.8"/>
  <circle cx="310" cy="120" r="4" fill="#38bdf8" opacity="0.8"/>

  <!-- Highlighted Observation (x_i, y_i) -->
  <circle cx="350" cy="95" r="6" fill="#f43f5e"/>
  <line x1="350" y1="95" x2="350" y2="180" stroke="#f43f5e" stroke-width="1.2" stroke-dasharray="3,3"/>
  <line x1="80" y1="95" x2="350" y2="95" stroke="#f43f5e" stroke-width="1.2" stroke-dasharray="3,3"/>
  <text x="362" y="92" fill="#f43f5e" font-size="12" font-weight="700">Observation (xᵢ, yᵢ)</text>
  <text x="350" y="196" fill="#f43f5e" font-size="11" text-anchor="middle">xᵢ</text>
  <text x="70" y="98" fill="#f43f5e" font-size="11" text-anchor="end">yᵢ</text>
</svg>
</div>

### 5.2 Correct Construction of a Scatter Plot
When constructing a scatter plot, adherence to fundamental graphical integrity rules is essential:
1. **Continuous Numerical Axes:** Both axes must be calibrated as continuous measurement scales with uniform tick intervals (e.g., $0, 10, 20, 30$). Categorical discrete spacing must never be used.
2. **Proper Axis Assignment:** 
   - Explanatory / Independent variable ($X$) on the horizontal axis.
   - Response / Dependent variable ($Y$) on the vertical axis.
3. **Axis Scaling & Ranges:** The axes do not necessarily need to begin at zero if the observations are clustered in a higher range (e.g., human body temperatures between $35^\circ C$ and $42^\circ C$). However, axis breaks must be clearly marked to avoid deceptive scaling.
4. **Data Aspect Ratio:** The aspect ratio of the plot should be balanced (roughly 1:1 or 4:3) so that linear slopes are not artificially steepened or flattened.

### 5.3 Visualizing Multi-Dimensional Data on a 2D Scatter Plot
A 2D scatter plot can easily display 3 or 4 variables simultaneously by encoding additional variables into graphical aesthetics:
- **Color Coding (Hue):** Represents a 3rd categorical variable (e.g., coloring points blue for Male, orange for Female).
- **Point Shape / Glyph:** Represents another categorical attribute (e.g., circles for Public schools, triangles for Private schools).
- **Point Size (Bubble Chart):** Represents a 3rd continuous numerical variable (e.g., larger bubbles for larger company market capitalization).

---

## 6. W4_L5: Describing Association in Scatter Plots

### 6.1 The 4-Feature Analytical Framework
Whenever you are asked to interpret, describe, or analyze a scatter plot (in exams or data reports), you must explicitly address **all four of the following features**:

| Feature | Key Diagnostic Question | Possible Classifications |
| :--- | :--- | :--- |
| **1. Direction** | Do $X$ and $Y$ rise together or oppose? | Positive ($+$), Negative ($-$), or Zero / None |
| **2. Form** | What geometric shape do points follow? | Linear, Curvilinear (Quadratic/Exponential), or Clusters |
| **3. Strength** | How tightly do points hug the pattern? | Strong, Moderate, or Weak |
| **4. Outliers** | Are there points breaking the trend? | Bivariate Outliers, High-Leverage Points, Influential Points |

### 6.2 Direction: Positive, Negative, and Zero Association

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 240" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="st-dir-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <!-- Panel 1: Positive -->
  <rect x="10" y="10" width="225" height="220" rx="8" fill="#34d399" fill-opacity="0.05" stroke="#34d399" stroke-width="1.5"/>
  <text x="122" y="32" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">POSITIVE (+)</text>
  <text x="122" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">As X ↑, Y ↑ (Uphill)</text>
  <line x1="25" y1="170" x2="215" y2="170" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-dir-arr)"/>
  <line x1="45" y1="190" x2="45" y2="65" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-dir-arr)"/>
  <circle cx="65" cy="155" r="3.5" fill="#34d399"/>
  <circle cx="85" cy="140" r="3.5" fill="#34d399"/>
  <circle cx="105" cy="145" r="3.5" fill="#34d399"/>
  <circle cx="125" cy="120" r="3.5" fill="#34d399"/>
  <circle cx="145" cy="105" r="3.5" fill="#34d399"/>
  <circle cx="165" cy="95" r="3.5" fill="#34d399"/>
  <circle cx="185" cy="80" r="3.5" fill="#34d399"/>
  <line x1="60" y1="160" x2="195" y2="75" stroke="#34d399" stroke-width="1.5" stroke-dasharray="3,3" opacity="0.6"/>
  <text x="122" y="212" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Slope m &gt; 0 • r &gt; 0</text>

  <!-- Panel 2: Negative -->
  <rect x="257" y="10" width="225" height="220" rx="8" fill="#f43f5e" fill-opacity="0.05" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="369" y="32" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">NEGATIVE (−)</text>
  <text x="369" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">As X ↑, Y ↓ (Downhill)</text>
  <line x1="272" y1="170" x2="462" y2="170" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-dir-arr)"/>
  <line x1="292" y1="190" x2="292" y2="65" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-dir-arr)"/>
  <circle cx="312" cy="80" r="3.5" fill="#f43f5e"/>
  <circle cx="332" cy="95" r="3.5" fill="#f43f5e"/>
  <circle cx="352" cy="115" r="3.5" fill="#f43f5e"/>
  <circle cx="372" cy="110" r="3.5" fill="#f43f5e"/>
  <circle cx="392" cy="135" r="3.5" fill="#f43f5e"/>
  <circle cx="412" cy="140" r="3.5" fill="#f43f5e"/>
  <circle cx="432" cy="160" r="3.5" fill="#f43f5e"/>
  <line x1="305" y1="75" x2="440" y2="165" stroke="#f43f5e" stroke-width="1.5" stroke-dasharray="3,3" opacity="0.6"/>
  <text x="369" y="212" fill="#f43f5e" font-size="11" font-weight="600" text-anchor="middle">Slope m &lt; 0 • r &lt; 0</text>

  <!-- Panel 3: Zero -->
  <rect x="505" y="10" width="225" height="220" rx="8" fill="#94a3b8" fill-opacity="0.05" stroke="#94a3b8" stroke-width="1.5"/>
  <text x="617" y="32" fill="#94a3b8" font-size="13" font-weight="700" text-anchor="middle">ZERO (0)</text>
  <text x="617" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">X &amp; Y Unrelated (Cloud)</text>
  <line x1="520" y1="170" x2="710" y2="170" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-dir-arr)"/>
  <line x1="540" y1="190" x2="540" y2="65" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-dir-arr)"/>
  <circle cx="575" cy="120" r="3.5" fill="#94a3b8"/>
  <circle cx="615" cy="85" r="3.5" fill="#94a3b8"/>
  <circle cx="655" cy="115" r="3.5" fill="#94a3b8"/>
  <circle cx="590" cy="155" r="3.5" fill="#94a3b8"/>
  <circle cx="635" cy="150" r="3.5" fill="#94a3b8"/>
  <circle cx="615" cy="120" r="3.5" fill="#94a3b8"/>
  <circle cx="660" cy="140" r="3.5" fill="#94a3b8"/>
  <text x="617" y="212" fill="#94a3b8" font-size="11" font-weight="600" text-anchor="middle">r ≈ 0 • No Linear Trend</text>
</svg>
</div>

1. **Positive Association ($+$):**
   - As $X$ increases, $Y$ tends to increase.
   - High values of $X$ accompany high values of $Y$; low values of $X$ accompany low values of $Y$.
   - The cloud of points slopes upward from bottom-left to top-right.
   - *Example:* Height and weight; Years of education and annual income.

2. **Negative Association ($-$):**
   - As $X$ increases, $Y$ tends to decrease.
   - High values of $X$ accompany low values of $Y$; low values of $X$ accompany high values of $Y$.
   - The cloud of points slopes downward from top-left to bottom-right.
   - *Example:* Age of a used car and its resale price; Daily outdoor temperature and heating bill.

3. **Zero / No Association ($0$):**
   - Knowing whether $X$ is high or low provides zero information about $Y$.
   - The cloud of points forms an amorphous circular or horizontal band.
   - *Example:* Shoe size and IQ score.

### 6.3 Form: Linear vs. Curvilinear vs. Clusters
- **Linear:** The points cluster around a straight line. (This is the only pattern measured by Pearson's correlation).
- **Curvilinear (Non-linear):** The points cluster around a curved mathematical function (e.g., a parabola $Y = aX^2 + bX + c$, an exponential growth curve, or a logarithmic decay curve).  
  *Example:* Athletic performance vs. anxiety level (Yerkes-Dodson law: inverted U-shape).
- **Clustered:** Data forms distinct separated clusters, suggesting the sample is drawn from distinct sub-populations (e.g., plotting weight vs. wing length for three different bird species).

### 6.4 Strength: Tight Clusters vs. Diffuse Clouds
The strength of association reflects how closely the data points follow the underlying mathematical form:
- **Strong Association:** Points lie extremely close to an imaginary trend line. There is very little scatter or residual error.
- **Moderate Association:** There is a clear overall trend, but points exhibit noticeable spread around the line.
- **Weak Association:** A general tendency can barely be discerned through a large, wide cloud of scatter.

### 6.5 Outliers, Leverage Points, and Influential Observations
Scatter plots allow instantaneous visual detection of unusual observations:
- **Bivariate Outlier:** A point that falls far away from the overall trend pattern of the data, even if its individual $x$ and $y$ values are not unusual on their own.
- **High-Leverage Point:** A point whose $x$-value is extreme (far from $\bar{x}$). High-leverage points act like a weight on a seesaw; they have the physical power to pivot and drag the entire regression line toward themselves.
- **Influential Point:** An outlier or high-leverage point whose removal markedly changes the calculated slope, intercept, or correlation coefficient.

---

## 7. W4_L6: Association Between Two Numerical Variables — Covariance

Visual inspection through scatter plots is subjective. Two people might look at the same scatter plot and disagree on whether the association is "moderate" or "strong". To eliminate subjectivity, we need **numerical measures**. The foundational numerical measure of bivariate linear association is **Covariance**.

### 7.1 Intuition: Quadrants Centered at the Mean Point $(\bar{x}, \bar{y})$
To understand covariance physically, imagine shifting the origin $(0, 0)$ of the scatter plot to the **centroid** (the point of averages) $(\bar{x}, \bar{y})$. Draw a vertical line at $x = \bar{x}$ and a horizontal line at $y = \bar{y}$. This partitions the scatter plot into **four quadrants**:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 680 300" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="cov-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- Quadrant Backgrounds with clean gap for axes -->
  <!-- Quad II (Top-Left): Negative -->
  <rect x="35" y="25" width="285" height="112" rx="8" fill="#f43f5e" fill-opacity="0.07" stroke="#f43f5e" stroke-width="1"/>
  <text x="177" y="52" fill="#f43f5e" font-size="12" font-weight="700" text-anchor="middle">Quadrant II: Negative Product (−)</text>
  <text x="177" y="74" fill="currentColor" font-size="11" text-anchor="middle">(xᵢ − x̄) &lt; 0  •  (yᵢ − ȳ) &gt; 0</text>
  <text x="177" y="96" fill="#94a3b8" font-size="10" text-anchor="middle">Upper-Left: Below Avg X, Above Avg Y</text>

  <!-- Quad I (Top-Right): Positive -->
  <rect x="360" y="25" width="285" height="112" rx="8" fill="#34d399" fill-opacity="0.07" stroke="#34d399" stroke-width="1"/>
  <text x="502" y="52" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">Quadrant I: Positive Product (+)</text>
  <text x="502" y="74" fill="currentColor" font-size="11" text-anchor="middle">(xᵢ − x̄) &gt; 0  •  (yᵢ − ȳ) &gt; 0</text>
  <text x="502" y="96" fill="#94a3b8" font-size="10" text-anchor="middle">Upper-Right: Above Avg X, Above Avg Y</text>

  <!-- Quad III (Bottom-Left): Positive -->
  <rect x="35" y="168" width="285" height="112" rx="8" fill="#34d399" fill-opacity="0.07" stroke="#34d399" stroke-width="1"/>
  <text x="177" y="195" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">Quadrant III: Positive Product (+)</text>
  <text x="177" y="217" fill="currentColor" font-size="11" text-anchor="middle">(xᵢ − x̄) &lt; 0  •  (yᵢ − ȳ) &lt; 0</text>
  <text x="177" y="239" fill="#94a3b8" font-size="10" text-anchor="middle">Bottom-Left: Below Avg X, Below Avg Y</text>

  <!-- Quad IV (Bottom-Right): Negative -->
  <rect x="360" y="168" width="285" height="112" rx="8" fill="#f43f5e" fill-opacity="0.07" stroke="#f43f5e" stroke-width="1"/>
  <text x="502" y="195" fill="#f43f5e" font-size="12" font-weight="700" text-anchor="middle">Quadrant IV: Negative Product (−)</text>
  <text x="502" y="217" fill="currentColor" font-size="11" text-anchor="middle">(xᵢ − x̄) &gt; 0  •  (yᵢ − ȳ) &lt; 0</text>
  <text x="502" y="239" fill="#94a3b8" font-size="10" text-anchor="middle">Bottom-Right: Above Avg X, Below Avg Y</text>

  <!-- Mean Center Lines in clean axis corridor -->
  <line x1="20" y1="152" x2="660" y2="152" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#cov-arr)"/>
  <line x1="340" y1="290" x2="340" y2="20" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#cov-arr)"/>
  <circle cx="340" cy="152" r="5" fill="#38bdf8"/>
  <rect x="215" y="142" width="115" height="20" rx="4" fill="var(--background-primary, #1e293b)" fill-opacity="0.85"/>
  <text x="325" y="156" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="end">Centroid (x̄, ȳ)</text>
  <text x="668" y="156" fill="#38bdf8" font-size="11" font-weight="700">X</text>
  <text x="340" y="14" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">Y</text>
</svg>
</div>

For every observation $(x_i, y_i)$, we calculate two deviations from their respective means:
$$(x_i - \bar{x}) \quad \text{and} \quad (y_i - \bar{y})$$
Then, we multiply these two deviations together to form the **product of deviations**:
$$\text{Cross-Product} = (x_i - \bar{x})(y_i - \bar{y})$$

Let us analyze the algebraic sign of this product in each quadrant:
- **Quadrant I (Top-Right):** $x_i > \bar{x}$ ($+$) and $y_i > \bar{y}$ ($+$) $\implies (+)(+) = \mathbf{+}$ (**Positive**).
- **Quadrant II (Top-Left):** $x_i < \bar{x}$ ($-$) and $y_i > \bar{y}$ ($+$) $\implies (-)(+) = \mathbf{-}$ (**Negative**).
- **Quadrant III (Bottom-Left):** $x_i < \bar{x}$ ($-$) and $y_i < \bar{y}$ ($-$) $\implies (-)(-) = \mathbf{+}$ (**Positive**).
- **Quadrant IV (Bottom-Right):** $x_i > \bar{x}$ ($+$) and $y_i < \bar{y}$ ($-$) $\implies (+)(-) = \mathbf{-}$ (**Negative**).

> [!TIP]
> **The Physical Meaning of the Sum of Products:**
> - If $X$ and $Y$ have a **positive linear association**, most points fall in **Quadrants I and III**. The positive products dominate, making the sum $\sum (x_i - \bar{x})(y_i - \bar{y}) > 0$.
> - If $X$ and $Y$ have a **negative linear association**, most points fall in **Quadrants II and IV**. The negative products dominate, making the sum $\sum (x_i - \bar{x})(y_i - \bar{y}) < 0$.
> - If there is **no linear trend**, points are scattered randomly across all four quadrants. The positive and negative products cancel each other out, making the sum approximately zero!

### 7.2 Mathematical Definitions: Population ($\sigma_{xy}$) vs. Sample ($s_{xy}$) Covariance

Covariance is simply the **average value** of this product of deviations.

#### 1. Population Covariance ($\sigma_{xy}$ or $Cov(X, Y)$):
When calculating covariance for an entire population of size $N$ with known population means $\mu_x$ and $\mu_y$:
$$\sigma_{xy} = Cov(X, Y) = \frac{1}{N} \sum_{i=1}^N (x_i - \mu_x)(y_i - \mu_y)$$

#### 2. Sample Covariance ($s_{xy}$ or $Cov(X, Y)$):
When estimating covariance from a random sample of size $n$ using sample means $\bar{x}$ and $\bar{y}$:
$$s_{xy} = Cov(X, Y) = \frac{1}{n - 1} \sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})$$

> [!IMPORTANT]
> **Why divide by $(n - 1)$? (Bessel's Correction for Covariance)**  
> Just like sample variance in [[Week 3 - Statistics]], because we use the sample means $\bar{x}$ and $\bar{y}$ (which are themselves estimated from the sample data) instead of the true population means $\mu_x$ and $\mu_y$, one degree of freedom is consumed. Dividing by $n$ would systematically underestimate the true population covariance. Dividing by $(n - 1)$ provides an **unbiased estimator** of population covariance:
> $$\mathbb{E}[s_{xy}] = \sigma_{xy}$$

### 7.3 Step-by-Step Computational Shortcut Formula
Calculating deviations $(x_i - \bar{x})$ and $(y_i - \bar{y})$ for large datasets leads to messy decimals and rounding errors. An exact algebraic shortcut formula avoids calculating deviations individually:

$$s_{xy} = \frac{\sum_{i=1}^n x_i y_i - \frac{(\sum x_i)(\sum y_i)}{n}}{n - 1} = \frac{\sum_{i=1}^n x_i y_i - n \bar{x}\bar{y}}{n - 1}$$

For population covariance:
$$\sigma_{xy} = \frac{\sum_{i=1}^N x_i y_i}{N} - \mu_x \mu_y = \mathbb{E}[XY] - \mathbb{E}[X]\mathbb{E}[Y]$$

#### Special Case: Covariance of a Variable with Itself
What happens if you take the covariance of $X$ with itself?
$$Cov(X, X) = \frac{1}{n - 1} \sum_{i=1}^n (x_i - \bar{x})(x_i - \bar{x}) = \frac{1}{n - 1} \sum_{i=1}^n (x_i - \bar{x})^2 = s_x^2 = Var(X)$$
**The covariance of any variable with itself is simply its variance!**

### 7.4 Sign Interpretation of Covariance
- $Cov(X, Y) > 0 \implies$ **Positive linear association** ($X$ and $Y$ tend to move in the same direction).
- $Cov(X, Y) < 0 \implies$ **Negative linear association** ($X$ and $Y$ tend to move in opposite directions).
- $Cov(X, Y) \approx 0 \implies$ **No linear association**.

### 7.5 The Fatal Flaw of Covariance: Scale Dependency
While covariance provides the correct **sign** ($+$ or $-$) of the relationship, it suffers from a massive, fatal flaw:

> [!WARNING]
> **Covariance is NOT Scale-Invariant!**  
> The unit of measurement of covariance is:
> $$\text{Unit of } Cov(X, Y) = (\text{Unit of } X) \times (\text{Unit of } Y)$$
> 
> *Proof of the Flaw:*  
> Suppose you measure a person's height in **meters** ($m$) and weight in **kilograms** ($kg$). You compute the covariance:
> $$Cov(\text{Height}, \text{Weight}) = 1.25 \text{ m}\cdot\text{kg}$$
> Now, your colleague decides to express height in **millimeters** ($mm$) instead of meters ($1 \text{ m} = 1000 \text{ mm}$). Every $x_i$ is multiplied by $1000$. The new covariance becomes:
> $$Cov(\text{Height in mm}, \text{Weight}) = 1250 \text{ mm}\cdot\text{kg}$$
> 
> Did the physical relationship between human height and weight suddenly become $1000$ times stronger? **No!** The underlying relationship is identical, yet the numerical value of covariance exploded from $1.25$ to $1250$ simply due to a change of units.

Because the numerical magnitude of covariance depends entirely on the chosen units of measurement, **covariance cannot tell you the strength of an association**. A covariance of $0.05$ could represent a near-perfect linear relationship, while a covariance of $50,000$ could represent a very weak relationship.

---

## 8. W4_L7: Association Between Two Numerical Variables — Pearson's Correlation Coefficient

### 8.1 Standardizing Covariance: The Birth of Pearson's $r$
To fix the scale-dependency problem of covariance, Karl Pearson introduced a brilliant mathematical solution: **standardization**.

If we divide the sample covariance by the product of the individual sample standard deviations ($s_x$ and $s_y$), the units in the numerator and denominator cancel out completely:
$$\frac{\text{Units of } Cov(X, Y)}{\text{Units of } s_x \times s_y} = \frac{(\text{Units of } X) \times (\text{Units of } Y)}{(\text{Units of } X) \times (\text{Units of } Y)} = \textbf{Dimensionless (No Units!)}$$

This standardized metric is called the **Pearson Product-Moment Correlation Coefficient** (denoted by $r$ for a sample, and $\rho$ for a population):

#### Sample Correlation Coefficient ($r$):
$$r = \frac{s_{xy}}{s_x s_y} = \frac{\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum_{i=1}^n (x_i - \bar{x})^2} \sqrt{\sum_{i=1}^n (y_i - \bar{y})^2}}$$

#### Population Correlation Coefficient ($\rho$):
$$\rho = \frac{\sigma_{xy}}{\sigma_x \sigma_y} = \frac{\mathbb{E}[(X - \mu_x)(Y - \mu_y)]}{\sqrt{\mathbb{E}[(X - \mu_x)^2]} \sqrt{\mathbb{E}[(Y - \mu_y)^2]}}$$

### 8.2 Pearson's $r$ via $z$-Scores
Recall from [[Week 3 - Statistics]] that the $z$-score represents how many standard deviations an observation lies from its mean:
$$z_{x_i} = \frac{x_i - \bar{x}}{s_x} \quad \text{and} \quad z_{y_i} = \frac{y_i - \bar{y}}{s_y}$$

Substituting these $z$-scores directly into the correlation formula yields a remarkably elegant definition:
$$r = \frac{1}{n - 1} \sum_{i=1}^n z_{x_i} z_{y_i}$$

> [!NOTE]
> **Pearson's $r$ in Plain English:**  
> The correlation coefficient $r$ is simply the **average product of the $z$-scores** of the two variables!

### 8.3 Core Mathematical Properties of Correlation ($r$)

| Property | Mathematical Statement | Real-World Meaning |
| :--- | :--- | :--- |
| **1. Strict Range Limits** | $-1 \le r \le +1$ | Correlation is universally bounded between $-1$ and $+1$. It can never be $+1.2$ or $-3.5$. |
| **2. Perfect Relationships** | $r = +1 \text{ or } r = -1$ | All points fall *exactly* on a straight line. $r = +1$ is a perfect uphill line; $r = -1$ is a perfect downhill line. |
| **3. Zero Correlation** | $r = 0$ | Complete absence of any *linear* trend. |
| **4. Dimensionless** | No units of measurement | $r$ is a pure number. You can compare $r$ of height vs. weight directly to $r$ of exam score vs. study hours. |
| **5. Symmetry** | $r(X, Y) = r(Y, X)$ | It does not matter which variable you call $X$ and which you call $Y$. |

#### Benchmarks for Interpreting Strength:
- $|r| \ge 0.8$: **Strong** linear association.
- $0.5 \le |r| < 0.8$: **Moderate** linear association.
- $0.2 \le |r| < 0.5$: **Weak** linear association.
- $|r| < 0.2$: **Very weak / negligible** linear association.

### 8.4 Invariance Under Linear Transformations (Shift and Scale)

What happens to Pearson's $r$ if we change units or rescale our data?
Let $X$ be transformed into $U = aX + b$ and $Y$ be transformed into $V = cY + d$, where $a, b, c, d$ are constants with $a \neq 0, c \neq 0$.

> [!IMPORTANT]
> **The Linear Transformation Theorem for Correlation:**
> 1. **Adding or subtracting constants ($b$ and $d$) has ZERO effect on $r$:** Shifting the dataset horizontally or vertically does not change the relative spread or deviations from the mean.
> 2. **Multiplying by positive constants ($a > 0$ and $c > 0$) has ZERO effect on $r$:**
>    $$r(aX + b, \ cY + d) = r(X, Y) \quad \text{if } a \cdot c > 0$$
> 3. **Multiplying by constants of opposite signs ($a \cdot c < 0$) reverses the sign of $r$:**
>    $$r(aX + b, \ cY + d) = -r(X, Y) \quad \text{if } a \cdot c < 0$$

*Practical Examples:*
- Converting temperature from Celsius to Fahrenheit: $F = 1.8C + 32$ ($a = 1.8 > 0$). The correlation of temperature with beach visitors remains **exactly identical**.
- Converting distance from miles to kilometers ($km = 1.609 \times \text{miles}$). Correlation remains **exactly identical**.
- Multiplying exam scores by $-1$: Here $a = -1 < 0$. The sign of correlation flips from $+0.75$ to $-0.75$.

### 8.5 Critical Traps: Non-Linearity, Outlier Sensitivity, and Lurking Variables

#### Trap 1: Pearson's $r$ ONLY measures LINEAR association!
If the true relationship between $X$ and $Y$ is perfectly non-linear (for example, a symmetric parabola $Y = X^2$ on $X \in \{-3, -2, -1, 0, 1, 2, 3\}$), then:
$$Cov(X, Y) = 0 \implies r = 0$$
Even though $Y$ is $100\%$ deterministically predicted by $X$, Pearson's $r = 0$!
> **Lesson:** Always look at the scatter plot before relying on $r$. A correlation near zero does not prove there is no relationship; it only proves there is no *straight-line* relationship.

#### Trap 2: Extreme Vulnerability to Outliers
Because $r$ uses means and standard deviations, a single extreme outlier can completely distort it:
- A strong correlation ($r = 0.90$) can be dragged down to near zero by a single outlier.
- A zero correlation ($r = 0.05$) can be artificially boosted to $0.85$ by a single extreme leverage point.

#### Trap 3: Anscombe's Quartet
In 1973, statistician Francis Anscombe constructed four distinct datasets that have:
- Identical mean of $X$ ($9.0$) and mean of $Y$ ($7.5$)
- Identical sample variance of $X$ ($11.0$) and variance of $Y$ ($4.125$)
- Identical correlation coefficient $r = 0.816$
- Identical regression line $\hat{y} = 3.0 + 0.5x$

Yet, their scatter plots reveal completely different realities:
1. Dataset 1: A clean linear relationship with normal scatter.
2. Dataset 2: A perfect smooth quadratic curve (non-linear).
3. Dataset 3: A perfect straight line with one extreme vertical outlier.
4. Dataset 4: A vertical cluster of points with one extreme leverage point driving the entire line!

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 210" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="st-ans-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <!-- Panel 1: Linear -->
  <rect x="10" y="10" width="175" height="190" rx="8" fill="#34d399" fill-opacity="0.05" stroke="#34d399" stroke-width="1.2"/>
  <text x="97" y="28" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Dataset 1: Linear</text>
  <line x1="20" y1="150" x2="170" y2="150" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-ans-arr)"/>
  <line x1="35" y1="170" x2="35" y2="45" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-ans-arr)"/>
  <circle cx="50" cy="140" r="3" fill="#34d399"/>
  <circle cx="70" cy="125" r="3" fill="#34d399"/>
  <circle cx="95" cy="105" r="3" fill="#34d399"/>
  <circle cx="120" cy="90" r="3" fill="#34d399"/>
  <circle cx="145" cy="70" r="3" fill="#34d399"/>
  <text x="97" y="185" fill="#94a3b8" font-size="10" text-anchor="middle">Valid for Linear OLS</text>

  <!-- Panel 2: Curved (exact points on M 232 140 Q 282 50, 332 140) -->
  <rect x="195" y="10" width="175" height="190" rx="8" fill="#fbbf24" fill-opacity="0.05" stroke="#fbbf24" stroke-width="1.2"/>
  <text x="282" y="28" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">Dataset 2: Curved</text>
  <line x1="205" y1="150" x2="355" y2="150" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-ans-arr)"/>
  <line x1="220" y1="170" x2="220" y2="45" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-ans-arr)"/>
  <path d="M 232 140 Q 282 50, 332 140" fill="none" stroke="#fbbf24" stroke-width="2"/>
  <circle cx="232" cy="140" r="3.2" fill="#fbbf24"/>
  <circle cx="257" cy="106" r="3.2" fill="#fbbf24"/>
  <circle cx="282" cy="95" r="3.2" fill="#fbbf24"/>
  <circle cx="307" cy="106" r="3.2" fill="#fbbf24"/>
  <circle cx="332" cy="140" r="3.2" fill="#fbbf24"/>
  <text x="282" y="185" fill="#94a3b8" font-size="10" text-anchor="middle">Requires Non-linear Model</text>

  <!-- Panel 3: Outlier -->
  <rect x="380" y="10" width="175" height="190" rx="8" fill="#f43f5e" fill-opacity="0.05" stroke="#f43f5e" stroke-width="1.2"/>
  <text x="467" y="28" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Dataset 3: Outlier</text>
  <line x1="390" y1="150" x2="540" y2="150" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-ans-arr)"/>
  <line x1="405" y1="170" x2="405" y2="45" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-ans-arr)"/>
  <circle cx="420" cy="135" r="3" fill="#38bdf8"/>
  <circle cx="440" cy="120" r="3" fill="#38bdf8"/>
  <circle cx="460" cy="105" r="3" fill="#38bdf8"/>
  <circle cx="480" cy="90" r="3" fill="#38bdf8"/>
  <circle cx="500" cy="55" r="4.5" fill="#f43f5e"/>
  <text x="500" y="45" fill="#f43f5e" font-size="9" font-weight="700" text-anchor="middle">Outlier</text>
  <text x="467" y="185" fill="#94a3b8" font-size="10" text-anchor="middle">Distorts Slope Estimate</text>

  <!-- Panel 4: Leverage -->
  <rect x="565" y="10" width="175" height="190" rx="8" fill="#a78bfa" fill-opacity="0.05" stroke="#a78bfa" stroke-width="1.2"/>
  <text x="652" y="28" fill="#a78bfa" font-size="11" font-weight="700" text-anchor="middle">Dataset 4: High Leverage</text>
  <line x1="575" y1="150" x2="725" y2="150" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-ans-arr)"/>
  <line x1="590" y1="170" x2="590" y2="45" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-ans-arr)"/>
  <!-- Clustered vertical points -->
  <circle cx="610" cy="135" r="3" fill="#a78bfa"/>
  <circle cx="610" cy="115" r="3" fill="#a78bfa"/>
  <circle cx="610" cy="95" r="3" fill="#a78bfa"/>
  <circle cx="610" cy="75" r="3" fill="#a78bfa"/>
  <!-- Isolated leverage point -->
  <circle cx="700" cy="135" r="4.5" fill="#f43f5e"/>
  <text x="700" y="125" fill="#f43f5e" font-size="9" font-weight="700" text-anchor="middle">Leverage</text>
  <text x="652" y="185" fill="#94a3b8" font-size="10" text-anchor="middle">Pivots the Entire Line</text>
</svg>
</div>

---

## 9. W4_L8: Fitting a Line — Simple Linear Regression & $R^2$

### 9.1 Modeling Linear Trends: The Line of Best Fit ($\hat{y} = mx + c$)
When a scatter plot shows a linear association between an explanatory variable $X$ and a response variable $Y$, our next goal is to construct a mathematical model that allows us to **predict** the value of $Y$ for any given value of $X$.

We fit a straight line called the **Regression Line** (or **Line of Best Fit**):
$$\hat{y} = mx + c \quad \text{or} \quad \hat{y} = b_1 x + b_0$$

Where:
- $\hat{y}$ (pronounced *"y-hat"*): The predicted value of the response variable.
- $x$: The observed value of the explanatory variable.
- $m$ (or $b_1$): The **slope** of the line.
- $c$ (or $b_0$): The **$y$-intercept** of the line.

### 9.2 Ordinary Least Squares (OLS) Principle: Minimizing Squared Residuals
There are infinitely many straight lines that could be drawn through a cloud of points. Which line is the absolute "best"?

For each observation $(x_i, y_i)$, the vertical distance between the actual observed value $y_i$ and the line's predicted value $\hat{y}_i$ is called the **residual** (or prediction error $e_i$):
$$e_i = y_i - \hat{y}_i = y_i - (mx_i + c)$$

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 580 250" width="580" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="res-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
    <marker id="res-arr-rose" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="#f43f5e"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="560" height="230" rx="8" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="290" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">OLS Regression: Residual Error eᵢ = yᵢ − ŷᵢ</text>

  <!-- Axes -->
  <line x1="50" y1="190" x2="520" y2="190" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#res-arr)"/>
  <line x1="70" y1="210" x2="70" y2="50" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#res-arr)"/>
  <text x="525" y="194" fill="currentColor" opacity="0.6" font-size="11">X</text>
  <text x="70" y="44" fill="currentColor" opacity="0.6" font-size="11" text-anchor="middle">Y</text>

  <!-- Regression Line y_hat = mx + c -->
  <line x1="90" y1="180" x2="480" y2="75" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="490" y="75" fill="#38bdf8" font-size="11" font-weight="600">Line: ŷ = mx + c</text>

  <!-- Actual Point (x_i, y_i) -->
  <circle cx="300" cy="80" r="5" fill="#f43f5e"/>
  <text x="312" y="80" fill="#f43f5e" font-size="11" font-weight="700">Actual Point (xᵢ, yᵢ)</text>

  <!-- Predicted Point (x_i, y_hat_i) -->
  <circle cx="300" cy="123" r="5" fill="#34d399"/>
  <text x="312" y="132" fill="#34d399" font-size="11" font-weight="700">Predicted (xᵢ, ŷᵢ)</text>

  <!-- Residual Vertical Line -->
  <line x1="300" y1="85" x2="300" y2="117" stroke="#f43f5e" stroke-width="2" marker-end="url(#res-arr-rose)"/>
  <text x="290" y="105" fill="#f43f5e" font-size="11" font-weight="600" text-anchor="end">Residual eᵢ = yᵢ − ŷᵢ</text>
</svg>
</div>

The method of **Ordinary Least Squares (OLS)** selects the unique values of slope $m$ and intercept $c$ that minimize the **Sum of Squared Errors (SSE)**:
$$\text{Minimize: } SSE = \sum_{i=1}^n e_i^2 = \sum_{i=1}^n (y_i - \hat{y}_i)^2$$

### 9.3 Slope ($m$) and Intercept ($c$) Formulas

Using calculus (taking partial derivatives of $SSE$ with respect to $m$ and $c$ and setting them to zero), we obtain the closed-form OLS formulas:

#### 1. Formula for the Slope ($m$ or $b_1$):
$$m = r \left(\frac{s_y}{s_x}\right) = \frac{s_{xy}}{s_x^2} = \frac{\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^n (x_i - \bar{x})^2}$$

> [!NOTE]
> **Understanding the Slope Formula:**
> Notice that the slope $m$ is simply Pearson's correlation $r$ scaled by the ratio of standard deviations $\frac{s_y}{s_x}$.
> - If $X$ and $Y$ have equal standard deviations ($s_x = s_y$), then the slope is exactly equal to the correlation: $m = r$.
> - The sign of the slope is always identical to the sign of $r$ because standard deviations $s_x$ and $s_y$ are strictly positive.

#### 2. Formula for the Intercept ($c$ or $b_0$):
$$c = \bar{y} - m\bar{x}$$

### 9.4 The Centroid Property: Passing Through $(\bar{x}, \bar{y})$
Rearranging the intercept formula:
$$\bar{y} = m\bar{x} + c$$
This proves a fundamental mathematical property of the OLS regression line:
$$\textbf{The regression line ALWAYS passes through the point of averages } (\bar{x}, \bar{y}).$$

#### Meaning of Slope and Intercept:
- **Slope ($m$):** For every $1$-unit increase in the explanatory variable $X$, the predicted value of the response variable $\hat{Y}$ changes by $m$ units.
- **Intercept ($c$):** The predicted value of $Y$ when $X = 0$.  
  *(Warning: Interpreting $c$ is only physically meaningful if $X = 0$ is within the realistic domain of your data. For example, predicting the weight of a person with height $= 0\text{ cm}$ is nonsensical extrapolation).*

### 9.5 The Coefficient of Determination ($R^2$): Explained Variance

Once a line is fitted, how well does it fit the data? We measure this using $R^2$ (pronounced *"R-squared"*).

In simple linear regression with one explanatory variable:
$$R^2 = (r)^2$$

#### Definition & Interpretation:
The **Coefficient of Determination ($R^2$)** represents the **proportion (or percentage) of the total variance in the response variable $Y$ that is explained by the linear relationship with $X$**.

$$R^2 = 1 - \frac{SS_{residuals}}{SS_{total}} = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$$

- **Range:** $0 \le R^2 \le 1$ (or $0\%$ to $100\%$).
- **$R^2 = 1.0$ ($100\%$):** Perfect fit. All data points lie directly on the regression line. 100% of the variation in $Y$ is explained by $X$.
- **$R^2 = 0.0$ ($0\%$):** The line explains zero variation in $Y$. The regression line is completely horizontal ($\hat{y} = \bar{y}$).

*Example Comparison:*
Suppose the correlation between study hours ($X$) and exam scores ($Y$) is $r = 0.80$.
$$R^2 = (0.80)^2 = 0.64 = 64\%$$
**Interpretation:** $64\%$ of the total variation in students' exam scores can be explained by differences in their study hours. The remaining $36\%$ ($100\% - 64\%$) is unexplained residual variation due to other factors (such as prior knowledge, exam anxiety, sleep, or luck).

---

## 10. W4_L9: Association Between Categorical & Numerical Variables

What happens when we want to analyze the relationship between **one Categorical variable** and **one Numerical variable**?

### 10.1 Graphical Exploration: Side-by-Side Boxplots & Grouped Densities
The most effective way to visually examine whether a numerical variable differs across categorical groups is the **Side-by-Side Box Plot** (introduced by Prof. Usha Mohan in [[Week 3 - Statistics]]).

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 540 250" width="540" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="520" height="230" rx="8" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="270" y="30" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Comparative Box Plots: Group 0 vs. Group 1</text>

  <!-- Y Axis -->
  <line x1="90" y1="200" x2="90" y2="50" stroke="currentColor" stroke-width="1.2" opacity="0.4"/>
  <line x1="90" y1="200" x2="480" y2="200" stroke="currentColor" stroke-width="1.2" opacity="0.4"/>

  <!-- Ticks & Labels -->
  <text x="80" y="204" fill="currentColor" opacity="0.6" font-size="10" text-anchor="end">20</text>
  <text x="80" y="165" fill="currentColor" opacity="0.6" font-size="10" text-anchor="end">40</text>
  <text x="80" y="130" fill="currentColor" opacity="0.6" font-size="10" text-anchor="end">60</text>
  <text x="80" y="95" fill="currentColor" opacity="0.6" font-size="10" text-anchor="end">80</text>
  <text x="80" y="60" fill="currentColor" opacity="0.6" font-size="10" text-anchor="end">100</text>

  <!-- Group 0 (Control): Median 60, IQR 45-75 -->
  <line x1="200" y1="80" x2="200" y2="185" stroke="#38bdf8" stroke-width="1.5"/>
  <line x1="180" y1="185" x2="220" y2="185" stroke="#38bdf8" stroke-width="1.5"/>
  <line x1="180" y1="80" x2="220" y2="80" stroke="#38bdf8" stroke-width="1.5"/>
  <rect x="170" y="100" width="60" height="60" rx="4" fill="#38bdf8" fill-opacity="0.15" stroke="#38bdf8" stroke-width="2"/>
  <line x1="170" y1="130" x2="230" y2="130" stroke="#f43f5e" stroke-width="2.5"/>
  <text x="200" y="220" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">Group 0 (Median: 60)</text>

  <!-- Group 1 (Treatment): Median 82, IQR 68-92 -->
  <line x1="360" y1="55" x2="360" y2="150" stroke="#34d399" stroke-width="1.5"/>
  <line x1="340" y1="150" x2="380" y2="150" stroke="#34d399" stroke-width="1.5"/>
  <line x1="340" y1="55" x2="380" y2="55" stroke="#34d399" stroke-width="1.5"/>
  <rect x="330" y="70" width="60" height="55" rx="4" fill="#34d399" fill-opacity="0.15" stroke="#34d399" stroke-width="2"/>
  <line x1="330" y1="92" x2="390" y2="92" stroke="#f43f5e" stroke-width="2.5"/>
  <text x="360" y="220" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">Group 1 (Median: 82)</text>
</svg>
</div>

- If the medians, boxes ($IQR$), and whiskers of the groups are aligned at similar levels, there is likely **no association**.
- If the boxes are vertically separated with little overlap, there is a **strong association** between group membership and the numerical variable.

### 10.2 Dichotomous (Binary) Categorical Variables
In many data science problems, the categorical variable has exactly **two categories** (called a **dichotomous** or **binary** variable):
- Gender: Male vs. Female
- Exam Result: Pass vs. Fail
- Medical Trial: Treatment vs. Placebo
- Marketing: Clicked vs. Did Not Click

To perform mathematical calculations, we encode the two categories as a **dummy numerical variable** $X \in \{0, 1\}$:
$$X = \begin{cases} 1 & \text{if category 1} \\ 0 & \text{if category 0} \end{cases}$$

### 10.3 Point-Biserial Correlation Coefficient ($r_{pb}$)

When one variable is continuous numerical ($Y$) and the other is binary dichotomous ($X \in \{0, 1\}$), the standard Pearson correlation formula simplifies into a specialized metric called the **Point-Biserial Correlation Coefficient ($r_{pb}$)**.

#### Mathematical Formula:
$$r_{pb} = \frac{\bar{Y}_1 - \bar{Y}_0}{s_y} \sqrt{\frac{n_1 \cdot n_0}{n(n - 1)}}$$

Where:
- $\bar{Y}_1$: Sample mean of the numerical variable for individuals in Category 1.
- $\bar{Y}_0$: Sample mean of the numerical variable for individuals in Category 0.
- $s_y$: Sample standard deviation of the numerical variable computed over the **entire pooled sample** ($n$).
- $n_1$: Number of observations in Category 1.
- $n_0$: Number of observations in Category 0.
- $n = n_1 + n_0$: Total sample size.

For a population:
$$\rho_{pb} = \frac{\mu_1 - \mu_0}{\sigma_y} \sqrt{p(1 - p)}$$
where $p = \frac{n_1}{n}$ is the proportion of the population belonging to Category 1.

#### Interpretation of $r_{pb}$:
- **$r_{pb} > 0$:** Individuals in Category 1 have a higher average value of $Y$ than Category 0.
- **$r_{pb} < 0$:** Individuals in Category 0 have a higher average value of $Y$ than Category 1.
- **$r_{pb} \approx 0$:** There is no difference in the means of $Y$ between the two categories ($\bar{Y}_1 \approx \bar{Y}_0$). Category membership has no linear association with the numerical variable.

> [!TIP]
> **Convenient Spreadsheet Property:**  
> You do **not** need a specialized point-biserial function in Excel or Google Sheets! If you code your binary categories as $0$ and $1$ in column A, and place the continuous numbers in column B, running `=CORREL(A:A, B:B)` will produce the exact point-biserial correlation $r_{pb}$.

### 10.4 Worked Example: Gender vs. Mathematics Exam Scores
Suppose a class of $n = 10$ students takes a mathematics exam:
- $n_1 = 5$ Female students ($X = 1$): Scores $\{85, 90, 88, 92, 95\} \implies \bar{Y}_1 = 90.0$
- $n_0 = 5$ Male students ($X = 0$): Scores $\{70, 75, 72, 78, 80\} \implies \bar{Y}_0 = 75.0$

1. **Difference in Means:** $\bar{Y}_1 - \bar{Y}_0 = 90.0 - 75.0 = 15.0$
2. **Overall Standard Deviation ($s_y$):** Suppose the pooled sample standard deviation across all 10 scores is $s_y = 9.13$.
3. **Sample Size Factor:**
   $$\sqrt{\frac{n_1 \cdot n_0}{n(n - 1)}} = \sqrt{\frac{5 \times 5}{10 \times 9}} = \sqrt{\frac{25}{90}} = \sqrt{0.2778} \approx 0.5270$$
4. **Point-Biserial Correlation:**
   $$r_{pb} = \frac{15.0}{9.13} \times 0.5270 \approx 1.6429 \times 0.5270 \approx \mathbf{+0.866}$$

**Conclusion:** A strong positive point-biserial correlation ($r_{pb} = +0.866$) exists, reflecting that female students achieved substantially higher average scores in this specific dataset.

---

## 11. W4_T1: Tutorial 1 — Tabular Categorical Data: College Charity Donations

### 11.1 Problem Statement & Cross-Tabulated Survey Data
In this tutorial, Prof. Andrew Thangaraj analyzes a survey conducted across a college community to support a charitable cause. The survey evaluates interest and monetary contributions across three distinct campus groups:
1. **Students**
2. **Staff**
3. **Research Scholars**

The raw data is summarized in the following table:

| Campus Group | Total Headcount | Number Interested in Donating | Percentage Interested | Total Amount Donated (₹) |
| :--- | :---: | :---: | :---: | :---: |
| **Students** | 1,200 | 900 | $75.0\%$ | ₹90,000 |
| **Staff** | 150 | 90 | $60.0\%$ | ₹1,35,000 |
| **Research Scholars** | 250 | 125 | $50.0\%$ | ₹25,000 |
| **Total** | **1,600** | **1,115** | $\mathbf{69.69\%}$ | **₹2,50,000** |

### 11.2 Willingness to Donate vs. Actual Financial Contribution
The objective is to answer three distinct administrative questions:
1. Which group showed the **highest willingness / enthusiasm** to donate?
2. Which group contributed the **largest total financial share** to the campaign?
3. Which group had the highest **per-capita contribution** (average donation per individual)?

### 11.3 Calculating Headcount Percentages and Per-Capita Contributions

#### Question 1: Willingness to Donate
- Students: $\frac{900}{1200} = \mathbf{75.0\%}$
- Staff: $\frac{90}{150} = \mathbf{60.0\%}$
- Research Scholars: $\frac{125}{250} = \mathbf{50.0\%}$
$$\implies \textbf{Students had the highest willingness to donate (75.0\%)}.$$

#### Question 2: Share of Total Donations Collected
Total collection = ₹$2,50,000$.
- Students: $\frac{90,000}{2,50,000} \times 100\% = \mathbf{36.0\%}$
- Staff: $\frac{1,35,000}{2,50,000} \times 100\% = \mathbf{54.0\%}$
- Research Scholars: $\frac{25,000}{2,50,000} \times 100\% = \mathbf{10.0\%}$
$$\implies \textbf{Staff contributed the highest total financial share (54.0\%, or ₹1,35,000)}.$$

#### Question 3: Per-Capita (Average) Contribution
To calculate average donation per person, we examine two metrics:
- **Per-Capita of Entire Group:** $\frac{\text{Total Donation}}{\text{Total Headcount}}$
- **Per-Capita of Actual Donors:** $\frac{\text{Total Donation}}{\text{Interested Donors}}$

| Campus Group | Per Total Headcount | Per Actual Donor |
| :--- | :---: | :---: |
| **Students** | $\frac{₹90,000}{1,200} = \mathbf{₹75}$ | $\frac{₹90,000}{900} = \mathbf{₹100}$ |
| **Staff** | $\frac{₹1,35,000}{150} = \mathbf{₹900}$ | $\frac{₹1,35,000}{90} = \mathbf{₹1,500}$ |
| **Research Scholars** | $\frac{₹25,000}{250} = \mathbf{₹100}$ | $\frac{₹25,000}{125} = \mathbf{₹200}$ |

### 11.4 Analytical Conclusion & Administrative Takeaways
> [!NOTE]
> **The Data Science Takeaway:**  
> This tutorial demonstrates that looking at a single metric leads to erroneous conclusions:
> - If an organizer looks only at **willingness**, they conclude Students are the best group ($75\%$).
> - If an organizer looks only at **gross revenue**, they conclude Staff are the best group ($54\%$).
> - If an organizer looks at **per-capita giving capacity**, Staff give $15\times$ more per donor than students ($₹1,500$ vs. $₹100$).  
> Rigorous bivariate analysis requires evaluating both proportions and absolute amounts across subgroups simultaneously.

---

## 12. W4_T2: Tutorial 2 — Sample Correlation: Temperature (in Kelvin) & Beach Visitors

### 12.1 Problem Statement & Dataset
In this tutorial, we analyze the relationship between daily outdoor temperature recorded in **Kelvin ($X$)** and the number of **Beach Visitors in hundreds ($Y$)** over a sample of $n = 5$ days.

| Day $i$ | Temperature $X$ (in Kelvin) | Beach Visitors $Y$ (Hundreds) |
| :---: | :---: | :---: |
| 1 | 295 | 10 |
| 2 | 298 | 14 |
| 3 | 300 | 16 |
| 4 | 302 | 18 |
| 5 | 305 | 22 |

### 12.2 Step-by-Step Deviations, Variances, and Covariance

#### Step 1: Compute Sample Means $\bar{x}$ and $\bar{y}$
$$\sum x_i = 295 + 298 + 300 + 302 + 305 = 1500 \implies \bar{x} = \frac{1500}{5} = \mathbf{300\text{ K}}$$
$$\sum y_i = 10 + 14 + 16 + 18 + 22 = 80 \implies \bar{y} = \frac{80}{5} = \mathbf{16\text{ hundred visitors}}$$

#### Step 2: Tabulate Deviations and Products

| Day $i$ | $x_i$ | $y_i$ | $(x_i - \bar{x})$ | $(y_i - \bar{y})$ | $(x_i - \bar{x})^2$ | $(y_i - \bar{y})^2$ | $(x_i - \bar{x})(y_i - \bar{y})$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 295 | 10 | $-5$ | $-6$ | 25 | 36 | $+30$ |
| 2 | 298 | 14 | $-2$ | $-2$ | 4 | 4 | $+4$ |
| 3 | 300 | 16 | $0$ | $0$ | 0 | 0 | $0$ |
| 4 | 302 | 18 | $+2$ | $+2$ | 4 | 4 | $+4$ |
| 5 | 305 | 22 | $+5$ | $+6$ | 25 | 36 | $+30$ |
| **Sum ($\sum$)** | **1500** | **80** | **0** | **0** | **58** | **80** | **+68** |

#### Step 3: Compute Sample Variances ($s_x^2, s_y^2$) and Standard Deviations ($s_x, s_y$)
Recall that with $n = 5$, degrees of freedom is $n - 1 = 4$:
$$s_x^2 = \frac{\sum (x_i - \bar{x})^2}{n - 1} = \frac{58}{4} = 14.5 \implies s_x = \sqrt{14.5} \approx \mathbf{3.8079\text{ K}}$$
$$s_y^2 = \frac{\sum (y_i - \bar{y})^2}{n - 1} = \frac{80}{4} = 20.0 \implies s_y = \sqrt{20.0} \approx \mathbf{4.4721\text{ hundred}}$$

#### Step 4: Compute Sample Covariance ($s_{xy}$)
$$s_{xy} = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{n - 1} = \frac{+68}{4} = \mathbf{+17.0\text{ K}\cdot\text{hundred}}$$

### 12.3 Calculating the Sample Correlation Coefficient ($r$)
$$r = \frac{s_{xy}}{s_x s_y} = \frac{17.0}{(3.8079) \times (4.4721)} = \frac{17.0}{17.0292} \approx \mathbf{+0.9983}$$

**Interpretation:**
There is a nearly **perfect, positive linear correlation ($r \approx +0.998$)** between daily outdoor temperature and beach attendance in this sample. As temperature increases, the number of beach visitors increases in almost a strict straight line.

### 12.4 Scale Invariance Proof: Kelvin vs. Celsius
What if temperature had been recorded in **degrees Celsius ($^\circ C$)**?
$$C = K - 273.15$$
This is a linear transformation $U = aX + b$ where $a = 1$ and $b = -273.15$.
- New values of $C$: $\{21.85, 24.85, 26.85, 28.85, 31.85\}$
- New mean $\bar{c} = 26.85^\circ C$.
- Deviations $(c_i - \bar{c})$: $\{-5, -2, 0, +2, +5\}$ — **Identical to Kelvin deviations!**
- Sum of squares $\sum (c_i - \bar{c})^2 = 58$ — **Identical!**
- Covariance $s_{cy} = 17.0$ — **Identical!**
- Correlation $r = \mathbf{+0.9983}$ — **Completely unchanged!**

This provides a direct physical verification of the **invariance property of Pearson's $r$**.

---

## 13. W4_T3: Tutorial 3 — Interpreting Scatter Plots & Correlation Coefficient

### 13.1 Visual Pattern Recognition: Matching Graphs to $r$-Values
In this tutorial, students practice matching visual scatter plots with their corresponding sample correlation coefficients:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 450" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="st-pat-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <!-- Row 1: Plots A, B, C -->
  <!-- Plot A -->
  <rect x="10" y="10" width="225" height="205" rx="8" fill="#34d399" fill-opacity="0.05" stroke="#34d399" stroke-width="1.2"/>
  <text x="122" y="30" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Plot A: Tight Upward Band</text>
  <line x1="25" y1="160" x2="215" y2="160" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <line x1="45" y1="180" x2="45" y2="50" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <circle cx="65" cy="150" r="3" fill="#34d399"/>
  <circle cx="85" cy="132" r="3" fill="#34d399"/>
  <circle cx="105" cy="120" r="3" fill="#34d399"/>
  <circle cx="125" cy="105" r="3" fill="#34d399"/>
  <circle cx="145" cy="90" r="3" fill="#34d399"/>
  <circle cx="170" cy="72" r="3" fill="#34d399"/>
  <circle cx="190" cy="60" r="3" fill="#34d399"/>
  <text x="122" y="198" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">r ≈ +0.95 (Strong)</text>

  <!-- Plot B -->
  <rect x="257" y="10" width="225" height="205" rx="8" fill="#f43f5e" fill-opacity="0.05" stroke="#f43f5e" stroke-width="1.2"/>
  <text x="369" y="30" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Plot B: Moderate Downward</text>
  <line x1="272" y1="160" x2="462" y2="160" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <line x1="292" y1="180" x2="292" y2="50" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <circle cx="312" cy="70" r="3" fill="#f43f5e"/>
  <circle cx="332" cy="95" r="3" fill="#f43f5e"/>
  <circle cx="355" cy="85" r="3" fill="#f43f5e"/>
  <circle cx="375" cy="120" r="3" fill="#f43f5e"/>
  <circle cx="395" cy="110" r="3" fill="#f43f5e"/>
  <circle cx="415" cy="135" r="3" fill="#f43f5e"/>
  <circle cx="438" cy="150" r="3" fill="#f43f5e"/>
  <text x="369" y="198" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">r ≈ −0.70 (Moderate)</text>

  <!-- Plot C -->
  <rect x="505" y="10" width="225" height="205" rx="8" fill="#94a3b8" fill-opacity="0.05" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="617" y="30" fill="#94a3b8" font-size="11" font-weight="700" text-anchor="middle">Plot C: Horizontal Circle</text>
  <line x1="520" y1="160" x2="710" y2="160" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <line x1="540" y1="180" x2="540" y2="50" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <circle cx="617" cy="105" r="30" fill="none" stroke="#94a3b8" stroke-width="1" stroke-dasharray="3,3" opacity="0.5"/>
  <circle cx="595" cy="100" r="3" fill="#94a3b8"/>
  <circle cx="635" cy="100" r="3" fill="#94a3b8"/>
  <circle cx="617" cy="80" r="3" fill="#94a3b8"/>
  <circle cx="617" cy="128" r="3" fill="#94a3b8"/>
  <circle cx="605" cy="115" r="3" fill="#94a3b8"/>
  <circle cx="628" cy="92" r="3" fill="#94a3b8"/>
  <text x="617" y="198" fill="#94a3b8" font-size="13" font-weight="700" text-anchor="middle">r ≈ 0.00 (No Correlation)</text>

  <!-- Row 2: Plots D, E, F -->
  <!-- Plot D (Exact dots on M 60 290 Q 120 410, 180 290) -->
  <rect x="10" y="230" width="225" height="205" rx="8" fill="#fbbf24" fill-opacity="0.05" stroke="#fbbf24" stroke-width="1.2"/>
  <text x="122" y="250" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">Plot D: Perfect U-Shape</text>
  <line x1="25" y1="380" x2="215" y2="380" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <line x1="45" y1="400" x2="45" y2="270" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <path d="M 60 290 Q 120 410, 180 290" fill="none" stroke="#fbbf24" stroke-width="2"/>
  <circle cx="60" cy="290" r="3.2" fill="#fbbf24"/>
  <circle cx="90" cy="335" r="3.2" fill="#fbbf24"/>
  <circle cx="120" cy="350" r="3.2" fill="#fbbf24"/>
  <circle cx="150" cy="335" r="3.2" fill="#fbbf24"/>
  <circle cx="180" cy="290" r="3.2" fill="#fbbf24"/>
  <text x="122" y="418" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">r ≈ 0.00 (Non-linear!)</text>

  <!-- Plot E -->
  <rect x="257" y="230" width="225" height="205" rx="8" fill="#38bdf8" fill-opacity="0.05" stroke="#38bdf8" stroke-width="1.2"/>
  <text x="369" y="250" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">Plot E: Weak Positive</text>
  <line x1="272" y1="380" x2="462" y2="380" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <line x1="292" y1="400" x2="292" y2="270" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <circle cx="310" cy="365" r="3" fill="#38bdf8"/>
  <circle cx="330" cy="330" r="3" fill="#38bdf8"/>
  <circle cx="350" cy="355" r="3" fill="#38bdf8"/>
  <circle cx="370" cy="315" r="3" fill="#38bdf8"/>
  <circle cx="390" cy="340" r="3" fill="#38bdf8"/>
  <circle cx="415" cy="295" r="3" fill="#38bdf8"/>
  <circle cx="435" cy="320" r="3" fill="#38bdf8"/>
  <text x="369" y="418" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">r ≈ +0.35 (Weak)</text>

  <!-- Plot F -->
  <rect x="505" y="230" width="225" height="205" rx="8" fill="#f43f5e" fill-opacity="0.05" stroke="#f43f5e" stroke-width="1.2"/>
  <text x="617" y="250" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Plot F: Linear + Outlier</text>
  <line x1="520" y1="380" x2="710" y2="380" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <line x1="540" y1="400" x2="540" y2="270" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#st-pat-arr)"/>
  <circle cx="555" cy="370" r="3" fill="#38bdf8"/>
  <circle cx="575" cy="350" r="3" fill="#38bdf8"/>
  <circle cx="595" cy="330" r="3" fill="#38bdf8"/>
  <circle cx="615" cy="310" r="3" fill="#38bdf8"/>
  <circle cx="690" cy="290" r="5" fill="#f43f5e"/>
  <text x="690" y="280" fill="#f43f5e" font-size="9" font-weight="700" text-anchor="middle">Outlier</text>
  <text x="617" y="418" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">r drops: 0.99 → 0.55</text>
</svg>
</div>

### 13.2 Strong vs. Weak Linear Trends
- **Plot A ($r \approx +0.95$):** Points lie tightly compressed along an uphill trajectory. Very high predictive power.
- **Plot B ($r \approx -0.70$):** Clear downhill trajectory, but with noticeable vertical dispersion around the line.
- **Plot E ($r \approx +0.35$):** A faint upward drift, but heavily masked by random scatter. Low predictive power.

### 13.3 Diagnosing Curvilinear Patterns with Zero Correlation
**Plot D** highlights the classical trap:
- The data follows a perfect quadratic curve $Y = X^2$.
- Every point on the left side of the minimum produces a negative cross-product $(x_i - \bar{x})(y_i - \bar{y})$.
- Every point on the right side produces an identical positive cross-product.
- The two sides cancel each other out completely: $\sum (x_i - \bar{x})(y_i - \bar{y}) = 0 \implies r = 0$.
> **Key Rule:** A correlation coefficient of $r = 0$ indicates **only the absence of a linear relationship**, NOT the absence of a relationship!

---

## 14. Week 4 Spreadsheet Masterclass: Google Sheets & Excel Statistical Functions

Modern data science relies heavily on spreadsheet automation to conduct bivariate analysis rapidly.

### 14.1 Building Contingency Tables with Pivot Tables
To create a contingency table from a raw dataset:
1. Select the raw data range containing two categorical columns (e.g., `Gender` in Column A and `Degree` in Column B).
2. Go to **Insert $\to$ Pivot table**.
3. In the Pivot Table Editor:
   - Under **Rows**, click **Add** $\to$ select `Gender`.
   - Under **Columns**, click **Add** $\to$ select `Degree`.
   - Under **Values**, click **Add** $\to$ select `Gender` (or any column) and summarize by **`COUNTA`**.
4. To view **Row Relative Frequencies**: Under Values $\to$ Show as $\to$ **`% of row`**.
5. To view **Column Relative Frequencies**: Under Values $\to$ Show as $\to$ **`% of column`**.
6. To view **Overall Relative Frequencies**: Under Values $\to$ Show as $\to$ **`% of total`**.

### 14.2 Relative Frequency Tables with `=COUNTIFS()`
If you prefer explicit formulas over pivot tables:
```excel
=COUNTIFS(range1, criterion1, range2, criterion2)
```
*Example:* Counting how many students are "Good" in economic condition (Column A) and "Bright" in performance (Column B):
```excel
=COUNTIFS(A2:A652, "Good", B2:B652, "Bright")
```

### 14.3 Covariance Functions: `=COVARIANCE.S()` vs. `=COVARIANCE.P()`
Spreadsheets provide two distinct covariance formulas:

```excel
=COVARIANCE.S(data_y, data_x)   --> Sample Covariance (divides by n - 1) [USE THIS FOR SAMPLES]
=COVARIANCE.P(data_y, data_x)   --> Population Covariance (divides by N) [USE ONLY FOR CENSUS]
```
*(Note: In older versions of Excel, `=COVAR()` defaults to the population formula).*

### 14.4 Correlation Function: `=CORREL()` and `=PEARSON()`
To compute Pearson's correlation coefficient:
```excel
=CORREL(data_x, data_y)
=PEARSON(data_x, data_y)
```
- Both functions produce identical results.
- Order of arguments does not matter because $r(X, Y) = r(Y, X)$.
- Automatically ignores blank cells and text labels.

### 14.5 Regression Modeling: `=SLOPE()`, `=INTERCEPT()`, `=RSQ()`, and Trendlines

| Function | Syntax | Description |
| :--- | :--- | :--- |
| **Slope ($m$)** | `=SLOPE(data_y, data_x)` | Calculates the OLS slope $m = r(s_y / s_x)$. **Note: $Y$-range must come first!** |
| **Intercept ($c$)** | `=INTERCEPT(data_y, data_x)` | Calculates the OLS intercept $c = \bar{y} - m\bar{x}$. **Note: $Y$-range must come first!** |
| **R-Squared ($R^2$)** | `=RSQ(data_y, data_x)` | Calculates the coefficient of determination $(r)^2$. |
| **Forecast ($\hat{y}$)** | `=FORECAST(x_val, data_y, data_x)` | Computes predicted $\hat{y}$ for a given $x$-value using the fitted regression line. |

#### Adding a Visual Regression Line in Google Sheets / Excel:
1. Select the two numerical columns and insert a **Scatter chart**.
2. Open **Chart Editor** $\to$ **Customize** $\to$ **Series**.
3. Check the box for **Trendline**.
4. Set **Type** to **Linear**.
5. Set **Label** to **Use Equation** (displays $\hat{y} = mx + c$ on the chart).
6. Check the box for **Show $R^2$**.

---

## 15. Week 4 High-Yield Summary & Quick Revision Formula Sheet

### Master Bivariate Tool Comparison Table

| Tool / Metric | Variable Types | Output Format | Bounded Range | Affected by Units? | Purpose & Best Use Case |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Contingency Table** | Categorical vs. Categorical | Table of counts | $[0, n]$ | No | Cross-tabulating frequencies of two categorical variables. |
| **100% Stacked Bar Chart** | Categorical vs. Categorical | Normalized bar graph | $[0\%, 100\%]$ | No | Visual test for independence (flat vs. shifted segments). |
| **Scatter Plot** | Numerical vs. Numerical | 2D point cloud | Real numbers | Depends on plot | Visualizing direction, form, strength, and outliers. |
| **Sample Covariance ($s_{xy}$)** | Numerical vs. Numerical | Real number with units | $(-\infty, +\infty)$ | **YES** (Scale-dependent) | Determines whether linear relationship is positive ($+$) or negative ($-$). |
| **Pearson's Correlation ($r$)** | Numerical vs. Numerical | Dimensionless number | $[-1, +1]$ | **NO** (Scale-invariant) | Quantifies direction and strength of linear relationship. |
| **Slope ($m$)** | Numerical vs. Numerical | Units of $Y$ / Units of $X$ | $(-\infty, +\infty)$ | **YES** | Rate of change: how much $\hat{Y}$ changes per 1-unit increase in $X$. |
| **$R^2$ (R-Squared)** | Numerical vs. Numerical | Proportion / Percentage | $[0, 1]$ or $[0\%, 100\%]$ | **NO** | Percentage of variation in $Y$ explained by regression on $X$. |
| **Point-Biserial ($r_{pb}$)** | Binary (0/1) vs. Numerical | Dimensionless number | $[-1, +1]$ | **NO** | Measures linear association between a dichotomous group and a continuous score. |

### Mathematical Formula Summary

$$\textbf{Sample Covariance:} \quad s_{xy} = \frac{\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{n - 1} = \frac{\sum x_i y_i - n\bar{x}\bar{y}}{n - 1}$$

$$\textbf{Pearson Correlation:} \quad r = \frac{s_{xy}}{s_x s_y} = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sqrt{\sum (x_i - \bar{x})^2} \sqrt{\sum (y_i - \bar{y})^2}} = \frac{1}{n - 1}\sum z_x z_y$$

$$\textbf{Regression Slope:} \quad m = r \left(\frac{s_y}{s_x}\right) = \frac{s_{xy}}{s_x^2}$$

$$\textbf{Regression Intercept:} \quad c = \bar{y} - m\bar{x}$$

$$\textbf{Point-Biserial Correlation:} \quad r_{pb} = \frac{\bar{Y}_1 - \bar{Y}_0}{s_y} \sqrt{\frac{n_1 n_0}{n(n - 1)}}$$

### Linear Transformation Matrix: $U = aX + b, \ V = cY + d$

| Metric | Original Value | Transformed Value | Condition / Note |
| :--- | :---: | :---: | :--- |
| **Covariance** | $Cov(X, Y)$ | $a \cdot c \cdot Cov(X, Y)$ | Multiplies by product of scaling factors $ac$. Unaffected by shifts $b, d$. |
| **Correlation** | $r(X, Y)$ | $+r(X, Y)$ | If $a$ and $c$ have the same sign ($a \cdot c > 0$). |
| **Correlation** | $r(X, Y)$ | $-r(X, Y)$ | If $a$ and $c$ have opposite signs ($a \cdot c < 0$). |
| **R-Squared** | $R^2$ | $R^2$ | Completely invariant under any non-zero linear transformation! |

---

## 16. Practice Questions & Self-Assessment with Step-by-Step Solutions

### Question 1: Categorical Association & Relative Frequency
A market research firm surveys $400$ smartphone users regarding their preferred operating system (Android vs. iOS) across two age demographics (Under 30 vs. 30 and Over):

| Age Group \ OS | Android | iOS | Total |
| :--- | :---: | :---: | :---: |
| **Under 30** | 120 | 80 | **200** |
| **30 and Over** | 150 | 50 | **200** |
| **Total** | **270** | **130** | **400** |

1. Calculate the conditional row percentage of Android users for the "Under 30" group.
2. Calculate the conditional row percentage of Android users for the "30 and Over" group.
3. Based on these percentages, are Age Group and Smartphone OS associated? Explain clearly.

#### Solution:
1. **Under 30 Android Percentage:**
   $$\text{Row \%} = \frac{120}{200} \times 100\% = \mathbf{60.0\%}$$
2. **30 and Over Android Percentage:**
   $$\text{Row \%} = \frac{150}{200} \times 100\% = \mathbf{75.0\%}$$
3. **Association Determination:**
   Yes, Age Group and Smartphone OS are **associated**. In the Under 30 demographic, $60\%$ prefer Android, whereas in the 30 and Over demographic, $75\%$ prefer Android. Because the conditional distributions are not equal across age groups, OS preference depends on age.

---

### Question 2: Step-by-Step Covariance & Pearson Correlation Calculation
A study measures hours spent practicing coding ($X$) and scores achieved on a programming assessment ($Y$) for $n = 5$ students:

| Student | Practice Hours ($X$) | Assessment Score ($Y$) |
| :---: | :---: | :---: |
| A | 2 | 50 |
| B | 4 | 60 |
| C | 6 | 70 |
| D | 8 | 70 |
| E | 10 | 100 |

Calculate:
1. Sample means $\bar{x}$ and $\bar{y}$.
2. Sample covariance $s_{xy}$.
3. Sample standard deviations $s_x$ and $s_y$.
4. Pearson correlation coefficient $r$.

#### Solution:

**Step 1: Compute Means**
$$\sum x_i = 2 + 4 + 6 + 8 + 10 = 30 \implies \bar{x} = \frac{30}{5} = \mathbf{6.0\text{ hours}}$$
$$\sum y_i = 50 + 60 + 70 + 70 + 100 = 350 \implies \bar{y} = \frac{350}{5} = \mathbf{70.0\text{ marks}}$$

**Step 2: Tabulate Deviations and Products**

| Student | $x_i$ | $y_i$ | $(x_i - \bar{x})$ | $(y_i - \bar{y})$ | $(x_i - \bar{x})^2$ | $(y_i - \bar{y})^2$ | $(x_i - \bar{x})(y_i - \bar{y})$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | 2 | 50 | $-4$ | $-20$ | 16 | 400 | $+80$ |
| B | 4 | 60 | $-2$ | $-10$ | 4 | 100 | $+20$ |
| C | 6 | 70 | $0$ | $0$ | 0 | 0 | $0$ |
| D | 8 | 70 | $+2$ | $0$ | 4 | 0 | $0$ |
| E | 10 | 100 | $+4$ | $+30$ | 16 | 900 | $+120$ |
| **Sum ($\sum$)** | **30** | **350** | **0** | **0** | **40** | **1400** | **+220** |

**Step 3: Sample Covariance with $(n - 1) = 4$**
$$s_{xy} = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{n - 1} = \frac{+220}{4} = \mathbf{+55.0\text{ hours}\cdot\text{marks}}$$

**Step 4: Sample Standard Deviations**
$$s_x^2 = \frac{40}{4} = 10.0 \implies s_x = \sqrt{10} \approx \mathbf{3.1623\text{ hours}}$$
$$s_y^2 = \frac{1400}{4} = 350.0 \implies s_y = \sqrt{350} \approx \mathbf{18.7083\text{ marks}}$$

**Step 5: Pearson's Correlation Coefficient ($r$)**
$$r = \frac{s_{xy}}{s_x s_y} = \frac{55.0}{(3.1623) \times (18.7083)} = \frac{55.0}{59.1608} \approx \mathbf{+0.9297}$$

**Interpretation:** There is a very strong positive linear correlation ($r \approx +0.93$) between coding practice hours and assessment scores.

---

### Question 3: Linear Transformation Behavior
For two variables $X$ and $Y$, the sample covariance is $s_{xy} = 18.0$ and the sample correlation coefficient is $r = +0.72$.  
Suppose new variables are defined as:
$$U = -3X + 15 \quad \text{and} \quad V = 4Y - 20$$
Determine the transformed covariance $s_{uv}$ and the transformed correlation coefficient $r(U, V)$.

#### Solution:
- Here, $U = aX + b$ where $a = -3$ and $b = 15$.
- $V = cY + d$ where $c = 4$ and $d = -20$.

1. **Transformed Covariance ($s_{uv}$):**
   $$s_{uv} = a \cdot c \cdot s_{xy} = (-3) \times (4) \times 18.0 = -12 \times 18.0 = \mathbf{-216.0}$$
2. **Transformed Correlation ($r_{uv}$):**
   Check the sign of $a \cdot c$:
   $$a \cdot c = (-3) \times (4) = -12 < 0$$
   Because $a$ and $c$ have **opposite signs**, the direction of the relationship is flipped:
   $$r(U, V) = -r(X, Y) = \mathbf{-0.72}$$

---

### Question 4: Regression Line & $R^2$ Prediction
Using the data from Question 2 ($\bar{x} = 6.0$, $\bar{y} = 70.0$, $s_x = 3.1623$, $s_y = 18.7083$, $r = 0.9297$):
1. Find the equation of the least squares regression line ($\hat{y} = mx + c$).
2. Predict the assessment score of a student who practiced for $7$ hours.
3. Calculate the coefficient of determination ($R^2$) and explain its meaning.

#### Solution:

**Step 1: Compute Slope ($m$) and Intercept ($c$)**
$$m = r \left(\frac{s_y}{s_x}\right) = 0.9297 \times \left(\frac{18.7083}{3.1623}\right) = 0.9297 \times 5.9160 = \mathbf{5.50}$$
*(Alternatively: $m = \frac{s_{xy}}{s_x^2} = \frac{55.0}{10.0} = 5.50$)*

$$c = \bar{y} - m\bar{x} = 70.0 - (5.50 \times 6.0) = 70.0 - 33.0 = \mathbf{37.0}$$

**The Regression Equation is:**
$$\hat{y} = 5.50x + 37.0$$

**Step 2: Predict Score for $x = 7$ Hours**
$$\hat{y} = 5.50(7) + 37.0 = 38.5 + 37.0 = \mathbf{75.5\text{ marks}}$$

**Step 3: Calculate and Interpret $R^2$**
$$R^2 = (r)^2 = (0.9297)^2 \approx \mathbf{0.8643} \quad (86.43\%)$$
**Meaning:** $86.43\%$ of the variance in students' assessment scores is explained by the linear relationship with practice hours. The remaining $13.57\%$ is due to unexplained random variation.
