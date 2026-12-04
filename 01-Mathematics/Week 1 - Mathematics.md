# Week 1: Numbers, Sets, Relations, Functions & Foundations of Mathematics

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Mathematics 1 (Mathematics for Data Science I)  
> **Playlist Reference:** [Foundational Mathematics Week 1](https://www.youtube.com/playlist?list=PLZ2ps__7DhBZYDZo9A0pZ_i0xhstrk5cR)  
> **Related Notes:** [[Week 2 - Mathematics]], [[Week 3 - Mathematics]]  
> **Target Audience:** Students & Data Science Learners (Intuitive, easy-to-understand explanations with full mathematical rigor, step-by-step derivations, visual geometric models, and complete lecture coverage)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#W1_L1 Natural Numbers & Their Operations|W1_L1: Natural Numbers & Their Operations]]
> 2. [[#W1_L2 Rational Numbers & Their Properties|W1_L2: Rational Numbers & Their Properties]]
> 3. [[#W1_L3 Real & Complex Numbers|W1_L3: Real & Complex Numbers]]
> 4. [[#W1_L4 Set Theory Introduction & Basic Operations|W1_L4: Set Theory: Introduction & Basic Operations]]
> 5. [[#W1_L5 Subsets, Set Comprehension & Real Intervals|W1_L5: Subsets, Set Comprehension & Real Intervals]]
> 6. [[#W1_L5A Sets Worked Examples & Practice|W1_L5A: Sets Worked Examples & Practice]]
> 7. [[#W1_L5B Counting Problems & Venn Diagrams|W1_L5B: Counting Problems & Venn Diagrams]]
> 8. [[#W1_L6 Relations, Cartesian Products & Equivalence|W1_L6: Relations, Cartesian Products & Equivalence]]
> 9. [[#W1_L7 Functions Domain, Codomain, Range & Mappings|W1_L7: Functions: Domain, Codomain, Range & Mappings]]
> 10. [[#W1_L7A Relations in Computer Science & Database Joins|W1_L7A: Relations in Computer Science & Database Joins]]
> 11. [[#W1_L7B Function Examples, Extrema & Growth Rates|W1_L7B: Function Examples, Extrema & Growth Rates]]
> 12. [[#W1_L8 Prime Numbers, Euclid's Proof & Cryptography|W1_L8: Prime Numbers, Euclid's Proof & Cryptography]]
> 13. [[#W1_L9 Irrational Numbers & The Proof of sqrt 2|W1_L9: Irrational Numbers & The Proof of $\sqrt{2}$]]
> 14. [[#W1_L10 Sets vs Collections & Russell's Paradox|W1_L10: Sets vs. Collections & Russell's Paradox]]
> 15. [[#W1_L11 Degrees of Infinity Countable & Uncountable Sets|W1_L11: Degrees of Infinity: Countable & Uncountable Sets]]
> 16. [[#Week 1 Master Summary & Exam Revision Quick Sheet|Week 1 Master Summary & Exam Revision Quick Sheet]]

---

## W1_L1: Natural Numbers & Their Operations

### 1. Counting & The Concept of Number
* Numbers originated historically from the practical human need to **count** discrete physical objects (sheep, grains, moons, coins).
* If you see 7 apples and 7 pencils, the number **$7$** is an abstract mathematical concept representing the shared invariant property: their common quantity.
* **The Role of Zero ($0$):** Formalized in ancient Indian mathematics (Brahmagupta, ~628 CE), zero represents the complete absence of quantity ("counting nothing"). Zero is the fundamental cornerstone of the place-value positional decimal system used globally today.

---

### 2. Natural Numbers ($\mathbb{N}$ and $\mathbb{N}_0$)
* The set of counting numbers is denoted by the blackboard bold symbol $\mathbb{N}$.

> [!NOTE] Notation Convention in this Course
> In this curriculum, natural numbers strictly include zero:
> $$\mathbb{N} = \{0, 1, 2, 3, 4, \dots\}$$
> In standard mathematical literature where zero is explicitly distinguished, it is written as:
> $$\mathbb{N}_0 = \{0, 1, 2, 3, 4, \dots\} \quad \text{and} \quad \mathbb{N}^+ = \{1, 2, 3, 4, \dots\}$$
> For all IITM BS Mathematics courses, $\mathbb{N}$ includes $0$.

---

### 3. Arithmetic Operations & The Need for Integers ($\mathbb{Z}$)
A foundational question in abstract algebra and number systems is:
*If we pick any two numbers from a set $S$ and perform an operation $\star$, does the result always stay inside $S$?* This property is called **Closure**.

* **Addition ($+$):** For all $a, b \in \mathbb{N}$, $a + b \in \mathbb{N}$ (**Always Closed**).
* **Multiplication ($\times$):** Repeated addition. $m \times n$ means taking $m$ objects and repeating them $n$ times. For all $a, b \in \mathbb{N}$, $a \times b \in \mathbb{N}$ (**Always Closed**).
* **Subtraction ($-$) Fails Closure:**
  If you have $5$ items and take away $6$, no natural number can represent the result ($5 - 6 = -1 \notin \mathbb{N}$).
  To permit subtraction between any two numbers, we mirror our number system symmetrically below zero by introducing **negative numbers**.

#### Closure Properties Across Number Systems

| Number System | Symbol | Addition ($+$) | Multiplication ($\times$) | Subtraction ($-$) | Division ($\div$, divisor $\neq 0$) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Natural Numbers** | $\mathbb{N}$ | Closed | Closed | Not Closed ($3 - 5 = -2 \notin \mathbb{N}$) | Not Closed ($3 \div 2 = 1.5 \notin \mathbb{N}$) |
| **Integers** | $\mathbb{Z}$ | Closed | Closed | Closed | Not Closed ($7 \div 2 = 3.5 \notin \mathbb{Z}$) |
| **Rational Numbers** | $\mathbb{Q}$ | Closed | Closed | Closed | Closed |
| **Real Numbers** | $\mathbb{R}$ | Closed | Closed | Closed | Closed |
| **Complex Numbers** | $\mathbb{C}$ | Closed | Closed | Closed | Closed |

---

### 4. The Integers ($\mathbb{Z}$) and the Number Line
* The symbol $\mathbb{Z}$ originates from the German word *Zahlen* ("numbers"):
  $$\mathbb{Z} = \{\dots, -3, -2, -1, 0, 1, 2, 3, \dots\}$$
* **The Integer Number Line:** Integers form an infinite, discrete chain stretching symmetrically in both directions:
  $$\longleftarrow -3 \quad -2 \quad -1 \quad 0 \quad 1 \quad 2 \quad 3 \longrightarrow$$
  * Moving rightward: values strictly increase.
  * Moving leftward: values strictly decrease.
  * $0$ is the unique origin / neutral additive identity: $x + 0 = x$. It is neither strictly positive nor strictly negative.

---

### 5. Division and the Division Algorithm
When dividing an integer $m$ by a positive integer $n$, the quotient is not always an integer. Rather than jumping directly into fractions, classical number theory relies on integer quotient and remainder:

> [!NOTE] The Division Algorithm (Euclidean Division)
> For any dividend $m \in \mathbb{Z}$ and positive divisor $n \in \mathbb{N}$ ($n > 0$), there exist **unique** integers $q$ (quotient) and $r$ (remainder) such that:
> $$\boxed{m = q \cdot n + r \quad \text{where } 0 \le r < n}$$

* **Quotient ($q$):** The integer number of times $n$ fits completely into $m$: $q = \lfloor m / n \rfloor$.
* **Remainder ($r$):** The non-negative leftover portion, written using the modulo operator:
  $$r = m \bmod n$$
* *Example with negative dividend:* If $m = -17$ and $n = 5$:
  $$-17 = (-4) \cdot 5 + 3 \implies q = -4, \; r = 3 \quad (0 \le 3 < 5)$$
  *(Notice the remainder is always strictly non-negative!).*

---

### 6. Divisibility and Factors
* **Definition:** We say integer $a$ divides integer $b$ (written $a \mid b$) if the remainder when dividing $b$ by $a$ is zero:
  $$a \mid b \iff b \bmod a = 0 \iff \exists k \in \mathbb{Z} \text{ such that } b = k \cdot a$$
* If $a \mid b$, then $a$ is called a **factor** (or divisor) of $b$, and $b$ is a **multiple** of $a$.
* *Example:* Factors of $24$ are $\{1, 2, 3, 4, 6, 8, 12, 24\}$.

---

### 7. Prime Numbers and Composite Numbers
* **Definition of Prime Number:** An integer $p > 1$ is prime if it has **exactly two distinct positive divisors**: $1$ and itself.
  $$\mathbb{P} = \{2, 3, 5, 7, 11, 13, 17, 19, 23, 29, 31, \dots\}$$

> [!TIP] Crucial Properties of Primes
> * **Why $1$ is NOT prime:** $1$ has only *one* positive divisor ($1$). Excluding $1$ is mandatory; including it would break the uniqueness of prime factorization ($6 = 2 \times 3 = 1 \times 2 \times 3 = 1^5 \times 2 \times 3$).
> * **$2$ is special:** $2$ is the smallest prime and the **only even prime** in existence. Every even number greater than 2 is divisible by 2 and therefore composite.
> * **Composite Numbers:** Integers greater than $1$ that have three or more distinct factors.

---

### 8. The Sieve of Eratosthenes (Generating Primes up to $N$)
A systematic algorithmic method (created ~200 BCE) to discover all prime numbers up to a given limit $N$:
1. Write down all integers from $2$ to $N$ in a grid.
2. The first uncrossed number is $2$ (prime). Mark all multiples of $2$ ($4, 6, 8, \dots$) as composite.
3. The next uncrossed number is $3$ (prime). Mark all multiples of $3$ ($9, 15, 21, \dots$) as composite.
4. The next uncrossed number is $5$ (prime). Mark all multiples of $5$ ($25, 35, \dots$).
5. The next uncrossed number is $7$ (prime). Mark all multiples of $7$ ($49, 77, 91$).
6. **Stopping Criterion:** Stop once the prime exceeds $\sqrt{N}$. For $N = 100$, since $\sqrt{100} = 10$, once you test primes up to $7$, all remaining uncrossed numbers are guaranteed to be prime!

---

### 9. Fundamental Theorem of Arithmetic (Unique Prime Factorization)

> [!IMPORTANT] Fundamental Theorem of Arithmetic
> Every integer $n > 1$ can be expressed as a product of prime powers in an **absolutely unique way**, up to the permutation of factors:
> $$\boxed{n = p_1^{a_1} \cdot p_2^{a_2} \cdots p_k^{a_k} = \prod_{i=1}^k p_i^{a_i}}$$
> where each $p_i$ is a prime number and each $a_i \in \mathbb{N}^+$.

* *Examples:*
  * $12 = 2 \times 2 \times 3 = 2^2 \cdot 3^1$
  * $126 = 2 \times 3 \times 3 \times 7 = 2^1 \cdot 3^2 \cdot 7^1$

---

## W1_L2: Rational Numbers & Their Properties

### 1. Why Rational Numbers?
When division $m \div n$ does not yield a whole integer (such as sharing $19$ rotis among $5$ people), integer arithmetic falls short. We represent the exact proportional quantity as a **fraction**:
$$19 \div 5 = 3 \text{ whole units and } \frac{4}{5} = \frac{19}{5}$$

---

### 2. Definition of Rational Numbers ($\mathbb{Q}$)
The symbol $\mathbb{Q}$ stands for **Quotient**:
$$\boxed{\mathbb{Q} = \left\{ \frac{p}{q} \;\middle|\; p, q \in \mathbb{Z}, \; q \neq 0 \right\}}$$
* $p$ is the **numerator** (an integer).
* $q$ is the **denominator** (cannot be $0$ because division by zero is mathematically undefined).

---

### 3. Non-Uniqueness of Representation & Equivalent Fractions
Unlike the integer $7$, which has a single canonical representation, any rational number possesses infinitely many equivalent expressions:
$$\frac{3}{5} = \frac{6}{10} = \frac{30}{50} = \frac{3 \cdot k}{5 \cdot k} \quad (k \in \mathbb{Z}, \; k \neq 0)$$

#### Why Non-Uniqueness is Useful in Arithmetic
* **Comparison & Addition:** You cannot directly add $\frac{3}{5}$ and $\frac{3}{4}$ because the partitions are of different sizes.
* By finding a **common denominator** using the Least Common Multiple $\text{LCM}(5, 4) = 20$:
  $$\frac{3}{5} = \frac{12}{20}, \quad \frac{3}{4} = \frac{15}{20}$$
  * **Addition:** $\frac{3}{5} + \frac{3}{4} = \frac{12}{20} + \frac{15}{20} = \frac{27}{20}$
  * **Comparison:** Since $12 < 15$, it follows immediately that $\frac{12}{20} < \frac{15}{20} \implies \frac{3}{5} < \frac{3}{4}$.

---

### 4. Canonical / Reduced Form
To write a rational number unambiguously, common factors between numerator and denominator are cancelled:

> [!NOTE] Reduced Form (Coprime Representation)
> A rational number $\frac{p}{q}$ is in **reduced form** if:
> $$\boxed{\gcd(p, q) = 1 \quad \text{and} \quad q > 0}$$
> where $\gcd(p, q)$ is the Greatest Common Divisor. $p$ and $q$ are said to be **coprime** (or relatively prime).

---

### 5. Discrete vs. Dense Sets

| Property | Discrete Sets ($\mathbb{N}, \mathbb{Z}$) | Dense Sets ($\mathbb{Q}, \mathbb{R}$) |
| :--- | :--- | :--- |
| **Concept of "Next" Element** | **Exists.** For any $m \in \mathbb{Z}$, the next is $m+1$, previous is $m-1$. | **Does NOT exist.** There is no "next" rational number after $\frac{1}{2}$. |
| **Gaps Between Elements** | Isolated elements separated by an empty gap of length $1$. | Continuous packing; no isolated gaps. |
| **Between Any Two Elements** | May contain zero elements (e.g., between $3$ and $4$, no integer exists). | **Always infinitely many elements** between any two distinct numbers. |

> [!NOTE] Proof of Density of Rational Numbers
> Let $x, y \in \mathbb{Q}$ be any two distinct rational numbers with $x < y$.
> Consider their arithmetic mean:
> $$m = \frac{x + y}{2}$$
> 1. Because $\mathbb{Q}$ is closed under addition and division by $2 \neq 0$, $m \in \mathbb{Q}$.
> 2. $x < \frac{x + y}{2} < y$ holds strictly.
> 
> Because an average can be computed between any two distinct points, this subdivision can be repeated infinitely. Therefore, **between any two distinct rational numbers, there are infinitely many rational numbers**.

---

## W1_L3: Real & Complex Numbers

### 1. Does $\mathbb{Q}$ Cover the Entire Number Line?
Because rational numbers are dense, one might intuitively suspect they fill every single location on the geometric number line.
**This intuition is incorrect!** The rational numbers leave infinitely many microscopic "punctures" or "holes" on the continuous line that no fraction $\frac{p}{q}$ can ever fill.

---

### 2. The Geometric Reality of $\sqrt{2}$
Consider a right-angled triangle with both perpendicular legs of unit length $1$:
* By Pythagoras' Theorem:
  $$\text{Hypotenuse}^2 = 1^2 + 1^2 = 2 \implies \text{Hypotenuse} = \sqrt{2}$$
* This length can be physically constructed using an ordinary straightedge and compass. Swinging this length down onto the number line marks a precise, unambiguous physical point.
* Yet, as proven by the ancient Greeks, **$\sqrt{2}$ cannot be expressed as $\frac{p}{q}$**!

---

### 3. Irrational Numbers & The Real Numbers ($\mathbb{R}$)
* **Irrational Number:** Any real number that **cannot** be written in the form $\frac{p}{q}$ with $p, q \in \mathbb{Z}, q \neq 0$.
* **Decimal Expansion Characterization:**
  * **Rational numbers:** Decimal expansion either terminates (e.g., $\frac{1}{4} = 0.25$) or repeats periodically (e.g., $\frac{1}{3} = 0.333\dots$, $\frac{1}{7} = 0.142857142857\dots$).
  * **Irrational numbers:** Decimal expansion is **non-terminating and non-repeating**.
* **Famous Irrational Numbers:**
  * $\sqrt{n}$ for any non-perfect square $n$ ($\sqrt{2}, \sqrt{3}, \sqrt{5}, \sqrt{6}, \dots$).
  * $\pi \approx 3.14159265\dots$ (Ratio of circle circumference to diameter: $C/d$).
  * $e \approx 2.71828182\dots$ (Euler's number, base of natural logarithms).
* **The Real Numbers ($\mathbb{R}$):** The union of all rational numbers and all irrational numbers:
  $$\mathbb{R} = \mathbb{Q} \cup \text{Irrationals}$$
  The real numbers form a complete, continuous geometric continuum.

---

### 4. Why Complex Numbers ($\mathbb{C}$)?
What happens when solving the equation $x^2 + 1 = 0 \implies x^2 = -1$?
* Any non-zero real number multiplied by itself is strictly positive: $(+) \times (+) = (+)$ and $(-) \times (-) = (+)$.
* There is **no real number** whose square is negative.
* To provide solutions to all polynomial equations, mathematicians defined the imaginary unit:
  $$\boxed{i = \sqrt{-1} \quad (i^2 = -1)}$$
* A **Complex Number** has the standard form:
  $$\boxed{z = a + bi \quad (a, b \in \mathbb{R})}$$
  where $a = \text{Re}(z)$ is the real part, and $b = \text{Im}(z)$ is the imaginary part.

---

### 5. The Hierarchy of Number Systems
$$\mathbb{N} \subset \mathbb{Z} \subset \mathbb{Q} \subset \mathbb{R} \subset \mathbb{C}$$

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 230" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- C: Complex Numbers (Outer) -->
  <rect x="15" y="15" width="690" height="200" rx="14" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="2"/>
  <text x="32" y="38" fill="#a78bfa" font-size="13" font-weight="700">Complex Numbers (ℂ) = {a + bi | a, b ∈ ℝ}</text>
  <text x="685" y="38" fill="#a78bfa" font-size="11" text-anchor="end">Examples: 2 + 3i, −i, 4e^(iπ)</text>

  <!-- R: Real Numbers -->
  <rect x="42" y="48" width="636" height="155" rx="12" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="2"/>
  <text x="58" y="70" fill="#38bdf8" font-size="12.5" font-weight="700">Real Numbers (ℝ) = ℚ ∪ Irrationals</text>
  <text x="660" y="70" fill="#38bdf8" font-size="11" text-anchor="end">Irrationals: √2, π, e, φ (Uncountable)</text>

  <!-- Q: Rational Numbers -->
  <rect x="70" y="80" width="580" height="112" rx="10" fill="#34d399" fill-opacity="0.07" stroke="#34d399" stroke-width="2"/>
  <text x="86" y="100" fill="#34d399" font-size="12" font-weight="700">Rational Numbers (ℚ) = {p/q | p, q ∈ ℤ, q ≠ 0}</text>
  <text x="635" y="100" fill="#34d399" font-size="11" text-anchor="end">Fractions: 1/2, −4/7, 0.25 (Dense, Countable)</text>

  <!-- Z: Integers -->
  <rect x="100" y="110" width="520" height="72" rx="8" fill="#fbbf24" fill-opacity="0.08" stroke="#fbbf24" stroke-width="2"/>
  <text x="116" y="130" fill="#fbbf24" font-size="11.5" font-weight="700">Integers (ℤ) = {..., −2, −1, 0, 1, 2, ...}</text>
  <text x="605" y="130" fill="#fbbf24" font-size="11" text-anchor="end">Negatives: −1, −2, −100 (Discrete, Countable)</text>

  <!-- N: Natural Numbers (Innermost) -->
  <rect x="130" y="138" width="460" height="36" rx="6" fill="#f87171" fill-opacity="0.10" stroke="#f87171" stroke-width="2"/>
  <text x="146" y="161" fill="#f87171" font-size="11.5" font-weight="700">Natural Numbers (ℕ) = {0, 1, 2, 3, 4, ...}</text>
  <text x="575" y="161" fill="#f87171" font-size="11" text-anchor="end">Counting Numbers (Base set)</text>
</svg>
</div>

* Every natural number is an integer ($n = +n$).
* Every integer is a rational number ($z = \frac{z}{1}$).
* Every rational number is a real number.
* Every real number is a complex number with zero imaginary component ($r = r + 0i$).

---

## W1_L4: Set Theory: Introduction & Basic Operations

### 1. What is a Set?
* Informally, a **set** is a well-defined collection of distinct objects called **elements** or **members**.
* Elements do **not** need to share the same data type. A set can simultaneously contain a student, a number, and a musical scale.
* **Two Core Rules of Sets:**
  1. **Order does not matter:** $\{ \text{Alice}, \text{Bob}, \text{Charlie} \} = \{ \text{Charlie}, \text{Alice}, \text{Bob} \}$.
  2. **No duplicate elements:** Listing an element repeatedly does not alter the set:
     $$\{1, 2, 2, 3, 3, 3\} = \{1, 2, 3\}$$

---

### 2. Cardinality of a Set ($|S|$)
* The **cardinality** $|S|$ denotes the total number of distinct elements contained in set $S$.
* For a finite set $S = \{a, b, c\}$, $|S| = 3$.
* For the divisors of $24$: $|\{1, 2, 3, 4, 6, 8, 12, 24\}| = 8$.

> [!TIP] Finite vs. Infinite Sets: Platonic Solids
> * **Regular 2D Polygons:** Equilateral triangle, square, pentagon, hexagon, $\dots$ (Infinite set; an $n$-gon exists for every $n \ge 3$).
> * **Platonic Solids (3D):** Convex regular polyhedra whose faces are identical regular polygons. While one might expect infinitely many, **there are exactly 5 Platonic solids in three dimensions**:
>   1. Tetrahedron (4 triangular faces)
>   2. Cube / Hexahedron (6 square faces)
>   3. Octahedron (8 triangular faces)
>   4. Dodecahedron (12 pentagonal faces)
>   5. Icosahedron (20 triangular faces)
>   *Therefore, the set of 3D regular convex polyhedra is strictly finite ($|S| = 5$).*

---

### 3. The Empty Set ($\emptyset$)
* The unique set containing zero elements: $\emptyset = \{\}$.
* Its cardinality is zero: $|\emptyset| = 0$.

> [!WARNING] Common Traps with Empty Set
> $\emptyset \neq \{\emptyset\}$.
> * The empty set $\emptyset$ contains 0 elements: $|\emptyset| = 0$.
> * The set $\{\emptyset\}$ contains 1 element (the empty set itself!): $|\{\emptyset\}| = 1$.
> * Analogy: An empty paper bag vs. a paper bag holding another empty paper bag.

---

### 4. Subsets ($\subseteq$) and Proper Subsets ($\subset$)
* $A$ is a **subset** of $B$ ($A \subseteq B$) if every element belonging to $A$ also belongs to $B$:
  $$\forall x \, (x \in A \implies x \in B)$$
* $A$ is a **proper subset** of $B$ ($A \subset B$) if $A \subseteq B$ and $A \neq B$.
* **Universal Truths for Any Set $S$:**
  1. $\emptyset \subseteq S$ (The empty set is a subset of every set).
  2. $S \subseteq S$ (Every set is a subset of itself).

---

### 5. The Power Set ($\mathcal{P}(S)$) & The $2^n$ Subsets Formula
The **power set** $\mathcal{P}(S)$ is the set of all possible subsets of $S$.
If $|S| = n$, then the number of subsets is:
$$\boxed{|\mathcal{P}(S)| = 2^n}$$

*Example for $S = \{a, b, c\}$ ($n = 3 \implies 2^3 = 8$ subsets):*
$$\mathcal{P}(S) = \big\{ \emptyset, \{a\}, \{b\}, \{c\}, \{a, b\}, \{a, c\}, \{b, c\}, \{a, b, c\} \big\}$$

#### Why Exactly $2^n$? Two Derivations

> [!NOTE] Proof 1: Combinatorial Binary Decisions
> To construct any subset from an $n$-element set $\{x_1, x_2, \dots, x_n\}$, you make an independent binary decision for each element:
> * For element $x_1$: Include or Exclude? (2 possibilities)
> * For element $x_2$: Include or Exclude? (2 possibilities)
> * $\dots$
> * For element $x_n$: Include or Exclude? (2 possibilities)
> Total possible distinct subsets:
> $$\underbrace{2 \times 2 \times \cdots \times 2}_{n \text{ decisions}} = 2^n$$

> [!NOTE] Proof 2: Binary Bit-Vectors (Characteristic Vectors)
> Map each subset to a unique $n$-bit binary string $(b_1 b_2 \dots b_n) \in \{0, 1\}^n$:
> * $b_i = 1 \implies$ include element $x_i$
> * $b_i = 0 \implies$ exclude element $x_i$
> 
> For $S = \{a, b, c, d\}$:
> * `0000` $\iff \emptyset$
> * `1111` $\iff S$
> * `0101` $\iff \{b, d\}$
> Since an $n$-bit register can represent exactly $2^n$ distinct binary numbers (from $0$ to $2^n - 1$), there are exactly $2^n$ subsets.

---

## W1_L5: Subsets, Set Comprehension & Real Intervals

### 1. Set Comprehension (Set-Builder Notation)
For infinite or large sets, elements cannot be listed manually. We specify them by selecting elements from an established base domain that satisfy a logical condition.

> [!TIP] Architecture of Set Comprehension
> $$\boxed{\{ \underbrace{f(x)}_{\text{Transformation}} \;\mid\; \underbrace{x \in \text{Domain}}_{\text{Generator}}, \; \underbrace{P(x)}_{\text{Filter / Predicate}} \}}$$
> 1. **Generator:** Specifies the source domain from which candidates are drawn ($x \in \mathbb{Z}$).
> 2. **Filter / Condition:** A boolean predicate $P(x)$; only elements satisfying this condition pass through.
> 3. **Transformation:** An optional function applied to surviving candidates ($x^2$).

*Examples:*
* **Even Integers:** $\{ x \in \mathbb{Z} \mid x \bmod 2 = 0 \}$
* **Odd Integers:** $\{ x \in \mathbb{Z} \mid x \bmod 2 = 1 \}$
* **Perfect Squares:** $\{ n^2 \mid n \in \mathbb{N} \}$
* **Rationals in Reduced Form:**
  $$\left\{ \frac{p}{q} \;\middle|\; p, q \in \mathbb{Z}, \; q > 0, \; \gcd(p, q) = 1 \right\}$$

---

### 2. Intervals on the Real Line
Because the real line $\mathbb{R}$ is continuous, subsets of $\mathbb{R}$ between bounds $a$ and $b$ ($a < b$) are designated as **intervals**:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 250" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.8"/>
    </marker>
  </defs>

  <!-- Left Column: Bounded Intervals -->
  <rect x="10" y="10" width="345" height="230" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="182" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Bounded Intervals (Finite Length)</text>

  <!-- Closed [a, b] -->
  <text x="25" y="62" fill="currentColor" font-size="12" font-weight="600">[a, b] : Closed (a ≤ x ≤ b)</text>
  <line x1="160" y1="58" x2="330" y2="58" stroke="currentColor" stroke-opacity="0.25" stroke-width="1.4"/>
  <line x1="200" y1="58" x2="290" y2="58" stroke="#34d399" stroke-width="3"/>
  <circle cx="200" cy="58" r="4.5" fill="#34d399"/>
  <circle cx="290" cy="58" r="4.5" fill="#34d399"/>
  <text x="200" y="74" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">a</text>
  <text x="290" y="74" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">b</text>

  <!-- Open (a, b) -->
  <text x="25" y="112" fill="currentColor" font-size="12" font-weight="600">(a, b) : Open (a &lt; x &lt; b)</text>
  <line x1="160" y1="108" x2="330" y2="108" stroke="currentColor" stroke-opacity="0.25" stroke-width="1.4"/>
  <line x1="200" y1="108" x2="290" y2="108" stroke="#38bdf8" stroke-width="3"/>
  <circle cx="200" cy="108" r="4" fill="var(--background-primary, #1e1e2e)" stroke="#38bdf8" stroke-width="2"/>
  <circle cx="290" cy="108" r="4" fill="var(--background-primary, #1e1e2e)" stroke="#38bdf8" stroke-width="2"/>
  <text x="200" y="124" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">a</text>
  <text x="290" y="124" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">b</text>

  <!-- Half-Open [a, b) -->
  <text x="25" y="162" fill="currentColor" font-size="12" font-weight="600">[a, b) : Right-Open (a ≤ x &lt; b)</text>
  <line x1="160" y1="158" x2="330" y2="158" stroke="currentColor" stroke-opacity="0.25" stroke-width="1.4"/>
  <line x1="200" y1="158" x2="290" y2="158" stroke="#fbbf24" stroke-width="3"/>
  <circle cx="200" cy="158" r="4.5" fill="#fbbf24"/>
  <circle cx="290" cy="158" r="4.5" fill="var(--background-primary, #1e1e2e)" stroke="#fbbf24" stroke-width="2"/>
  <text x="200" y="174" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">a</text>
  <text x="290" y="174" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">b</text>

  <!-- Half-Open (a, b] -->
  <text x="25" y="212" fill="currentColor" font-size="12" font-weight="600">(a, b] : Left-Open (a &lt; x ≤ b)</text>
  <line x1="160" y1="208" x2="330" y2="208" stroke="currentColor" stroke-opacity="0.25" stroke-width="1.4"/>
  <line x1="200" y1="208" x2="290" y2="208" stroke="#a78bfa" stroke-width="3"/>
  <circle cx="200" cy="208" r="4" fill="var(--background-primary, #1e1e2e)" stroke="#a78bfa" stroke-width="2"/>
  <circle cx="290" cy="208" r="4.5" fill="#a78bfa"/>
  <text x="200" y="224" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">a</text>
  <text x="290" y="224" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">b</text>

  <!-- Right Column: Unbounded Intervals -->
  <rect x="365" y="10" width="345" height="230" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="537" y="32" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">Unbounded Intervals (Infinite Rays)</text>

  <!-- Ray [a, ∞) -->
  <text x="380" y="62" fill="currentColor" font-size="12" font-weight="600">[a, ∞) : Right-Ray (x ≥ a)</text>
  <line x1="510" y1="58" x2="690" y2="58" stroke="#34d399" stroke-width="3" marker-end="url(#w1-arr)"/>
  <circle cx="510" cy="58" r="4.5" fill="#34d399"/>
  <text x="510" y="74" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">a</text>

  <!-- Ray (a, ∞) -->
  <text x="380" y="112" fill="currentColor" font-size="12" font-weight="600">(a, ∞) : Open Right-Ray (x &gt; a)</text>
  <line x1="510" y1="108" x2="690" y2="108" stroke="#38bdf8" stroke-width="3" marker-end="url(#w1-arr)"/>
  <circle cx="510" cy="108" r="4" fill="var(--background-primary, #1e1e2e)" stroke="#38bdf8" stroke-width="2"/>
  <text x="510" y="124" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">a</text>

  <!-- Ray (-∞, b] -->
  <text x="380" y="162" fill="currentColor" font-size="12" font-weight="600">(−∞, b] : Left-Ray (x ≤ b)</text>
  <line x1="650" y1="158" x2="480" y2="158" stroke="#fbbf24" stroke-width="3" marker-end="url(#w1-arr)"/>
  <circle cx="650" cy="158" r="4.5" fill="#fbbf24"/>
  <text x="650" y="174" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">b</text>

  <!-- Real Line (-∞, ∞) -->
  <text x="380" y="212" fill="currentColor" font-size="12" font-weight="600">(−∞, ∞) = ℝ : Entire Real Line</text>
  <line x1="520" y1="208" x2="690" y2="208" stroke="#f87171" stroke-width="3" marker-end="url(#w1-arr)"/>
  <line x1="560" y1="208" x2="475" y2="208" stroke="#f87171" stroke-width="3" marker-end="url(#w1-arr)"/>
</svg>
</div>

#### Real Intervals Summary Table

| Interval Type | Notation | Set-Builder Definition | Endpoint Status | Visual Representation |
| :--- | :---: | :---: | :--- | :---: |
| **Closed** | $[a, b]$ | $\{ x \in \mathbb{R} \mid a \le x \le b \}$ | Both $a$ and $b$ included | ●━━━━━━━━● |
| **Open** | $(a, b)$ | $\{ x \in \mathbb{R} \mid a < x < b \}$ | Both $a$ and $b$ excluded | ○━━━━━━━━○ |
| **Half-Open (Left-Open)** | $(a, b]$ | $\{ x \in \mathbb{R} \mid a < x \le b \}$ | $a$ excluded, $b$ included | ○━━━━━━━━● |
| **Half-Open (Right-Open)** | $[a, b)$ | $\{ x \in \mathbb{R} \mid a \le x < b \}$ | $a$ included, $b$ excluded | ●━━━━━━━━○ |
| **Right-Ray (Closed)** | $[a, \infty)$ | $\{ x \in \mathbb{R} \mid x \ge a \}$ | $a$ included, extends to $+\infty$ | ●━━━━━━━━► |
| **Right-Ray (Open)** | $(a, \infty)$ | $\{ x \in \mathbb{R} \mid x > a \}$ | $a$ excluded, extends to $+\infty$ | ○━━━━━━━━► |
| **Left-Ray (Closed)** | $(-\infty, b]$ | $\{ x \in \mathbb{R} \mid x \le b \}$ | $b$ included, extends to $-\infty$ | ◄━━━━━━━━● |
| **Left-Ray (Open)** | $(-\infty, b)$ | $\{ x \in \mathbb{R} \mid x < b \}$ | $b$ excluded, extends to $-\infty$ | ◄━━━━━━━━○ |
| **Entire Real Line** | $(-\infty, \infty)$ | $\mathbb{R} = \{ x \in \mathbb{R} \mid -\infty < x < \infty \}$ | Unbounded continuous real line | ◄━━━━━━━━► |

---

### 3. Fundamental Set Operations

#### A. Union ($A \cup B$)
Combines all elements from both sets; duplicates are retained only once:
$$\boxed{A \cup B = \{ x \mid x \in A \text{ or } x \in B \}}$$
*Commutative:* $A \cup B = B \cup A$.

#### B. Intersection ($A \cap B$)
Keeps only elements that appear simultaneously in **both** sets:
$$\boxed{A \cap B = \{ x \mid x \in A \text{ and } x \in B \}}$$
*Commutative:* $A \cap B = B \cap A$.
*Disjoint Sets:* If $A \cap B = \emptyset$, the sets share zero common elements.

#### C. Set Difference ($A \setminus B$ or $A - B$)
Elements that belong to $A$ but **not** to $B$:
$$\boxed{A \setminus B = \{ x \mid x \in A \text{ and } x \notin B \}}$$
* **Non-Commutative:** $A \setminus B \neq B \setminus A$.
* *Example:* If $A = \{a, b, c, d\}$ and $B = \{a, d, e, f\}$:
  * $A \setminus B = \{b, c\}$
  * $B \setminus A = \{e, f\}$

#### D. Complement ($A^c$ or $A'$)
All elements lying outside set $A$.

> [!WARNING] The Universal Set ($U$) Requirement
> Complement is undefined without establishing the **Universal Set ($U$)**!
> $$A^c = U \setminus A = \{ x \in U \mid x \notin A \}$$
> *Example:* Let $P$ be the set of primes:
> * In universe $U = \mathbb{N}$, $P^c = \{0, 1, 4, 6, 8, 9, \dots\}$ (composite numbers plus 0 and 1).
> * In universe $U = \mathbb{R}$, $P^c$ would incorrectly include $\sqrt{2}, \pi, -7.5$.
> **Rule:** Always fix universe $U$ before taking a complement.

#### Fundamental Set Operations Reference Table

| Operation | Symbol | Definition (Set-Builder) | Venn Diagram Region | Commutative? | Identity Element |
| :--- | :---: | :--- | :---: | :---: | :---: |
| **Union** | $A \cup B$ | $\{ x \mid x \in A \lor x \in B \}$ | Regions 1, 2, 3 | **Yes** ($A \cup B = B \cup A$) | $\emptyset$ ($A \cup \emptyset = A$) |
| **Intersection** | $A \cap B$ | $\{ x \mid x \in A \land x \in B \}$ | Region 2 | **Yes** ($A \cap B = B \cap A$) | $U$ ($A \cap U = A$) |
| **Set Difference** | $A \setminus B$ | $\{ x \mid x \in A \land x \notin B \}$ | Region 1 | **No** ($A \setminus B \neq B \setminus A$) | $\emptyset$ ($A \setminus \emptyset = A$) |
| **Complement** | $A^c$ | $\{ x \in U \mid x \notin A \}$ | Outside $A$ (Regions 3 & 4) | N/A (Unary) | $(A^c)^c = A$ |

---

## W1_L5A: Sets Worked Examples & Practice

### 1. Element ($\in$) vs. Subset ($\subseteq$) Distinction
* $\in$ relates an **individual element** to a container set: $5 \in \mathbb{Z}$, but $\{5\} \notin \mathbb{Z}$.
* $\subseteq$ relates a **set** to another set: $\{5\} \subseteq \mathbb{Z}$, but $5 \not\subseteq \mathbb{Z}$.

> [!NOTE] Nested Sets Example
> Let $S = \{1, \{2, 3\}\}$.
> * $1 \in S$ and $\{1\} \subseteq S$ (True)
> * $\{2, 3\} \in S$ (True, because the set $\{2, 3\}$ is explicitly listed as a member!)
> * $\{2, 3\} \not\subseteq S$ (True, because $2 \notin S$ and $3 \notin S$)
> * $\{\{2, 3\}\} \subseteq S$ (True, because the subset containing $\{2, 3\}$ is formed from elements of $S$)

---

### 2. Generator-Filter-Transformation in Practice
To formulate *the cubes of the first 500 natural numbers*:
* **Approach 1 (Direct Set Comprehension):**
  $$S = \{ n^3 \mid n \in \mathbb{N}, \; n < 500 \}$$
* **Approach 2 (Two-Step Modular Definition):**
  1. Define index set: $I = \{ n \in \mathbb{N} \mid n < 500 \} = \{0, 1, 2, \dots, 499\}$
  2. Transform: $S = \{ x^3 \mid x \in I \}$

---

### 3. Equivalent Ways to Define the Same Set
Notice how filter conditions can be rewritten as functional transformations:
* **Filtering:** $\{ z \in \mathbb{N} \mid \sqrt{z} \in \mathbb{N} \}$ (Scan every natural number and verify if its square root is an integer).
* **Transforming:** $\{ n^2 \mid n \in \mathbb{N} \}$ (Generate every natural number and compute its square).
Both define the exact same set: $\{0, 1, 4, 9, 16, 25, 36, \dots\}$.

---

## W1_L5B: Counting Problems & Venn Diagrams

### 1. The 4 Disjoint Regions of a 2-Set Venn Diagram
Given two sets $A$ and $B$ inside a universal set $U$:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 680 300" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Universal Set U Container -->
  <rect x="15" y="15" width="650" height="270" rx="12" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.18" stroke-width="1.8"/>
  <text x="35" y="42" fill="currentColor" font-size="14" font-weight="700">Universal Set (U)</text>

  <!-- Set A Circle -->
  <circle cx="260" cy="150" r="105" fill="#38bdf8" fill-opacity="0.12" stroke="#38bdf8" stroke-width="2.4"/>
  <!-- Set B Circle -->
  <circle cx="420" cy="150" r="105" fill="#34d399" fill-opacity="0.12" stroke="#34d399" stroke-width="2.4"/>

  <!-- Labels for Circles -->
  <text x="210" y="80" fill="#38bdf8" font-size="15" font-weight="700">Set A</text>
  <text x="470" y="80" fill="#34d399" font-size="15" font-weight="700">Set B</text>

  <!-- Region 1: A \ B -->
  <text x="225" y="145" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Region 1</text>
  <text x="225" y="163" fill="currentColor" opacity="0.9" font-size="11.5" text-anchor="middle">A only (A ∖ B)</text>
  <text x="225" y="180" fill="#38bdf8" font-size="11" text-anchor="middle">|A| − |A ∩ B|</text>

  <!-- Region 2: A ∩ B -->
  <text x="340" y="145" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">Region 2</text>
  <text x="340" y="163" fill="currentColor" opacity="0.9" font-size="11.5" text-anchor="middle">Both (A ∩ B)</text>
  <text x="340" y="180" fill="#fbbf24" font-size="11" text-anchor="middle">|A ∩ B|</text>

  <!-- Region 3: B \ A -->
  <text x="455" y="145" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">Region 3</text>
  <text x="455" y="163" fill="currentColor" opacity="0.9" font-size="11.5" text-anchor="middle">B only (B ∖ A)</text>
  <text x="455" y="180" fill="#34d399" font-size="11" text-anchor="middle">|B| − |A ∩ B|</text>

  <!-- Region 4: Neither -->
  <rect x="500" y="225" width="150" height="48" rx="8" fill="currentColor" fill-opacity="0.04" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="575" y="244" fill="#a78bfa" font-size="12" font-weight="700" text-anchor="middle">Region 4: Neither</text>
  <text x="575" y="260" fill="currentColor" opacity="0.85" font-size="11" text-anchor="middle">|U| − |A ∪ B|</text>
</svg>
</div>

Every element in $U$ resides in exactly one of these 4 mutually exclusive regions:

| Region | Region Name | Set Notation | Algebraic Formula / Cardinality | Description |
| :---: | :--- | :---: | :---: | :--- |
| **1** | $A$ only | $A \setminus B$ | $\lvert A \rvert - \lvert A \cap B \rvert$ | Elements belonging strictly to set $A$ |
| **2** | Both | $A \cap B$ | $\lvert A \cap B \rvert$ | Elements shared by both $A$ and $B$ (Intersection) |
| **3** | $B$ only | $B \setminus A$ | $\lvert B \rvert - \lvert A \cap B \rvert$ | Elements belonging strictly to set $B$ |
| **4** | Neither | $(A \cup B)^c$ | $\lvert U \rvert - \lvert A \cup B \rvert$ | Elements in universe $U$ outside both sets |

---

### 2. The Principle of Inclusion-Exclusion (PIE)
When you add $|A| + |B|$, the intersection elements $A \cap B$ are counted twice. Therefore, subtract them once:

$$\boxed{|A \cup B| = |A| + |B| - |A \cap B|}$$

$$\boxed{|U| = |A \cup B| + |(A \cup B)^c| = |A| + |B| - |A \cap B| + |\text{Neither}|}$$

---

### 3. Step-by-Step Worked Problems

> [!EXAMPLE] Problem 1: Finding Total Class Strength
> **Question:** In a class, $30$ students take Physics, $25$ take Biology, $10$ take both, and $5$ take neither. How many students are in the class?
> 
> * **Given:** $|P| = 30$, $|B| = 25$, $|P \cap B| = 10$, $|\text{Neither}| = 5$.
> * **Step 1 (Physics only):** $|P \setminus B| = 30 - 10 = 20$.
> * **Step 2 (Biology only):** $|B \setminus P| = 25 - 10 = 15$.
> * **Step 3 (Both):** $|P \cap B| = 10$.
> * **Step 4 (Neither):** $5$.
> * **Total Class Size ($|U|$):**
>   $$|U| = 20 + 10 + 15 + 5 = \mathbf{50 \text{ students}}$$
>   *(Alternatively: $|P \cup B| = 30 + 25 - 10 = 45 \implies |U| = 45 + 5 = 50$).*

> [!EXAMPLE] Problem 2: Finding Single-Subject Students
> **Question:** A class has $55$ students. $32$ take Physics, $11$ take both Physics and Biology, and $7$ take neither. How many students take Biology but NOT Physics?
> 
> * **Given:** $|U| = 55$, $|P| = 32$, $|P \cap B| = 11$, $|\text{Neither}| = 7$.
> * Let $x = |B \setminus P|$ (Biology only).
> * **Physics only:** $|P \setminus B| = 32 - 11 = 21$.
> * Sum of the 4 mutually exclusive regions:
>   $$21 + 11 + x + 7 = 55 \implies 39 + x = 55 \implies x = 55 - 39 = \mathbf{16}$$
> * **Answer:** $16$ students take Biology but not Physics.

> [!EXAMPLE] Problem 3: Finding the Overlap (Both)
> **Question:** In a class of $60$ students, $35$ take Physics, $30$ take Biology, and $10$ take neither. How many students take both subjects?
> 
> * **Given:** $|U| = 60$, $|P| = 35$, $|B| = 30$, $|\text{Neither}| = 10$.
> * Students taking at least one subject:
>   $$|P \cup B| = |U| - |\text{Neither}| = 60 - 10 = 50$$
> * By Inclusion-Exclusion:
>   $$|P \cup B| = |P| + |B| - |P \cap B|$$
>   $$50 = 35 + 30 - |P \cap B| \implies 50 = 65 - |P \cap B| \implies |P \cap B| = 65 - 50 = \mathbf{15}$$
> * **Answer:** $15$ students take both subjects.

---

## W1_L6: Relations, Cartesian Products & Equivalence

### 1. The Cartesian Product ($A \times B$)
The Cartesian product of sets $A$ and $B$ is the set of all **ordered pairs** where the first element is from $A$ and the second is from $B$:
$$\boxed{A \times B = \{ (a, b) \mid a \in A, \; b \in B \}}$$

* **Order matters:** If $a \neq b$, $(a, b) \neq (b, a)$. Hence $A \times B \neq B \times A$.
* **Cardinality rule:** $|A \times B| = |A| \cdot |B|$.
* *Example:* If $A = \{0, 1\}$ and $B = \{2, 3\}$:
  $$A \times B = \{ (0, 2), (0, 3), (1, 2), (1, 3) \}, \quad |A \times B| = 2 \times 2 = 4$$
* **Geometric Visualization:**
  * $\mathbb{N} \times \mathbb{N}$ is a discrete 2D grid in the first quadrant.
  * $\mathbb{R} \times \mathbb{R} = \mathbb{R}^2$ is the continuous 2D Cartesian plane (the bedrock of [[Week 2 - Mathematics]]).

---

### 2. Binary Relations

> [!NOTE] Binary Relation Definition
> A **binary relation** $R$ from set $A$ to set $B$ is any **subset of the Cartesian product**:
> $$\boxed{R \subseteq A \times B}$$
> If $A = B$, we say $R$ is a relation **on $A$** ($R \subseteq A \times A$).

* **Notation:** If $(a, b) \in R$, we write $a \, R \, b$ ("$a$ is related to $b$").
* *Examples on $\mathbb{N}$:*
  * Successor relation: $R = \{ (a, b) \mid b = a + 1 \} = \{(0,1), (1,2), (2,3), \dots\}$
  * Divisibility relation: $R = \{ (d, n) \mid d \mid n \}$

---

### 3. Properties of Relations on a Set $A$

| Property | Formal Mathematical Condition | Intuitive Meaning | Canonical Examples & Counterexamples |
| :--- | :--- | :--- | :--- |
| **Reflexive** | $\forall a \in A, \; (a, a) \in R$ | Every element is related to **itself**. | $\le$ is reflexive ($a \le a$). Strictly $<$ is NOT ($a \not< a$). |
| **Symmetric** | $\forall a, b \in A, \; (a, b) \in R \implies (b, a) \in R$ | Two-way street: relation is mutual. | "Is sibling of" is symmetric. "Is mother of" is NOT. |
| **Transitive** | $\forall a, b, c \in A, \; ((a, b) \in R \land (b, c) \in R) \implies (a, c) \in R$ | Shortcut rule: direct path exists. | $<, \le, =$ are transitive. "Friend of" is usually NOT. |
| **Anti-symmetric** | $\forall a, b \in A, \; ((a, b) \in R \land (b, a) \in R) \implies a = b$ | Two *distinct* elements cannot mutually relate. | $\le$ is anti-symmetric ($a \le b \land b \le a \implies a = b$). |

---

### 4. Equivalence Relations & Partitioning

> [!IMPORTANT] Definition: Equivalence Relation
> A relation $R$ on a set $A$ is an **Equivalence Relation** if and only if it satisfies three conditions simultaneously:
> 1. **Reflexive:** $a \, R \, a$ for all $a \in A$.
> 2. **Symmetric:** $a \, R \, b \implies b \, R \, a$.
> 3. **Transitive:** $a \, R \, b \text{ and } b \, R \, c \implies a \, R \, c$.

Equivalence relations act as a generalized notion of "sameness" or "equality" under a specified criterion.

#### Benchmark Example: Congruence Modulo $5$ on $\mathbb{Z}$
Two integers $a$ and $b$ are congruent modulo $5$ (written $a \equiv b \pmod 5$) if they leave the same remainder upon division by $5$:
$$a \equiv b \pmod 5 \iff 5 \mid (a - b) \iff (a \bmod 5) = (b \bmod 5)$$
* *Reflexive:* $a - a = 0 = 0 \times 5 \implies a \equiv a$.
* *Symmetric:* If $5 \mid (a - b)$, then $5 \mid (b - a)$.
* *Transitive:* If $5 \mid (a - b)$ and $5 \mid (b - c)$, then $5 \mid ((a - b) + (b - c)) = 5 \mid (a - c)$.

#### Equivalence Classes & The Fundamental Partition Theorem
An **equivalence class** $[a]$ consists of all elements related to $a$:
$$[a] = \{ x \in A \mid (x, a) \in R \}$$

For modulo $5$, the integers $\mathbb{Z}$ are partitioned into **$5$ mutually disjoint equivalence classes**:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 700 185" width="700" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Outer Box representing Z -->
  <rect x="15" y="15" width="670" height="155" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.15" stroke-width="1.6"/>
  <text x="35" y="36" fill="currentColor" font-size="13" font-weight="700">Integers (ℤ) Partitioned Modulo 5</text>

  <!-- Partition 0 -->
  <rect x="25" y="48" width="124" height="110" rx="6" fill="#38bdf8" fill-opacity="0.10" stroke="#38bdf8" stroke-width="1.8"/>
  <text x="87" y="72" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">[0]</text>
  <text x="87" y="90" fill="currentColor" opacity="0.85" font-size="10.5" text-anchor="middle">Remainder 0</text>
  <text x="87" y="112" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">..., −10, −5,</text>
  <text x="87" y="128" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">0, 5, 10, ...</text>

  <!-- Partition 1 -->
  <rect x="155" y="48" width="124" height="110" rx="6" fill="#34d399" fill-opacity="0.10" stroke="#34d399" stroke-width="1.8"/>
  <text x="217" y="72" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">[1]</text>
  <text x="217" y="90" fill="currentColor" opacity="0.85" font-size="10.5" text-anchor="middle">Remainder 1</text>
  <text x="217" y="112" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">..., −9, −4,</text>
  <text x="217" y="128" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">1, 6, 11, ...</text>

  <!-- Partition 2 -->
  <rect x="285" y="48" width="124" height="110" rx="6" fill="#fbbf24" fill-opacity="0.10" stroke="#fbbf24" stroke-width="1.8"/>
  <text x="347" y="72" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">[2]</text>
  <text x="347" y="90" fill="currentColor" opacity="0.85" font-size="10.5" text-anchor="middle">Remainder 2</text>
  <text x="347" y="112" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">..., −8, −3,</text>
  <text x="347" y="128" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">2, 7, 12, ...</text>

  <!-- Partition 3 -->
  <rect x="415" y="48" width="124" height="110" rx="6" fill="#a78bfa" fill-opacity="0.10" stroke="#a78bfa" stroke-width="1.8"/>
  <text x="477" y="72" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">[3]</text>
  <text x="477" y="90" fill="currentColor" opacity="0.85" font-size="10.5" text-anchor="middle">Remainder 3</text>
  <text x="477" y="112" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">..., −7, −2,</text>
  <text x="477" y="128" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">3, 8, 13, ...</text>

  <!-- Partition 4 -->
  <rect x="545" y="48" width="124" height="110" rx="6" fill="#f87171" fill-opacity="0.10" stroke="#f87171" stroke-width="1.8"/>
  <text x="607" y="72" fill="#f87171" font-size="13" font-weight="700" text-anchor="middle">[4]</text>
  <text x="607" y="90" fill="currentColor" opacity="0.85" font-size="10.5" text-anchor="middle">Remainder 4</text>
  <text x="607" y="112" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">..., −6, −1,</text>
  <text x="607" y="128" fill="currentColor" opacity="0.75" font-size="10" text-anchor="middle">4, 9, 14, ...</text>
</svg>
</div>

> [!IMPORTANT] Fundamental Theorem of Equivalence Relations
> Every equivalence relation on set $A$ **partitions** $A$ into pairwise disjoint, non-empty equivalence classes whose union is the entire set $A$:
> 1. Disjoint: $[a] \neq [b] \implies [a] \cap [b] = \emptyset$.
> 2. Exhaustive: $\bigcup_{a \in A} [a] = A$.
> 
> *Conversely, every partition of a set defines a unique equivalence relation.*

---

## W1_L7: Functions: Domain, Codomain, Range & Mappings

### 1. What is a Function?
A function $f$ from set $X$ to set $Y$ (denoted $f: X \to Y$) is a deterministic mapping that assigns to **each** element $x \in X$ **exactly one** element $y \in Y$ ($y = f(x)$).

---

### 2. Domain, Codomain, and Range
* **Domain ($X$):** The set of all permitted inputs. The function **must be defined** for every single value in the domain.
* **Codomain ($Y$):** The declared target set containing possible outputs.
* **Range (or Image, $f(X)$):** The set of outputs the function *actually attains*:
  $$\text{Range}(f) = \{ f(x) \mid x \in X \} \subseteq Y$$

*Classic Example: $f: \mathbb{R} \to \mathbb{R}$ defined by $f(x) = x^2$*
* **Domain:** $\mathbb{R}$ (any real number can be squared).
* **Codomain:** $\mathbb{R}$ (all real numbers).
* **Range:** $[0, \infty)$ (non-negative reals; squaring never yields a negative value). Here, $\text{Range} \subset \text{Codomain}$.

---

### 3. Functions as Special Binary Relations
Every function $f: X \to Y$ is a relation $R_f \subseteq X \times Y$:
$$R_f = \{ (x, y) \in X \times Y \mid y = f(x) \}$$
A relation $R \subseteq X \times Y$ qualifies as a function if and only if it satisfies two conditions:
1. **Total Existence:** Every $x \in X$ has an output: $\forall x \in X, \; \exists y \in Y$ such that $(x, y) \in R$.
2. **Uniqueness (Vertical Line Test):** No single input maps to multiple outputs:
   $$(x, y_1) \in R \text{ and } (x, y_2) \in R \implies y_1 = y_2$$

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 680 230" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-fn-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.8"/>
    </marker>
  </defs>

  <!-- Left Panel: Valid Function -->
  <rect x="10" y="10" width="325" height="210" rx="10" fill="currentColor" fill-opacity="0.03" stroke="#34d399" stroke-width="1.8"/>
  <text x="172" y="34" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">✓ Valid Function (Deterministic)</text>
  
  <!-- Domain X -->
  <ellipse cx="75" cy="125" rx="38" ry="68" fill="#38bdf8" fill-opacity="0.1" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="75" y="48" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="middle">Domain X</text>
  <circle cx="75" cy="85" r="4" fill="#38bdf8"/><text x="62" y="89" fill="currentColor" font-size="11">x₁</text>
  <circle cx="75" cy="125" r="4" fill="#38bdf8"/><text x="62" y="129" fill="currentColor" font-size="11">x₂</text>
  <circle cx="75" cy="165" r="4" fill="#38bdf8"/><text x="62" y="169" fill="currentColor" font-size="11">x₃</text>

  <!-- Codomain Y -->
  <ellipse cx="255" cy="125" rx="38" ry="68" fill="#34d399" fill-opacity="0.1" stroke="#34d399" stroke-width="1.5"/>
  <text x="255" y="48" fill="#34d399" font-size="11.5" font-weight="700" text-anchor="middle">Codomain Y</text>
  <circle cx="255" cy="98" r="4" fill="#34d399"/><text x="268" y="102" fill="currentColor" font-size="11">y₁</text>
  <circle cx="255" cy="152" r="4" fill="#34d399"/><text x="268" y="156" fill="currentColor" font-size="11">y₂</text>

  <!-- Mapping Arrows -->
  <line x1="82" y1="85" x2="245" y2="98" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w1-fn-arr)"/>
  <line x1="82" y1="125" x2="245" y2="152" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w1-fn-arr)"/>
  <line x1="82" y1="165" x2="245" y2="152" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w1-fn-arr)"/>
  <text x="172" y="208" fill="currentColor" opacity="0.8" font-size="10.5" text-anchor="middle">Every input has exactly ONE output</text>

  <!-- Right Panel: Not a Function -->
  <rect x="345" y="10" width="325" height="210" rx="10" fill="currentColor" fill-opacity="0.03" stroke="#f87171" stroke-width="1.8"/>
  <text x="507" y="34" fill="#f87171" font-size="13" font-weight="700" text-anchor="middle">✗ NOT a Function (Violates Uniqueness)</text>
  
  <!-- Domain X -->
  <ellipse cx="410" cy="125" rx="38" ry="68" fill="#38bdf8" fill-opacity="0.1" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="410" y="48" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="middle">Domain X</text>
  <circle cx="410" cy="100" r="4.5" fill="#f87171"/><text x="396" y="104" fill="#f87171" font-size="11.5" font-weight="700">x₁</text>
  <circle cx="410" cy="150" r="4" fill="#38bdf8"/><text x="396" y="154" fill="currentColor" font-size="11">x₂</text>

  <!-- Codomain Y -->
  <ellipse cx="590" cy="125" rx="38" ry="68" fill="#34d399" fill-opacity="0.1" stroke="#34d399" stroke-width="1.5"/>
  <text x="590" y="48" fill="#34d399" font-size="11.5" font-weight="700" text-anchor="middle">Codomain Y</text>
  <circle cx="590" cy="80" r="4" fill="#34d399"/><text x="604" y="84" fill="currentColor" font-size="11">y₁</text>
  <circle cx="590" cy="125" r="4" fill="#34d399"/><text x="604" y="129" fill="currentColor" font-size="11">y₂</text>
  <circle cx="590" cy="170" r="4" fill="#34d399"/><text x="604" y="174" fill="currentColor" font-size="11">y₃</text>

  <!-- Non-deterministic branching arrows -->
  <line x1="418" y1="100" x2="580" y2="80" stroke="#f87171" stroke-width="2" marker-end="url(#w1-fn-arr)"/>
  <line x1="418" y1="100" x2="580" y2="125" stroke="#f87171" stroke-width="2" marker-end="url(#w1-fn-arr)"/>
  <line x1="418" y1="150" x2="580" y2="170" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w1-fn-arr)"/>
  <text x="507" y="208" fill="#f87171" font-size="10.5" font-weight="600" text-anchor="middle">x₁ maps to TWO outputs! (Fails vertical test)</text>
</svg>
</div>

---

### 4. Classification of Functions (Injective, Surjective, Bijective)

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 245" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-cls-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.8"/>
    </marker>
  </defs>

  <!-- Panel 1: Injective -->
  <rect x="8" y="8" width="234" height="225" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="125" y="28" fill="#38bdf8" font-size="12.5" font-weight="700" text-anchor="middle">Injective (One-to-One)</text>
  <!-- Ovals -->
  <ellipse cx="60" cy="120" rx="26" ry="65" fill="#38bdf8" fill-opacity="0.08" stroke="#38bdf8" stroke-width="1.4"/>
  <ellipse cx="185" cy="120" rx="26" ry="65" fill="#38bdf8" fill-opacity="0.08" stroke="#38bdf8" stroke-width="1.4"/>
  <!-- Points Domain -->
  <circle cx="60" cy="80" r="3.5" fill="#38bdf8"/><text x="48" y="84" fill="currentColor" font-size="10.5">a</text>
  <circle cx="60" cy="120" r="3.5" fill="#38bdf8"/><text x="48" y="124" fill="currentColor" font-size="10.5">b</text>
  <circle cx="60" cy="160" r="3.5" fill="#38bdf8"/><text x="48" y="164" fill="currentColor" font-size="10.5">c</text>
  <!-- Points Codomain -->
  <circle cx="185" cy="70" r="3.5" fill="#38bdf8"/><text x="198" y="74" fill="currentColor" font-size="10.5">1</text>
  <circle cx="185" cy="103" r="3.5" fill="#38bdf8"/><text x="198" y="107" fill="currentColor" font-size="10.5">2</text>
  <circle cx="185" cy="137" r="3.5" fill="#38bdf8"/><text x="198" y="141" fill="currentColor" font-size="10.5">3</text>
  <circle cx="185" cy="170" r="3.5" fill="currentColor" opacity="0.4"/><text x="198" y="174" fill="currentColor" opacity="0.4" font-size="10.5">4</text>
  <!-- Arrows -->
  <line x1="68" y1="80" x2="175" y2="70" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <line x1="68" y1="120" x2="175" y2="103" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <line x1="68" y1="160" x2="175" y2="137" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <text x="125" y="202" fill="currentColor" opacity="0.85" font-size="10" text-anchor="middle">No outputs shared (4 is unhit)</text>
  <text x="125" y="218" fill="#38bdf8" font-size="10.5" font-weight="600" text-anchor="middle">|X| ≤ |Y|</text>

  <!-- Panel 2: Surjective -->
  <rect x="253" y="8" width="234" height="225" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="370" y="28" fill="#34d399" font-size="12.5" font-weight="700" text-anchor="middle">Surjective (Onto)</text>
  <!-- Ovals -->
  <ellipse cx="305" cy="120" rx="26" ry="65" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1.4"/>
  <ellipse cx="430" cy="120" rx="26" ry="65" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1.4"/>
  <!-- Points Domain -->
  <circle cx="305" cy="70" r="3.5" fill="#34d399"/><text x="293" y="74" fill="currentColor" font-size="10.5">a</text>
  <circle cx="305" cy="103" r="3.5" fill="#34d399"/><text x="293" y="107" fill="currentColor" font-size="10.5">b</text>
  <circle cx="305" cy="137" r="3.5" fill="#34d399"/><text x="293" y="141" fill="currentColor" font-size="10.5">c</text>
  <circle cx="305" cy="170" r="3.5" fill="#34d399"/><text x="293" y="174" fill="currentColor" font-size="10.5">d</text>
  <!-- Points Codomain -->
  <circle cx="430" cy="80" r="3.5" fill="#34d399"/><text x="442" y="84" fill="currentColor" font-size="10.5">1</text>
  <circle cx="430" cy="120" r="3.5" fill="#34d399"/><text x="442" y="124" fill="currentColor" font-size="10.5">2</text>
  <circle cx="430" cy="160" r="3.5" fill="#34d399"/><text x="442" y="164" fill="currentColor" font-size="10.5">3</text>
  <!-- Arrows -->
  <line x1="313" y1="70" x2="420" y2="80" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <line x1="313" y1="103" x2="420" y2="120" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <line x1="313" y1="137" x2="420" y2="160" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <line x1="313" y1="170" x2="420" y2="160" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <text x="370" y="202" fill="currentColor" opacity="0.85" font-size="10" text-anchor="middle">Range = Codomain (All hit)</text>
  <text x="370" y="218" fill="#34d399" font-size="10.5" font-weight="600" text-anchor="middle">|X| ≥ |Y|</text>

  <!-- Panel 3: Bijective -->
  <rect x="498" y="8" width="234" height="225" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="615" y="28" fill="#fbbf24" font-size="12.5" font-weight="700" text-anchor="middle">Bijective (1-to-1 &amp; Onto)</text>
  <!-- Ovals -->
  <ellipse cx="550" cy="120" rx="26" ry="65" fill="#fbbf24" fill-opacity="0.08" stroke="#fbbf24" stroke-width="1.4"/>
  <ellipse cx="675" cy="120" rx="26" ry="65" fill="#fbbf24" fill-opacity="0.08" stroke="#fbbf24" stroke-width="1.4"/>
  <!-- Points Domain -->
  <circle cx="550" cy="80" r="3.5" fill="#fbbf24"/><text x="538" y="84" fill="currentColor" font-size="10.5">a</text>
  <circle cx="550" cy="120" r="3.5" fill="#fbbf24"/><text x="538" y="124" fill="currentColor" font-size="10.5">b</text>
  <circle cx="550" cy="160" r="3.5" fill="#fbbf24"/><text x="538" y="164" fill="currentColor" font-size="10.5">c</text>
  <!-- Points Codomain -->
  <circle cx="675" cy="80" r="3.5" fill="#fbbf24"/><text x="687" y="84" fill="currentColor" font-size="10.5">1</text>
  <circle cx="675" cy="120" r="3.5" fill="#fbbf24"/><text x="687" y="124" fill="currentColor" font-size="10.5">2</text>
  <circle cx="675" cy="160" r="3.5" fill="#fbbf24"/><text x="687" y="164" fill="currentColor" font-size="10.5">3</text>
  <!-- Arrows -->
  <line x1="558" y1="80" x2="665" y2="80" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <line x1="558" y1="120" x2="665" y2="120" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <line x1="558" y1="160" x2="665" y2="160" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.5" marker-end="url(#w1-cls-arr)"/>
  <text x="615" y="202" fill="currentColor" opacity="0.85" font-size="10" text-anchor="middle">Perfect pairing; fully invertible</text>
  <text x="615" y="218" fill="#fbbf24" font-size="10.5" font-weight="600" text-anchor="middle">|X| = |Y|</text>
</svg>
</div>

#### Function Classification Comparison Table

| Mapping Type | Alternative Name | Core Mathematical Condition | Output Uniqueness | Range vs. Codomain | Cardinality Implication |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Injective** | One-to-One ($1$-$1$) | $f(x_1) = f(x_2) \implies x_1 = x_2$ | No two inputs share an output | $\text{Range} \subseteq \text{Codomain}$ | $\lvert X \rvert \le \lvert Y \rvert$ (if finite) |
| **Surjective** | Onto | $\forall y \in Y, \; \exists x \in X: f(x) = y$ | Every output is hit at least once | $\text{Range} = \text{Codomain}$ | $\lvert X \rvert \ge \lvert Y \rvert$ (if finite) |
| **Bijective** | One-to-One Correspondence | Injective AND Surjective | Exact $1$-to-$1$ matching; invertible | $\text{Range} = \text{Codomain}$ | $\lvert X \rvert = \lvert Y \rvert$ |

---

### 5. Equinumerosity & Counting via Bijections
* **The Two Sacks of Marbles Analogy:**
  How can you verify that two sacks contain the exact same quantity of marbles without counting them? Pull one marble from Sack A and one from Sack B simultaneously. If both sacks empty at the exact same instant, they contain equal numbers of marbles. This pairing is a **bijection**!
* **Lines on a Plane vs. Points on a Plane:**
  * Every non-vertical line can be expressed as $y = mx + c$, where $m$ is the slope and $c$ is the $y$-intercept.
  * Every coordinate pair $(m, c) \in \mathbb{R} \times \mathbb{R}$ uniquely determines a line, and every non-vertical line defines a unique pair $(m, c)$.
  * This bijection proves that **the set of straight lines has the exact same cardinality as the set of points on a 2D plane ($\mathbb{R}^2$)**!
* **Why Pairs of Points Do NOT Form a Bijection with Lines:**
  * Two points $(x_1, y_1)$ and $(x_2, y_2)$ define a unique line.
  * However, along that same infinite line lie infinitely many other pairs of points.
  * Multiple distinct pairs map to the identical line (not injective). Hence, it is not a bijection.

---

## W1_L7A: Relations in Computer Science & Database Joins

### 1. Higher-Order Cartesian Products ($n$-tuples)
We can form Cartesian products across $n$ sets:
$$A_1 \times A_2 \times \cdots \times A_n = \{ (x_1, x_2, \dots, x_n) \mid x_i \in A_i \}$$
An element $(x_1, \dots, x_n)$ is called an **$n$-tuple**.

---

### 2. Relational Databases: Tables ARE Relations!
In computer science and relational databases (SQL / RDBMS), the word *Relation* is the formal mathematical term for a **Table**:
* A **Table** is a relation $R \subseteq D_1 \times D_2 \times \dots \times D_n$.
* A **Row (Record)** is an $n$-tuple.
* A **Column (Attribute)** represents a domain set $D_i$.

---

### 3. Primary Keys
* In real data, attributes like names frequently collide (e.g., two distinct students named "Payel Ghosh").
* A **Primary Key** is a unique identifier attribute (such as `RollNo`) where no two rows can share the same value.
* A relational table with a primary key operates as a **mathematical function**:
  $$\text{Key} \longmapsto (\text{Attribute}_1, \text{Attribute}_2, \dots, \text{Attribute}_k)$$

---

### 4. The Relational Join Operation ($\bowtie$)
Real systems split data into normalized tables to prevent redundant storage:
* **Table 1 (`Students`):** `(RollNo, Name, DOB)`
* **Table 2 (`Grades`):** `(RollNo, Subject, Grade)`

To produce a comprehensive transcript showing `(RollNo, Name, Subject, Grade)`, we compute the **Natural Join**:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 700 200" width="700" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-join-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.8"/>
    </marker>
  </defs>

  <!-- Table 1: Students -->
  <rect x="25" y="25" width="220" height="75" rx="8" fill="#38bdf8" fill-opacity="0.08" stroke="#38bdf8" stroke-width="1.8"/>
  <text x="135" y="48" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Table: Students</text>
  <text x="135" y="70" fill="currentColor" opacity="0.85" font-size="11" text-anchor="middle">(RollNo [PK], Name, DOB)</text>

  <!-- Table 2: Grades -->
  <rect x="455" y="25" width="220" height="75" rx="8" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1.8"/>
  <text x="565" y="48" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">Table: Grades</text>
  <text x="565" y="70" fill="currentColor" opacity="0.85" font-size="11" text-anchor="middle">(RollNo [FK], Subject, Grade)</text>

  <!-- Join Node -->
  <polygon points="350,25 410,62 350,100 290,62" fill="#fbbf24" fill-opacity="0.12" stroke="#fbbf24" stroke-width="1.8"/>
  <text x="350" y="58" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">Natural Join (⋈)</text>
  <text x="350" y="74" fill="currentColor" opacity="0.8" font-size="9.5" text-anchor="middle">on RollNo</text>

  <!-- Connectors into Join -->
  <line x1="245" y1="62" x2="288" y2="62" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.5" marker-end="url(#w1-join-arr)"/>
  <line x1="455" y1="62" x2="412" y2="62" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.5" marker-end="url(#w1-join-arr)"/>

  <!-- Output Joined Result -->
  <line x1="350" y1="100" x2="350" y2="128" stroke="#fbbf24" stroke-width="2" marker-end="url(#w1-join-arr)"/>
  <rect x="160" y="130" width="380" height="55" rx="8" fill="#a78bfa" fill-opacity="0.09" stroke="#a78bfa" stroke-width="1.8"/>
  <text x="350" y="152" fill="#a78bfa" font-size="12.5" font-weight="700" text-anchor="middle">Joined Output Relation</text>
  <text x="350" y="172" fill="currentColor" opacity="0.85" font-size="11" text-anchor="middle">(RollNo, Name, DOB, Subject, Grade)</text>
</svg>
</div>

**Table 1: `Students`**

| RollNo (PK) | Name | DOB |
| :---: | :--- | :---: |
| `101` | Abhay | 2002-05-14 |
| `102` | Payel Ghosh | 2001-11-20 |
| `103` | Payel Ghosh | 2002-01-09 |

**Table 2: `Grades`**

| RollNo (FK) | Subject | Grade |
| :---: | :---: | :---: |
| `101` | Maths | **S** |
| `102` | Maths | **A** |
| `103` | Physics | **B** |

**Joined Result Table (`Students` $\bowtie_{\text{RollNo}}$ `Grades`):**

| RollNo (Key) | Name | DOB | Subject | Grade |
| :---: | :--- | :---: | :---: | :---: |
| `101` | Abhay | 2002-05-14 | Maths | **S** |
| `102` | Payel Ghosh | 2001-11-20 | Maths | **A** |
| `103` | Payel Ghosh | 2002-01-09 | Physics | **B** |

* **Formal Set Comprehension of Natural Join:**
  $$\text{Joined} = \{ (r, n, d, s, g) \mid (r, n, d) \in \text{Students}, \; (r', s, g) \in \text{Grades}, \; r = r' \}$$

---

## W1_L7B: Function Examples, Extrema & Growth Rates

### 1. Extrema: Local vs. Global Maxima & Minima
When optimizing mathematical algorithms and machine learning loss functions:
* **Global Minimum / Maximum:** The absolute lowest / highest value attained over the entire domain.
  * For $f(x) = x^2$: Global minimum is at $x = 0$ ($f(0) = 0$). No global maximum exists because it grows without bound to $+\infty$.
* **Local Minimum / Maximum (Turning Points):** A peak or trough relative to its immediate neighborhood.
  * For cubic polynomial $f(x) = x^3 - 3x^2 + 5$:
    * At $x = 0$, $f(0) = 5$ (Local Maximum; function rises then falls).
    * At $x = 2$, $f(2) = 1$ (Local Minimum; function falls then rises).
    * Range is $(-\infty, \infty)$ because as $x \to \pm\infty$, $f(x) \to \pm\infty$.
* **Periodic Extrema:**
  * For $f(x) = 5\sin(x)$: Oscillates periodically between minimum $-5$ and maximum $+5$.

---

### 2. Relative Growth Rates of Functions
Understanding asymptotic dominance as $x \to \infty$:
* Consider $f(x) = x^2$ vs. $g(x) = x^3 - 3x^2 + 5$.
* For small values of $x$, $x^2$ may momentarily exceed $g(x)$.
* But because the cubic term $x^3$ dominates, $g(x)$ will inevitably surpass $x^2$ and grow infinitely faster.

#### Real-World Data Science Analogy
* Let $G(y)$ be the number of Data Science graduates in year $y$.
* Let $J(y)$ be the number of Data Science job openings in year $y$.
* If $J(y)$ grows faster than $G(y)$, demand exceeds supply (high salaries, rapid hiring).
* If $G(y)$ grows faster than $J(y)$, market saturation occurs.
Comparing function growth rates allows data scientists to forecast trends and evaluate algorithmic complexity ($O(1) < O(\log n) < O(n) < O(n \log n) < O(n^2) < O(2^n)$).

---

## W1_L8: Prime Numbers, Euclid's Proof & Cryptography

### 1. Are Prime Numbers Finite or Infinite?
If primes were finite, there would exist a "largest prime number." We prove this is impossible.

---

### 2. Divisibility Lemma

> [!NOTE] Divisibility Lemma
> If an integer $n$ divides a sum $(a + b)$ and $n$ divides $a$, then $n$ must also divide $b$.
> 
> *Proof:*
> 1. $n \mid (a + b) \implies a + b = u \cdot n$ for some integer $u$.
> 2. $n \mid a \implies a = v \cdot n$ for some integer $v$.
> 3. Substitute: $v \cdot n + b = u \cdot n \implies b = u \cdot n - v \cdot n = (u - v) \cdot n$.
> 4. Because $(u - v)$ is an integer, $n \mid b$. $\blacksquare$

---

### 3. Euclid's Proof of the Infinitude of Primes (~300 BCE)
This is one of the most celebrated **proofs by contradiction** in mathematics.

> [!IMPORTANT] Theorem: Infinitude of Primes
> There exist infinitely many prime numbers.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 160" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-pr-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.8"/>
    </marker>
  </defs>

  <!-- Step 1 -->
  <rect x="8" y="20" width="124" height="115" rx="8" fill="#f87171" fill-opacity="0.08" stroke="#f87171" stroke-width="1.6"/>
  <text x="70" y="42" fill="#f87171" font-size="11" font-weight="700" text-anchor="middle">Step 1: Assumption</text>
  <text x="70" y="65" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">Primes are finite</text>
  <text x="70" y="82" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">{p₁, p₂, ..., pₖ}</text>
  <text x="70" y="105" fill="currentColor" opacity="0.75" font-size="9" text-anchor="middle">Exhaustive list</text>

  <line x1="132" y1="77" x2="148" y2="77" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.6" marker-end="url(#w1-pr-arr)"/>

  <!-- Step 2 -->
  <rect x="152" y="20" width="124" height="115" rx="8" fill="#38bdf8" fill-opacity="0.08" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="214" y="42" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">Step 2: Construct N</text>
  <text x="214" y="65" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">N = (p₁·p₂···pₖ) + 1</text>
  <text x="214" y="85" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">N &gt; pᵢ for all i</text>
  <text x="214" y="105" fill="currentColor" opacity="0.75" font-size="9" text-anchor="middle">N must be composite</text>

  <line x1="276" y1="77" x2="292" y2="77" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.6" marker-end="url(#w1-pr-arr)"/>

  <!-- Step 3 -->
  <rect x="296" y="20" width="124" height="115" rx="8" fill="#fbbf24" fill-opacity="0.08" stroke="#fbbf24" stroke-width="1.6"/>
  <text x="358" y="42" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">Step 3: Prime Factor</text>
  <text x="358" y="65" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">By FTA, some</text>
  <text x="358" y="82" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">prime pⱼ divides N</text>
  <text x="358" y="105" fill="currentColor" opacity="0.75" font-size="9" text-anchor="middle">pⱼ must be in our list</text>

  <line x1="420" y1="77" x2="436" y2="77" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.6" marker-end="url(#w1-pr-arr)"/>

  <!-- Step 4 -->
  <rect x="440" y="20" width="124" height="115" rx="8" fill="#a78bfa" fill-opacity="0.08" stroke="#a78bfa" stroke-width="1.6"/>
  <text x="502" y="42" fill="#a78bfa" font-size="11" font-weight="700" text-anchor="middle">Step 4: Division</text>
  <text x="502" y="65" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">pⱼ divides (p₁···pₖ)</text>
  <text x="502" y="82" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">and pⱼ divides N</text>
  <text x="502" y="105" fill="#f87171" font-size="10" font-weight="700" text-anchor="middle">⇒ pⱼ must divide 1!</text>

  <line x1="564" y1="77" x2="580" y2="77" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.6" marker-end="url(#w1-pr-arr)"/>

  <!-- Step 5 -->
  <rect x="584" y="20" width="128" height="115" rx="8" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1.6"/>
  <text x="648" y="42" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Step 5: Q.E.D.</text>
  <text x="648" y="65" fill="#f87171" font-size="10" font-weight="700" text-anchor="middle">Contradiction!</text>
  <text x="648" y="82" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">No prime divides 1</text>
  <text x="648" y="105" fill="#34d399" font-size="10" font-weight="700" text-anchor="middle">Primes are Infinite ✓</text>
</svg>
</div>

* **Full Formal Proof:**
  1. **Assume the contrary:** Suppose the set of primes is finite: $\{p_1, p_2, \dots, p_k\}$.
  2. Construct integer $N = (p_1 \cdot p_2 \cdots p_k) + 1$.
  3. Clearly $N > p_i$ for all $i \in \{1, \dots, k\}$. Under our premise that our list is exhaustive, $N$ cannot be prime; $N$ must be composite.
  4. By the Fundamental Theorem of Arithmetic, $N$ must possess at least one prime divisor from our list, say $p_j$.
  5. Thus, $p_j \mid N$.
  6. However, $p_j$ is also a factor in the product $p_1 \cdot p_2 \cdots p_k$, so $p_j \mid (p_1 \cdots p_k)$.
  7. By our Divisibility Lemma:
     $$p_j \mid \big[ N - (p_1 \cdots p_k) \big] \implies p_j \mid 1$$
  8. **Contradiction!** No prime number can divide $1$ (since all primes are $\ge 2$).
  9. Therefore, the assumption of finiteness is false. **Primes are infinite in number.** $\blacksquare$

---

### 4. Distribution of Primes & The Prime Number Theorem
* Let $\pi(x)$ be the **prime-counting function** (number of primes $\le x$).
  * $\pi(4) = 2$ (primes: 2, 3)
  * $\pi(10) = 4$ (primes: 2, 3, 5, 7)
* **The Prime Number Theorem:**
  $$\boxed{\pi(x) \approx \frac{x}{\ln(x)} \quad \text{as } x \to \infty}$$
  The probability that a randomly chosen large integer near $x$ is prime is approximately $\frac{1}{\ln(x)}$.

---

### 5. Primality Testing vs. Factorization & Modern Cryptography

| Computational Task | Mathematical Objective | Computational Complexity | Practical Breakthrough / Impact |
| :--- | :--- | :---: | :--- |
| **Primality Testing** | Given $n$, verify *if* it is prime. | **FAST** (Polynomial time $\mathcal{P}$) | **AKS Primality Test (2002)** by Agrawal, Kayal & Saxena (IIT Kanpur). |
| **Integer Factorization** | Given composite $n = p \cdot q$, find $p$ and $q$. | **VERY HARD** (No known polynomial algorithm) | Foundation of **RSA Public-Key Cryptography** and internet security. |

> [!IMPORTANT] How Computational Asymmetry Protects the Internet (RSA Cryptography)
> * It takes a millisecond for a computer to generate two 500-digit prime numbers $p$ and $q$ and multiply them to get $n = p \cdot q$.
> * But for an adversary knowing only $n$, recovering $p$ and $q$ would demand millions of years of supercomputer compute time.
> * All modern SSL/TLS certificates, online banking, and e-commerce security rest entirely upon this asymmetry!

---

## W1_L9: Irrational Numbers & The Proof of $\sqrt{2}$

### 1. The Story of Hippasus & The Pythagoreans (~500 BCE)
Pythagoras and his school adhered to the philosophical doctrine: *"All is number."* They believed that every measurable physical quantity in the universe could be represented as an exact ratio of whole numbers ($\frac{p}{q}$).

When Pythagoras' disciple **Hippasus of Metapontum** proved that the diagonal of a unit square ($\sqrt{2}$) could never be written as a fraction of integers, the foundation of their cosmology was shattered. Legend records that to prevent public disclosure, the Pythagoreans drowned Hippasus at sea.

---

### 2. Proof that $\sqrt{2}$ is Irrational (Proof by Contradiction)

> [!NOTE] Theorem: Irrationality of $\sqrt{2}$
> $\sqrt{2}$ is an irrational number.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 160" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-rt-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.8"/>
    </marker>
  </defs>

  <!-- Step 1 -->
  <rect x="8" y="20" width="124" height="115" rx="8" fill="#f87171" fill-opacity="0.08" stroke="#f87171" stroke-width="1.6"/>
  <text x="70" y="42" fill="#f87171" font-size="11" font-weight="700" text-anchor="middle">Step 1: Rational</text>
  <text x="70" y="65" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">Assume √2 = p/q</text>
  <text x="70" y="82" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">in reduced form:</text>
  <text x="70" y="105" fill="#38bdf8" font-size="10" font-weight="700" text-anchor="middle">gcd(p, q) = 1</text>

  <line x1="132" y1="77" x2="148" y2="77" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.6" marker-end="url(#w1-rt-arr)"/>

  <!-- Step 2 -->
  <rect x="152" y="20" width="124" height="115" rx="8" fill="#38bdf8" fill-opacity="0.08" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="214" y="42" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">Step 2: Square</text>
  <text x="214" y="65" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">2 = p² / q²</text>
  <text x="214" y="85" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">p² = 2q²</text>
  <text x="214" y="105" fill="#38bdf8" font-size="10" font-weight="700" text-anchor="middle">⇒ p² is even</text>

  <line x1="276" y1="77" x2="292" y2="77" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.6" marker-end="url(#w1-rt-arr)"/>

  <!-- Step 3 -->
  <rect x="296" y="20" width="124" height="115" rx="8" fill="#fbbf24" fill-opacity="0.08" stroke="#fbbf24" stroke-width="1.6"/>
  <text x="358" y="42" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">Step 3: p is Even</text>
  <text x="358" y="65" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">p must be even</text>
  <text x="358" y="82" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">Write p = 2k</text>
  <text x="358" y="105" fill="currentColor" opacity="0.8" font-size="9.5" text-anchor="middle">(2k)² = 4k² = 2q²</text>

  <line x1="420" y1="77" x2="436" y2="77" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.6" marker-end="url(#w1-rt-arr)"/>

  <!-- Step 4 -->
  <rect x="440" y="20" width="124" height="115" rx="8" fill="#a78bfa" fill-opacity="0.08" stroke="#a78bfa" stroke-width="1.6"/>
  <text x="502" y="42" fill="#a78bfa" font-size="11" font-weight="700" text-anchor="middle">Step 4: q is Even</text>
  <text x="502" y="65" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">q² = 2k²</text>
  <text x="502" y="82" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">⇒ q² is even</text>
  <text x="502" y="105" fill="#a78bfa" font-size="10" font-weight="700" text-anchor="middle">⇒ q is even!</text>

  <line x1="564" y1="77" x2="580" y2="77" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.6" marker-end="url(#w1-rt-arr)"/>

  <!-- Step 5 -->
  <rect x="584" y="20" width="128" height="115" rx="8" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1.6"/>
  <text x="648" y="42" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Step 5: Contradiction</text>
  <text x="648" y="65" fill="#f87171" font-size="10" font-weight="700" text-anchor="middle">gcd(p, q) ≥ 2</text>
  <text x="648" y="82" fill="currentColor" opacity="0.9" font-size="10" text-anchor="middle">Contradicts gcd=1!</text>
  <text x="648" y="105" fill="#34d399" font-size="10" font-weight="700" text-anchor="middle">√2 is Irrational ✓</text>
</svg>
</div>

* **Full Formal Proof:**
  1. **Assume the contrary:** Suppose $\sqrt{2}$ is rational.
  2. Then $\sqrt{2}$ can be written in canonical reduced form:
     $$\sqrt{2} = \frac{p}{q} \quad \text{where } p, q \in \mathbb{Z}, \; q \neq 0, \; \gcd(p, q) = 1$$
  3. Square both sides:
     $$2 = \frac{p^2}{q^2} \implies p^2 = 2q^2$$
  4. This implies $p^2$ is an even number.
  5. *Lemma:* If the square of an integer is even, the integer itself is even (since $\text{odd} \times \text{odd} = \text{odd}$). Therefore, **$p$ is even**.
  6. Since $p$ is even, substitute $p = 2k$ for some integer $k$:
     $$(2k)^2 = 2q^2 \implies 4k^2 = 2q^2 \implies q^2 = 2k^2$$
  7. This equation implies $q^2$ is even, which forces **$q$ to be even**.
  8. **The Contradiction:**
     * $p$ is even $\implies 2 \mid p$.
     * $q$ is even $\implies 2 \mid q$.
     * Therefore, $\gcd(p, q) \ge 2$.
     * But we defined $\gcd(p, q) = 1$ in reduced form!
  9. A fraction cannot simultaneously have $\gcd(p, q) = 1$ and $\gcd(p, q) \ge 2$.
  10. **Conclusion:** The initial premise is false. **$\sqrt{2}$ is irrational.** $\blacksquare$

---

### 3. Generalization
For any positive integer $n$:
$$\boxed{\sqrt{n} \in \mathbb{Q} \iff n \text{ is a perfect square}}$$
If $n$ is not a perfect square ($\sqrt{2}, \sqrt{3}, \sqrt{5}, \sqrt{6}, \sqrt{7}, \dots$), $\sqrt{n}$ is **always irrational**.

---

## W1_L10: Sets vs. Collections & Russell's Paradox

### 1. Constructing Mathematics Entirely from Set Theory
In the late 19th century, mathematicians (Cantor, Dedekind, Frege) sought to construct the entire edifice of arithmetic and mathematics using only logic and sets:
* $0 = \emptyset$ (set with 0 elements)
* $1 = \{ \emptyset \} = \{0\}$ (set with 1 element)
* $2 = \{ \emptyset, \{\emptyset\} \} = \{0, 1\}$ (set with 2 elements)
* $3 = \{0, 1, 2\}$
* Inductively: $n + 1 = n \cup \{n\}$.

---

### 2. The Fatal Flaw: Naive Set Theory & Unrestricted Comprehension
Early set theory assumed the axiom of **Unrestricted Comprehension**:
> *"Any property or predicate $P(x)$ you write down automatically defines a valid set $\{ x \mid P(x) \}$."*

Under this rule, one could consider the **"Set of all sets."**

---

### 3. Bertrand Russell's Paradox (1901)
Bertrand Russell considered the collection of all sets that **do not contain themselves as a member**:
$$\boxed{S = \{ X \mid X \notin X \}}$$

Now ask the critical question: **Does $S$ belong to $S$ ($S \in S$)?**

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 680 190" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-rs-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.8"/>
    </marker>
  </defs>

  <!-- Question Box -->
  <rect x="220" y="15" width="240" height="42" rx="8" fill="#fbbf24" fill-opacity="0.12" stroke="#fbbf24" stroke-width="1.8"/>
  <text x="340" y="41" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">Does S ∈ S ? (S = {X | X ∉ X})</text>

  <!-- Branch Left: Assume S in S -->
  <line x1="280" y1="57" x2="160" y2="85" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.5" marker-end="url(#w1-rs-arr)"/>
  <rect x="30" y="88" width="260" height="45" rx="6" fill="#f87171" fill-opacity="0.08" stroke="#f87171" stroke-width="1.5"/>
  <text x="160" y="106" fill="#f87171" font-size="11" font-weight="700" text-anchor="middle">Case 1: Assume S ∈ S</text>
  <text x="160" y="122" fill="currentColor" opacity="0.85" font-size="10.5" text-anchor="middle">Must satisfy X ∉ X ⇒ S ∉ S (Contradiction!)</text>

  <!-- Branch Right: Assume S not in S -->
  <line x1="400" y1="57" x2="520" y2="85" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.5" marker-end="url(#w1-rs-arr)"/>
  <rect x="390" y="88" width="260" height="45" rx="6" fill="#f87171" fill-opacity="0.08" stroke="#f87171" stroke-width="1.5"/>
  <text x="520" y="106" fill="#f87171" font-size="11" font-weight="700" text-anchor="middle">Case 2: Assume S ∉ S</text>
  <text x="520" y="122" fill="currentColor" opacity="0.85" font-size="10.5" text-anchor="middle">Qualifies to join S ⇒ S ∈ S (Contradiction!)</text>

  <!-- Inescapable Contradiction Box -->
  <line x1="160" y1="133" x2="280" y2="152" stroke="#f87171" stroke-width="1.5"/>
  <line x1="520" y1="133" x2="400" y2="152" stroke="#f87171" stroke-width="1.5"/>
  <rect x="210" y="145" width="260" height="34" rx="6" fill="#f87171" fill-opacity="0.15" stroke="#f87171" stroke-width="2"/>
  <text x="340" y="167" fill="#f87171" font-size="12" font-weight="700" text-anchor="middle">Inescapable Paradox: S ∈ S ⟺ S ∉ S</text>
</svg>
</div>

> [!CAUTION] The Barber Paradox (Relatable Analogy)
> In a village, the barber shaves all men, and *only* those men, who do not shave themselves.
> **Question:** Does the barber shave himself?
> * If he shaves himself, he violates the rule (he only shaves men who don't shave themselves).
> * If he does not shave himself, he must shave himself according to the rule!

---

### 4. The Resolution & Modern Axiomatic Set Theory (ZFC)
Russell's Paradox demonstrated that **Naive Set Theory is mathematically inconsistent**.
* **The "Set of All Sets" does not exist.**
* **Sets vs. Proper Classes:**
  * Collections that are "too colossal" to behave as sets (such as the collection of all sets) are designated as **Proper Classes**.
* **Restricted Comprehension (Zermelo-Fraenkel Set Theory - ZFC):**
  You cannot define a set "out of thin air." You can only carve out a subset from an **already existing set**:
  $$\{ x \in A \mid P(x) \} \quad (\text{Restricted Comprehension})$$

---

## W1_L11: Degrees of Infinity: Countable & Uncountable Sets

### 1. Are All Infinities the Same Size?
Georg Cantor (1870s) proved that **there are distinct "sizes" (cardinalities) of infinity**. Some infinite sets are strictly larger than other infinite sets!

---

### 2. Definition of Countable Sets

> [!NOTE] Definition: Countable Set
> An infinite set $X$ is called **Countably Infinite** (or countable) if there exists a **bijection** between the natural numbers $\mathbb{N}$ and $X$:
> $$f: \mathbb{N} \longleftrightarrow X$$
> Plainly: A set is countable if its elements can be arranged in an infinite sequence without missing any:
> $$x_0, x_1, x_2, x_3, \dots$$

---

### 3. Proof 1: The Integers ($\mathbb{Z}$) are Countable!
* $\mathbb{Z} = \{\dots, -3, -2, -1, 0, 1, 2, 3, \dots\}$ contains all of $\mathbb{N}$ plus negative numbers (seemingly twice as large).
* **The Interleaving Strategy:**
  $$0, \; -1, \; 1, \; -2, \; 2, \; -3, \; 3, \; -4, \; 4, \dots$$
* **Explicit Bijection $f: \mathbb{N} \to \mathbb{Z}$:**
  $$f(n) = \begin{cases} \frac{n}{2} & \text{if } n \text{ is even} \\ -\frac{n+1}{2} & \text{if } n \text{ is odd} \end{cases}$$
* Every integer occupies a definite finite index in this sequence.
* **Conclusion:** **$|\mathbb{Z}| = |\mathbb{N}| = \aleph_0$** (Aleph-Null). Adding infinitely many negative integers does NOT increase cardinality!

---

### 4. Proof 2: The Rational Numbers ($\mathbb{Q}$) are Countable!
* Rationals are **dense** (between any two rationals lie infinitely many others).
* A rational number is essentially an ordered pair $(p, q) \in \mathbb{Z} \times \mathbb{Z}$ ($q \neq 0$).
* If we can prove that $\mathbb{N} \times \mathbb{N}$ is countable, then $\mathbb{Q}$ is countable.

#### Cantor's 2D Grid Diagonal Traversal

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 680 270" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-cant-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- Diagonal Guides (s = i + j) -->
  <line x1="80" y1="90" x2="160" y2="40" stroke="currentColor" stroke-opacity="0.12" stroke-dasharray="3,3"/>
  <line x1="80" y1="140" x2="240" y2="40" stroke="currentColor" stroke-opacity="0.12" stroke-dasharray="3,3"/>
  <line x1="80" y1="190" x2="320" y2="40" stroke="currentColor" stroke-opacity="0.12" stroke-dasharray="3,3"/>
  <line x1="80" y1="240" x2="400" y2="40" stroke="currentColor" stroke-opacity="0.12" stroke-dasharray="3,3"/>

  <!-- Zig-Zag Path -->
  <polyline points="80,40 160,40 80,90 80,140 160,90 240,40 320,40 240,90 160,140 80,190 80,240 160,190 240,140 320,90 400,40 460,40" 
            fill="none" stroke="#38bdf8" stroke-width="2.2" stroke-linejoin="round" marker-end="url(#w1-cant-arr)"/>

  <!-- Row and Column Headers -->
  <text x="80" y="24" fill="currentColor" opacity="0.8" font-size="11" font-weight="700" text-anchor="middle">j = 0</text>
  <text x="160" y="24" fill="currentColor" opacity="0.8" font-size="11" font-weight="700" text-anchor="middle">j = 1</text>
  <text x="240" y="24" fill="currentColor" opacity="0.8" font-size="11" font-weight="700" text-anchor="middle">j = 2</text>
  <text x="320" y="24" fill="currentColor" opacity="0.8" font-size="11" font-weight="700" text-anchor="middle">j = 3</text>
  <text x="400" y="24" fill="currentColor" opacity="0.8" font-size="11" font-weight="700" text-anchor="middle">j = 4</text>

  <!-- Grid Points (i, j) with visit order badges -->
  <!-- Row 0 -->
  <circle cx="80" cy="40" r="5" fill="#fbbf24"/><text x="94" y="44" fill="#fbbf24" font-size="10.5" font-weight="700">(0,0) [1st]</text>
  <circle cx="160" cy="40" r="4.5" fill="#38bdf8"/><text x="174" y="44" fill="currentColor" font-size="10">(0,1) [2nd]</text>
  <circle cx="240" cy="40" r="4.5" fill="#38bdf8"/><text x="254" y="44" fill="currentColor" font-size="10">(0,2) [6th]</text>
  <circle cx="320" cy="40" r="4.5" fill="#38bdf8"/><text x="334" y="44" fill="currentColor" font-size="10">(0,3) [7th]</text>
  <circle cx="400" cy="40" r="4.5" fill="#38bdf8"/><text x="414" y="44" fill="currentColor" font-size="10">(0,4) [15th]</text>

  <!-- Row 1 -->
  <circle cx="80" cy="90" r="4.5" fill="#38bdf8"/><text x="94" y="94" fill="currentColor" font-size="10">(1,0) [3rd]</text>
  <circle cx="160" cy="90" r="4.5" fill="#38bdf8"/><text x="174" y="94" fill="currentColor" font-size="10">(1,1) [5th]</text>
  <circle cx="240" cy="90" r="4.5" fill="#38bdf8"/><text x="254" y="94" fill="currentColor" font-size="10">(1,2) [8th]</text>
  <circle cx="320" cy="90" r="4.5" fill="#38bdf8"/><text x="334" y="94" fill="currentColor" font-size="10">(1,3) [14th]</text>

  <!-- Row 2 -->
  <circle cx="80" cy="140" r="4.5" fill="#38bdf8"/><text x="94" y="144" fill="currentColor" font-size="10">(2,0) [4th]</text>
  <circle cx="160" cy="140" r="4.5" fill="#38bdf8"/><text x="174" y="144" fill="currentColor" font-size="10">(2,1) [9th]</text>
  <circle cx="240" cy="140" r="4.5" fill="#38bdf8"/><text x="254" y="144" fill="currentColor" font-size="10">(2,2) [13th]</text>

  <!-- Row 3 -->
  <circle cx="80" cy="190" r="4.5" fill="#38bdf8"/><text x="94" y="194" fill="currentColor" font-size="10">(3,0) [10th]</text>
  <circle cx="160" cy="190" r="4.5" fill="#38bdf8"/><text x="174" y="194" fill="currentColor" font-size="10">(3,1) [12th]</text>

  <!-- Row 4 -->
  <circle cx="80" cy="240" r="4.5" fill="#38bdf8"/><text x="94" y="244" fill="currentColor" font-size="10">(4,0) [11th]</text>

  <!-- Legend Box -->
  <rect x="490" y="80" width="175" height="110" rx="8" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="577" y="102" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">Cantor's Insight</text>
  <text x="502" y="124" fill="currentColor" opacity="0.85" font-size="10.5">• Finite diagonals: s = i + j</text>
  <text x="502" y="142" fill="currentColor" opacity="0.85" font-size="10.5">• Every pair (i, j) reached</text>
  <text x="502" y="160" fill="currentColor" opacity="0.85" font-size="10.5">• Skip duplicates (1/2 = 2/4)</text>
  <text x="577" y="180" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">|ℚ| = |ℕ| = ℵ₀ ✓</text>
</svg>
</div>

#### Cantor's 2D Grid Diagonal Enumeration Matrix

| $i \downarrow \;/\; j \rightarrow$ | $j = 0$ | $j = 1$ | $j = 2$ | $j = 3$ | $j = 4$ | $\cdots$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$i = 0$** | $(0,0)$ `[Step 1]` | $(0,1)$ `[Step 2]` | $(0,2)$ `[Step 6]` | $(0,3)$ `[Step 7]` | $(0,4)$ `[Step 15]` | $\dots$ |
| **$i = 1$** | $(1,0)$ `[Step 3]` | $(1,1)$ `[Step 5]` | $(1,2)$ `[Step 8]` | $(1,3)$ `[Step 14]` | $(1,4)$ | $\dots$ |
| **$i = 2$** | $(2,0)$ `[Step 4]` | $(2,1)$ `[Step 9]` | $(2,2)$ `[Step 13]` | $(2,3)$ | $(2,4)$ | $\dots$ |
| **$i = 3$** | $(3,0)$ `[Step 10]` | $(3,1)$ `[Step 12]` | $(3,2)$ | $(3,3)$ | $(3,4)$ | $\dots$ |
| **$i = 4$** | $(4,0)$ `[Step 11]` | $(4,1)$ | $(4,2)$ | $(4,3)$ | $(4,4)$ | $\dots$ |
| $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\vdots$ | $\ddots$ |

* If you try listing row by row, you can never exit Row 0 because it is infinitely long!
* **Cantor's Traversal along finite diagonals ($s = i + j$):**
  * $s = 0$: $(0, 0)$
  * $s = 1$: $(0, 1), (1, 0)$
  * $s = 2$: $(2, 0), (1, 1), (0, 2)$
  * $s = 3$: $(0, 3), (1, 2), (2, 1), (3, 0)$
* Because each diagonal is finite, every pair is reached in finite steps.
* Skipping reducible duplicates ($\frac{1}{2} = \frac{2}{4}$), we obtain an exhaustive listing.
* **Conclusion:** **$|\mathbb{Q}| = |\mathbb{N}| = \aleph_0$**. Despite being dense, the rational numbers are countably infinite!

---

### 5. Proof 3: The Real Numbers ($\mathbb{R}$) are UNCOUNTABLE!
Can real numbers also be counted? **No!**

#### Cantor's Diagonal Argument
Cantor proved that even the unit interval $(0, 1)$ of real numbers cannot be placed in a bijection with $\mathbb{N}$.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 680 230" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Outer Box -->
  <rect x="15" y="10" width="650" height="210" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="340" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Cantor's Diagonalization Matrix</text>

  <!-- Proposed list of infinite binary rows -->
  <text x="45" y="62" fill="currentColor" font-size="12" font-family="monospace">s₀ = 0 . <tspan fill="#fbbf24" font-weight="700" font-size="13">0</tspan>  1  0  1  1  0 ...</text>
  <text x="45" y="90" fill="currentColor" font-size="12" font-family="monospace">s₁ = 0 . 1  <tspan fill="#fbbf24" font-weight="700" font-size="13">1</tspan>  0  0  1  1 ...</text>
  <text x="45" y="118" fill="currentColor" font-size="12" font-family="monospace">s₂ = 0 . 0  1  <tspan fill="#fbbf24" font-weight="700" font-size="13">1</tspan>  0  0  1 ...</text>
  <text x="45" y="146" fill="currentColor" font-size="12" font-family="monospace">s₃ = 0 . 1  0  0  <tspan fill="#fbbf24" font-weight="700" font-size="13">0</tspan>  1  0 ...</text>
  <text x="45" y="172" fill="currentColor" opacity="0.6" font-size="12" font-family="monospace">⋮</text>

  <!-- Diagonal Path Guide Line -->
  <line x1="108" y1="58" x2="188" y2="148" stroke="#fbbf24" stroke-width="1.8" stroke-dasharray="4,3"/>

  <!-- Construction of D -->
  <rect x="330" y="52" width="315" height="150" rx="8" fill="currentColor" fill-opacity="0.04" stroke="#f87171" stroke-width="1.6"/>
  <text x="487" y="74" fill="#f87171" font-size="12" font-weight="700" text-anchor="middle">Flipped Sequence D (dᵢ = 1 − bᵢᵢ)</text>
  <text x="350" y="102" fill="currentColor" font-size="12" font-family="monospace">D = 0 . <tspan fill="#34d399" font-weight="700">1</tspan>  <tspan fill="#34d399" font-weight="700">0</tspan>  <tspan fill="#34d399" font-weight="700">0</tspan>  <tspan fill="#34d399" font-weight="700">1</tspan> ...</text>
  <text x="350" y="128" fill="currentColor" opacity="0.9" font-size="11">• Differs from s₀ at bit 0 (1 ≠ 0)</text>
  <text x="350" y="146" fill="currentColor" opacity="0.9" font-size="11">• Differs from s₁ at bit 1 (0 ≠ 1)</text>
  <text x="350" y="164" fill="currentColor" opacity="0.9" font-size="11">• Differs from sₖ at bit k for all k</text>
  <text x="487" y="188" fill="#f87171" font-size="11.5" font-weight="700" text-anchor="middle">⇒ D is NOT in the list! ℝ is Uncountable</text>
</svg>
</div>

* **Formal Proof by Contradiction:**
  1. Suppose real numbers in $(0, 1)$ are countable.
  2. Then they can be listed out completely as infinite binary rows $s_0, s_1, s_2, \dots$
  3. Construct sequence $D = 0.d_0 d_1 d_2 \dots$ by inverting the diagonal bits:
     $$d_i = 1 - b_{ii} \quad (0 \to 1, \; 1 \to 0)$$
  4. Notice:
     * $D$ differs from $s_0$ in the 0th digit ($d_0 \neq b_{00}$).
     * $D$ differs from $s_1$ in the 1st digit ($d_1 \neq b_{11}$).
     * In general, $D$ differs from row $s_k$ at the $k$-th position.
  5. Therefore, $D$ is **absent from our infinite list**!
  6. Yet $D$ is undeniably a valid real number in $(0, 1)$.
  7. **Contradiction!** No proposed listing can ever enumerate all real numbers.
  8. **Conclusion:** **$\mathbb{R}$ is Uncountable.** $\blacksquare$

---

### 6. The Cardinality Hierarchy & The Continuum Hypothesis

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 700 160" width="700" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w1-hier-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.8"/>
    </marker>
  </defs>

  <!-- Left: Countable -->
  <rect x="20" y="20" width="280" height="120" rx="10" fill="#38bdf8" fill-opacity="0.08" stroke="#38bdf8" stroke-width="2"/>
  <text x="160" y="46" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Countable Infinity: ℵ₀ (Aleph-Null)</text>
  <text x="160" y="70" fill="currentColor" opacity="0.9" font-size="11.5" text-anchor="middle">|ℕ| = |ℤ| = |ℚ|</text>
  <text x="160" y="92" fill="currentColor" opacity="0.8" font-size="11" text-anchor="middle">Natural Numbers, Integers, Rationals</text>
  <text x="160" y="112" fill="currentColor" opacity="0.75" font-size="10.5" text-anchor="middle">Bijection with counting numbers exists</text>

  <!-- Center Arrow -->
  <line x1="305" y1="80" x2="385" y2="80" stroke="currentColor" stroke-opacity="0.7" stroke-width="2" marker-end="url(#w1-hier-arr)"/>
  <text x="345" y="68" fill="#f87171" font-size="12" font-weight="700" text-anchor="middle">Strictly &lt;</text>
  <text x="345" y="100" fill="currentColor" opacity="0.7" font-size="9.5" text-anchor="middle">2^ℵ₀</text>

  <!-- Right: Uncountable -->
  <rect x="395" y="20" width="285" height="120" rx="10" fill="#a78bfa" fill-opacity="0.08" stroke="#a78bfa" stroke-width="2"/>
  <text x="537" y="46" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">Uncountable Infinity: 𝔠 = 2^ℵ₀ (Continuum)</text>
  <text x="537" y="70" fill="currentColor" opacity="0.9" font-size="11.5" text-anchor="middle">|ℝ| = |(0, 1)| = |Irrationals| = |𝒫(ℕ)|</text>
  <text x="537" y="92" fill="currentColor" opacity="0.8" font-size="11" text-anchor="middle">Real Numbers, Power Set of ℕ</text>
  <text x="537" y="112" fill="currentColor" opacity="0.75" font-size="10.5" text-anchor="middle">Cannot be listed; unbroken continuum</text>
</svg>
</div>

* **Almost All Real Numbers are Irrational:**
  Since $\mathbb{R} = \mathbb{Q} \cup \text{Irrationals}$ and $\mathbb{Q}$ is countable, the uncountability of $\mathbb{R}$ is driven entirely by the irrational numbers!

> [!TIP] The Continuum Hypothesis (CH)
> * *Question:* Is there any infinite set whose cardinality lies strictly between countable integers $|\mathbb{N}| = \aleph_0$ and uncountable reals $|\mathbb{R}| = \mathfrak{c}$?
> * In the 1960s, **Paul Cohen** (building on Kurt Gödel's work) proved that the Continuum Hypothesis is **independent of the standard axioms of set theory (ZFC)**. It can neither be proved nor disproved within standard mathematics!

---

## Week 1 Master Summary & Exam Revision Quick Sheet

### 1. Key Definitions & Math Notation at a Glance
* $\mathbb{N} = \{0, 1, 2, 3, \dots\}$ (Natural numbers, includes $0$).
* $\mathbb{Z} = \{\dots, -2, -1, 0, 1, 2, \dots\}$ (Integers).
* $\mathbb{Q} = \{ p/q \mid p, q \in \mathbb{Z}, q \neq 0 \}$ (Rational numbers; dense, countable).
* $\mathbb{R} = \mathbb{Q} \cup \text{Irrationals}$ (Real numbers; dense, uncountable continuum).
* $\mathbb{C} = \{ a + bi \mid a, b \in \mathbb{R}, i = \sqrt{-1} \}$ (Complex numbers).
* $a \mid b \iff b \bmod a = 0$ ($a$ divides $b$).
* Reduced form of fraction: $\gcd(p, q) = 1$ with $q > 0$.
* Power set cardinality: $|\mathcal{P}(S)| = 2^{|S|}$.

---

### 2. Master Theorems & Core Formulas Quick Sheet

| Concept / Theorem | Mathematical Formulation | Conditions & Significance |
| :--- | :--- | :--- |
| **Division Algorithm** | $m = q \cdot n + r$ | Unique $q, r \in \mathbb{Z}$ with $0 \le r < n$ ($n > 0$) |
| **Fundamental Theorem of Arithmetic** | $n = p_1^{a_1} \cdot p_2^{a_2} \cdots p_k^{a_k}$ | Unique prime factorization for any integer $n > 1$ |
| **Principle of Inclusion-Exclusion (PIE)** | $\lvert A \cup B \rvert = \lvert A \rvert + \lvert B \rvert - \lvert A \cap B \rvert$ | Prevents double-counting of intersection elements |
| **Cartesian Product Cardinality** | $\lvert A \times B \rvert = \lvert A \rvert \cdot \lvert B \rvert$ | Counts all ordered pairs $(a, b) \in A \times B$ |
| **Power Set Cardinality** | $\lvert\mathcal{P}(S)\rvert = 2^{\lvert S\rvert}$ | Total number of subsets of an $n$-element set |
| **Equivalence Relation** | Reflexive $\land$ Symmetric $\land$ Transitive | Partitions set $A$ into disjoint equivalence classes $[a]$ |
| **Bijective Cardinality Invariance** | $f: X \to Y$ is Bijection $\implies \lvert X \rvert = \lvert Y \rvert$ | Basis of equinumerosity and counting infinite sets |
| **Prime Number Theorem** | $\pi(x) \approx \dfrac{x}{\ln x}$ | Density of prime numbers as $x \to \infty$ |
| **Cantor's Theorem** | $\lvert\mathcal{P}(S)\rvert > \lvert S\rvert$ | The power set is strictly larger than the base set |

---

### 3. Master Countability Classification Table

| Mathematical Set | Symbol | Cardinality | Classification | Core Proof Method / Key Reason |
| :--- | :---: | :---: | :---: | :--- |
| **Natural Numbers** | $\mathbb{N}$ | $\aleph_0$ | **Countable** | Base reference set of counting numbers |
| **Integers** | $\mathbb{Z}$ | $\aleph_0$ | **Countable** | Interleaving bijection: $0, -1, 1, -2, 2, \dots$ |
| **Rational Numbers** | $\mathbb{Q}$ | $\aleph_0$ | **Countable** | Cantor's 2D grid diagonal serpentine traversal |
| **Cartesian Product $\mathbb{N} \times \mathbb{N}$** | $\mathbb{N}^2$ | $\aleph_0$ | **Countable** | Traversal along finite diagonals $s = i + j$ |
| **Real Numbers** | $\mathbb{R}$ | $\mathfrak{c} = 2^{\aleph_0}$ | **Uncountable** | Cantor's Diagonal Argument |
| **Unit Real Interval** | $(0, 1)$ | $\mathfrak{c} = 2^{\aleph_0}$ | **Uncountable** | Inverted diagonal bit sequence $d_i = 1 - b_{ii}$ |
| **Irrational Numbers** | $\mathbb{R} \setminus \mathbb{Q}$ | $\mathfrak{c} = 2^{\aleph_0}$ | **Uncountable** | Drives the entire uncountability of $\mathbb{R}$ |
| **Power Set of $\mathbb{N}$** | $\mathcal{P}(\mathbb{N})$ | $2^{\aleph_0}$ | **Uncountable** | Cantor's Theorem ($\lvert\mathcal{P}(S)\rvert > \lvert S\rvert$) |
| **Set of Straight Lines in 2D** | $\mathbb{R}^2$ | $\mathfrak{c}$ | **Uncountable** | Bijective parameterization $y = mx + c \iff (m, c) \in \mathbb{R}^2$ |

---

### 4. Exam Traps & Common Conceptual Pitfalls
> [!CAUTION] Top 5 Traps to Avoid in Quizzes & End-Term Exams
> 1. **Zero in Natural Numbers:** In this course, $\mathbb{N} = \{0, 1, 2, \dots\}$. Remember $0 \in \mathbb{N}$!
> 2. **Remainder Sign Rule:** In Euclidean division $m = qn + r$, the remainder must be **strictly non-negative**: $0 \le r < n$. For $-17 \div 5$, $q = -4$ and $r = +3$, NOT $q = -3, r = -2$.
> 3. **Empty Set Distinction:** $\emptyset \neq \{\emptyset\}$. The empty set has $0$ elements; the set containing the empty set has $1$ element.
> 4. **Complement Universe Rule:** You cannot compute $A^c$ without knowing the Universal Set $U$. $A^c = U \setminus A$.
> 5. **Dense vs Countable:** Dense does NOT imply uncountable! $\mathbb{Q}$ is dense everywhere, yet it is countably infinite ($|\mathbb{Q}| = |\mathbb{N}|$). $\mathbb{R}$ is dense AND uncountable.

---
*These comprehensive notes cover every single lecture, definition, formula, step-by-step proof, and data science application from Week 1 of IIT Madras Mathematics 1.*
