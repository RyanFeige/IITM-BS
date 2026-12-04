# Week 4: Nested Iterations, The Birthday Paradox, Binning Techniques, Fair Teams, Pronoun Resolution & State Machines

**Course:** IIT Madras BS in Data Science & Applications — Computational Thinking (BSCS1001)  
**Instructors:** Prof. Madhavan Mukund & Prof. G. Venkatesh  
**Playlist Reference:** [Computational Thinking - IIT Madras BS](https://www.youtube.com/playlist?list=PLZ2ps__7DhBYSzaAFqpyQKqmoni-EefS7)  
**Target Audience:** Students & Data Science Learners (Explained in simple, intuitive words without omitting any computational rigor, formal proofs, dry-run tables, or exam edge cases)

---

## Table of Contents
1. [Course Overview & Week 4 Core Focus](#course-overview--week-4-core-focus)
2. [W4_L4.1: Week 4 Tutorial 4.1 (Warm-Up & Transition to Multi-Variable Iteration)](#w4_l41-week-4-tutorial-41-warm-up--transition-to-multi-variable-iteration)
3. [W4_L4.2: Concept of Nested Iterations using the Birthday Paradox (Naive Approach)](#w4_l42-concept-of-nested-iterations-using-the-birthday-paradox-naive-approach)
4. [W4_L4.3: Concept of Nested Iterations using the Birthday Paradox (Using Binning)](#w4_l43-concept-of-nested-iterations-using-the-birthday-paradox-using-binning)
5. [W4_L4.4: Week 4 Tutorial 4.2 (Binning & Nested Loop Comparisons, Step-by-Step Tracing)](#w4_l44-week-4-tutorial-42-binning--nested-loop-comparisons-step-by-step-tracing)
6. [W4_L4.5: Importance of Binning to Reduce Number of Comparisons in Nested Iterations](#w4_l45-importance-of-binning-to-reduce-number-of-comparisons-in-nested-iterations)
7. [W4_L4.6: Concept of Binning to Avoid Complexity (Time vs. Space Trade-offs)](#w4_l46-concept-of-binning-to-avoid-complexity-time-vs-space-trade-offs)
8. [W4_L4.7: Concept of Fair Teams (Balancing Algorithms & Allocation Strategies)](#w4_l47-concept-of-fair-teams-balancing-algorithms--allocation-strategies)
9. [W4_L4.8: Procedure to Find Same Date of Birth for Different Students](#w4_l48-procedure-to-find-same-date-of-birth-for-different-students)
10. [W4_L4.9: Procedure to Resolve Pronoun with its Equivalent Matching Noun](#w4_l49-procedure-to-resolve-pronoun-with-its-equivalent-matching-noun)
11. [W4_L4.10: Week 4 Tutorial 4.3 (Boolean Flag State Machines & Multi-State Parsing)](#w4_l410-week-4-tutorial-43-boolean-flag-state-machines--multi-state-parsing)
12. [Week 4 Practice Assignment Walkthrough & Worked Problems](#week-4-practice-assignment-walkthrough--worked-problems)
13. [Week 4 Graded Assignment Walkthrough & Detailed Solutions (Questions 1–10)](#week-4-graded-assignment-walkthrough--detailed-solutions-questions-110)
14. [Week 4 High-Yield Summary & Exam Cheat Sheet](#week-4-high-yield-summary--exam-cheat-sheet)

---

## Course Overview & Week 4 Core Focus

In the previous weeks, we mastered linear data traversals:
* **Week 1:** Linear single-pass loops (`Pile 1` $\to$ `Pile 2`), counters, accumulators, and basic filtering.
* **Week 2:** Conditional termination (early exits), single-pass running extrema ($\text{Max}/\text{Min}$), tie-breaking logic, and boundary resets.
* **Week 3:** Tabular normalization (Master-Detail tables), two sequential non-nested passes ($O(N) + O(N)$) for relative metrics (e.g. above-average students), procedural abstraction, and side-effect restoration.

**Week 4 represents a profound conceptual leap:** moving from comparing a card against a fixed baseline (or global aggregate) to **comparing cards against other cards within the same or different datasets**.

```mermaid
flowchart LR
    subgraph sub6 ["Iteration Paradigms"]
        A["Single Pass O(N)<br/>(Filter, Count, Sum, Max)"]
        B["Two Sequential Passes O(2N) = O(N)<br/>(Pass 1: Find Average, Pass 2: Filter > Average)"]
        C["Nested Iteration O(N²)<br/>(Compare every Card X with every Card Y)"]
        D["Binning Optimization O(N²/B) or O(N)<br/>(Partition into B Buckets before comparing)"]
    end
    A --> B
    B --> C
    C --> D
    style C fill:#ffebee,stroke:#c62828,stroke-width:2px
    style D fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
    %% mermaid-flow:pos A=279,115 B=279,225 C=279,335 D=279,445
```

### The 6 Big Questions Week 4 Answers:
1. **When is a single loop fundamentally insufficient?** Why do problems involving *pairs, cross-matches, duplicate detection, or internal sequence lookups* mandate nested loops?
2. **The Quadratic Explosion ($O(N^2)$):** Why does comparing every card to every other card cause computational effort to skyrocket from $1,000$ operations to $1,000,000$ operations?
3. **The Birthday Paradox:** Why do we only need 23 people in a room to have a $50\%$ chance of two people sharing a birthday, and how does computational pair-matching prove this?
4. **Binning (The Divide-and-Conquer Antidote):** How does sorting cards into distinct "bins" (e.g. 12 month bins or 3 medal bins) reduce pairwise comparisons by an exact **reduction factor of $B$**?
5. **Time vs. Space Complexity:** When should an algorithm sacrifice memory (extra physical piles/bins) to gain quadratic speedups?
6. **Backward Scanning & State Machines:** How can a nested loop look backward into already-processed cards to resolve grammatical pronouns (*he, she, it*) to their matching nouns?

---

## W4_L4.1: Week 4 Tutorial 4.1 (Warm-Up & Transition to Multi-Variable Iteration)

### 1. The Need to Cross-Reference Cards
Up to Week 3, every algorithm we wrote evaluated a card $X$ in isolation against constants or pre-computed global values:
* *"Does student $X$ have Math marks $> 80$?"* (Local check against constant $80$)
* *"Does student $X$ have Math marks $> \text{ClassAverage}$?"* (Local check against variable computed in Pass 1)

Now, consider these real-world questions:
1. *"Are there any two students in the classroom who share the exact same birthday?"*
2. *"How many pairs of students from the same city achieved identical Physics marks?"*
3. *"Which author in the library wrote books in multiple different languages within the same genre?"*
4. *"In a story text, which character does the pronoun 'He' refer to?"*

> [!IMPORTANT]
> None of these questions can be answered by comparing a card to a static number. Each question requires **comparing card $X$ against another card $Y$**.
> When comparing elements to elements within a collection of size $N$, we enter the realm of **Nested Iteration**.

---

### 2. Physical Card Mechanics: The Three-Pile Architecture
In a single loop, we moved cards from `Pile 1` $\to$ `Pile 2`.  
In a nested loop, we must pick an **outer card $X$**, hold it in our hand, and then iterate through the **rest of the deck** to pick **inner cards $Y$**.

```mermaid
sequenceDiagram
    autonumber
    actor User as Algorithmic Worker
    participant P1 as Pile 1 (Remaining Deck)
    participant Hand as Hand (Current Card X)
    participant P2 as Pile 2 (Evaluated Outer Cards)
    participant P3 as Pile 3 (Temp Inner Reserve)

    User->>P1: Pick top card X
    P1-->>Hand: Hold Card X
    loop Inner Loop (Check all Y against X)
        User->>P1: Pick top card Y
        Note over User,P1: Compare Hand(X) with Y
        User->>P3: Move Y to Pile 3 (Temporary)
    end
    Note over P1: Pile 1 is now EMPTY!
    User->>P2: Move X to Pile 2 (Outer card finished)
    User->>P3: Move ALL cards from Pile 3 back to Pile 1
    Note over P1: Pile 1 restored for next outer card!
```

#### Why `Pile 3` is Mandatory:
If you pick cards $Y$ from `Pile 1` to compare with $X$ and move them to `Pile 2`, they are permanently gone! The next outer card $X_2$ would find an empty deck.  
Therefore:
1. `Pile 1`: Contains cards waiting to be compared.
2. `Hand`: Holds the current outer reference card $X$.
3. `Pile 3`: Temporarily stores inner cards $Y$ during the inner loop pass.
4. `Pile 2`: Permanently stores completed outer cards $X$ that have already been compared against all other cards.

---

## W4_L4.2: Concept of Nested Iterations using the Birthday Paradox (Naive Approach)

### 1. Intuition & The Math of the Birthday Paradox
The **Birthday Paradox** is one of the most famous counter-intuitive results in probability and computational science:
* *Question:* How many randomly chosen people must be in a room before the probability that at least two people share the exact same birthday (day and month, ignoring leap years) exceeds $50\%$?
* *Common Human Guess:* 183 (half of 365).
* *Mathematical Reality:* **Only 23 people!**
* *For 70 people:* The probability is **$99.9\%$**!

```
Probability of a Shared Birthday vs. Number of People:
100% |                                      . - - - - - - (70 people: 99.9%)
 80% |                                . '
 50% | - - - - - - - - - - - - - (23: 50.7%)
 20% |                     . '
  0% | _ _ _ _ _ _ . ' _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
     0         10        20        30        40        50        60        70 (People)
```

#### Why Humans Get It Wrong vs. How Computers Think:
* **The Human Ego Fallacy:** A person thinks: *"What is the chance that someone in the room shares **my** birthday?"* With 23 people, that chance is small ($\approx 22 / 365 \approx 6\%$).
* **The Computational Reality:** The problem does *not* ask who matches *you*. It asks if *any pair* matches!
  With $N = 23$ people, the number of distinct pairs that can be compared is:
  $$\text{Total Pairs} = \binom{23}{2} = \frac{23 \times 22}{2} = 253 \text{ pairs!}$$
  Each of those 253 pairwise comparisons is an independent opportunity for a match to occur!

---

### 2. The Naive Pairwise Comparison Algorithm
Let our dataset be a deck of cards representing $N$ students, where each card $X$ has an attribute `X.DOB` (Day and Month).  
We want to verify computationally whether there is at least one pair of students with the same birthday.

#### The Pseudocode:
```text
hasDuplicate = False
while (Pile 1 has more cards and not hasDuplicate) {
    Read top card X from Pile 1
    Move X to Pile 2
    
    while (Pile 1 has more cards and not hasDuplicate) {
        Read top card Y from Pile 1
        if (X.DOB == Y.DOB) {
            hasDuplicate = True
        }
        Move Y to Pile 3
    }
    
    // Restore Pile 1 for the next outer card
    Move all cards from Pile 3 to Pile 1
}
```

---

### 3. Step-by-Step Execution Trace
Let us trace this naive algorithm with $N = 4$ students:
* Card 1: Alice (`DOB: 14-May`)
* Card 2: Bob (`DOB: 22-Aug`)
* Card 3: Charlie (`DOB: 14-May`)
* Card 4: David (`DOB: 03-Dec`)

| Outer Iteration | Card $X$ Picked | Inner Iteration | Card $Y$ Picked | Comparison (`X.DOB == Y.DOB`) | Match Found? | Action on $Y$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Pass 1** | Alice (`14-May`) | Inner 1 | Bob (`22-Aug`) | `14-May == 22-Aug` $\to$ False | No | Move Bob to Pile 3 |
| | | Inner 2 | Charlie (`14-May`) | `14-May == 14-May` $\to$ **True** | **YES!** | `hasDuplicate = True` |
| **Exit** | Early Termination triggered because `hasDuplicate == True`! Loop stops immediately. | | | | | |

---

### 4. Mathematical Complexity of the Naive Approach
Suppose there are **no matching birthdays** (the worst-case scenario):
* Outer card 1 is compared against $(N - 1)$ cards.
* Outer card 2 is compared against $(N - 2)$ cards.
* Outer card 3 is compared against $(N - 3)$ cards.
* $\dots$
* Outer card $(N - 1)$ is compared against $1$ card.
* Outer card $N$ is compared against $0$ cards.

$$\text{Total Comparisons } C(N) = (N - 1) + (N - 2) + \dots + 2 + 1 = \sum_{i=1}^{N-1} i = \frac{N(N - 1)}{2}$$

#### The Quadratic Growth Table:
| Number of Students ($N$) | Number of Pairwise Comparisons ($N(N-1)/2$) | Order of Growth |
| :---: | :---: | :---: |
| 10 | 45 | Small |
| 23 | 253 | Manageable |
| 100 | 4,950 | Noticeable |
| 1,000 | 499,500 | $\approx 0.5$ Million |
| 10,000 | 49,995,000 | $\approx 50$ Million! |
| 100,000 | 4,999,950,000 | $\approx 5$ Billion! |

> [!CAUTION]
> As $N$ grows, $C(N) \approx \frac{N^2}{2}$. Doubling the dataset quadruples the execution time ($2^2 = 4$).  
> For large datasets, this **naive $O(N^2)$ algorithm is completely unfeasible**. We need a smarter computational strategy!

---

## W4_L4.3: Concept of Nested Iterations using the Birthday Paradox (Using Binning)

### 1. Intuition: Why is the Naive Approach Wasteful?
In the naive approach, we compared Alice (born in May) with Bob (born in August) and David (born in December).
* *Common Sense Realization:* Can someone born in May ever have the same birthday as someone born in August? **Never!**
* *The Flaw:* The naive algorithm wastes $> 90\%$ of its computation making comparisons between records that could not possibly match!

> [!NOTE]
> **Core Idea of Binning (Partitioning):**
> Instead of comparing every card with every other card, **group the cards into separate buckets (bins) based on a common key** (e.g. Birth Month).
> Only compare cards that land inside the **same bin**!

```mermaid
flowchart LR
    subgraph sub10 ["Isolated Comparisons"]
        B5["Bin 5: May"]
        C5["Nested Loop ONLY within May<br/>(Compare Alice with Charlie)"]
        B8["Bin 8: August"]
        C8["Nested Loop ONLY within August"]
    end
    P["Master Deck of N Cards"]
    Distribute{"Distribute by Month"}
    B1["Bin 1: January"]
    B2["Bin 2: February"]
    B12["Bin 12: December"]
    P --> Distribute
    Distribute --> B1
    Distribute --> B2
    Distribute --> B5
    Distribute --> B8
    Distribute --> B12
    B5 --> C5
    B8 --> C8
    %% mermaid-flow:pos P=725,82 Distribute=725,190 B1=1177,323 B2=988,323 B5=725,323 B8=421,323 B12=140,323 C5=725,425 C8=421,425
```

---

### 2. The Binning Algorithm Architecture
1. **Phase 1: Distribution (Single Pass $O(N)$):**
   * Create 12 separate piles (`MonthPile[1..12]`).
   * Iterate through `Pile 1` once. For each card $X$, check `X.Month` and place it into `MonthPile[X.Month]`.
   * Cards are moved directly: exactly $N$ card movements.
2. **Phase 2: Intra-Bin Pairwise Comparisons:**
   * For each of the 12 month piles, run the nested pairwise comparison algorithm *only on that small pile*.
   * If a matching birthday is found in any month pile, terminate.

---

### 3. Numerical Comparison: Naive vs. Binning
Let us assume a cohort of $N = 120$ students, uniformly distributed across the 12 months ($120 / 12 = 10$ students per month):

#### 1. Naive Approach:
$$C_{\text{naive}} = \frac{120 \times 119}{2} = 7,140 \text{ comparisons}$$

#### 2. Binning Approach (12 Bins):
* Each bin contains $n_k = 10$ cards.
* Comparisons in 1 bin:
  $$\frac{10 \times (10 - 1)}{2} = \frac{10 \times 9}{2} = 45 \text{ comparisons}$$
* Total comparisons across all 12 bins:
  $$C_{\text{binning}} = 12 \times 45 = 540 \text{ comparisons}$$

$$\text{Speedup / Reduction Factor} = \frac{7,140}{540} \approx \mathbf{13.22\times \text{ faster!}}$$
By spending a tiny effort to sort cards into 12 piles, we eliminated **$92.4\%$ of all comparisons**!

---

## W4_L4.4: Week 4 Tutorial 4.2 (Binning & Nested Loop Comparisons, Step-by-Step Tracing)

### 1. Dry Run of Pairwise Nested Iteration
Let us trace an algorithm that counts the number of student pairs who scored the exact same marks in Physics.

```text
pairCount = 0
while (Table 1 has more rows) {
    Read top row X from Table 1
    Move X to Table 2
    
    while (Table 1 has more rows) {
        Read top row Y from Table 1
        if (X.Physics == Y.Physics) {
            pairCount = pairCount + 1
        }
        Move Y to Table 3
    }
    Move all rows from Table 3 to Table 1
}
```

#### Given Dataset (`Table 1`):
| Roll No | Name | Physics |
| :---: | :---: | :---: |
| 1 | Aarav | 85 |
| 2 | Bhavya | 90 |
| 3 | Chetan | 85 |
| 4 | Divya | 85 |

#### Execution Trace Table:

| Outer Loop ($X$) | Inner Loop ($Y$) | Condition (`X.Phy == Y.Phy`) | `pairCount` | `Table 1` State | `Table 3` State |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **$X =$ Aarav (85)**<br/>*(Moved to Table 2)* | $Y =$ Bhavya (90) | $85 == 90 \to$ False | 0 | `[Chetan, Divya]` | `[Bhavya]` |
| | $Y =$ Chetan (85) | $85 == 85 \to$ **True** | **1** | `[Divya]` | `[Bhavya, Chetan]` |
| | $Y =$ Divya (85) | $85 == 85 \to$ **True** | **2** | `[]` (Empty) | `[Bhavya, Chetan, Divya]` |
| *End Inner 1* | *Restore Table 3 $\to$ Table 1* | — | 2 | `[Bhavya, Chetan, Divya]` | `[]` (Empty) |
| **$X =$ Bhavya (90)**<br/>*(Moved to Table 2)* | $Y =$ Chetan (85) | $90 == 85 \to$ False | 2 | `[Divya]` | `[Chetan]` |
| | $Y =$ Divya (85) | $90 == 85 \to$ False | 2 | `[]` (Empty) | `[Chetan, Divya]` |
| *End Inner 2* | *Restore Table 3 $\to$ Table 1* | — | 2 | `[Chetan, Divya]` | `[]` (Empty) |
| **$X =$ Chetan (85)**<br/>*(Moved to Table 2)* | $Y =$ Divya (85) | $85 == 85 \to$ **True** | **3** | `[]` (Empty) | `[Divya]` |
| *End Inner 3* | *Restore Table 3 $\to$ Table 1* | — | 3 | `[Divya]` | `[]` (Empty) |
| **$X =$ Divya (85)**<br/>*(Moved to Table 2)* | *(Table 1 is empty)* | Inner loop skips | 3 | `[]` | `[]` |
| *End Program* | **Final Result:** `pairCount = 3` | Pairs: (Aarav, Chetan), (Aarav, Divya), (Chetan, Divya) | | | |

---

### 2. Crucial Invariants to Remember:
1. **Why `Move X to Table 2` occurs BEFORE the inner loop:**
   * If card $X$ was left in `Table 1`, the inner loop would pick $Y = X$ and compare Aarav with Aarav!
   * Moving $X$ to `Table 2` guarantees that a student is **never compared with themselves**.
2. **Why duplicate reverse pairs are never counted:**
   * Notice that we compared (Aarav, Chetan), but we *never* compared (Chetan, Aarav).
   * Why? Because when Chetan became outer card $X$, Aarav was already sitting in `Table 2`!
   * This guarantees that every pair is examined **strictly once**: $\binom{N}{2} = \frac{N(N-1)}{2}$.

---

## W4_L4.5: Importance of Binning to Reduce Number of Comparisons in Nested Iterations

### 1. Formal Mathematical Derivation of Reduction Factor (RF)
Let:
* $N$ = Total number of records in the dataset.
* $B$ = Number of non-empty bins.
* Assume uniform distribution: each bin contains exactly $k = \frac{N}{B}$ records.

#### 1. Total comparisons in the Naive Approach ($C_{\text{naive}}$):
$$C_{\text{naive}} = \frac{N(N - 1)}{2} \approx \frac{N^2}{2}$$

#### 2. Total comparisons in the Binning Approach ($C_{\text{binning}}$):
In each of the $B$ bins, we perform pairwise comparisons on $\frac{N}{B}$ items:
$$C_{\text{single\_bin}} = \frac{\frac{N}{B}\left(\frac{N}{B} - 1\right)}{2} \approx \frac{\left(\frac{N}{B}\right)^2}{2} = \frac{N^2}{2B^2}$$

Summing over all $B$ bins:
$$C_{\text{binning}} = B \times C_{\text{single\_bin}} = B \times \frac{N^2}{2B^2} = \frac{N^2}{2B}$$

#### 3. The Theoretical Reduction Factor (RF):
$$\text{RF} = \frac{C_{\text{naive}}}{C_{\text{binning}}} = \frac{\frac{N^2}{2}}{\frac{N^2}{2B}} = \mathbf{B}$$

> [!TIP]
> **The Binning Reduction Theorem:**
> When $N$ items are distributed uniformly across $B$ bins, the number of pairwise comparisons is reduced by a factor of approximately **$B$**.
> * 10 bins $\implies 10\times$ fewer comparisons!
> * 50 bins $\implies 50\times$ fewer comparisons!
> * 365 bins $\implies 365\times$ fewer comparisons!

---

### 2. What Happens if Data is Skewed (Non-Uniform Distribution)?
The reduction factor of $B$ holds strictly when data is uniformly distributed. What happens in real-world skewed data?

```
Case A: Uniform Distribution (Best Case)
Bin 1: [████] (10)
Bin 2: [████] (10)
Bin 3: [████] (10)
Bin 4: [████] (10)
-> Comparisons = 4 * (10*9/2) = 180 comparisons. (Massive Reduction)

Case B: Extreme Skew (Worst Case)
Bin 1: [████████████████████████████████████] (40)
Bin 2: [] (0)
Bin 3: [] (0)
Bin 4: [] (0)
-> Comparisons = (40*39/2) = 780 comparisons. (Zero Reduction!)
```

* **Mathematical Invariant:** The sum of squares $\sum n_k^2$ is minimized when all $n_k$ are equal ($n_k = N/B$).
* **Rule:** If data is heavily clustered into a single bin, binning on that attribute provides little benefit. Always choose a binning key that **spreads data evenly**.

---

## W4_L4.6: Concept of Binning to Avoid Complexity (Time vs. Space Trade-offs)

### 1. Extreme Binning: Eliminating Nested Iterations Completely ($O(N)$)
Can we push binning so far that we don't even need an inner loop? **Yes!**

Consider the Birthday Paradox with **$B = 365$ bins** (one bin for every single calendar day):
* Instead of keeping piles of cards in each bin and doing pairwise comparisons, we simply maintain a **Frequency Count Array** of size 365:
  `DayCount[1..365] = 0`

#### The Single-Pass Direct-Addressing Algorithm:
```text
hasDuplicate = False
Initialize DayCount array of size 365 with all 0s

while (Pile 1 has more cards and not hasDuplicate) {
    Read top card X from Pile 1
    d = X.DayOfYear   // integer between 1 and 365
    
    if (DayCount[d] == 1) {
        hasDuplicate = True  // Collision detected immediately!
    } else {
        DayCount[d] = 1
    }
    Move X to Pile 2
}
```

#### Algorithmic Comparison:
| Metric | Naive Pairwise Check | Binning into 12 Months | Binning into 365 Days (Hash Array) |
| :--- | :---: | :---: | :---: |
| **Number of Loops** | 2 (Nested) | 2 (Nested within Bins) | **1 (Single Pass Loop!)** |
| **Time Complexity** | $O(N^2)$ | $O(N^2 / 12)$ | **$O(N)$ Linear Time!** |
| **Extra Space / Memory** | 1 Temp Pile ($O(1)$) | 12 Piles ($O(B)$) | 365 Array Slots ($O(365)$) |
| **Comparisons for $N=100$** | 4,950 | $\approx 412$ | **$\le 100$** |

> [!NOTE]
> This is the foundational principle of **Hash Tables and Hash Sets** in computer science: by investing extra memory space (the bins/array), we collapse an expensive $O(N^2)$ nested loop into an instantaneous $O(N)$ linear lookup!

---

## W4_L4.7: Concept of Fair Teams (Balancing Algorithms & Allocation Strategies)

### 1. The Real-World Problem
Suppose we have $N$ students who must be divided into $K$ teams (e.g. 2 teams: Team A and Team B) for a competition.
* If we simply put the first $N/2$ students into Team A and the rest into Team B, Team A might end up with all the top rankers, making the match unfair.
* **Goal of Computational Fairness:** Partition students such that:
  1. Team sizes are equal: $| \text{Size}(A) - \text{Size}(B) | \le 1$.
  2. The overall strength (e.g. sum or average of Total marks) of both teams is as close to identical as possible:
     $$\sum_{s \in \text{Team A}} \text{Marks}(s) \approx \sum_{s \in \text{Team B}} \text{Marks}(s)$$

---

### 2. Algorithmic Allocation Strategies

#### Strategy 1: Greedy Alternating Allocation (Snake / Serpentine Draft)
1. **Sort Phase:** Sort all student cards in descending order of marks:
   $$S_1 \ge S_2 \ge S_3 \ge S_4 \ge \dots \ge S_N$$
2. **Distribution Phase:**
   Instead of pure round-robin ($A, B, A, B$ which gives Team A an unfair advantage on every round: $S_1 > S_2$, $S_3 > S_4$), we reverse the picking order every round:

```
Round 1 (Pick highest):       Team A gets S1,  Team B gets S2
Round 2 (Reverse order):      Team B gets S3,  Team A gets S4
Round 3 (Normal order):       Team A gets S5,  Team B gets S6
Round 4 (Reverse order):      Team B gets S7,  Team A gets S8
```

#### Why Snake Draft Ensures Near-Perfect Fairness:
* Team A gets: $S_1 + S_4 + S_5 + S_8$
* Team B gets: $S_2 + S_3 + S_6 + S_7$
* Notice that in each 4-student block:
  $$(S_1 + S_4) \approx (S_2 + S_3)$$
  Because the top student ($S_1$) is paired with the lowest of the quartet ($S_4$), while Team B gets the two middle students ($S_2, S_3$)!

---

#### Strategy 2: Min-Max Complementary Pairing (Pairing Extremes)
If forming 2-person project partner teams from a ranked list:
* Pair Student $1$ (Highest) with Student $N$ (Lowest).
* Pair Student $2$ (2nd Highest) with Student $N - 1$ (2nd Lowest).
* In general, Pair $(i, N - i + 1)$.
* **Result:** Every two-person team has a combined score that closely approximates the class median sum!

---

## W4_L4.8: Procedure to Find Same Date of Birth for Different Students

### 1. The Standard Procedure Definition
Let us write a formalized, modular procedure `FindSameDOB` that can be invoked on any student card pile.

```text
Procedure FindSameDOB(Pile)
    hasMatch = False
    
    while (Pile has more cards and not hasMatch) {
        Read top card X from Pile
        Move X to TempPileA
        
        while (Pile has more cards and not hasMatch) {
            Read top card Y from Pile
            if (X.DOB == Y.DOB and X.RollNo != Y.RollNo) {
                hasMatch = True
            }
            Move Y to TempPileB
        }
        
        // Restore Pile for next iteration
        Move all cards from TempPileB to Pile
    }
    
    // Complete State Restoration: Restore all outer cards back to Pile
    Move all cards from TempPileA to Pile
    
    return (hasMatch)
End FindSameDOB
```

---

### 2. Crucial Algorithmic Invariants & Edge Cases
1. **The Identity Check (`X.RollNo != Y.RollNo`):**
   * Even though $X$ is moved to `TempPileA` before $Y$ is read from `Pile`, including `X.RollNo != Y.RollNo` provides defensive programming against accidental deck duplications.
2. **The Double Restoration Requirement:**
   * Notice line 18: `Move all cards from TempPileB to Pile` restores inner cards.
   * Notice line 22: `Move all cards from TempPileA to Pile` restores outer cards before `return`.
   * **Side Effect Rule (from Week 3):** If line 22 is omitted, `Pile` will be returned empty or partially depleted, corrupting any subsequent procedures that rely on `Pile`!

---

## W4_L4.9: Procedure to Resolve Pronoun with its Equivalent Matching Noun

### 1. Intuition: The Grammatical Problem in Text Processing
In the `Words` dataset (derived from R.K. Narayan’s *Swami and Friends*), each row represents a word with attributes:
$$\langle \text{Word}, \text{PartOfSpeech}, \text{SentenceId}, \text{LetterCount} \rangle$$

When we read a text:
> *"Swaminathan ran to the tree. **He** climbed it quickly."*

To understand who *"He"* refers to, human readers look backwards to the most recent noun: *"Swaminathan"*.  
Computationally, this is called **Anaphora Resolution** (Pronoun-to-Noun Resolution).

---

### 2. The Physical Card Architecture: The Power of the LIFO Stack
How do we do this using our physical card model?
1. As the outer loop processes words sequentially from `Pile 1`, it places each processed card onto `Pile 2`.
2. Notice the physical property of a pile: **the most recently placed card sits at the very top of `Pile 2`!**
3. Therefore, `Pile 2` functions as a **LIFO (Last-In, First-Out) Stack**!
4. When the outer loop encounters a card $X$ where `X.PartOfSpeech == "Pronoun"`:
   * It immediately initiates a **backward search** by reading from the top of `Pile 2` downward!
   * The very first card $Y$ in `Pile 2` that has `Y.PartOfSpeech == "Noun"` is guaranteed to be the **most recent preceding noun**!

```mermaid
flowchart LR
    subgraph Stream of Text
        P1["Pile 1: Unread Words<br/>[climbed, it, quickly]"]
    end
    Hand["Hand: Current Word X<br/>'He' (Pronoun)"]
    subgraph History Stack
        P2["Pile 2 (Top to Bottom):<br/>1. tree (Noun)<br/>2. the (Article)<br/>3. to (Preposition)<br/>4. ran (Verb)<br/>5. Swaminathan (Proper Noun)"]
    end
    
    Hand -.->|Backward Scan from Top| P2
    P2 -->|First Noun encountered on top| Result["Resolved Antecedent: 'tree'"]
```

---

### 3. Pseudocode for Pronoun Resolution within Sentence Boundaries
A pronoun should only resolve to a noun within the **same sentence** (or previous sentence, depending on rules). If a full stop is crossed during backward scanning, resolution stops.

```text
Procedure ResolvePronoun(Pile1)
    while (Pile1 has more cards) {
        Read top card X from Pile1
        
        if (X.PartOfSpeech == "Pronoun") {
            foundNoun = False
            antecedent = "None"
            
            // Backward search through Pile 2
            while (Pile2 has more cards and not foundNoun) {
                Read top card Y from Pile2
                
                // Stop if we cross a sentence boundary
                if (Y.Word ends with ".") {
                    Move Y to TempPile
                    break
                }
                
                if (Y.PartOfSpeech == "Noun" or Y.PartOfSpeech == "ProperNoun") {
                    antecedent = Y.Word
                    foundNoun = True
                }
                Move Y to TempPile
            }
            
            // Restore Pile 2
            Move all cards from TempPile to Pile2
            Print("Pronoun " + X.Word + " refers to " + antecedent)
        }
        
        Move X to Pile2
    }
End ResolvePronoun
```

---

## W4_L4.10: Week 4 Tutorial 4.3 (Boolean Flag State Machines & Multi-State Parsing)

### 1. The Anatomy of State Tracking with Boolean Flags
In many exam problems, you will encounter algorithms that track the relative order of events in a sequence (e.g. *"words appearing before the first adjective"* vs. *"nouns appearing after the first adjective"*).  
These algorithms use **Boolean Flags as Finite State Machines (FSM)**.

Let us dissect the canonical IIT Madras state-machine pattern:

```text
A = 0, B = 0
P = True, Q = False

while (Table 1 has more rows) {
    Read top row X from Table 1
    
    if (X.PartOfSpeech == "Adjective" and P) {
        P = False
        Q = True
    }
    
    if (X.PartOfSpeech == "Noun" and Q) {
        B = B + 1
    } else {
        if (not Q) {
            A = A + 1
        }
    }
    
    if (X.Word ends with ".") {
        P = True
        Q = False
    }
    Move X to Table 2
}
```

---

### 2. State Diagram Representation

```mermaid
stateDiagram-v2
    [*] --> State_Before_First_Adj: Sentence Starts (P=True, Q=False)
    
    state State_Before_First_Adj {
        note right of State_Before_First_Adj: Condition: not Q is True.<br/>Every word increments A!
    }
    
    State_Before_First_Adj --> State_After_First_Adj: Sees Adjective (P becomes False, Q becomes True)
    
    state State_After_First_Adj {
        note right of State_After_First_Adj: Condition: Q is True.<br/>Only Nouns increment B!
    }
    
    State_After_First_Adj --> State_Before_First_Adj: Word ends with '.' (Reset P=True, Q=False)
    State_Before_First_Adj --> State_Before_First_Adj: Word ends with '.' (Sentence had no adj)
```

---

### 3. Step-by-Step State Analysis:
1. **Initial State (Start of a sentence):**
   * `P = True`, `Q = False`.
   * What does `not Q` mean? `not False` is **`True`**.
   * Therefore, as long as `Q == False`, **every single word processed enters the `else { if (not Q) { A = A + 1 } }` block and increments $A$!**
2. **The Transition Event:**
   * When an `"Adjective"` is encountered AND `P` is `True`:
     * `P` becomes `False` (acting as a "latch" so subsequent adjectives don't re-trigger this block).
     * `Q` becomes `True` (signaling that we are now *past the first adjective*).
3. **State After First Adjective:**
   * Now `Q == True`, so `not Q` is `False` $\implies A$ stops incrementing!
   * If a `"Noun"` is encountered AND `Q` is `True`:
     * $B$ is incremented ($B = B + 1$)!
4. **The Reset Event (End of Sentence):**
   * When `X.Word ends with "."`:
     * `P` is reset to `True`.
     * `Q` is reset to `False`.
     * The state machine resets for the next sentence!

#### Rigorous Semantic Conclusion:
* **Variable $A$ represents:** The total number of words that appear **before the first adjective** in every sentence.
* **Variable $B$ represents:** The total number of **nouns** that appear **after the first adjective** in every sentence.

---

## Week 4 Practice Assignment Walkthrough & Worked Problems

### Problem 1: Identifying the Need for Nested Loops
**Question:** Which of the following algorithmic tasks fundamentally require a nested loop if no helper procedures are used?
* (A) Find the student with the highest total marks in the `Scores` dataset.
* (B) Count how many pairs of students scored the exact same marks in Chemistry.
* (C) Count how many students have at least two vowels in their name.
* (D) Calculate the average Mathematics score of female students.

#### Step-by-Step Analysis:
* **Option (A):** Single loop with running maximum variable `maxScore = 0`. No nested loop needed. $\implies$ **False**
* **Option (B):** Requires comparing student $i$ against student $j$ for all distinct pairs $(i, j)$. Outer loop fixes student $X$, inner loop searches remaining students $Y$. $\implies$ **Requires Nested Loop!**
* **Option (C):** The outer collection is the dataset of students. For *each student*, we must iterate through the sequence of characters in their `Name` string to count vowels. A loop through characters nested inside the loop through students! $\implies$ **Requires Nested Loop!**
* **Option (D):** Single pass with `count` and `sum` variables. No nested loop needed. $\implies$ **False**

**Correct Answers:** **(B) and (C)**

---

### Problem 2: Reduction Factor Calculation
**Question:** A dataset contains $N = 600$ transaction cards. A researcher wants to find pairs of transactions that occurred on the same day of the month ($1 \dots 30$).
1. How many pairwise comparisons are performed using the naive method?
2. If transactions are binned into 30 day bins (assuming an even distribution of 20 cards per bin), how many comparisons are performed?
3. What is the exact reduction factor?

#### Solution:
1. **Naive Comparisons:**
   $$C_{\text{naive}} = \frac{N(N - 1)}{2} = \frac{600 \times 599}{2} = \mathbf{179,700} \text{ comparisons}$$
2. **Binning Comparisons:**
   * Cards per bin $k = 600 / 30 = 20$.
   * Comparisons in one bin: $\frac{20 \times 19}{2} = 190$.
   * Across all 30 bins:
     $$C_{\text{binning}} = 30 \times 190 = \mathbf{5,700} \text{ comparisons}$$
3. **Exact Reduction Factor:**
   $$\text{RF} = \frac{179,700}{5,700} = \mathbf{31.526}$$
   *(Notice that $\text{RF} \approx B = 30$, with the slight difference due to the $N-1$ term!)*

---

## Week 4 Graded Assignment Walkthrough & Detailed Solutions (Questions 1–10)

---

### Question 1 [MSQ - 4 Marks]
**Statement:**  
For which of the following situations is a nested loop needed? (Assume that no procedure is used.)
* (a) To find the number of authors who have written a book in "French" in 2007 from the "Library" dataset.
* (b) To find the number of pairs of students who have scored the same Physics marks from the "Scores" dataset.
* (c) To find the number of players who have won a medal in "Wrestling" from the "Sports" dataset.
* (d) To find the number of students with at least two vowels in their name from the "Scores" dataset.

#### Comprehensive Solution & Verification:
* **Option (a):** A single loop iterating over all books with a compound condition `if (Genre == "French" and Year == 2007) count = count + 1`. Does not require a nested loop.
* **Option (b):** To form a **pair of students**, we must compare student $X$ against every other student $Y$. The outer loop selects student $X$, and the inner loop iterates through the rest of the table. **Nested loop mandatory.**
* **Option (c):** A single loop iterating over all player records with `if (Sport == "Wrestling") count = count + 1`. Does not require a nested loop.
* **Option (d):** The outer loop reads student card $X$. Inside, to count vowels in `X.Name`, an inner loop must iterate character-by-character from index $1$ to $\text{length}(X.\text{Name})$. Without using an abstract procedure like `countVowels()`, this explicitly requires a loop inside a loop. **Nested loop mandatory.**

**Correct Options:** **(b), (d)**

---

### Question 2 [4 Marks]
**Statement:**  
The following pseudocode is executed using the `Scores` dataset. Assume that `length(x)` is a procedure that returns the number of letters present in a word $x$. What will $A$ represent at the end of the execution?

```text
A = 0
while (Table 1 has more rows) {
    Read the first row X in Table 1
    i = 1
    B = True
    C = X.Name
    
    while (i <= length(C)) {
        if (ith letter of C is a vowel) {
            B = False
        }
        i = i + 1
    }
    
    if (B) {
        A = A + 1
    }
    Move X to Table 2
}
```

#### Comprehensive Solution & Verification:
1. Outer loop reads each student row $X$ from `Table 1`.
2. For each student, $B$ is initialized to `True`.
3. The inner `while` loop checks each character of the name $C$ from $i = 1$ to `length(C)`.
4. If **any** letter is a vowel (`A, E, I, O, U`), the flag $B$ is flipped to `False`.
5. If the inner loop finishes and $B$ is still `True`, it means **not a single vowel was found** in `X.Name`.
6. Only in that case is $A$ incremented: `A = A + 1`.

**Final Answer:**  
**Number of students whose names do not contain any vowels** (or names without vowels).

---

### Question 3 [4 Marks]
**Statement:**  
The following pseudocode is executed using the `Library` dataset. What will $C$ represent at the end of the execution? Assume that there is only one row corresponding to each author in the "Library" dataset.

```text
C = 0
while (Table 1 has more rows) {
    Read the first row X in Table 1
    Move X to Table 2
    
    while (Table 1 has more rows) {
        Read the first row Y in Table 1
        if (findPair(X, Y)) {
            C = C + 1
        }
        Move Y to Table 3
    }
    Move all rows from Table 3 to Table 1
}

Procedure findPair(X, Y)
    if (X.Genre == Y.Genre and X.Language != Y.Language) {
        return (True)
    } else {
        return (False)
    }
End findPair
```

#### Comprehensive Solution & Verification:
1. The outer and inner while loops form the standard pairwise iteration blueprint.
2. `Move X to Table 2` occurs before the inner loop, guaranteeing distinct author pairs $(X, Y)$ without self-comparison or duplicate reverse counting.
3. The procedure `findPair(X, Y)` returns `True` if and only if:
   * Both authors write in the **same genre** (`X.Genre == Y.Genre`), **AND**
   * They write in **different languages** (`X.Language != Y.Language`).
4. Whenever `findPair` returns `True`, counter $C$ is incremented by 1.

**Final Answer:**  
**(d) Number of pairs of authors who have written same genre books in different languages.**

---

### Question 4 [5 Marks]
**Statement:**  
Two words are said to be **special** if they fulfill following conditions:
* Number of vowels are same in both the words.
* Number of consonants are not same in both the words.

The given pseudocode is executed using the `Words` dataset. The variable `count` counts the number of special pairs. Choose the correct code fragment(s) to complete the pseudocode.

```text
count = 0
while (Table 1 has more rows) {
    Read the first row X in Table 1
    Move X to Table 2
    while (Table 1 has more rows) {
        Read the first row Y in Table 1
        
        // **********************
        // Fill here
        // **********************
        
        Move Y to Table 3
    }
    Move all rows from Table 3 to Table 1
}

Procedure vCount(Z)
    vowelCount = 0, i = 1
    while (i <= Z.LetterCount) {
        if (ith letter of Z.Word is a vowel) {
            vowelCount = vowelCount + 1
        }
        i = i + 1
    }
    return (vowelCount)
End vCount
```

#### Options:
* (a) `if (X.LetterCount == Y.LetterCount) { if (vCount(X) == vCount(Y)) { count = count + 1 } }`
* (b) `if (X.LetterCount != Y.LetterCount) { if (vCount(X) == vCount(Y)) { count = count + 1 } }`
* (c) `if (X.LetterCount == Y.LetterCount) { if (vCount(X) != vCount(Y)) { count = count + 1 } }`
* (d) `if (X.LetterCount != Y.LetterCount) { if (vCount(X) != vCount(Y)) { count = count + 1 } }`

#### Comprehensive Solution & Verification:
Let $V(W)$ be the number of vowels and $C(W)$ be the number of consonants in a word $W$.  
Total letters: $\text{LetterCount}(W) = V(W) + C(W)$.

The conditions for a special pair $(X, Y)$ are:
1. $V(X) = V(Y)$ (Same number of vowels)
2. $C(X) \ne C(Y)$ (Different number of consonants)

Now express total letter counts:
$$\text{LetterCount}(X) - \text{LetterCount}(Y) = [V(X) + C(X)] - [V(Y) + C(Y)]$$
Since $V(X) = V(Y)$, the vowel counts cancel out:
$$\text{LetterCount}(X) - \text{LetterCount}(Y) = C(X) - C(Y)$$

Therefore:
* $C(X) \ne C(Y) \iff \mathbf{X.LetterCount \ne Y.LetterCount}$!
* If two words have the *same* letter count and the *same* vowel count, they *must* have the same consonant count (which violates condition 2!).
* Hence, for the consonants to differ while vowels are equal, the words **must have different LetterCounts**!

Thus, the condition is:
`if (X.LetterCount != Y.LetterCount) { if (vCount(X) == vCount(Y)) { count = count + 1 } }`

**Correct Option:** **(b)**

---

### Questions 5 & 6 Context
The following pseudocode is executed using the `Scores` dataset. The variables $M, P,$ and $C$ store the number of students in Mathematics, Physics, and Chemistry clubs respectively.

```text
M = 0, P = 0, C = 0
while (Table 1 has more rows) {
    Read the first row X in Table 1
    subject = maxSubject(X)
    
    if (X.subject > 90) {
        if (subject == "Mathematics") { M = M + 1 }
        if (subject == "Physics")     { P = P + 1 }
        if (subject == "Chemistry")   { C = C + 1 }
    }
    Move X to Table 2
}

Procedure maxSubject(Z)
    if (Z.Chemistry > Z.Mathematics) {
        if (Z.Chemistry > Z.Physics) {
            return ("Chemistry")
        } else {
            return ("Physics")
        }
    } else {
        if (Z.Mathematics > Z.Physics) {
            return ("Mathematics")
        } else {
            return ("Physics")
        }
    }
End maxSubject
```

---

### Question 5 [5 Marks]
**Statement:**  
Which club can a student join if he/she gets 91 marks in all three subjects?
* (a) Physics
* (b) Chemistry
* (c) Mathematics
* (d) The student cannot join any club

#### Comprehensive Solution & Verification:
Let the student's marks be $\text{Math} = 91, \text{Phys} = 91, \text{Chem} = 91$.  
Trace `maxSubject(Z)`:
1. First outer check: `if (Z.Chemistry > Z.Mathematics)`
   * Is $91 > 91$? **False** (strict inequality fails).
2. Code enters the `else` branch of the outer check!
3. Inside the `else` branch: `if (Z.Mathematics > Z.Physics)`
   * Is $91 > 91$? **False** (strict inequality fails).
4. Code enters the inner `else` branch:
   * Executes: `return ("Physics")`!
5. Back in main code:
   * `subject = "Physics"`.
   * Check: `X.Physics > 90` $\implies 91 > 90$ is `True`.
   * Increments `P = P + 1`.

**Correct Option:** **(a) Physics**

---

### Question 6 [4 Marks]
**Statement:**  
Can a student join more than one club?
* (a) Yes, if the student has scored more than 90 marks in at least two subjects
* (b) Yes, if the student has scored more than 90 marks in Mathematics and Chemistry
* (c) Yes, if the student has secured more than 90 marks and the same marks in Mathematics and Chemistry
* (d) No, a student cannot join more than one club

#### Comprehensive Solution & Verification:
1. In the procedure `maxSubject(Z)`, every single execution branch terminates in a `return` statement that returns **exactly one string** (`"Chemistry"`, `"Physics"`, or `"Mathematics"`).
2. The calling code receives this single string in variable `subject`.
3. The three `if` blocks are mutually exclusive checks against the value of `subject`:
   * `if (subject == "Mathematics")`
   * `if (subject == "Physics")`
   * `if (subject == "Chemistry")`
4. Since `subject` can only hold one string at a time, at most one counter ($M, P,$ or $C$) can ever be incremented for any given student!

**Correct Option:** **(d) No, a student cannot join more than one club**

---

### Question 7 [4 Marks]
**Statement:**  
The given pseudocode is executed using the `Shopping Bills` dataset. `frac` stores the ratio of the number of customers who purchased both "Soap" and "Facewash" to the number of customers who purchased "Facewash". Choose the correct code fragment to complete the pseudocode. (Assume there is at least one customer who has purchased "Facewash").

```text
mCount = 0, bCount = 0
while (Pile 1 has more cards) {
    Read the top card X in Pile 1
    
    // *********************
    // Fill the code
    // *********************
    
    Move X to Pile 2
}
frac = bCount / mCount

Procedure isItem(Y, A)
    C = False
    while (Card Y has more items) {
        Read an item Z from ItemList of card Y
        if (Z.Item == A) {
            C = True
        }
        Remove Z from ItemList of Y
    }
    return (C)
End isItem
```

#### Comprehensive Solution & Verification:
* Target Ratio:
  $$\text{frac} = \frac{\text{Customers who bought Both (Soap AND Facewash)}}{\text{Customers who bought Facewash}} = \frac{\text{bCount}}{\text{mCount}}$$
* Therefore:
  * `mCount` must count every customer who bought **Facewash**.
  * `bCount` must count customers who bought **both Facewash AND Soap**.
* Notice that anyone who bought *both* has certainly bought *Facewash*.
* Therefore, the clean nested conditional structure is:
  ```text
  if (isItem(X, "Facewash")) {
      mCount = mCount + 1
      if (isItem(X, "Soap")) {
          bCount = bCount + 1
      }
  }
  ```
  * If the customer bought Facewash, increment `mCount`.
  * Then (and only then), check if they also bought Soap; if yes, increment `bCount`.

**Correct Option:** **(d)**

---

### Question 8 [MSQ - 4 Marks]
**Statement:**  
The following pseudocode is executed using the `Olympics` dataset. At the end of execution, $A, B,$ and $C$ store the number of pairs of players from the same nation who have won the same medal in different years. Assume that one player has won only one medal. Choose the correct code fragment(s) to complete the pseudocode.

```text
A = 0, B = 0, C = 0
while (Table 1 has more rows) {
    Read the first row X in Table 1
    if (X.Medal == "Gold")   { Move X to Table 2 }
    if (X.Medal == "Silver") { Move X to Table 3 }
    if (X.Medal == "Bronze") { Move X to Table 4 }
}

A = similarPlayers(Table 2)
B = similarPlayers(Table 3)
C = similarPlayers(Table 4)

Procedure similarPlayers(TableX)
    D = 0
    while (TableX has more rows) {
        Read the first row Y in TableX
        Move Y to TableY
        while (TableX has more rows) {
            Read the first row Z in TableX
            
            // **********************
            // Fill here
            // **********************
            
            Move Z to TableZ
        }
        Move all rows from TableZ to TableX
    }
    return (D)
End similarPlayers
```

#### Options:
* (a) `if (Y.Nationality == Z.Nationality) { if (Y.Year != Z.Year) { D = D + 1 } }`
* (b) `if (Y.Year != Z.Year) { if (Y.Nationality == Z.Nationality) { D = D + 1 } }`
* (c) `if (Y.Year != Z.Year and Y.Nationality == Z.Nationality) { D = D + 1 }`
* (d) `if (Y.Year != Z.Year or Y.Nationality == Z.Nationality) { D = D + 1 }`

#### Comprehensive Solution & Verification:
1. Notice the main program performs **Binning**: it partitions players into `Table 2` (Gold), `Table 3` (Silver), and `Table 4` (Bronze).
2. Because `similarPlayers` is called on each bin independently, all players inside `TableX` are already guaranteed to have won the **same medal**.
3. Now, inside `similarPlayers`, we need pairs $(Y, Z)$ that satisfy two remaining conditions:
   * **Same Nation:** `Y.Nationality == Z.Nationality`
   * **Different Year:** `Y.Year != Z.Year`
4. In Boolean logic, the compound condition $P \land Q$ can be written identically as:
   * A single compound `and` statement: `if (P and Q)` $\implies$ Option (c)
   * Nested `if` statements: `if (P) { if (Q) { ... } }` $\implies$ Option (a) and Option (b)
5. Option (d) uses `or`, which would count players who merely competed in different years even if they were from completely different countries.

**Correct Options:** **(a), (b), (c)**

---

### Questions 9 & 10 Context
The following pseudocode is executed using the `Words` dataset:

```text
A = 0, B = 0
P = True, Q = False

while (Table 1 has more rows) {
    Read the first row X in Table 1
    
    if (X.PartOfSpeech == "Adjective" and P) {
        P = False
        Q = True
    }
    
    if (X.PartOfSpeech == "Noun" and Q) {
        B = B + 1
    } else {
        if (not Q) {
            A = A + 1
        }
    }
    
    if (X.Word ends with a full stop) {
        P = True
        Q = False
    }
    Move X to Table 2
}
```

---

### Question 9 [4 Marks]
**Statement:**  
What will $A$ represent at the end of execution?
* (a) Number of words after the first noun in every sentence which are not adjectives
* (b) Number of words which appear before the first adjective in every sentence
* (c) Number of words other than nouns which appear before the first adjective in every sentence
* (d) Number of words after the first adjectives in every sentence which are not nouns

#### Comprehensive Solution & Verification:
1. Look at the increment condition for $A$:
   ```text
   if (not Q) {
       A = A + 1
   }
   ```
2. Initially, at the start of every sentence, $Q = \text{False}$, so `not Q` is **`True`**.
3. What changes $Q$ to `True`? Only the arrival of the first Adjective:
   ```text
   if (X.PartOfSpeech == "Adjective" and P) {
       P = False
       Q = True
   }
   ```
4. Once an adjective is seen, $Q$ becomes `True` $\implies$ `not Q` becomes `False` $\implies A$ stops incrementing!
5. Note: When $Q$ is `False`, the condition `X.PartOfSpeech == "Noun" and Q` is `False`, so the flow *always* goes to the `else` branch and increments $A$, regardless of whether the word is a noun, verb, adverb, or pronoun!
6. Therefore, $A$ tallies every word from the start of the sentence up until the first adjective!

**Correct Option:** **(b) Number of words which appear before the first adjective in every sentence**

---

### Question 10 [4 Marks]
**Statement:**  
What will $B$ represent at the end of execution?
* (a) Number of nouns after the second adjective in every sentence
* (b) Number of nouns before the second adjective in every sentence
* (c) Number of nouns before the first adjective in every sentence
* (d) Number of nouns after the first adjective in every sentence

#### Comprehensive Solution & Verification:
1. Look at the increment condition for $B$:
   ```text
   if (X.PartOfSpeech == "Noun" and Q) {
       B = B + 1
   }
   ```
2. For $B$ to increment, two conditions must hold simultaneously:
   * The word must be a **Noun** (`X.PartOfSpeech == "Noun"`).
   * The flag $Q$ must be **`True`**.
3. As analyzed in Question 9, $Q$ is set to `True` when the first adjective is encountered, and remains `True` until the sentence ends with a full stop.
4. Hence, $B$ counts every noun that appears **after the first adjective** within each sentence.

**Correct Option:** **(d) Number of nouns after the first adjective in every sentence**

---

## Week 4 High-Yield Summary & Exam Cheat Sheet

### 1. Loop Paradigm Decision Matrix
When solving CT exam problems, quickly classify the required loop structure:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 820 370" width="820" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="ct-tree-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- Root Node -->
  <rect x="290" y="10" width="240" height="40" rx="8" fill="#38bdf8" fill-opacity="0.15" stroke="#38bdf8" stroke-width="2"/>
  <text x="410" y="35" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">WHAT IS BEING COMPARED?</text>

  <!-- Top Branches -->
  <path d="M 330 50 L 150 90" fill="none" stroke="#38bdf8" stroke-width="1.5"/>
  <path d="M 490 50 L 590 90" fill="none" stroke="#38bdf8" stroke-width="1.5"/>

  <!-- Left Branch: Single Pass -->
  <rect x="20" y="90" width="260" height="75" rx="8" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1.5"/>
  <text x="150" y="112" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">Against Static Constant / Threshold</text>
  <text x="150" y="130" fill="currentColor" font-size="11" text-anchor="middle">E.g., Card.Math &gt; 80</text>
  <text x="150" y="150" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">SINGLE PASS — O(N)</text>

  <!-- Right Branch Node: Card vs Card -->
  <rect x="460" y="90" width="260" height="45" rx="8" fill="#a78bfa" fill-opacity="0.08" stroke="#a78bfa" stroke-width="1.5"/>
  <text x="590" y="118" fill="#a78bfa" font-size="12" font-weight="700" text-anchor="middle">Card Against Another Card</text>

  <!-- Sub-branches of Right Node -->
  <path d="M 520 135 L 400 175" fill="none" stroke="#a78bfa" stroke-width="1.5"/>
  <path d="M 660 135 L 700 175" fill="none" stroke="#a78bfa" stroke-width="1.5"/>

  <!-- Sub-branch 1: Two Sequential Passes -->
  <rect x="270" y="175" width="260" height="85" rx="8" fill="#38bdf8" fill-opacity="0.08" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="400" y="198" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">Against Global Summary Metric</text>
  <text x="400" y="216" fill="currentColor" font-size="11" text-anchor="middle">E.g., Card.Total &gt; Class Average</text>
  <text x="400" y="235" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">2 SEQUENTIAL PASSES — O(2N) = O(N)</text>
  <text x="400" y="250" fill="#94a3b8" font-size="10" text-anchor="middle">Pass 1: Find Avg  •  Pass 2: Filter &gt; Avg</text>

  <!-- Sub-branch 2: Card vs Individual Other Cards -->
  <rect x="560" y="175" width="240" height="50" rx="8" fill="#fbbf24" fill-opacity="0.08" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="680" y="196" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">Individual Other Cards</text>
  <text x="680" y="212" fill="#94a3b8" font-size="10" text-anchor="middle">(Pairs, Duplicates, Same Birthday)</text>

  <!-- Further Split into Naive vs Binning -->
  <path d="M 620 225 L 570 265" fill="none" stroke="#fbbf24" stroke-width="1.5"/>
  <path d="M 740 225 L 750 265" fill="none" stroke="#fbbf24" stroke-width="1.5"/>

  <!-- Naive Nested Loop -->
  <rect x="460" y="265" width="200" height="90" rx="8" fill="#f43f5e" fill-opacity="0.08" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="560" y="288" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">No Common Key Available</text>
  <text x="560" y="306" fill="#f43f5e" font-size="12" font-weight="700" text-anchor="middle">NAIVE NESTED LOOP</text>
  <text x="560" y="324" fill="currentColor" font-size="11" text-anchor="middle">O(N²) Complexity</text>
  <text x="560" y="342" fill="#94a3b8" font-size="10" text-anchor="middle">N(N − 1) / 2 comparisons</text>

  <!-- Binning Technique -->
  <rect x="680" y="265" width="130" height="90" rx="8" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1.5"/>
  <text x="745" y="288" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Common Key Exists</text>
  <text x="745" y="306" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">BINNING</text>
  <text x="745" y="324" fill="currentColor" font-size="11" text-anchor="middle">O(N² / B) Time</text>
  <text x="745" y="342" fill="#34d399" font-size="10" text-anchor="middle">Speedup factor of B!</text>
</svg>
</div>

---

### 2. Core Mathematical Formulas
* **All distinct unordered pairs $(i < j)$:**
  $$C = \binom{N}{2} = \frac{N(N - 1)}{2} \approx \frac{N^2}{2}$$
* **All ordered pairs $(i \ne j)$:**
  $$C = N(N - 1) = N^2 - N$$
* **Pairs with Binning ($B$ uniform bins of size $N/B$):**
  $$C_{\text{binning}} = B \times \frac{\frac{N}{B}\left(\frac{N}{B} - 1\right)}{2} \approx \frac{N^2}{2B}$$
* **Binning Reduction Factor:**
  $$\text{RF} \approx \mathbf{B}$$

---

### 3. Canonical Nested Loop Pile Invariants
To guarantee correctness in card-based nested loops:
1. **Never compare a card with itself:** Move outer card $X$ from `Table 1` to `Table 2` *before* starting the inner loop.
2. **Never count reverse duplicates:** By taking $Y$ only from `Table 1` (the remaining unread cards), you guarantee $j > i$.
3. **Always preserve inner cards:** Inner cards $Y$ must be collected in a temporary pile (`Table 3`) and restored to `Table 1` after the inner loop finishes.
4. **Always preserve outer cards:** If writing a procedure, restore `Table 2` back to `Table 1` before returning.

---

### 4. Boolean State Machine Rules
* **Flag initialized to `True`, flipped to `False` on event:**
  Acts as a gatekeeper: tracks whether an event has *not yet occurred* (e.g. "before first adjective", "no vowels found").
* **Flag initialized to `False`, flipped to `True` on event:**
  Acts as an activator: tracks whether an event has *already occurred* (e.g. "after first adjective", "has duplicate").
* **Reset on boundary:**
  Always check for sentence boundary (`Word ends with '.'`) or customer boundary (`Bill ends`) to reset flags for the next logical sequence.
