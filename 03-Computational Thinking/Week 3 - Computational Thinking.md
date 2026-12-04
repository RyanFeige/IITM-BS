# Week 3: Tabular Datasets, Multi-Pass Iterations, Hypothesis Verification, Procedures, Parameters, Side Effects & Boolean Logic

**Course:** IIT Madras BS in Data Science & Applications — Computational Thinking (BSCS1001)  
**Instructors:** Prof. Madhavan Mukund & Prof. G. Venkatesh  
**Playlist Reference:** [Computational Thinking - IIT Madras BS](https://www.youtube.com/playlist?list=PLZ2ps__7DhBYSzaAFqpyQKqmoni-EefS7)  
**Target Audience:** Students & Data Science Learners (Explained in simple, intuitive words without omitting any computational rigor, formal proofs, dry-run tables, or exam edge cases)

---

## Table of Contents
1. [Course Overview & Week 3 Core Focus](#course-overview--week-3-core-focus)
2. [W3_L3.1: Presentation of Datasets in Table Form: Fixed vs. Variable Data](#w3_l31-presentation-of-datasets-in-table-form-fixed-vs-variable-data)
3. [W3_L3.2: Week 3 Tutorial 3.1 (Tabular Schemas & Relational Normalization)](#w3_l32-week-3-tutorial-31-tabular-schemas--relational-normalization)
4. [W3_L3.3: Below-Average Students in Two Non-Nested Iterations & Grade Allocation](#w3_l33-below-average-students-in-two-non-nested-iterations--grade-allocation)
5. [W3_L3.4: Week 3 Tutorial 3.2 (Card Mechanics in Multi-Pass Iterations)](#w3_l34-week-3-tutorial-32-card-mechanics-in-multi-pass-iterations)
6. [W3_L3.5: Systematic Hypothesis Verification: Word Length vs. Frequency](#w3_l35-systematic-hypothesis-verification-word-length-vs-frequency)
7. [W3_L3.6: Three Prizes Problem: Designing Fair Student Reward Systems](#w3_l36-three-prizes-problem-designing-fair-student-reward-systems)
8. [W3_L3.7: Introduction to Procedures & Parameters](#w3_l37-introduction-to-procedures--parameters)
9. [W3_L3.8: Pseudocode for Procedures & Parameters | Part 1](#w3_l38-pseudocode-for-procedures--parameters--part-1)
10. [W3_L3.9: Pseudocode for Procedures & Parameters | Part 2 (Finding Top Students)](#w3_l39-pseudocode-for-procedures--parameters--part-2-finding-top-students)
11. [W3_L3.10: Week 3 Tutorial 3.3 (Procedure Errors & Debugging with Big Bazaar Example)](#w3_l310-week-3-tutorial-33-procedure-errors--debugging-with-big-bazaar-example)
12. [W3_L3.11: Pseudocode for Three Prizes Problem (Full Algorithmic Synthesis)](#w3_l311-pseudocode-for-three-prizes-problem-full-algorithmic-synthesis)
13. [W3_L3.12: Side Effects of Procedures & State Restoration](#w3_l312-side-effects-of-procedures--state-restoration)
14. [Week 3 Practice Assignment Walkthrough & Worked Problems](#week-3-practice-assignment-walkthrough--worked-problems)
15. [Week 3 Graded Assignment Walkthrough & Detailed Solutions (Questions 1–10)](#week-3-graded-assignment-walkthrough--detailed-solutions-questions-110)
16. [Week 3 High-Yield Summary & Exam Cheat Sheet](#week-3-high-yield-summary--exam-cheat-sheet)

---

## Course Overview & Week 3 Core Focus

In **Week 1**, we laid the foundation of algorithmic thinking using the **Two-Pile Card Model** (`Pile 1` $\to$ `Pile 2`), learning sequential reads, accumulators, counters, and basic filtering.  
In **Week 2**, we introduced **conditional termination** (early loop exits), **single-pass maximum/minimum** tracking, tracking associated metadata, local sentence/store boundary resets, running frequency tallies, and formal pseudocode syntax.

**Week 3 elevates our computational perspective from basic linear scripts to modular, multi-pass, relational program architecture:**
1. **Data Organization (Fixed vs. Variable Schemas):** How real-world entities are mapped to flat tables vs. multi-table master-detail models to avoid memory waste and rigid constraints.
2. **Sequential Multi-Pass Algorithms ($O(N) + O(N)$):** Why problems involving relative metrics (like class averages) fundamentally require **two non-nested passes**, and how to safely manage physical card deck states between iterations.
3. **Data-Driven Hypothesis Verification:** How computational thinking operationalizes the scientific method by converting empirical hypotheses (e.g., *Zipf's Law: shorter words are used more frequently*) into systematic binning, filtering, and statistical aggregations.
4. **Algorithmic Fairness (The Three Prizes Problem):** Translating institutional equity policies (e.g., ensuring diverse recognition across subjects without letting a single superstar monopolize all awards) into clean sequential exclusion logic.
5. **Procedural Abstraction & Modularity:** Decomposing monolithic scripts into self-contained, parameterized **Procedures**, understanding formal vs. actual arguments, return values, and execution call stacks.
6. **The Danger of Side Effects:** Identifying when procedures mutate external global state (especially exhausting the input card pile `Pile 1`) and mastering state restoration idioms to prevent catastrophic downstream bugs.
7. **Rigorous Debugging & Error Identification:** Diagnosing variable re-initialization bugs, off-by-one initialization errors (`count = 1`), incorrect boolean short-circuits, and misplaced return statements.

---

## W3_L3.1: Presentation of Datasets in Table Form: Fixed vs. Variable Data

### 1. Intuition: Why Tabular Organization?
Until now, we envisioned data as a physical stack of index cards (`Pile 1`). However, in computer science and data analytics, we organize collections of cards into **structured tables**:
* **Row (Tuple / Record):** Corresponds to exactly one physical card (an individual entity: one student, one retail bill, or one word).
* **Column (Field / Attribute):** Corresponds to a specific labeled piece of information printed on that card (e.g., `Name`, `Gender`, `TotalBillAmount`).

When designing a database or data layout, real-world data presents two distinct structural natures: **Fixed Data** and **Variable Data**.

---

### 2. Fixed Data (Flat Rectangular Schema)

> [!NOTE]
> **Definition:** A dataset has a **fixed schema** when *every single record in the domain has the exact same set of attributes*, each taking a single scalar value.

#### Canonical Example: The `Scores` Dataset
Every enrolled student has exactly one name, one gender, one city, and scores in exactly three subjects:
$$\text{Schema: } \langle \text{RollNo}, \text{Name}, \text{Gender}, \text{City}, \text{Mathematics}, \text{Physics}, \text{Chemistry}, \text{Total} \rangle$$

| RollNo | Name | Gender | City | Mathematics | Physics | Chemistry | Total |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 101 | Aravind | M | Chennai | 85 | 92 | 88 | 265 |
| 102 | Bhavana | F | Coimbatore | 94 | 89 | 95 | 278 |
| 103 | Charan | M | Madurai | 72 | 68 | 75 | 215 |

**Computational Characteristics:**
* **Uniform Width:** Every row occupies the exact same number of bytes in memory.
* **Direct Access:** Finding student $i$'s Physics mark takes $O(1)$ constant time via row-column indexing: `Table[i].Physics`.
* **Single Rectangular Array:** Directly represented as a 2D matrix or flat table.

---

### 3. Variable Data (Variable-Length Nested Records)

> [!WARNING]
> **The Problem:** In many real-world scenarios, an entity does *not* contain a fixed number of properties. Individual records contain variable lists of sub-items.

#### Canonical Example: The `Shopping Bills` Dataset
Consider a grocery store transaction:
* Customer A buys 2 items: `[Milk, Bread]`
* Customer B buys 5 items: `[Apples, Rice, Sugar, Tea, Oil]`
* Customer C buys 20 items: `[Household groceries, stationary, clothing]`

If we attempt to represent this in a single flat table with fixed columns:
$$\text{Flawed Schema: } \langle \text{BillNo}, \text{Shop}, \text{Date}, \text{Item1}, \text{Price1}, \text{Item2}, \text{Price2}, \dots, \text{ItemN}, \text{PriceN} \rangle$$

**Why Flat Representation Fails for Variable Data:**
1. **Severe Memory Waste (Sparse Table):** If the maximum items any customer bought is 50, every row must allocate 50 item columns. A customer buying 1 pack of chewing gum has 49 empty (`NULL`) column slots.
2. **Arbitrary Column Caps:** What happens when Customer D buys 51 items? The rigid table layout breaks down or truncates valid data.
3. **Complex Algorithmic Filtering:** To answer *"Did this bill contain Milk?"*, the algorithm cannot check a single column `Item`; it must execute a loop across `Item1, Item2, ..., Item50`.

---

### 4. The Computational Solution: Relational Decomposition (Two-Table Model)

Computational Thinking resolves variable data by splitting the structure into **two connected tables** linked by an identifier (**Foreign Key**):

```mermaid
erDiagram
    MASTER_BILLS ||--o{ BILL_ITEMS : contains
    MASTER_BILLS {
        int BillNo PK
        string ShopName
        string Date
        string CustomerName
        float TotalBillAmount
    }
    BILL_ITEMS {
        int BillNo FK
        string ItemName
        string Category
        int Quantity
        float Price
    }
```

1. **Master Table (`Shopping_Bills_Summary`):** Stores entity-level fixed attributes. Exactly **one row per bill**.
   * Fields: `BillNo` (Primary Key), `ShopName`, `Date`, `CustomerName`, `TotalBillAmount`.
2. **Detail Table (`Bill_Line_Items`):** Stores item-level variable attributes. Exactly **one row per purchased item**.
   * Fields: `BillNo` (Foreign Key), `ItemName`, `Category`, `Quantity`, `UnitPrice`.

#### Example Demonstration:
**Master Table:**
| BillNo | ShopName | Date | TotalBillAmount |
| :---: | :---: | :---: | :---: |
| B001 | Big Bazaar | 2026-10-10 | 450 |
| B002 | SV Stores | 2026-10-10 | 120 |

**Detail Table:**
| BillNo | ItemName | Category | Quantity | UnitPrice |
| :---: | :---: | :---: | :---: | :---: |
| B001 | Basmati Rice | Grocery | 1 | 250 |
| B001 | Cooking Oil | Grocery | 1 | 200 |
| B002 | Milk | Dairy | 2 | 30 |
| B002 | Biscuits | Bakery | 2 | 30 |

> [!TIP]
> **Key Insight:** Bill `B001` has 2 rows in the detail table; Bill `B002` also has 2 rows. If Bill `B003` has 100 items, it simply adds 100 rows to the Detail Table without altering the Master Table's width or wasting a single byte!

---

## W3_L3.2: Week 3 Tutorial 3.1 (Tabular Schemas & Relational Normalization)

### 1. Tracing Relational Questions
In Tutorial 3.1, students learn how to query and manipulate the Two-Table shopping representation.

#### Problem 1: Counting Distinct Bills vs. Counting Items
Suppose an algorithm iterates through the Detail Table to count how many purchases involved `'Bakery'` items:
* If Bill `B001` has 3 distinct bakery items (`Bread`, `Cake`, `Cookies`), looping naively over the Detail Table will increment the counter **3 times**!
* But does that mean 3 bills had bakery items? **No!** Only **one bill** (`B001`) was responsible.

**Algorithmic Guard Pattern (Tracking Last Processed Bill):**
```text
Count = 0
LastBill = None
while (DetailTable has more rows) {
    Read row X
    if (X.Category == "Bakery") {
        if (X.BillNo != LastBill) {
            Count = Count + 1
            LastBill = X.BillNo
        }
    }
    Move X to DetailTable_Processed
}
```
*Note:* This clean logic requires the Detail Table to be sorted or grouped by `BillNo`. If unsorted, we must maintain a set of visited bill IDs or join with the Master Table.

---

### 2. Summary of Table Representations

| Dimension | Flat Table (Single Schema) | Master-Detail (Relational Model) |
| :--- | :--- | :--- |
| **Best suited for** | Uniform, fixed-attribute records (`Scores`) | Nested, hierarchical, variable records (`Bills`) |
| **Memory efficiency** | High for fixed; extremely poor for variable | Optimal; zero wasted `NULL` cells |
| **Search complexity for items** | Wide iteration across $N$ columns | Simple linear filter down a single column (`ItemName`) |
| **Cardinality** | 1 card = 1 row | 1 master card = 1 row; 1 master card = $k$ detail rows |

---

## W3_L3.3: Below-Average Students in Two Non-Nested Iterations & Grade Allocation

### 1. The Fundamental Algorithmic Barrier

> [!IMPORTANT]
> **The Problem:** Count how many students scored below the class average total mark, and assign them remedial counseling or Grade 'D'.

Can this task be completed in a **single pass** over the physical card deck `Pile 1`?

**Mathematical Proof of Impossibility in a Single Pass (without buffering):**
* Let student marks be $M_1, M_2, \dots, M_N$.
* The class average is defined as:
  $$\text{Avg} = \frac{1}{N} \sum_{i=1}^{N} M_i$$
* To determine whether student 1 satisfies $M_1 < \text{Avg}$, the algorithm must know $\text{Avg}$.
* But $\text{Avg}$ depends on $M_N$ (the mark on the very last card in `Pile 1`).
* When the computer is looking at Card 1, Card $N$ is buried at the bottom of `Pile 1`. It is physically and computationally unknown.
* Therefore, **a single linear scan cannot compare any individual card against the aggregate average of the whole dataset.**

---

### 2. The Solution: Two Sequential (Non-Nested) Iterations

Instead of using a computationally expensive nested loop ($O(N^2)$), we perform **two independent, sequential passes**:

```mermaid
flowchart TD
    subgraph Pass1 ["Pass 1: Compute Aggregate Average (O(N))"]
        P1_Start(["Start Pass 1"]) --> Init1["Sum = 0, Count = 0"]
        Init1 --> Check1{"Pile 1 has cards?"}
        Check1 -- "Yes" --> Read1["Read top card X<br/>Sum = Sum + X.Total<br/>Count = Count + 1"]
        Read1 --> Move1["Move X to Pile 2"]
        Move1 --> Check1
        Check1 -- "No" --> CalcAvg["Avg = Sum / Count"]
    end

    subgraph Transfer ["Deck Reset Phase"]
        CalcAvg --> ResetCards["Transfer ALL cards<br/>from Pile 2 back to Pile 1"]
    end

    subgraph Pass2 ["Pass 2: Filter Below-Average Students (O(N))"]
        ResetCards --> Init2["below_avg_count = 0"]
        Init2 --> Check2{"Pile 1 has cards?"}
        Check2 -- "Yes" --> Read2["Read top card X from Pile 1"]
        Read2 --> Compare{"X.Total < Avg?"}
        Compare -- "Yes" --> Inc["below_avg_count = below_avg_count + 1"]
        Compare -- "No" --> Move2["Move X to Pile 2"]
        Inc --> Move2
        Move2 --> Check2
        Check2 -- "No" --> Done(["Output below_avg_count<br/>Stop"])
    end
```

### 3. Formal Pseudocode: Two-Pass Below-Average Algorithm

```text
// ==========================================
// PASS 1: Calculate Class Average
// ==========================================
Sum = 0
Count = 0

while (Pile 1 has more cards) {
    Read the top card X from Pile 1
    Sum = Sum + X.Total
    Count = Count + 1
    Move X to Pile 2
}

if (Count > 0) {
    Avg = Sum / Count
} else {
    Avg = 0
}

// ==========================================
// RESET DECK: Restore cards to Pile 1
// ==========================================
while (Pile 2 has more cards) {
    Read the top card Y from Pile 2
    Move Y to Pile 1
}

// ==========================================
// PASS 2: Compare each card against Avg
// ==========================================
below_avg_count = 0

while (Pile 1 has more cards) {
    Read the top card X from Pile 1
    if (X.Total < Avg) {
        below_avg_count = below_avg_count + 1
    }
    Move X to Pile 2
}
```

### 4. Computational Efficiency: Non-Nested vs. Nested
* **Nested Approach ($O(N^2)$):** For every card, scan the entire deck to compute average $\implies N \times N = N^2$ operations. For 10,000 cards: $100,000,000$ operations!
* **Non-Nested Approach ($O(N)$):**
  $$\text{Pass 1 Operations} = N$$
  $$\text{Deck Reset Operations} = N$$
  $$\text{Pass 2 Operations} = N$$
  $$\text{Total Time} = N + N + N = 3N \implies O(N) \text{ (Linear Time)}$$
  For 10,000 cards: only $30,000$ operations. A **3,300x speedup**!

---

### 5. Grade Allocation Models
Once aggregate metrics (Average $\mu$, Standard Deviation $\sigma$, or Max/Min) are determined, grading procedures apply one of two schemes:

1. **Absolute Grading (Fixed Cutoffs):**
   * $\text{Total} \ge 90 \implies \text{Grade A}$
   * $80 \le \text{Total} < 90 \implies \text{Grade B}$
   * $70 \le \text{Total} < 80 \implies \text{Grade C}$
   * $\text{Total} < 70 \implies \text{Grade D}$
   * *Property:* Independent of class performance. If an exam is very difficult, 90% of students might get Grade D.

2. **Relative Grading (Norm-Referenced Cutoffs):**
   * $\text{Total} \ge \text{Avg} + 15 \implies \text{Grade S}$
   * $\text{Avg} \le \text{Total} < \text{Avg} + 15 \implies \text{Grade A}$
   * $\text{Avg} - 15 \le \text{Total} < \text{Avg} \implies \text{Grade B}$
   * $\text{Total} < \text{Avg} - 15 \implies \text{Grade C}$
   * *Property:* Requires a two-pass architecture. Grades adapt dynamically to test difficulty.

---

## W3_L3.4: Week 3 Tutorial 3.2 (Card Mechanics in Multi-Pass Iterations)

In Tutorial 3.2, the instructors highlight three critical **exam traps** when constructing multi-pass algorithms:

### Trap 1: The Vanishing Deck (Forgetting to Reset Pile 2 to Pile 1)
```text
// Pass 1 ends: Pile 1 is EMPTY, Pile 2 contains ALL cards
Avg = Sum / Count

// BUG: Attempting Pass 2 directly on Pile 1!
while (Pile 1 has more cards) {   // EVALUATES TO FALSE ON FIRST CHECK!
    ...
}
```
> [!CAUTION]
> **The Bug:** At the end of Pass 1, `Pile 1` contains exactly 0 cards. If you forget the deck transfer loop (`Move Pile 2 to Pile 1`), the loop condition `Pile 1 has more cards` immediately evaluates to `False`. Pass 2 never runs, and `below_avg_count` returns `0` regardless of the data!

### Trap 2: Re-initializing the Target Variable Inside Pass 2
```text
while (Pile 1 has more cards) {
    below_avg_count = 0  // FATAL BUG: Resetting counter inside loop body!
    Read top card X from Pile 1
    if (X.Total < Avg) {
        below_avg_count = below_avg_count + 1
    }
    Move X to Pile 2
}
```
> [!WARNING]
> If `below_avg_count` is re-initialized inside the loop, it gets wiped on every iteration. At the end of the algorithm, it will only register whether the *very last card* was below average (`0` or `1`), discarding all previous counts!

### Trap 3: Card Inversion During Transfer
* When cards move from `Pile 1` to `Pile 2`, the order of cards is **reversed** (First-In, Last-Out / Stack behavior).
* When transferred from `Pile 2` back to `Pile 1`, the order is **reversed again**, perfectly restoring the original chronological sequence!

---

## W3_L3.5: Systematic Hypothesis Verification: Word Length vs. Frequency

### 1. Computational Thinking as a Scientific Tool
In computational linguistics and data science, we often test intuitive hypotheses against real text corpora (such as the *Swami and Friends* text dataset).

#### The Hypothesis Under Investigation:
> **Hypothesis:** *"In natural language, shorter words appear much more frequently than longer words."* (A classic formulation of Zipf's Law).

How do we systematically verify or refute this hypothesis using algorithmic card operations?

```mermaid
flowchart LR
    Hypo["Formulate Hypothesis<br/>(Short words have higher frequency)"] --> DefineBins["Define Metric & Bins<br/>Short: Length <= 4<br/>Long: Length > 4"]
    DefineBins --> SinglePass["Iterate Over Words Dataset<br/>Compute Total Frequencies & Word Counts"]
    SinglePass --> DeriveAvgs["Compute Group Averages<br/>AvgFreq_Short vs AvgFreq_Long"]
    DeriveAvgs --> Decision{"AvgFreq_Short ><br/>AvgFreq_Long?"}
    Decision -- "Yes" --> Verified["Hypothesis Confirmed"]
    Decision -- "No" --> Refuted["Hypothesis Refuted"]
```

---

### 2. Algorithmic Formulation

We partition words into two categories:
1. **Short Words:** $\text{LetterCount} \le 4$
2. **Long Words:** $\text{LetterCount} > 4$

For each category, we track:
* Total frequency sum ($\text{SumFreq}_{\text{short}}, \text{SumFreq}_{\text{long}}$)
* Total number of distinct words ($\text{Count}_{\text{short}}, \text{Count}_{\text{long}}$)

```text
SumFreq_Short = 0, Count_Short = 0
SumFreq_Long = 0, Count_Long = 0

while (Pile 1 has more cards) {
    Read the top card X from Pile 1
    
    if (X.LetterCount <= 4) {
        SumFreq_Short = SumFreq_Short + X.Frequency
        Count_Short = Count_Short + 1
    } else {
        SumFreq_Long = SumFreq_Long + X.Frequency
        Count_Long = Count_Long + 1
    }
    
    Move X to Pile 2
}

// Compute average appearances per word in each category
if (Count_Short > 0) {
    AvgFreq_Short = SumFreq_Short / Count_Short
} else {
    AvgFreq_Short = 0
}

if (Count_Long > 0) {
    AvgFreq_Long = SumFreq_Long / Count_Long
} else {
    AvgFreq_Long = 0
}

// Evaluate Hypothesis
if (AvgFreq_Short > AvgFreq_Long) {
    Hypothesis_Supported = True
} else {
    Hypothesis_Supported = False
}
```

### 3. Dry-Run Trace on Sample Text
Consider a miniature dataset of 5 words:
1. `"the"`: `LetterCount = 3`, `Frequency = 45`
2. `"cricket"`: `LetterCount = 7`, `Frequency = 4`
3. `"in"`: `LetterCount = 2`, `Frequency = 30`
4. `"school"`: `LetterCount = 6`, `Frequency = 8`
5. `"a"`: `LetterCount = 1`, `Frequency = 50`

| Card | Word | LetterCount | Frequency | Short/Long | `SumFreq_Short` | `Count_Short` | `SumFreq_Long` | `Count_Long` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | `"the"` | 3 | 45 | Short | 45 | 1 | 0 | 0 |
| 2 | `"cricket"` | 7 | 4 | Long | 45 | 1 | 4 | 1 |
| 3 | `"in"` | 2 | 30 | Short | 75 | 2 | 4 | 1 |
| 4 | `"school"` | 6 | 8 | Long | 75 | 2 | 12 | 2 |
| 5 | `"a"` | 1 | 50 | Short | 125 | 3 | 12 | 2 |

**Final Calculations:**
$$\text{AvgFreq}_{\text{Short}} = \frac{125}{3} \approx 41.67$$
$$\text{AvgFreq}_{\text{Long}} = \frac{12}{2} = 6.00$$
$$\text{Comparison: } 41.67 > 6.00 \implies \text{Hypothesis is strongly supported!}$$

---

## W3_L3.6: Three Prizes Problem: Designing Fair Student Reward Systems

### 1. The Real-World Dilemma
A school decides to award annual academic prizes across three core STEM subjects:
* **Prize 1:** Best performance in **Mathematics**
* **Prize 2:** Best performance in **Physics**
* **Prize 3:** Best performance in **Chemistry**

#### The Naive Implementation & Its Failure
If we write three independent loops to find the highest scorer in each subject:
```text
Math_Winner = FindMax(Pile, "Mathematics")
Physics_Winner = FindMax(Pile, "Physics")
Chemistry_Winner = FindMax(Pile, "Chemistry")
```
**The Equity Failure:** What if student *Aditi* scores the highest in Mathematics (99), Physics (98), AND Chemistry (97)?
* Under the naive algorithm, Aditi sweeps all three prizes.
* Other hard-working students receive zero institutional recognition.
* **School Policy Constraint:** *To encourage broad excellence, no single student may receive more than one prize. Exactly three distinct students must be awarded prizes.*

---

### 2. Algorithmic Formulation: Priority-Based Exclusion Logic

To enforce "at most one prize per student", we establish an **ordered precedence**:
1. **First Award (Mathematics):** Find the student with the absolute highest Mathematics score.
   $$\text{Winner}_{\text{Math}} = \text{Top scorer in Math}$$
2. **Second Award (Physics):** Find the top Physics scorer, but **exclude** $\text{Winner}_{\text{Math}}$ from consideration!
   $$\text{Winner}_{\text{Phys}} = \text{Top scorer in Physics subject to } (\text{Student} \ne \text{Winner}_{\text{Math}})$$
3. **Third Award (Chemistry):** Find the top Chemistry scorer, but **exclude both** previous winners!
   $$\text{Winner}_{\text{Chem}} = \text{Top scorer in Chem subject to } (\text{Student} \ne \text{Winner}_{\text{Math}} \text{ AND } \text{Student} \ne \text{Winner}_{\text{Phys}})$$

```mermaid
flowchart TD
    Start(["Start Prize Allocation"]) --> Pass1["Pass 1: Find Math Topper<br/>(Unrestricted)"]
    Pass1 --> Award1["Award Math Prize to Winner 1"]
    Award1 --> Pass2["Pass 2: Find Physics Topper<br/>EXCLUDING Winner 1"]
    Pass2 --> Award2["Award Physics Prize to Winner 2"]
    Award2 --> Pass3["Pass 3: Find Chemistry Topper<br/>EXCLUDING Winner 1 and Winner 2"]
    Pass3 --> Award3["Award Chemistry Prize to Winner 3"]
    Award3 --> Term(["3 Distinct Students Awarded!"])
```

---

### 3. Step-by-Step Execution Table on a Sample Class
Consider 5 students with the following score cards:

| Name | Mathematics | Physics | Chemistry |
| :---: | :---: | :---: | :---: |
| **Aditi** | **99** | **98** | **97** |
| **Bikram** | 95 | 96 | 90 |
| **Chitra** | 90 | 92 | **96** |
| **David** | 92 | 88 | 85 |
| **Esha** | 85 | 94 | 92 |

* **Step 1 (Math Allocation):**
  * Maximum Math mark is `99` (Aditi).
  * $\text{Prize 1 (Math)} \to \mathbf{Aditi}$.
* **Step 2 (Physics Allocation):**
  * Eligible candidates: Bikram (96), Chitra (92), David (88), Esha (94). (*Aditi is excluded!*)
  * Highest Physics score among eligible is `96` (Bikram).
  * $\text{Prize 2 (Physics)} \to \mathbf{Bikram}$.
* **Step 3 (Chemistry Allocation):**
  * Eligible candidates: Chitra (96), David (85), Esha (92). (*Aditi and Bikram are excluded!*)
  * Highest Chemistry score among eligible is `96` (Chitra).
  * $\text{Prize 3 (Chemistry)} \to \mathbf{Chitra}$.

**Final Outcome:**
$$\text{Math: Aditi (99)} \quad | \quad \text{Physics: Bikram (96)} \quad | \quad \text{Chemistry: Chitra (96)}$$
Three distinct students are honored fairly without duplicate awards!

---

## W3_L3.7: Introduction to Procedures & Parameters

### 1. Why Do We Need Procedures?
In the Three Prizes Problem above, notice that we had to find the maximum scorer **three separate times**.
* If we write out the full `while` loop, initialization, comparisons, and deck resets three times, our code becomes bloated, repetitive, and error-prone.
* **The Software Engineering Principle:** **DRY (Don't Repeat Yourself)**.

> [!NOTE]
> **Definition:** A **Procedure** (also known as a function, subroutine, or method) is an independent, self-contained block of instructions that performs a specific sub-task. It can be invoked (called) repeatedly from different parts of a program.

### 2. Anatomy of a Procedure

```mermaid
flowchart LR
    Caller["Main Program / Caller"] -- "Passes Arguments<br/>(e.g., Pile 1, 'Physics')" --> Proc["Procedure: FindMax"]
    Proc -- "Executes Subroutine Logic" --> Compute["Local Scratchpad<br/>max_val, topper"]
    Compute -- "Returns Result<br/>(e.g., 'Bikram')" --> Caller
```

A procedure definition consists of four essential parts:
1. **Procedure Name:** A descriptive identifier (e.g., `ComputeAverage`, `FindTopper`).
2. **Parameters (Formal Inputs):** Placeholder variables that receive values from the caller when the procedure is executed.
3. **Procedure Body:** The sequence of computational steps, local variables, and loops that perform the work.
4. **Return Statement:** The command that terminates the procedure and sends a calculated result back to the caller.

---

### 3. Parameters: Formal vs. Actual

* **Formal Parameters:** The variable names declared in the procedure definition header.
  * *Example:* In `Procedure FindMax(CardPile, SubjectName)`, `CardPile` and `SubjectName` are formal parameters.
* **Actual Parameters (Arguments):** The concrete values or variables passed into the procedure when invoked by the caller.
  * *Example:* In `winner = FindMax(Pile 1, "Mathematics")`, `Pile 1` and `"Mathematics"` are actual parameters.

---

## W3_L3.8: Pseudocode for Procedures & Parameters | Part 1

Let us formalize procedures in standardized IITM pseudocode syntax.

### 1. Example 1: `ComputeAverage`
A procedure that accepts a pile of cards and returns the arithmetic mean of student total scores.

```text
Procedure ComputeAverage(Pile)
    Sum = 0
    Count = 0
    while (Pile has more cards) {
        Read the top card X from Pile
        Sum = Sum + X.Total
        Count = Count + 1
        Move X to TempPile
    }
    
    // Restore cards to original Pile (Avoiding Side Effects!)
    while (TempPile has more cards) {
        Read the top card Y from TempPile
        Move Y to Pile
    }
    
    if (Count > 0) {
        Avg = Sum / Count
    } else {
        Avg = 0
    }
    
    return (Avg)
End ComputeAverage
```

---

### 2. Example 2: Parameterized Threshold Counter
A procedure that counts how many cards in a pile exceed a user-specified threshold in a given subject:

```text
Procedure CountAboveThreshold(Pile, Subject, Cutoff)
    Count = 0
    while (Pile has more cards) {
        Read the top card X from Pile
        
        // Dynamic subject attribute check
        if (Subject == "Mathematics" and X.Mathematics > Cutoff) {
            Count = Count + 1
        }
        if (Subject == "Physics" and X.Physics > Cutoff) {
            Count = Count + 1
        }
        if (Subject == "Chemistry" and X.Chemistry > Cutoff) {
            Count = Count + 1
        }
        
        Move X to TempPile
    }
    
    // Restore cards
    while (TempPile has more cards) {
        Move top card of TempPile to Pile
    }
    
    return (Count)
End CountAboveThreshold
```

**Caller Invocation:**
```text
high_math = CountAboveThreshold(Pile 1, "Mathematics", 90)
high_phys = CountAboveThreshold(Pile 1, "Physics", 85)
```

---

## W3_L3.9: Pseudocode for Procedures & Parameters | Part 2 (Finding Top Students)

In Part 2, we develop the specialized procedure required to cleanly solve the Three Prizes problem: finding the top student in a subject **while excluding previously awarded students**.

### 1. The Exclusion-Aware Topper Procedure

```text
Procedure FindTopperWithExclusion(Pile, Subject, Excluded1, Excluded2)
    max_mark = -1
    topper_name = "None"
    
    while (Pile has more cards) {
        Read the top card X from Pile
        
        // Check if current student is eligible (not excluded)
        if (X.Name != Excluded1 and X.Name != Excluded2) {
            
            // Determine marks based on requested subject
            current_mark = 0
            if (Subject == "Mathematics") { current_mark = X.Mathematics }
            if (Subject == "Physics")     { current_mark = X.Physics }
            if (Subject == "Chemistry")   { current_mark = X.Chemistry }
            
            // Update running maximum
            if (current_mark > max_mark) {
                max_mark = current_mark
                topper_name = X.Name
            }
        }
        
        Move X to TempPile
    }
    
    // Restore original card pile
    while (TempPile has more cards) {
        Move top card of TempPile to Pile
    }
    
    return (topper_name)
End FindTopperWithExclusion
```

---

## W3_L3.10: Week 3 Tutorial 3.3 (Procedure Errors & Debugging with Big Bazaar Example)

Tutorial 3.3 examines common bugs in procedure implementation through a practical retail billing problem.

### 1. The Big Bazaar Specification
* **Objective:** Write a procedure `countBills(Y, Pile 1)` that accepts a target bill card `Y` and a collection of bills `Pile 1`.
* **Goal:** Return `True` if `Y.TotalBillAmount` is strictly greater than the average bill amount of the *specific shop* where `Y` was issued (`Y.ShopName`). Otherwise, return `False`.

### 2. Flawed Implementation (Full of Bugs)
Examine the following buggy pseudocode:

```text
1:  Procedure countBills(Y, Pile 1)
2:      avg = 0, count = 1, amount = 0
3:      while (Pile 1 has more cards) {
4:          Read top card X from Pile 1
5:          if (X.ShopName == "Big Bazaar") {
6:              amount = amount + X.TotalBillAmount
7:              count = count + 1
8:          }
9:          Move X to Pile 2
10:     }
11:     avg = amount / count
12:     if (Y.TotalBillAmount >= avg) {
13:         return (True)
14:     }
15:     return (False)
16: End countBills
```

### 3. Systematic Debugging & Error Identification

Let us analyze the mistakes line by line:

> [!CAUTION]
> #### Error 1: Line 2 — Initializing `count = 1`
> * **The Bug:** `count` is initialized to `1` instead of `0`.
> * **Consequence:** If there are 4 Big Bazaar bills with total spending ₹400, `count` increments 4 times to `5`. The calculated average becomes $\frac{400}{5} = ₹80$ instead of $\frac{400}{4} = ₹100$. This introduces an artificial off-by-one division error that skews the average downwards!

> [!CAUTION]
> #### Error 2: Line 5 — Hardcoded Store Name (`"Big Bazaar"`)
> * **The Bug:** Line 5 checks `if (X.ShopName == "Big Bazaar")`.
> * **Consequence:** What if card `Y` comes from `"SV Stores"` or `"Spencer's"`? The procedure still computes the average of Big Bazaar!
> * **Correction:** It must compare against card `Y`'s shop: `if (X.ShopName == Y.ShopName)`.

> [!CAUTION]
> #### Error 3: Line 12 — Non-Strict Inequality (`>=` vs. `>`)
> * **The Bug:** The specification demands checking if `Y.TotalBillAmount` is *strictly greater than* the shop average.
> * **Consequence:** Line 12 checks `>=`. If a bill is exactly equal to the average, it mistakenly returns `True`.
> * **Correction:** `if (Y.TotalBillAmount > avg)`.

> [!CAUTION]
> #### Error 4: Line 9 — Side Effect (Emptying `Pile 1`)
> * **The Bug:** All cards from `Pile 1` are moved to `Pile 2` and never returned.
> * **Consequence:** If the caller invokes `countBills` again, `Pile 1` is completely empty!

---

## W3_L3.11: Pseudocode for Three Prizes Problem (Full Algorithmic Synthesis)

Combining our modular procedures and exclusion logic, here is the complete, production-grade pseudocode for the Three Prizes problem:

```text
// ========================================================
// Main Program: Three Prizes Allocation
// ========================================================

// Step 1: Allocate Mathematics Prize (No exclusions)
Math_Winner = FindTopperWithExclusion(Pile 1, "Mathematics", "None", "None")

// Step 2: Allocate Physics Prize (Exclude Math winner)
Phys_Winner = FindTopperWithExclusion(Pile 1, "Physics", Math_Winner, "None")

// Step 3: Allocate Chemistry Prize (Exclude Math and Physics winners)
Chem_Winner = FindTopperWithExclusion(Pile 1, "Chemistry", Math_Winner, Phys_Winner)

// Step 4: Announce distinct award winners
Print("Mathematics Prize Winner: ", Math_Winner)
Print("Physics Prize Winner:     ", Phys_Winner)
Print("Chemistry Prize Winner:   ", Chem_Winner)
```

**Why this solution is computationally superior:**
* **Clarity:** The main routine is just 4 lines of clean, readable procedural calls.
* **Safety:** Because `FindTopperWithExclusion` restores the card pile before returning, `Pile 1` is intact and fully populated for all three passes.
* **Guaranteed Distinctness:** The formal condition `(X.Name != Excluded1 and X.Name != Excluded2)` ensures mathematically that $\text{Math\_Winner} \ne \text{Phys\_Winner} \ne \text{Chem\_Winner}$.

---

## W3_L3.12: Side Effects of Procedures & State Restoration

### 1. What is a Side Effect?

> [!IMPORTANT]
> **Definition:** A procedure is said to have a **Side Effect** if, in addition to returning a value, it modifies some state or data structure *outside its local environment* (such as changing global variables, writing to disk, or modifying an input data pile).

```mermaid
flowchart TD
    subgraph ImpureProc ["Procedure WITH Side Effects (DANGEROUS)"]
        In1["Caller passes Pile 1 (100 cards)"] --> Run1["Procedure runs loop"]
        Run1 --> Out1["Returns Result<br/>BUT leaves Pile 1 EMPTY!"]
        Out1 --> Crash["Next procedure call receives EMPTY Pile 1 -> FAILS!"]
    end

    subgraph PureProc ["Pure Procedure WITH State Restoration (SAFE)"]
        In2["Caller passes Pile 1 (100 cards)"] --> Run2["Procedure uses TempPile"]
        Run2 --> Restore["Restores cards from TempPile back to Pile 1"]
        Restore --> Out2["Returns Result<br/>Pile 1 remains 100% INTACT!"]
    end
```

### 2. The Classic Card Pile Side Effect Trap

Consider this seemingly harmless caller script:
```text
// Compute class statistics
math_avg = ComputeAverage(Pile 1)
physics_avg = ComputeAverage(Pile 1)  // What happens here?
```

If `ComputeAverage` moves cards from `Pile 1` to `Pile 2` without moving them back:
1. `math_avg = ComputeAverage(Pile 1)` executes successfully and calculates the Math average.
2. At the end of that call, **`Pile 1` has 0 cards**, and `Pile 2` has all the cards.
3. The computer moves to the next line: `physics_avg = ComputeAverage(Pile 1)`.
4. `ComputeAverage` looks at `Pile 1`: `Pile 1 has more cards` is **False**!
5. `Count` remains 0. The procedure divides by zero or returns `0`.
6. **Result:** `physics_avg` is calculated as `0`, causing a silent, catastrophic computational failure!

### 3. The Golden Rule of State Restoration
> [!TIP]
> **Rule:** Every procedure that traverses a physical collection (like a card pile) **must guarantee that the collection is restored to its exact original state and order** before the procedure executes `return`.

```text
// Canonical State Restoration Template:
while (TempPile has more cards) {
    Move top card of TempPile to OriginalPile
}
return (Answer)
```

---

## Week 3 Practice Assignment Walkthrough & Worked Problems

### Problem 1: Non-Nested Two-Pass Threshold
**Question:** In the `Scores` dataset, we want to find the number of male students who scored above the overall average score of female students in Mathematics. How many total passes over the dataset are required?

**Solution Analysis:**
* **Pass 1:** Filter only female students (`X.Gender == 'F'`), compute `Sum_F_Math` and `Count_F`.  
  Calculate female Math average: $\text{Avg}_{\text{F\_Math}} = \frac{\text{Sum\_F\_Math}}{\text{Count\_F}}$.
* **Reset Deck:** Move cards back to `Pile 1`.
* **Pass 2:** Iterate through all cards, filter male students (`X.Gender == 'M'`), and compare against the precomputed female average:
  `if (X.Mathematics > Avg_F_Math) { count = count + 1 }`.
* **Total Passes:** Exactly **2 passes** (Linear time $O(2N) = O(N)$).

---

### Problem 2: Procedure Variable Scope
**Question:** Consider the following pseudocode:
```text
Z = 50

Procedure ModifyValue(A)
    Z = A * 2
    return (Z)
End ModifyValue

Main:
    X = ModifyValue(10)
    Print(Z)
```
What will be printed if `Z` inside `ModifyValue` is treated as a local variable versus a global variable?

**Solution Analysis:**
* **If `Z` is Local:** The assignment `Z = A * 2` creates a temporary variable in the procedure's stack frame. It returns `20`. The global `Z` in the main script is untouched. `Print(Z)` outputs **`50`**.
* **If `Z` is Global (Side Effect):** The procedure overwrites the global variable `Z` with `20`. `Print(Z)` outputs **`20`**.
* **CT Principle:** In well-designed modular pseudocode, procedures should avoid mutating global variables to prevent unpredictable side effects.

---

## Week 3 Graded Assignment Walkthrough & Detailed Solutions (Questions 1–10)

Here are the complete, step-by-step solutions for the official **Week 3 Graded Assignment** problems.

---

### Question 1 & 2: The Olympics Dataset (Boolean Logic & Intervals)

#### Context & Pseudocode:
An `Olympics` dataset contains one card per athlete with fields: `Name`, `Sport`, `Medal`, and `Year`.
The following pseudocode is executed:

```text
A = 0, B = 0
while (Pile 1 has more cards) {
    Read the top card X from Pile 1
    
    // Block for A
    if (X.Sport != "Wrestling" and (X.Year > 2005 or X.Year < 2008)) {
        A = A + 1
    }
    
    // Block for B
    if (X.Sport == "Wrestling" and (X.Year >= 2005 and X.Year <= 2007)) {
        B = B + 1
    }
    
    Move X to Pile 2
}
```

#### Detailed Solution for Question 1 (Variable `A`):
* The condition for `A` has two parts connected by `and`:
  1. `X.Sport != "Wrestling"`: Players other than wrestlers (any sport except Wrestling).
  2. `(X.Year > 2005 or X.Year < 2008)`: Notice the boolean operator is **`or`**!
     * Is there any integer year that is *not* greater than 2005 OR less than 2008?
     * Take 2000: $2000 < 2008$ (True) $\implies$ Entire OR is True!
     * Take 2006: $2006 > 2005$ (True) $\implies$ Entire OR is True!
     * Take 2020: $2020 > 2005$ (True) $\implies$ Entire OR is True!
     * **Crucial Logic Trap:** The expression `(Year > 2005 or Year < 2008)` is a **tautology** (always `True` for every integer year on Earth)!
* Therefore, the year condition does not restrict anything.
* **Conclusion for A:** Represents **the number of players other than wrestlers who have won a medal in the Year either after 2005 or before 2008** (matching the exact literal boolean choice).

#### Detailed Solution for Question 2 (Variable `B`):
* The condition for `B`:
  1. `X.Sport == "Wrestling"`: Specifically wrestling players.
  2. `(X.Year >= 2005 and X.Year <= 2007)`: Years between 2005 and 2007 inclusive (i.e. Years 2005, 2006, 2007).
* **Conclusion for B:** Represents **the number of players who have won a medal in "Wrestling" between 2005 and 2007 (end points included)**.

---

### Question 3: The `Scores` Dataset (Female vs. Erode Students Comparison)

#### Context & Pseudocode:
```text
CountF = 0, CountE = 0
while (Pile 1 has more cards) {
    Read the top card X from Pile 1
    if (X.Gender == "F") {
        CountF = CountF + 1
    }
    if (X.City == "Erode") {
        CountE = CountE + 1
    }
    Move X to Pile 2
}
C = False
if (CountF > CountE) {
    C = True
}
```

#### Detailed Solution:
* `CountF` simply tallies all female students in the dataset.
* `CountE` simply tallies all students whose city is "Erode" (regardless of gender).
* At the end, `C = True` if and only if `CountF > CountE`.
* In plain English: **`C` will be True if there exist more female students than students from Erode.**

---

### Question 4: Marks Threshold Across All Subjects

#### Context & Pseudocode:
```text
A = 0
while (Pile 1 has more cards) {
    Read the top card X from Pile 1
    if (X.Mathematics >= 90 and X.Physics >= 90 and X.Chemistry >= 90) {
        A = A + 1
    }
    Move X to Pile 2
}
```

#### Detailed Solution:
* The condition checks `X.Mathematics >= 90` AND `X.Physics >= 90` AND `X.Chemistry >= 90`.
* Notice the relational operator is `>=` (at least 90, not strictly greater than 90).
* Since all three are combined using `and`, a student is only counted if they achieved at least 90 in *every single subject*.
* **Conclusion:** `A` represents the **number of students who have scored at least 90 marks in all subjects**.

---

### Question 5: `Shopping Bills` Procedure Bug Hunt (MSQ)

#### Problem Statement:
Procedure `countBills(Y, Pile 1)` accepts a card `Y` and returns `True` if `Y.TotalBillAmount` is greater than the average total bill amount of the shop where `Y` was generated. Identify all errors in the provided pseudocode:

```text
Line 1:  Procedure countBills(Y, Pile 1)
Line 2:      avg = 0, count = 1, amount = 0
Line 3:      while (Pile 1 has more cards) {
Line 4:          Read the top card X from Pile 1
Line 5:          if (X.ShopName == "Big Bazaar") {
Line 6:              amount = amount + X.TotalBillAmount
Line 7:              count = count + 1
Line 8:          }
Line 9:          Move X to Pile 2
Line 10:     }
Line 11:     avg = amount / count
Line 12:     if (Y.TotalBillAmount >= avg) {
Line 13:         return (True)
Line 14:     }
Line 15:     return (False)
Line 16: End countBills
```

#### Detailed Analysis of Options:
1. **"Line 2 : Initialization of count to 1 is incorrect"** $\to$ **CORRECT (Bug):** `count` must be initialized to 0, otherwise the denominator is overstated by 1.
2. **"Line 5 : The condition to update amount is incorrect"** $\to$ **CORRECT (Bug):** It hardcodes `"Big Bazaar"` instead of checking `X.ShopName == Y.ShopName`.
3. **"Line 12 : Condition checking statement is incorrect"** $\to$ **CORRECT (Bug):** It uses `>=` instead of strictly `>` (`Y.TotalBillAmount > avg`).
4. **"Line 2 : Initialization of avg to 0 is incorrect"** $\to$ **INCORRECT (Not a bug):** Initializing `avg = 0` is standard safe practice.
* **Final Correct MSQ Choices:** Select Lines 2 (`count`), Line 5, and Line 12.

---

### Questions 6 & 7: The `Words` Dataset & Boolean De Morgan / XOR Operations

#### Context:
Variable `avg` stores the average letter count of all words.
```text
A = 0
while (Pile 1 has more cards) {
    Read the top card X from Pile 1
    // Condition in Question 6:
    if (not (X.PartOfSpeech == "Pronoun" or X.LetterCount >= avg)) {
        A = A + 1
    }
    Move X to Pile 2
}
```

#### Detailed Solution for Question 6:
* Examine the logical condition:
  $$\text{Condition: } \text{NOT} (P \lor Q)$$
  where $P \equiv (\text{X.PartOfSpeech} == \text{"Pronoun"})$ and $Q \equiv (\text{X.LetterCount} \ge \text{avg})$.
* Applying **De Morgan's First Law**:
  $$\neg(P \lor Q) \iff (\neg P) \land (\neg Q)$$
* Translating each term:
  * $\neg P \implies \text{X.PartOfSpeech} \ne \text{"Pronoun"}$ (Word is **not a pronoun**).
  * $\neg Q \implies \text{X.LetterCount} < \text{avg}$ (Letter count is **strictly less than** average).
  * Connected by **`and`**!
* **Conclusion for Q6:** `A` represents the **number of words which are not pronouns and have letter count less than the average letter count**.

---

#### Detailed Solution for Question 7 (Modified Condition):
Suppose the condition is changed to:
```text
if ((X.PartOfSpeech == "Pronoun" or X.LetterCount < avg) and 
    not (X.PartOfSpeech == "Pronoun" and X.LetterCount < avg)) {
    A = A + 1
}
```

* Let $P \equiv (\text{X.PartOfSpeech} == \text{"Pronoun"})$ and $R \equiv (\text{X.LetterCount} < \text{avg})$.
* The statement is of the form:
  $$(P \lor R) \land \neg(P \land R)$$
* In formal mathematical logic, this is the exact definition of **Exclusive OR (XOR)**!
  $$P \oplus R \iff (P \text{ or } R) \text{ but not both}$$
* **Conclusion for Q7:** `A` represents the **number of words that are either pronouns or have letter count less than the average letter count, but not both**.

---

### Question 8: Male Students Above Subject Average in At Least Two Subjects

#### Problem:
`M, P, C` hold the average marks of Mathematics, Physics, and Chemistry. We want `A` to capture the number of male students who scored above average in **at least two** subjects.

#### Logical Derivation:
A student qualifies if they are male (`X.Gender == 'M'`) AND satisfy any of the combinations of 2 or 3 subjects:
1. Above in Math and Physics: `(X.Mathematics > M and X.Physics > P)`
2. Above in Physics and Chemistry: `(X.Physics > P and X.Chemistry > C)`
3. Above in Math and Chemistry: `(X.Mathematics > M and X.Chemistry > C)`

#### Correct Pseudocode Pattern:
```text
if (X.Gender == "M") {
    count_subjects = 0
    if (X.Mathematics > M) { count_subjects = count_subjects + 1 }
    if (X.Physics > P)     { count_subjects = count_subjects + 1 }
    if (X.Chemistry > C)   { count_subjects = count_subjects + 1 }
    
    if (count_subjects >= 2) {
        A = A + 1
    }
}
```
* Or using boolean expansion:
  `if (X.Gender == "M" and ((X.Mathematics > M and X.Physics > P) or (X.Physics > P and X.Chemistry > C) or (X.Mathematics > M and X.Chemistry > C)))`

---

### Question 9: Cross-Store Spending Comparison

#### Problem:
* `A` stores bills from *SV Stores* with `TotalBillAmount` less than the average of *Big Bazaar*.
* `B` stores bills from *Big Bazaar* with `TotalBillAmount` greater than the average of *SV Stores*.

#### Solution Structure (Multi-Pass Architecture):
1. **Pass 1:** Calculate `Avg_BB` and `Avg_SV` simultaneously:
   * Accumulate `Sum_BB, Count_BB` for Big Bazaar.
   * Accumulate `Sum_SV, Count_SV` for SV Stores.
   * $\text{Avg\_BB} = \text{Sum\_BB} / \text{Count\_BB}$, $\text{Avg\_SV} = \text{Sum\_SV} / \text{Count\_SV}$.
2. **Reset Deck:** Move cards back to `Pile 1`.
3. **Pass 2:** Cross-compare against the opposite averages:
   ```text
   while (Pile 1 has more cards) {
       Read top card X from Pile 1
       if (X.ShopName == "SV Stores" and X.TotalBillAmount < Avg_BB) {
           A = A + 1
       }
       if (X.ShopName == "Big Bazaar" and X.TotalBillAmount > Avg_SV) {
           B = B + 1
       }
       Move X to Pile 2
   }
   ```

---

### Question 10: Sentence Length vs. Global Verb Letter Count

#### Problem:
What does `A` represent when tracking sentence letter counts against the average letter count of all verbs in the dataset?

#### Solution Analysis:
* **Pass 1:** Iterates across all word cards to find the total letters in all verbs and total verb count $\implies \text{Avg\_Verb\_Len} = \frac{\text{SumVerbLetters}}{\text{VerbCount}}$.
* **Pass 2:** Processes text sentence by sentence (using sentence boundary period `.`):
  * Maintains local counters `sent_letters = 0, sent_words = 0`.
  * For each word, adds letters to `sent_letters`.
  * When hitting a boundary (`Word ends with '.'`):
    * Computes `sent_avg = sent_letters / sent_words`.
    * If `sent_avg > Avg_Verb_Len`, increments `A = A + 1`.
    * Resets local counters: `sent_letters = 0, sent_words = 0`.
* **Conclusion:** `A` represents the **number of sentences with average letter count more than the average letter count of verbs in the dataset**.

---

## Week 3 High-Yield Summary & Exam Cheat Sheet

### 1. Fixed vs. Variable Datasets
* **Fixed Data (`Scores`):** Rectangular schema; every entity has the same columns; $O(1)$ attribute indexing.
* **Variable Data (`Shopping Bills`):** Nested structures; decomposed into **Master Table** (1 row per transaction) and **Detail Table** (1 row per line item) linked by Foreign Key.

### 2. Multi-Pass Algorithmic Rules
* **Why 2 Passes?** Computing an aggregate metric (like Mean $\mu$) requires reading all cards. Filtering elements relative to $\mu$ requires reading cards again.
* **Time Complexity:** $N + N = 2N \implies O(N)$ linear time.
* **Deck Invariant:** You MUST transfer all cards from `Pile 2` back to `Pile 1` before starting Pass 2!

### 3. De Morgan's Laws in Pseudocode Filtering
$$\text{not } (A \text{ and } B) \iff (\text{not } A) \text{ or } (\text{not } B)$$
$$\text{not } (A \text{ or } B) \iff (\text{not } A) \text{ and } (\text{not } B)$$

### 4. Relational Invariants (The Invariant Trap)
* Since for every student card: $\text{Total} = \text{Maths} + \text{Physics} + \text{Chemistry}$
* Sum of Totals = Sum of Maths + Sum of Physics + Sum of Chemistry.
* Dividing both sides by Count:
  $$\text{Avg}_{\text{Total}} = \text{Avg}_{\text{Math}} + \text{Avg}_{\text{Physics}} + \text{Avg}_{\text{Chemistry}}$$
* Any condition checking if $(\text{Avg}_{\text{Math}} + \text{Avg}_{\text{Physics}} + \text{Avg}_{\text{Chemistry}}) - \text{Avg}_{\text{Total}} \ne 0$ is guaranteed to evaluate to **`False`** (difference is identically 0).

### 5. Procedures Checklist
| Aspect | Rule / Standard | Common Bug |
| :--- | :--- | :--- |
| **Side Effects** | Procedure must leave `Pile 1` exactly as it found it. | Forgetting to restore cards from `TempPile` back to `Pile`. |
| **Counter Init** | Initialize counters to `0`. | Initializing to `1` (off-by-one bug). |
| **Variable Scope** | Local variables in procedures do not modify caller variables. | Unintended mutation of global variables. |
| **Return Semantics** | `return` immediately halts procedure execution. | Placing `return` inside a loop body (halts on first iteration). |
