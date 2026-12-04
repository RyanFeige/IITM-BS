# Week 1: Computational Thinking Foundations, Datasets, Variables, Iterators, Flowcharts & Datatypes

**Course:** IIT Madras BS in Data Science & Applications — Computational Thinking (BSCS1001)  
**Instructors:** Prof. Madhavan Mukund & Prof. G. Venkatesh  
**Playlist Reference:** [Computational Thinking - IIT Madras BS](https://www.youtube.com/playlist?list=PLZ2ps__7DhBYSzaAFqpyQKqmoni-EefS7)  
**Target Audience:** Students & Data Science Learners (Explained in simple, intuitive language without missing any computational rigor, formal definitions, dry runs, or exam concepts)

---

## Table of Contents
1. [Course Overview & Systematic Thinking (W1_L0)](#w1_l0-course-overview--systematic-thinking)
2. [Introduction to Problem Solving & Computational Mindset (W1_L0.1)](#w1_l01-introduction-to-problem-solving--computational-mindset)
3. [The Three Canonical Datasets: Scores, Shopping Bills & Words (W1_L1.1)](#w1_l11-the-three-canonical-datasets)
4. [Concept of Variables, Iterators and Filtering (W1_L1.2)](#w1_l12-concept-of-variables-iterators-and-filtering)
5. [Tutorial: Variables, Iterators & Filtering in Practice (W1_L1.3)](#w1_l13-tutorial-variables-iterators--filtering-in-practice)
6. [Iterations Using Combinations of Filtering Conditions (W1_L1.4)](#w1_l14-iterations-using-combinations-of-filtering-conditions)
7. [Tutorial: Multi-Condition Filtering & Text/Spending Analysis (W1_L1.5)](#w1_l15-tutorial-multi-condition-filtering--textspending-analysis)
8. [Introduction to Flowcharts: Visualizing Algorithms, Decisions & Loops (W1_L1.6)](#w1_l16-introduction-to-flowcharts)
9. [Flowchart for Sum with Filtering (W1_L1.7)](#w1_l17-flowchart-for-sum-with-filtering)
10. [Tutorial: Flowcharts, Iteration Tracing & Common Pitfalls (W1_L1.8)](#w1_l18-tutorial-flowcharts-iteration-tracing--common-pitfalls)
11. [Sanity of Data: Detecting Errors & Ensuring Data Integrity (W1_L1.9)](#w1_l19-sanity-of-data)
12. [Introduction to Datatypes: Booleans, Integers & Characters (W1_L1.10)](#w1_l110-introduction-to-datatypes)
13. [Subtypes of Basic Datatypes: Ranges, Constraints & Enums (W1_L1.11)](#w1_l111-subtypes-of-basic-datatypes)
14. [Transformation of Sub Datatypes: Precision, Dates & Units (W1_L1.12)](#w1_l112-transformation-of-sub-datatypes)
15. [Introduction to Complex Datatypes: Records, Lists & Hierarchies (W1_L1.13)](#w1_l113-introduction-to-complex-datatypes)
16. [Week 1 Practice Assignment Walkthrough & Worked Problems](#week-1-practice-assignment-walkthrough--worked-problems)
17. [Week 1 Graded Assignment Walkthrough & Question Patterns](#week-1-graded-assignment-walkthrough--question-patterns)
18. [Week 1 High-Yield Summary, Quick Revision Sheet & Exam Cheat Sheet](#week-1-high-yield-summary-quick-revision-sheet--exam-cheat-sheet)

---

## W1_L0: Course Overview & Systematic Thinking

### 1. What is Computational Thinking (CT)?
Computational Thinking is **not** about learning a specific programming language syntax (like Python, C++, or Java). Rather, it is a **mental framework** — a structured, disciplined way of looking at real-world problems and formulating solutions in such precise steps that an automated processing agent (a computer or another person) can execute them without ambiguity.

> [!NOTE]
> **Core Definition:**  
> Computational Thinking is the thought process involved in formulating problems and their solutions so that the solutions are represented in a form that can be effectively carried out by an information-processing agent.

### 2. The Four Pillars of Computational Thinking
Whenever a computer scientist tackles an unstructured, messy real-world situation, they deploy four cognitive tools:

```mermaid
flowchart TD
    A["Computational Thinking"] --> B["1. Decomposition<br/>(Break down problem)"]
    A --> C["2. Pattern Recognition<br/>(Find commonalities)"]
    A --> D["3. Abstraction<br/>(Focus on essentials)"]
    A --> E["4. Algorithm Design<br/>(Step-by-step rules)"]
```

1. **Decomposition:** Breaking down a complex, overwhelming problem into smaller, manageable, and independently solvable sub-problems.
   * *Real-world analogy:* Organizing a college cultural fest is decomposed into logistics, catering, stage management, registrations, and finance.
2. **Pattern Recognition:** Looking for similarities, recurring structures, trends, or shared characteristics across different sub-problems.
   * *Computational example:* Counting how many students scored above 80 in Mathematics uses the exact same pattern as counting how many shopping bills exceed ₹1,000.
3. **Abstraction:** Filtering out unnecessary real-world details to focus strictly on what matters for the problem at hand.
   * *Example:* When calculating a student's grade, their hair color, shoe size, or handwriting does not matter. We abstract the student into a concise record: `(RollNo, Name, Marks)`.
4. **Algorithm Design:** Developing a finite, ordered sequence of unambiguous instructions to solve the abstracted problem.

### 3. Humans vs. Computers in Problem Solving
* **Humans:** Excellent at intuition, contextual understanding, and pattern matching, but prone to fatigue, emotional bias, calculation slips, and inconsistent execution over millions of data points.
* **Computers:** Incredible speed, zero fatigue, infinite patience, and absolute deterministic precision. However, a computer has **zero common sense**; it executes exactly what it is told, including mistakes.
* **The Bridge:** Computational thinking provides the human with the rigorous habits needed to instruct a computer unambiguously.

---

## W1_L0.1: Introduction to Problem Solving & Computational Mindset

### 1. The Physical Card-Deck Metaphor
In Week 1, the course deliberately avoids writing lines of Python code. Instead, algorithms are taught using a physical, tactile metaphor: **decks of physical cards arranged in piles**.

Why use cards?
* In computing, data does not exist in the ether; it resides in memory locations that must be inspected sequentially.
* A physical card represents a **single data record** (e.g., one student's report card, one grocery receipt, or one single word).
* A deck or pile of cards represents a **dataset** (a table or collection of records).
* By mentally moving cards one by one from an input pile to an output pile, learners internalize how sequential processors actually operate.

```mermaid
flowchart LR
    P1["Pile 1<br/>(Unprocessed Cards)"] -- "Read top card & process" --> Hand["Card in Hand<br/>(Current Record)"]
    Hand -- "Move card" --> P2["Pile 2<br/>(Processed Cards)"]
```

### 2. The Golden Rules of Card Processing
To avoid logical fallacies, the course introduces strict execution constraints:
1. **Single Card at a Time:** You can only view and inspect the card currently held in your hand (the top card). You cannot look ahead, fan through the deck, or view cards underneath.
2. **Memory Requires a Scratchpad (Variables):** If you need to remember something (a count, a running sum, or the maximum score seen so far), you **must write it down** on a designated scratchpad (a variable). Once you put down a card, its contents are forgotten unless recorded.
3. **Card Transfer:** After processing, the card in hand is placed on top of Pile 2. It never returns to Pile 1.
4. **Deterministic Termination:** The process terminates when Pile 1 has no more cards left.

---

## W1_L1.1: The Three Canonical Datasets

Throughout the course, three distinct, real-world datasets are used to explore every algorithmic concept.

```mermaid
classDiagram
    class ScoresDataset {
        +Integer SeqNo
        +String Name
        +Date DoB
        +Gender Gender
        +String TownCity
        +Integer Mathematics
        +Integer Physics
        +Integer Chemistry
        +Integer Total
    }
    class ShoppingBillsDataset {
        +Integer BillNo
        +String CustomerName
        +String ShopName
        +String ItemName
        +Category ItemCategory
        +Integer Quantity
        +Integer Price
    }
    class WordsDataset {
        +Integer WordIndex
        +String Word
        +POS PartOfSpeech
        +Integer LetterCount
        +Integer SentenceNo
    }
```

### 1. The "Scores" Dataset (Student Report Cards)
Represents academic performance records for a batch of high school students. Each physical card corresponds to one individual student.

| Field Name | Datatype / Domain | Meaning & Range | Example Value |
| :--- | :--- | :--- | :--- |
| **`SeqNo`** | Integer ($1, 2, 3, \dots$) | Unique student sequence / card index | `101` |
| **`Name`** | String (Text) | Full name of the student | `"Anita Sharma"` |
| **`DoB`** | Date / Formatted String | Date of birth (DD/MM/YYYY) | `"14/05/2004"` |
| **`Gender`** | Character Subtype (`'M'` / `'F'`) | Biological gender | `'F'` |
| **`Town/City`** | String | Hometown or city of residence | `"Chennai"` |
| **`Mathematics`** | Integer ($0 \le x \le 100$) | Score in Mathematics exam | `88` |
| **`Physics`** | Integer ($0 \le x \le 100$) | Score in Physics exam | `76` |
| **`Chemistry`** | Integer ($0 \le x \le 100$) | Score in Chemistry exam | `91` |
| **`Total`** | Integer ($0 \le x \le 300$) | Aggregate score (`Maths + Physics + Chemistry`) | `255` |

### 2. The "Shopping Bills" Dataset (Retail Purchases)
Represents individual line-item transactions from retail stores (e.g., Big Bazaar, Reliance Fresh, Nilgiris).

| Field Name | Datatype / Domain | Meaning | Example Value |
| :--- | :--- | :--- | :--- |
| **`BillNo`** | Integer | Unique invoice identifier | `5042` |
| **`Customer`** | String | Name or ID of the shopper | `"Rahul Verma"` |
| **`Shop`** | String | Name of the retail branch / store | `"Big Bazaar"` |
| **`Item`** | String | Specific product purchased | `"Basmati Rice 5kg"` |
| **`Category`** | Categorical Subtype | Broad item classification (`Food`, `Toiletries`, `Clothing`, etc.) | `"Food"` |
| **`Quantity`** | Integer ($> 0$) | Number of units purchased | `2` |
| **`Price`** | Integer / Currency (₹) | Total cost for this line item | `450` |

### 3. The "Words" Dataset (Linguistic Text Analysis)
Represents a literary passage (specifically extracted from the classic novel *Swami and Friends* by R.K. Narayan) broken down token-by-token into individual words.

| Field Name | Datatype / Domain | Meaning | Example Value |
| :--- | :--- | :--- | :--- |
| **`WordIndex`** | Integer ($1, 2, 3, \dots$) | Positional order of the word in text | `42` |
| **`Word`** | String | The actual word token | `"mischievous"` |
| **`POS`** | Grammatical Subtype | Part of Speech (`Noun`, `Verb`, `Adjective`, `Adverb`, `Preposition`, `Pronoun`, `Conjunction`) | `"Adjective"` |
| **`LetterCount`** | Integer ($> 0$) | Number of alphabetic characters | `11` |
| **`SentenceNo`** | Integer ($1, 2, \dots$) | Which sentence the word belongs to | `3` |

---

## W1_L1.2: Concept of Variables, Iterators and Filtering

### 1. What is a Variable?
A **variable** is an abstracted, named memory box (a labeled container or scratchpad line) that holds a single piece of information.
* **Name:** A descriptive label (e.g., `count`, `sum_math`, `max_score`).
* **Value:** The current content inside the box.
* **Mutability:** The value can be updated, overwritten, or incremented as the algorithm proceeds.

> [!IMPORTANT]
> **Assignment Operator ($\leftarrow$ or $=$):**  
> Writing `count = count + 1` does **not** mean mathematical equality ($x \ne x + 1$).  
> It means: *"Evaluate the right-hand side using the current value of `count`, add 1 to it, and store the resulting new value back into the `count` box."*

### 2. What is an Iterator?
An **iterator** is a computational mechanism that systematically steps through a collection of elements, presenting them one at a time in sequence from the first to the last.
In our physical card model:
* **Pile 1:** Contains all cards awaiting inspection.
* **Top Card ($X$):** The item currently pointed to by the iterator.
* **Loop Step:** Moving card $X$ to Pile 2 advances the iterator to the next card.

### 3. The Two Core Computational Aggregations

#### Pattern A: Counting Elements (The Counter Pattern)
* **Goal:** Count how many cards satisfy a specific condition.
* **Initialization:** `count = 0` (Before the loop starts).
* **Loop Body:** If condition is true, `count = count + 1`.
* **Output:** Value of `count` after Pile 1 is empty.

#### Pattern B: Summing Values (The Accumulator Pattern)
* **Goal:** Find the total aggregate of a numeric attribute across cards.
* **Initialization:** `sum = 0`.
* **Loop Body:** `sum = sum + X.Mathematics`.
* **Output:** Value of `sum` after Pile 1 is empty.

#### Pattern C: Computing Averages
An average cannot be computed with a single accumulator alone. It requires **both** a sum and a count:
$$\text{Average} = \frac{\text{sum}}{\text{count}}$$

> [!WARNING]
> **Division by Zero Trap:**  
> If no cards matched the filter (e.g., finding the average mark of students from `"Kashmir"` when no such student exists), `count` will be `0`. Dividing `sum / count` will cause a fatal runtime crash.  
> An algorithm must guard against this:
> $$\text{if } \text{count} > 0 \text{ then } \text{avg} = \frac{\text{sum}}{\text{count}} \text{ else } \text{avg} = 0$$

### 4. What is Filtering?
**Filtering** is the application of a **Boolean test** (a question that evaluates to either `True` or `False`) to every individual card. Only cards where the condition evaluates to `True` are processed for counting or accumulation; cards that evaluate to `False` are ignored (bypassed) and moved directly to Pile 2.

```mermaid
flowchart TD
    Read["Read Top Card X from Pile 1"] --> Check{"Does X satisfy Condition?"}
    Check -- Yes (True) --> Action["Perform Computation<br/>(e.g., count = count + 1)"]
    Check -- No (False) --> Bypass["Bypass Computation"]
    Action --> Move["Move Card X to Pile 2"]
    Bypass --> Move
```

---

## W1_L1.3: Tutorial: Variables, Iterators & Filtering in Practice

Let us trace a concrete, step-by-step example using small sample decks.

### Problem 1: Counting Students Passing Mathematics
* **Condition:** $\text{Mathematics} \ge 60$
* **Initial State:** `Pile 1` has 4 cards. `count = 0`.

| Step | Card held ($X$) | Student Name | Mathematics | Condition ($X.\text{Maths} \ge 60$) | Action on `count` | New `count` | Card moved to |
| :---: | :---: | :--- | :---: | :---: | :--- | :---: | :---: |
| 1 | Card 1 | Rahul | 82 | $82 \ge 60 \implies \text{True}$ | `count = 0 + 1` | **1** | Pile 2 |
| 2 | Card 2 | Priya | 54 | $54 \ge 60 \implies \text{False}$ | None (bypass) | **1** | Pile 2 |
| 3 | Card 3 | Amit | 90 | $90 \ge 60 \implies \text{True}$ | `count = 1 + 1` | **2** | Pile 2 |
| 4 | Card 4 | Sneha | 59 | $59 \ge 60 \implies \text{False}$ | None (bypass) | **2** | Pile 2 |

* **Final Result:** Pile 1 is empty. Final value of `count = 2`.

---

### Problem 2: Analyzing Shopping Bills — "Food Only" vs "No Food"
In the Shopping Bills dataset, a customer's bill often contains multiple items. Consider analyzing whether a given customer purchased any food:
1. **Finding Bills with "No Food":**  
   * We initialize a Boolean flag: `has_food = False`.
   * For every item card on the bill:
     $$\text{if } X.\text{Category} == \text{"Food"} \text{ then } \text{has\_food} = \text{True}$$
   * After checking all items on the bill:  
     If `has_food == False`, then this bill had zero food items!
2. **Finding Bills with "Only Food":**  
   * We initialize a Boolean flag: `only_food = True`.
   * For every item card on the bill:
     $$\text{if } X.\text{Category} \ne \text{"Food"} \text{ then } \text{only\_food} = \text{False}$$
   * If even a single item is non-food (e.g., shampoo or pencil), `only_food` permanently flips to `False`.

---

## W1_L1.4: Iterations Using Combinations of Filtering Conditions

In real life, queries are rarely simple one-condition questions. We need to express compound questions like:
* *"Students from Chennai who scored above 80 in Mathematics AND above 75 in Physics."*
* *"Words that are either Nouns OR Adjectives."*

### 1. Fundamental Boolean Operators

```mermaid
flowchart LR
    A["Condition 1"] --> OP{"Logical Operator<br/>(AND / OR / NOT)"}
    B["Condition 2"] --> OP
    OP --> R["Combined Truth Value<br/>(True / False)"]
```

#### A. Logical AND ($\land$)
* Evaluates to `True` **if and only if both** constituent conditions are `True`.
* If either condition is `False`, the entire expression is `False`.

| $C_1$ | $C_2$ | $C_1 \text{ AND } C_2$ |
| :---: | :---: | :---: |
| False | False | **False** |
| False | True | **False** |
| True | False | **False** |
| True | True | **True** |

#### B. Logical OR ($\lor$)
* Evaluates to `True` if **at least one** condition is `True`.
* Evaluates to `False` only when both conditions are `False`.

| $C_1$ | $C_2$ | $C_1 \text{ OR } C_2$ |
| :---: | :---: | :---: |
| False | False | **False** |
| False | True | **True** |
| True | False | **True** |
| True | True | **True** |

#### C. Logical NOT ($\neg$)
* Unary operator that **inverts** the truth value.
* $\text{NOT}(\text{True}) = \text{False}$
* $\text{NOT}(\text{False}) = \text{True}$

---

### 2. Operator Precedence & Parentheses
When multiple operators appear together, ambiguity arises unless strict precedence is observed:
1. Parentheses `( )` (Highest priority — always evaluated first)
2. Comparison operators (`==`, `!=`, `<`, `>`, `<=`, `>=`)
3. `NOT`
4. `AND`
5. `OR` (Lowest priority)

> [!TIP]
> **Best Practice in Computational Thinking:**  
> Never rely on operator precedence memory. Always use **explicit parentheses** to group your conditions!  
> Write: `(Gender == 'F') AND ((Maths > 80) OR (Physics > 80))`  
> rather than ambiguous expressions.

---

### 3. De Morgan's Laws in Algorithmic Filtering
De Morgan's Laws show how negation distributes across AND and OR:
1. $\text{NOT}(A \text{ AND } B) \iff (\text{NOT } A) \text{ OR } (\text{NOT } B)$
2. $\text{NOT}(A \text{ OR } B) \iff (\text{NOT } A) \text{ AND } (\text{NOT } B)$

* *Practical Example:*  
  Suppose a student passes if: `(Maths >= 50) AND (Physics >= 50)`.  
  The student **fails** if: $\text{NOT}((\text{Maths} \ge 50) \text{ AND } (\text{Physics} \ge 50))$.  
  By De Morgan's Law, this is identical to: `(Maths < 50) OR (Physics < 50)`.

---

## W1_L1.5: Tutorial: Multi-Condition Filtering & Text/Spending Analysis

### Problem 1: Filtering the Words Dataset for Long Adjectives
* **Objective:** Find how many words in the paragraph are descriptive adjectives longer than 4 characters.
* **Compound Condition:**
  $$(X.\text{POS} == \text{"Adjective"}) \text{ AND } (X.\text{LetterCount} > 4)$$

Let us trace a deck of word cards:

| Word No | Word | POS | LetterCount | $X.\text{POS} == \text{"Adjective"}$ | $X.\text{LetterCount} > 4$ | Compound AND Result | Action on `count` |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 1 | "brilliant" | Adjective | 9 | True | True ($9 > 4$) | **True** | `count = 0 + 1 = 1` |
| 2 | "ran" | Verb | 3 | False | False ($3 \le 4$) | **False** | None (bypass) |
| 3 | "good" | Adjective | 4 | True | False ($4 \ngtr 4$) | **False** | None (bypass) |
| 4 | "enormous" | Adjective | 8 | True | True ($8 > 4$) | **True** | `count = 1 + 1 = 2` |
| 5 | "quickly" | Adverb | 7 | False | True ($7 > 4$) | **False** | None (bypass) |

*Notice:* The word `"good"` failed because of the strict inequality ($> 4$ requires 5 or more letters).

---

### Problem 2: Multi-Store Customer Spending Analysis
* **Task:** Calculate total spending by customer `"Anita"` exclusively at `"Big Bazaar"`.
* **Variables:** `total_spend = 0`.
* **Condition:**
  $$(X.\text{Customer} == \text{"Anita"}) \text{ AND } (X.\text{Shop} == \text{"Big Bazaar"})$$
* **Inside Loop:**  
  If True: `total_spend = total_spend + X.Price`.

---

## W1_L1.6: Introduction to Flowcharts

### 1. What is a Flowchart?
A **flowchart** is a standardized, diagrammatic representation of an algorithm. It maps the visual flow of control from the start to the finish, explicitly showing every step, decision point, and loop.

### 2. Standard Flowchart Symbols (ISO Standard)

| Symbol Shape | Standard Name | Meaning / Role in Algorithm | Example Use |
| :---: | :--- | :--- | :--- |
| **Oval / Capsule** | **Terminator** | Represents the absolute entry (`Start`) or exit (`Stop` / `End`) of the procedure. | `Start`, `End` |
| **Parallelogram** | **Input / Output (I/O)** | Getting data into the process or outputting final answers. | `Read Card X from Pile 1`, `Print count` |
| **Rectangle** | **Process / Assignment** | Internal computational operations, variable initialization, arithmetic calculations, or card movements. | `count = 0`, `sum = sum + X.Maths`, `Move X to Pile 2` |
| **Diamond** | **Decision** | Evaluates a Boolean question. Must have **at least two outgoing branches** labeled `True` (Yes) and `False` (No). | `Pile 1 has more cards?`, `X.Gender == 'M'` |
| **Arrows** | **Flowlines** | Indicates the strict direction of execution sequence. | $\longrightarrow, \downarrow$ |

---

### 3. The Universal Canonical Iteration Structure
Every iteration over a card pile follows this universal flowchart architecture:

```mermaid
flowchart TD
    Start([Start]) --> Init["Initialize Variables<br/>count = 0"]
    Init --> Check{"Pile 1 has<br/>more cards?"}
    
    Check -- No --> Output[/"Output Result (count)"/]
    Output --> Stop([End])
    
    Check -- Yes --> Read[/"Read Top Card X from Pile 1"/]
    Read --> Process["Process Card<br/>(e.g., count = count + 1)"]
    Process --> Move["Move Card X to Pile 2"]
    Move --> Check
```

> [!CAUTION]
> **The Critical Loop Invariant:**  
> Notice the feedback loop from `Move Card X to Pile 2` back to the decision diamond `Pile 1 has more cards?`.  
> If the arrow returns to `Initialize Variables`, the variable would be reset on every loop, destroying all progress!  
> The loop back arrow **must re-enter at the condition check**, after variable initialization.

---

## W1_L1.7: Flowchart for Sum with Filtering

Now let us combine **iteration**, **filtering**, and **accumulation** into a single flowchart.

### Concrete Example: Sum Mathematics Scores of Male Students Only
* **Dataset:** Scores Dataset.
* **Objective:** Find `sum_male_math`.
* **Filtering Condition:** `X.Gender == 'M'`.

```mermaid
flowchart TD
    Start([Start]) --> Init["sum_male_math = 0"]
    Init --> LoopCond{"Pile 1 has<br/>more cards?"}
    
    LoopCond -- No --> Print[/"Display sum_male_math"/]
    Print --> Stop([End])
    
    LoopCond -- Yes --> Read[/"Read Top Card X from Pile 1"/]
    Read --> Filter{"X.Gender == 'M' ?"}
    
    Filter -- Yes --> Add["sum_male_math = sum_male_math + X.Mathematics"]
    Add --> Move["Move Card X to Pile 2"]
    
    Filter -- No --> Move
    
    Move --> LoopCond
```

### Key Structural Insights:
1. **Convergence before Moving Card:** Both branches of the decision diamond (`Yes` after accumulation, and `No` directly) converge at `Move Card X to Pile 2`.
2. **Card Must Always Move:** Whether the card matches the condition or not, it **must** be moved to Pile 2. If you only move matching cards, non-matching cards will remain on top of Pile 1 forever, resulting in an **infinite loop**!

---

## W1_L1.8: Tutorial: Flowcharts, Iteration Tracing & Common Pitfalls

### Common Flowchart Bugs Identified in Lectures & Exams

```mermaid
flowchart TD
    subgraph Bug1 ["Bug 1: Infinite Loop"]
        B1["Forgot 'Move X to Pile 2'"] --> E1["Card stays in Pile 1 forever.<br/>Pile 1 never empties!"]
    end
    subgraph Bug2 ["Bug 2: Premature Re-initialization"]
        B2["Loop arrow points above 'count = 0'"] --> E2["count resets to 0 on every card.<br/>Final result is always 0 or 1!"]
    end
    subgraph Bug3 ["Bug 3: Division by Zero"]
        B3["avg = sum / count when count == 0"] --> E3["Fatal crash when no cards match filter!"]
    end
```

1. **The Infinite Loop Trap:** Failing to advance the iterator (omitting `Move Card X to Pile 2`).
2. **The Variable Reset Trap:** Placing the loop re-entry arrow *before* the initialization box instead of *after* it.
3. **The Dangling Branch Trap:** Drawing a decision diamond where one branch (e.g., `False`) has no outgoing flowline or dead-ends without reaching the loop continuation.
4. **The Off-by-One / Strict Inequality Trap:** Confusing `>` with `>=`.

---

## W1_L1.9: Sanity of Data

In real-world data science, **data is messy, noisy, and full of human errors**. Running algorithms on invalid data yields meaningless answers (*"Garbage In, Garbage Out"*).

> [!IMPORTANT]
> **Data Sanity Definition:**  
> Data sanity is the verification process that checks whether data satisfies predefined domain constraints, logical boundaries, integrity rules, and internal consistency before analysis begins.

### The Six Major Categories of Data Sanity Violations

| Violation Category | Meaning | Concrete Example from Course |
| :--- | :--- | :--- |
| **1. Missing / Null Values** | Required field is blank or omitted. | A student card where the `Chemistry` mark is completely empty. |
| **2. Out-of-Bounds Values** | Value falls outside the theoretically or legally possible range. | Mathematics score $= 115$ (when max is $100$) or $-10$. |
| **3. Checksum / Arithmetic Inconsistency** | Independent fields that have a mathematical relationship fail to add up. | Card lists $\text{Maths} = 80$, $\text{Physics} = 70$, $\text{Chemistry} = 60$, but $\text{Total} = 250$ (Actual sum is $210$). |
| **4. Inconsistent Formatting / Casing** | The same conceptual value is represented with varying strings. | Gender recorded inconsistently as `'M'`, `'m'`, `'Male'`, `'boy'`, `'MALE'`. |
| **5. Impossible Logical Dates** | Calendar violations or chronologically absurd values. | Birthdate recorded as `31/02/2005` (February 31st never exists) or birth year `= 2099`. |
| **6. Duplicate Entities** | Multiple cards assigned identical unique identifiers. | Two different student cards bearing the exact same `SeqNo = 104`. |

### Designing an Algorithmic Sanity Checker
We can construct an automated flowchart algorithm to inspect every card and flag sanity violations:
```mermaid
flowchart TD
    Start([Start Sanity Check]) --> Read[/"Read Top Card X from Pile 1"/]
    Read --> C1{"0 <= X.Maths <= 100 ?"}
    C1 -- No --> Flag["Record Error: 'Invalid Maths Mark'"]
    C1 -- Yes --> C2{"X.Total == X.Maths + X.Physics + X.Chemistry ?"}
    C2 -- No --> Flag2["Record Error: 'Total Mismatch'"]
    C2 -- Yes --> C3{"X.Gender in {'M', 'F'} ?"}
    C3 -- No --> Flag3["Record Error: 'Invalid Gender Code'"]
    C3 -- Yes --> OK["Card is Sane"]
    Flag --> Move["Move X to Pile 2"]
    Flag2 --> Move
    Flag3 --> Move
    OK --> Move
```

---

## W1_L1.10: Introduction to Datatypes

### 1. What is a Datatype?
A **datatype** is an abstract mathematical concept defined by two essential components:
$$\text{Datatype} = \langle \text{Set of Allowed Values (Domain)}, \text{Set of Permitted Operations} \rangle$$

Without datatypes, a computer would see only a sequence of raw binary bits (`0`s and `1`s) and would not know whether those bits represent a number to add, a character to print, or a sound wave to play.

### 2. The Three Fundamental Primitive Datatypes

```mermaid
flowchart LR
    DT["Fundamental Primitive Datatypes"] --> B["Boolean (Truth)"]
    DT --> I["Integer (Discrete Numbers)"]
    DT --> C["Character / String (Text)"]
```

#### A. The Boolean Datatype ($\mathbb{B}$)
* **Set of Allowed Values:** Exactly two elements: $\{\text{True}, \text{False}\}$.
* **Permitted Operations:** Logical operators: `AND`, `OR`, `NOT`, `XOR`.
* **Role in CT:** Represents the output of all conditions and guards in decision diamonds.

#### B. The Integer Datatype ($\mathbb{Z}$)
* **Set of Allowed Values:** Whole numbers without fractional parts: $\{\dots, -2, -1, 0, 1, 2, \dots\}$.
* **Permitted Operations:**
  * Arithmetic: Addition ($+$), Subtraction ($-$), Multiplication ($\times$), Integer Division ($\div$), Modulo ($\%$, remainder).
  * Relational / Comparison: $<, \le, >, \ge, ==, \ne$.
* **Role in CT:** Counters, sequence numbers, discrete items, score points.

#### C. The Character & String Datatype ($\mathbb{C}$ / $\mathbb{S}$)
* **Character:** A single alphanumeric or punctuation glyph (e.g., `'A'`, `'7'`, `'$'`, `' '`).
* **String:** An ordered sequence of characters (e.g., `"Anita"`, `"Chennai"`).
* **Permitted Operations:**
  * Concatenation ($+$): `"Data" + " " + "Science" \implies "Data Science"`.
  * Length calculation: $\text{Length}("Swami") \implies 5$.
  * Equality and Lexicographic (Alphabetical) Comparison: `"Anita" < "Rahul" \implies \text{True}`.
* **Prohibited Operations:** You cannot divide or subtract strings (`"Anita" / 5` is undefined and illegal).

---

## W1_L1.11: Subtypes of Basic Datatypes

### 1. The Need for Subtypes
While base datatypes (like Integer or String) are useful, they are often **too broad** for real-world domain safety:
* An `Integer` allows $-5,000,000$ and $+999,999$. But a student's exam score cannot be negative or greater than 100!
* A `String` allows any arbitrary text, but a `Gender` field should only allow `'M'` or `'F'`.

> [!NOTE]
> **Subtype Definition:**  
> A **subtype** is a specialized version of a base datatype that **restricts the set of valid values** to a strict domain subset while preserving (or restricting) the allowed operations.

### 2. Common Subtypes in the Course Datasets

| Subtype Name | Underlying Base Type | Domain / Range Restriction | Valid Examples | Invalid / Illegal Examples |
| :--- | :---: | :--- | :--- | :--- |
| **`Marks`** | Integer | $0 \le x \le 100$ | `85`, `0`, `100` | `-5`, `105`, `72.5` |
| **`SequenceNo`** | Integer | Strictly positive integers: $x \ge 1$ | `1`, `42`, `1005` | `0`, `-1` |
| **`DayOfMonth`** | Integer | $1 \le x \le 31$ | `15`, `31` | `0`, `32`, `-4` |
| **`MonthOfYear`** | Integer | $1 \le x \le 12$ | `1` (Jan), `12` (Dec) | `0`, `13` |
| **`GenderType`** | Character | Enumeration: $\{\text{'M'}, \text{'F'}\}$ | `'M'`, `'F'` | `'X'`, `'Boy'`, `'male'` |
| **`POSType`** | String | Finite set of grammatical tags: `{'Noun', 'Verb', ...}` | `"Adjective"` | `"Fruit"` |

### 3. Benefits of Subtyping
1. **Compile-time / Ingestion Validation:** Catches data corruption immediately upon entry.
2. **Eliminates Nonsensical Operations:** Prevents multiplying two telephone numbers or adding two sequence numbers.
3. **Memory Optimization:** A constrained integer (like marks $0-100$) can be stored in a single byte (8 bits), whereas a general 64-bit integer requires 8 bytes.

---

## W1_L1.12: Transformation of Sub Datatypes

Often, real-world data must be transformed from one representation to another to enable correct comparisons, efficient storage, or eliminate computational errors.

### 1. Transforming Dates into Comparable Formats
Representing dates as human-readable strings like `"14/05/2004"` causes a major computational flaw:
* In lexicographic string comparison: `"25/01/1990" > "14/05/2004"` (because `'2'` comes after `'1'`).
* Thus, the computer would claim that 1990 is later than 2004!

#### The Integer Transformation Solution: $YYYYMMDD$
By reorganizing the date components into a single integer in Year-Month-Day order:
$$\text{Date Integer} = (\text{Year} \times 10000) + (\text{Month} \times 100) + \text{Day}$$

* Date 1: `"14/05/2004"` $\implies 20040514$
* Date 2: `"25/01/1990"` $\implies 19900125$
* Now, a standard integer numerical comparison works flawlessly:
  $$19900125 < 20040514 \implies \text{True (Chronologically earlier!)}$$

---

### 2. Handling Currency and Fractional Quantities: Fixed-Point vs. Floating-Point
Why should currency (money) **never** be stored as standard floating-point real numbers (`Float`)?
* In computer hardware, floating-point numbers are represented in binary (base-2).
* Fractions like $0.1$ or $0.01$ cannot be represented precisely in finite binary, leading to infinitesimal rounding errors:
  $$0.1 + 0.2 = 0.30000000000000004$$
* In financial applications, these fractional rounding errors accumulate into massive auditing discrepancies!

#### The Integer Subtype Solution (Paise / Cents Representation)
Instead of storing ₹$19.99$ as a float:
* Store the value in integer **paise**: `Price_in_Paise = 1999`.
* All additions, subtractions, and multiplications are executed strictly in integer arithmetic without any precision loss.
* Only when displaying the final bill to the user is the value converted back to rupees: `Price / 100`.

---

### 3. Discretization: Transforming Continuous Data into Categorical Subtypes
Converting continuous numerical ranges into discrete categories (Binning):
* If $\text{Marks} \ge 90 \implies \text{Grade 'S'}$
* If $80 \le \text{Marks} < 90 \implies \text{Grade 'A'}$
* If $70 \le \text{Marks} < 80 \implies \text{Grade 'B'}$
* If $\text{Marks} < 50 \implies \text{Grade 'U' (Fail)}$

---

## W1_L1.13: Introduction to Complex Datatypes

Primitive datatypes hold only a single atomic value. Complex datatypes combine multiple values into structured composite representations.

```mermaid
classDiagram
    class ComplexDatatypes {
        <<Abstract>>
    }
    class Record {
        +Fixed Named Fields
        +Heterogeneous Types
        +e.g. Student Card
    }
    class List_Sequence {
        +Ordered Collection
        +Homogeneous Elements
        +e.g. Pile of Cards
    }
    class Hierarchical {
        +Nested Structures
        +Record containing a List
        +e.g. Shopping Bill with Items
    }
    ComplexDatatypes <|-- Record
    ComplexDatatypes <|-- List_Sequence
    ComplexDatatypes <|-- Hierarchical
```

### 1. Records (Tuples / Structs / Objects)
* **Definition:** A composite data structure that groups a fixed set of named attributes (fields) together.
* **Heterogeneous:** The fields inside a single record can be of **different datatypes**.
* *Example:* A Student Record:
  $$\text{StudentRecord} = \langle \text{SeqNo: Int}, \text{Name: String}, \text{Gender: GenderType}, \text{Maths: Marks} \rangle$$
* **Field Access:** Accessed via the dot-notation: `StudentRecord.Maths`.

### 2. Lists (Sequences / Collections)
* **Definition:** An ordered, indexable sequence of elements.
* **Homogeneous:** Usually contains elements of the same datatype.
* *Example:* A pile of 50 student records: $\text{List}[\text{StudentRecord}]$.

### 3. Nested / Hierarchical Datatypes
In real-world applications, complex datatypes nest inside one another:
* **The Shopping Bill Example:**
  * A single `BillRecord` contains:
    * `BillNo` (Integer)
    * `CustomerName` (String)
    * `Date` (DateInteger)
    * `ItemsList` ($\text{List}[\text{ItemRecord}]$) $\longleftarrow$ *A list embedded inside a record!*
  * Each `ItemRecord` inside that list contains:
    * `ItemName` (String)
    * `Category` (CategoryType)
    * `Quantity` (Integer)
    * `Price` (Integer in paise)

This mirrors how relational databases and JSON data are structured in modern data science!

---

## Week 1 Practice Assignment Walkthrough & Worked Problems

### Practice Question 1: Single Accumulator with Filtering
* **Question Statement:**  
  Given the Scores dataset in Pile 1. Write an algorithm to compute the average Chemistry mark of all students whose Mathematics mark is strictly greater than 80.
* **Variables Needed:**
  * `sum_chem = 0` (Accumulator for Chemistry marks)
  * `count_chem = 0` (Counter for matching students)
  * `avg_chem = 0` (Final computed average)
* **Step-by-step Procedure:**
  1. Initialize `sum_chem = 0`, `count_chem = 0`.
  2. While Pile 1 has more cards:
     a. Read top card $X$ from Pile 1.  
     b. If $X.\text{Mathematics} > 80$:  
        i. `sum_chem = sum_chem + X.Chemistry`  
        ii. `count_chem = count_chem + 1`  
     c. Move card $X$ to Pile 2.
  3. If `count_chem > 0`:  
     $$\text{avg\_chem} = \frac{\text{sum\_chem}}{\text{count\_chem}}$$  
     Else:  
     $$\text{avg\_chem} = 0$$
  4. Display `avg_chem`.

---

### Practice Question 2: Compound Filtering on Words Dataset
* **Question Statement:**  
  Count how many words in the text paragraph are either Nouns with letter count $\le 5$, OR Verbs with letter count $\ge 4$.
* **Compound Logical Expression:**
  $$((X.\text{POS} == \text{"Noun"}) \text{ AND } (X.\text{LetterCount} \le 5)) \text{ OR } ((X.\text{POS} == \text{"Verb"}) \text{ AND } (X.\text{LetterCount} \ge 4))$$

---

### Practice Question 3: Data Sanity Verification Trace
* **Question Statement:**  
  You are given a card with: `SeqNo: 15`, `Name: "Vikram"`, `DoB: "31/11/2003"`, `Maths: 92`, `Physics: 85`, `Chemistry: 78`, `Total: 255`.  
  Identify all data sanity errors present on this card.
* **Analysis & Answer:**
  1. **DoB Sanity Violation:** The date given is November 31st (`31/11/2003`). November has only 30 days. This is an invalid calendar date!
  2. **Total Checksum Violation:** Let us calculate the true sum:
     $$\text{Maths} + \text{Physics} + \text{Chemistry} = 92 + 85 + 78 = 255$$
     Here, the total ($255$) correctly matches the sum of individual marks.
  * **Result:** Exactly 1 sanity violation is present (Invalid Date of Birth).

---

## Week 1 Graded Assignment Walkthrough & Question Patterns

The Graded Assignment tests conceptual edge cases and procedural tracing. Below are the canonical question archetypes:

### Pattern 1: Variable Value Trace after Termination
* **Scenario:** An algorithm processes a deck of 5 cards with values: $[12, 18, 25, 30, 42]$.
  * Pseudocode logic:
    ```
    sum = 0
    while (Pile 1 has more cards) {
        Read top card X from Pile 1
        if (X.value % 2 == 0) {
            sum = sum + X.value
        }
        Move X to Pile 2
    }
    ```
* **Question:** What is the value of `sum` at termination?
* **Trace:**
  * Card 1: $12$ (Even) $\implies \text{sum} = 0 + 12 = 12$
  * Card 2: $18$ (Even) $\implies \text{sum} = 12 + 18 = 30$
  * Card 3: $25$ (Odd) $\implies$ bypassed
  * Card 4: $30$ (Even) $\implies \text{sum} = 30 + 30 = 60$
  * Card 5: $42$ (Even) $\implies \text{sum} = 60 + 42 = 102$
* **Answer:** `sum = 102`.

---

### Pattern 2: Identifying Flowchart Flaws
* **Typical Exam Trap:** A flowchart is shown where the arrow from the `False` branch of the condition diamond bypasses the `Move X to Pile 2` box and connects directly back to the decision `Pile 1 has more cards?`.
* **Question:** What error will occur during execution?
* **Answer:** **Infinite Loop!** Because the first card that evaluates to `False` will never be moved to Pile 2, the algorithm will inspect the same card perpetually.

---

### Pattern 3: Selecting the Appropriate Subtype
* **Question:** Which of the following is the most appropriate subtype definition for the `Month` field in a date record?
  * (A) Float with $1.0 \le x \le 12.0$
  * (B) Integer with $x \ge 0$
  * (C) Integer with $1 \le x \le 12$
  * (D) String of length 2
* **Answer:** **(C) Integer with $1 \le x \le 12$**. It enforces both the discrete integer property and the strict monthly calendar bounds.

---

## Week 1 High-Yield Summary, Quick Revision Sheet & Exam Cheat Sheet

### 1. Core Definitions Quick Reference
* **Computational Thinking:** Formulating problems and step-by-step procedures executable by a computer.
* **Variable:** A named scratchpad location that holds a single mutable value.
* **Iterator:** A mechanism that traverses a collection sequentially one element at a time.
* **Filtering:** Applying a Boolean test to inspect and selectively process records.
* **Data Sanity:** Automated validation checking for domain ranges, missing fields, format consistency, and checksum equalities.
* **Datatype:** A set of valid values paired with a set of permitted operations.
* **Subtype:** A constrained subset of a base datatype enforcing domain safety.
* **Record:** A complex datatype grouping heterogeneous named fields.
* **List:** An ordered, homogeneous sequence of data items.

---

### 2. Standard Flowchart Symbols Reference

```mermaid
flowchart LR
    subgraph Sym ["Flowchart Symbol Guide"]
        direction TB
        S1(["Terminator (Oval): Start / End"])
        S2[/"Parallelogram: Input / Output"/]
        S3["Rectangle: Process / Assignment"]
        S4{"Diamond: Decision (True/False)"}
    end
```

---

### 3. Loop Architecture Invariants
1. **Initialize Outside the Loop:** Always set counters (`count = 0`) and accumulators (`sum = 0`) **before** the loop condition check.
2. **Advance Every Iteration:** Always move the inspected card from Pile 1 to Pile 2 on **every** path through the loop.
3. **Loop Continuation Guard:** The decision `Pile 1 has more cards?` controls loop termination. When it evaluates to `No`, branch directly to output.
4. **Division Safeguard:** Always verify `count > 0` before computing `sum / count`.

---

### 4. Golden Rules for Week 1 Exam & Quiz Questions
* If a question asks for the state of Pile 1 and Pile 2 at termination:
  * **Pile 1 is always completely empty.**
  * **Pile 2 contains all $N$ cards in reverse order of processing.**
* When evaluating compound conditions:
  * In `A AND B`: If $A$ is `False`, the whole condition is immediately `False` (Short-circuit evaluation).
  * In `A OR B`: If $A$ is `True`, the whole condition is immediately `True`.
* When dealing with money:
  * Never use floats; use integer subunits (paise / cents) to prevent rounding inaccuracies.
* When sorting/comparing dates:
  * Transform into integer format: $YYYYMMDD$.
