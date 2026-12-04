# Week 4: Polynomial Functions, Algebra of Polynomials & Graphs of Polynomials

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Mathematics 1 (Mathematics for Data Science I)  
> **Playlist Reference:** [Foundational Mathematics Week 4](https://www.youtube.com/playlist?list=PLZ2ps__7DhBZYDZo9A0pZ_i0xhstrk5cR)  
> **Related Notes:** [[Week 1 - Mathematics]], [[Week 2 - Mathematics]], [[Week 3 - Mathematics]]  
> **Target Audience:** Students & Data Science Learners (Intuitive, easy-to-understand explanations with full mathematical rigor, step-by-step derivations, ASCII visualizations, and complete lecture & tutorial coverage)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#Course Orientation & Week 4 Thematic Overview|Course Orientation & Week 4 Thematic Overview]]
> 2. [[#W4_L1 Introduction to Polynomials — Definition, Anatomy & Types|W4_L1: Introduction to Polynomials — Definition, Anatomy & Types]]
> 3. [[#W4_L2 Degree of Polynomials — Single-Variable, Multivariable & Special Cases|W4_L2: Degree of Polynomials — Single-Variable, Multivariable & Special Cases]]
> 4. [[#W4_L3 Algebra of Polynomials — Addition & Subtraction Explained|W4_L3: Algebra of Polynomials — Addition & Subtraction Explained]]
> 5. [[#W4_L4 Algebra of Polynomials — Multiplication Methods & Degree Theorem|W4_L4: Algebra of Polynomials — Multiplication Methods & Degree Theorem]]
> 6. [[#W4_L5 & W4_L6 Polynomial Division Algorithm, Long Division & Synthetic Division|W4_L5 & W4_L6: Polynomial Division Algorithm, Long Division & Synthetic Division]]
> 7. [[#Applied Problem Tutorials on Polynomial Algebra (W6_T1 – W6_T8)|Applied Problem Tutorials on Polynomial Algebra (W6_T1 – W6_T8)]]
> 8. [[#W4_L7 Graphs of Polynomials — Identification, Smoothness & Continuity|W4_L7: Graphs of Polynomials — Identification, Smoothness & Continuity]]
> 9. [[#Lec 4.8, Lec 4.9 & W4_L8 Zeros of Polynomials & Multiplicity Behaviors|Lec 4.8, Lec 4.9 & W4_L8: Zeros of Polynomials & Multiplicity Behaviors]]
> 10. [[#W4_L9 Graphs of Polynomials — End Behavior & The Leading Term Test|W4_L9: Graphs of Polynomials — End Behavior & The Leading Term Test]]
> 11. [[#W4_L10 Graphs of Polynomials — Turning Points & Degree Constraints|W4_L10: Graphs of Polynomials — Turning Points & Degree Constraints]]
> 12. [[#W4_L11 Complete Graphing Algorithm & Polynomial Function Creation|W4_L11: Complete Graphing Algorithm & Polynomial Function Creation]]
> 13. [[#Applied Problem Tutorials on Polynomial Graphs (W7_T1 – W7_T9)|Applied Problem Tutorials on Polynomial Graphs (W7_T1 – W7_T9)]]
> 14. [[#Polynomials in Data Science & Machine Learning|Polynomials in Data Science & Machine Learning]]
> 15. [[#Week 4 Master Summary & Exam Revision Quick Sheet|Week 4 Master Summary & Exam Revision Quick Sheet]]

---

## Course Orientation & Week 4 Thematic Overview

In Weeks 1 to 3, the foundational mathematics curriculum built from arithmetic systems, sets, functions, and coordinate geometry up through straight lines ($y = mx + c$, degree 1) and quadratic parabolas ($y = ax^2 + bx + c$, degree 2). 

**Week 4 represents the grand generalization of algebra and functions: Polynomials.**

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 250" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w4-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
  </defs>
  <!-- Card 1: Degree 0 -->
  <rect x="15" y="15" width="225" height="95" rx="8" fill="#38bdf8" fill-opacity="0.07" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="127" y="38" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Degree 0: Constant</text>
  <text x="127" y="58" fill="currentColor" font-size="13" font-family="monospace" text-anchor="middle">f(x) = c</text>
  <text x="127" y="76" fill="#94a3b8" font-size="11" text-anchor="middle">Horizontal Line • 0 Turn Pts</text>

  <!-- Card 2: Degree 1 -->
  <rect x="267" y="15" width="225" height="95" rx="8" fill="#34d399" fill-opacity="0.07" stroke="#34d399" stroke-width="1.5"/>
  <text x="379" y="38" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">Degree 1: Linear</text>
  <text x="379" y="58" fill="currentColor" font-size="13" font-family="monospace" text-anchor="middle">f(x) = mx + c</text>
  <text x="379" y="76" fill="#94a3b8" font-size="11" text-anchor="middle">Straight Line • 0 Turn Pts</text>

  <!-- Card 3: Degree 2 -->
  <rect x="520" y="15" width="225" height="95" rx="8" fill="#a78bfa" fill-opacity="0.07" stroke="#a78bfa" stroke-width="1.5"/>
  <text x="632" y="38" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">Degree 2: Quadratic</text>
  <text x="632" y="58" fill="currentColor" font-size="13" font-family="monospace" text-anchor="middle">f(x) = ax² + bx + c</text>
  <text x="632" y="76" fill="#94a3b8" font-size="11" text-anchor="middle">Parabola • 1 Turn Pt</text>

  <!-- Connecting Lines -->
  <path d="M 127 110 L 127 135 L 380 135 M 632 110 L 632 135 L 380 135 M 379 110 L 379 155" fill="none" stroke="#38bdf8" stroke-width="1.5" marker-end="url(#w4-arr)"/>

  <!-- Card 4: General Polynomial -->
  <rect x="110" y="160" width="540" height="75" rx="10" fill="#f43f5e" fill-opacity="0.07" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="380" y="184" fill="#f43f5e" font-size="14" font-weight="700" text-anchor="middle">Degree n: General Polynomial</text>
  <text x="380" y="204" fill="currentColor" font-size="13" font-family="monospace" text-anchor="middle">P(x) = aₙxⁿ + aₙ₋₁xⁿ⁻¹ + ... + a₁x + a₀</text>
  <text x="380" y="222" fill="#94a3b8" font-size="11" text-anchor="middle">Continuous, Smooth, Up to (n − 1) Turning Points</text>
</svg>
</div>

In data science, machine learning, physics, and economics, straight lines and parabolas are rarely sufficient to model complex real-world data landscapes. Week 4 equips you with:
1. **The Algebraic Engine:** How polynomials are defined, classified, added, subtracted, multiplied, and divided using rigorous algorithms (Division Algorithm, Long Division, Synthetic Division, Remainder Theorem, Factor Theorem).
2. **The Geometric Engine:** How to predict the exact shape of a polynomial graph without plotting hundreds of points — relying on leading coefficient tests, root multiplicities, turning point limits, and continuity.
3. **The Data Science Bridge:** How high-degree polynomials can approximate any continuous function (Weierstrass Approximation Theorem), why unchecked polynomial degrees cause catastrophic overfitting (Runge's Phenomenon), and how loss minimization (SSE) identifies optimal parameters.

---

## W4_L1: Introduction to Polynomials — Definition, Anatomy & Types

### 2.1 Intuition & The Transition from Linear and Quadratics to Polynomials
* A **linear function** $f(x) = a_1 x + a_0$ has a constant rate of change (constant slope). Its graph is a rigid straight line.
* A **quadratic function** $f(x) = a_2 x^2 + a_1 x + a_0$ has a linearly varying rate of change. Its graph curves once, creating a single vertex.
* What happens when the rate of change itself curves, twists, or oscillates? We need powers of $x$ higher than 2 ($x^3, x^4, x^5, \dots, x^n$).

The word **Polynomial** originates from the Greek *poly* ("many") and Latin *nomen* / *nominal* ("name" or "term"). A polynomial is simply an expression built from many algebraic terms combined exclusively through **addition, subtraction, and multiplication**.

---

### 2.2 Formal Mathematical Definition of a Single-Variable Polynomial
A single-variable polynomial $P(x)$ in the indeterminate (variable) $x$ is an algebraic expression of the form:

$$\boxed{P(x) = a_n x^n + a_{n-1} x^{n-1} + a_{n-2} x^{n-2} + \dots + a_2 x^2 + a_1 x + a_0 = \sum_{k=0}^{n} a_k x^k}$$

where:
1. $x$ is the **variable** (or indeterminate).
2. $n \in \mathbb{N}_0 = \{0, 1, 2, 3, \dots\}$ is a **non-negative integer** representing the highest exponent with a non-zero coefficient.
3. $a_n, a_{n-1}, \dots, a_1, a_0$ are constants called the **coefficients**, belonging to a specified number system (usually the real numbers $\mathbb{R}$).
4. $a_n \ne 0$ is the **leading coefficient** ($a_n x^n$ is the **leading term**).
5. $a_0$ is the **constant term** (the term independent of $x$, equivalent to $a_0 x^0$).

---

### 2.3 Anatomy of a Polynomial Term: Coefficients, Variables & Exponents
Every individual term in a polynomial has the general structure:

$$\mathbf{c \cdot x^k}$$

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 640 210" width="640" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w4-term-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
    <marker id="w4-term-arr-purp" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#a78bfa"/>
    </marker>
    <marker id="w4-term-arr-grn" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#34d399"/>
    </marker>
  </defs>

  <!-- Big Expression in Center -->
  <text x="260" y="115" fill="#f43f5e" font-size="34" font-weight="700" font-family="monospace">−</text>
  <text x="285" y="115" fill="#38bdf8" font-size="34" font-weight="700" font-family="monospace">7</text>
  <text x="325" y="115" fill="#34d399" font-size="34" font-weight="700" font-family="monospace">x</text>
  <text x="355" y="90" fill="#a78bfa" font-size="24" font-weight="700" font-family="monospace">4</text>

  <!-- Exponent Pointer (Top) -->
  <rect x="300" y="15" width="220" height="42" rx="6" fill="#a78bfa" fill-opacity="0.08" stroke="#a78bfa" stroke-width="1.2"/>
  <text x="410" y="33" fill="#a78bfa" font-size="12" font-weight="700" text-anchor="middle">Exponent (k) ∈ {0, 1, 2, ...}</text>
  <text x="410" y="47" fill="#94a3b8" font-size="10" text-anchor="middle">Non-negative integer degree</text>
  <path d="M 375 58 L 365 72" fill="none" stroke="#a78bfa" stroke-width="1.5" marker-end="url(#w4-term-arr-purp)"/>

  <!-- Coefficient Pointer (Bottom Left) -->
  <rect x="80" y="150" width="220" height="44" rx="6" fill="#38bdf8" fill-opacity="0.08" stroke="#38bdf8" stroke-width="1.2"/>
  <text x="190" y="168" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">Coefficient (c = −7)</text>
  <text x="190" y="183" fill="#94a3b8" font-size="10" text-anchor="middle">Any real or complex scalar</text>
  <path d="M 220 148 L 275 125" fill="none" stroke="#38bdf8" stroke-width="1.5" marker-end="url(#w4-term-arr)"/>

  <!-- Variable Pointer (Bottom Right) -->
  <rect x="340" y="150" width="220" height="44" rx="6" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1.2"/>
  <text x="450" y="168" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">Variable / Indeterminate (x)</text>
  <text x="450" y="183" fill="#94a3b8" font-size="10" text-anchor="middle">Domain variable input</text>
  <path d="M 400 148 L 338 125" fill="none" stroke="#34d399" stroke-width="1.5" marker-end="url(#w4-term-arr-grn)"/>
</svg>
</div>

* **Coefficient ($c$):** The numerical scaling factor multiplying the variable. It can be positive, negative, fractional, irrational ($\pi, \sqrt{2}$), or zero.
* **Variable ($x$):** The placeholder representing an input value from the domain.
* **Exponent ($k$):** The power to which the variable is raised. **Crucial rule:** In a polynomial, $k$ must be a non-negative whole integer ($k \in \{0, 1, 2, 3, \dots\}$).

---

### 2.4 The Non-Negative Integer Constraint: What is NOT a Polynomial?
A mathematical expression is **disqualified** from being a polynomial if any variable appears:
1. **With a negative exponent:** e.g., $x^{-1} = \frac{1}{x}$, $x^{-2} = \frac{1}{x^2}$.
   * Reason: Division by a variable introduces singularities (division by zero at $x = 0$) and vertical asymptotes. Polynomials must be defined and continuous everywhere on $\mathbb{R}$.
2. **Under a radical or with a fractional exponent:** e.g., $\sqrt{x} = x^{1/2}$, $\sqrt[3]{x} = x^{1/3}$.
   * Reason: Non-integer powers produce sharp cusps or are undefined for negative numbers in the real domain.
3. **In the denominator of a fraction:** e.g., $\frac{2x + 1}{x^2 - 3}$.
   * This is a **Rational Function**, not a polynomial.
4. **Inside a transcendental function:** e.g., $\sin(x), \cos(x), e^x, \ln(x), 2^x$.
   * These are transcendental functions, not algebraic polynomials.

#### Classification Checklist:

| Expression                                      | Is it a Polynomial? | Reason / Classification                                                                                              |
| :---------------------------------------------- | :-----------------: | :------------------------------------------------------------------------------------------------------------------- |
| $f(x) = 5x^4 - \frac{2}{3}x^2 + \sqrt{7}x - 12$ |       **YES**       | All exponents are non-negative integers ($4, 2, 1, 0$). Coefficients ($\sqrt{7}, -\frac{2}{3}$) can be real numbers. |
| $g(x) = 4x^3 + \frac{5}{x} - 9$                 |       **NO**        | $\frac{5}{x} = 5x^{-1}$; contains a negative exponent.                                                               |
| $h(x) = 3x^2 - 2\sqrt{x} + 6$                   |       **NO**        | $2\sqrt{x} = 2x^{1/2}$; contains a fractional exponent.                                                              |
| $p(x) = \frac{x^3 - 4x + 1}{5}$                 |       **YES**       | $\frac{1}{5}x^3 - \frac{4}{5}x + \frac{1}{5}$; dividing by a constant scalar is valid.                               |
| $q(x) = \frac{x^2 + 1}{x - 1}$                  |       **NO**        | Denominator contains a variable; this is a rational function.                                                        |
| $r(x) = 7$                                      |       **YES**       | Constant polynomial: $7 = 7x^0$, exponent $0 \in \mathbb{N}_0$.                                                      |

---

### 2.5 Classification by Number of Terms: Monomials, Binomials, Trinomials, Multinomials
Polynomials are commonly classified by the number of non-zero terms they contain after combining like terms:

1. **Monomial (1 Term):** An algebraic expression consisting of exactly one term.
   * Examples: $7x^3$, $-15$, $\frac{4}{9}x^6$, $3x^2 y^4$.
2. **Binomial (2 Terms):** The sum or difference of two distinct, non-combinable monomials.
   * Examples: $2x + 5$, $x^4 - 16$, $3x^2 - 7x$.
3. **Trinomial (3 Terms):** The sum or difference of three distinct monomials.
   * Examples: $x^2 - 5x + 6$, $4x^4 + 3x^2 - 8$.
4. **Multinomial / Polynomial ($k$ Terms):** Any expression containing two or more terms. In practice, expressions with 4 or more terms are simply called polynomials.

---

### 2.6 Standard Form of a Polynomial
A single-variable polynomial is written in **Standard Form** when its terms are ordered in **strictly descending order of exponents** (highest power to lowest power):

$$P(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0 \quad \text{where } a_n \ne 0$$

#### Example of Standard Form Conversion:
Given the scrambled expression:
$$f(x) = 4x^2 - 7 + 9x^5 - 2x^3 + x$$
Rearranging in descending order of powers:
$$f(x) = \mathbf{9x^5 - 2x^3 + 4x^2 + x - 7}$$
* **Leading Term:** $9x^5$
* **Leading Coefficient:** $9$
* **Degree ($n$):** $5$
* **Constant Term ($a_0$):** $-7$

---

## W4_L2: Degree of Polynomials — Single-Variable, Multivariable & Special Cases

The **degree** is the single most defining characteristic of a polynomial. It dictates the fundamental geometry, number of roots, maximum number of turning points, and end behavior of the function.

### 3.1 Degree of a Single-Variable Monomial
For a term involving a single variable $x$:
$$\text{term} = c \cdot x^k \quad (c \ne 0)$$
The degree of the term is simply the exponent $k$.
* The term $8x^5$ has degree $5$.
* The term $-3x$ has degree $1$ (since $x = x^1$).
* The term $14$ has degree $0$ (since $14 = 14x^0$).

---

### 3.2 Degree of a Multivariable Monomial (Sum of Exponents)
In machine learning and multivariable data modeling, features often interact (e.g., $x_1 x_2$, $x_1^2 x_2^3$). 
For a term with multiple variables:
$$\text{term} = c \cdot x_1^{k_1} x_2^{k_2} \dots x_m^{k_m} \quad (c \ne 0)$$
The **degree of the term** is defined as the **sum of the exponents of all variables in that term**:

$$\boxed{\deg(\text{term}) = k_1 + k_2 + \dots + k_m}$$

#### Benchmark Examples:
* Term $5x^2 y^3$: Degree $= 2 + 3 = \mathbf{5}$.
* Term $-7x^3 y z^4$: Degree $= 3 + 1 + 4 = \mathbf{8}$.
* Term $12 u^2 v^2 w$: Degree $= 2 + 2 + 1 = \mathbf{5}$.
* Term $9$: Degree $= \mathbf{0}$ (no variables).

---

### 3.3 Overall Degree of a Polynomial Function ($\deg P$)
The **degree of a polynomial** $P$ (denoted $\deg(P)$ or $\text{deg}(P)$) is the **highest degree among all of its individual constituent terms** with non-zero coefficients:

$$\boxed{\deg(P) = \max \{\deg(\text{term}_i) \mid \text{coefficient}_i \ne 0\}}$$

#### Example 1 (Single Variable):
$$P(x) = 6x^2 - 11x^7 + 4x^4 - 9$$
* Term degrees: $\deg(6x^2) = 2$, $\deg(-11x^7) = 7$, $\deg(4x^4) = 4$, $\deg(-9) = 0$.
* Overall Degree: $\deg(P) = \max(2, 7, 4, 0) = \mathbf{7}$ (a 7th-degree polynomial).

#### Example 2 (Multivariable Polynomial):
$$Q(x, y) = 3x^2 y^3 - 8x^4 y^2 + 5x y^2 - 14$$
* Term 1 ($3x^2 y^3$): degree $= 2 + 3 = 5$.
* Term 2 ($-8x^4 y^2$): degree $= 4 + 2 = 6$.
* Term 3 ($5xy^2$): degree $= 1 + 2 = 3$.
* Term 4 ($-14$): degree $= 0$.
* Overall Degree: $\deg(Q) = \max(5, 6, 3, 0) = \mathbf{6}$.

---

### 3.4 Classification of Polynomials by Degree
Polynomials possess specific mathematical names based on their degree:

| Degree ($n$) | Standard Name | Canonical Algebraic Form | Geometric Graph |
| :---: | :--- | :--- | :--- |
| **$0$** | **Constant** (non-zero) | $f(x) = c \quad (c \ne 0)$ | Horizontal line |
| **$1$** | **Linear** | $f(x) = ax + b \quad (a \ne 0)$ | Straight line with slope $a$ |
| **$2$** | **Quadratic** | $f(x) = ax^2 + bx + c \quad (a \ne 0)$ | Parabola (1 turning point) |
| **$3$** | **Cubic** | $f(x) = ax^3 + bx^2 + cx + d \quad (a \ne 0)$ | S-shaped curve (up to 2 turning points) |
| **$4$** | **Quartic** (Biquadratic) | $f(x) = ax^4 + bx^3 + cx^2 + dx + e$ | W- or M-shaped (up to 3 turning points) |
| **$5$** | **Quintic** | $f(x) = ax^5 + \dots + a_0$ | Up to 4 turning points |
| **$n$** | **$n$-th degree polynomial** | $P(x) = \sum_{k=0}^n a_k x^k$ | Up to $(n - 1)$ turning points |

---

### 3.5 The Constant Polynomial ($\deg = 0$) vs The Zero Polynomial ($\deg = -\infty$ / Undefined)
A subtle mathematical distinction tested frequently in IIT Madras exams concerns constants:

#### 1. The Non-Zero Constant Polynomial: $P(x) = c$ ($c \ne 0$, e.g., $P(x) = 7$)
* Can be written as $P(x) = 7x^0$.
* Highest power with a non-zero coefficient is $0$.
* Therefore, **$\deg(c) = 0$** for any non-zero constant $c \in \mathbb{R} \setminus \{0\}$.

#### 2. The Zero Polynomial: $P(x) \equiv 0$
* Here, every coefficient is identically zero: $0x^0 = 0x^1 = 0x^2 = 0x^n = 0$.
* There is no non-zero coefficient to provide a highest power.
* In rigorous algebra:
  $$\boxed{\deg(0) = -\infty \quad \text{or is declared \textbf{Undefined}}}$$
* **Why $-\infty$?** The Product Degree Theorem states that $\deg(P \cdot Q) = \deg P + \deg Q$. If we take $P(x) = 0$ and $Q(x) = x^3$ ($\deg Q = 3$), their product is $P \cdot Q = 0$.
  If $\deg(0) = -\infty$, then $(-\infty) + 3 = -\infty = \deg(0)$, maintaining mathematical consistency across all algebraic theorems!

---

### 3.6 Real vs Complex Coefficients: The Spaces $\mathbb{R}[x]$ and $\mathbb{C}[x]$
* **$\mathbb{R}[x]$:** The set (ring) of all polynomials in variable $x$ whose coefficients are real numbers ($a_k \in \mathbb{R}$).
* **$\mathbb{C}[x]$:** The set of polynomials where coefficients may be complex numbers ($a_k \in \mathbb{C}$, e.g., $(2 + 3i)x^2 - ix + 5$).
* In foundational Data Science 1, our primary focus is $\mathbb{R}[x]$, though roots of polynomials in $\mathbb{R}[x]$ can be complex numbers (as established by the Fundamental Theorem of Algebra).

---
## W4_L3: Algebra of Polynomials — Addition & Subtraction Explained

### 4.1 Like Terms & Algebraic Closure
Two terms are defined as **Like Terms** if they have the exact same variables raised to the exact same exponents. Only like terms can be combined via addition or subtraction.

$$\mathbf{3x^4} \text{ and } \mathbf{-8x^4} \implies \text{Like terms (same variable } x \text{ and power } 4 \implies (3 - 8)x^4 = -5x^4)$$
$$\mathbf{5x^3} \text{ and } \mathbf{5x^2} \implies \text{\textbf{Unlike terms}} \text{ (powers } 3 \ne 2 \implies \text{cannot be combined!})$$

**Algebraic Closure:** The set of polynomials $\mathbb{R}[x]$ is **closed** under addition, subtraction, and multiplication. Adding, subtracting, or multiplying any two polynomials always produces another polynomial.

---

### 4.2 Horizontal Method vs Vertical (Column) Method

#### Example Problem:
Add $P(x) = 4x^3 - 5x^2 + 7x - 2$ and $Q(x) = 2x^3 + 5x^2 - 3x + 8$.

#### Method 1: Horizontal Regrouping
$$P(x) + Q(x) = (4x^3 - 5x^2 + 7x - 2) + (2x^3 + 5x^2 - 3x + 8)$$
Group like terms together:
$$= (4x^3 + 2x^3) + (-5x^2 + 5x^2) + (7x - 3x) + (-2 + 8)$$
$$= (4 + 2)x^3 + (-5 + 5)x^2 + (7 - 3)x + (6)$$
$$= \mathbf{6x^3 + 0x^2 + 4x + 6 = 6x^3 + 4x + 6}$$

#### Method 2: Vertical (Column) Alignment
Align terms with identical powers in columns:
```
      4x^3  -  5x^2  +  7x  -  2
(+)   2x^3  +  5x^2  -  3x  +  8
--------------------------------
      6x^3  +   0    +  4x  +  6  ==> 6x^3 + 4x + 6
```

#### For Subtraction:
Subtracting $Q(x)$ from $P(x)$ requires distributing a negative sign across every term in $Q(x)$:
$$P(x) - Q(x) = P(x) + (-1) \cdot Q(x)$$
```
      4x^3  -  5x^2  +  7x  -  2
(-)   2x^3  +  5x^2  -  3x  +  8
--------------------------------
Distribute negative:
      4x^3  -  5x^2  +  7x  -  2
(+)  -2x^3  -  5x^2  +  3x  -  8
--------------------------------
      2x^3  - 10x^2  + 10x  - 10
```

---

### 4.3 Degree Rules for Sum and Difference: $\deg(P \pm Q) \le \max(\deg P, \deg Q)$
A fundamental theorem in polynomial algebra:

$$\boxed{\deg(P(x) \pm Q(x)) \le \max(\deg(P(x)), \deg(Q(x)))}$$

#### Case 1: When $\deg(P) \ne \deg(Q)$
The higher degree term has no counterpart to cancel with. Thus, the degree of the sum or difference is **strictly equal** to the larger degree:
$$\deg(P) \ne \deg(Q) \implies \deg(P \pm Q) = \max(\deg P, \deg Q)$$
* Example: If $\deg P = 5$ and $\deg Q = 3$, then $\deg(P + Q) = 5$ and $\deg(P - Q) = 5$.

#### Case 2: When $\deg(P) = \deg(Q)$
If both polynomials share the same degree, their leading terms might cancel out completely, causing the degree to drop!
$$\deg(P) = \deg(Q) = n \implies \deg(P \pm Q) \le n$$

---

### 4.4 The Phenomenon of Degree Collapse (Cancellation of Leading Terms)
Consider:
$$P(x) = 3x^4 - 2x^3 + x - 5 \quad (\deg P = 4)$$
$$Q(x) = 3x^4 - 7x^2 + 4 \quad (\deg Q = 4)$$
Compute $P(x) - Q(x)$:
$$P(x) - Q(x) = (3x^4 - 3x^4) - 2x^3 - (-7x^2) + x - 5 - 4$$
$$P(x) - Q(x) = \mathbf{-2x^3 + 7x^2 + x - 9}$$
* Notice that the $x^4$ term was eliminated ($3 - 3 = 0$).
* The resulting degree is **$3$**, which is strictly less than $4$!
* If all matching terms cancel, the result could collapse all the way to a constant ($\deg = 0$) or the zero polynomial ($\deg = -\infty$).

---

## W4_L4: Algebra of Polynomials — Multiplication Methods & Degree Theorem

### 5.1 Distributive Property & The FOIL Method for Binomials
Multiplication of polynomials is governed by the **distributive property of multiplication over addition**:
$$A \cdot (B + C) = A \cdot B + A \cdot C$$

When multiplying two binomials $(a + b)(c + d)$, the mnemonic **FOIL** ensures every term is multiplied:
* **F**irst: $a \cdot c$
* **O**uter: $a \cdot d$
* **I**nner: $b \cdot c$
* **L**ast: $b \cdot d$

$$(a + b)(c + d) = ac + ad + bc + bd$$

#### Example:
$$(2x + 3)(4x - 5) = (2x \cdot 4x) + (2x \cdot -5) + (3 \cdot 4x) + (3 \cdot -5)$$
$$= 8x^2 - 10x + 12x - 15 = \mathbf{8x^2 + 2x - 15}$$

---

### 5.2 Extended Distributive Expansion & The Box / Grid (Area) Method
When multiplying polynomials with 3 or more terms, the **Grid / Box Method** visualizes polynomial multiplication as an area calculation, preventing omitted terms or sign errors.

#### Benchmark Problem:
Multiply $P(x) = 2x^2 - 3x + 4$ by $Q(x) = 3x^2 + x - 2$.

Construct a $3 \times 3$ grid:
```
                 2x^2         -3x          +4
            +------------+------------+------------+
     3x^2   |   6x^4     |   -9x^3    |   12x^2    |
            +------------+------------+------------+
      +x    |   2x^3     |   -3x^2    |    4x      |
            +------------+------------+------------+
      -2    |  -4x^2     |    6x      |    -8      |
            +------------+------------+------------+
```

Collect terms along the diagonals (grouping by matching powers):
* **$x^4$ term:** $6x^4$
* **$x^3$ terms:** $-9x^3 + 2x^3 = -7x^3$
* **$x^2$ terms:** $12x^2 - 3x^2 - 4x^2 = +5x^2$
* **$x^1$ terms:** $4x + 6x = +10x$
* **Constant term:** $-8$

$$\mathbf{P(x) \cdot Q(x) = 6x^4 - 7x^3 + 5x^2 + 10x - 8}$$

---

### 5.3 The Product Degree Theorem: $\deg(P \cdot Q) = \deg P + \deg Q$
When two polynomials are multiplied, their leading terms multiply:
$$\text{Leading term of } P = a_n x^n \quad (\deg P = n)$$
$$\text{Leading term of } Q = b_m x^m \quad (\deg Q = m)$$
$$\text{Leading term of } (P \cdot Q) = (a_n \cdot b_m) x^{n + m}$$
Since $a_n \ne 0$ and $b_m \ne 0$, their product $a_n b_m \ne 0$ (in any integral domain like $\mathbb{R}$ or $\mathbb{C}$). 

$$\boxed{\deg(P(x) \cdot Q(x)) = \deg(P(x)) + \deg(Q(x))}$$

#### Critical Consequences:
1. **Multiplication NEVER causes degree collapse** (unlike addition/subtraction). Degrees always add up!
2. If $\deg P = 3$ and $\deg Q = 4$, then $\deg(P \cdot Q) = 3 + 4 = \mathbf{7}$.
3. For powers of a polynomial: $\deg(P(x)^k) = k \cdot \deg(P(x))$.
   * Example: If $P(x) = 2x^3 - 1$, then $\deg(P(x)^4) = 4 \times 3 = \mathbf{12}$.

---

### 5.4 Convolution Formula for Coefficients of Product Polynomials
If $P(x) = \sum_{i=0}^n a_i x^i$ and $Q(x) = \sum_{j=0}^m b_j x^j$, the coefficient $c_k$ of $x^k$ in the product $P(x)Q(x) = \sum_{k=0}^{n+m} c_k x^k$ is given by the discrete convolution:

$$\boxed{c_k = \sum_{i=0}^k a_i b_{k-i} = a_0 b_k + a_1 b_{k-1} + a_2 b_{k-2} + \dots + a_k b_0}$$

This discrete convolution formula is the exact same mathematical operation powering Convolutional Neural Networks (CNNs) and digital signal filtering in modern data science!

---

### 5.5 Essential Algebraic Identities
These standard identities must be instantly recognizable for fast polynomial factoring and manipulation:
1. **Difference of Two Squares:** $a^2 - b^2 = (a - b)(a + b)$
2. **Perfect Square Binomials:** $(a \pm b)^2 = a^2 \pm 2ab + b^2$
3. **Difference of Two Cubes:** $a^3 - b^3 = (a - b)(a^2 + ab + b^2)$
4. **Sum of Two Cubes:** $a^3 + b^3 = (a + b)(a^2 - ab + b^2)$
5. **Cube of a Binomial:** $(a \pm b)^3 = a^3 \pm 3a^2 b + 3ab^2 \pm b^3$
6. **Square of a Trinomial:** $(a + b + c)^2 = a^2 + b^2 + c^2 + 2ab + 2bc + 2ca$

---

## W4_L5 & W4_L6: Polynomial Division Algorithm, Long Division & Synthetic Division

While polynomials are closed under addition, subtraction, and multiplication, **they are NOT closed under division**. Dividing two polynomials often results in a non-polynomial fraction with a remainder.

### 6.1 The Division Algorithm for Polynomials: $P(x) = D(x)Q(x) + R(x)$
The division algorithm for polynomials directly mirrors the Euclidean division algorithm for integers ($m = qn + r$):

Let $P(x)$ (the **Dividend**) and $D(x)$ (the **Divisor**) be polynomials in $\mathbb{R}[x]$, with $D(x) \ne 0$.  
Then there exist **unique** polynomials $Q(x)$ (the **Quotient**) and $R(x)$ (the **Remainder**) such that:

$$\boxed{P(x) = D(x) \cdot Q(x) + R(x)}$$

or equivalently:
$$\frac{P(x)}{D(x)} = Q(x) + \frac{R(x)}{D(x)}$$

---

### 6.2 Strict Remainder Degree Constraint: $\deg R(x) < \deg D(x)$
Just as integer remainder $r$ must satisfy $0 \le r < \text{divisor}$, the polynomial remainder $R(x)$ must satisfy:

$$\boxed{\deg(R(x)) < \deg(D(x)) \quad \text{or} \quad R(x) \equiv 0}$$

#### What this implies for different divisors:
* If divisor $D(x)$ is **linear** ($\deg D = 1$, e.g., $x - c$):
  $$\deg R < 1 \implies \deg R = 0 \implies \mathbf{R(x) = r} \text{ (a constant number!)}$$
* If divisor $D(x)$ is **quadratic** ($\deg D = 2$, e.g., $ax^2 + bx + c$):
  $$\deg R < 2 \implies \deg R \le 1 \implies \mathbf{R(x) = Ax + B} \text{ (at most linear)}$$
* If divisor $D(x)$ is **cubic** ($\deg D = 3$):
  $$\deg R < 3 \implies \deg R \le 2 \implies \mathbf{R(x) = Ax^2 + Bx + C} \text{ (at most quadratic)}$$

If $R(x) \equiv 0$, we say that $D(x)$ **divides $P(x)$ completely** (or $D(x)$ is a factor of $P(x)$).

---

### 6.3 Step-by-Step Polynomial Long Division (Fully Worked Benchmarks)

#### Benchmark Problem:
Divide $P(x) = 6x^3 - 19x^2 + 16x - 4$ by $D(x) = x - 2$.

```
                        6x^2  -  7x  +  2    <--- Quotient Q(x)
               +-----------------------------
       x - 2   |  6x^3 - 19x^2 + 16x -  4    <--- Dividend P(x)
               - (6x^3 - 12x^2)
               -----------------
                         -7x^2 + 16x
                       - (-7x^2 + 14x)
                       ---------------
                                   2x -  4
                                 - (2x -  4)
                                 -----------
                                         0   <--- Remainder R(x)
```

#### Step-by-Step Execution:
1. **Divide first terms:** $\frac{6x^3}{x} = 6x^2$. Put $6x^2$ in the quotient.
2. **Multiply:** $6x^2 \cdot (x - 2) = 6x^3 - 12x^2$.
3. **Subtract:** $(6x^3 - 19x^2) - (6x^3 - 12x^2) = -7x^2$. Bring down $+16x$.
4. **Divide first terms:** $\frac{-7x^2}{x} = -7x$. Put $-7x$ in the quotient.
5. **Multiply:** $-7x \cdot (x - 2) = -7x^2 + 14x$.
6. **Subtract:** $(-7x^2 + 16x) - (-7x^2 + 14x) = 2x$. Bring down $-4$.
7. **Divide first terms:** $\frac{2x}{x} = 2$. Put $+2$ in the quotient.
8. **Multiply:** $2 \cdot (x - 2) = 2x - 4$.
9. **Subtract:** $(2x - 4) - (2x - 4) = 0$.
* Result: $Q(x) = 6x^2 - 7x + 2$, Remainder $R(x) = 0$.
* Thus, $(x - 2)$ is an exact factor of $6x^3 - 19x^2 + 16x - 4$!

---

### 6.4 Synthetic Division (Horner's Method / Ruffini's Rule) for Linear Divisors $(x - c)$
When dividing any polynomial by a **monic linear factor** of the form $\mathbf{x - c}$, **Synthetic Division** avoids writing variables, executing the entire division through simple additions and multiplications.

#### Rules for Synthetic Division:
1. Divisor must be in the form $x - c$. If dividing by $x + 3$, then $c = -3$. If dividing by $x - 2$, then $c = +2$.
2. Write down $c$ in a left box.
3. Write down all coefficients of $P(x)$ in descending order. **Insert $0$ for any missing power of $x$!**
4. Bring down the leading coefficient.
5. Multiply that number by $c$, place it under the next coefficient, and **add**.
6. Repeat until the end. The final number is the Remainder $R$; the preceding numbers are the coefficients of the Quotient $Q(x)$ (whose degree is $\deg P - 1$).

#### Example:
Divide $P(x) = 2x^4 - 5x^3 + 0x^2 - 4x + 7$ by $(x - 3) \implies c = 3$.

```
    3 |   2   -5    0   -4    7
      |        6    3    9   15
      +------------------------
          2    1    3    5 | 22  <--- Remainder
          ^    ^    ^    ^
        2x^3 + x^2+3x +  5  <--- Quotient Q(x)
```
* **Quotient:** $Q(x) = 2x^3 + x^2 + 3x + 5$
* **Remainder:** $R = 22$
* Verification via Division Algorithm: $P(x) = (x - 3)(2x^3 + x^2 + 3x + 5) + 22$.

---

### 6.5 The Remainder Theorem: Derivation, Proof & Direct Evaluation ($P(c) = R$)

> **The Remainder Theorem:**  
> If a polynomial $P(x)$ is divided by a linear divisor $(x - c)$, the resulting remainder is the constant value obtained by substituting $x = c$ directly into $P(x)$:
> 
> $$\boxed{R = P(c)}$$

#### Formal Proof:
1. By the Division Algorithm:
   $$P(x) = (x - c) \cdot Q(x) + R(x)$$
2. Since the divisor $(x - c)$ has degree $1$, the remainder $R(x)$ must have degree $< 1$.
   Therefore, $R(x)$ is a constant scalar $R \in \mathbb{R}$:
   $$P(x) = (x - c) \cdot Q(x) + R$$
3. This equation holds identically for **all** real values of $x$. Substitute $x = c$:
   $$P(c) = (c - c) \cdot Q(c) + R$$
   $$P(c) = 0 \cdot Q(c) + R$$
   $$P(c) = 0 + R \implies \mathbf{R = P(c)}$$
   *(Q.E.D.)*

#### Practical Utility:
If an exam question asks: *"Find the remainder when $P(x) = 3x^{100} - 5x^{67} + 4x^3 - 8$ is divided by $(x - 1)$"*, **do NOT perform long division!**  
Simply evaluate $P(1)$:
$$R = P(1) = 3(1)^{100} - 5(1)^{67} + 4(1)^3 - 8 = 3 - 5 + 4 - 8 = \mathbf{-6}$$

---

### 6.6 The Factor Theorem: Proof & Root-Factor Equivalence

> **The Factor Theorem:**  
> A linear polynomial $(x - c)$ is a factor of $P(x)$ if and only if $P(c) = 0$ (i.e., $c$ is a root of $P(x)$).
> 
> $$\boxed{(x - c) \mid P(x) \iff P(c) = 0}$$

#### Bi-directional Proof:
* **Forward Direction ($\implies$):**  
  Suppose $(x - c)$ is a factor of $P(x)$. Then by definition, $P(x) = (x - c) \cdot Q(x)$ with remainder $R = 0$.  
  Substituting $x = c \implies P(c) = (c - c) \cdot Q(c) = 0 \cdot Q(c) = 0$.
* **Reverse Direction ($\impliedby$):**  
  Suppose $P(c) = 0$. By the Remainder Theorem, dividing $P(x)$ by $(x - c)$ yields remainder $R = P(c)$.  
  Since $P(c) = 0$, $R = 0$.  
  Therefore, $P(x) = (x - c) \cdot Q(x) + 0 = (x - c) \cdot Q(x)$, meaning $(x - c)$ divides $P(x)$ evenly.

---

## Applied Problem Tutorials on Polynomial Algebra (W6_T1 – W6_T8)

These tutorials from the course playlist illustrate how polynomial algebra is applied to complex multi-factor business, geometric, and data science problems.

### 7.1 W6_T1: Polynomial Operations, Equating Equations & Resulting Degrees
**Problem:** Let $p(x) = 3x^3 - 2x^2 + 5x - 7$ and $g(x) = -3x^3 + 4x^2 - x + 2$.
1. Find $h(x) = p(x) + g(x)$ and determine $\deg(h)$.
2. Find $k(x) = p(x) - g(x)$ and determine $\deg(k)$.
3. Find $m(x) = p(x) \cdot g(x)$ and determine $\deg(m)$.

**Solution:**
1. $h(x) = (3x^3 - 3x^3) + (-2x^2 + 4x^2) + (5x - x) + (-7 + 2) = \mathbf{2x^2 + 4x - 5}$.
   * The cubic terms cancelled out! Thus, $\deg(h) = \mathbf{2}$.
2. $k(x) = [3 - (-3)]x^3 + [-2 - 4]x^2 + [5 - (-1)]x + [-7 - 2] = \mathbf{6x^3 - 6x^2 + 6x - 9}$.
   * The cubic terms did not cancel: $\deg(k) = \mathbf{3}$.
3. By the Product Degree Theorem: $\deg(m) = \deg(p) + \deg(g) = 3 + 3 = \mathbf{6}$.

---

### 7.2 W6_T2: Determining Unknown Coefficients ($k$) via Remainder Matching
**Problem:** The polynomial $P(x) = 2x^3 + kx^2 - 5x + 6$ leaves a remainder of $R = 12$ when divided by $(x - 2)$. Find the value of $k$.

**Solution:**
1. By the Remainder Theorem, $R = P(2)$.
2. Substitute $x = 2$ into $P(x)$:
   $$P(2) = 2(2)^3 + k(2)^2 - 5(2) + 6 = 2(8) + 4k - 10 + 6 = 16 + 4k - 4 = 4k + 12$$
3. Equate to the given remainder:
   $$4k + 12 = 12 \implies 4k = 0 \implies \mathbf{k = 0}$$

---

### 7.3 W6_T3: Higher-Order Factorization & Root Finding
**Problem:** Factorize $P(x) = x^3 - 6x^2 + 11x - 6$ completely.

**Solution:**
1. **Rational Root Test:** Potential rational roots are factors of constant term $-6$: $\pm 1, \pm 2, \pm 3, \pm 6$.
2. Test $x = 1$:
   $$P(1) = (1)^3 - 6(1)^2 + 11(1) - 6 = 1 - 6 + 11 - 6 = 0$$
   Since $P(1) = 0$, by the Factor Theorem, $(x - 1)$ is a factor!
3. Synthetic division of $P(x)$ by $(x - 1)$:
   ```
       1 |   1   -6   11   -6
         |        1   -5    6
         +-------------------
             1   -5    6 |  0
   ```
   Depressed quotient quadratic: $Q(x) = x^2 - 5x + 6$.
4. Factor the quadratic:
   $$x^2 - 5x + 6 = (x - 2)(x - 3)$$
5. Completely factored form:
   $$\mathbf{P(x) = (x - 1)(x - 2)(x - 3)}$$
   * Roots: $x = 1, 2, 3$.

---

### 7.4 W6_T4: Nested Operations, Compositions & Compound Degree Bounds
**Problem:** Let $f(x)$ be a polynomial of degree $4$ and $g(x)$ be a polynomial of degree $3$.
Determine the degree of:
1. $A(x) = [f(x)]^2 \cdot [g(x)]^3$
2. $B(x) = f(g(x))$ (Composite function)
3. $C(x) = \frac{f(x)^3}{g(x)^2}$ (assuming exact divisibility)

**Solution:**
1. $\deg(A) = \deg(f^2) + \deg(g^3) = 2 \cdot \deg(f) + 3 \cdot \deg(g) = 2(4) + 3(3) = 8 + 9 = \mathbf{17}$.
2. In composite functions $f(g(x))$, the highest power term is $a_4 [b_3 x^3]^4 = a_4 b_3^4 x^{12}$.
   $$\boxed{\deg(f \circ g) = \deg(f) \cdot \deg(g)}$$
   $\deg(B) = 4 \times 3 = \mathbf{12}$.
3. $\deg(C) = \deg(f^3) - \deg(g^2) = 3(4) - 2(3) = 12 - 6 = \mathbf{6}$.

---

### 7.5 W6_T5: Volume-Based Geometry Problem (Conservation of Volume in Box Fabrication)
**Problem:** A manufacturing plant melts down an inventory of raw metal sheets whose total volume is given by the polynomial $V_{\text{raw}}(x) = 12x^3 + 28x^2 + 16x$ cm$^3$. They cast this liquid metal into small rectangular component boxes, each having dimensions $(x + 1)$ cm, $(2x + 4)$ cm, and $2x$ cm. Assuming zero material loss during casting, find the polynomial expression $N(x)$ representing the total number of boxes produced.

**Solution:**
1. Calculate the volume of a single manufactured box:
   $$V_{\text{box}}(x) = \text{length} \times \text{width} \times \text{height} = 2x \cdot (x + 1) \cdot (2x + 4)$$
   $$= (2x^2 + 2x)(2x + 4) = 4x^3 + 8x^2 + 4x^2 + 8x = 4x^3 + 12x^2 + 8x$$
2. The number of boxes produced is the quotient of total raw volume divided by single-box volume:
   $$N(x) = \frac{V_{\text{raw}}(x)}{V_{\text{box}}(x)} = \frac{12x^3 + 28x^2 + 16x}{4x^3 + 12x^2 + 8x}$$
3. Factor out common factors from numerator and denominator:
   * Numerator: $4x(3x^2 + 7x + 4) = 4x(3x + 4)(x + 1)$
   * Denominator: $4x(x^2 + 3x + 2) = 4x(x + 2)(x + 1)$
4. Simplify:
   $$N(x) = \frac{4x(3x + 4)(x + 1)}{4x(x + 2)(x + 1)} = \mathbf{\frac{3x + 4}{x + 2}}$$
   * When $x$ is scaled, this rational function gives the exact packaging count!

---

### 7.6 W6_T6: Corporate Profit Modeling (Revenue Minus Multi-Component Costs)
**Problem:** A consumer electronics firm models its financial metrics as polynomials in $x$ (in thousands of units produced):
* Total Revenue: $R(x) = -0.05 x^3 + 6x^2 + 50x$
* Production Material Cost: $C_m(x) = 2x^2 + 20x + 15$
* Transportation & Logistics Cost: $C_t(x) = 0.5x^2 + 10x + 5$
* Overhead / Regulatory Compliance Cost: $C_o(x) = 5x + 10$
Find the firm's net profit polynomial $P(x)$, its degree, and the fixed startup loss when production is zero ($x = 0$).

**Solution:**
1. Total Cost $C_{\text{total}}(x)$ is the sum of all three cost polynomials:
   $$C_{\text{total}}(x) = C_m(x) + C_t(x) + C_o(x)$$
   $$= (2x^2 + 0.5x^2) + (20x + 10x + 5x) + (15 + 5 + 10) = 2.5x^2 + 35x + 30$$
2. Profit polynomial $P(x) = R(x) - C_{\text{total}}(x)$:
   $$P(x) = (-0.05x^3 + 6x^2 + 50x) - (2.5x^2 + 35x + 30)$$
   $$= -0.05x^3 + (6 - 2.5)x^2 + (50 - 35)x - 30$$
   $$\mathbf{P(x) = -0.05x^3 + 3.5x^2 + 15x - 30}$$
3. Degree of Profit Polynomial: $\deg(P) = \mathbf{3}$ (Cubic model).
4. At $x = 0$: $P(0) = -30$ (meaning a fixed startup overhead loss of **₹30,000** before any units are sold).

---

### 7.7 W6_T7: Industrial Manufacturing Dual-Process Cost Evaluation
**Problem:** An industrial chemical synthesis has two alternative production lines:
* **Process Alpha:** Base production cost $C_\alpha(x) = 3x^2 + 40x + 100$, with an environmental scrubbing surcharge of $S_\alpha(x) = 5x + 20$.
* **Process Beta:** Base production cost $C_\beta(x) = 2x^2 + 65x + 40$, with an environmental scrubbing surcharge of $S_\beta(x) = 10x + 30$.
Find the operational breakeven threshold $x^*$ where both processes incur identical total costs.

**Solution:**
1. Total Cost for Process Alpha:
   $$T_\alpha(x) = C_\alpha(x) + S_\alpha(x) = (3x^2 + 40x + 100) + (5x + 20) = 3x^2 + 45x + 120$$
2. Total Cost for Process Beta:
   $$T_\beta(x) = C_\beta(x) + S_\beta(x) = (2x^2 + 65x + 40) + (10x + 30) = 2x^2 + 75x + 70$$
3. Equate $T_\alpha(x) = T_\beta(x)$:
   $$3x^2 + 45x + 120 = 2x^2 + 75x + 70$$
   $$x^2 - 30x + 50 = 0$$
4. Solve via the Quadratic Formula:
   $$x = \frac{30 \pm \sqrt{(-30)^2 - 4(1)(50)}}{2} = \frac{30 \pm \sqrt{900 - 200}}{2} = \frac{30 \pm \sqrt{700}}{2} = 15 \pm 5\sqrt{7}$$
   Since $\sqrt{7} \approx 2.6457 \implies 5\sqrt{7} \approx 13.23$:
   $$x_1 \approx 28.23 \text{ units}, \quad x_2 \approx 1.77 \text{ units}$$
   * Both processes break even at approximately 1.77 units and 28.23 units of throughput!

---

### 7.8 W6_T8: Optimal Constant Parameter Fit via Sum of Squared Errors (SSE) Minimization
**Problem (Data Science Machine Learning Bridge):**  
In a regression task, we have three observed experimental data points: $(1, 4)$, $(2, 7)$, and $(3, 11)$. We propose modeling the data using a polynomial model with a fixed quadratic trend and an adjustable baseline bias constant $c$:
$$\hat{y}(x) = x^2 + c$$
Find the optimal constant $c^*$ that minimizes the **Sum of Squared Errors (SSE)**:
$$\text{SSE}(c) = \sum_{i=1}^3 (y_i - \hat{y}_i)^2$$

**Solution:**
1. Evaluate predicted values $\hat{y}_i = x_i^2 + c$:
   * For $x_1 = 1$: $\hat{y}_1 = 1^2 + c = 1 + c$
   * For $x_2 = 2$: $\hat{y}_2 = 2^2 + c = 4 + c$
   * For $x_3 = 3$: $\hat{y}_3 = 3^2 + c = 9 + c$
2. Express individual residuals $e_i = y_i - \hat{y}_i$:
   * $e_1 = 4 - (1 + c) = 3 - c$
   * $e_2 = 7 - (4 + c) = 3 - c$
   * $e_3 = 11 - (9 + c) = 2 - c$
3. Construct the SSE loss function as a function of $c$:
   $$\text{SSE}(c) = (3 - c)^2 + (3 - c)^2 + (2 - c)^2$$
   $$= (9 - 6c + c^2) + (9 - 6c + c^2) + (4 - 4c + c^2)$$
   $$\text{SSE}(c) = 3c^2 - 16c + 22$$
4. Notice that $\text{SSE}(c)$ is a **quadratic function** in $c$ with $a = 3 > 0$! Its minimum occurs at the vertex:
   $$c^* = -\frac{b}{2a} = -\frac{-16}{2(3)} = \frac{16}{6} = \mathbf{\frac{8}{3} \approx 2.67}$$
5. Minimum SSE achieved:
   $$\text{SSE}\left(\frac{8}{3}\right) = 3\left(\frac{64}{9}\right) - 16\left(\frac{8}{3}\right) + 22 = \frac{64}{3} - \frac{128}{3} + \frac{66}{3} = \mathbf{\frac{2}{3} \approx 0.67}$$
   * *Data Science Insight:* Finding optimal parameters in linear and polynomial regression reduces directly to finding the minimum of a quadratic SSE loss curve!

---
## W4_L7: Graphs of Polynomials — Identification, Smoothness & Continuity

Now we transition to the second half of Week 4: **The Geometry and Graphs of Polynomial Functions**.

### 8.1 The Two Geometric Pillars: Continuity and Smoothness
Every polynomial function $P: \mathbb{R} \to \mathbb{R}$ possesses two sacred geometric properties that set them apart from all other mathematical functions:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 280" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w4-axis-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.6"/>
    </marker>
  </defs>

  <!-- Left Panel: Valid Polynomial (Smooth & Continuous) -->
  <rect x="10" y="10" width="345" height="260" rx="10" fill="#34d399" fill-opacity="0.05" stroke="#34d399" stroke-width="1.5"/>
  <text x="182" y="34" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">Continuous &amp; Smooth (Valid Polynomial)</text>
  <!-- Axes -->
  <line x1="35" y1="140" x2="330" y2="140" stroke="currentColor" stroke-width="1.2" opacity="0.5" marker-end="url(#w4-axis-arr)"/>
  <line x1="70" y1="230" x2="70" y2="55" stroke="currentColor" stroke-width="1.2" opacity="0.5" marker-end="url(#w4-axis-arr)"/>
  <text x="335" y="144" fill="currentColor" opacity="0.7" font-size="11">X</text>
  <text x="70" y="48" fill="currentColor" opacity="0.7" font-size="11" text-anchor="middle">Y</text>
  <!-- Smooth Curve -->
  <path d="M 45 190 C 80 190, 110 70, 160 80 C 210 90, 230 210, 280 200 C 305 195, 320 120, 325 80" fill="none" stroke="#34d399" stroke-width="2.5"/>
  <text x="182" y="252" fill="#94a3b8" font-size="11" text-anchor="middle">Smooth Curves • No Breaks • No Sharp Corners</text>

  <!-- Right Panel: Invalid Polynomial -->
  <rect x="385" y="10" width="345" height="260" rx="10" fill="#f43f5e" fill-opacity="0.05" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="557" y="34" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">NOT a Polynomial (Fails Criteria)</text>
  <!-- Axes -->
  <line x1="410" y1="140" x2="705" y2="140" stroke="currentColor" stroke-width="1.2" opacity="0.5" marker-end="url(#w4-axis-arr)"/>
  <line x1="445" y1="230" x2="445" y2="55" stroke="currentColor" stroke-width="1.2" opacity="0.5" marker-end="url(#w4-axis-arr)"/>
  <text x="710" y="144" fill="currentColor" opacity="0.7" font-size="11">X</text>
  <text x="445" y="48" fill="currentColor" opacity="0.7" font-size="11" text-anchor="middle">Y</text>
  <!-- Broken Curve with Sharp Cusp & Hole/Jump -->
  <path d="M 425 210 L 515 90 L 545 150" fill="none" stroke="#f43f5e" stroke-width="2.5"/>
  <!-- Sharp Cusp Callout -->
  <circle cx="515" cy="90" r="4" fill="#f43f5e"/>
  <text x="522" y="82" fill="#f43f5e" font-size="10" font-weight="600">Sharp Cusp</text>
  <!-- Jump / Hole -->
  <circle cx="585" cy="150" r="4" fill="none" stroke="#f43f5e" stroke-width="2"/>
  <circle cx="585" cy="100" r="4" fill="#f43f5e"/>
  <line x1="585" y1="100" x2="680" y2="70" stroke="#f43f5e" stroke-width="2.5"/>
  <text x="592" y="138" fill="#f43f5e" font-size="10" font-weight="600">Jump Discontinuity</text>
  <text x="557" y="252" fill="#94a3b8" font-size="11" text-anchor="middle">Cusps / Discontinuities Violate Polynomial Rules</text>
</svg>
</div>

1. **Continuity Everywhere ($\mathbb{R}$):**
   * A polynomial has **no breaks, no jumps, and no holes**.
   * You can trace the entire graph from $x = -\infty$ to $x = +\infty$ without ever lifting your pencil from the paper.
   * Formally: $\lim_{x \to c} P(x) = P(c)$ for every real number $c$.
2. **Smoothness Everywhere ($\mathbb{R}$):**
   * A polynomial graph has **no sharp corners, no kinks, and no cusps**.
   * The curve turns gradually and smoothly at all times.
   * Formally: Polynomials are infinitely differentiable ($P \in C^\infty(\mathbb{R})$); derivatives of all orders exist and are continuous.

---

### 8.2 Disallowed Behaviors: Why Polynomials Cannot Have Holes, Asymptotes, or Cusps
When examining a mystery graph in an IIT Madras exam:
* **If it has a vertical asymptote** (like $\frac{1}{x}$) $\implies$ **NOT a polynomial**.
* **If it has a horizontal asymptote** (like $\frac{1}{1 + e^{-x}}$ or $\frac{x}{x^2+1}$) $\implies$ **NOT a polynomial** (polynomials grow to $\pm\infty$ as $x \to \pm\infty$, except constant polynomials).
* **If it has a sharp corner / V-shape** (like $|x|$) $\implies$ **NOT a polynomial**.
* **If it has a jump or removable hole** $\implies$ **NOT a polynomial**.

---

### 8.3 Domain and Range of Polynomial Functions
* **Domain:** The natural domain of every polynomial function is **all real numbers**:
  $$\text{Domain}(P) = (-\infty, \infty) = \mathbb{R}$$
* **Range:**
  * **For Odd Degree Polynomials ($n = 1, 3, 5, \dots$):**
    Because one end goes to $+\infty$ and the other end goes to $-\infty$, the curve spans the entire vertical axis:
    $$\boxed{\text{Range} = (-\infty, \infty) = \mathbb{R}}$$
  * **For Even Degree Polynomials ($n = 2, 4, 6, \dots$):**
    Because both ends go in the same direction, the function has either a global minimum (if $a_n > 0$) or a global maximum (if $a_n < 0$):
    $$\text{Range} = [y_{\min}, \infty) \quad \text{if } a_n > 0$$
    $$\text{Range} = (-\infty, y_{\max}] \quad \text{if } a_n < 0$$

---

### 8.4 The $Y$-Intercept: Baseline Point $(0, P(0)) = (0, a_0)$
The graph of every polynomial intersects the vertical $Y$-axis at exactly **one point**:
Set $x = 0$:
$$P(0) = a_n(0)^n + a_{n-1}(0)^{n-1} + \dots + a_1(0) + a_0 = a_0$$

$$\boxed{Y\text{-Intercept} = (0, a_0)}$$

The constant term of a polynomial is literally its $Y$-intercept!

---

## Lec 4.8, Lec 4.9 & W4_L8: Zeros of Polynomials & Multiplicity Behaviors

### 9.1 Roots, Zeros, and $X$-Intercepts
These three terms describe the exact same mathematical phenomenon from three slightly different perspectives:
1. **Zero:** A number $c$ is a zero of the *function* $P(x)$ if $P(c) = 0$.
2. **Root:** The number $c$ is a root of the *equation* $P(x) = 0$.
3. **$X$-Intercept:** The coordinate point $(c, 0)$ where the *graph* $y = P(x)$ touches or crosses the horizontal $X$-axis.

---

### 9.2 Fundamental Theorem of Algebra & Upper Bound on Real Roots
* **Fundamental Theorem of Algebra (Gauss):** Every non-zero polynomial $P(x) \in \mathbb{C}[x]$ of degree $n \ge 1$ has **exactly $n$ complex roots** (counting multiplicities).
* **Consequence for Real Polynomials:** A polynomial of degree $n$ with real coefficients can have **at most $n$ distinct real roots**:
  $$\text{Number of Real Zeros} \le n$$
* An odd-degree polynomial with real coefficients must have **at least one real root** (since complex roots always occur in conjugate pairs $a \pm bi$).

---

### 9.3 Concept of Multiplicity: Linear Factors $(x - c)^m$
When a polynomial is completely factored over $\mathbb{R}$ into linear and irreducible quadratic factors:
$$P(x) = a_n (x - c_1)^{m_1} (x - c_2)^{m_2} \dots (x - c_k)^{m_k}$$
The exponent $m_i$ associated with the linear factor $(x - c_i)$ is called the **multiplicity** of the zero $c_i$.

* The sum of all multiplicities equals the degree of the polynomial: $\sum m_i = n$.

---

### 9.4 Geometric Behavior at $X$-Intercepts: Crossing vs Bouncing vs Inflection
The multiplicity $m$ of a root $c$ completely dictates how the graph interacts with the $X$-axis at $(c, 0)$:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 270" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w4-mult-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.6"/>
    </marker>
  </defs>

  <!-- Panel 1: Multiplicity 1 -->
  <rect x="10" y="10" width="230" height="250" rx="8" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="125" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Multiplicity 1</text>
  <text x="125" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">Linear Pass-Through</text>
  <line x1="25" y1="140" x2="225" y2="140" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w4-mult-arr)"/>
  <line x1="50" y1="210" x2="50" y2="70" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w4-mult-arr)"/>
  <path d="M 65 200 L 185 80" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <circle cx="125" cy="140" r="4.5" fill="#38bdf8"/>
  <text x="125" y="160" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">(c, 0)</text>
  <text x="125" y="228" fill="currentColor" font-size="11" text-anchor="middle">Crosses Directly</text>
  <text x="125" y="244" fill="#34d399" font-size="10" text-anchor="middle">Sign Change: − to +</text>

  <!-- Panel 2: Even Multiplicity m=2 -->
  <rect x="265" y="10" width="230" height="250" rx="8" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="380" y="32" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">Even Multiplicity (m = 2)</text>
  <text x="380" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">Tangent Bounce / Turn</text>
  <line x1="280" y1="140" x2="480" y2="140" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w4-mult-arr)"/>
  <line x1="305" y1="210" x2="305" y2="70" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w4-mult-arr)"/>
  <path d="M 320 80 Q 380 140, 440 80" fill="none" stroke="#fbbf24" stroke-width="2.5"/>
  <circle cx="380" cy="140" r="4.5" fill="#fbbf24"/>
  <text x="380" y="160" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">(c, 0)</text>
  <text x="380" y="228" fill="currentColor" font-size="11" text-anchor="middle">Touches &amp; Bounces</text>
  <text x="380" y="244" fill="#fbbf24" font-size="10" text-anchor="middle">No Sign Change: + to +</text>

  <!-- Panel 3: Odd Multiplicity m>=3 -->
  <rect x="520" y="10" width="230" height="250" rx="8" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.5"/>
  <text x="635" y="32" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">Odd Multiplicity (m = 3)</text>
  <text x="635" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">Inflection Pass-Through</text>
  <line x1="535" y1="140" x2="735" y2="140" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w4-mult-arr)"/>
  <line x1="560" y1="210" x2="560" y2="70" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w4-mult-arr)"/>
  <path d="M 575 200 C 615 195, 615 140, 635 140 C 655 140, 655 85, 695 80" fill="none" stroke="#a78bfa" stroke-width="2.5"/>
  <circle cx="635" cy="140" r="4.5" fill="#a78bfa"/>
  <text x="635" y="160" fill="#a78bfa" font-size="11" font-weight="700" text-anchor="middle">(c, 0)</text>
  <text x="635" y="228" fill="currentColor" font-size="11" text-anchor="middle">S-Curves (Inflection)</text>
  <text x="635" y="244" fill="#34d399" font-size="10" text-anchor="middle">Sign Change: − to +</text>
</svg>
</div>

#### Case 1: Multiplicity $m = 1$ (Simple Root / Linear Crossing)
* Factor: $(x - c)^1$.
* Near $x = c$, $P(x) \approx K(x - c)$, which behaves like a straight line.
* **Geometric Behavior:** The graph **cuts directly across the $X$-axis** without flattening.
* **Sign of $P(x)$:** Changes sign (from positive to negative, or vice versa).

#### Case 2: Even Multiplicity $m = 2, 4, 6, \dots$ (Tangent Bounce)
* Factor: $(x - c)^2, (x - c)^4$, etc.
* Near $x = c$, $P(x) \approx K(x - c)^2$, which behaves like a parabola vertex.
* Because $(x - c)^{\text{even}} \ge 0$ for all $x$ near $c$, the sign does not flip!
* **Geometric Behavior:** The graph **touches the $X$-axis tangentially and bounces back** (turns around). It does NOT cross into the opposite half-plane.
* **Sign of $P(x)$:** Preserves sign (stays positive on both sides, or stays negative on both sides).

#### Case 3: Odd Multiplicity $m \ge 3$ (Inflection Saddle Crossing)
* Factor: $(x - c)^3, (x - c)^5$, etc.
* Near $x = c$, $P(x) \approx K(x - c)^3$, which behaves like a cubic curve.
* The slope flattens horizontally at $x = c$, creating an inflection point, but the sign does flip!
* **Geometric Behavior:** The graph **crosses the $X$-axis with a horizontal flattening / saddle curve**.
* **Sign of $P(x)$:** Changes sign.

#### Multiplicity Summary Table:

| Multiplicity ($m$) | Parity | Graph Action at $(c, 0)$ | Sign of $P(x)$ Across Root | Local Shape |
| :---: | :---: | :--- | :---: | :--- |
| **$1$** | Odd | **Crosses cleanly** | Changes | Linear line ($y = x$) |
| **$2$** | Even | **Touches & Bounces** | Does NOT change | Parabola vertex ($y = x^2$) |
| **$3$** | Odd | **Crosses with Inflection** | Changes | Cubic inflection ($y = x^3$) |
| **$4$** | Even | **Touches & Bounces (Flatter)** | Does NOT change | Flat bottom parabola ($y = x^4$) |
| **$m \ge 5$ (odd)** | Odd | **Crosses with Flat Inflection** | Changes | Flat cubic inflection ($y = x^5$) |

---

### 9.5 The Sign Analysis / Wavy Curve Method for Polynomial Inequalities
To determine where a polynomial is positive ($P(x) > 0$) or negative ($P(x) < 0$):
1. Find all real zeros and place them on a number line in ascending order.
2. These zeros partition the real line into open test intervals.
3. Determine the sign of the rightmost interval ($x > \text{largest root}$) using the sign of the leading coefficient $a_n$.
4. Move from right to left across each root:
   * **If the root has ODD multiplicity:** Alternate (flip) the sign ($+ \to -$ or $- \to +$).
   * **If the root has EVEN multiplicity:** Keep the sign identical (no flip).

---

## W4_L9: Graphs of Polynomials — End Behavior & The Leading Term Test

### 10.1 Asymptotic Dominance of the Leading Term as $|x| \to \infty$
Consider a general polynomial:
$$P(x) = a_n x^n + a_{n-1} x^{n-1} + \dots + a_1 x + a_0$$
Factor out the leading term $a_n x^n$:
$$P(x) = a_n x^n \left( 1 + \frac{a_{n-1}}{a_n x} + \frac{a_{n-2}}{a_n x^2} + \dots + \frac{a_0}{a_n x^n} \right)$$
As $x \to \infty$ or $x \to -\infty$, every fractional term $\frac{1}{x^k} \to 0$. Therefore:

$$\boxed{\lim_{|x| \to \infty} P(x) = \lim_{|x| \to \infty} a_n x^n}$$

> **The Leading Term Test:**  
> For extremely large values of $x$ (far to the left or far to the right on the coordinate plane), the graph of a polynomial mimics the simple monomial curve $y = a_n x^n$. All lower-degree terms become completely negligible!

---

### 10.2 The Four Canonical End Behavior Regimes
The end behavior of any polynomial is completely determined by two simple binary checks:
1. Is the degree $n$ **EVEN** or **ODD**?
2. Is the leading coefficient $a_n$ **POSITIVE ($> 0$)** or **NEGATIVE ($< 0$)**?

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 330" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w4-reg-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.5"/>
    </marker>
  </defs>

  <!-- Top Title -->
  <text x="380" y="24" fill="#38bdf8" font-size="14" font-weight="700" text-anchor="middle">THE 4 END BEHAVIOR REGIMES (LEADING TERM TEST)</text>

  <!-- Box 1: Even Degree, a_n > 0 -->
  <rect x="15" y="40" width="350" height="130" rx="8" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.5"/>
  <text x="30" y="62" fill="#34d399" font-size="12" font-weight="700">Even Degree (n even) • aₙ &gt; 0</text>
  <text x="30" y="80" fill="currentColor" font-size="13" font-weight="600">"UP &amp; UP"</text>
  <line x1="200" y1="105" x2="340" y2="105" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-reg-arr)"/>
  <line x1="270" y1="155" x2="270" y2="55" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-reg-arr)"/>
  <path d="M 225 70 Q 270 145, 315 70" fill="none" stroke="#34d399" stroke-width="2.5"/>
  <text x="30" y="115" fill="#94a3b8" font-size="11">x → −∞, P(x) → +∞</text>
  <text x="30" y="132" fill="#94a3b8" font-size="11">x → +∞, P(x) → +∞</text>
  <text x="30" y="152" fill="#34d399" font-size="10">E.g., f(x) = x², x⁴</text>

  <!-- Box 2: Even Degree, a_n < 0 -->
  <rect x="395" y="40" width="350" height="130" rx="8" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="410" y="62" fill="#f43f5e" font-size="12" font-weight="700">Even Degree (n even) • aₙ &lt; 0</text>
  <text x="410" y="80" fill="currentColor" font-size="13" font-weight="600">"DOWN &amp; DOWN"</text>
  <line x1="580" y1="105" x2="720" y2="105" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-reg-arr)"/>
  <line x1="650" y1="155" x2="650" y2="55" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-reg-arr)"/>
  <path d="M 605 140 Q 650 65, 695 140" fill="none" stroke="#f43f5e" stroke-width="2.5"/>
  <text x="410" y="115" fill="#94a3b8" font-size="11">x → −∞, P(x) → −∞</text>
  <text x="410" y="132" fill="#94a3b8" font-size="11">x → +∞, P(x) → −∞</text>
  <text x="410" y="152" fill="#f43f5e" font-size="10">E.g., f(x) = −x², −x⁴</text>

  <!-- Box 3: Odd Degree, a_n > 0 -->
  <rect x="15" y="185" width="350" height="130" rx="8" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="30" y="207" fill="#38bdf8" font-size="12" font-weight="700">Odd Degree (n odd) • aₙ &gt; 0</text>
  <text x="30" y="225" fill="currentColor" font-size="13" font-weight="600">"DOWN &amp; UP"</text>
  <line x1="200" y1="250" x2="340" y2="250" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-reg-arr)"/>
  <line x1="270" y1="300" x2="270" y2="200" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-reg-arr)"/>
  <path d="M 225 290 Q 270 250, 315 210" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="30" y="260" fill="#94a3b8" font-size="11">x → −∞, P(x) → −∞</text>
  <text x="30" y="277" fill="#94a3b8" font-size="11">x → +∞, P(x) → +∞</text>
  <text x="30" y="297" fill="#38bdf8" font-size="10">E.g., f(x) = x³, x⁵</text>

  <!-- Box 4: Odd Degree, a_n < 0 -->
  <rect x="395" y="185" width="350" height="130" rx="8" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.5"/>
  <text x="410" y="207" fill="#a78bfa" font-size="12" font-weight="700">Odd Degree (n odd) • aₙ &lt; 0</text>
  <text x="410" y="225" fill="currentColor" font-size="13" font-weight="600">"UP &amp; DOWN"</text>
  <line x1="580" y1="250" x2="720" y2="250" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-reg-arr)"/>
  <line x1="650" y1="300" x2="650" y2="200" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-reg-arr)"/>
  <path d="M 605 210 Q 650 250, 695 290" fill="none" stroke="#a78bfa" stroke-width="2.5"/>
  <text x="410" y="260" fill="#94a3b8" font-size="11">x → −∞, P(x) → +∞</text>
  <text x="410" y="277" fill="#94a3b8" font-size="11">x → +∞, P(x) → −∞</text>
  <text x="410" y="297" fill="#a78bfa" font-size="10">E.g., f(x) = −x³, −x⁵</text>
</svg>
</div>

---

### 10.3 Limit Notation for End Behavior: $\lim_{x \to \pm\infty} P(x)$

#### Benchmark Examples:
1. $P(x) = 3x^4 - 5x^2 + 2x - 1$
   * Degree $n = 4$ (even), $a_4 = +3 > 0$.
   * **End Behavior:** Up on left, Up on right ($\uparrow \dots \uparrow$).
   * $\lim_{x \to -\infty} P(x) = +\infty$, $\lim_{x \to \infty} P(x) = +\infty$.

2. $Q(x) = -2x^6 + 100x^3 - 4$
   * Degree $n = 6$ (even), $a_6 = -2 < 0$.
   * **End Behavior:** Down on left, Down on right ($\downarrow \dots \downarrow$).
   * $\lim_{x \to -\infty} Q(x) = -\infty$, $\lim_{x \to \infty} Q(x) = -\infty$.

3. $R(x) = 5x^5 - 2x^4 + 7$
   * Degree $n = 5$ (odd), $a_5 = +5 > 0$.
   * **End Behavior:** Down on left, Up on right ($\swarrow \dots \nearrow$).
   * $\lim_{x \to -\infty} R(x) = -\infty$, $\lim_{x \to \infty} R(x) = +\infty$.

4. $S(x) = -4x^3 + 12x - 9$
   * Degree $n = 3$ (odd), $a_3 = -4 < 0$.
   * **End Behavior:** Up on left, Down on right ($\nwarrow \dots \searrow$).
   * $\lim_{x \to -\infty} S(x) = +\infty$, $\lim_{x \to \infty} S(x) = -\infty$.

---

## W4_L10: Graphs of Polynomials — Turning Points & Degree Constraints

### 11.1 Definition of a Turning Point (Local Maxima & Local Minima)
A **Turning Point** on a graph is a point where the function changes direction from increasing to decreasing (a **local maximum**) or from decreasing to increasing (a **local minimum**).
* At every turning point on a smooth polynomial curve, the instantaneous slope (tangent) is horizontal: $m = 0$.

---

### 11.2 The $(n - 1)$ Turning Point Upper Bound Theorem

> **Theorem:**  
> A polynomial function of degree $n$ can have **at most $n - 1$ turning points**.
> 
> $$\boxed{\text{Number of Turning Points} \le n - 1}$$

#### Calculus Derivation / Intuition:
* The turning points of $P(x)$ occur where the derivative $P'(x) = 0$.
* If $P(x)$ has degree $n$, its derivative $P'(x) = n a_n x^{n-1} + \dots$ is a polynomial of degree $\mathbf{n - 1}$.
* By the Fundamental Theorem of Algebra, a polynomial of degree $n - 1$ can have at most $n - 1$ real roots.
* Therefore, $P(x)$ can have at most $n - 1$ horizontal tangents, meaning at most $n - 1$ turning points!

---

### 11.3 The Parity Rule for Turning Points: Decreasing by Multiples of 2
Does a degree $n$ polynomial *always* have exactly $n - 1$ turning points? **No!**

For example:
* The quadratic $y = x^2$ ($n = 2$) has $2 - 1 = \mathbf{1}$ turning point.
* The cubic $y = x^3 - 3x$ ($n = 3$) has $3 - 1 = \mathbf{2}$ turning points.
* BUT the cubic $y = x^3$ ($n = 3$) is strictly increasing everywhere and has **$0$ turning points**!

> **The Parity Rule:**  
> The number of turning points of a polynomial of degree $n$ has the **opposite parity** to $n$, and must equal $n - 1$ or be less than $n - 1$ by an **even number**:
> 
> $$\text{Turning Points} \in \{(n - 1), (n - 1) - 2, (n - 1) - 4, \dots\} \ge 0$$

* **Even Degree Polynomials ($n$ is even):** Must have an **ODD** number of turning points ($\ge 1$).
  * A degree 4 (quartic) polynomial can have **3 or 1** turning points (never 2, never 0).
  * A degree 6 polynomial can have **5, 3, or 1** turning points.
* **Odd Degree Polynomials ($n$ is odd):** Must have an **EVEN** number of turning points ($\ge 0$).
  * A degree 3 (cubic) polynomial can have **2 or 0** turning points (never 1).
  * A degree 5 (quintic) polynomial can have **4, 2, or 0** turning points.

---

### 11.4 Turning Points vs Points of Inflection
It is critical not to confuse a turning point with an inflection point:
* **Turning Point:** Direction of the function changes (Increasing $\leftrightarrow$ Decreasing). Slope changes sign.
* **Point of Inflection:** Concavity of the function changes (Concave Up $\leftrightarrow$ Concave Down). The function does not necessarily turn! (e.g., at $x = 0$ on $y = x^3$, the graph flattens horizontally but continues increasing).

---

### 11.5 Deducing the Minimum Possible Degree from a Visual Curve
In exams, you will often be shown a curve and asked: *"What is the minimum possible degree of this polynomial?"*

Use two independent constraints:
1. **From Turning Points:** If a graph displays $T$ turning points, then $n - 1 \ge T \implies \mathbf{n \ge T + 1}$.
2. **From End Behavior:**
   * If both ends go in the same direction $\implies n$ must be **EVEN**.
   * If ends go in opposite directions $\implies n$ must be **ODD**.
3. Combine both rules to select the smallest valid integer $n$ satisfying both parity and turning point count!

#### Example:
A graph has $4$ turning points, with the left end pointing DOWN and the right end pointing UP.
* From turning points: $n \ge 4 + 1 = 5$.
* From end behavior (opposite directions): $n$ must be **ODD**.
* Smallest odd integer $\ge 5$ is **$5$**.
* Therefore, the minimum possible degree is **$5$** (a quintic polynomial).

---
## W4_L11: Complete Graphing Algorithm & Polynomial Function Creation

### 12.1 The Master 5-Step Curve Sketching Algorithm
To sketch the graph of any polynomial function $P(x)$ by hand:

<div style="border: 1.5px solid rgba(56,189,248,0.3); border-radius: 12px; padding: 1.4em 1.8em; margin: 1.5em 0; background: rgba(56,189,248,0.03); box-shadow: 0 4px 20px rgba(0,0,0,0.05); font-family: Inter, system-ui, sans-serif;">
  <div style="font-weight: 700; font-size: 1.05em; color: #38bdf8; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 1em; display: flex; align-items: center; gap: 8px;">
    <span>⚡</span> 5-Step Polynomial Graphing Algorithm
  </div>
  <div style="display: flex; flex-direction: column; gap: 10px;">
    <div style="display: flex; align-items: flex-start; gap: 12px; background: rgba(255,255,255,0.03); padding: 10px 14px; border-radius: 8px; border-left: 3px solid #38bdf8;">
      <span style="font-weight: 700; color: #38bdf8; min-width: 60px;">Step 1</span>
      <div><strong>Determine End Behavior:</strong> Use Leading Term Test ($a_n x^n$). Mark corner arrows for $(x 	o \pm\infty)$.</div>
    </div>
    <div style="display: flex; align-items: flex-start; gap: 12px; background: rgba(255,255,255,0.03); padding: 10px 14px; border-radius: 8px; border-left: 3px solid #34d399;">
      <span style="font-weight: 700; color: #34d399; min-width: 60px;">Step 2</span>
      <div><strong>Find &amp; Plot Y-Intercept:</strong> Compute $P(0) = a_0$. Plot the point $(0, a_0)$ on the Y-axis.</div>
    </div>
    <div style="display: flex; align-items: flex-start; gap: 12px; background: rgba(255,255,255,0.03); padding: 10px 14px; border-radius: 8px; border-left: 3px solid #fbbf24;">
      <span style="font-weight: 700; color: #fbbf24; min-width: 60px;">Step 3</span>
      <div><strong>Factorize to Find Real Zeros:</strong> Solve $P(x) = 0$ to get all roots $c_i$ and their multiplicities $m_i$. Mark them on the X-axis.</div>
    </div>
    <div style="display: flex; align-items: flex-start; gap: 12px; background: rgba(255,255,255,0.03); padding: 10px 14px; border-radius: 8px; border-left: 3px solid #a78bfa;">
      <span style="font-weight: 700; color: #a78bfa; min-width: 60px;">Step 4</span>
      <div><strong>Characterize Zero Actions:</strong> $m=1 \implies$ Cross cleanly; Even $m \implies$ Touch &amp; bounce; Odd $m \ge 3 \implies$ S-curve inflection.</div>
    </div>
    <div style="display: flex; align-items: flex-start; gap: 12px; background: rgba(255,255,255,0.03); padding: 10px 14px; border-radius: 8px; border-left: 3px solid #f43f5e;">
      <span style="font-weight: 700; color: #f43f5e; min-width: 60px;">Step 5</span>
      <div><strong>Connect Smoothly:</strong> Draw a continuous, unbroken curve through all points obeying turning point limit (Turning Points $\le n - 1$).</div>
    </div>
  </div>
</div>

---

### 12.2 Constructing Polynomial Equations from Graph Features
To deduce the algebraic formula $P(x)$ given a graph:
1. Identify all $X$-intercepts: $x = r_1, r_2, \dots, r_k$.
2. Inspect the behavior at each intercept to assign minimum multiplicities:
   * Crosses cleanly $\implies (x - r)^1$
   * Bounces $\implies (x - r)^2$
   * Flattens and crosses $\implies (x - r)^3$
3. Write the polynomial in factored form with an unknown leading coefficient $a$:
   $$P(x) = a (x - r_1)^{m_1} (x - r_2)^{m_2} \dots (x - r_k)^{m_k}$$
4. Use one known coordinate point on the curve (usually the $Y$-intercept $(0, y_0)$ or an explicit point $(x^*, y^*)$) to solve for $a$.

---

### 12.3 Determining the Leading Coefficient $a$ Using an Auxiliary Coordinate Point

#### Fully Worked Problem:
The graph of a polynomial function $P(x)$ of degree $4$ has the following properties:
* It touches and bounces off the $X$-axis at $x = -2$.
* It cuts through the $X$-axis cleanly at $x = 1$ and $x = 3$.
* It passes through the $Y$-intercept at $(0, -12)$.
Find the explicit equation of $P(x)$ in standard form.

**Solution:**
1. Formulate factored structure from roots and multiplicities:
   * Root at $x = -2$ with bounce $\implies (x + 2)^2$ (multiplicity 2).
   * Root at $x = 1$ with crossing $\implies (x - 1)^1$ (multiplicity 1).
   * Root at $x = 3$ with crossing $\implies (x - 3)^1$ (multiplicity 1).
   * Sum of multiplicities $= 2 + 1 + 1 = 4$ (matches the given degree 4!).
2. Set up equation:
   $$P(x) = a (x + 2)^2 (x - 1)(x - 3)$$
3. Substitute the $Y$-intercept $(0, -12)$:
   $$-12 = a (0 + 2)^2 (0 - 1)(0 - 3)$$
   $$-12 = a (4)(-1)(-3) = a (12)$$
   $$12a = -12 \implies \mathbf{a = -1}$$
4. Write the factored equation:
   $$P(x) = -1 (x + 2)^2 (x - 1)(x - 3)$$
5. Expand to standard form:
   * $(x + 2)^2 = x^2 + 4x + 4$
   * $(x - 1)(x - 3) = x^2 - 4x + 3$
   * $(x^2 + 4x + 4)(x^2 - 4x + 3) = x^4 - 4x^3 + 3x^2 + 4x^3 - 16x^2 + 12x + 4x^2 - 16x + 12 = x^4 - 9x^2 - 4x + 12$
   * Multiply by $-1$:
   $$\mathbf{P(x) = -x^4 + 9x^2 + 4x - 12}$$
   * Verification: $a_4 = -1 < 0$ and degree 4 (even) $\implies$ both ends point down ($\downarrow \dots \downarrow$), consistent with $P(0) = -12$.

---

## Applied Problem Tutorials on Polynomial Graphs (W7_T1 – W7_T9)

### 13.1 W7_T1: Reading Roots, Multiplicities & Degree Bounds from Visual Curves
**Problem:** A continuous, smooth graph exhibits the following features:
* Passes through $(-4, 0)$ with a saddle inflection.
* Bounces off $(1, 0)$.
* Cuts through $(5, 0)$ directly.
* Both left and right arms point downward ($\downarrow \dots \downarrow$).
Determine:
1. The minimum multiplicities of the zeros.
2. The minimum possible degree of the polynomial.
3. The sign of the leading coefficient.

**Solution:**
1. Multiplicities:
   * At $x = -4$: Inflection crossing $\implies$ minimum multiplicity $m_1 = \mathbf{3}$.
   * At $x = 1$: Tangent bounce $\implies$ minimum multiplicity $m_2 = \mathbf{2}$.
   * At $x = 5$: Direct crossing $\implies$ minimum multiplicity $m_3 = \mathbf{1}$.
2. Sum of minimum multiplicities: $3 + 2 + 1 = 6$.
   * Since both ends point downward, the degree must be **EVEN**.
   * The sum is 6, which is already even.
   * Therefore, the minimum possible degree is $\mathbf{n = 6}$.
3. Because both ends point downward toward $-\infty$, the leading coefficient must be **negative ($a_n < 0$)**.

---

### 13.2 W7_T2: Higher-Degree Level Crossings & Trajectory Intersections
**Problem:** A robotic arm path follows the quartic polynomial trajectory $y(x) = x^4 - 10x^2 + 9$. Find all coordinate points where the arm crosses the horizontal level $y = 0$.

**Solution:**
1. Set $y(x) = 0$:
   $$x^4 - 10x^2 + 9 = 0$$
2. Notice this is quadratic in form! Let $u = x^2$:
   $$u^2 - 10u + 9 = 0$$
   $$(u - 1)(u - 9) = 0 \implies u = 1 \quad \text{or} \quad u = 9$$
3. Substitute back $u = x^2$:
   * $x^2 = 1 \implies x = \pm 1$
   * $x^2 = 9 \implies x = \pm 3$
4. The arm crosses the level line at **four distinct points**:
   $$\mathbf{(-3, 0), (-1, 0), (1, 0), (3, 0)}$$
   * Each root has multiplicity 1, so the path cuts cleanly through each of these points.

---

### 13.3 W7_T3: Factored Intercept Graphing with Sign Analysis
**Problem:** Analyze and sketch the sign chart for $f(x) = -(x + 3)^2 (x - 1)(x - 4)^3$.

**Solution:**
1. **Leading Term & Degree:**
   * Factors: $-(x)^2 \cdot (x)^1 \cdot (x)^3 = -x^6$.
   * Degree $n = 6$ (even), leading coefficient $a_6 = -1 < 0$.
   * End behavior: $\lim_{x \to -\infty} f(x) = -\infty$, $\lim_{x \to \infty} f(x) = -\infty$ ($\downarrow \dots \downarrow$).
2. **Zeros & Multiplicities:**
   * $x = -3$ (multiplicity 2, **even** $\implies$ bounce, no sign change)
   * $x = 1$ (multiplicity 1, **odd** $\implies$ cross, sign flips)
   * $x = 4$ (multiplicity 3, **odd** $\implies$ inflection cross, sign flips)
3. **Sign Chart (Wavy Curve Method):**
   * Interval $(4, \infty)$: Because $a_6 < 0$, $f(x)$ is **NEGATIVE ($-$)**.
   * At $x = 4$: Multiplicity 3 (odd) $\implies$ sign flips to **POSITIVE ($+$)** on $(1, 4)$.
   * At $x = 1$: Multiplicity 1 (odd) $\implies$ sign flips to **NEGATIVE ($-$)** on $(-3, 1)$.
   * At $x = -3$: Multiplicity 2 (even) $\implies$ sign **STAYS NEGATIVE ($-$)** on $(-\infty, -3)$.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 170" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Table Header -->
  <rect x="10" y="10" width="700" height="35" rx="6" fill="#38bdf8" fill-opacity="0.12"/>
  <text x="90" y="32" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">Interval</text>
  <text x="235" y="32" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">(−∞, −3)</text>
  <text x="365" y="32" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">(−3, 1)</text>
  <text x="495" y="32" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">(1, 4)</text>
  <text x="625" y="32" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">(4, +∞)</text>

  <!-- Sign Row -->
  <rect x="10" y="48" width="700" height="35" fill="currentColor" fill-opacity="0.02"/>
  <text x="90" y="70" fill="#94a3b8" font-size="12" font-weight="600" text-anchor="middle">Sign of P(x)</text>
  <text x="235" y="71" fill="#f43f5e" font-size="14" font-weight="700" text-anchor="middle">(−)</text>
  <text x="365" y="71" fill="#f43f5e" font-size="14" font-weight="700" text-anchor="middle">(−)</text>
  <text x="495" y="71" fill="#34d399" font-size="14" font-weight="700" text-anchor="middle">(+)</text>
  <text x="625" y="71" fill="#f43f5e" font-size="14" font-weight="700" text-anchor="middle">(−)</text>

  <!-- Curve Location Row -->
  <rect x="10" y="86" width="700" height="35" fill="currentColor" fill-opacity="0.04"/>
  <text x="90" y="108" fill="#94a3b8" font-size="12" font-weight="600" text-anchor="middle">Curve Location</text>
  <text x="235" y="108" fill="#94a3b8" font-size="12" text-anchor="middle">Below X-axis</text>
  <text x="365" y="108" fill="#94a3b8" font-size="12" text-anchor="middle">Below X-axis</text>
  <text x="495" y="108" fill="#34d399" font-size="12" font-weight="600" text-anchor="middle">Above X-axis</text>
  <text x="625" y="108" fill="#94a3b8" font-size="12" text-anchor="middle">Below X-axis</text>

  <!-- Root Action Row -->
  <rect x="10" y="124" width="700" height="35" rx="6" fill="#a78bfa" fill-opacity="0.08"/>
  <text x="90" y="146" fill="#a78bfa" font-size="12" font-weight="700" text-anchor="middle">Action at Zero</text>
  <text x="300" y="146" fill="#fbbf24" font-size="12" font-weight="600" text-anchor="middle">Bounce at x = −3 (m=2)</text>
  <text x="430" y="146" fill="#38bdf8" font-size="12" font-weight="600" text-anchor="middle">Cross at x = 1 (m=1)</text>
  <text x="560" y="146" fill="#a78bfa" font-size="12" font-weight="600" text-anchor="middle">Inflection at x = 4 (m=3)</text>
</svg>
</div>

---

### 13.4 W7_T4: Kinematics Modeling — Skydiver Height Trajectory Analysis
**Problem:** A skydiver executes a jump where altitude $h(t)$ (in hundreds of meters) over time $t$ (in minutes) during a controlled maneuver is described by the cubic polynomial:
$$h(t) = -t^3 + 6t^2 - 9t + 14 \quad \text{for } t \in [0, 4.5]$$
1. Find the altitude at the start of the recorded maneuver ($t = 0$).
2. Determine the time intervals where the skydiver is descending vs ascending.
3. Find the local minimum altitude and local maximum altitude during the maneuver.

**Solution:**
1. At $t = 0$: $h(0) = 14 \implies \mathbf{1400\text{ meters}}$.
2. Rate of change (derivative / slope function):
   $$m(t) = h'(t) = -3t^2 + 12t - 9$$
   Set slope equal to zero to find turning points:
   $$-3(t^2 - 4t + 3) = 0 \implies -3(t - 1)(t - 3) = 0$$
   Turning points occur at **$t = 1$ minute** and **$t = 3$ minutes**.
3. Evaluate altitude at turning points:
   * At $t = 1$: $h(1) = -(1)^3 + 6(1)^2 - 9(1) + 14 = -1 + 6 - 9 + 14 = \mathbf{10}$ ($1000$ m) $\implies$ **Local Minimum**.
   * At $t = 3$: $h(3) = -(3)^3 + 6(3)^2 - 9(3) + 14 = -27 + 54 - 27 + 14 = \mathbf{14}$ ($1400$ m) $\implies$ **Local Maximum**.
4. Kinematic Motion:
   * On $[0, 1)$: $h'(t) < 0 \implies$ **Descending** (from 1400 m to 1000 m).
   * On $(1, 3)$: $h'(t) > 0 \implies$ **Ascending** (pulls up in thermal, climbs from 1000 m to 1400 m).
   * On $(3, 4.5]$: $h'(t) < 0 \implies$ **Descending** again toward parachute deployment.

---

### 13.5 W7_T5: Biological Signal Modeling — ECG/EKG Polynomial & The Flatline Null Polynomial
**Problem:** In medical signal telemetry, a single heartbeat waveform (the Q-R-S complex) is fitted using a polynomial $V(t)$.
1. The heartbeat signal displays 4 distinct turning points (a small dip Q, a high spike R, a deep drop S, and a recovery wave T). What is the minimum degree of the polynomial required to model this waveform?
2. If the heart flatlines (cardiac arrest), the telemetry voltage $V(t) = 0$ for all $t$. What is the mathematical classification and degree of this signal?

**Solution:**
1. A polynomial with $T$ turning points requires degree $n \ge T + 1$:
   $$T = 4 \implies n \ge 4 + 1 = 5$$
   Furthermore, an ECG baseline begins near 0 and ends near 0 with identical baseline returns. For a localized wave returning to baseline, an even degree ($n = 6$) is typically deployed in medical DSP. Thus, the minimum theoretical degree is **$5$** (or **$6$** for identical baseline returns).
2. A flatline signal $V(t) \equiv 0$ is the **Zero Polynomial**. Its degree is formally **$-\infty$ (or Undefined)**.

---

### 13.6 W7_T6: Quartic Corporate Profit Curve & Identifying "Golden Months"
**Problem:** A seasonal agro-business calculates its monthly net operating profit $P(m)$ (in lakhs ₹) across a 12-month calendar ($m \in [1, 12]$) via the quartic function:
$$P(m) = -(m - 2)(m - 5)(m - 8)(m - 11)$$
A month is designated as a **"Golden Month"** if the business turns a strictly positive operating profit ($P(m) > 0$). Identify all the Golden Months of the year.

**Solution:**
1. The zeros of the profit polynomial occur at $m = 2, 5, 8, 11$.
2. The leading term is $-1 \cdot m \cdot m \cdot m \cdot m = -m^4$.
   * Leading coefficient is **negative ($-1$)**.
3. Use the Sign Analysis / Wavy Curve Method:
   * For $m > 11$: $P(m) < 0$ (Loss).
   * For $m \in (8, 11)$: Sign flips $\implies \mathbf{P(m) > 0}$ (**Profit!**).
   * For $m \in (5, 8)$: Sign flips $\implies P(m) < 0$ (Loss).
   * For $m \in (2, 5)$: Sign flips $\implies \mathbf{P(m) > 0}$ (**Profit!**).
   * For $m < 2$: Sign flips $\implies P(m) < 0$ (Loss).
4. Identify integer months $m \in \{1, 2, 3, \dots, 12\}$ in the profitable intervals:
   * In $(2, 5)$: **Month 3 (March)** and **Month 4 (April)**.
   * In $(8, 11)$: **Month 9 (September)** and **Month 10 (October)**.
* **Golden Months:** **March, April, September, and October**!

---

### 13.7 W7_T7: Parameterized Polynomial Family $P(x; k)$ & Root Range Bounds
**Problem:** Consider the parameterized cubic polynomial family:
$$P(x) = x^3 - 3x + k$$
Determine the exact range of values for the constant $k$ such that $P(x) = 0$ has **three distinct real roots**.

**Solution:**
1. A cubic polynomial can have 3 distinct real roots if and only if its local maximum and local minimum lie on **opposite sides of the $X$-axis**:
   $$y_{\text{local max}} > 0 \quad \text{AND} \quad y_{\text{local min}} < 0 \iff y_{\text{local max}} \cdot y_{\text{local min}} < 0$$
2. Find turning point locations via derivative:
   $$P'(x) = 3x^2 - 3 = 0 \implies 3(x^2 - 1) = 0 \implies x = \pm 1$$
3. Evaluate the polynomial at the turning points:
   * At $x = -1$ (Local Max): $P(-1) = (-1)^3 - 3(-1) + k = -1 + 3 + k = \mathbf{k + 2}$
   * At $x = +1$ (Local Min): $P(1) = (1)^3 - 3(1) + k = 1 - 3 + k = \mathbf{k - 2}$
4. Apply the condition for 3 distinct real roots:
   $$y_{\text{max}} \cdot y_{\text{min}} < 0 \implies (k + 2)(k - 2) < 0$$
   $$k^2 - 4 < 0 \implies k^2 < 4 \implies \mathbf{-2 < k < 2}$$
* **Conclusion:** $P(x)$ has 3 distinct real roots if and only if $\mathbf{k \in (-2, 2)}$.
  * If $k = \pm 2$, the graph has a repeated root (tangent to $X$-axis).
  * If $|k| > 2$, the graph has only 1 real root and 2 complex conjugate roots.

---

### 13.8 W7_T8: Condition for Four Distinct Real Roots via Component Discriminants
**Problem:** Find the necessary and sufficient conditions on parameter $c$ such that the quartic polynomial:
$$P(x) = (x^2 - 4)(x^2 + 2x + c)$$
has four distinct real roots.

**Solution:**
1. The polynomial is a product of two quadratics:
   $$Q_1(x) = x^2 - 4 \implies \text{Roots: } x = -2, +2$$
   These provide two distinct real roots already.
2. For $P(x)$ to have four distinct real roots, the quadratic $Q_2(x) = x^2 + 2x + c$ must:
   * **Condition A:** Have two distinct real roots $\implies$ its discriminant $D > 0$.
     $$D = b^2 - 4ac = (2)^2 - 4(1)(c) = 4 - 4c > 0 \implies 4c < 4 \implies \mathbf{c < 1}$$
   * **Condition B:** Neither of its roots can coincide with the roots of $Q_1(x)$ (which are $\pm 2$):
     * If $x = 2$ is a root: $Q_2(2) = (2)^2 + 2(2) + c = 4 + 4 + c = 8 + c = 0 \implies c \ne -8$.
     * If $x = -2$ is a root: $Q_2(-2) = (-2)^2 + 2(-2) + c = 4 - 4 + c = c = 0 \implies c \ne 0$.
3. Combine all conditions:
   $$\mathbf{c \in (-\infty, 1) \setminus \{-8, 0\}}$$
   or in interval notation: $\mathbf{(-\infty, -8) \cup (-8, 0) \cup (0, 1)}$.

---

### 13.9 W7_T9: Quintic (5th Degree) Production-Demand Adjustment Scheduling
**Problem:** A high-tech manufacturer models consumer market demand excess $E(t) = \text{Demand}(t) - \text{Production}(t)$ using a quintic polynomial over an operating cycle $t \in [0, 6]$:
$$E(t) = t(t - 1)(t - 3)^2(t - 5)$$
1. When is market demand exactly matched by production ($E(t) = 0$)?
2. Identify the time intervals where demand exceeds production ($E(t) > 0$), requiring warehouse inventory drawdown.

**Solution:**
1. The roots of $E(t) = 0$ occur at:
   $$t = 0, \quad t = 1, \quad t = 3 \text{ (multiplicity 2)}, \quad t = 5$$
   At these exact times, demand perfectly matches production.
2. Multiplicity analysis:
   * Leading term: $t \cdot t \cdot t^2 \cdot t = t^5$ (positive leading coefficient, odd degree).
   * End behavior: $\lim_{t \to \infty} E(t) = +\infty$.
3. Sign chart for $t \in (0, 6)$:
   * For $t > 5$: Sign is **POSITIVE ($+$)**.
   * At $t = 5$: Multiplicity 1 (odd) $\implies$ sign flips to **NEGATIVE ($-$)** on $(3, 5)$.
   * At $t = 3$: Multiplicity 2 (**even**) $\implies$ sign **STAYS NEGATIVE ($-$)** on $(1, 3)$!
   * At $t = 1$: Multiplicity 1 (odd) $\implies$ sign flips to **POSITIVE ($+$)** on $(0, 1)$.
4. Demand exceeds production where $E(t) > 0$:
   $$\mathbf{t \in (0, 1) \cup (5, 6]}$$
   * The company must draw down inventory during the first period $(0, 1)$ and after $t = 5$, while accumulating surplus stock during the interval $(1, 5)$ (touching zero balance at $t = 3$).

---

## Polynomials in Data Science & Machine Learning

### 14.1 Polynomial Feature Expansion & Non-Linear Regression
In real-world data science, many physical and economic relationships are non-linear. However, standard linear regression algorithms are designed to solve linear matrix systems:
$$\hat{y} = \mathbf{w}^T \mathbf{x}$$

**The Polynomial Trick (Feature Expansion):**  
Given a single input feature $x$, we map it into a higher-dimensional feature space by creating synthetic polynomial powers:
$$\phi(x) = [1, x, x^2, x^3, \dots, x^d]^T$$
Now, fitting a linear regression model on $\phi(x)$ fits a $d$-th degree polynomial curve:
$$\hat{y}(x) = w_0 + w_1 x + w_2 x^2 + \dots + w_d x^d$$
* This allows linear models to capture highly curved decision boundaries and complex trends!

---

### 14.2 The Bias-Variance Tradeoff: Underfitting vs Overfitting

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 270" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w4-fit-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.5"/>
    </marker>
  </defs>

  <!-- Panel 1: Underfitting -->
  <rect x="10" y="10" width="230" height="250" rx="8" fill="#f43f5e" fill-opacity="0.05" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="125" y="32" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">Degree 1: Underfitting</text>
  <text x="125" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">High Bias (Too Simple)</text>
  <line x1="30" y1="180" x2="220" y2="180" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-fit-arr)"/>
  <line x1="45" y1="200" x2="45" y2="65" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-fit-arr)"/>
  <!-- Data Points -->
  <circle cx="70" cy="160" r="3.5" fill="#38bdf8"/>
  <circle cx="95" cy="130" r="3.5" fill="#38bdf8"/>
  <circle cx="125" cy="115" r="3.5" fill="#38bdf8"/>
  <circle cx="155" cy="125" r="3.5" fill="#38bdf8"/>
  <circle cx="185" cy="155" r="3.5" fill="#38bdf8"/>
  <!-- Underfit Straight Line -->
  <line x1="55" y1="170" x2="200" y2="110" stroke="#f43f5e" stroke-width="2.2"/>
  <text x="125" y="222" fill="#f43f5e" font-size="11" font-weight="600" text-anchor="middle">Fails to Learn Pattern</text>
  <text x="125" y="238" fill="#94a3b8" font-size="10" text-anchor="middle">High Training &amp; Test Error</text>

  <!-- Panel 2: Optimal Fit -->
  <rect x="265" y="10" width="230" height="250" rx="8" fill="#34d399" fill-opacity="0.05" stroke="#34d399" stroke-width="1.5"/>
  <text x="380" y="32" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">Degree 3: Optimal Balance</text>
  <text x="380" y="48" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Sweet Spot (Generalizes)</text>
  <line x1="285" y1="180" x2="475" y2="180" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-fit-arr)"/>
  <line x1="300" y1="200" x2="300" y2="65" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-fit-arr)"/>
  <!-- Data Points -->
  <circle cx="325" cy="160" r="3.5" fill="#38bdf8"/>
  <circle cx="350" cy="130" r="3.5" fill="#38bdf8"/>
  <circle cx="380" cy="115" r="3.5" fill="#38bdf8"/>
  <circle cx="410" cy="125" r="3.5" fill="#38bdf8"/>
  <circle cx="440" cy="155" r="3.5" fill="#38bdf8"/>
  <!-- Cubic Best Fit Curve -->
  <path d="M 315 170 Q 365 95, 400 120 T 455 160" fill="none" stroke="#34d399" stroke-width="2.5"/>
  <text x="380" y="222" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Captures Underlying Trend</text>
  <text x="380" y="238" fill="#94a3b8" font-size="10" text-anchor="middle">Low Generalization Error</text>

  <!-- Panel 3: Overfitting -->
  <rect x="520" y="10" width="230" height="250" rx="8" fill="#fbbf24" fill-opacity="0.05" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="635" y="32" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">Degree 15: Overfitting</text>
  <text x="635" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">High Variance (Too Complex)</text>
  <line x1="540" y1="180" x2="730" y2="180" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-fit-arr)"/>
  <line x1="555" y1="200" x2="555" y2="65" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w4-fit-arr)"/>
  <!-- Data Points -->
  <circle cx="580" cy="160" r="3.5" fill="#38bdf8"/>
  <circle cx="605" cy="130" r="3.5" fill="#38bdf8"/>
  <circle cx="635" cy="115" r="3.5" fill="#38bdf8"/>
  <circle cx="665" cy="125" r="3.5" fill="#38bdf8"/>
  <circle cx="695" cy="155" r="3.5" fill="#38bdf8"/>
  <!-- Wild Oscillating Curve -->
  <path d="M 565 190 L 580 160 L 592 95 L 605 130 L 620 170 L 635 115 L 650 90 L 665 125 L 680 185 L 695 155 L 710 80" fill="none" stroke="#fbbf24" stroke-width="2"/>
  <text x="635" y="222" fill="#fbbf24" font-size="11" font-weight="600" text-anchor="middle">Memorizes Noise / Fluctuations</text>
  <text x="635" y="238" fill="#f43f5e" font-size="10" text-anchor="middle">Catastrophic Test Error</text>
</svg>
</div>

* **Underfitting (Degree too low, e.g., $d = 1$):** High bias. The model is too rigid to capture the underlying parabolic or cubic curvature of the data.
* **Overfitting (Degree too high, e.g., $d \ge 10$):** High variance. By the Fundamental Theorem of Algebra, a degree $N - 1$ polynomial can pass through **all $N$ data points perfectly** ($R^2 = 1.0$, Zero Training Error). However, it oscillates wildly between points, resulting in disastrous predictions on new test data!

---

### 14.3 Runge's Phenomenon & Edge Oscillations in High-Degree Interpolation
Discovered by German mathematician Carl Runge in 1901:  
When interpolating continuous functions (such as $f(x) = \frac{1}{1 + 25x^2}$) using high-degree polynomials with equidistant points, **the error near the edges of the interval explodes toward infinity**!

$$\lim_{n \to \infty} \max_{x \in [-1, 1]} |f(x) - P_n(x)| = \infty$$

* **Lesson for Data Scientists:** Never blindly increase polynomial degree to minimize training error. For complex datasets, use splines, piecewise polynomials, or regularized models instead of ultra-high-degree global polynomials.

---

### 14.4 Regularization Techniques ($L_2$ Ridge, $L_1$ Lasso) to Constrain Higher Powers
To prevent high-degree polynomial coefficients from exploding and causing wild oscillations, Machine Learning introduces a **penalty on large coefficient magnitudes**:

$$\text{Loss}_{\text{Ridge}}(w) = \sum_{i=1}^N (y_i - \hat{y}_i)^2 + \lambda \sum_{j=1}^d w_j^2$$

* $\lambda$ controls the regularization strength.
* If a high power (e.g., $x^8$) contributes only noise, the optimizer shrinks $w_8 \approx 0$, effectively pruning the unnecessary degrees of freedom while retaining necessary curvature!

---

## Week 4 Master Summary & Exam Revision Quick Sheet

### 15.1 Master Properties & Theorems Cheat Table

| Concept / Property | Core Algebraic Formula | Key Geometric Rule / Condition |
| :--- | :--- | :--- |
| **Polynomial Form** | $P(x) = \sum_{k=0}^n a_k x^k$ | All powers $k \in \{0, 1, 2, \dots\}$. Continuous and smooth everywhere on $\mathbb{R}$. |
| **Monomial Degree** | $\deg(c x_1^{k_1} \dots x_m^{k_m}) = \sum k_i$ | Sum of exponents across all variables in the term. |
| **Sum/Difference Degree** | $\deg(P \pm Q) \le \max(\deg P, \deg Q)$ | Can collapse if leading terms cancel ($a_n = -b_n$). |
| **Product Degree** | $\deg(P \cdot Q) = \deg P + \deg Q$ | Degrees always add. Degree collapse is impossible under multiplication! |
| **Composition Degree** | $\deg(P(Q(x))) = \deg(P) \cdot \deg(Q)$ | Degrees multiply. |
| **Division Algorithm** | $P(x) = D(x)Q(x) + R(x)$ | Strict remainder condition: $\deg R < \deg D$ or $R \equiv 0$. |
| **Remainder Theorem** | $R = P(c)$ | Remainder when dividing $P(x)$ by $(x - c)$ is simply $P(c)$. |
| **Factor Theorem** | $(x - c) \mid P(x) \iff P(c) = 0$ | $c$ is a zero $\iff (x - c)$ is a linear factor. |
| **Maximum Real Zeros** | $\text{Real Zeros} \le n$ | Fundamental Theorem of Algebra bound. |
| **Maximum Turning Points** | $\text{Turning Points} \le n - 1$ | Parity of turning points is opposite to parity of $n$. |
| **Root Multiplicity $m$** | $(x - c)^m$ | $m$ is odd $\implies$ crosses. $m$ is even $\implies$ bounces. $m \ge 3$ odd $\implies$ saddle inflection. |

---

### 15.2 ASCII Visual Decision Box: Graphing & End Behavior Quick Guide

<div style="border: 1.5px solid rgba(167,139,250,0.35); border-radius: 12px; padding: 1.5em 1.8em; margin: 1.5em 0; background: rgba(167,139,250,0.03); box-shadow: 0 4px 20px rgba(0,0,0,0.05); font-family: Inter, system-ui, sans-serif;">
  <div style="font-weight: 700; font-size: 1.05em; color: #a78bfa; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 1.2em; display: flex; align-items: center; gap: 8px;">
    <span>📊</span> Week 4 Visual Graphing Decision Guide
  </div>
  
  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 14px;">
    <!-- Card 1 -->
    <div style="background: rgba(255,255,255,0.03); padding: 14px; border-radius: 8px; border-left: 3px solid #38bdf8;">
      <div style="font-weight: 700; color: #38bdf8; margin-bottom: 8px; font-size: 0.95em;">1. End Behavior (Leading Term $a_n x^n$)</div>
      <ul style="margin: 0; padding-left: 18px; font-size: 0.9em; line-height: 1.6;">
        <li>$n$ is <strong>EVEN</strong>, $a_n &gt; 0 \implies$ <strong>Up Left, Up Right</strong> ($
wsearrow$ $
earrow$)</li>
        <li>$n$ is <strong>EVEN</strong>, $a_n &lt; 0 \implies$ <strong>Down Left, Down Right</strong> ($\swarrow$ $\searrow$)</li>
        <li>$n$ is <strong>ODD</strong>, $a_n &gt; 0 \implies$ <strong>Down Left, Up Right</strong> ($\swarrow$ $
earrow$)</li>
        <li>$n$ is <strong>ODD</strong>, $a_n &lt; 0 \implies$ <strong>Up Left, Down Right</strong> ($
wsearrow$ $\searrow$)</li>
      </ul>
    </div>

    <!-- Card 2 -->
    <div style="background: rgba(255,255,255,0.03); padding: 14px; border-radius: 8px; border-left: 3px solid #34d399;">
      <div style="font-weight: 700; color: #34d399; margin-bottom: 8px; font-size: 0.95em;">2. Root Behavior (Multiplicity $m$ of $(x - c)^m$)</div>
      <ul style="margin: 0; padding-left: 18px; font-size: 0.9em; line-height: 1.6;">
        <li>$m = 1$ (Simple Root) $\implies$ <strong>Crosses cleanly</strong></li>
        <li>$m = 2, 4$ (Even Multiplicity) $\implies$ <strong>Touches &amp; Bounces</strong></li>
        <li>$m = 3, 5$ (Odd Multiplicity &gt; 1) $\implies$ <strong>Crosses with Inflection</strong></li>
      </ul>
    </div>

    <!-- Card 3 -->
    <div style="background: rgba(255,255,255,0.03); padding: 14px; border-radius: 8px; border-left: 3px solid #fbbf24; grid-column: 1 / -1;">
      <div style="font-weight: 700; color: #fbbf24; margin-bottom: 8px; font-size: 0.95em;">3. Degree vs. Turning Points</div>
      <div style="font-size: 0.9em; line-height: 1.6;">
        A polynomial of degree $n$ has <strong>at most $n - 1$ turning points</strong>.<br>
        Conversely, observing $k$ turning points on a graph proves the minimum possible degree is:
        $$	ext{Degree } n \ge k + 1 \quad 	ext{(with same parity as end behavior)}$$
      </div>
    </div>
  </div>
</div>

---

### 15.3 Top 5 Exam Traps & Common Pitfalls

1. **The Negative Exponent / Radical Trap:**  
   * Expressions like $f(x) = 3x^2 + \frac{4}{x} - 1$ or $g(x) = 5\sqrt{x} + 2$ are **NOT polynomials**! A common exam trap presents these in a list and asks: *"Which of the following are polynomials?"*
2. **The Zero Polynomial Degree Trap:**  
   * The degree of a non-zero constant ($P(x) = 5$) is **$0$**.  
   * The degree of the zero polynomial ($P(x) = 0$) is **NOT $0$**; it is **$-\infty$ (or Undefined)**!
3. **Degree Collapse in Subtraction:**  
   * Never assume $\deg(P - Q) = \deg P$. If $P(x) = 5x^3 + x$ and $Q(x) = 5x^3 - 4x^2$, then $P - Q = 4x^2 + x$, which has degree **$2$**, not $3$!
4. **Synthetic Division Divisor Sign Trap:**  
   * When dividing by $(x + 4)$, the value placed in the synthetic division box is **$c = -4$**, NOT $+4$! (Remember $(x - c) = (x - (-4))$).
5. **Even Multiplicity Sign Chart Mistake:**  
   * When using the wavy curve method across roots, students reflexively alternate signs at every root. **Never alternate the sign across a root of even multiplicity**! If the function is positive to the right of $(x - 2)^2$, it remains positive to the left of $x = 2$.
