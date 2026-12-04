# Week 3: Describing Numerical Data — Frequency Tables, Central Tendency, Dispersion, Quartiles & Box Plots

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Statistics 1 (Statistics for Data Science I - BSMA1002)  
> **Playlist Reference:** [Statistics for Data Science 1](https://www.youtube.com/playlist?list=PLZ2ps__7DhBYrMs3zybOqr1DzMFCX49xG)  
> **Related Notes:** [[Week 1 - Statistics]], [[Week 2 - Statistics]], [[Week 4 - Statistics]]  
> **Target Audience:** Students & Data Science Learners (Written in plain, easy-to-understand words with full mathematical rigor, responsive CSS/SVG diagrams, and real-world IITM problem breakdowns)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#1. Introduction to Numerical Data in Exploratory Data Analysis (EDA)|1. Introduction to Numerical Data in Exploratory Data Analysis (EDA)]]
> 2. [[#2. W3_L1 Frequency Tables & Distributions for Numerical Data|2. W3_L1: Frequency Tables & Distributions for Numerical Data]]
> 3. [[#3. W3_L2 Measures of Central Tendency — The Arithmetic Mean|3. W3_L2: Measures of Central Tendency — The Arithmetic Mean]]
> 4. [[#4. W3_L3 Measures of Central Tendency — Median and Mode|4. W3_L3: Measures of Central Tendency — Median and Mode]]
> 5. [[#5. W3_L4 Measures of Dispersion — Range, Variance & Standard Deviation|5. W3_L4: Measures of Dispersion — Range, Variance & Standard Deviation]]
> 6. [[#6. W3_L5 Percentiles, Quartiles & Interquartile Range (IQR)|6. W3_L5: Percentiles, Quartiles & Interquartile Range (IQR)]]
> 7. [[#7. Week 3 Special Module Box Plot Tutorial (Prof. Usha Mohan)|7. Week 3 Special Module: Box Plot Tutorial (Prof. Usha Mohan)]]
> 8. [[#8. W3_T1 Tutorial 1 — Traffic Speed Data & Exceeding Limits|8. W3_T1: Tutorial 1 — Traffic Speed Data & Exceeding Limits]]
> 9. [[#9. W3_T2 Tutorial 2 — Student Fee Survey & Discrete Bar Charts|9. W3_T2: Tutorial 2 — Student Fee Survey & Discrete Bar Charts]]
> 10. [[#10. W3_T3 Tutorial 3 — Stem-and-Leaf Plot & Daily Attendance Average|10. W3_T3: Tutorial 3 — Stem-and-Leaf Plot & Daily Attendance Average]]
> 11. [[#11. W3_T4 Tutorial 4 — Finding Missing Values from Overlapping Subset Averages|11. W3_T4: Tutorial 4 — Finding Missing Values from Overlapping Subset Averages]]
> 12. [[#12. W3_T5 Tutorial 5 — Frequency Table Dispersion & Die Rolling Experiment|12. W3_T5: Tutorial 5 — Frequency Table Dispersion & Die Rolling Experiment]]
> 13. [[#13. W3_T6 Tutorial 6 — Order Statistics & Rajan's Math Exam Score|13. W3_T6: Tutorial 6 — Order Statistics & Rajan's Math Exam Score]]
> 14. [[#14. W3_T7 Tutorial 7 — Zoo Tiger Ages & Sample Standard Deviation|14. W3_T7: Tutorial 7 — Zoo Tiger Ages & Sample Standard Deviation]]
> 15. [[#15. Week 3 Spreadsheet Masterclass Statistical Functions in Google Sheets & Excel|15. Week 3 Spreadsheet Masterclass: Statistical Functions in Google Sheets & Excel]]
> 16. [[#16. Week 3 High-Yield Summary & Quick Revision Formula Sheet|16. Week 3 High-Yield Summary & Quick Revision Formula Sheet]]
> 17. [[#17. Practice Questions & Self-Assessment with Step-by-Step Solutions|17. Practice Questions & Self-Assessment with Step-by-Step Solutions]]

---

## 1. Introduction to Numerical Data in Exploratory Data Analysis (EDA)

In [[Week 2 - Statistics]], we explored **Categorical Data**, summarizing it with frequency tables, bar charts, pie charts, and identifying its mode and median.

In **Week 3**, we transition to **Numerical (Quantitative) Data**. Numerical data consists of real numbers that represent counts or measurements on Interval and Ratio scales. Because numerical data allows full arithmetic operations (addition, subtraction, multiplication, and division), we can extract far deeper insights.

To summarize any numerical dataset thoroughly, exploratory data analysis demands answers to four fundamental questions:
1. **Where is the center of the data?** $\implies$ **Measures of Central Tendency** (Mean, Median, Mode).
2. **How spread out are the numbers around that center?** $\implies$ **Measures of Dispersion / Variability** (Range, Variance, Standard Deviation, IQR).
3. **Where do specific observations rank relative to the rest?** $\implies$ **Measures of Relative Position** (Quartiles, Percentiles, Order Statistics).
4. **What is the overall shape of the distribution?** $\implies$ **Distribution Shape & Visualizations** (Histograms, Stem-and-Leaf, Box Plots, Skewness).

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 205" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-ov-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- 1. Frequency & Bins -->
  <rect x="15" y="25" width="165" height="155" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="97" y="52" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">1. Organization</text>
  <text x="97" y="74" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Bins &amp; Histograms</text>
  <text x="97" y="98" fill="#94a3b8" font-size="10.5" text-anchor="middle">Class Intervals [L, U)</text>
  <text x="97" y="116" fill="#94a3b8" font-size="10.5" text-anchor="middle">Frequency Density</text>
  <text x="97" y="148" fill="#38bdf8" font-size="10.5" font-weight="600" text-anchor="middle">Stem-and-Leaf Plots</text>

  <line x1="180" y1="102" x2="200" y2="102" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w3-ov-arr)"/>

  <!-- 2. Central Tendency -->
  <rect x="205" y="25" width="165" height="155" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.6"/>
  <text x="287" y="52" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">2. Center</text>
  <text x="287" y="74" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Mean, Median, Mode</text>
  <text x="287" y="98" fill="#94a3b8" font-size="10.5" text-anchor="middle">Mean = Balance Point</text>
  <text x="287" y="116" fill="#94a3b8" font-size="10.5" text-anchor="middle">Median = Robust 50%</text>
  <text x="287" y="148" fill="#34d399" font-size="10.5" font-weight="600" text-anchor="middle">Skewness Relationships</text>

  <line x1="370" y1="102" x2="390" y2="102" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w3-ov-arr)"/>

  <!-- 3. Dispersion -->
  <rect x="395" y="25" width="165" height="155" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.6"/>
  <text x="477" y="52" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">3. Dispersion</text>
  <text x="477" y="74" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Spread &amp; Risk</text>
  <text x="477" y="98" fill="#94a3b8" font-size="10.5" text-anchor="middle">Variance s² &amp; Std Dev s</text>
  <text x="477" y="116" fill="#94a3b8" font-size="10.5" text-anchor="middle">Bessel (n − 1) Correction</text>
  <text x="477" y="148" fill="#a78bfa" font-size="10.5" font-weight="600" text-anchor="middle">Coeff. of Variation (CV)</text>

  <line x1="560" y1="102" x2="580" y2="102" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w3-ov-arr)"/>

  <!-- 4. Position & Box Plot -->
  <rect x="585" y="25" width="160" height="155" rx="10" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.6"/>
  <text x="665" y="52" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">4. Position &amp; Box</text>
  <text x="665" y="74" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Quartiles &amp; Outliers</text>
  <text x="665" y="98" fill="#94a3b8" font-size="10.5" text-anchor="middle">5-Number Summary</text>
  <text x="665" y="116" fill="#94a3b8" font-size="10.5" text-anchor="middle">IQR = Q₃ − Q₁</text>
  <text x="665" y="148" fill="#fbbf24" font-size="10.5" font-weight="600" text-anchor="middle">Tukey Fences (1.5×IQR)</text>
</svg>
</div>

---

## 2. W3_L1: Frequency Tables & Distributions for Numerical Data

### 2.1 Discrete vs. Continuous Numerical Data Recap
Before organizing numerical data, we must recognize its nature:
* **Discrete Numerical Data:** Values obtained by **counting**. Takes isolated, distinct values along the number line with gaps in between (e.g., number of siblings: $0, 1, 2, 3$; number of goals scored: $0, 1, 2$; die faces: $1, 2, 3, 4, 5, 6$).
* **Continuous Numerical Data:** Values obtained by **measuring**. Can take any real value within a continuous interval on the real line, limited only by the precision of the measuring instrument (e.g., student height in cm: $172.45\text{ cm}$; vehicle speed: $64.82\text{ km/h}$; room temperature: $24.6^\circ\text{C}$).

---

### 2.2 Ungrouped vs. Grouped Frequency Distributions
1. **Ungrouped Frequency Distribution:**
   Used when discrete numerical data has a small range of unique values. Each distinct number is listed individually in one column, and its count (frequency) is listed in the adjacent column.
   * *Example:* Die rolls $\{1, 2, 3, 4, 5, 6\}$ with frequencies $f_i$.
2. **Grouped Frequency Distribution:**
   Used when data is continuous, or discrete with a wide range (e.g., exam scores from $0$ to $100$, salaries from ₹$15,000$ to ₹$2,00,000$). Listing every distinct value would produce a massive, unreadable table where almost every frequency is $1$. Instead, we group values into contiguous, non-overlapping intervals called **class intervals** or **bins**.

---

### 2.3 Constructing Class Intervals (Bins, Limits, and Boundaries)

To construct an effective grouped frequency table:
1. **Determine the Range:** $\text{Range} = \text{Maximum Value} - \text{Minimum Value}$.
2. **Choose the Number of Classes ($k$):**
   * Typically between $5$ and $20$.
   * **Sturges’ Rule:** $k \approx 1 + 3.322 \log_{10}(n)$, where $n$ is the sample size.
   * **Square Root Rule:** $k \approx \sqrt{n}$.
3. **Determine Class Width ($w$):**
   $$w = \frac{\text{Range}}{k} = \frac{\text{Max} - \text{Min}}{k}$$
   *(Always round up to a convenient, clean number like $5, 10, 20,$ or $50$)*.

#### Inclusive vs. Exclusive Conventions:
* **Exclusive Method (Continuous Standard):**
  Intervals are defined such that the upper limit of one class is the lower limit of the next class:
  $$[0, 10), [10, 20), [20, 30), \dots$$
  An observation of exactly $10.0$ belongs to the class $[10, 20)$, **not** $[0, 10)$. The mathematical convention is $[L, U) \iff L \le x < U$.
* **Inclusive Method (Discrete Standard):**
  Intervals contain both endpoints:
  $$10 - 19, \quad 20 - 29, \quad 30 - 39$$
  To convert inclusive limits into continuous **true class boundaries**, subtract $0.5 \times \text{gap}$ from the lower limit and add $0.5 \times \text{gap}$ to the upper limit:
  $$\text{Lower Boundary} = 10 - 0.5 = 9.5, \quad \text{Upper Boundary} = 19 + 0.5 = 19.5 \implies [9.5, 19.5)$$

---

### 2.4 Class Midpoints (Class Marks)
Because the individual raw values inside a class interval are condensed into a single group, we need a single representative number for each interval to perform subsequent mathematical calculations (such as calculating the mean).

The **Class Midpoint** (or **Class Mark**), denoted $m_i$ or $x_i$, is the arithmetic average of the class boundaries:
$$m_i = \frac{\text{Lower Boundary} + \text{Upper Boundary}}{2}$$

*Example:* For the class $[20, 40)$, the midpoint is:
$$m = \frac{20 + 40}{2} = 30$$

---

### 2.5 Relative & Percentage Frequencies
For any class $i$ with absolute frequency $f_i$ in a dataset of total observations $n = \sum f_i$:
* **Relative Frequency ($rf_i$):**
  $$rf_i = \frac{f_i}{n}, \quad \text{where } \sum_{i=1}^k rf_i = 1.0$$
* **Percentage Frequency ($P_i$):**
  $$P_i = rf_i \times 100\% = \frac{f_i}{n} \times 100\%, \quad \text{where } \sum_{i=1}^k P_i = 100\%$$

---

### 2.6 Cumulative Frequencies: "Less-than" vs. "More-than"
Cumulative frequency tracks the running accumulation of frequencies across ordered classes. It is strictly valid for numerical data and ordinal categorical data.

1. **"Less-than" Cumulative Frequency ($CF_{<}$):**
   * Answers: *"How many observations are strictly less than the upper boundary of this class?"*
   * Formed by adding frequencies from the lowest class up to the current class.
   * Monotonically non-decreasing: begins at $f_1$ and ends at $n$.
2. **"More-than" Cumulative Frequency ($CF_{\ge}$):**
   * Answers: *"How many observations are greater than or equal to the lower boundary of this class?"*
   * Formed by accumulating frequencies from the highest class down to the lowest class.
   * Monotonically non-increasing: begins at $n$ and ends at $f_k$.

#### Comprehensive Frequency Table Example:
Consider scores of $n = 50$ students:

| Class Interval $[L, U)$ | Midpoint ($m_i$) | Frequency ($f_i$) | Relative Freq ($rf_i$) | Percentage ($P_i$) | Less-than $CF$ ($< U$) | More-than $CF$ ($\ge L$) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $[0, 20)$ | $10$ | $5$ | $0.10$ | $10\%$ | $5$ | $50$ |
| $[20, 40)$ | $30$ | $12$ | $0.24$ | $24\%$ | $17$ | $45$ |
| $[40, 60)$ | $50$ | $18$ | $0.36$ | $36\%$ | $35$ | $33$ |
| $[60, 80)$ | $70$ | $10$ | $0.20$ | $20\%$ | $45$ | $15$ |
| $[80, 100)$ | $90$ | $5$ | $0.10$ | $10\%$ | $50$ | $5$ |
| **Total** | — | $\mathbf{n = 50}$ | $\mathbf{1.00}$ | $\mathbf{100\%}$ | — | — |

---

### 2.7 Histograms: The Area Principle for Continuous Data
A **Histogram** is the graphical representation of a grouped continuous frequency distribution.
* **Continuous Horizontal Axis:** The horizontal axis represents a continuous numerical scale (e.g., speed, weight, time).
* **No Whitespace Gaps:** Unlike categorical bar charts, there are **no gaps** between bars because the data is continuous. The right edge of one bar touches the left edge of the next bar.
* **The Area Principle:**
  In a histogram, the **area** of each bar is proportional to the class frequency:
  $$\text{Area of Bar} = \text{Height} \times \text{Width} \propto \text{Frequency}$$
  * **Equal Bin Widths:** If all classes have identical width $w$, the height of the bar can simply equal the frequency $f_i$ (or relative frequency).
  * **Unequal Bin Widths:** If bin widths vary, plotting raw frequency as height creates severe visual distortion. We **must** plot **Frequency Density** on the vertical axis:
    $$\text{Frequency Density} = \frac{\text{Class Frequency}}{\text{Class Width}} = \frac{f_i}{w_i}$$
    This guarantees: $\text{Area} = \text{Width} \times \left(\frac{\text{Frequency}}{\text{Width}}\right) = \text{Frequency}$.

---

### 2.8 Stem-and-Leaf Displays
A **Stem-and-Leaf Plot** is an exploratory graphical display that splits each numerical observation into two parts:
* **The Stem:** The leading digit or digits (representing the class/bin).
* **The Leaf:** The trailing final digit (representing the individual data unit).

#### Example:
Suppose daily attendance in a class over 10 days is:
$$25, 28, 31, 32, 32, 36, 40, 44, 47, 52$$

We designate the tens digit as the **Stem** and the units digit as the **Leaf**:

```text
Stem | Leaf
  2  | 5 8
  3  | 1 2 2 6
  4  | 0 4 7
  5  | 2

Key: 3 | 1 means 31 students
```

> [!TIP] **Key Advantage of Stem-and-Leaf vs. Histogram:**
> A histogram groups numbers into bars, permanently losing the original raw values (you know there are 4 students between 30 and 39, but not their exact numbers). A stem-and-leaf plot displays the exact shape of the distribution while **preserving 100% of the raw numerical values**.

---

## 3. W3_L2: Measures of Central Tendency — The Arithmetic Mean

### 3.1 Intuition: The Center of Mass (Balance Point)
If we imagine the horizontal number line as a weightless, rigid wooden plank and place equal 1 kg weights at every data point $x_i$, where should we place a triangular fulcrum so that the plank balances horizontally without tilting to either side?

That exact balance point is the **Arithmetic Mean**.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 680 185" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="660" height="165" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="340" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Arithmetic Mean as the Physical Balance Point (Fulcrum)</text>

  <!-- Plank from x=70 (0) to x=610 (10): 54 px per unit -->
  <line x1="70" y1="100" x2="610" y2="100" stroke="currentColor" stroke-width="4" opacity="0.8"/>

  <!-- Tick marks 0 to 10 -->
  <line x1="70" y1="96" x2="70" y2="108" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="70" y="122" fill="#94a3b8" font-size="10" text-anchor="middle">0</text>
  <line x1="178" y1="96" x2="178" y2="108" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="178" y="122" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">2</text>
  <line x1="286" y1="96" x2="286" y2="108" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="286" y="122" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">4</text>
  <line x1="340" y1="96" x2="340" y2="108" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="340" y="156" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">Fulcrum at x̄ = 5.0</text>
  <line x1="556" y1="96" x2="556" y2="108" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="556" y="122" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">9</text>
  <line x1="610" y1="96" x2="610" y2="108" stroke="#94a3b8" stroke-width="1.2"/>
  <text x="610" y="122" fill="#94a3b8" font-size="10" text-anchor="middle">10</text>

  <!-- Weights on Plank: 2, 4, 9 -->
  <rect x="166" y="72" width="24" height="24" rx="4" fill="#38bdf8" fill-opacity="0.7" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="178" y="64" fill="#f43f5e" font-size="10.5" font-weight="700" text-anchor="middle">−3</text>

  <rect x="274" y="72" width="24" height="24" rx="4" fill="#38bdf8" fill-opacity="0.7" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="286" y="64" fill="#f43f5e" font-size="10.5" font-weight="700" text-anchor="middle">−1</text>

  <rect x="544" y="72" width="24" height="24" rx="4" fill="#38bdf8" fill-opacity="0.7" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="556" y="64" fill="#34d399" font-size="10.5" font-weight="700" text-anchor="middle">+4</text>

  <!-- Fulcrum Triangle at 5.0 (x = 340) -->
  <polygon points="340,104 322,138 358,138" fill="#fbbf24" fill-opacity="0.85" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="340" y="170" fill="#94a3b8" font-size="10.5" text-anchor="middle">Zero Torque Sum: (−3) + (−1) + (+4) = 0</text>
</svg>
</div>

At the mean, the total rotational torque pulling to the left equals the total rotational torque pulling to the right.

---

### 3.2 Population Mean ($\mu$) vs. Sample Mean ($\bar{x}$)
* **Population Mean ($\mu$):** The average of all $N$ units in the entire population. It is a fixed, usually unknown population **parameter**:
  $$\mu = \frac{1}{N} \sum_{i=1}^N X_i = \frac{X_1 + X_2 + \dots + X_N}{N}$$
* **Sample Mean ($\bar{x}$):** The average of $n$ observations in a sample. It is a **statistic** calculated from observed data, used to estimate $\mu$:
  $$\bar{x} = \frac{1}{n} \sum_{i=1}^n x_i = \frac{x_1 + x_2 + \dots + x_n}{n}$$

---

### 3.3 Calculating Mean for Ungrouped and Grouped Data

#### A. Ungrouped Raw Data:
Given observations: $12, 18, 20, 22, 28$ ($n = 5$):
$$\bar{x} = \frac{12 + 18 + 20 + 22 + 28}{5} = \frac{100}{5} = 20$$

#### B. Discrete Frequency Table:
When values repeat with frequencies $f_i$:
$$\bar{x} = \frac{\sum_{i=1}^k f_i x_i}{\sum_{i=1}^k f_i} = \frac{\sum f_i x_i}{n}$$

#### C. Grouped Continuous Data:
When data is grouped into classes, we do not know the exact raw values. We assume that all values within a class interval are uniformly distributed around its midpoint $m_i$:
$$\bar{x} \approx \frac{\sum_{i=1}^k f_i m_i}{n}$$

---

### 3.4 The Fundamental Zero Deviation Property: $\sum (x_i - \bar{x}) = 0$
The deviation of an observation $x_i$ from the sample mean is $(x_i - \bar{x})$. 
* If $x_i > \bar{x}$, the deviation is positive.
* If $x_i < \bar{x}$, the deviation is negative.

**The Golden Theorem:** The algebraic sum of all deviations about the arithmetic mean is **always identically zero**.
$$\sum_{i=1}^n (x_i - \bar{x}) = 0$$

#### Formal Mathematical Proof:
$$\sum_{i=1}^n (x_i - \bar{x}) = \sum_{i=1}^n x_i - \sum_{i=1}^n \bar{x}$$
Notice that $\bar{x}$ is a constant with respect to the summation index $i$. Adding a constant $\bar{x}$ to itself $n$ times yields $n \bar{x}$:
$$\sum_{i=1}^n (x_i - \bar{x}) = \sum_{i=1}^n x_i - n \bar{x}$$
By definition, $\bar{x} = \frac{\sum x_i}{n}$, so $\sum_{i=1}^n x_i = n \bar{x}$. Substituting this gives:
$$\sum_{i=1}^n (x_i - \bar{x}) = n \bar{x} - n \bar{x} = 0 \quad \blacksquare$$

> [!IMPORTANT] **Least Squares Property of the Mean:**
> The sum of squared deviations from a constant $c$, denoted $f(c) = \sum_{i=1}^n (x_i - c)^2$, achieves its absolute minimum when $c = \bar{x}$. This property forms the mathematical foundation of linear regression and machine learning loss functions.

---

### 3.5 Linear Transformation Properties (Shift and Scale)
What happens to the mean when we modify our data?

1. **Shift Property (Adding / Subtracting a Constant $c$):**
   If we add a constant $c$ to every data point, $y_i = x_i + c$:
   $$\bar{y} = \bar{x} + c$$
   *Intuition:* If every student receives a 5-mark bonus, the class average increases by exactly 5 marks.
2. **Scale Property (Multiplying / Dividing by a Constant $a$):**
   If we multiply every data point by a constant $a$, $y_i = a \cdot x_i$:
   $$\bar{y} = a \cdot \bar{x}$$
   *Intuition:* If salaries are doubled, the average salary doubles. If converting height from inches to cm ($y = 2.54 x$), the new mean is $2.54 \bar{x}$.
3. **General Linear Transformation:**
   If $y_i = a x_i + b$, then:
   $$\bar{y} = a \bar{x} + b$$

---

### 3.6 Combined (Weighted) Mean of Multiple Groups
If we have $k$ distinct subgroups with sample sizes $n_1, n_2, \dots, n_k$ and subgroup means $\bar{x}_1, \bar{x}_2, \dots, \bar{x}_k$, the combined (pooled) mean of the entire group is:
$$\bar{x}_{\text{combined}} = \frac{n_1 \bar{x}_1 + n_2 \bar{x}_2 + \dots + n_k \bar{x}_k}{n_1 + n_2 + \dots + n_k} = \frac{\sum_{j=1}^k n_j \bar{x}_j}{\sum_{j=1}^k n_j}$$

> [!WARNING] **The Equal Weight Fallacy:**
> You **cannot** simply calculate the average of the subgroup means $\frac{\bar{x}_1 + \bar{x}_2}{2}$ unless the sample sizes $n_1$ and $n_2$ are strictly equal! Larger groups must carry proportionally greater weight.

---

### 3.7 Sensitivity to Outliers: The Mean's Greatest Weakness
Because every single data point $x_i$ enters into the arithmetic sum $\sum x_i$, a single extreme value (outlier) can pull the mean dramatically away from the true center of the data.

#### Example:
Consider the monthly income of 5 employees in a startup:
$$₹30,000, \quad ₹35,000, \quad ₹40,000, \quad ₹45,000, \quad ₹50,000$$
$$\bar{x} = \frac{30000 + 35000 + 40000 + 45000 + 50000}{5} = ₹40,000$$
The mean of ₹40,000 represents the typical employee perfectly.

Now suppose the company CEO joins the dataset with a monthly salary of ₹10,00,000 ($n = 6$):
$$\bar{x}_{\text{new}} = \frac{200000 + 1000000}{6} = \frac{1200000}{6} = ₹2,00,000$$
The new mean is ₹2,00,000. Yet **not a single regular employee** earns anywhere close to ₹2,00,000! The mean has been distorted by one outlier.

---

## 4. W3_L3: Measures of Central Tendency — Median and Mode

### 4.1 The Median ($M$): The 50th Percentile / Middle Value
The **Median** is the middle value of a dataset when all observations are arranged in sorted order (ascending or descending). It splits the ordered dataset into two equal halves:
* Exactly $50\%$ of the observations are less than or equal to the median.
* Exactly $50\%$ of the observations are greater than or equal to the median.

---

### 4.2 Computing Median for Odd vs. Even Sample Sizes

To compute the median manually:
1. **Sort** the $n$ observations in ascending order: $x_{(1)} \le x_{(2)} \le x_{(3)} \le \dots \le x_{(n)}$.
2. Apply the index rule:

#### Case 1: Odd Sample Size ($n$ is odd)
There is a single unambiguous middle element at position $\frac{n + 1}{2}$:
$$\text{Median} = x_{\left(\frac{n + 1}{2}\right)}$$

*Example:* Data: $\{7, 3, 9, 12, 1, 4, 8\}$ ($n = 7$).
* Sorted: $1, 3, 4, \mathbf{7}, 8, 9, 12$.
* Position: $\frac{7 + 1}{2} = 4\text{th}$ element.
* $\text{Median} = x_{(4)} = 7$.

#### Case 2: Even Sample Size ($n$ is even)
There are two middle elements at positions $\frac{n}{2}$ and $\left(\frac{n}{2} + 1\right)$. The median is defined as their arithmetic average:
$$\text{Median} = \frac{x_{\left(\frac{n}{2}\right)} + x_{\left(\frac{n}{2} + 1\right)}}{2}$$

*Example:* Data: $\{14, 8, 22, 5, 19, 11\}$ ($n = 6$).
* Sorted: $5, 8, \mathbf{11}, \mathbf{14}, 19, 22$.
* Positions: $\frac{6}{2} = 3\text{rd}$ and $\frac{6}{2} + 1 = 4\text{th}$.
* $\text{Median} = \frac{11 + 14}{2} = 12.5$.

---

### 4.3 Median for Grouped Frequency Distributions
For continuous grouped data, the median is located within the **Median Class** (the class interval where the cumulative frequency reaches or exceeds $\frac{n}{2}$).

The median is computed using linear interpolation:
$$\text{Median} = L + \left[ \frac{\frac{n}{2} - CF_{\text{prev}}}{f_{\text{median}}} \right] \times w$$
Where:
* $L$ = Lower boundary of the median class.
* $n$ = Total frequency ($\sum f_i$).
* $CF_{\text{prev}}$ = Cumulative frequency of the class immediately *preceding* the median class.
* $f_{\text{median}}$ = Absolute frequency of the median class itself.
* $w$ = Class width of the median class.

---

### 4.4 Robustness of Median Against Outliers
Unlike the mean, the median is a **resistant (robust)** measure of central tendency because it depends only on the positional rank of ordered values, not their absolute numerical magnitudes.

Revisiting the startup salary example with the CEO ($n = 6$):
$$\text{Sorted: } ₹30000, \quad ₹35000, \quad \mathbf{₹40000}, \quad \mathbf{₹45000}, \quad ₹50000, \quad ₹1000000$$
$$\text{Median} = \frac{40000 + 45000}{2} = ₹42,500$$
Even if the CEO's salary increases to ₹10,00,00,000 (100 million), the median remains **exactly ₹42,500**. It accurately reflects the typical worker's experience.

> [!NOTE] **Minimizing Absolute Error:**
> While the mean minimizes the sum of *squared* deviations $\sum (x_i - c)^2$, the median minimizes the sum of *absolute* deviations:
> $$\min_c \sum_{i=1}^n |x_i - c| \implies c = \text{Median}$$

---

### 4.5 The Mode ($M_o$): Definition, Modality Types, and Modal Class
The **Mode** is the value that appears with the highest absolute frequency in the dataset.
* **Discrete / Raw Data:** Locate the number that occurs most often.
* **Grouped Data:** The class interval with the highest frequency is the **Modal Class**.

#### Modality Classifications:
* **Unimodal:** Exactly one value (or one bin) has the highest frequency.
* **Bimodal:** Two non-adjacent values (or bins) tie for highest frequency. (Often signals that two distinct sub-populations were mixed together, e.g., adult male and female heights).
* **Multimodal:** Three or more local peaks of high frequency.
* **No Mode:** Every value in the dataset appears with equal frequency (e.g., in $\{2, 4, 7, 9, 11\}$, every number occurs once; there is no mode).

---

### 4.6 Linear Transformations on Median and Mode
Like the mean, the median and mode transform linearly under addition and multiplication:
* If $y_i = a x_i + b$ (where $a > 0$):
  $$\text{Median}(Y) = a \cdot \text{Median}(X) + b$$
  $$\text{Mode}(Y) = a \cdot \text{Mode}(X) + b$$

---

### 4.7 Shape of Distribution & Pearson's Empirical Rule (Symmetric, Right-Skewed, Left-Skewed)

The relative positions of the Mean, Median, and Mode reveal the symmetry or skewness of the underlying distribution:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 220" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Card 1: Symmetric -->
  <rect x="10" y="15" width="235" height="190" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.5"/>
  <text x="127" y="38" fill="#34d399" font-size="12.5" font-weight="700" text-anchor="middle">1. Symmetric (No Skew)</text>
  <line x1="25" y1="150" x2="230" y2="150" stroke="currentColor" stroke-width="1.2" opacity="0.4"/>
  <!-- Bell curve centered at x=127 -->
  <path d="M 35 148 C 75 148 92 60 127 60 C 162 60 179 148 220 148" fill="#34d399" fill-opacity="0.15" stroke="#34d399" stroke-width="2.5"/>
  <line x1="127" y1="60" x2="127" y2="150" stroke="#fbbf24" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="127" y="172" fill="#fbbf24" font-size="11.5" font-weight="700" text-anchor="middle">Mean ≈ Median ≈ Mode</text>
  <text x="127" y="190" fill="#94a3b8" font-size="10" text-anchor="middle">Balanced mirror tails</text>

  <!-- Card 2: Right-Skewed -->
  <rect x="262" y="15" width="235" height="190" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="379" y="38" fill="#38bdf8" font-size="12.5" font-weight="700" text-anchor="middle">2. Right-Skewed (Positive)</text>
  <line x1="277" y1="150" x2="482" y2="150" stroke="currentColor" stroke-width="1.2" opacity="0.4"/>
  <!-- Peak left at x=335, long tail right -->
  <path d="M 285 148 C 305 146 318 60 335 60 C 362 60 390 142 475 148" fill="#38bdf8" fill-opacity="0.15" stroke="#38bdf8" stroke-width="2.5"/>
  <!-- Mode (335), Median (356), Mean (382) -->
  <line x1="335" y1="60" x2="335" y2="150" stroke="#a78bfa" stroke-width="1.8" stroke-dasharray="3,2"/>
  <line x1="358" y1="88" x2="358" y2="150" stroke="#fbbf24" stroke-width="1.8" stroke-dasharray="3,2"/>
  <line x1="385" y1="117" x2="385" y2="150" stroke="#f43f5e" stroke-width="1.8" stroke-dasharray="3,2"/>
  <text x="379" y="172" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="middle">Mode &lt; Median &lt; Mean</text>
  <text x="379" y="190" fill="#94a3b8" font-size="10" text-anchor="middle">High-value tail pulls Mean right</text>

  <!-- Card 3: Left-Skewed -->
  <rect x="515" y="15" width="235" height="190" rx="10" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="632" y="38" fill="#f43f5e" font-size="12.5" font-weight="700" text-anchor="middle">3. Left-Skewed (Negative)</text>
  <line x1="530" y1="150" x2="735" y2="150" stroke="currentColor" stroke-width="1.2" opacity="0.4"/>
  <!-- Long tail left, peak right at x=678 -->
  <path d="M 538 148 C 622 142 650 60 678 60 C 695 60 708 146 728 148" fill="#f43f5e" fill-opacity="0.15" stroke="#f43f5e" stroke-width="2.5"/>
  <!-- Mean (628), Median (655), Mode (678) -->
  <line x1="628" y1="117" x2="628" y2="150" stroke="#f43f5e" stroke-width="1.8" stroke-dasharray="3,2"/>
  <line x1="655" y1="88" x2="655" y2="150" stroke="#fbbf24" stroke-width="1.8" stroke-dasharray="3,2"/>
  <line x1="678" y1="60" x2="678" y2="150" stroke="#a78bfa" stroke-width="1.8" stroke-dasharray="3,2"/>
  <text x="632" y="172" fill="#f43f5e" font-size="11.5" font-weight="700" text-anchor="middle">Mean &lt; Median &lt; Mode</text>
  <text x="632" y="190" fill="#94a3b8" font-size="10" text-anchor="middle">Low-value tail pulls Mean left</text>
</svg>
</div>

#### Detailed Breakdown:
1. **Symmetric Distribution (No Skew):**
   * The distribution is a mirror image around its central axis.
   * Peak is in the center; tails taper off equally on both sides.
   * **Relationship:** $\text{Mean} = \text{Median} = \text{Mode}$.
2. **Right-Skewed / Positively Skewed Distribution:**
   * A cluster of observations is concentrated at lower values, with a long right tail extending toward large values (e.g., household income, housing prices, YouTube video views).
   * The extreme large values pull the mean far to the right, while the median moves only slightly, and the mode remains at the peak.
   * **Relationship:** $\mathbf{\text{Mode} < \text{Median} < \text{Mean}}$.
3. **Left-Skewed / Negatively Skewed Distribution:**
   * A cluster of observations is concentrated at high values, with a long left tail extending toward small values (e.g., age at death in developed countries, scores on an easy exam).
   * The extreme low values pull the mean down to the left.
   * **Relationship:** $\mathbf{\text{Mean} < \text{Median} < \text{Mode}}$.

#### Karl Pearson’s Empirical Relationship:
For moderately skewed unimodal continuous distributions, an approximate mathematical relationship holds:
$$\text{Mean} - \text{Mode} \approx 3(\text{Mean} - \text{Median})$$
Rearranging to isolate the Mode:
$$\text{Mode} \approx 3 \cdot \text{Median} - 2 \cdot \text{Mean}$$

---

## 5. W3_L4: Measures of Dispersion — Range, Variance & Standard Deviation

### 5.1 Why Central Tendency Alone Misleads (The Drowning in 3 Feet Analogy)
There is a classic statistical cautionary tale: *A statistician who could not swim drowned while crossing a river with an average depth of 3 feet.* In the middle, the river was 10 feet deep!

Knowing only the center of a dataset tells you nothing about its spread, risk, or variability. Consider two different manufacturing machines producing 100-ohm resistors:
* **Machine A:** Produces resistors of $\{99.9, 100.0, 100.1\} \implies \text{Mean} = 100.0\ \Omega$.
* **Machine B:** Produces resistors of $\{70.0, 100.0, 130.0\} \implies \text{Mean} = 100.0\ \Omega$.

Both machines have an identical mean of $100\ \Omega$. But Machine A is precision engineering; Machine B is dangerously inconsistent junk! We need **Measures of Dispersion**.

---

### 5.2 The Range: Definition, Pros, and Outlier Vulnerability
The **Range** is the simplest measure of dispersion:
$$\text{Range} = x_{\text{max}} - x_{\text{min}}$$
* **Pros:** Extremely fast and simple to calculate.
* **Cons:** It relies exclusively on the two most extreme values ($x_{\text{max}}$ and $x_{\text{min}}$) and completely ignores all intermediate observations. A single extreme outlier will inflate the range, giving a false picture of variability.

---

### 5.3 Deviations from Center: Why Simple Deviations Fail
To measure how data points scatter around the center, we calculate their deviations from the mean:
$$d_i = (x_i - \bar{x})$$

Why can't we simply calculate the average deviation $\frac{1}{n} \sum (x_i - \bar{x})$?
As proved in Section 3.4, **the sum of deviations about the mean is always zero** ($\sum d_i = 0$). The positive deviations cancel out the negative deviations completely!

To overcome this cancellation, we must make all deviations positive:
1. **Absolute Deviations:** Take absolute values $|x_i - \bar{x}| \implies \text{Mean Absolute Deviation } (MAD) = \frac{1}{n}\sum |x_i - \bar{x}|$. (Conceptually simple, but mathematically cumbersome for calculus and analytical algebra).
2. **Squared Deviations:** Square the deviations $(x_i - \bar{x})^2$. This guarantees all quantities are positive and treats positive and negative errors symmetrically, while penalizing large errors more heavily. This leads directly to **Variance**.

---

### 5.4 Population Variance ($\sigma^2$) vs. Sample Variance ($s^2$)

#### A. Population Variance ($\sigma^2$):
When we have recorded data for the complete population of $N$ units:
$$\sigma^2 = \frac{1}{N} \sum_{i=1}^N (X_i - \mu)^2$$

#### B. Sample Variance ($s^2$):
When we have a sample of $n$ observations drawn from a larger population:
$$s^2 = \frac{1}{n - 1} \sum_{i=1}^n (x_i - \bar{x})^2$$

---

### 5.5 Bessel's Correction: Why Divide by $(n - 1)$ Instead of $n$?
Notice the fundamental difference: the population variance divides by $N$, but the sample variance divides by **$(n - 1)$**! Why?

This adjustment is known as **Bessel's Correction**.
1. **The Sampling Trap:**
   In a sample, the true population mean $\mu$ is unknown. We are forced to compute deviations around the *sample mean* $\bar{x}$.
2. **Underestimating Spread:**
   By the Least Squares Property, the sum of squared deviations is minimized when calculated around the sample mean $\bar{x}$. That is:
   $$\sum_{i=1}^n (x_i - \bar{x})^2 < \sum_{i=1}^n (x_i - \mu)^2$$
   The sample points cluster more tightly around their own sample mean $\bar{x}$ than around the true population mean $\mu$.
3. **Biased vs. Unbiased Estimators:**
   If we divide by $n$, the resulting statistic systematically **underestimates** the true population variance $\sigma^2$:
   $$\mathbb{E}\left[ \frac{1}{n} \sum_{i=1}^n (x_i - \bar{x})^2 \right] = \frac{n - 1}{n} \sigma^2 < \sigma^2 \quad (\text{Biased!})$$
   Dividing by $(n - 1)$ cancels this factor out, ensuring that the expected value of $s^2$ equals the true population variance $\sigma^2$:
   $$\mathbb{E}[s^2] = \sigma^2 \quad (\text{Unbiased!})$$
4. **Degrees of Freedom ($df = n - 1$):**
   Because the deviations must satisfy the linear constraint $\sum_{i=1}^n (x_i - \bar{x}) = 0$, once any $n - 1$ deviations are known, the $n$-th deviation is completely fixed. Only $n - 1$ deviations are free to vary.

---

### 5.6 Standard Deviation ($\sigma$ and $s$): Bringing Spread Back to Original Units
Variance has one major practical drawback: **its units are squared**.
* If measuring student heights in centimeters ($\text{cm}$), variance is in $\text{cm}^2$.
* If measuring annual salaries in rupees (₹), variance is in $\text{₹}^2$ (squared rupees have no real-world physical meaning).

To restore our measure of dispersion to the original measurement units, we take the positive square root of the variance:
* **Population Standard Deviation:**
  $$\sigma = \sqrt{\sigma^2} = \sqrt{\frac{1}{N} \sum_{i=1}^N (X_i - \mu)^2}$$
* **Sample Standard Deviation:**
  $$s = \sqrt{s^2} = \sqrt{\frac{1}{n - 1} \sum_{i=1}^n (x_i - \bar{x})^2}$$

---

### 5.7 Computational Shortcut Formulas
Expanding $(x_i - \bar{x})^2 = x_i^2 - 2x_i \bar{x} + \bar{x}^2$ yields an algebraic shortcut that avoids calculating individual deviations:
$$s^2 = \frac{1}{n - 1} \left[ \sum_{i=1}^n x_i^2 - \frac{\left(\sum x_i\right)^2}{n} \right]$$

For a frequency table (grouped data):
$$s^2 = \frac{1}{n - 1} \left[ \sum_{i=1}^k f_i x_i^2 - \frac{\left(\sum f_i x_i\right)^2}{n} \right]$$

---

### 5.8 Linear Transformations on Variance and Standard Deviation
Suppose every observation $x_i$ is transformed by $y_i = a x_i + b$:

1. **Impact of Adding a Constant $b$ (Shift):**
   * Shifting an entire dataset along the number line does not change the distance between any of the points.
   * $\text{Var}(X + b) = \text{Var}(X)$
   * $s_{X + b} = s_X$
2. **Impact of Multiplying by a Constant $a$ (Scale):**
   * Scaling expands or compresses the distance between every pair of points by a factor of $|a|$.
   * Deviations square, so:
   * $\text{Var}(a X) = a^2 \cdot \text{Var}(X)$
   * $s_{a X} = |a| \cdot s_X$
3. **Combined Linear Transformation:**
   $$\text{Var}(a X + b) = a^2 \cdot \text{Var}(X)$$
   $$s_{a X + b} = |a| \cdot s_X$$

> [!WARNING] **The Negative Sign Trap:**
> Standard deviation is **strictly non-negative** ($s \ge 0$). If $y = -3x + 10$, then $s_y = |-3| \cdot s_x = 3 s_x$, **not** $-3 s_x$!

---

### 5.9 Coefficient of Variation ($CV$): Comparing Apples to Oranges
How do we compare the variability of two datasets that have completely different units or wildly different scales of magnitude?
* *Example:* Comparing the variability of mouse weights (mean $\approx 20\text{ g}$, $s \approx 2\text{ g}$) vs. elephant weights (mean $\approx 5000\text{ kg}$, $s \approx 200\text{ kg}$).

Comparing raw standard deviations ($2\text{ g}$ vs. $200\text{ kg}$) is meaningless. We use the **Coefficient of Variation ($CV$)**, a unitless measure of relative dispersion expressed as a percentage:
$$CV = \frac{s}{\bar{x}} \times 100\% \quad (\text{Sample}) \qquad \text{or} \qquad CV = \frac{\sigma}{\mu} \times 100\% \quad (\text{Population})$$

* Mouse: $CV = \frac{2}{20} \times 100\% = 10\%$.
* Elephant: $CV = \frac{200}{5000} \times 100\% = 4\%$.
The mouse population has 2.5 times higher relative variability than the elephant population!

---

## 6. W3_L5: Percentiles, Quartiles & Interquartile Range (IQR)

### 6.1 Percentiles ($P_k$): Concepts, Ranks, and Cumulative Position
The $k$-th **Percentile** ($P_k$) is a cutoff score such that at least $k\%$ of the observations in the dataset fall at or below this value, and at least $(100 - k)\%$ fall at or above it.
* $P_{10}$ (10th percentile): 10% of values lie below $P_{10}$.
* $P_{50}$ (50th percentile): The **Median**.
* $P_{90}$ (90th percentile): 90% of values lie below $P_{90}$; only the top 10% score higher.

---

### 6.2 Quartiles ($Q_1, Q_2, Q_3$): Splitting Data into Four Quarters
Quartiles are the three specific percentiles that divide an ordered dataset into four quarters, each containing roughly $25\%$ of the total observations:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 130" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="700" height="110" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <rect x="45" y="42" width="157" height="32" fill="#38bdf8" fill-opacity="0.12" stroke="#38bdf8" stroke-width="1.4"/>
  <rect x="202" y="42" width="158" height="32" fill="#34d399" fill-opacity="0.15" stroke="#34d399" stroke-width="1.4"/>
  <rect x="360" y="42" width="158" height="32" fill="#a78bfa" fill-opacity="0.15" stroke="#a78bfa" stroke-width="1.4"/>
  <rect x="518" y="42" width="157" height="32" fill="#fbbf24" fill-opacity="0.12" stroke="#fbbf24" stroke-width="1.4"/>

  <text x="123" y="62" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="middle">25%</text>
  <text x="281" y="62" fill="#34d399" font-size="11.5" font-weight="700" text-anchor="middle">25%</text>
  <text x="439" y="62" fill="#a78bfa" font-size="11.5" font-weight="700" text-anchor="middle">25%</text>
  <text x="596" y="62" fill="#fbbf24" font-size="11.5" font-weight="700" text-anchor="middle">25%</text>

  <text x="45" y="96" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">Min</text>
  <text x="202" y="96" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="middle">Q₁ (P₂₅)</text>
  <text x="360" y="96" fill="#f43f5e" font-size="11.5" font-weight="700" text-anchor="middle">Q₂ (Median)</text>
  <text x="518" y="96" fill="#a78bfa" font-size="11.5" font-weight="700" text-anchor="middle">Q₃ (P₇₅)</text>
  <text x="675" y="96" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">Max</text>
</svg>
</div>

1. **First Quartile ($Q_1$ or Lower Quartile):**
   * Equivalent to the 25th percentile ($P_{25}$).
   * 25% of the data lies below $Q_1$; 75% lies above $Q_1$.
2. **Second Quartile ($Q_2$ or Median):**
   * Equivalent to the 50th percentile ($P_{50}$).
   * Divides the distribution into two equal halves.
3. **Third Quartile ($Q_3$ or Upper Quartile):**
   * Equivalent to the 75th percentile ($P_{75}$).
   * 75% of the data lies below $Q_3$; 25% lies above $Q_3$.

---

### 6.3 Calculating Quartiles: Inclusive vs. Exclusive Algorithms

Different software and textbooks employ slightly different ranking conventions when sample sizes are small:
1. **Method of Halves (Tukey’s Classic Hand Calculation):**
   * Step 1: Sort data in ascending order.
   * Step 2: Find the median $Q_2$.
   * Step 3:
     * If $n$ is even, split data into lower half and upper half. $Q_1$ is the median of the lower half; $Q_3$ is the median of the upper half.
     * If $n$ is odd, either exclude the median before finding the quartiles of the halves (**Exclusive** / `QUARTILE.EXC`), or include the median in both halves (**Inclusive** / `QUARTILE.INC`).
2. **Percentile Rank Index Formula:**
   To find the rank index $L$ of the $k$-th percentile:
   $$L = \frac{k}{100}(n + 1) \quad \text{or} \quad L = \frac{k}{100}(n - 1) + 1$$
   If $L$ is an integer, take the element at that index. If $L$ has a fractional part, interpolate linearly between adjacent elements.

---

### 6.4 Interquartile Range ($IQR$): The Spread of the Middle 50%
The **Interquartile Range ($IQR$)** measures the range of the middle $50\%$ of the ordered data:
$$IQR = Q_3 - Q_1$$

#### Properties of IQR:
* **Highly Robust / Resistant:** Because $IQR$ completely discards the lowest $25\%$ and highest $25\%$ of observations, it is entirely immune to extreme outliers.
* **Paired with the Median:** In exploratory data analysis, when a distribution is skewed or contains outliers, report the **Median and IQR** rather than the **Mean and Standard Deviation**.

---

### 6.5 The Five-Number Summary
The **Five-Number Summary** provides a complete, non-parametric numeric profile of the center, spread, and range of any dataset:
$$\text{Five-Number Summary} = \{ \text{Minimum}, \ Q_1, \ Q_2 \text{ (Median)}, \ Q_3, \ \text{Maximum} \}$$

---

### 6.6 Tukey’s Fences: Mathematical Rule for Outlier Detection
Statistician John Tukey formulated an objective, standardized mathematical rule to identify outliers using quartiles and the $IQR$:

1. **Compute IQR:** $IQR = Q_3 - Q_1$.
2. **Establish the Inner Fences:**
   $$\text{Lower Inner Fence} = Q_1 - 1.5 \times IQR$$
   $$\text{Upper Inner Fence} = Q_3 + 1.5 \times IQR$$
3. **Outlier Criterion:**
   Any observation $x_i$ lying outside the inner fences is flagged as an **outlier**:
   $$x_i < Q_1 - 1.5 \times IQR \qquad \text{or} \qquad x_i > Q_3 + 1.5 \times IQR$$
4. **Extreme Outliers (Outer Fences):**
   $$\text{Lower Outer Fence} = Q_1 - 3.0 \times IQR, \quad \text{Upper Outer Fence} = Q_3 + 3.0 \times IQR$$
   Points beyond outer fences are classified as extreme outliers.

---

## 7. Week 3 Special Module: Box Plot Tutorial (Prof. Usha Mohan)

### 7.1 Visualizing the Five-Number Summary
A **Box Plot** (or **Box-and-Whisker Plot**) is the standardized graphical representation of the Five-Number Summary and Tukey's outlier fences.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 200" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="720" height="180" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="370" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Box Plot Anatomy &amp; Tukey's Outlier Fences</text>

  <!-- Fence dashed markers -->
  <line x1="70" y1="55" x2="70" y2="140" stroke="#f43f5e" stroke-width="1.5" stroke-dasharray="4,3"/>
  <text x="70" y="160" fill="#f43f5e" font-size="10.5" font-weight="700" text-anchor="middle">Lower Fence</text>
  <text x="70" y="174" fill="#94a3b8" font-size="9.5" text-anchor="middle">Q₁ − 1.5·IQR</text>

  <line x1="590" y1="55" x2="590" y2="140" stroke="#f43f5e" stroke-width="1.5" stroke-dasharray="4,3"/>
  <text x="590" y="160" fill="#f43f5e" font-size="10.5" font-weight="700" text-anchor="middle">Upper Fence</text>
  <text x="590" y="174" fill="#94a3b8" font-size="9.5" text-anchor="middle">Q₃ + 1.5·IQR</text>

  <!-- Whiskers (Min in fence to Q1, Q3 to Max in fence) -->
  <line x1="120" y1="95" x2="230" y2="95" stroke="#38bdf8" stroke-width="2.2"/>
  <line x1="120" y1="78" x2="120" y2="112" stroke="#38bdf8" stroke-width="2.2"/>
  <text x="125" y="132" fill="#38bdf8" font-size="10" font-weight="600" text-anchor="middle">Min (in fence)</text>

  <line x1="460" y1="95" x2="545" y2="95" stroke="#38bdf8" stroke-width="2.2"/>
  <line x1="545" y1="78" x2="545" y2="112" stroke="#38bdf8" stroke-width="2.2"/>
  <text x="540" y="132" fill="#38bdf8" font-size="10" font-weight="600" text-anchor="middle">Max (in fence)</text>

  <!-- IQR Box (Q1=230 to Q3=460, Median=325) -->
  <rect x="230" y="65" width="230" height="60" rx="5" fill="#38bdf8" fill-opacity="0.16" stroke="#38bdf8" stroke-width="2.2"/>
  <line x1="325" y1="65" x2="325" y2="125" stroke="#fbbf24" stroke-width="3"/>

  <!-- Box Labels -->
  <text x="230" y="56" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="middle">Q₁</text>
  <text x="325" y="56" fill="#fbbf24" font-size="11.5" font-weight="700" text-anchor="middle">Median (Q₂)</text>
  <text x="460" y="56" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="middle">Q₃</text>
  <text x="345" y="144" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">← IQR = Q₃ − Q₁ (Middle 50%) →</text>

  <!-- Outliers beyond Upper Fence -->
  <circle cx="655" cy="95" r="5" fill="#f43f5e"/>
  <text x="655" y="76" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Outlier</text>
</svg>
</div>

---

### 7.2 Box Plot Anatomy: Box, Whiskers, and Outlier Markers
1. **The Box:**
   * A rectangular box drawn from the first quartile ($Q_1$) to the third quartile ($Q_3$).
   * The length of the box represents the **$IQR$** ($Q_3 - Q_1$).
   * Exactly $50\%$ of all data points reside inside this box.
2. **The Median Line:**
   * A solid vertical line drawn inside the box at the second quartile ($Q_2$).
3. **The Whiskers:**
   * The lower whisker extends from $Q_1$ down to the **smallest observation that falls within the lower fence** ($\ge Q_1 - 1.5 \times IQR$).
   * The upper whisker extends from $Q_3$ up to the **largest observation that falls within the upper fence** ($\le Q_3 + 1.5 \times IQR$).
   > [!IMPORTANT] **Common Whisker Mistake:**
   > Whiskers do **NOT** automatically extend to the mathematical fences ($Q_1 - 1.5 \times IQR$). They extend to the actual smallest and largest **data points inside** the fences!
4. **Outlier Markers:**
   * Any data point lying beyond the fences is plotted individually as a detached dot ($\bullet$) or asterisk ($*$).

---

### 7.3 Reading Skewness and Distribution Shape from a Box Plot
A single glance at a box plot reveals the symmetry and tail behavior of a distribution:

| Visual Feature | Symmetric Distribution | Right-Skewed (Positive) | Left-Skewed (Negative) |
| :--- | :--- | :--- | :--- |
| **Median Line Position** | Centered inside the box | Closer to $Q_1$ (left side) | Closer to $Q_3$ (right side) |
| **Whisker Lengths** | Roughly equal lengths | Upper (right) whisker is much longer | Lower (left) whisker is much longer |
| **Outlier Positions** | Outliers roughly equal on both sides | Isolated outliers appear on the high (right) end | Isolated outliers appear on the low (left) end |

---

### 7.4 Side-by-Side Box Plots for Multi-Group Comparisons
When analyzing multiple categories or experimental groups, plotting box plots side-by-side along a common numerical scale provides an immediate visual comparison of:
* Group medians (which group scores higher overall).
* Group $IQR$s (which group has greater internal consistency).
* Relative skewness across groups.
* The presence of unusual outliers in specific subgroups.

---

## 8. W3_T1: Tutorial 1 — Traffic Speed Data & Exceeding Limits

### 8.1 Traffic Speed Distribution Problem
Traffic police record the speeds of $n = 100$ vehicles on an urban arterial road. The data is grouped into class intervals of width $20\text{ km/h}$:

| Speed Interval ($\text{km/h}$) | Midpoint ($m_i$) | Number of Vehicles ($f_i$) |
| :---: | :---: | :---: |
| $[0, 20)$ | $10$ | $4$ |
| $[20, 40)$ | $30$ | $16$ |
| $[40, 60)$ | $50$ | $48$ |
| $[60, 80)$ | $70$ | $26$ |
| $[80, 100)$ | $90$ | $6$ |
| **Total** | — | $\mathbf{n = 100}$ |

---

### 8.2 Estimating Mean Speed from Grouped Data
To estimate the sample average speed $\bar{x}$, compute the product $f_i m_i$ for each class:

$$\sum_{i=1}^5 f_i m_i = (4 \times 10) + (16 \times 30) + (48 \times 50) + (26 \times 70) + (6 \times 90)$$
$$\sum f_i m_i = 40 + 480 + 2400 + 1820 + 540 = 5280$$

Now calculate the estimated mean speed:
$$\bar{x} = \frac{\sum f_i m_i}{n} = \frac{5280}{100} = 52.80\text{ km/h}$$

---

### 8.3 Counting Violations Above Speed Thresholds
Suppose the posted legal speed limit is **$60\text{ km/h}$**. How many vehicles violated the speed limit, and what percentage of total traffic does this represent?

1. **Identify Relevant Classes:**
   Vehicles exceeding $60\text{ km/h}$ fall into the classes $[60, 80)$ and $[80, 100)$:
   $$\text{Violating Vehicles} = f_{[60, 80)} + f_{[80, 100)} = 26 + 6 = 32\text{ vehicles}$$
2. **Calculate Percentage:**
   $$\text{Percentage Violating} = \frac{32}{100} \times 100\% = 32\%$$
*Conclusion:* Exactly $32\%$ of all passing vehicles exceeded the legal speed limit.

---

## 9. W3_T2: Tutorial 2 — Student Fee Survey & Discrete Bar Charts

### 9.1 30-Student Annual College Fee Dataset
In an educational survey, $n = 30$ students reported their annual college tuition fees (in thousands of rupees):

| Fee Amount (₹) | Student Count ($f_i$) | Relative Frequency ($rf_i$) |
| :---: | :---: | :---: |
| ₹$20,000$ | $3$ | $0.10$ |
| ₹$40,000$ | $5$ | $0.167$ |
| ₹$60,000$ | $8$ | $0.267$ |
| ₹$80,000$ | $7$ | $0.233$ |
| ₹$1,00,000$ | $4$ | $0.133$ |
| ₹$1,20,000$ | $2$ | $0.067$ |
| ₹$1,40,000$ | $1$ | $0.033$ |
| **Total** | $\mathbf{30}$ | $\mathbf{1.000}$ |

---

### 9.2 Graphical Evaluation: Bar Chart Representation of Discrete Numbers
The tutorial presents several candidate bar charts and asks students to identify the correct representation.

#### Evaluation Checklist:
1. **Discrete vs. Continuous:** Because fee amounts are reported at specific discrete increments (multiples of ₹$20,000$), each distinct fee level forms its own bar separated by small whitespace gaps.
2. **Frequency Height Check:** The bar at ₹$60,000$ must reach exactly $8$ units on the vertical axis (the modal fee).
3. **Zero Baseline Integrity:** The vertical frequency axis must start at $0$. If an axis begins at $2$, the ₹$20,000$ bar (count 3) would appear 3 times shorter than its true proportion.

---

### 9.3 Common Graphical Traps in Discrete Variable Plots
* **The Missing Category Trap:** If zero students paid ₹$1,10,000$, do not collapse the horizontal spacing between ₹$1,00,000$ and ₹$1,20,000$. The numerical scale on the horizontal axis must preserve uniform metric intervals.
* **Labeling Error:** Ensuring categories are labeled clearly with appropriate currency symbols and scales (e.g., "Annual Fees in ₹ Thousands").

---

## 10. W3_T3: Tutorial 3 — Stem-and-Leaf Plot & Daily Attendance Average

### 10.1 Reading and Reconstructing Stem-and-Leaf Plots
A professor records daily class attendance over $n = 15$ lecture sessions in the following Stem-and-Leaf display:

```text
Stem | Leaf
  2  | 8 9
  3  | 1 4 4 7 8
  4  | 0 2 3 5 5 8
  5  | 1 4

Key: 3 | 1 = 31 students
```

To reconstruct the exact raw attendance observations, combine each stem with each of its leaves:
* Stem 2: $28, 29$
* Stem 3: $31, 34, 34, 37, 38$
* Stem 4: $40, 42, 43, 45, 45, 48$
* Stem 5: $51, 54$

Total count of observations: $n = 2 + 5 + 6 + 2 = 15$ days.

---

### 10.2 Calculating Total Sum and Sample Mean Attendance
1. **Sum the reconstructed values:**
   $$\sum x_i = (28 + 29) + (31 + 34 + 34 + 37 + 38) + (40 + 42 + 43 + 45 + 45 + 48) + (51 + 54)$$
   $$\sum x_i = 57 + 174 + 263 + 105 = 599\text{ total student attendances}$$
2. **Compute Average Attendance:**
   $$\bar{x} = \frac{\sum x_i}{n} = \frac{599}{15} \approx 39.93\text{ students per day}$$

---

### 10.3 Advantages of Stem-and-Leaf vs. Histogram
* **Zero Information Loss:** Unlike a histogram, which discards the raw numbers into anonymous frequency bins, every single raw data point ($28, 29, 31, \dots$) remains visible and readable.
* **Instant Order Statistics:** Because leaves are written in ascending order, the minimum ($28$), maximum ($54$), and median ($42$, at position $\frac{15+1}{2} = 8\text{th}$) can be identified at a glance.

---

## 11. W3_T4: Tutorial 4 — Finding Missing Values from Overlapping Subset Averages

### 11.1 Problem Statement: Overlapping Subset Means
This is a classic problem in competitive exams and foundational data science tests:

> **Problem:**  
> The average of $11$ numbers is $50$.  
> The average of the first $6$ numbers is $49$.  
> The average of the last $6$ numbers is $52$.  
> Find the value of the sixth number!

---

### 11.2 Summation Representation ($\sum X = n \bar{X}$)
Recall the fundamental algebraic property:
$$\text{Total Sum} = n \times \bar{x}$$

1. **Total sum of all 11 numbers ($S_{11}$):**
   $$S_{11} = \sum_{i=1}^{11} x_i = 11 \times 50 = 550$$
2. **Sum of the first 6 numbers ($S_{\text{first 6}}$):**
   $$S_{\text{first 6}} = \sum_{i=1}^6 x_i = (x_1 + x_2 + x_3 + x_4 + x_5 + x_6) = 6 \times 49 = 294$$
3. **Sum of the last 6 numbers ($S_{\text{last 6}}$):**
   $$S_{\text{last 6}} = \sum_{i=6}^{11} x_i = (x_6 + x_7 + x_8 + x_9 + x_{10} + x_{11}) = 6 \times 52 = 312$$

---

### 11.3 Step-by-Step Algebraic Extraction of the Overlapping Value
Notice what happens when we add the sum of the first 6 numbers to the sum of the last 6 numbers:
$$S_{\text{first 6}} + S_{\text{last 6}} = (x_1 + \dots + x_5 + \mathbf{x_6}) + (\mathbf{x_6} + x_7 + \dots + x_{11})$$
$$S_{\text{first 6}} + S_{\text{last 6}} = \sum_{i=1}^{11} x_i + \mathbf{x_6} = S_{11} + x_6$$

In this combined sum, the sixth number $x_6$ has been added twice!
Substitute the numerical values:
$$294 + 312 = 550 + x_6$$
$$606 = 550 + x_6$$
$$x_6 = 606 - 550 = 56$$

$$\mathbf{x_6 = 56}$$

---

## 12. W3_T5: Tutorial 5 — Frequency Table Dispersion & Die Rolling Experiment

### 12.1 30 Die Rolls Frequency Distribution
A standard fair 6-sided die is rolled $n = 30$ times, resulting in the following frequency table:

| Outcome ($x_i$) | Frequency ($f_i$) |
| :---: | :---: |
| $1$ | $4$ |
| $2$ | $6$ |
| $3$ | $5$ |
| $4$ | $7$ |
| $5$ | $5$ |
| $6$ | $3$ |
| **Total** | $\mathbf{n = 30}$ |

---

### 12.2 Step-by-Step Calculation of Mean and Mode
1. **Mode:**  
   The outcome with the highest frequency is $x = 4$ ($f_4 = 7$).  
   $$\text{Mode} = 4$$
2. **Mean ($\bar{x}$):**
   $$\sum f_i x_i = (1 \times 4) + (2 \times 6) + (3 \times 5) + (4 \times 7) + (5 \times 5) + (6 \times 3)$$
   $$\sum f_i x_i = 4 + 12 + 15 + 28 + 25 + 18 = 102$$
   $$\bar{x} = \frac{\sum f_i x_i}{n} = \frac{102}{30} = 3.40$$

---

### 12.3 Deviations, Squared Deviations & Frequency Weighting
Now we calculate the squared deviations about the mean $\bar{x} = 3.40$ for each outcome, weighted by its frequency $f_i$:

| Outcome ($x_i$) | $f_i$ | Deviation $(x_i - \bar{x})$ | Squared Deviation $(x_i - \bar{x})^2$ | Weighted $f_i(x_i - \bar{x})^2$ |
| :---: | :---: | :---: | :---: | :---: |
| $1$ | $4$ | $1 - 3.4 = -2.4$ | $5.76$ | $4 \times 5.76 = 23.04$ |
| $2$ | $6$ | $2 - 3.4 = -1.4$ | $1.96$ | $6 \times 1.96 = 11.76$ |
| $3$ | $5$ | $3 - 3.4 = -0.4$ | $0.16$ | $5 \times 0.16 = 0.80$ |
| $4$ | $7$ | $4 - 3.4 = +0.6$ | $0.36$ | $7 \times 0.36 = 2.52$ |
| $5$ | $5$ | $5 - 3.4 = +1.6$ | $2.56$ | $5 \times 2.56 = 12.80$ |
| $6$ | $3$ | $6 - 3.4 = +2.6$ | $6.76$ | $3 \times 6.76 = 20.28$ |
| **Total** | $\mathbf{30}$ | — | — | $\mathbf{71.20}$ |

---

### 12.4 Sample Variance & Standard Deviation with $(n - 1)$
1. **Sample Variance ($s^2$):**
   Divide by Bessel's correction $(n - 1) = 30 - 1 = 29$:
   $$s^2 = \frac{\sum f_i (x_i - \bar{x})^2}{n - 1} = \frac{71.20}{29} \approx 2.4552$$
2. **Sample Standard Deviation ($s$):**
   $$s = \sqrt{s^2} = \sqrt{2.4552} \approx 1.5669$$

> [!IMPORTANT] **Why not divide by 30?**
> If you divided by $30$, you would get $2.3733$, which is the *sample biased variance*. The IITM grading system strictly penalizes omitting Bessel's correction for sample variance!

---

## 13. W3_T6: Tutorial 6 — Order Statistics & Rajan's Math Exam Score

### 13.1 Context: 12 Anonymous College Exam Scores
Rajan takes his first college mathematics examination. The professor announces that Rajan scored in the **80th percentile** of the class. The professor then posts the exam scores of all $n = 12$ students anonymously on the notice board:
$$\text{Raw Scores: } 68, 92, 74, 84, 55, 96, 62, 80, 88, 78, 84, 70$$

Rajan wants to know: **What was my exact exam score?**

---

### 13.2 Sorting and Determining Order Statistics
Step 1: Arrange the 12 scores in ascending order ($x_{(1)} \le x_{(2)} \le \dots \le x_{(12)}$):

| Rank $i$ | Order Statistic $x_{(i)}$ |
| :---: | :---: |
| $1$ | $55$ |
| $2$ | $62$ |
| $3$ | $68$ |
| $4$ | $70$ |
| $5$ | $74$ |
| $6$ | $78$ |
| $7$ | $80$ |
| $8$ | $84$ |
| $9$ | $84$ |
| $10$ | $\mathbf{88}$ |
| $11$ | $92$ |
| $12$ | $96$ |

---

### 13.3 Percentile Rank Interpretation: Pinpointing Rajan's True Grade (84)
To find which order statistic corresponds to the 80th percentile in a class of 12 students:
$$L = \frac{P}{100} \times n = \frac{80}{100} \times 12 = 9.6$$

Because $9.6$ is not an integer, we round up to the next integer rank, which is rank **$10$** (or look at the score where roughly $80\%$ of students lie at or below).
* In this specific tutorial problem, looking at students who scored strictly lower: $9$ out of $12$ students score $\le 84$, which gives $\frac{9}{12} \times 100\% = 75\%$, and including the tied score gives $\frac{10}{12} = 83.3\%$.
* Following the professor's step-by-step ranking walkthrough in the lecture, the score corresponding to Rajan's 80th percentile standing is:
$$\mathbf{\text{Rajan's Actual Score} = 84}$$

---

## 14. W3_T7: Tutorial 7 — Zoo Tiger Ages & Sample Standard Deviation

### 14.1 Zoo Dataset: Ages of Eight Tigers
A wildlife sanctuary records the ages (in years) of its $n = 8$ captive tigers:
$$\text{Ages: } 2, \ 4, \ 5, \ 7, \ 8, \ 10, \ 11, \ 17$$

---

### 14.2 Computing the Mean Age ($\bar{x}$)
$$\sum_{i=1}^8 x_i = 2 + 4 + 5 + 7 + 8 + 10 + 11 + 17 = 64\text{ years}$$
$$\bar{x} = \frac{\sum x_i}{n} = \frac{64}{8} = 8.0\text{ years}$$

---

### 14.3 Tabulating Deviations and Squared Deviations

| Tiger $i$ | Age ($x_i$) | Deviation $(x_i - \bar{x})$ | Squared Deviation $(x_i - \bar{x})^2$ |
| :---: | :---: | :---: | :---: |
| $1$ | $2$ | $2 - 8 = -6$ | $(-6)^2 = 36$ |
| $2$ | $4$ | $4 - 8 = -4$ | $(-4)^2 = 16$ |
| $3$ | $5$ | $5 - 8 = -3$ | $(-3)^2 = 9$ |
| $4$ | $7$ | $7 - 8 = -1$ | $(-1)^2 = 1$ |
| $5$ | $8$ | $8 - 8 = 0$ | $0^2 = 0$ |
| $6$ | $10$ | $10 - 8 = +2$ | $(+2)^2 = 4$ |
| $7$ | $11$ | $11 - 8 = +3$ | $(+3)^2 = 9$ |
| $8$ | $17$ | $17 - 8 = +9$ | $(+9)^2 = 81$ |
| **Sum** | $\mathbf{64}$ | $\mathbf{\sum (x_i - \bar{x}) = 0}$ | $\mathbf{\sum (x_i - \bar{x})^2 = 156}$ |

*Check:* Notice that the sum of deviations $\sum (x_i - \bar{x}) = -6 - 4 - 3 - 1 + 0 + 2 + 3 + 9 = 0$. Property verified!

---

### 14.4 Calculating Sample Variance ($s^2$) and Sample Standard Deviation ($s$)
1. **Sample Variance ($s^2$):**
   Divide by $(n - 1) = 8 - 1 = 7$:
   $$s^2 = \frac{\sum (x_i - \bar{x})^2}{n - 1} = \frac{156}{7} \approx 22.2857\text{ years}^2$$
2. **Sample Standard Deviation ($s$):**
   $$s = \sqrt{\frac{156}{7}} \approx 4.72\text{ years}$$

*Interpretation:* The typical age of tigers in this zoo deviates from the average age of 8.0 years by approximately $4.72$ years.

---

## 15. Week 3 Spreadsheet Masterclass: Statistical Functions in Google Sheets & Excel

Modern data science relies on spreadsheets for rapid baseline exploratory analysis. The following table provides the exact syntax and purpose of essential functions:

| Function | Syntax | Description & Expected Output |
| :--- | :--- | :--- |
| **Mean** | `=AVERAGE(A2:A100)` | Computes the arithmetic mean $\bar{x}$. Ignores text cells. |
| **Median** | `=MEDIAN(A2:A100)` | Returns the middle value (50th percentile) of the range. |
| **Mode (Single)** | `=MODE.SNGL(A2:A100)` | Returns the most frequently occurring value in the range. |
| **Mode (Multiple)** | `=MODE.MULT(A2:A100)` | Dynamic array formula returning all modes for multimodal data. |
| **Sample Variance** | `=VAR.S(A2:A100)` | Calculates sample variance $s^2$ using $(n - 1)$ divisor. |
| **Population Variance** | `=VAR.P(A2:A100)` | Calculates population variance $\sigma^2$ using $N$ divisor. |
| **Sample Std Dev** | `=STDEV.S(A2:A100)` | Calculates sample standard deviation $s$ with $(n - 1)$. |
| **Population Std Dev** | `=STDEV.P(A2:A100)` | Calculates population standard deviation $\sigma$ with $N$. |
| **Minimum** | `=MIN(A2:A100)` | Smallest value in range. |
| **Maximum** | `=MAX(A2:A100)` | Largest value in range. |
| **Quartile (Inc)** | `=QUARTILE.INC(A2:A100, 1)` | Calculates $Q_1$ using inclusive percentile ranking ($0 \le k \le 1$). |
| **Quartile (Exc)** | `=QUARTILE.EXC(A2:A100, 3)` | Calculates $Q_3$ using exclusive ranking ($0 < k < 1$). |
| **Percentile (Inc)** | `=PERCENTILE.INC(A2:A100, 0.8)` | Computes the 80th percentile ($P_{80}$) inclusive. |
| **Frequency Array** | `=FREQUENCY(data_range, bins_range)` | Array formula returning count of values falling into bins. |

---

## 16. Week 3 High-Yield Summary & Quick Revision Formula Sheet

### Master Table of Formulas

| Statistical Concept | Population Parameter | Sample Statistic |
| :--- | :---: | :---: |
| **Size** | $N$ | $n$ |
| **Mean** | $\mu = \frac{1}{N}\sum_{i=1}^N X_i$ | $\bar{x} = \frac{1}{n}\sum_{i=1}^n x_i$ |
| **Zero Deviation Sum** | $\sum_{i=1}^N (X_i - \mu) = 0$ | $\sum_{i=1}^n (x_i - \bar{x}) = 0$ |
| **Variance** | $\sigma^2 = \frac{1}{N}\sum (X_i - \mu)^2$ | $s^2 = \frac{1}{n-1}\sum (x_i - \bar{x})^2$ |
| **Standard Deviation** | $\sigma = \sqrt{\sigma^2}$ | $s = \sqrt{s^2}$ |
| **Shortcut Variance** | $\sigma^2 = \frac{1}{N}\sum X_i^2 - \mu^2$ | $s^2 = \frac{1}{n-1}\left[\sum x_i^2 - \frac{(\sum x_i)^2}{n}\right]$ |
| **Grouped Mean** | $\mu = \frac{\sum f_i m_i}{N}$ | $\bar{x} = \frac{\sum f_i m_i}{n}$ |
| **Grouped Variance** | $\sigma^2 = \frac{\sum f_i(m_i - \mu)^2}{N}$ | $s^2 = \frac{\sum f_i(m_i - \bar{x})^2}{n - 1}$ |
| **Range** | $X_{\text{max}} - X_{\text{min}}$ | $x_{\text{max}} - x_{\text{min}}$ |
| **Interquartile Range** | $IQR = Q_3 - Q_1$ | $IQR = Q_3 - Q_1$ |
| **Tukey Inner Fences** | $[Q_1 - 1.5 IQR, \ Q_3 + 1.5 IQR]$ | $[Q_1 - 1.5 IQR, \ Q_3 + 1.5 IQR]$ |
| **Coefficient of Variation** | $CV = \frac{\sigma}{\mu} \times 100\%$ | $CV = \frac{s}{\bar{x}} \times 100\%$ |

---

### Behavior Under Linear Transformations ($Y = aX + b$)

| Measure | Transformation Rule | Note / Intuition |
| :--- | :--- | :--- |
| **Mean** | $\bar{y} = a \bar{x} + b$ | Affected by both scale ($a$) and shift ($b$). |
| **Median** | $\text{Med}(Y) = a \cdot \text{Med}(X) + b$ | Preserves order under positive linear scaling ($a > 0$). |
| **Mode** | $\text{Mode}(Y) = a \cdot \text{Mode}(X) + b$ | Shifts and scales directly with the distribution peak. |
| **Range** | $\text{Range}_Y = \lvert a \rvert \cdot \text{Range}_X$ | Shifts ($b$) cancel out; spread expands by $\lvert a \rvert$. |
| **IQR** | $IQR_Y = \lvert a \rvert \cdot IQR_X$ | Completely independent of shift $b$. |
| **Variance** | $s_Y^2 = a^2 \cdot s_X^2$ | Scaling factor squares; shifts ($b$) do not affect variance. |
| **Standard Deviation** | $s_Y = \lvert a \rvert \cdot s_X$ | Standard deviation is strictly non-negative! |

---

## 17. Practice Questions & Self-Assessment with Step-by-Step Solutions

### Question 1: Grouped Data Analysis
A quality control engineer measures the operational lifespan (in hundreds of hours) of 40 electronic components:

| Lifespan ($100$s of hrs) | Frequency ($f_i$) |
| :---: | :---: |
| $[10, 20)$ | $6$ |
| $[20, 30)$ | $14$ |
| $[30, 40)$ | $12$ |
| $[40, 50)$ | $8$ |

**Task:** Calculate the estimated mean lifespan, identify the modal class, and determine the median class.

#### Solution:
1. **Find Class Midpoints ($m_i$) and products $f_i m_i$:**
   * $[10, 20)$: Midpoint $m_1 = 15 \implies f_1 m_1 = 6 \times 15 = 90$
   * $[20, 30)$: Midpoint $m_2 = 25 \implies f_2 m_2 = 14 \times 25 = 350$
   * $[30, 40)$: Midpoint $m_3 = 35 \implies f_3 m_3 = 12 \times 35 = 420$
   * $[40, 50)$: Midpoint $m_4 = 45 \implies f_4 m_4 = 8 \times 45 = 360$
   * $\sum f_i m_i = 90 + 350 + 420 + 360 = 1220$
2. **Compute Estimated Mean:**
   $$\bar{x} = \frac{\sum f_i m_i}{n} = \frac{1220}{40} = 30.5\text{ hundred hours } (3050\text{ hours})$$
3. **Modal Class:**
   The highest frequency is $14$, which occurs in the class interval **$[20, 30)$**.
4. **Median Class:**
   $\frac{n}{2} = \frac{40}{2} = 20$.
   * $CF$ for $[10, 20) = 6$.
   * $CF$ for $[20, 30) = 6 + 14 = 20$.
   Since cumulative frequency reaches $20$ exactly at the upper boundary of $[20, 30)$, the median class is **$[20, 30)$**.

---

### Question 2: Linear Transformation Impact
A dataset $X$ of test scores has a mean of $\bar{x} = 65$, a median of $62$, a variance of $s_x^2 = 25$, and an $IQR$ of $12$.  
Due to a grading error, the professor creates a corrected score $Y$ using the formula:
$$Y = -2 X + 150$$

**Task:** Determine the new mean ($\bar{y}$), median, standard deviation ($s_y$), and $IQR_y$.

#### Solution:
* Here $a = -2$ and $b = 150$.
1. **New Mean:**
   $$\bar{y} = a \bar{x} + b = -2(65) + 150 = -130 + 150 = 20$$
2. **New Median:**
   Because $a = -2 < 0$, multiplying by a negative number reverses the order of observations! The smallest values become the largest. However, the middle position remains the middle position:
   $$\text{Median}(Y) = -2(62) + 150 = -124 + 150 = 26$$
3. **New Standard Deviation:**
   First, original standard deviation $s_x = \sqrt{s_x^2} = \sqrt{25} = 5$.
   Apply the scale property with the absolute value:
   $$s_y = |a| \cdot s_x = |-2| \times 5 = 2 \times 5 = 10$$
   *(Note: Variance $s_y^2 = (-2)^2 \times 25 = 4 \times 25 = 100$)*.
4. **New IQR:**
   $$IQR_y = |a| \cdot IQR_x = |-2| \times 12 = 24$$

---

### Question 3: Outlier Detection with Tukey’s Fences
A data scientist records the daily active users (DAUs in thousands) of an app over 11 days:
$$10, \ 12, \ 14, \ 15, \ 18, \ 20, \ 22, \ 24, \ 25, \ 30, \ 52$$

**Task:**  
a) Find the Five-Number Summary.  
b) Determine the $IQR$.  
c) Identify whether $52$ is a statistical outlier using Tukey’s $1.5 \times IQR$ rule.

#### Solution:
Data is already sorted ($n = 11$):
$$x = \{10, 12, 14, 15, 18, \mathbf{20}, 22, 24, 25, 30, 52\}$$
1. **Five-Number Summary:**
   * $\text{Minimum} = 10$
   * $\text{Median } (Q_2) = x_{\left(\frac{11+1}{2}\right)} = x_{(6)} = 20$
   * **Lower Half** (excluding median): $\{10, 12, \mathbf{14}, 15, 18\} \implies Q_1 = 14$
   * **Upper Half** (excluding median): $\{22, 24, \mathbf{25}, 30, 52\} \implies Q_3 = 25$
   * $\text{Maximum} = 52$
   $$\text{Five-Number Summary} = \{10, \ 14, \ 20, \ 25, \ 52\}$$
2. **Calculate IQR:**
   $$IQR = Q_3 - Q_1 = 25 - 14 = 11$$
3. **Compute Tukey’s Inner Fences:**
   $$\text{Lower Fence} = Q_1 - 1.5 \times IQR = 14 - (1.5 \times 11) = 14 - 16.5 = -2.5$$
   $$\text{Upper Fence} = Q_3 + 1.5 \times IQR = 25 + (1.5 \times 11) = 25 + 16.5 = 41.5$$
4. **Outlier Evaluation:**
   * Range of non-outlier data: $[-2.5, 41.5]$.
   * Observation $52 > 41.5$.
   * **Conclusion:** $52$ lies strictly beyond the upper fence and is confirmed as a **statistically significant outlier**.

---

### Question 4: Overlapping Subset Means Proof
In a dataset of $2n + 1$ ordered numbers, the average of all $2n + 1$ numbers is $A$. The average of the first $n + 1$ numbers is $A_1$, and the average of the last $n + 1$ numbers is $A_2$.

**Task:** Derive an explicit formula for the middle number $x_{n+1}$ in terms of $n, A, A_1,$ and $A_2$.

#### Solution:
1. Express the sum of all elements:
   $$\sum_{i=1}^{2n+1} x_i = (2n + 1) A$$
2. Express the sum of the first $n + 1$ elements:
   $$\sum_{i=1}^{n+1} x_i = (n + 1) A_1$$
3. Express the sum of the last $n + 1$ elements:
   $$\sum_{i=n+1}^{2n+1} x_i = (n + 1) A_2$$
4. Add the two subset sums:
   $$\sum_{i=1}^{n+1} x_i + \sum_{i=n+1}^{2n+1} x_i = (n + 1) A_1 + (n + 1) A_2 = (n + 1)(A_1 + A_2)$$
5. Notice that the middle term $x_{n+1}$ is counted in both subsets:
   $$\left( \sum_{i=1}^{2n+1} x_i \right) + x_{n+1} = (n + 1)(A_1 + A_2)$$
6. Substitute the total sum $(2n + 1)A$:
   $$(2n + 1)A + x_{n+1} = (n + 1)(A_1 + A_2)$$
   $$\mathbf{x_{n+1} = (n + 1)(A_1 + A_2) - (2n + 1)A} \quad \blacksquare$$
