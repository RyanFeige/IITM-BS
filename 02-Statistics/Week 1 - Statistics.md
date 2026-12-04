# Week 1: Introduction to Statistics, Types of Data, Measurement Scales & Spreadsheets

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Statistics 1 (Statistics for Data Science I - BSMA1002)  
> **Playlist Reference:** [Statistics for Data Science 1](https://www.youtube.com/playlist?list=PLZ2ps__7DhBYrMs3zybOqr1DzMFCX49xG)  
> **Related Notes:** [[Week 2 - Statistics]], [[Week 3 - Statistics]], [[Week 4 - Statistics]]  
> **Target Audience:** Students & Data Science Learners (Explained in clear, intuitive words with complete conceptual rigor, responsive CSS/SVG diagrams, and practical examples)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#W1_L1 Introduction & Basic Definitions Population vs. Sample|W1_L1: Introduction & Basic Definitions: Population vs. Sample]]
> 2. [[#W1_L2 Understanding Data & Data Tables|W1_L2: Understanding Data & Data Tables]]
> 3. [[#W1_L3 Classification of Data|W1_L3: Classification of Data]]
> 4. [[#W1_L4 Scales of Measurement|W1_L4: Scales of Measurement]]
> 5. [[#W1_T1 Spreadsheet Basics Cells, Ranges & Autofill|W1_T1: Spreadsheet Basics: Cells, Ranges & Autofill]]
> 6. [[#W1_T2 Spreadsheet Formatting & Visual Presentation|W1_T2: Spreadsheet Formatting & Visual Presentation]]
> 7. [[#W1_T3 Spreadsheet Formulae & Cell Referencing|W1_T3: Spreadsheet Formulae & Cell Referencing]]
> 8. [[#W1_T4 Data Management Uploading, Downloading & File Formats|W1_T4: Data Management: Uploading, Downloading & File Formats]]
> 9. [[#Week 1 High-Yield Summary & Quick Revision Sheet|Week 1 High-Yield Summary & Quick Revision Sheet]]
> 10. [[#Practice Questions & Self-Assessment|Practice Questions & Self-Assessment]]

---

## W1_L1: Introduction & Basic Definitions: Population vs. Sample

### 1. The Core Purpose of Data
* We encounter data constantly: prices in grocery stores, travel times on Google Maps, cricket scoreboards, hospital vital signs, weather forecasts.
* Raw data by itself is just numbers and text. Statistics turns raw data into **actionable intelligence**.

### 2. Two Main Pillars of Statistics

| Aspect | Descriptive Statistics | Inferential Statistics |
| :--- | :--- | :--- |
| **Objective** | Summarize, describe, and display data already collected. | Generalize, predict, and make decisions about a larger group based on a sample. |
| **Data Scope** | Examines only the known dataset in hand. | Extends findings beyond the dataset to an unseen population. |
| **Key Questions** | "What was Tendulkar's average score?"; "What percentage of students passed?" | "Will this player perform well in next year's IPL?"; "Does this vaccine protect the population?" |
| **Core Tools** | Tables, Pie Charts, Bar Graphs, Mean, Median, Mode, Variance, Range. | Probability Theory, Sampling Distributions, Confidence Intervals, Hypothesis Testing. |
| **Role of Uncertainty** | No uncertainty: calculated directly from existing data. | High presence of uncertainty; uses probability to measure margin of error. |

### 3. Population vs. Sample

#### The Concept of Population ($N$)
* **Definition:** The **Population** is the complete, entire collection of all elements, individuals, items, or units that possess the characteristic you wish to study.
* *Examples of Populations:*
  * All registered voters in India for a national election.
  * Every lightbulb manufactured by a factory in the year 2024.
  * All students enrolled in Class 12 across all boards in a given academic year.
  * All cricket matches played in international history.
* **Census:** A study that measures every single member of the population is called a **Census**.
* **Why can't we always conduct a Census?**
  1. **Prohibitive Cost:** Surveying millions or billions of items requires astronomical funding.
  2. **Time Constraint:** By the time you collect data from everyone, the data is outdated and obsolete.
  3. **Destructive Testing:** Testing whether a firecracker explodes or how long a battery lasts destroys the product; testing all units would leave nothing to sell!
  4. **Inaccessibility:** Some items cannot be reached or identified completely.

#### The Concept of Sample ($n$)
* **Definition:** A **Sample** is a subset or smaller portion drawn from the population, selected for detailed analysis.
* The goal is to study the sample and make inferences about the larger population.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 210" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-pop-blue" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
    <marker id="w1-pop-grn" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#34d399"/>
    </marker>
  </defs>

  <!-- Population Box -->
  <rect x="20" y="25" width="230" height="160" rx="12" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.8"/>
  <text x="135" y="52" fill="#38bdf8" font-size="13.5" font-weight="700" text-anchor="middle">POPULATION (Size N)</text>
  <text x="135" y="72" fill="#94a3b8" font-size="10.5" text-anchor="middle">Complete Group of Interest</text>
  <rect x="40" y="88" width="190" height="24" rx="5" fill="#38bdf8" fill-opacity="0.1"/>
  <text x="135" y="104" fill="currentColor" font-size="11" text-anchor="middle">All Students in India</text>
  <rect x="40" y="118" width="190" height="24" rx="5" fill="#38bdf8" fill-opacity="0.1"/>
  <text x="135" y="134" fill="currentColor" font-size="11" text-anchor="middle">All Houses Sold</text>
  <rect x="40" y="148" width="190" height="24" rx="5" fill="#38bdf8" fill-opacity="0.1"/>
  <text x="135" y="164" fill="currentColor" font-size="11" text-anchor="middle">All Cricket Players</text>

  <!-- Sampling Arrow (Top) -->
  <path d="M 255 75 Q 370 35 485 75" fill="none" stroke="#38bdf8" stroke-width="2" marker-end="url(#w1-pop-blue)"/>
  <text x="370" y="45" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="middle">Sampling (Selection)</text>
  <text x="370" y="61" fill="#94a3b8" font-size="10" text-anchor="middle">Draw Representative Subset</text>

  <!-- Inference Arrow (Bottom) -->
  <path d="M 485 140 Q 370 180 255 140" fill="none" stroke="#34d399" stroke-width="2" marker-end="url(#w1-pop-grn)"/>
  <text x="370" y="176" fill="#34d399" font-size="11.5" font-weight="700" text-anchor="middle">Statistical Inference</text>
  <text x="370" y="192" fill="#94a3b8" font-size="10" text-anchor="middle">Estimation &amp; Hypothesis Testing</text>

  <!-- Sample Box -->
  <rect x="490" y="25" width="230" height="160" rx="12" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.8"/>
  <text x="605" y="52" fill="#34d399" font-size="13.5" font-weight="700" text-anchor="middle">SAMPLE (Size n)</text>
  <text x="605" y="72" fill="#94a3b8" font-size="10.5" text-anchor="middle">Observed Subset (n &lt; N)</text>
  <rect x="510" y="88" width="190" height="24" rx="5" fill="#34d399" fill-opacity="0.1"/>
  <text x="605" y="104" fill="currentColor" font-size="11" text-anchor="middle">5,000 Selected Students</text>
  <rect x="510" y="118" width="190" height="24" rx="5" fill="#34d399" fill-opacity="0.1"/>
  <text x="605" y="134" fill="currentColor" font-size="11" text-anchor="middle">200 Sampled Houses</text>
  <rect x="510" y="148" width="190" height="24" rx="5" fill="#34d399" fill-opacity="0.1"/>
  <text x="605" y="164" fill="currentColor" font-size="11" text-anchor="middle">15 Squad Players</text>
</svg>
</div>

#### What Makes a Sample "Representative"?
* A sample is **representative** if its composition, diversity, and characteristics closely mirror the parent population without systematic bias.
* **The Multi-Color Analogy (From the Lecture):**
  * Imagine a population container filled with red, green, blue, and yellow balls.
  * If you draw a sample that contains only red and blue balls (omitting yellow and green entirely), your sample is **non-representative / biased**.
  * Any conclusions drawn from that biased sample about the entire container will be fundamentally flawed.
* In data science, having a huge amount of biased data is far worse than having a moderate amount of well-sampled, representative data.

### 4. Real-World Case Study: Cricket & The IPL Auction
* Consider a dataset containing career records of Sachin Tendulkar, Virat Kohli, MS Dhoni, and others (Matches played, Runs, Batting Average, Wickets, Bowling Average).
* **Descriptive Inquiry:**
  * Who scored the most runs?
  * Who has the highest batting average among players with $> 100$ matches?
  * What is the distribution of strike rates?
  * *Answered directly by sorting and summarizing the table.*
* **Inferential Inquiry:**
  * At an IPL Auction, team management must bid millions on a player.
  * The team cannot observe future matches (they haven't happened yet).
  * Instead, they analyze the player's past sample performance to **infer** their expected performance under high pressure next season.
  * Because sports performance involves chance and uncertainty, inferential statistics and probability must be used to quantify that risk.

---

## W1_L2: Understanding Data & Data Tables

### 1. Why Do We Collect Data?
* Data is collected to understand the behavior, properties, and trends of groups.
* The subjects of investigation are not limited to people:
  * **People:** Student performance, hospital patients, customer purchasing habits.
  * **Places:** Weather and rainfall in Chennai, literacy rates across Indian states.
  * **Objects / Things:** Performance of machine parts, vehicle fuel efficiency.
  * **Events / Transactions:** Daily financial expenses, stock trades, flight traffic.

### 2. Data Sources: Primary vs. Secondary
* **Primary Data:** Data collected directly first-hand by the researcher for a specific purpose (e.g., conducting surveys, recording lab experiments, logging daily household expenses).
* **Secondary Data:** Data gathered and published by another agency or organization, which you access for analysis (e.g., Census datasets from `data.gov.in`, World Bank reports, historical sports archives).

### 3. Anatomy of a Tabular Dataset

A standard statistical dataset is organized into a two-dimensional grid:

| Student ID | Name | Gender | State Board | 10th Marks (%) | 12th Marks (%) | Annual Fee (₹) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 101 | Anjali | Female | CBSE | 88.5 | 92.0 | 30,000 |
| 102 | Bernard | Male | ICSE | 76.0 | 83.5 | 30,000 |
| 103 | Callum | Male | State Board | 91.0 | 95.0 | 30,000 |
| 104 | Deepa | Female | CBSE | 65.0 | 66.0 | 30,000 |

* **Row = Observation (Unit / Case / Record):**
  * Each horizontal row represents an individual member or unit being studied (e.g., Row 1 is Anjali, Row 2 is Bernard).
* **Column = Variable (Feature / Attribute):**
  * Each vertical column represents a characteristic recorded for each unit (e.g., Gender, 10th Marks, State Board).

### 4. Variables vs. Constants

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 205" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-var-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
    <marker id="w1-con-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#f43f5e"/>
    </marker>
  </defs>

  <!-- Root Node -->
  <rect x="200" y="15" width="320" height="42" rx="8" fill="#a78bfa" fill-opacity="0.08" stroke="#a78bfa" stroke-width="1.6"/>
  <text x="360" y="40" fill="currentColor" font-size="12.5" font-weight="700" text-anchor="middle">Characteristic Measured Across Observations</text>

  <!-- Left Branch -->
  <path d="M 270 57 L 180 95" fill="none" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w1-var-arr)"/>
  <text x="195" y="74" fill="#38bdf8" font-size="10.5" font-weight="600" text-anchor="end">Differs across units</text>

  <!-- Right Branch -->
  <path d="M 450 57 L 540 95" fill="none" stroke="#f43f5e" stroke-width="1.8" marker-end="url(#w1-con-arr)"/>
  <text x="525" y="74" fill="#f43f5e" font-size="10.5" font-weight="600" text-anchor="start">Identical for all units</text>

  <!-- Variable Card -->
  <rect x="30" y="100" width="300" height="90" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="180" y="124" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">VARIABLE (Has Variability)</text>
  <text x="180" y="144" fill="currentColor" font-size="11" text-anchor="middle">Marks: 88.5, 76.0, 91.0 • Gender: F, M</text>
  <text x="180" y="166" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Core focus of Statistical Analysis</text>

  <!-- Constant Card -->
  <rect x="390" y="100" width="300" height="90" rx="10" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.6"/>
  <text x="540" y="124" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">CONSTANT (Zero Variability)</text>
  <text x="540" y="144" fill="currentColor" font-size="11" text-anchor="middle">Annual Fee = ₹30,000 for everyone</text>
  <text x="540" y="166" fill="#94a3b8" font-size="11" font-weight="600" text-anchor="middle">Zero variance • Cannot explain differences</text>
</svg>
</div>

* **Variable:** A characteristic that varies (takes on different values) from one observation to another.
  * *Example:* 10th Marks vary among students ($88.5, 76.0, 91.0$). Therefore, Marks is a variable.
* **Constant:** A characteristic that remains identical for all units in the dataset.
  * *Example:* If every single student in the college pays an annual fee of ₹30,000, "Annual Fee" is a **constant**.
  * *Key Insight:* Constants cannot explain differences between individuals. If student A performs better than student B, the fee paid cannot explain the difference because both paid the exact same ₹30,000!

### 5. Missing Values (NA) vs. Zero ($0$): A Vital Distinction
One of the most dangerous and common errors in data science is treating missing or inapplicable data as zero:

* **Zero ($0$):**
  * Represents a **valid numerical quantity**.
  * *Example:* A cricketer scores $0$ runs in an inning (he batted, faced balls, but got out without scoring).
  * *Example:* A student scored $0$ marks in a test.
* **Not Available / Not Applicable (NA / Null / Missing):**
  * Indicates that the characteristic **does not exist, was not observed, or cannot logically be defined** for that subject.
  * *Example:* In a cricket dataset, pure batsmen like Sachin Tendulkar or Virat Kohli often have no bowling statistics in many matches because they did not bowl.
  * If a player never bowled, recording their bowling average as $0$ is catastrophic: in cricket, a bowling average of $0$ means a bowler gave away $0$ runs per wicket—the greatest bowling performance in history! In reality, their bowling average is **NA (Not Applicable)**.

### 6. Data Integrity & Consistency Rules

To prevent garbage-in, garbage-out in data pipelines, datasets must strictly follow consistency standards:
1. **Consistency of Units:**
   * Never mix units within a single column. If recording height, record everyone in centimeters (`172`, `180`, `165`), not mixing feet and inches (`5'11"`, `6'0"`) with centimeters.
2. **Consistency of Formats:**
   * Dates must follow a uniform format (e.g., `YYYY-MM-DD` or `DD-MM-YYYY`). Do not record birthdates as `17-02-2003` for some people and raw age `21 years 3 months` for others.
3. **Consistency of Scale:**
   * If exam scores are recorded as percentages out of 100, do not mix raw scores out of 500 in the same column.

---

## W1_L3: Classification of Data

Variables can be classified based on their mathematical nature and based on how they are observed over time.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 255" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-cls-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.5"/>
    </marker>
  </defs>

  <!-- Top Root -->
  <rect x="275" y="10" width="210" height="36" rx="8" fill="#38bdf8" fill-opacity="0.1" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="380" y="33" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">DATA / VARIABLES</text>

  <!-- Branches to Tier 2 -->
  <path d="M 320 46 L 235 74" fill="none" stroke="currentColor" opacity="0.4" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <path d="M 440 46 L 595 74" fill="none" stroke="currentColor" opacity="0.4" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>

  <!-- Tier 2 Left: By Mathematical Nature -->
  <rect x="95" y="78" width="280" height="34" rx="8" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1.5"/>
  <text x="235" y="99" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">By Mathematical Nature</text>

  <!-- Tier 2 Right: By Time Dimension -->
  <rect x="495" y="78" width="240" height="34" rx="8" fill="#fbbf24" fill-opacity="0.08" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="615" y="99" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">By Time Dimension</text>

  <!-- Nature Branches -->
  <path d="M 165 112 L 105 140" fill="none" stroke="#34d399" stroke-width="1.4" marker-end="url(#w1-cls-arr)"/>
  <path d="M 305 112 L 355 140" fill="none" stroke="#a78bfa" stroke-width="1.4" marker-end="url(#w1-cls-arr)"/>

  <!-- Categorical Box -->
  <rect x="15" y="144" width="215" height="95" rx="8" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.4"/>
  <text x="122" y="165" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">Categorical (Qualitative)</text>
  <text x="122" y="181" fill="#94a3b8" font-size="10" text-anchor="middle">Distinct groups &amp; labels</text>
  <rect x="25" y="192" width="92" height="36" rx="5" fill="#34d399" fill-opacity="0.12"/>
  <text x="71" y="208" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Nominal</text>
  <text x="71" y="222" fill="#94a3b8" font-size="9.5" text-anchor="middle">No Order</text>
  <rect x="128" y="192" width="92" height="36" rx="5" fill="#34d399" fill-opacity="0.12"/>
  <text x="174" y="208" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Ordinal</text>
  <text x="174" y="222" fill="#94a3b8" font-size="9.5" text-anchor="middle">Natural Order</text>

  <!-- Numerical Box -->
  <rect x="245" y="144" width="225" height="95" rx="8" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.4"/>
  <text x="357" y="165" fill="#a78bfa" font-size="12" font-weight="700" text-anchor="middle">Numerical (Quantitative)</text>
  <text x="357" y="181" fill="#94a3b8" font-size="10" text-anchor="middle">Meaningful arithmetic values</text>
  <rect x="255" y="192" width="98" height="36" rx="5" fill="#a78bfa" fill-opacity="0.12"/>
  <text x="304" y="208" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Discrete</text>
  <text x="304" y="222" fill="#94a3b8" font-size="9.5" text-anchor="middle">Counted Integers</text>
  <rect x="362" y="192" width="98" height="36" rx="5" fill="#a78bfa" fill-opacity="0.12"/>
  <text x="411" y="208" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Continuous</text>
  <text x="411" y="222" fill="#94a3b8" font-size="9.5" text-anchor="middle">Measured Real</text>

  <!-- Time Branches -->
  <path d="M 580 112 L 560 140" fill="none" stroke="#fbbf24" stroke-width="1.4" marker-end="url(#w1-cls-arr)"/>
  <path d="M 650 112 L 680 140" fill="none" stroke="#fbbf24" stroke-width="1.4" marker-end="url(#w1-cls-arr)"/>

  <!-- Cross-Sectional & Time Series Stacked/Side Cards -->
  <rect x="490" y="144" width="255" height="44" rx="8" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.4"/>
  <text x="617" y="162" fill="#fbbf24" font-size="11.5" font-weight="700" text-anchor="middle">Cross-Sectional Data</text>
  <text x="617" y="179" fill="#94a3b8" font-size="10" text-anchor="middle">Many subjects at ONE single point in time</text>

  <rect x="490" y="195" width="255" height="44" rx="8" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.4"/>
  <text x="617" y="213" fill="#f43f5e" font-size="11.5" font-weight="700" text-anchor="middle">Time Series Data</text>
  <text x="617" y="230" fill="#94a3b8" font-size="10" text-anchor="middle">ONE subject tracked across sequential time</text>
</svg>
</div>

### 1. Categorical (Qualitative) Data
* **Definition:** Variables that place an individual or observation into one of several distinct categories, classes, or labels.
* **Characteristics:** The values are descriptive labels, groupings, or attributes.
* **Examples:**
  * Gender: {Male, Female, Non-Binary}
  * School Board: {CBSE, ICSE, State Board}
  * Blood Group: {A+, A-, B+, B-, AB+, AB-, O+, O-}
  * City of Residence: {Chennai, Mumbai, Delhi, Kolkata}
* **Numbers that are ACTUALLY Categorical:**
  * *Crucial Principle:* Not all numbers are quantitative! If arithmetic operations (addition, subtraction, averaging) do not make physical or logical sense, the variable is **Categorical**.
  * **Jersey Number:** MS Dhoni is #7, Sachin Tendulkar is #10. Taking the average $(7 + 10)/2 = 8.5$ has zero real-world meaning. Jersey numbers are just identification labels.
  * **PIN Codes / Postal Codes:** PIN 600036 vs. PIN 110001. You cannot subtract PIN codes to get a distance.
  * **Phone Numbers & Student Roll Numbers:** Pure identification codes.

### 2. Numerical (Quantitative) Data
* **Definition:** Variables that take on meaningful numerical values representing counts or measurements, where arithmetic operations (adding, subtracting, finding the average) make logical sense.
* **Examples:**
  * Exam Marks: $75, 83, 92, 66$ (averaging marks gives class performance).
  * Weight: $57.5\text{ kg}, 68.0\text{ kg}, 91.2\text{ kg}$.
  * Batting Average, Wickets taken, Annual income, Temperature.
* **Sub-types of Numerical Data:**
  * **Discrete Numerical:** Values obtained by **counting**. They take distinct, separate values (usually non-negative integers).
    * *Examples:* Number of children in a family ($0, 1, 2, 3\dots$), number of wickets in a match, number of car accidents. You cannot have $2.37$ children.
  * **Continuous Numerical:** Values obtained by **measuring**. They can take any real value within a continuous interval or continuum (decimals and fractions are meaningful).
    * *Examples:* Height ($172.45\text{ cm}$), Weight ($65.8\text{ kg}$), Time to run a marathon ($3\text{ hr } 14\text{ min } 22.5\text{ s}$).

### 3. Classification by Time Dimension

#### Cross-Sectional Data
* Data collected on **multiple different subjects / entities** at a **single specific point in time** (or during a single fixed period).
* *Examples:*
  * The marks of 500 students in the Term 1 examination of 2024.
  * Blood pressure readings of all hospital patients admitted on October 15.
  * GDP and literacy rates of 28 Indian states in the year 2023.

#### Time Series Data
* Data collected on the **same subject, entity, or process** repeatedly over **sequential, successive intervals of time**.
* *Examples:*
  * Daily purchase quantity and retail price of potatoes recorded from March 1 to March 31.
  * Hourly ambient temperature readings in Chennai throughout the month of May.
  * Daily closing price of the NIFTY 50 index over the past 5 years.

---

## W1_L4: Scales of Measurement

Psychologist Stanley Smith Stevens (1946) established the foundational taxonomy of measurement in science: **The Four Scales of Measurement (NOIR)**: Nominal, Ordinal, Interval, and Ratio.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 205" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-noir-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- 1. Nominal -->
  <rect x="10" y="25" width="160" height="155" rx="10" fill="#94a3b8" fill-opacity="0.07" stroke="#94a3b8" stroke-width="1.6"/>
  <text x="90" y="50" fill="#94a3b8" font-size="13" font-weight="700" text-anchor="middle">1. NOMINAL</text>
  <text x="90" y="72" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">Labels / Names Only</text>
  <text x="90" y="92" fill="#94a3b8" font-size="10.5" text-anchor="middle">No natural order</text>
  <text x="90" y="114" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="middle">Math: = , ≠</text>
  <text x="90" y="148" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Center: Mode</text>

  <!-- Arrow 1 -> 2 -->
  <line x1="170" y1="102" x2="196" y2="102" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w1-noir-arr)"/>
  <text x="183" y="88" fill="#38bdf8" font-size="9.5" font-weight="700" text-anchor="middle">+Order</text>

  <!-- 2. Ordinal -->
  <rect x="200" y="25" width="160" height="155" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="280" y="50" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">2. ORDINAL</text>
  <text x="280" y="72" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">Meaningful Rank</text>
  <text x="280" y="92" fill="#94a3b8" font-size="10.5" text-anchor="middle">Unequal intervals</text>
  <text x="280" y="114" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="middle">Math: = , ≠ , &lt; , &gt;</text>
  <text x="280" y="148" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Center: Median</text>

  <!-- Arrow 2 -> 3 -->
  <line x1="360" y1="102" x2="386" y2="102" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w1-noir-arr)"/>
  <text x="373" y="88" fill="#38bdf8" font-size="9.5" font-weight="700" text-anchor="middle">+Equal</text>

  <!-- 3. Interval -->
  <rect x="390" y="25" width="165" height="155" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.6"/>
  <text x="472" y="50" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">3. INTERVAL</text>
  <text x="472" y="72" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">Equal Intervals</text>
  <text x="472" y="92" fill="#f43f5e" font-size="10.5" font-weight="600" text-anchor="middle">NO True Zero</text>
  <text x="472" y="114" fill="#a78bfa" font-size="11" font-weight="600" text-anchor="middle">Math: + , − (Diffs)</text>
  <text x="472" y="148" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Center: Mean</text>

  <!-- Arrow 3 -> 4 -->
  <line x1="555" y1="102" x2="581" y2="102" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w1-noir-arr)"/>
  <text x="568" y="88" fill="#38bdf8" font-size="9.5" font-weight="700" text-anchor="middle">+Zero</text>

  <!-- 4. Ratio -->
  <rect x="585" y="25" width="165" height="155" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.6"/>
  <text x="667" y="50" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">4. RATIO</text>
  <text x="667" y="72" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">Equal Intervals</text>
  <text x="667" y="92" fill="#34d399" font-size="10.5" font-weight="600" text-anchor="middle">TRUE Absolute Zero</text>
  <text x="667" y="114" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Math: + , − , × , ÷</text>
  <text x="667" y="148" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Center: Mean, Geo. Mean</text>
</svg>
</div>

### 1. Nominal Scale (Naming / Categorizing)
* **Definition:** Data consists solely of names, labels, or categories. There is **no natural order or ranking** among categories.
* **Allowed Comparisons:** Only equality or inequality ($=, \neq$).
* **Mathematical Operations:** Counting frequencies and percentages. Addition, subtraction, multiplication, and division are meaningless.
* **Valid Measure of Central Tendency:** **Mode** (the most frequent category).
* **Examples:**
  * Gender: {Male, Female}
  * Hair Color: {Black, Brown, Blonde}
  * Blood Group: {O+, A+, B+, AB+}
  * Nationality, City, Email address.
* *Note on Numerical Codes:* If we code Male as $1$ and Female as $2$, or Male as $5$ and Female as $7$, the assignment is purely arbitrary. $2$ is not "greater than" $1$, and their average $(1+2)/2 = 1.5$ has no physical existence.

### 2. Ordinal Scale (Ordering / Ranking)
* **Definition:** Data consists of categories that have a **natural, meaningful order or rank**, but the **differences (intervals) between successive ranks are not equal or mathematically quantifiable**.
* **Allowed Comparisons:** Equality ($=, \neq$) and Order ($<, >$).
* **What is Missing?** Equal intervals. We know that Rank 1 is better than Rank 2, and Rank 2 is better than Rank 3, but we **cannot** say that the performance gap between Rank 1 and 2 is identical to the gap between Rank 2 and 3!
* **Valid Measure of Central Tendency:** **Median** and **Mode**. (Mean is technically not valid because intervals are not uniform).
* **Examples:**
  * Customer Satisfaction Ratings: {Poor, Fair, Good, Excellent}.
  * Pain Scale: {Mild, Moderate, Severe}.
  * Academic Letter Grades: {A, B, C, D, F}.
  * Socioeconomic Status: {Lower Class, Middle Class, Upper Class}.
  * Race Finishing Position: 1st place, 2nd place, 3rd place. (The 1st place runner might beat 2nd place by 0.01 seconds, while 2nd beats 3rd by 15 seconds).

### 3. Interval Scale (Equal Intervals, Arbitrary Zero)
* **Definition:** Numerical data where the **intervals (differences) between values are uniform and meaningful**, but there is **NO TRUE / ABSOLUTE ZERO**.
* **What does "Arbitrary Zero" mean?**
  * Zero does NOT mean the complete absence of the attribute.
  * Zero is simply an arbitrarily chosen baseline point on the scale.
* **The Classic Temperature Example:**
  * Temperature in Celsius ($^\circ\text{C}$) or Fahrenheit ($^\circ\text{F}$).
  * $0^\circ\text{C}$ does **not** mean "no heat" or "zero temperature"; it is merely the arbitrary freezing point of water at sea level ($0^\circ\text{C} = 273.15\text{ Kelvin}$).
  * **Differences are meaningful:**
    $$30^\circ\text{C} - 20^\circ\text{C} = 10^\circ\text{C} \quad \text{and} \quad 40^\circ\text{C} - 30^\circ\text{C} = 10^\circ\text{C}$$
    The difference in warmth between $20^\circ\text{C}$ and $30^\circ\text{C}$ is identical to that between $30^\circ\text{C}$ and $40^\circ\text{C}$.
  * **Ratios are MEANINGLESS:**
    * It is **completely false** to say that $40^\circ\text{C}$ is "twice as hot" as $20^\circ\text{C}$!
    * To see why, convert to Fahrenheit:
      $$20^\circ\text{C} = 68^\circ\text{F}, \quad 40^\circ\text{C} = 104^\circ\text{F}$$
      Notice that $\frac{104}{68} \approx 1.53 \neq 2$! If ratios change upon switching measurement units, the ratio has no physical meaning.
* **Other Examples of Interval Scales:**
  * Calendar Years: The year 2024 is not "twice as old" as year 1012. Year 0 was not the beginning of time.
  * Standardized IQ Scores: An IQ score of 0 does not mean zero intelligence.

### 4. Ratio Scale (Equal Intervals AND True Absolute Zero)
* **Definition:** Numerical data possessing all features of the Interval scale, plus a **TRUE, NON-ARBITRARY ABSOLUTE ZERO** that represents the complete absence of the property being measured.
* **Why Ratios are Meaningful:** Because zero represents nothingness, ratios are invariant to unit conversion.
* **Allowed Operations:** All arithmetic operations: Addition, Subtraction, Multiplication, Division ($+, -, \times, \div$).
* **Valid Measures of Central Tendency:** **Mean, Median, Mode, and Geometric Mean**.
* **Examples:**
  * **Weight:** $0\text{ kg}$ means complete absence of mass. An $80\text{ kg}$ person is genuinely twice as heavy as a $40\text{ kg}$ person ($80/40 = 2$). In pounds: $176.37\text{ lbs} / 88.18\text{ lbs} = 2$. The ratio is preserved!
  * **Cricket Runs Scored:** $0$ runs means a player scored nothing. A score of $200$ runs is twice as many runs as $100$ runs.
  * **Height:** $0\text{ cm}$ means zero height.
  * **Annual Salary:** ₹12,00,000 is twice ₹6,00,000.
  * **Wickets Taken:** 4 wickets is twice 2 wickets.

### Master Comparison Table of Measurement Scales

| Scale | Has Order? | Equal Differences? | True Zero? | Valid Math Operations | Central Tendency | Example |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **Nominal** | No | No | No | Count, Frequencies ($=, \neq$) | Mode | Blood Group, Gender, Jersey No. |
| **Ordinal** | **Yes** | No | No | Ranking, Ordering ($<, >$) | Median, Mode | Ratings (Poor $\to$ Excellent), Class Rank |
| **Interval** | **Yes** | **Yes** | No | Addition & Subtraction ($+, -$) | Mean, Median, Mode | Temperature ($^\circ\text{C}, ^\circ\text{F}$), Calendar Years |
| **Ratio** | **Yes** | **Yes** | **Yes** | All ($+, -, \times, \div$), Ratios | Mean, Median, Mode, Geometric Mean | Height, Weight, Income, Runs, Age |

---

## W1_T1: Spreadsheet Basics: Cells, Ranges & Autofill

Modern data science requires proficiency with spreadsheet software. In this course, **Google Sheets** (cloud-based) is utilized alongside Microsoft Excel.

### 1. Spreadsheet Architecture
* **Workbook & Sheet:** A file is a workbook containing one or more individual sheets (tabs).
* **Grid Structure:**
  * **Columns:** Vertical partitions designated by letters: `A, B, C, ... Z, AA, AB...`
  * **Rows:** Horizontal partitions designated by numbers: `1, 2, 3, 4, ...`
* **Cell:** The intersection of a column and a row is a **Cell**.
  * Each cell has a unique coordinate address: e.g., `E9` is the cell at Column `E` and Row `9`.
  * The active cell is outlined with a blue border.

### 2. Navigation & Selection Shortcuts
* **Arrow Keys ($\uparrow, \downarrow, \leftarrow, \rightarrow$):** Move the cursor one cell in the respective direction.
* **Selection:** Hold `Shift` while pressing arrow keys to select a continuous rectangular block of cells (e.g., `Shift + Down Arrow` to select multiple rows).
* **Data Entry:** Type text or numbers and press `Enter` to commit the value and move down, or `Tab` to commit and move right.

### 3. The Simple Interest Loan Example
To illustrate spreadsheet operations, consider tracking a simple interest loan:
* **Principal Borrowed ($P$):** ₹10,000.
* **Monthly Simple Interest Rate ($R$):** $0.5\%$ per month.
* **Monthly Interest Amount:**
  $$\text{Interest} = ₹10,000 \times 0.5\% = ₹10,000 \times \frac{0.5}{100} = ₹50\text{ per month}$$

### 4. The Power of Autofill (Fill Handle)
Instead of manually typing repeated numbers or monotonic series into hundreds of rows, spreadsheets provide **Autofill**:
* **The Fill Handle:** In the active selected cell, observe the small solid blue square at the bottom-right corner.
* **Constant Autofill:**
  * Type `50` into a cell.
  * Hover over the fill handle until the cursor turns into a crosshair (`+`).
  * Click, hold, and drag downward. Google Sheets automatically replicates `50` into every highlighted cell.
* **Pattern Recognition in Autofill:**
  * Autofill can extrapolate patterns.
  * Enter `0` in the first cell and `50` in the cell below it.
  * Select **both** cells (defining the step increment $+50$).
  * Drag the fill handle downward: Google Sheets automatically generates the arithmetic sequence: `100, 150, 200, 250, 300...`
  * **Text sequences:** Type `March`, drag down, and Sheets automatically generates `April, May, June, July, August...`

---

## W1_T2: Spreadsheet Formatting & Visual Presentation

A spreadsheet filled with unformatted raw numbers is difficult to interpret and prone to user error. Good formatting turns raw tables into readable reports.

### 1. Structural Adjustments
* **Inserting Rows/Columns:**
  * To create space for column titles, right-click Row `1` and select **Insert 1 row above**.
* **Defining Explicit Column Headings:**
  * Cell `A1`: `Month`
  * Cell `B1`: `Interest to be paid for the month`
  * Cell `C1`: `Total interest to be paid up to this month`
  * Cell `D1`: `Total money owed up to this month`

### 2. Text Wrapping Options
Long header titles often exceed cell boundaries:
1. **Overflow (Default):** Text spills over into adjacent empty cells. If the adjacent cell is filled, the text is abruptly hidden.
2. **Wrap:** Automatically adjusts the cell height, breaking long text into multiple readable lines within the same cell. *(Recommended for table headings)*.
3. **Clip:** Truncates text strictly at the column border without spilling over.

### 3. Column Width & Row Height Adjustments
* Hover over the boundary line between two column headers (e.g., between `B` and `C`).
* The cursor becomes a double-headed arrow.
* Click and drag to expand the column width, or **double-click** the boundary line to auto-fit the width to the longest text in that column.

### 4. Cell Styling & Visual Hierarchy
* **Fill Color:** Distinguish headers from data by selecting header cells (`A1:D1`) and applying a subtle background fill (e.g., *Light Green 3* from theme palette).
* **Font Styling:** Apply **Bold** (`Ctrl + B`) to headers.
* **Alignment:**
  * **Horizontal Alignment:** Align Left (standard for text), Center (recommended for codes, dates, and headers), or Right (standard for numerical values).
  * **Vertical Alignment:** Set to **Middle** so text sits symmetrically between top and bottom borders.

### 5. Number & Currency Formatting
* By default, a cell formatted as *Automatic* treats numbers as generic digits without context (`10000`, `50`).
* **Applying Currency Format:**
  * Select the relevant numeric cells (`B2:D14`).
  * Navigate to menu: **Format $\to$ Number $\to$ More Formats $\to$ More Currencies**.
  * Search and select **Indian Rupee (₹)**.
  * All selected numbers immediately display with currency symbols and two decimal places (e.g., `₹10,000.00`).

---

## W1_T3: Spreadsheet Formulae & Cell Referencing

Spreadsheets become computational engines when using dynamic formulae.

### 1. Anatomy of a Formula
* Every spreadsheet formula **must begin with an equals sign (`=`)**.
* Typing `=10000 * 0.5%` instructs the software to evaluate the mathematical expression and display the resulting value (`50`) in the cell, while preserving the underlying formula in the **Formula Bar**.
* **Standard Arithmetic Operators:**
  * Addition: `+`
  * Subtraction: `-`
  * Multiplication: `*` (Asterisk, `Shift + 8`)
  * Division: `/` (Forward slash)
  * Percentage: `%` (divides operand by 100)

### 2. Relative Cell Referencing
* Instead of hardcoding numbers into formulas, we reference the cell coordinates where the numbers reside.
* In our simple interest sheet:
  * In month 1 (Row 2, March): Total Interest in `C2` is `0`, Total Owed in `D2` is `10000`.
  * In month 2 (Row 3, April):
    * Monthly Interest in `B3` is `=10000 * 0.5%` ($\to 50$).
    * Total Accumulated Interest in `C3`: `=B3 + C2` (Current month's interest + Previous month's total interest $\to 50 + 0 = 50$).
* **How Relative Referencing Works with Autofill:**
  * When you drag the formula `=B3 + C2` down to Row 4, the software updates the row coordinates relative to the new position:
    * Row 4 becomes: `=B4 + C3` ($50 + 50 = 100$)
    * Row 5 becomes: `=B5 + C4` ($50 + 100 = 150$)
    * Row 6 becomes: `=B6 + C5` ($50 + 150 = 200$)
  * The relative relationship ("add the cell immediately to my left to the cell diagonally above-left") is maintained.

### 3. The Failure of Relative Referencing & The Need for Absolute Locking (`$`)

Now consider calculating **Total Money Owed** in Column `D`:
* In month 1 (March, Row 2), the initial loan amount is in cell `D2` (`₹10,000`).
* In month 2 (April, Row 3), Total Owed should be:
  $$\text{Initial Principal } (D2) + \text{Total Interest to Date } (C3)$$
* If you write the formula in `D3` purely with relative coordinates:
  `=D2 + C3` ($\to 10000 + 50 = 10050$)
* **What happens when you drag this formula down?**
  * In Row 4 (May), the formula becomes `=D3 + C4` ($10050 + 100 = 10150$).
  * In Row 5 (June), it becomes `=D4 + C5` ($10150 + 150 = 10300$).
  * In Row 6 (July), it becomes `=D5 + C6` ($10300 + 200 = 10500$).
  * **THIS IS COMPLETELY WRONG!** You are compounding already accumulated interest multiple times. The principal borrowed was ₹10,000, but the formula is shifting the principal base downward with every row!

#### The Solution: Absolute Referencing with the Dollar Sign (`$`)
* To force a cell coordinate to stay fixed (locked) when dragging a formula, place a **`$` (dollar sign)** in front of the column letter, the row number, or both.
* By rewriting cell `D3` as:
  ```excel
  =D$2 + C3
  ```
* When dragged down:
  * Row 4 becomes: `=D$2 + C4` ($10000 + 100 = ₹10,100$)
  * Row 5 becomes: `=D$2 + C5` ($10000 + 150 = ₹10,150$)
  * Row 6 becomes: `=D$2 + C6` ($10000 + 200 = ₹10,200$)
* `D$2` stays locked onto the initial principal of ₹10,000, while `C` increments naturally!

#### Summary of Cell Referencing Modes

| Reference Type | Syntax | Behavior When Dragged / Copied |
| :--- | :---: | :--- |
| **Relative** | `A1` | Both column and row change dynamically based on movement direction. |
| **Absolute** | `$A$1` | Both column and row are strictly locked; always points to `A1`. |
| **Mixed (Row Locked)** | `A$1` | Column changes if dragged horizontally; row stays locked at `1`. |
| **Mixed (Column Locked)** | `$A1` | Column stays locked at `A`; row changes if dragged vertically. |

---

## W1_T4: Data Management: Uploading, Downloading & File Formats

In practical data science workflows, you rarely enter all data by hand. You download external datasets, import them into analytical environments, process them, and export results.

### 1. Common Data Science File Formats

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 170" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- .csv Card -->
  <rect x="10" y="15" width="175" height="140" rx="10" fill="#34d399" fill-opacity="0.07" stroke="#34d399" stroke-width="1.6"/>
  <text x="97" y="42" fill="#34d399" font-size="13.5" font-weight="700" text-anchor="middle">.csv</text>
  <text x="97" y="60" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Comma-Separated Values</text>
  <text x="97" y="84" fill="#94a3b8" font-size="10" text-anchor="middle">Pure plain-text</text>
  <text x="97" y="101" fill="#94a3b8" font-size="10" text-anchor="middle">Universal compatibility</text>
  <text x="97" y="132" fill="#34d399" font-size="10.5" font-weight="700" text-anchor="middle">ML / Data Gold Standard</text>

  <!-- .xlsx Card -->
  <rect x="198" y="15" width="175" height="140" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="285" y="42" fill="#38bdf8" font-size="13.5" font-weight="700" text-anchor="middle">.xlsx</text>
  <text x="285" y="60" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Microsoft Excel</text>
  <text x="285" y="84" fill="#94a3b8" font-size="10" text-anchor="middle">Proprietary binary/XML</text>
  <text x="285" y="101" fill="#94a3b8" font-size="10" text-anchor="middle">Multiple sheets &amp; charts</text>
  <text x="285" y="132" fill="#38bdf8" font-size="10.5" font-weight="600" text-anchor="middle">Full Workbook Styling</text>

  <!-- .ods Card -->
  <rect x="386" y="15" width="175" height="140" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.5"/>
  <text x="473" y="42" fill="#a78bfa" font-size="13.5" font-weight="700" text-anchor="middle">.ods</text>
  <text x="473" y="60" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">OpenDocument Sheet</text>
  <text x="473" y="84" fill="#94a3b8" font-size="10" text-anchor="middle">Open-source standard</text>
  <text x="473" y="101" fill="#94a3b8" font-size="10" text-anchor="middle">LibreOffice / OpenOffice</text>
  <text x="473" y="132" fill="#a78bfa" font-size="10.5" font-weight="600" text-anchor="middle">Cross-Platform Open</text>

  <!-- .pdf Card -->
  <rect x="574" y="15" width="175" height="140" rx="10" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="661" y="42" fill="#f43f5e" font-size="13.5" font-weight="700" text-anchor="middle">.pdf</text>
  <text x="661" y="60" fill="currentColor" font-size="10.5" font-weight="600" text-anchor="middle">Portable Document</text>
  <text x="661" y="84" fill="#94a3b8" font-size="10" text-anchor="middle">Fixed static page layout</text>
  <text x="661" y="101" fill="#94a3b8" font-size="10" text-anchor="middle">Great for human reading</text>
  <text x="661" y="132" fill="#f43f5e" font-size="10.5" font-weight="700" text-anchor="middle">NOT Editable Data</text>
</svg>
</div>

#### `.csv` (Comma-Separated Values) — The Universal Gold Standard
* **Structure:** A plain text file where each line is a record, and fields in each record are separated by commas (`,`).

```text
StudentID,Name,Gender,Marks
101,Anjali,Female,88.5
102,Bernard,Male,76.0
```

* **Advantages:**
  * Extremely lightweight.
  * Platform and language independent: opens seamlessly in Google Sheets, Excel, Python (`pandas`), R, SQL, and text editors.
  * No formatting overhead or version compatibility issues.

#### Other Formats
* **`.xlsx`:** Default format for Microsoft Excel. Stores multiple tabs, formulas, chart objects, cell colors, and macros.
* **`.ods`:** OpenDocument Spreadsheet format used by open-source suites like LibreOffice Calc and Apache OpenOffice.
* **`.pdf`:** Formatted for fixed printing/reading. It cannot be directly manipulated as a live spreadsheet.

### 2. Sourcing Public Datasets: Open Government Data (`data.gov.in`)
* Data science students should work with real-world public data.
* The Government of India hosts **`data.gov.in`** (Open Government Data Platform), which provides datasets across agriculture, transportation, demographics, and economy.
* *Example workflow:*
  1. Search for *International Air Passenger & Traffic Data*.
  2. Select and download the dataset in `.csv` format.
  3. Verify file integrity and save it in a structured directory.

### 3. Importing External Data into Google Sheets
1. Open Google Sheets.
2. Navigate to **File $\to$ Open** (or press keyboard shortcut `Ctrl + O`).
3. Select the **Upload** tab.
4. Drag and drop the downloaded `.csv` file into the upload zone.
5. Google Sheets instantly parses the commas, formats the records into rows and columns, and generates a new working sheet.

### 4. Cloud Directory Management in Google Drive
* To keep academic projects organized:
  * Create dedicated directories in Google Drive (e.g., `IITM_BS / Stats1 / Week1_Tutorials`).
  * Move working spreadsheets into designated folders using the **Move** icon next to the document title.
  * Download local backup copies in `.xlsx` or `.csv` format via **File $\to$ Download**.

---

## Week 1 High-Yield Summary & Quick Revision Sheet

> [!IMPORTANT]
> **Week 1 Core Concepts at a Glance:**
> 1. **Statistics Definition:** The art and science of collecting, organizing, analyzing, interpreting, and presenting data to make decisions under uncertainty.
> 2. **Descriptive vs. Inferential:** Descriptive summarizes the known sample; Inferential draws conclusions about an unobserved population using probability.
> 3. **Population ($N$) vs. Sample ($n$):** Population is the complete group of interest; Sample is a representative subset. A census tests the entire population; sampling is used when a census is too costly, slow, or destructive.
> 4. **Representative Sample:** Must reflect all diverse subgroups of the population without bias.
> 5. **Variables vs. Constants:** Variables differ across observations; constants remain identical for all observations and possess zero explanatory power.
> 6. **NA vs. Zero ($0$):** $0$ is an observed numerical measurement; NA means the data was unobserved, missing, or logically not applicable. Never substitute NA with 0.
> 7. **Cross-Sectional vs. Time Series:** Cross-sectional observes many units at one time instant; Time Series tracks the same unit/variable across successive time points.
> 8. **Four Scales of Measurement (NOIR):**
>    * **Nominal:** Labels/names without order ($=, \neq$). Center: Mode. (e.g., Blood Group, Jersey No.)
>    * **Ordinal:** Ordered ranks with unequal/unknown intervals ($<, >$). Center: Median. (e.g., Ratings: Poor $\to$ Excellent)
>    * **Interval:** Equal intervals but **NO true zero** ($+, -$). Center: Mean. (e.g., Temperature in $^\circ\text{C}$, Calendar Years)
>    * **Ratio:** Equal intervals AND a **true absolute zero** ($+, -, \times, \div$). Center: Mean, Geometric Mean. (e.g., Height, Weight, Runs, Wickets)
> 9. **Spreadsheet Referencing:**
>    * Relative (`A1`): Adjusts row and column coordinates when dragged.
>    * Absolute (`$A$1`): Locks both column and row coordinates.
>    * Row Locked (`A$1`): Row coordinate `1` stays fixed when dragged vertically.

---

## Practice Questions & Self-Assessment

### Conceptual & Applied Questions

#### Question 1: Categorical or Numerical?
Classify each of the following variables as **Categorical** or **Numerical**:
1. Number of academic credits earned by a student.
2. Pin code of a student's permanent residence.
3. Flight departure delay in minutes.
4. Player jersey number in football.
5. Marital status of an employee.
6. Annual household electricity consumption in kilowatt-hours (kWh).

**Solution:**
1. **Numerical (Discrete):** Represents a countable mathematical quantity; addition and averages are meaningful.
2. **Categorical:** Although expressed in digits, PIN codes are geographical region labels. Averages make no sense.
3. **Numerical (Continuous):** Measurement of elapsed time.
4. **Categorical:** Numbers serve solely as identification labels.
5. **Categorical:** Labels indicating social categories {Single, Married, Divorced, Widowed}.
6. **Numerical (Continuous):** Measurement of physical electrical energy consumed.

---

#### Question 2: Identifying the Correct Scale of Measurement
For each variable, identify whether the measurement scale is **Nominal**, **Ordinal**, **Interval**, or **Ratio**:
1. Temperature of an engine in Fahrenheit ($^\circ\text{F}$).
2. Blood types in a hospital blood bank (A, B, AB, O).
3. The rank of universities in the NIRF ranking (1st, 2nd, 3rd...).
4. The time taken (in seconds) to complete an algorithmic task.
5. Customer satisfaction survey response: Strongly Disagree, Disagree, Neutral, Agree, Strongly Agree.
6. The year of establishment of an educational institution (e.g., 1959).
7. Monthly family income in Indian Rupees (₹).

**Solution:**
1. **Interval Scale:** Meaningful differences exist, but $0^\circ\text{F}$ does not represent total absence of heat.
2. **Nominal Scale**: Qualitative categories with no inherent hierarchy or ordering.
3. **Ordinal Scale:** Clear ordering exists ($1 < 2 < 3$), but the score gap between rank 1 and 2 is not equal to that between rank 2 and 3.
4. **Ratio Scale:** Equal intervals exist and $0\text{ seconds}$ represents a true absolute zero (zero elapsed time).
5. **Ordinal Scale:** Likert scales possess natural order, but psychological intervals between "Neutral" and "Agree" are not quantitatively uniform.
6. **Interval Scale:** Calendar years have equal intervals (1 year duration), but year 0 is an arbitrary convention, not the origin of time.
7. **Ratio Scale:** Monetary value has equal intervals and an absolute zero (₹0 indicates zero income).

---

#### Question 3: Interval vs. Ratio Reasoning
*A student claims: "Today in Delhi it is $40^\circ\text{C}$, and yesterday it was $20^\circ\text{C}$. Therefore, Delhi is twice as hot today as it was yesterday."*  
*Is the student's statement statistically valid? Explain why or why not.*

**Solution:**  
The student's statement is **statistically invalid**.
* Temperature measured in Celsius ($^\circ\text{C}$) is on an **Interval Scale**, which lacks a **True Absolute Zero**.
* $0^\circ\text{C}$ does not represent the absence of thermal energy; it is merely the freezing point of water.
* When converted to the absolute thermodynamic temperature scale (Kelvin), which has a true absolute zero:
  $$20^\circ\text{C} = 293.15\text{ K}, \quad 40^\circ\text{C} = 313.15\text{ K}$$
* The actual ratio of thermal energy is:
  $$\frac{313.15}{293.15} \approx 1.068$$
* Today is only approximately $6.8\%$ hotter in thermal energy, not $100\%$ hotter ("twice as hot"). Ratios are invalid on Interval scales.

---

#### Question 4: Spreadsheet Formula Mechanics
In a Google Sheet:
* Cell `B1` contains the annual inflation rate: `6%`.
* Column `A` (rows 3 to 10) lists projected expenses for various departments for the current year.
* In column `C`, you want to compute the inflation-adjusted expense for next year using the formula:
  $$\text{Next Year Expense} = \text{Current Expense} \times (1 + \text{Inflation Rate})$$
* You type a formula into cell `C3` and intend to drag it down through `C10`.
1. What formula should you enter in `C3` using relative and absolute references correctly?
2. What will go wrong if you write `=A3 * (1 + B1)` without any dollar signs?

**Solution:**
1. The correct formula is:
   ```excel
   =A3 * (1 + B$1)   or   =A3 * (1 + $B$1)
   ```
   * `A3` must remain **relative** so that when dragged down, it evaluates `A4`, `A5`, `A6`... for each respective department.
   * `B$1` must have its row coordinate **locked with `$`** so that it consistently points to the inflation rate in row 1.
2. If written as `=A3 * (1 + B1)`:
   * In cell `C4`, the formula becomes `=A4 * (1 + B2)`.
   * Because `B2` is either empty or contains non-numeric text, `B2` evaluates to 0, resulting in zero inflation adjustment (`A4 * 1 = A4`).
   * In subsequent rows (`B3`, `B4`...), the formula erroneously references unrelated expense figures instead of the inflation rate, producing wildly distorted calculations.
