# Week 2: Conditional Termination, Local Operations, Max/Min Algorithms, Frequency Counts, Flowcharts & Pseudocode

**Course:** IIT Madras BS in Data Science & Applications — Computational Thinking (BSCS1001)  
**Instructors:** Prof. Madhavan Mukund & Prof. G. Venkatesh  
**Playlist Reference:** [Computational Thinking - IIT Madras BS](https://www.youtube.com/playlist?list=PLZ2ps__7DhBYSzaAFqpyQKqmoni-EefS7)  
**Target Audience:** Students & Data Science Learners (Explained in simple, intuitive words without omitting any computational rigor, formal proofs, dry-run tables, or exam edge cases)

---

## Table of Contents
1. [Course Overview & Week 2 Core Focus](#course-overview--week-2-core-focus)
2. [W2_L2.1: Conditional Termination in Iteration](#w2_l21-conditional-termination-in-iteration)
3. [W2_L2.2: Local Operations and Max in Single Iteration | Part 1](#w2_l22-local-operations-and-max-in-single-iteration--part-1)
4. [W2_L2.3: Week 2 Tutorial 2.1 (Conditional Termination Traces & Early Stops)](#w2_l23-week-2-tutorial-21-conditional-termination-traces--early-stops)
5. [W2_L2.4: Local Operations and Max in Single Iteration | Part 2 (Tracking Associated Metadata)](#w2_l24-local-operations-and-max-in-single-iteration--part-2-tracking-associated-metadata)
6. [W2_L2.5: Week 2 Tutorial 2.2 (Dry-Run Tracing for Max Marks & Tie-Breaking Rules)](#w2_l25-week-2-tutorial-22-dry-run-tracing-for-max-marks--tie-breaking-rules)
7. [W2_L2.6: Local Operations and Max in Single Iteration | Part 3 (Local Aggregation & Boundary Resets)](#w2_l26-local-operations-and-max-in-single-iteration--part-3-local-aggregation--boundary-resets)
8. [W2_L2.7: Week 2 Tutorial 2.3 (Step-by-Step Sentence Length Tracing & Boundary Conditions)](#w2_l27-week-2-tutorial-23-step-by-step-sentence-length-tracing--boundary-conditions)
9. [W2_L2.8: Local Operations and Max in Single Iteration | Part 4 (Multi-Category Local Aggregations)](#w2_l28-local-operations-and-max-in-single-iteration--part-4-multi-category-local-aggregations)
10. [W2_L2.9: Week 2 Tutorial 2.4 (Single-Pass vs Multi-Pass Category Summaries)](#w2_l29-week-2-tutorial-24-single-pass-vs-multi-pass-category-summaries)
11. [W2_L2.10: Max in a Single Iteration & Max in Two Iterations Non-Nested](#w2_l210-max-in-a-single-iteration--max-in-two-iterations-non-nested)
12. [W2_L2.11: Week 2 Tutorial 2.5 (Algorithmic Efficiency & Sequential Passes)](#w2_l211-week-2-tutorial-25-algorithmic-efficiency--sequential-passes)
13. [W2_L2.12: Max in a Single Iteration Without Losing Information & Frequency Count](#w2_l212-max-in-a-single-iteration-without-losing-information--frequency-count)
14. [W2_L2.13: Week 2 Tutorial 2.6 (Detailed Trace of Max Frequency Algorithm)](#w2_l213-week-2-tutorial-26-detailed-trace-of-max-frequency-algorithm)
15. [W2_L2.14: Week 2 Tutorial 2.7 (Second Maximum & Second Minimum Algorithms)](#w2_l214-week-2-tutorial-27-second-maximum--second-minimum-algorithms)
16. [W2_L2.15: Flowchart for Max Marks](#w2_l215-flowchart-for-max-marks)
17. [W2_L2.16: Introduction to Pseudocodes](#w2_l216-introduction-to-pseudocodes)
18. [W2_L2.18: Week 2 Tutorial 2.8 (Translating Flowcharts to Pseudocode & Debugging)](#w2_l218-week-2-tutorial-28-translating-flowcharts-to-pseudocode--debugging)
19. [Week 2 Practice Assignment Walkthrough & Worked Problems](#week-2-practice-assignment-walkthrough--worked-problems)
20. [Week 2 Graded Assignment Walkthrough & Detailed Solutions](#week-2-graded-assignment-walkthrough--detailed-solutions)
21. [Week 2 High-Yield Summary & Exam Cheat Sheet](#week-2-high-yield-summary--exam-cheat-sheet)

---

## Course Overview & Week 2 Core Focus

In Week 1, we learned how to think like a sequential processor using the **Two-Pile Card Model** (`Pile 1` $\to$ `Pile 2`). We learned how to read cards one by one, filter records based on boolean conditions, and update counters and accumulators. Every loop in Week 1 was **exhaustive** — meaning it processed every single card from the first to the very last until `Pile 1` was completely empty.

**Week 2 expands this computational framework into advanced algorithmic control flow:**
1. **Early Termination (Conditional Exits):** Why waste time reading 10,000 cards when the target card is found at card 5? We learn how and when to stop a loop dynamically before `Pile 1` is exhausted.
2. **Extremum Tracking (Max & Min):** How to discover the highest and lowest scores in a single pass ($O(N)$) using scratchpad variables, and how to initialize tracking variables safely to avoid fatal bugs.
3. **Preserving Context (Associated Metadata):** When finding the maximum mark, how do we retain *who* earned it (student name, roll number, city) without throwing away information?
4. **Local Sub-Aggregations & Boundary Triggers:** Processing grouped structures within a stream (e.g., words inside sentences, items inside store invoices) by resetting temporary counters when hitting boundaries like periods (`.`) or store shifts.
5. **Multi-Pass vs. Single-Pass Iterations:** Understanding when two separate, non-nested passes ($O(N) + O(N)$) are required (e.g., computing an average first, then comparing against it) versus when a single pass suffices.
6. **Peak Frequency Counting & Runner-Up Detection:** Keeping track of how many items share the peak value, and extracting the **second highest** and **second lowest** values simultaneously.
7. **Visual & Formal Representations:** Translating these logic gates into standardized Flowcharts and formal **Pseudocode blocks** (`while`, `if-else`).

---

## W2_L2.1: Conditional Termination in Iteration

### 1. The Real-World Intuition
Imagine searching for your house keys in a stack of 50 drawers. You open Drawer 1: empty. Drawer 2: empty. Drawer 3: *found keys!*  
Do you continue opening Drawers 4 through 50? **Of course not.** You immediately stop searching and exit.

In Week 1, our loops had only one termination condition:
$$\text{Loop Condition: } \text{Pile 1 has more cards}$$
This forces the algorithm to process every single record, which is termed an **exhaustive search**.

**Conditional Termination** introduces a *secondary* or *early* termination rule:
$$\text{Loop Condition: } (\text{Pile 1 has more cards}) \text{ AND } (\text{Target Not Yet Found})$$

```mermaid
flowchart TD
    Start(["Start"]) --> Init["Init Flag: found = False"]
    Init --> CheckLoop{"Pile 1 has cards<br/>AND found == False?"}
    CheckLoop -- "No (Terminated)" --> Result["Output Result / Card State"]
    CheckLoop -- "Yes" --> ReadCard["Read top card X in Pile 1"]
    ReadCard --> CheckTarget{"Does X match<br/>Target Criteria?"}
    CheckTarget -- "Yes" --> SetFlag["found = True<br/>Record Answer"]
    CheckTarget -- "No" --> MoveP2["Move X to Pile 2"]
    SetFlag --> MoveP2
    MoveP2 --> CheckLoop
    Result --> Term(["Stop"])
```

### 2. Algorithmic Formulation: Two Ways to Terminate Early

#### Method A: Using a Boolean Flag in the Loop Condition
We introduce a boolean scratchpad variable `found` initialized to `False`:
```text
Step 1: Arrange all cards in Pile 1
Step 2: found = False, targetCard = None
Step 3: while (Pile 1 has more cards and found == False) {
            Read top card X from Pile 1
            if (X meets search condition) {
                found = True
                targetCard = X
            }
            Move X to Pile 2
        }
```
* If the item exists in the deck, the loop terminates the moment `found` becomes `True`.
* If the item does **not** exist in the deck, the loop terminates naturally when `Pile 1` runs out of cards (`Pile 1 has more cards` evaluates to `False`).

#### Method B: Explicit Jump / Break Statement
Alternatively, procedural instructions use an immediate exit jump:
```text
Step 1: Arrange all cards in Pile 1
Step 2: If Pile 1 is empty then go to Step 7 (Not Found)
Step 3: Read top card X in Pile 1
Step 4: If (X meets search condition) then go to Step 8 (Found!)
Step 5: Move X to Pile 2
Step 6: Go to Step 2
Step 7: Print "Target not present in dataset"; Stop
Step 8: Move X to Pile 2; Print "Found target on card: ", X; Stop
```

> [!IMPORTANT]
> **Pile State at Early Termination:**  
> When a loop terminates conditionally before reading the entire deck:
> * `Pile 1` is **NOT empty**! It still holds the remaining unprocessed cards.
> * `Pile 2` contains only the cards inspected up to and including the stopping point.
> * This is a classic exam question: *"If the target is at position 4 out of 100 cards, how many cards remain in Pile 1 after early termination?"*  
>   **Answer:** $100 - 4 = 96$ cards remain in Pile 1!

---

## W2_L2.2: Local Operations and Max in Single Iteration | Part 1

### 1. The Extremum Problem (Finding the Maximum)
How do we find the student with the highest Mathematics mark in the entire school using our physical card scratchpad?
* A human might look at an entire page at once.
* A computer can only inspect **one card at a time**.

### 2. The Running Maximum Pattern
To find the maximum in a single pass ($O(N)$), we maintain a scratchpad variable called `max_val`.

```mermaid
flowchart LR
    Card["Card X<br/>X.Mathematics = 85"] --> Comp{"Is X.Mathematics > max_val?"}
    Comp -- "Yes" --> Update["max_val = X.Mathematics<br/>(85 replaces old max)"]
    Comp -- "No" --> Retain["Keep old max_val unchanged"]
```

### 3. The Golden Rule of Initialization: Never Pick Arbitrary Values!
The single most common bug in competitive programming and exams is **improper initialization** of the extremum variable:

| Goal | Correct Initialization | Fatal Bug Example | Why it Breaks |
| :--- | :--- | :--- | :--- |
| **Finding Maximum (`max`)** | Lower than any valid data point (e.g., `max = 0` for marks $[0, 100]$, or $-\infty$) | `max = 1000` | No student will ever score $> 1000$. The condition `marks > max` will **never** be True! Output will wrongly stay `1000`. |
| **Finding Minimum (`min`)** | Higher than any valid data point (e.g., `min = 101` for marks $[0, 100]$, or `301` for Total marks $[0, 300]$, or $+\infty$) | `min = 0` | No student will ever score $< 0$. The condition `marks < min` will **never** be True! Output will wrongly stay `0`. |

> [!WARNING]
> **Exam Trap Alert:**  
> If an exam question asks to find the minimum Physics mark, and the algorithm initializes `min = 0`, the algorithm is **fatally flawed**. It will finish the entire deck and output `0` even if the lowest mark scored by any student was `37`!

---

## W2_L2.3: Week 2 Tutorial 2.1 (Conditional Termination Traces & Early Stops)

### Problem Statement & Detailed Dry Run
**Objective:** Find the first female student (`Gender == 'F'`) from Chennai whose Mathematics score is strictly greater than 80. Stop immediately once found.

**Sample Dataset (Top 5 cards in Pile 1):**
* Card 1: `SeqNo: 1`, `Name: "Aravind"`, `Gender: 'M'`, `City: "Chennai"`, `Maths: 92`
* Card 2: `SeqNo: 2`, `Name: "Bhavana"`, `Gender: 'F'`, `City: "Madurai"`, `Maths: 88`
* Card 3: `SeqNo: 3`, `Name: "Chitra"`, `Gender: 'F'`, `City: "Chennai"`, `Maths: 74`
* Card 4: `SeqNo: 4`, `Name: "Divya"`, `Gender: 'F'`, `City: "Chennai"`, `Maths: 85`
* Card 5: `SeqNo: 5`, `Name: "Eashwar"`, `Gender: 'M'`, `City: "Trichy"`, `Maths: 95`

### Execution Trace Table

| Iteration | Card Inspected ($X$) | Condition Check: `Gender == 'F' and City == "Chennai" and Maths > 80` | Evaluation | Scratchpad `found` | Action Taken | Pile 1 Count Remaining |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: |
| **0** | *Initial State* | — | — | `False` | Ready | 5 |
| **1** | Card 1 (Aravind) | `'M' == 'F'` (False) | `False` | `False` | Move Card 1 to Pile 2 | 4 |
| **2** | Card 2 (Bhavana) | `'F' == 'F'` (True) $\land$ `"Madurai" == "Chennai"` (False) | `False` | `False` | Move Card 2 to Pile 2 | 3 |
| **3** | Card 3 (Chitra) | `'F' == 'F'` (True) $\land$ `"Chennai" == "Chennai"` (True) $\land$ $74 > 80$ (False) | `False` | `False` | Move Card 3 to Pile 2 | 2 |
| **4** | Card 4 (Divya) | `'F' == 'F'` (True) $\land$ `"Chennai" == "Chennai"` (True) $\land$ $85 > 80$ (True) | **`True`** | **`True`** | Target saved! Loop exits immediately! | **1 (Card 5 remains)** |

### Post-Condition Analysis:
1. Did the loop inspect Card 5? **No.**
2. Value of `targetCard`: Card 4 (Divya).
3. Number of cards in Pile 2: **4**.
4. Number of cards left in Pile 1: **1** (Card 5 was never read).
5. Computational Savings: The algorithm saved 20% of operations on this tiny deck; on a 100,000 card deck where the target appears early, conditional termination saves up to 99%+ CPU cycles.

---

## W2_L2.4: Local Operations and Max in Single Iteration | Part 2 (Tracking Associated Metadata)

### 1. The Need for Associated Metadata
Knowing that the highest mark in Mathematics is `98` is useful, but in data science and real life, we usually need to know:
* **Who** got that mark? (Student Name, Roll Number)
* **Which store** generated the highest sale?
* **Which word** is the longest?

If our scratchpad only stores `max_mark`, once we move the top-scoring card to Pile 2, the student's name is **lost forever**!

### 2. The Coupled Variable Pattern
To solve this, we maintain **coupled variables** on our scratchpad:
* A value tracker: `max_mark` (Integer)
* A metadata tracker: `topper_name` (String)

```text
Initialize:
    max_mark = -1
    topper_name = "None"

while (Pile 1 has more cards) {
    Read top card X from Pile 1
    
    if (X.Mathematics > max_mark) {
        max_mark = X.Mathematics     // Update the peak numeric value
        topper_name = X.Name         // SIMULTANEOUSLY capture the student's identity!
    }
    
    Move X to Pile 2
}
```

> [!NOTE]
> Both variables **must be updated inside the same conditional block**. If you update `max_mark` outside or fail to update `topper_name` at the exact same moment, the name and mark will become desynchronized, attributing the top mark to the wrong person!

---

## W2_L2.5: Week 2 Tutorial 2.2 (Dry-Run Tracing for Max Marks & Tie-Breaking Rules)

### Strict Inequality (`>`) vs. Non-Strict Inequality (`>=`)
What happens when two or more records tie for the highest score?  
This subtle operator difference is a constant focus in IITM exams.

```mermaid
flowchart TD
    subgraph Strict [Strict Inequality: X.Marks > max_val]
        S1["First occurrence of peak score updates max_val"] --> S2["Subsequent equal scores evaluate to FALSE"]
        S2 --> S3["RESULT: Keeps the FIRST student who scored the max"]
    end
    subgraph NonStrict [Non-Strict Inequality: X.Marks >= max_val]
        N1["First occurrence of peak score updates max_val"] --> N2["Subsequent equal scores evaluate to TRUE"]
        N2 --> N3["RESULT: Overwrites and keeps the LAST student who scored the max"]
    end
```

### Comparative Dry-Run on Tied Data
Suppose the deck contains students with Physics scores in this order:
1. **Rashmita:** Physics = `37` (First card in Pile 1)
2. **Kajal:** Physics = `37` (Second card in Pile 1, below Rashmita)

Let `min_val = 101`, `student = "None"`.

#### Case A: Condition is `if (X.Physics < min_val)`
* Card 1 (Rashmita, 37): $37 < 101 \implies$ `min_val = 37`, `student = "Rashmita"`
* Card 2 (Kajal, 37): $37 < 37 \implies$ **`False`**. No update occurs!
* **Final Result:** `student = "Rashmita"` (The **first** student is retained).

#### Case B: Condition is `if (X.Physics <= min_val)`
* Card 1 (Rashmita, 37): $37 \le 101 \implies$ `min_val = 37`, `student = "Rashmita"`
* Card 2 (Kajal, 37): $37 \le 37 \implies$ **`True`**! Update occurs! `student = "Kajal"`.
* **Final Result:** `student = "Kajal"` (The **last** student overwrites and is retained).

> [!IMPORTANT]
> **Exam Axiom:**  
> * To pick the **first** student in a tie: Use strict inequality (`>` for max, `<` for min).  
> * To pick the **last** student in a tie: Use non-strict inequality (`>=` for max, `<=` for min).

---

## W2_L2.6: Local Operations and Max in Single Iteration | Part 3 (Local Aggregation & Boundary Resets)

### 1. Hierarchical Streams: Sub-entities within Datasets
In the **Words** dataset (*Swami and Friends* text):
* Each card represents a **single word**.
* Words form **sentences**.
* How do we know when a sentence ends?  
  The card has a property: `Word ends with a full stop` (`.`).

### 2. The Local vs. Global Variable Pattern
To find the **longest sentence** (sentence with the maximum number of words), we must track two distinct levels of data:
1. **Local Counter (`B`):** Counts how many words are in the *current* sentence currently being read.
2. **Global Extremum (`A`):** Remembers the length of the *longest sentence seen so far* across the whole book.

### 3. The Reset Trigger
Whenever a sentence ends (indicated by a full stop), two critical actions must happen:
1. Check if the completed sentence beats the global record: `if (B > A) then A = B`.
2. **Reset the local counter:** `B = 0`. This prepares `B` to start counting words for the *next* incoming sentence from zero!

```mermaid
flowchart TD
    Read["Read top card X in Pile 1"] --> Inc["Increment Local Counter: B = B + 1"]
    Inc --> CheckEnd{"Does X.Word end<br/>with a full stop '.'?"}
    CheckEnd -- "No (Sentence continues)" --> Move["Move X to Pile 2"]
    CheckEnd -- "Yes (Sentence boundary!)" --> CheckMax{"Is current sentence<br/>longer than global max?<br/>(B > A)"}
    CheckMax -- "Yes" --> UpdateMax["A = B<br/>(New record!)"]
    CheckMax -- "No" --> Reset["Reset Local Counter:<br/>B = 0"]
    UpdateMax --> Reset
    Reset --> Move
    Move --> LoopCheck{"Pile 1 has more cards?"}
```

---

## W2_L2.7: Week 2 Tutorial 2.3 (Step-by-Step Sentence Length Tracing & Boundary Conditions)

### Concrete Trace of Sentence Length Logic
Let's trace a tiny sequence of 7 cards representing two sentences:
* *Sentence 1:* `"Swami"` $\to$ `"ran"` $\to$ `"home."` (3 words)
* *Sentence 2:* `"He"` $\to$ `"was"` $\to$ `"very"` $\to$ `"tired."` (4 words)

**Variables:**
* `A = 0` (Global maximum sentence length)
* `B = 0` (Local running word counter for current sentence)

### Step-by-Step Execution Table

| Step / Card | Word on Card | Ends with '.'? | Operation on `B` | `B > A` Check | Operation on `A` | Action on `B` at Boundary | Value of `(A, B)` |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Start** | — | — | Initialized to 0 | — | Initialized to 0 | — | `(A=0, B=0)` |
| **Card 1** | `"Swami"` | No | `B = 0 + 1 = 1` | Bypassed | Unchanged | None | `(A=0, B=1)` |
| **Card 2** | `"ran"` | No | `B = 1 + 1 = 2` | Bypassed | Unchanged | None | `(A=0, B=2)` |
| **Card 3** | `"home."` | **Yes** | `B = 2 + 1 = 3` | $3 > 0 \implies$ **True** | `A = 3` | Reset: `B = 0` | `(A=3, B=0)` |
| **Card 4** | `"He"` | No | `B = 0 + 1 = 1` | Bypassed | Unchanged | None | `(A=3, B=1)` |
| **Card 5** | `"was"` | No | `B = 1 + 1 = 2` | Bypassed | Unchanged | None | `(A=3, B=2)` |
| **Card 6** | `"very"` | No | `B = 2 + 1 = 3` | Bypassed | Unchanged | None | `(A=3, B=3)` |
| **Card 7** | `"tired."` | **Yes** | `B = 3 + 1 = 4` | $4 > 3 \implies$ **True** | `A = 4` | Reset: `B = 0` | `(A=4, B=0)` |

**Termination:** Pile 1 empty.  
Final output: `A = 4` (Longest sentence length is 4 words).

> [!CAUTION]
> **Fatal Bug: Forgetting to Reset `B = 0`**  
> If you omit the reset statement `B = 0` at the full stop, `B` will never return to zero. It will simply count the total number of words in the *entire book*, and `A` will wrongly output the total word count rather than the longest sentence length!

---

## W2_L2.8: Local Operations and Max in Single Iteration | Part 4 (Multi-Category Local Aggregations)

### 1. Category-Based Aggregations (Shopping Bills Dataset)
In the Shopping Bills dataset, cards represent items purchased across different retail stores (e.g., `ShopName`: `"Big Bazaar"`, `"SV Stores"`, `"Sun General"`).

Suppose our goal is:
> *"Determine which gender spent more money, or which specific store generated the highest total sales."*

### 2. Multi-Accumulator Parallel Tracking
When the number of categories is small and known in advance (e.g., `Gender` $\in \{'M', 'F'\}$), we can maintain **parallel local accumulators**:
* `total_F = 0`, `total_M = 0`
* `max_spending = 0`, `top_spender_gender = "None"`

```text
Step 1: total_F = 0, total_M = 0
Step 2: max_spending = 0, top_spender = "None"
Step 3: while (Pile 1 has more cards) {
            Read top card X from Pile 1
            
            if (X.Gender == 'F') {
                total_F = total_F + X.BillAmount
                if (total_F > max_spending) {
                    max_spending = total_F
                    top_spender = "Female"
                }
            }
            
            if (X.Gender == 'M') {
                total_M = total_M + X.BillAmount
                if (total_M > max_spending) {
                    max_spending = total_M
                    top_spender = "Male"
                }
            }
            
            Move X to Pile 2
        }
```

### 3. On-The-Fly Updating
Notice what this algorithm achieves:
* It updates the running category totals *locally*.
* It immediately tests if the updated category total exceeds `max_spending`.
* It identifies the leading category in a **single pass ($O(N)$)** without needing to store every bill in memory.

---

## W2_L2.9: Week 2 Tutorial 2.4 (Single-Pass vs Multi-Pass Category Summaries)

### The Pre-Condition of Sorted/Grouped Data
Can we always find the store with the highest total sales in a single pass using just two variables?
* **Case 1: Grouped / Sorted Data**  
  If all bills for `"Big Bazaar"` appear consecutively, followed by all bills for `"SV Stores"`, then the dataset has **natural boundaries** (similar to sentences ending with full stops).  
  * We can accumulate the total for the current store.
  * When the `ShopName` changes, we compare against `max_store_total` and reset the accumulator for the next store.
  * **Memory required:** $O(1)$ scratchpad variables.
* **Case 2: Unsorted / Interleaved Data**  
  If bills arrive randomly (`Big Bazaar`, `SV Stores`, `Big Bazaar`, `Sun General`, `Big Bazaar`), a single running counter with boundary resets **fails** because `Big Bazaar`'s bills are scattered throughout the deck.
  * **Solution A:** Sort the deck first by `ShopName`.
  * **Solution B:** Maintain a table / dictionary of counters for every store.
  * **Solution C:** Multiple non-nested passes (one full pass per store).

---

## W2_L2.10: Max in a Single Iteration & Max in Two Iterations Non-Nested

### 1. When Can We Use a Single Iteration?
A single iteration ($O(N)$) is sufficient when the property being evaluated depends **only on the current record and local history**:
* Finding the absolute maximum mark.
* Finding the shortest or longest word.
* Counting items matching a fixed threshold (e.g., `Maths > 80`).

### 2. When Are Two Non-Nested Iterations Mandatory?
Consider this classic problem:
> *"How many students scored strictly above the class average in Mathematics?"*

Can you solve this in a single pass? **No!**  
Why? Because to know whether Student 1 is above average, you must already know the **class average**. But the class average cannot be known until **every single student's card has been read and summed**!

```mermaid
flowchart TD
    subgraph Pass1 ["First Iteration (Pass 1)"]
        direction TB
        P1_Start["Read all cards from Pile 1 to Pile 2"] --> P1_Calc["Compute: total_sum and total_count"]
        P1_Calc --> P1_Avg["Compute Global Metric: avg = total_sum / total_count"]
    end
    subgraph Transfer ["Deck Reset"]
        direction TB
        T1["Move all cards from Pile 2 back to Pile 1"]
    end
    subgraph Pass2 ["Second Iteration (Pass 2)"]
        direction TB
        P2_Start["Read all cards from Pile 1 to Pile 2 again"] --> P2_Check{"Is X.Mathematics > avg?"}
        P2_Check -- "Yes" --> P2_Inc["above_avg_count = above_avg_count + 1"]
        P2_Check -- "No" --> P2_Skip["Do nothing"]
    end
    Pass1 --> Transfer --> Pass2
```

### 3. Non-Nested vs. Nested Loops
* **Non-Nested Passes:** Run sequentially, one after another:
  $$\text{Total Operations} = N + N = 2N \implies O(N) \text{ (Linear Time)}$$
* **Nested Passes:** A loop inside another loop (e.g., for every card, compare with all other cards):
  $$\text{Total Operations} = N \times N = N^2 \implies O(N^2) \text{ (Quadratic Time)}$$

Non-nested sequential iterations are drastically faster and computationally efficient.

---

## W2_L2.11: Week 2 Tutorial 2.5 (Algorithmic Efficiency & Sequential Passes)

### Card-Pile Management Between Sequential Passes
To run two sequential passes on a physical deck:
1. **Pass 1:**
   * Start: All cards in `Pile 1`. `Pile 2` is empty.
   * Process: Read cards from `Pile 1`, accumulate `sum` and `count`, place cards onto `Pile 2`.
   * End of Pass 1: `Pile 1` is completely empty. `Pile 2` contains all $N$ cards (in reverse order).
2. **Inter-Pass Transition (Reset):**
   * Move all cards from `Pile 2` back to `Pile 1`.
   * Now `Pile 1` contains all $N$ cards again, and `Pile 2` is empty.
3. **Pass 2:**
   * Compute `avg = sum / count`.
   * Initialize `above_avg_count = 0`.
   * Process: Read cards from `Pile 1`, compare `X.Marks > avg`, move to `Pile 2`.
   * End of Pass 2: Final answer stored in `above_avg_count`.

---

## W2_L2.12: Max in a Single Iteration Without Losing Information & Frequency Count

### 1. The Multi-Max Challenge
Suppose the highest score in Chemistry is `95`, and three students tied for that top score:
* Anita (`95`), Dinesh (`95`), and Priya (`95`).

If an administrator asks:
> *"What was the highest Chemistry mark, and HOW MANY students achieved it?"*

How can an algorithm capture both the peak score and its exact frequency in a **single pass**?

### 2. The Dynamic Frequency Counter Pattern
We maintain two variables:
1. `max_val`: Holds the highest mark seen so far.
2. `count_max`: Holds the number of students who scored `max_val`.

When reading a new card with score $M$:
* **Condition 1 ($M > \text{max\_val}$):** A strictly higher mark is discovered!
  * Update `max_val = M`.
  * **Reset `count_max = 1`** (This new record holder is currently the only one!).
* **Condition 2 ($M == \text{max\_val}$):** Another student matches the current highest mark!
  * **Increment `count_max = count_max + 1`** (Tally another tie!).
* **Condition 3 ($M < \text{max\_val}$):** Student scored less than current peak.
  * Do nothing; ignore.

```text
max_val = -1
count_max = 0

while (Pile 1 has more cards) {
    Read top card X from Pile 1
    
    if (X.Chemistry > max_val) {
        max_val = X.Chemistry
        count_max = 1              // New peak discovered: reset frequency to 1!
    } else {
        if (X.Chemistry == max_val) {
            count_max = count_max + 1  // Existing peak matched: increment frequency!
        }
    }
    
    Move X to Pile 2
}
```

---

## W2_L2.13: Week 2 Tutorial 2.6 (Detailed Trace of Max Frequency Algorithm)

### Concrete Dry Run Table
Let's trace a sequence of 6 students with scores: `[70, 85, 60, 85, 90, 90]`.

| Card Inspected | Score ($M$) | Comparison with `max_val` | Action Executed | `max_val` | `count_max` | State Explanation |
| :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **Start** | — | — | Initialized | `-1` | `0` | Scratchpad ready |
| **Card 1** | `70` | $70 > -1$ (True) | `max_val = 70`, `count_max = 1` | **70** | **1** | First score becomes peak |
| **Card 2** | `85` | $85 > 70$ (True) | `max_val = 85`, `count_max = 1` | **85** | **1** | Higher score resets count to 1 |
| **Card 3** | `60` | $60 < 85$ | Ignored | **85** | **1** | Lower score, no change |
| **Card 4** | `85` | $85 == 85$ (True) | `count_max = count_max + 1` | **85** | **2** | Tie! Increment frequency |
| **Card 5** | `90` | $90 > 85$ (True) | `max_val = 90`, `count_max = 1` | **90** | **1** | New higher peak! Reset count to 1 |
| **Card 6** | `90` | $90 == 90$ (True) | `count_max = count_max + 1` | **90** | **2** | Tie! Increment frequency |

**Final Result:** Highest score = `90`, achieved by `2` students.

> [!IMPORTANT]
> Notice how `count_max` was reset from `2` back to `1` at Card 5! This reset logic is essential; without it, `count_max` would accumulate ties from old, inferior maximums.

---

## W2_L2.14: Week 2 Tutorial 2.7 (Second Maximum & Second Minimum Algorithms)

### 1. The Runner-Up Problem
Finding the highest (`first_max`) and second highest (`second_max`) values simultaneously in a single pass is a foundational algorithmic challenge.

### 2. Algorithmic Structure for Second Maximum
Assume all scores are positive. We maintain two variables:
* `first_max = -1`
* `second_max = -1`

For every incoming score $X$:
1. **If $X > \text{first\_max}$:**  
   The old `first_max` gets demoted to become the new `second_max`, and $X$ takes over as the new `first_max`!
   $$\text{second\_max} = \text{first\_max}$$
   $$\text{first\_max} = X$$
2. **Else if $X > \text{second\_max}$ and $X < \text{first\_max}$:**  
   $X$ does not beat the first place, but it beats the current second place!
   $$\text{second\_max} = X$$

### 3. Algorithmic Structure for Second Minimum (As seen in Graded Assignment Q4)
To find the **lowest (`A`)** and **second lowest (`B`)** marks:
Initialize `A = 100000`, `B = 100000` (very high bounds).

```text
while (Pile 1 has more cards) {
    Read top card X from Pile 1
    
    // Step 5: If smaller than lowest seen so far
    if (X.Mathematics < A) {
        B = A              // Old lowest becomes second lowest
        A = X.Mathematics  // New lowest established
    }
    
    // Step 6: If strictly between lowest and second lowest
    if (X.Mathematics > A and X.Mathematics < B) {
        B = X.Mathematics  // New second lowest established
    }
    
    Move X to Pile 2
}
```

#### Trace of Marks: `[68, 62, 57, 42, 87]`
* Card 1 (`68`): $68 < 100000 \implies B = 100000, A = 68$
* Card 2 (`62`): $62 < 68 \implies B = 68, A = 62$
* Card 3 (`57`): $57 < 62 \implies B = 62, A = 57$
* Card 4 (`42`): $42 < 57 \implies B = 57, A = 42$
* Card 5 (`87`): $87 > A$ and $87 > B \implies$ No change.
* **Result:** `A = 42` (Lowest), `B = 57` (Second Lowest).

---

## W2_L2.15: Flowchart for Max Marks

### Complete Visual Flowchart Architecture
The following flowchart formally diagrams the single-iteration maximum mark extraction algorithm:

```mermaid
flowchart TD
    Start(["Start"]) --> Step1["Arrange cards in Pile 1<br/>Init: max_mark = 0"]
    Step1 --> CheckPile{"Pile 1 has<br/>more cards?"}
    
    CheckPile -- "No" --> Output[/"Output max_mark"/]
    Output --> Finish(["End"])
    
    CheckPile -- "Yes" --> ReadCard["Read top card X in Pile 1"]
    ReadCard --> Compare{"X.Mathematics ><br/>max_mark?"}
    
    Compare -- "Yes (New peak)" --> Update["max_mark = X.Mathematics"]
    Compare -- "No (Lower/Equal)" --> Bypass["Skip update"]
    
    Update --> MoveCard["Move X to Pile 2"]
    Bypass --> MoveCard
    
    MoveCard --> CheckPile
```

### Critical Flowchart Analysis:
1. **Branch Convergence:** Notice that both the `Yes` and `No` branches of the `Compare` decision must converge onto `Move X to Pile 2`.
2. **Infinite Loop Danger:** If the `No` branch bypasses `Move X to Pile 2` and loops directly back to `CheckPile`, the card stays on top of Pile 1 forever, resulting in a fatal infinite loop.

---

## W2_L2.16: Introduction to Pseudocodes

### 1. Why Transition from Plain English to Pseudocode?
In Week 1, instructions were written in descriptive English sentences ("*Pick the top card and check if marks are greater than...*"). However, natural language is inherently ambiguous:
* Words like "or" can mean inclusive or exclusive.
* Sentence structures can be interpreted differently by different programmers.

**Pseudocode** is a structured, syntax-agnostic language that captures precise programmatic logic without getting bogged down in language-specific eccentricities (like Python indentation errors or C++ semicolons).

### 2. Standardized Pseudocode Conventions in IITM BS

| Component | Standard Syntax | Purpose |
| :--- | :--- | :--- |
| **Variables & Assignment** | `count = 0`<br/>`max_val = X.Marks` | Single `=` means assignment (store value on right into variable on left). |
| **Equality Check** | `if (X.Gender == 'F')` | Double `==` tests boolean equality (returns `True` or `False`). |
| **Inequality Check** | `!=`, `<`, `<=`, `>`, `>=` | Relational comparisons. |
| **Logical Operators** | `and`, `or`, `not` | Combining conditions. |
| **Iteration Loop** | `while (Pile 1 has more cards) { ... }` | Repeats enclosed statements until the condition becomes False. |
| **Card Access** | `Read the top card X in Pile 1` | Binds variable `X` to the current top card record. |
| **Card Movement** | `Move X to Pile 2` | Moves current card out of Pile 1 into Pile 2. |
| **Property Access** | `X.Mathematics`, `X.ShopName` | Dot notation (`Record.Field`) to access specific fields. |

---

## W2_L2.18: Week 2 Tutorial 2.8 (Translating Flowcharts to Pseudocode & Debugging)

### Side-by-Side Equivalence
Every flowchart structure maps directly to an equivalent pseudocode block:

```text
// FLOWCHART PATTERN                       // PSEUDOCODE EQUIVALENT
[Rectangle: Process]              ====>    count = 0
{Diamond: Decision}               ====>    if (Condition) {
  -- Yes branch --> [Action A]                 Action A
  -- No branch --> [Action B]              } else {
                                               Action B
                                           }
{Diamond: Loop Guard}             ====>    while (Pile 1 has more cards) {
  -- Body Statements -->                       ...
  -- Flowline back to Diamond                  Move X to Pile 2
                                           }
```

### Three Rules for Flawless Pseudocode Debugging in Exams:
1. **Scope of Initialization:** Check whether counters and flags are initialized *before* the `while` loop or *inside* it. Initializing inside the loop causes the variable to wipe its memory on every iteration!
2. **Progress Guarantee:** Check if `Move X to Pile 2` is guaranteed on **every path**. If an `if` block branches away without moving the card, execution freezes.
3. **Boundary Condition Matching:** Watch out for strict `<` vs `<=` and `>` vs `>=`.

---

## Week 2 Practice Assignment Walkthrough & Worked Problems

### Problem 1: Filtering and Early Termination
**Statement:** A deck of student cards is processed. We wish to print the details of the first student who scored less than 35 in Chemistry and then terminate.  
**Given Pseudocode:**
```text
1. found = False
2. while (Pile 1 has more cards and found == False) {
3.     Read top card X from Pile 1
4.     if (X.Chemistry < 35) {
5.         found = True
6.         Print X.Name, X.Chemistry
7.     }
8.     Move X to Pile 2
9. }
```
* **Question A:** If no student scored $< 35$, what is the final state of `Pile 1` and `found`?  
  * **Answer:** `Pile 1` is completely empty; `found` is `False`.
* **Question B:** If the 3rd card has Chemistry = 28, how many times does line 8 execute?  
  * **Answer:** Exactly 3 times. Cards 1, 2, and 3 are moved to `Pile 2`. Cards 4 through $N$ remain in `Pile 1`.

---

### Problem 2: Finding Maximum Difference in Marks
**Statement:** Compute the range of Mathematics scores ($\text{Range} = \text{Max} - \text{Min}$) in a class.
```text
max_math = 0
min_math = 100
while (Pile 1 has more cards) {
    Read top card X from Pile 1
    if (X.Mathematics > max_math) {
        max_math = X.Mathematics
    }
    if (X.Mathematics < min_math) {
        min_math = X.Mathematics
    }
    Move X to Pile 2
}
range_math = max_math - min_math
```
* **Analysis:**
  * Initializing `max_math = 0` is valid because Mathematics marks are $\ge 0$.
  * Initializing `min_math = 100` is valid because Mathematics marks are $\le 100$.
  * Both conditions use independent `if` statements, allowing a single card (e.g. the first card) to set both initial minimum and maximum.

---

## Week 2 Graded Assignment Walkthrough & Detailed Solutions

The following are the exact problems, logic traces, and official explanations from the IIT Madras Week 2 Graded Assignment.

---

### Question 1 [MSQ - Identifying Procedure Errors]
**Statement:**  
The following procedure is executed using the "Scores" dataset. At the end of execution, `diff` is intended to store the difference between the highest and lowest total marks. The programmer may have made mistakes in one or more steps. Identify all erroneous steps.

```text
Step 1. Arrange all cards in a single pile called Pile 1
Step 2. Initialize variables max to 0, min to 300, and diff to 0
Step 3. If Pile 1 is empty then go to step 8
Step 4. Read the top card in Pile 1
Step 5. If Total < max then store Total in max
Step 6. If Total < min then store Total in min
Step 7. Move the current card to another pile called Pile 2 and repeat from step 3
Step 8. Update value of diff to (max - min)
```

**Options:**  
(a) Step 2: Incorrect initialization of variable `max`  
(b) Step 2: Incorrect initialization of variable `min`  
(c) Step 3: The statement should be "If Pile 1 is empty then stop the iteration"  
(d) Step 5: Incorrect conditional statement to update `max`  
(e) No mistake  

**Correct Answer:** **(d)**

**Detailed Step-by-Step Explanation:**
* **Step 2 Verification:** `Total` marks range from $0$ to $300$. Initializing `max` to $0$ (lowest possible score) and `min` to $300$ (highest possible score) is mathematically correct. Options (a) and (b) are wrong.
* **Step 3 Verification:** Jumping to Step 8 when `Pile 1` is empty is a completely valid way to exit the loop and compute the final difference. Option (c) is wrong.
* **Step 5 Verification:** Look closely at Step 5:  
  $$\text{"If Total } < \text{ max then store Total in max"}$$  
  Because `max` was initialized to $0$, no student's `Total` will ever be strictly less than $0$. Even if it were, to find the **maximum**, the condition must be $\text{Total} > \text{max}$! Because of this reversed inequality (`<` instead of `>`), `max` will **never be updated** and will remain $0$.  
  Therefore, **Step 5 is erroneous**, making **(d)** the correct answer.

---

### Question 2 [Expression Evaluation & Type Matching]
**Statement:** Match the expressions in Column 1 with their evaluated values in Column 2.

| Column 1 | Column 2 |
| :--- | :--- |
| **a.** `4 == 4 or 2 < 6` | **1.** Invalid expression |
| **b.** `2 == 2 and 2 > 5` | **2.** `True` |
| **c.** `8 = 3` | **3.** `False` |
| **d.** `45 + '2'` | **4.** `47` |
| **e.** `2 < 3` | **5.** `"47"` |

**Correct Match:** **a $\to$ 2, b $\to$ 3, c $\to$ 1, d $\to$ 1, e $\to$ 2**

**Detailed Step-by-Step Explanation:**
* **a:** `4 == 4` is `True`. `2 < 6` is `True`. $\text{True } \lor \text{ True} = \mathbf{True}$ (2).
* **b:** `2 == 2` is `True`. `2 > 5` is `False`. $\text{True } \land \text{ False} = \mathbf{False}$ (3).
* **c:** `8 = 3` is attempting to assign a value to a literal integer constant. Assignment targets must be variables. Hence, this is an **Invalid expression** (1).
* **d:** `45 + '2'` attempts an addition between an Integer (`45`) and a String character (`'2'`). Adding incompatible datatypes without explicit typecasting is illegal in computational thinking. Hence, this is an **Invalid expression** (1).
* **e:** `2 < 3` is mathematically `True` (2).

---

### Question 3 [Sentence Length Analysis in Words Dataset]
**Statement:** What will variable `A` represent at the end of the execution?

```text
Step 1. Arrange all cards in a single pile called Pile 1
Step 2. Maintain two variables A, B and initialize them to 0
Step 3. If Pile 1 is empty then stop the iteration
Step 4. Read the top card in Pile 1
Step 5. Increment variable B
Step 6. If Word does not end with a full stop then execute step 9
Step 7. If Word ends with a full stop and B > A then store B in A
Step 8. Re-initialize the variable B to 0
Step 9. Move the current card to another pile called Pile 2 and repeat from step 3
```

**Options:**  
(a) Length of the shortest sentence based on the number of words  
(b) Length of the longest sentence based on the number of words  
(c) Length of the longest sentence based on the number of letters  
(d) Length of the shortest sentence based on the number of letters  

**Correct Answer:** **(b)**

**Detailed Step-by-Step Explanation:**
1. In Step 5, `B` increments by 1 for every card read. Each card represents one word.
2. In Step 6, if the word does not end with a full stop, it jumps directly to Step 9, bypassing Steps 7 and 8.
3. When a full stop is encountered (end of a sentence), Step 7 compares the word count of the completed sentence (`B`) with `A`. If $B > A$, `A` is updated to $B$.
4. In Step 8, `B` is reset to 0 to begin counting words for the next sentence.
5. Because `A` was initialized to 0 and stores the maximum value reached by `B`, **`A` represents the length of the longest sentence based on the number of words**.

---

### Question 4 [Second Lowest Value Extraction]
**Statement:** What will variables `A` and `B` represent at the end of execution?

```text
Step 1. Arrange all cards in a single pile called Pile 1
Step 2. Maintain two variables A, B and initialize them to 100000
Step 3. If Pile 1 is empty then stop the iteration
Step 4. Read the top card in Pile 1
Step 5. If Mathematics Marks < A, then store A in B and Mathematics Marks in A
Step 6. If Mathematics Marks > A and Mathematics Marks < B, then store Mathematics Marks in B
Step 7. Move the current card to another pile called Pile 2 and repeat from step 3
```

**Options:**  
(a) `A` = Highest mark in Mathematics and `B` = Lowest mark in Mathematics  
(b) `A` = Lowest mark in Mathematics and `B` = Highest mark in Mathematics  
(c) `A` = Highest mark in Mathematics and `B` = Second highest mark in Mathematics  
(d) `A` = Lowest mark in Mathematics and `B` = Second lowest mark in Mathematics  

**Correct Answer:** **(d)**

**Detailed Step-by-Step Explanation:**
* Notice that `A` and `B` are initialized to an impossibly large number (`100000`). This confirms they are searching for **minimums**, not maximums.
* When a card with a score smaller than `A` arrives (Step 5), the old lowest score in `A` is pushed into `B` (as runner-up lowest), and `A` takes the new lowest value.
* If a score arrives that is not lower than `A`, but is strictly less than `B` (Step 6), it updates `B`.
* Therefore, **`A` stores the lowest mark in Mathematics and `B` stores the second lowest mark in Mathematics**.

---

### Question 5 [Tie-Breaking with Non-Strict Inequality]
**Statement:**  
In the Scores dataset, Kajal and Rashmita both scored the lowest mark in Physics, which is `37`. In `Pile 1`, Kajal's card is placed **below** Rashmita's card (so Rashmita's card is read first). What will `A` and `B` be at termination?

```text
Step 1. Maintain two variables A and B and initialize them to 101 and "None" respectively
Step 2. If Pile 1 is empty then stop the iteration
Step 3. Read the top card in Pile 1
Step 4. If Physics marks <= A, then store Physics marks in A and store student's name in B
Step 5. Move the current card to another pile called Pile 2 and repeat from step 2
```

**Options:**  
(a) `A` = 37, `B` = "Rashmita"  
(b) `A` = 37, `B` = "Kajal"  
(c) `A` = "Kajal", `B` = 37  
(d) `A` = "Rashmita", `B` = 37  

**Correct Answer:** **(b)**

**Detailed Step-by-Step Explanation:**
1. Initially: `A = 101`, `B = "None"`.
2. When Rashmita's card is read: Her Physics mark is $37 \le 101 \implies$ **True**.  
   Scratchpad updates to: `A = 37`, `B = "Rashmita"`.
3. Later, Kajal's card is read: Her Physics mark is $37$.  
   The condition in Step 4 is: $\text{Physics marks} \le A \implies 37 \le 37$.  
   Because the comparison is **less than or equal to (`<=`)**, the condition evaluates to **`True`**!
4. Step 4 executes again: `A = 37`, `B = "Kajal"`.
5. Kajal overwrites Rashmita! Therefore, final values are **`A = 37` and `B = "Kajal"`**.

---

### Question 6 [Boolean Flag Logic & All-Condition Checking]
**Statement:** What will `count` represent at the end of the pseudocode?

```text
count = 0
while (Pile 1 has more cards) {
    Read the top card X from Pile 1
    C = True
    if (X.Mathematics < 56) {
        C = False
    }
    if (X.Physics < 56) {
        C = False
    }
    if (X.Chemistry < 56) {
        C = False
    }
    if (C == True) {
        count = count + 1
    }
    Move X to Pile 2
}
```

**Options:**  
(a) Number of students who scored more than 56 marks in all three subjects  
(b) Number of students who scored less than 56 marks in all three subjects  
(c) Number of students who scored less than 55 marks in all three subjects  
(d) Number of students who scored more than 55 marks in all three subjects  

**Correct Answer:** **(d)**

**Detailed Step-by-Step Explanation:**
* Variable `C` acts as a pass flag, initialized to `True` for each student.
* If Mathematics $< 56$, `C` becomes `False`.
* If Physics $< 56$, `C` becomes `False`.
* If Chemistry $< 56$, `C` becomes `False`.
* `count` increments if and only if `C` remained `True`.
* When does `C` remain `True`? Only when none of the scores are $< 56$.  
  $$\text{NOT}(X < 56) \iff X \ge 56 \iff X > 55 \text{ (for integer marks)}$$
* Therefore, `count` tracks students who scored **strictly greater than 55 (or $\ge 56$) in ALL three subjects**. Option (d) is correct.

---

### Question 7 [Gender Comparison & Majority Tracking]
**Statement:** What will `X` and `Y` represent at the end of the procedure? (Given that the dataset contains 13 Female cards and 17 Male cards).

```text
Step 1. Arrange all cards in a single pile called Pile 1
Step 2. Maintain variables A, B, Y and initialize them to 0
Step 3. Maintain a variable X and initialize it to "None"
Step 4. If Pile 1 is empty then stop the iteration
Step 5. Read the top card in Pile 1
Step 6. If Gender is 'F' then add one to A. If A > Y then store A in Y and "Female" in X
Step 7. If Gender is 'M' then add one to B. If B > Y then store B in Y and "Male" in X
Step 8. Move the current card to another pile called Pile 2 and repeat from step 4
```

**Options:**  
(a) `X` : "Male", `Y` : 17  
(b) `X` : "Female", `Y` : 17  
(c) `X` : "Female", `Y` : 13  
(d) `X` : "Male", `Y` : 13  

**Correct Answer:** **(a)**

**Detailed Step-by-Step Explanation:**
* `A` counts the total number of female students ($A = 13$ at the end).
* `B` counts the total number of male students ($B = 17$ at the end).
* In Steps 6 and 7, whenever either count exceeds `Y`, `Y` takes that count and `X` takes the corresponding gender string.
* Since $17 > 13$, the male count finishes highest. At the end, `Y` holds the peak count ($17$) and `X` holds the gender with the higher count (`"Male"`). Hence **(a)** is correct.

---

### Question 8 [Counting Frequency of Minimum Value]
**Statement:** At the end of execution, `count` must find the **number of sentences with the least number of words**. Choose the correct option to fill Statement 1 and Statement 2.

```text
count = 0, A = 0, B = 100000
while (Pile 1 has more cards) {
    Read the top card X from Pile 1
    A = A + 1
    if (X.Word ends with full stop) {
        if (A == B) {
            *** Statement 1 ***
        }
        if (A < B) {
            B = A
            *** Statement 2 ***
        }
        A = 0
    }
    Move X to Pile 2
}
```

**Options:**  
(a) Statement 1: `count = 1`, Statement 2: `A = A + 1`  
(b) Statement 1: `count = 1`, Statement 2: `count = count + 1`  
(c) Statement 1: `count = count + 1`, Statement 2: `count = 1`  
(d) Statement 1: `count = count + 1`, Statement 2: `A = 1`  

**Correct Answer:** **(c)**

**Detailed Step-by-Step Explanation:**
* Variable `A` counts the words in the current sentence.
* Variable `B` stores the minimum number of words in a sentence seen so far (initialized to $100000$).
* When a sentence ends:
  * If $A < B$: We have found a **brand-new shortest sentence**! `B` is updated to `A`, and our count of such shortest sentences must be reset to $1$. Hence **Statement 2 must be `count = 1`**.
  * If $A == B$: We have found **another sentence tied for the shortest length**! We increment our count. Hence **Statement 1 must be `count = count + 1`**.
* This matches **Option (c)**.

---

### Question 9 [MSQ - Minimum Letter Count of Adjectives]
**Statement:** `A` captures the **minimum letter count of an adjective**. Choose the correct code fragment(s) to fill inside the loop. (Initialized with `A = 100`).

```text
A = 100
while (Pile 1 has more cards) {
    Read the Top card X in Pile 1
    *** Fill the code ***
    Move X to Pile 2
}
```

**Options:**  
(a)
```text
if (X.PartOfSpeech == "Adjective" and X.LetterCount > A) {
    A = X.LetterCount
}
```
(b)
```text
if (X.PartOfSpeech == "Adjective" and X.LetterCount < A) {
    A = X.LetterCount
}
```
(c)
```text
if (X.PartOfSpeech == "Adjective") {
    if (X.LetterCount > A) {
        A = X.LetterCount
    }
}
```
(d)
```text
if (X.PartOfSpeech == "Adjective") {
    if (X.LetterCount < A) {
        A = X.LetterCount
    }
}
```

**Correct Answer:** **(b) and (d)**

**Detailed Step-by-Step Explanation:**
* To find the **minimum**, the incoming `LetterCount` must be strictly less than the current minimum `A` (`X.LetterCount < A`). Options (a) and (c) use `>` which searches for maximum.
* Testing both criteria can be written as a single compound boolean expression using `and` (Option b), or as nested `if` statements (Option d). Both are logically identical. Hence, **(b) and (d)** are correct.

---

### Question 10 [MSQ - Finding Gold Medalists Who Are Not Indian]
**Statement:** In the "Olympics" dataset, `A` captures the number of players who won a `"Gold"` medal but are **not** Indians (`Nationality != "Indian"`). Choose the **INCORRECT** code fragment(s) that cannot be used.

**Options:**  
(a)
```text
if (X.Medal == "Gold" and X.Nationality != "Indian") {
    A = 1
}
```
(b)
```text
if (X.Medal == "Gold" and X.Nationality != "Indian") {
    A = A + 1
}
```
(c)
```text
if (X.Medal == "Gold") {
    if (X.Nationality != "Indian") {
        A = A + 1
    }
}
```
(d)
```text
if (X.Nationality != "Indian") {
    if (X.Medal == "Gold") {
        A = A + 1
    }
}
```

**Correct Answer:** **(a)**

**Detailed Step-by-Step Explanation:**
* We want to **count** how many players satisfy the condition. Counting requires incrementing the variable: `A = A + 1`.
* Options (b), (c), and (d) all correctly perform `A = A + 1` under identical logical conditions (compound `and` vs nested `if` in either order).
* Option (a) performs `A = 1` instead of `A = A + 1`. This overwrites `A` with 1 every time instead of counting!  
* Since the question asks for the **INCORRECT** fragment, **(a)** is the correct option.

---

## Week 2 High-Yield Summary & Exam Cheat Sheet

### 1. The Core Algorithmic Patterns of Week 2

```mermaid
flowchart TD
    subgraph Patterns ["Week 2 Core Algorithmic Patterns"]
        P1["1. Early Termination<br/>while (Pile has cards and found == False)"]
        P2["2. Extremum Tracking<br/>if (val > max) { max = val }"]
        P3["3. Coupled Metadata<br/>if (val > max) { max = val; name = X.Name }"]
        P4["4. Boundary Reset<br/>if (end_of_group) { check_max; local_count = 0 }"]
        P5["5. Frequency of Max<br/>if (val > max) { max = val; count = 1 }<br/>else if (val == max) { count++ }"]
        P6["6. Runner-Up (2nd Max)<br/>if (val > max1) { max2 = max1; max1 = val }<br/>else if (val > max2) { max2 = val }"]
    end
```

### 2. Extremum Initialization Reference Table

| Target Goal | Dataset Range Example | Correct Initialization | Fatal Bug Initialization |
| :--- | :--- | :--- | :--- |
| **Max Score** | $[0, 100]$ | `max = 0` or `max = -1` | `max = 100` or `max = 1000` |
| **Min Score** | $[0, 100]$ | `min = 100` or `min = 101` | `min = 0` or `min = -1` |
| **Max Total Marks** | $[0, 300]$ | `max = 0` | `max = 300` |
| **Min Total Marks** | $[0, 300]$ | `min = 300` or `min = 301` | `min = 0` |
| **Shortest Sentence** | $[1, \infty)$ words | `min = 100000` | `min = 0` |

### 3. Tie-Breaking Cheatsheet
* Condition: `if (X.score > max_val)` $\implies$ **Keeps the FIRST occurrence** in the deck.
* Condition: `if (X.score >= max_val)` $\implies$ **Keeps the LAST occurrence** in the deck.
* Condition: `if (X.score < min_val)` $\implies$ **Keeps the FIRST occurrence** in the deck.
* Condition: `if (X.score <= min_val)` $\implies$ **Keeps the LAST occurrence** in the deck.

### 4. Non-Nested Sequential Loops Rule of Thumb
* **Single Pass ($O(N)$):** Can compute counts, sums, global max/min, or local aggregations on grouped data.
* **Two Sequential Passes ($O(N) + O(N)$):** Mandatory when an individual element must be compared against a **dataset-wide aggregate** (e.g. finding students scoring above the class average, or finding items whose price is higher than the average item price).
* **Resetting between passes:** Always remember to move all cards from `Pile 2` back to `Pile 1` before starting Pass 2!
