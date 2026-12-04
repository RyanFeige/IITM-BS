# Week 7: Sequences, Limits, Continuity & Foundations of Calculus

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Mathematics 1 (Mathematics for Data Science I)  
> **Playlist Reference:** [Foundational Mathematics Week 7](https://www.youtube.com/playlist?list=PLZ2ps__7DhBbWJi0MKTOAj1ExFoSRrKuV)  
> **Related Notes:** [[Week 1 - Mathematics]], [[Week 2 - Mathematics]], [[Week 3 - Mathematics]], [[Week 4 - Mathematics]], [[Week 5 - Mathematics]], [[Week 6 - Mathematics]]  
> **Target Audience:** Students & Data Science Learners (Intuitive, easy-to-understand explanations with full mathematical rigor, step-by-step derivations, responsive CSS/SVG diagrams, and complete lecture & tutorial coverage)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#Course Orientation Week 7 Thematic Overview|Course Orientation & Week 7 Thematic Overview]]
> 2. [[#W7_L1 Functions of One Variable Graphs The Tangent Problem|W7_L1: Functions of One Variable, Graphs & The Tangent Problem]]
> 3. [[#W7_L2 Sequences Limits of Sequences n to infty|W7_L2: Sequences & Limits of Sequences ($n \to \infty$)]]
> 4. [[#W7_L3 Limits of Functions Intuition Left-Hand Right-Hand Limits|W7_L3: Limits of Functions: Intuition, Left-Hand (LHL) & Right-Hand Limits (RHL)]]
> 5. [[#W7_L4 Algebraic Limit Laws Evaluation Techniques|W7_L4: Algebraic Limit Laws & Evaluation Techniques]]
> 6. [[#W7_L5 Standard Limits The Squeeze Sandwich Theorem|W7_L5: Standard Limits & The Squeeze (Sandwich) Theorem]]
> 7. [[#W7_L6 Infinite Limits Limits at Infinity Asymptotic Analysis|W7_L6: Infinite Limits & Limits at Infinity (Asymptotic Analysis)]]
> 8. [[#W7_L7 Continuity of Functions Definitions Types of Discontinuity Theorems|W7_L7: Continuity of Functions: Definitions, Types of Discontinuity & Theorems]]
> 9. [[#Applied Problem Tutorials on Limits and Continuity W7_T1 W7_T7|Applied Problem Tutorials on Limits and Continuity (W7_T1 – W7_T7)]]
> 10. [[#Sequences Limits Continuity in Data Science Machine Learning|Sequences, Limits & Continuity in Data Science & Machine Learning]]
> 11. [[#Week 7 Master Summary Exam Revision Quick Sheet|Week 7 Master Summary & Exam Revision Quick Sheet]]

---

## Course Orientation & Week 7 Thematic Overview

In Weeks 1 through 6, our study of mathematics was largely **static**:
* We investigated numbers and sets in [[Week 1 - Mathematics]],
* Drew rigid straight lines in [[Week 2 - Mathematics]],
* Analyzed static parabolas in [[Week 3 - Mathematics]],
* Studied polynomials in [[Week 4 - Mathematics]],
* Explored exponential functions and inversions in [[Week 5 - Mathematics]],
* And mastered logarithms in [[Week 6 - Mathematics]].

**Week 7 marks the profound historical transition from Static Algebra to Dynamic Calculus.**

In nature, economics, physics, and machine learning, variables are constantly in motion:
* How fast is a stock price climbing *at this very microsecond*?
* What is the instantaneous velocity of a falling rocket?
* What happens to an algorithm's error as training iterations approach infinity?

To answer questions about **instantaneous change** and **infinite processes**, classical algebra fails because it produces division by zero: $\left[\frac{0}{0}\right]$.  
To resolve this paradox, mathematicians developed the single most important foundational concept in modern analysis: **The Limit**.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 210" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w7-ov-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- Box 1: The Tangent Problem -->
  <rect x="15" y="25" width="165" height="150" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.8"/>
  <text x="97" y="52" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">1. Tangent Problem</text>
  <text x="97" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Instantaneous Slope</text>
  <text x="97" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Secants rotate to Tangent</text>
  <text x="97" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Δx → 0 creates [0/0]</text>
  <text x="97" y="145" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="middle">Requires Limits</text>

  <!-- Arrow 1 -> 2 -->
  <line x1="180" y1="100" x2="200" y2="100" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w7-ov-arr)"/>

  <!-- Box 2: Sequences -->
  <rect x="205" y="25" width="165" height="150" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.8"/>
  <text x="287" y="52" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">2. Sequences</text>
  <text x="287" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Discrete Lists aₙ</text>
  <text x="287" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Behavior as n → ∞</text>
  <text x="287" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Convergence vs Divergence</text>
  <text x="287" y="145" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Bounded Monotonic Lists</text>

  <!-- Arrow 2 -> 3 -->
  <line x1="370" y1="100" x2="390" y2="100" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w7-ov-arr)"/>

  <!-- Box 3: Function Limits -->
  <rect x="395" y="25" width="165" height="150" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.8"/>
  <text x="477" y="52" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">3. Function Limits</text>
  <text x="477" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">lim f(x) as x → c</text>
  <text x="477" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">LHL = RHL Criterion</text>
  <text x="477" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Factoring &amp; Conjugates</text>
  <text x="477" y="145" fill="#a78bfa" font-size="11" font-weight="600" text-anchor="middle">Squeeze Theorem</text>

  <!-- Arrow 3 -> 4 -->
  <line x1="560" y1="100" x2="580" y2="100" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w7-ov-arr)"/>

  <!-- Box 4: Continuity -->
  <rect x="585" y="25" width="160" height="150" rx="10" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.8"/>
  <text x="665" y="52" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">4. Continuity</text>
  <text x="665" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">No Breaks or Holes</text>
  <text x="665" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">lim f(x) = f(c)</text>
  <text x="665" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Types of Discontinuity</text>
  <text x="665" y="145" fill="#fbbf24" font-size="11" font-weight="600" text-anchor="middle">Intermediate Value Thm</text>
</svg>
</div>

---

## W7_L1: Functions of One Variable, Graphs & The Tangent Problem

### 1. Motivation: The Speedometer Paradox
Suppose you drive a car from Chennai to Bengaluru ($350\text{ km}$) in $5\text{ hours}$.
* Your **average speed** is straightforward:
  $$\text{Average Speed} = \frac{\text{Total Distance}}{\text{Total Time}} = \frac{350\text{ km}}{5\text{ h}} = 70\text{ km/h}$$
* But did your car travel at exactly $70\text{ km/h}$ for the entire journey?
  * Of course not! You stopped at toll booths ($0\text{ km/h}$), accelerated on open highways ($100\text{ km/h}$), and slowed down in city traffic.
* When you glance at your car's speedometer at a single instant, it reads $82\text{ km/h}$.
* **The Mathematical Paradox:**  
  Speed is defined as $\frac{\text{Distance}}{\text{Time}}$. At a single exact frozen instant of time, elapsed time is $0$ ($\Delta t = 0$), and distance moved is $0$ ($\Delta s = 0$).  
  $$\text{Instantaneous Speed} = \frac{0}{0} \quad \text{(Undefined in classical arithmetic!)}$$

How can a single frozen moment possess a definite, non-zero speed? Calculus resolves this by defining instantaneous speed as the **limit of average speed over shrinking time intervals**:

$$\text{Instantaneous Velocity} = \lim_{\Delta t \to 0} \frac{s(t + \Delta t) - s(t)}{\Delta t}$$

---

### 2. Geometry: Secant Lines Rotating into the Tangent Line
In coordinate geometry:
* A **Secant Line** connects two distinct points on a curve: $P(x, f(x))$ and $Q(x + h, f(x + h))$.
* Its slope represents the **average rate of change**:
  $$m_{\text{secant}} = \frac{f(x + h) - f(x)}{(x + h) - x} = \frac{f(x + h) - f(x)}{h}$$
* As point $Q$ slides closer and closer along the curve toward $P$ (by making the horizontal gap $h \to 0$), the secant line pivots around $P$.
* At the limiting position, the line grazes the curve at the single point $P$ without crossing through it. This unique line is the **Tangent Line**!

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 700 300" width="700" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w7-tan-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.6"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="680" height="280" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>

  <!-- Axes -->
  <line x1="40" y1="250" x2="650" y2="250" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w7-tan-arr)"/>
  <line x1="90" y1="275" x2="90" y2="25" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w7-tan-arr)"/>
  <text x="655" y="254" fill="currentColor" opacity="0.6" font-size="11">X</text>
  <text x="90" y="20" fill="currentColor" opacity="0.6" font-size="11" text-anchor="middle">Y</text>

  <!-- Curve y = f(x) in purple -->
  <path d="M 110 235 Q 260 215, 540 60" fill="none" stroke="#a78bfa" stroke-width="2.8"/>
  <text x="555" y="65" fill="#a78bfa" font-size="12" font-weight="700">y = f(x)</text>

  <!-- Point P(x, f(x)) -->
  <circle cx="250" cy="195" r="5" fill="#fbbf24"/>
  <text x="240" y="185" fill="#fbbf24" font-size="12" font-weight="700">P(x, f(x))</text>

  <!-- Point Q1 (far away) -->
  <circle cx="480" cy="100" r="4" fill="#38bdf8"/>
  <text x="492" y="102" fill="#38bdf8" font-size="10.5">Q₁(x + h₁)</text>
  <line x1="160" y1="230" x2="530" y2="80" stroke="#38bdf8" stroke-width="1.6" stroke-dasharray="6,4"/>

  <!-- Point Q2 (closer) -->
  <circle cx="390" cy="140" r="4" fill="#34d399"/>
  <text x="402" y="142" fill="#34d399" font-size="10.5">Q₂(x + h₂)</text>
  <line x1="170" y1="225" x2="480" y2="105" stroke="#34d399" stroke-width="1.6" stroke-dasharray="4,3"/>

  <!-- Tangent line at P (solid green/gold) -->
  <line x1="150" y1="235" x2="420" y2="125" stroke="#fbbf24" stroke-width="2.5"/>
  <text x="430" y="125" fill="#fbbf24" font-size="12" font-weight="700">Tangent Line (h → 0)</text>

  <!-- Explanation card on bottom right -->
  <rect x="420" y="170" width="250" height="95" rx="8" fill="currentColor" fill-opacity="0.04" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="545" y="192" fill="#fbbf24" font-size="11.5" font-weight="700" text-anchor="middle">Slope of the Tangent Line</text>
  <text x="435" y="214" fill="currentColor" opacity="0.85" font-size="11">m_tan = lim [f(x+h) − f(x)] / h</text>
  <text x="435" y="234" fill="currentColor" opacity="0.85" font-size="10.5">as h → 0 (Secant becomes Tangent)</text>
  <text x="435" y="252" fill="#38bdf8" font-size="10.5">This limit is the DERIVATIVE f'(x)!</text>
</svg>
</div>

---

## W7_L2: Sequences & Limits of Sequences ($n \to \infty$)

Before tackling limits of continuous functions, we begin with the simplest, most intuitive type of limit: **discrete sequences**.

### 1. Definition of an Infinite Sequence
An **infinite sequence** is an ordered, infinite list of real numbers indexed by the natural counting numbers $\mathbb{N}^+ = \{1, 2, 3, 4, \dots\}$:

$$\boxed{a_1, a_2, a_3, a_4, \dots, a_n, \dots = \{a_n\}_{n=1}^{\infty}}$$

* A sequence is mathematically equivalent to a function whose domain is restricted strictly to positive integers: $f: \mathbb{N}^+ \to \mathbb{R}$, where $f(n) = a_n$.

#### Examples of Sequences:
1. $a_n = \frac{1}{n} \implies 1, \frac{1}{2}, \frac{1}{3}, \frac{1}{4}, \frac{1}{5}, \dots$
2. $b_n = \frac{n}{n + 1} \implies \frac{1}{2}, \frac{2}{3}, \frac{3}{4}, \frac{4}{5}, \dots$
3. $c_n = (-1)^n \implies -1, 1, -1, 1, -1, \dots$ (Alternating sequence)
4. $d_n = 2^n \implies 2, 4, 8, 16, 32, \dots$ (Unbounded exponential)

---

### 2. Convergence vs Divergence of a Sequence
What happens to the terms $a_n$ as we march indefinitely far out into the list ($n \to \infty$)?

> [!IMPORTANT] Definition: Convergence of a Sequence
> A sequence $\{a_n\}$ **converges** to a finite real number $L$ (written $\lim_{n \to \infty} a_n = L$) if the terms $a_n$ get arbitrarily and permanently close to $L$ as $n$ becomes arbitrarily large.
> * If no such finite real number $L$ exists, the sequence is said to **diverge**.

#### Examining Our Examples:
* **$\lim_{n \to \infty} \frac{1}{n} = 0$ (Convergent):** As $n$ reaches a million, $\frac{1}{1,000,000} = 0.000001$. The terms approach $0$.
* **$\lim_{n \to \infty} \frac{n}{n + 1} = 1$ (Convergent):** Divide numerator and denominator by $n$:
  $$\lim_{n \to \infty} \frac{n/n}{(n+1)/n} = \lim_{n \to \infty} \frac{1}{1 + \frac{1}{n}} = \frac{1}{1 + 0} = \mathbf{1}$$
* **$c_n = (-1)^n$ (Divergent by Oscillation):** The terms bounce infinitely between $-1$ and $+1$. They never settle down to a single value.
* **$d_n = 2^n$ (Divergent to $+\infty$):** The terms grow without bound.

---

### 3. Key Convergence Theorems for Sequences

#### 1. Geometric Sequences: $a_n = r^n$
For any real common ratio $r \in \mathbb{R}$:

$$\boxed{\lim_{n \to \infty} r^n = \begin{cases} 0 & \text{if } |r| < 1 \quad (-1 < r < 1) \\ 1 & \text{if } r = 1 \\ \text{Diverges} & \text{if } r \le -1 \text{ or } r > 1 \end{cases}}$$

* *Example:* $\lim_{n \to \infty} (0.8)^n = 0$, but $\lim_{n \to \infty} (1.05)^n = \infty$.

#### 2. The Degree Ratio Rule for Rational Sequences
For sequences defined by ratios of polynomials:
$$a_n = \frac{c_p n^p + \dots + c_0}{d_q n^q + \dots + d_0}$$

$$\boxed{\lim_{n \to \infty} a_n = \begin{cases} 0 & \text{if } p < q \text{ (denominator has higher degree)} \\ \frac{c_p}{d_q} & \text{if } p = q \text{ (degrees are identical; ratio of leading coefficients)} \\ \pm\infty \text{ (Diverges)} & \text{if } p > q \text{ (numerator has higher degree)} \end{cases}}$$

* *Example:* $\lim_{n \to \infty} \frac{5n^3 - 2n + 1}{2n^3 + 7n^2} = \frac{5}{2} = \mathbf{2.5}$.

#### 3. Euler's Compounding Limit:
$$\boxed{\lim_{n \to \infty} \left(1 + \frac{1}{n}\right)^n = e \approx 2.71828\dots}$$
$$\boxed{\lim_{n \to \infty} \left(1 + \frac{k}{n}\right)^n = e^k}$$

---

## W7_L3: Limits of Functions: Intuition, Left-Hand (LHL) & Right-Hand Limits (RHL)

### 1. What Does $x \to c$ Mean?
When we write:
$$\lim_{x \to c} f(x) = L$$
* We are investigating the behavior of the output $f(x)$ as the input $x$ gets **closer and closer to $c$ from both sides**.
* **Crucial Rule:** $x$ **approaches** $c$, but **$x \ne c$**!
* In fact, $f(c)$ does **not** even need to exist! The function could have a missing hole at $x = c$, yet the limit can still exist perfectly.

---

### 2. Left-Hand Limit (LHL) vs Right-Hand Limit (RHL)
Because the real number line is one-dimensional, a point $c$ can be approached from only two possible directions:

1. **Left-Hand Limit (LHL):** $x$ approaches $c$ through values **strictly smaller** than $c$ ($x < c$):
   $$\boxed{\lim_{x \to c^-} f(x) = L_1}$$
2. **Right-Hand Limit (RHL):** $x$ approaches $c$ through values **strictly larger** than $c$ ($x > c$):
   $$\boxed{\lim_{x \to c^+} f(x) = L_2}$$

> [!IMPORTANT] The Fundamental Limit Existence Criterion
> The two-sided limit $\lim_{x \to c} f(x)$ exists if and only if **both one-sided limits exist and are strictly equal to the same finite real number $L$**:
> 
> $$\boxed{\lim_{x \to c} f(x) = L \quad \iff \quad \lim_{x \to c^-} f(x) = \lim_{x \to c^+} f(x) = L}$$
> 
> * If $\lim_{x \to c^-} f(x) \ne \lim_{x \to c^+} f(x)$, we say the limit **Does Not Exist (DNE)**.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 250" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w7-lim-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.6"/>
    </marker>
  </defs>

  <!-- Left: Limit Exists (Hole) -->
  <rect x="15" y="10" width="335" height="230" rx="10" fill="#34d399" fill-opacity="0.05" stroke="#34d399" stroke-width="1.5"/>
  <text x="182" y="32" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">Limit EXISTS (LHL = RHL = L)</text>
  <text x="182" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">f(c) is undefined (hole), yet limit = L</text>
  <line x1="35" y1="180" x2="330" y2="180" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w7-lim-arr)"/>
  <line x1="182" y1="220" x2="182" y2="55" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w7-lim-arr)"/>
  <!-- Left incoming curve -->
  <path d="M 60 170 C 110 150, 150 125, 182 110" fill="none" stroke="#34d399" stroke-width="2.5"/>
  <!-- Right incoming curve -->
  <path d="M 182 110 C 215 95, 260 85, 305 75" fill="none" stroke="#34d399" stroke-width="2.5"/>
  <!-- Open Circle at (c, L) -->
  <circle cx="182" cy="110" r="5" fill="var(--background-primary, #1e1e2e)" stroke="#34d399" stroke-width="2.2"/>
  <text x="195" y="112" fill="#34d399" font-size="11" font-weight="700">L</text>
  <!-- Approach arrows -->
  <line x1="110" y1="195" x2="165" y2="195" stroke="#38bdf8" stroke-width="2" marker-end="url(#w7-lim-arr)"/>
  <text x="135" y="210" fill="#38bdf8" font-size="10.5" text-anchor="middle">x → c⁻</text>
  <line x1="250" y1="195" x2="195" y2="195" stroke="#38bdf8" stroke-width="2" marker-end="url(#w7-lim-arr)"/>
  <text x="225" y="210" fill="#38bdf8" font-size="10.5" text-anchor="middle">x → c⁺</text>

  <!-- Right: Limit DNE (Jump) -->
  <rect x="370" y="10" width="335" height="230" rx="10" fill="#f87171" fill-opacity="0.05" stroke="#f87171" stroke-width="1.5"/>
  <text x="537" y="32" fill="#f87171" font-size="13" font-weight="700" text-anchor="middle">Limit DOES NOT EXIST (LHL ≠ RHL)</text>
  <text x="537" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">Jump discontinuity at x = c</text>
  <line x1="390" y1="180" x2="685" y2="180" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w7-lim-arr)"/>
  <line x1="537" y1="220" x2="537" y2="55" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w7-lim-arr)"/>
  <!-- Lower branch (Left) -->
  <path d="M 420 160 L 537 160" stroke="#f87171" stroke-width="2.5"/>
  <circle cx="537" cy="160" r="5" fill="#f87171"/>
  <text x="550" y="164" fill="#f87171" font-size="11" font-weight="700">L₁ = −1</text>
  <!-- Upper branch (Right) -->
  <path d="M 537 90 L 650 90" stroke="#f87171" stroke-width="2.5"/>
  <circle cx="537" cy="90" r="5" fill="var(--background-primary, #1e1e2e)" stroke="#f87171" stroke-width="2.2"/>
  <text x="550" y="94" fill="#f87171" font-size="11" font-weight="700">L₂ = +1</text>
  <text x="537" y="222" fill="#f87171" font-size="11" font-weight="600" text-anchor="middle">LHL ≠ RHL ⟹ lim f(x) DNE</text>
</svg>
</div>

---

### 3. Classic Benchmark: The Signum Function $f(x) = \frac{|x|}{x}$
Consider the function $f(x) = \frac{|x|}{x}$ for $x \ne 0$:
* By definition of absolute value:
  $$|x| = \begin{cases} x & \text{if } x > 0 \\ -x & \text{if } x < 0 \end{cases}$$
* Therefore:
  $$f(x) = \begin{cases} \frac{x}{x} = 1 & \text{if } x > 0 \\ \frac{-x}{x} = -1 & \text{if } x < 0 \end{cases}$$
* Calculate one-sided limits as $x \to 0$:
  * **LHL:** $\lim_{x \to 0^-} f(x) = \lim_{x \to 0^-} (-1) = \mathbf{-1}$
  * **RHL:** $\lim_{x \to 0^+} f(x) = \lim_{x \to 0^+} (1) = \mathbf{+1}$
* Because $\text{LHL} \ne \text{RHL}$ ($-1 \ne 1$):
  $$\mathbf{\lim_{x \to 0} \frac{|x|}{x} \quad \text{DOES NOT EXIST (DNE)}}$$

---

## W7_L4: Algebraic Limit Laws & Evaluation Techniques

### 1. The 6 Fundamental Algebraic Limit Laws
Suppose $\lim_{x \to c} f(x) = L$ and $\lim_{x \to c} g(x) = M$ exist as finite real numbers:

$$\boxed{\text{\textbf{1. Sum Law:}} \quad \lim_{x \to c} [f(x) + g(x)] = L + M}$$

$$\boxed{\text{\textbf{2. Difference Law:}} \quad \lim_{x \to c} [f(x) - g(x)] = L - M}$$

$$\boxed{\text{\textbf{3. Constant Multiple Law:}} \quad \lim_{x \to c} [k \cdot f(x)] = k \cdot L}$$

$$\boxed{\text{\textbf{4. Product Law:}} \quad \lim_{x \to c} [f(x) \cdot g(x)] = L \cdot M}$$

$$\boxed{\text{\textbf{5. Quotient Law:}} \quad \lim_{x \to c} \left[\frac{f(x)}{g(x)}\right] = \frac{L}{M} \quad (\text{provided } M \ne 0)}$$

$$\boxed{\text{\textbf{6. Power / Root Law:}} \quad \lim_{x \to c} [f(x)]^p = L^p \quad (\text{if } L > 0 \text{ when } p \text{ has even denominator})}$$

---

### 2. Direct Substitution Property
For any polynomial, rational, exponential, or logarithmic function $f$, if $c$ belongs to the natural domain of $f$:

$$\boxed{\lim_{x \to c} f(x) = f(c)}$$

* *Example:* $\lim_{x \to 3} (2x^2 - 4x + 1) = 2(3)^2 - 4(3) + 1 = 18 - 12 + 1 = \mathbf{7}$.

---

### 3. Resolving the Indeterminate Form $\left[\frac{0}{0}\right]$
When direct substitution yields $\frac{0}{0}$, it means **both the numerator and denominator share a common factor $(x - c)$ that vanishes at $x = c$**.

#### Technique 1: Factoring and Cancelling

> [!EXAMPLE] Problem: Evaluate $\lim_{x \to 2} \frac{x^2 + x - 6}{x^2 - 4}$
> * Direct substitution gives: $\frac{2^2 + 2 - 6}{2^2 - 4} = \frac{0}{0}$ (Indeterminate).
> * Factor both numerator and denominator:
>   $$\frac{x^2 + x - 6}{x^2 - 4} = \frac{(x - 2)(x + 3)}{(x - 2)(x + 2)}$$
> * Since $x \to 2$, $x \ne 2$, so we can cancel $(x - 2)$:
>   $$\lim_{x \to 2} \frac{(x - 2)(x + 3)}{(x - 2)(x + 2)} = \lim_{x \to 2} \frac{x + 3}{x + 2} = \frac{2 + 3}{2 + 2} = \mathbf{\frac{5}{4}}$$

---

#### Technique 2: Conjugate Rationalization (for Radicals)

> [!EXAMPLE] Problem: Evaluate $\lim_{x \to 0} \frac{\sqrt{x + 9} - 3}{x}$
> * Direct substitution gives: $\frac{\sqrt{9} - 3}{0} = \frac{0}{0}$.
> * Multiply numerator and denominator by the conjugate $(\sqrt{x + 9} + 3)$:
>   $$\frac{\sqrt{x + 9} - 3}{x} \cdot \frac{\sqrt{x + 9} + 3}{\sqrt{x + 9} + 3} = \frac{(\sqrt{x + 9})^2 - 3^2}{x(\sqrt{x + 9} + 3)}$$
>   $$= \frac{x + 9 - 9}{x(\sqrt{x + 9} + 3)} = \frac{x}{x(\sqrt{x + 9} + 3)}$$
> * Cancel the vanishing factor $x$:
>   $$= \lim_{x \to 0} \frac{1}{\sqrt{x + 9} + 3} = \frac{1}{\sqrt{9} + 3} = \frac{1}{3 + 3} = \mathbf{\frac{1}{6}}$$

---

## W7_L5: Standard Limits & The Squeeze (Sandwich) Theorem

### 1. The Squeeze (Sandwich) Theorem

> [!IMPORTANT] The Squeeze Theorem
> If three functions satisfy the inequality:
> 
> $$g(x) \le f(x) \le h(x)$$
> 
> for all $x$ in an open interval containing $c$ (except possibly at $c$ itself), and:
> 
> $$\lim_{x \to c} g(x) = L \quad \text{and} \quad \lim_{x \to c} h(x) = L$$
> 
> then the trapped middle function $f(x)$ is forced to have the exact same limit:
> 
> $$\boxed{\lim_{x \to c} f(x) = L}$$

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 640 220" width="640" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="620" height="200" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>

  <!-- Upper bound h(x) = x^2 in Green -->
  <path d="M 80 40 Q 320 180, 560 40" fill="none" stroke="#34d399" stroke-width="2.4"/>
  <text x="565" y="45" fill="#34d399" font-size="11" font-weight="700">h(x) = +x²</text>

  <!-- Lower bound g(x) = -x^2 in Blue -->
  <path d="M 80 180 Q 320 40, 560 180" fill="none" stroke="#38bdf8" stroke-width="2.4"/>
  <text x="565" y="185" fill="#38bdf8" font-size="11" font-weight="700">g(x) = −x²</text>

  <!-- Trapped oscillating function f(x) = x^2 sin(1/x) in Gold -->
  <path d="M 120 100 Q 180 140, 220 80 Q 260 120, 285 95 Q 305 115, 320 110 Q 335 105, 355 125 Q 380 80, 420 140 Q 480 80, 520 120" fill="none" stroke="#fbbf24" stroke-width="2"/>
  <text x="320" y="85" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">f(x) = x² sin(1/x)</text>

  <!-- Squeeze point (0, 0) -->
  <circle cx="320" cy="110" r="5" fill="#f43f5e"/>
  <text x="320" y="135" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Squeezed to 0!</text>
</svg>
</div>

#### Benchmark Problem: Evaluate $\lim_{x \to 0} x^2 \sin\left(\frac{1}{x}\right)$
* The sine function is strictly bounded: $-1 \le \sin(\theta) \le 1$ for any angle $\theta$.
* Since $x^2 \ge 0$ for all real $x$, multiply the inequality across by $x^2$:
  $$-x^2 \le x^2 \sin\left(\frac{1}{x}\right) \le x^2$$
* Evaluate the limits of the outer bounding functions as $x \to 0$:
  $$\lim_{x \to 0} (-x^2) = 0 \quad \text{and} \quad \lim_{x \to 0} (x^2) = 0$$
* By the Squeeze Theorem:
  $$\mathbf{\lim_{x \to 0} x^2 \sin\left(\frac{1}{x}\right) = 0}$$

---

### 2. The Standard Limit Theorems
These canonical limits appear continuously throughout mathematics and machine learning:

$$\boxed{\lim_{x \to 0} \frac{\sin x}{x} = 1 \quad (x \text{ in radians!})}$$

$$\boxed{\lim_{x \to 0} \frac{1 - \cos x}{x} = 0 \quad \text{and} \quad \lim_{x \to 0} \frac{1 - \cos x}{x^2} = \frac{1}{2}}$$

$$\boxed{\lim_{x \to 0} \frac{\tan x}{x} = 1}$$

$$\boxed{\lim_{x \to 0} \frac{e^x - 1}{x} = 1}$$

$$\boxed{\lim_{x \to 0} \frac{\ln(1 + x)}{x} = 1}$$

$$\boxed{\lim_{x \to a} \frac{x^n - a^n}{x - a} = n \cdot a^{n-1}}$$

---

## W7_L6: Infinite Limits & Limits at Infinity (Asymptotic Analysis)

### 1. Limits at Infinity ($x \to \pm\infty$) & Horizontal Asymptotes
When we let $x$ grow without bound ($x \to +\infty$ or $x \to -\infty$), we determine the long-term **end behavior** of a function:

> [!NOTE] Definition: Horizontal Asymptote
> The horizontal line $\mathbf{y = L}$ is a **Horizontal Asymptote** of the graph $y = f(x)$ if:
> $$\lim_{x \to +\infty} f(x) = L \quad \text{or} \quad \lim_{x \to -\infty} f(x) = L$$

* *Reciprocal Base Rule:* For any positive power $p > 0$:
  $$\lim_{x \to \pm\infty} \frac{1}{x^p} = 0$$

---

### 2. Infinite Limits ($f(x) \to \pm\infty$) & Vertical Asymptotes
When the output values blow up without bound near a finite input $x = c$:

> [!NOTE] Definition: Vertical Asymptote
> The vertical line $\mathbf{x = c}$ is a **Vertical Asymptote** of $y = f(x)$ if at least one of the one-sided limits equals $+\infty$ or $-\infty$:
> $$\lim_{x \to c^-} f(x) = \pm\infty \quad \text{or} \quad \lim_{x \to c^+} f(x) = \pm\infty$$

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 660 260" width="660" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w7-asym-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.6"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="640" height="240" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>

  <!-- Axes -->
  <line x1="30" y1="160" x2="620" y2="160" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w7-asym-arr)"/>
  <line x1="120" y1="230" x2="120" y2="25" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w7-asym-arr)"/>
  <text x="625" y="164" fill="currentColor" opacity="0.6" font-size="11">X</text>
  <text x="120" y="20" fill="currentColor" opacity="0.6" font-size="11" text-anchor="middle">Y</text>

  <!-- Vertical Asymptote x = 3 in Red -->
  <line x1="260" y1="25" x2="260" y2="230" stroke="#f43f5e" stroke-width="2" stroke-dasharray="5,4"/>
  <text x="260" y="244" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Vert. Asymptote: x = 3</text>

  <!-- Horizontal Asymptote y = 2 in Blue -->
  <line x1="30" y1="90" x2="620" y2="90" stroke="#38bdf8" stroke-width="2" stroke-dasharray="5,4"/>
  <text x="625" y="85" fill="#38bdf8" font-size="11" font-weight="700">Horiz. Asymptote: y = 2</text>

  <!-- Hyperbolic Curve branches for f(x) = (2x - 1)/(x - 3) -->
  <!-- Left branch -->
  <path d="M 40 98 C 120 105, 200 120, 248 230" fill="none" stroke="#34d399" stroke-width="2.6"/>
  <!-- Right branch -->
  <path d="M 272 25 C 310 75, 400 85, 600 88" fill="none" stroke="#34d399" stroke-width="2.6"/>
  <text x="450" y="75" fill="#34d399" font-size="12" font-weight="700">f(x) = (2x − 1)/(x − 3)</text>
</svg>
</div>

---

## W7_L7: Continuity of Functions: Definitions, Types of Discontinuity & Theorems

### 1. Intuition: The Unbroken Curve
Intuitively, a function is continuous if you can sketch its complete graph without ever lifting your pen from the page:
* No sudden jumps,
* No empty missing holes,
* No infinite vertical tears.

---

### 2. The 3-Part Formal Test for Continuity at a Point
A function $f$ is **continuous at the point $x = c$** if and only if **all three** of the following conditions are simultaneously met:

$$\boxed{\begin{matrix} \text{\textbf{Condition 1:}} & f(c) \text{ is defined} & (c \in \text{Domain}(f)) \\ \text{\textbf{Condition 2:}} & \lim_{x \to c} f(x) \text{ exists} & (\text{LHL} = \text{RHL} = L) \\ \text{\textbf{Condition 3:}} & \lim_{x \to c} f(x) = f(c) & (\text{The limit equals the function value!}) \end{matrix}}$$

If even one condition fails, $f$ is **discontinuous** at $x = c$.

---

### 3. The 4 Canonical Types of Discontinuity

| Discontinuity Type          | Mathematical Diagnostic                                                        | Visual Description                                                               | Canonical Example                                    |
| :-------------------------- | :----------------------------------------------------------------------------- | :------------------------------------------------------------------------------- | :--------------------------------------------------- |
| **Removable (Hole)**        | $\lim_{x \to c} f(x)$ exists, but $f(c)$ is undefined or $f(c) \ne \lim f(x)$. | The graph is smooth with a single pinhole. Can be "fixed" by defining one point. | $f(x) = \frac{x^2 - 4}{x - 2}$ at $x = 2$            |
| **Jump**                    | $\lim_{x \to c^-} f(x) \ne \lim_{x \to c^+} f(x)$ (both finite).               | The curve abruptly breaks and steps up or down to a new level.                   | $f(x) = \frac{\lvert x \rvert}{x}$ or Step functions |
| **Infinite**                | At least one one-sided limit blows up to $\pm\infty$.                          | Curve climbs or falls along a vertical asymptote.                                | $f(x) = \frac{1}{x - 3}$ at $x = 3$                  |
| **Essential / Oscillatory** | Limit fails to exist due to infinite oscillation.                              | Curve wiggles infinitely fast between bounds near $c$.                           | $f(x) = \sin\left(\frac{1}{x}\right)$ at $x = 0$     |

---

### 4. Continuity of Standard Function Families

> [!TIP] Universal Continuity Theorem
> All standard elementary mathematical functions are **continuous everywhere on their natural domains**:
> 1. **Polynomials:** Continuous on all of $\mathbb{R} = (-\infty, \infty)$.
> 2. **Rational Functions ($P(x)/Q(x)$):** Continuous everywhere where denominator $Q(x) \ne 0$.
> 3. **Root Functions ($\sqrt[n]{x}$):** Continuous on $[0, \infty)$ for even $n$, and on $\mathbb{R}$ for odd $n$.
> 4. **Exponential Functions ($a^x$):** Continuous on all of $\mathbb{R}$.
> 5. **Logarithmic Functions ($\log_a x$):** Continuous on $(0, \infty)$.
> 6. **Trigonometric Functions ($\sin x, \cos x$):** Continuous on all of $\mathbb{R}$.

---

### 5. The Intermediate Value Theorem (IVT)

> [!IMPORTANT] The Intermediate Value Theorem (IVT)
> If $f$ is **continuous on a closed interval $[a, b]$**, and $k$ is any real number strictly between $f(a)$ and $f(b)$, then **there exists at least one number $c \in (a, b)$ such that**:
> 
> $$\boxed{f(c) = k}$$

* **Analogy:** If you hike up a mountain trail from elevation $1,000\text{ m}$ to $3,000\text{ m}$ along a continuous path, you MUST pass through every single altitude in between. You cannot magically teleport from $1,999\text{ m}$ to $2,001\text{ m}$ without crossing $2,000\text{ m}$!

#### Bolzano's Theorem for Root Finding:
If $f$ is continuous on $[a, b]$ and $f(a)$ and $f(b)$ have **opposite signs** ($f(a) \cdot f(b) < 0$):
* Then there exists at least one real root $c \in (a, b)$ where:
  $$\mathbf{f(c) = 0}$$
* This theorem is the mathematical foundation of the **Bisection Algorithm** used in scientific computing to find numerical roots!

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 620 250" width="620" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="600" height="230" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>

  <!-- Axis -->
  <line x1="30" y1="150" x2="570" y2="150" stroke="currentColor" stroke-width="1.2" opacity="0.4"/>
  <line x1="80" y1="220" x2="80" y2="30" stroke="currentColor" stroke-width="1.2" opacity="0.4"/>
  <text x="575" y="154" fill="currentColor" opacity="0.6" font-size="11">X</text>
  <text x="80" y="24" fill="currentColor" opacity="0.6" font-size="11" text-anchor="middle">Y</text>

  <!-- Continuous curve from a below to b above -->
  <path d="M 140 190 C 220 180, 260 80, 480 50" fill="none" stroke="#34d399" stroke-width="2.6"/>

  <!-- Points a and b -->
  <circle cx="140" cy="190" r="4.5" fill="#f43f5e"/>
  <text x="140" y="210" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">a (f(a) &lt; 0)</text>

  <circle cx="480" cy="50" r="4.5" fill="#38bdf8"/>
  <text x="480" y="40" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">b (f(b) &gt; 0)</text>

  <!-- Guaranteed root c crossing axis -->
  <circle cx="280" cy="150" r="5" fill="#fbbf24"/>
  <text x="280" y="170" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">c (f(c) = 0)</text>
  <text x="350" y="135" fill="#fbbf24" font-size="10.5">Must cross X-axis!</text>
</svg>
</div>

---

## Applied Problem Tutorials on Limits and Continuity (W7_T1 – W7_T7)

These tutorial problems reflect the problem-solving and graded assignment material from Week 7.

### 1. W7_T1: Sequence Limits & Long-Term Behavior

**Problem:** Find the limit of the sequence:
$$a_n = \frac{4n^2 - 3n + 7}{2n^2 + 5n - 1}$$

**Solution:**
1. This is a ratio of degree-2 polynomials in $n$.
2. Divide numerator and denominator by the highest power $n^2$:
   $$a_n = \frac{\frac{4n^2}{n^2} - \frac{3n}{n^2} + \frac{7}{n^2}}{\frac{2n^2}{n^2} + \frac{5n}{n^2} - \frac{1}{n^2}} = \frac{4 - \frac{3}{n} + \frac{7}{n^2}}{2 + \frac{5}{n} - \frac{1}{n^2}}$$
3. Apply the reciprocal limit law ($\lim_{n \to \infty} \frac{1}{n} = 0$):
   $$\lim_{n \to \infty} a_n = \frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = \mathbf{2}$$
* The sequence converges to $2$.

---

### 2. W7_T2: Indeterminate Forms with Factorization & Radicals

**Problem:** Evaluate the limit:
$$L = \lim_{x \to 4} \frac{x^2 - 16}{\sqrt{x} - 2}$$

**Solution:**
* Direct substitution gives $\frac{16 - 16}{\sqrt{4} - 2} = \frac{0}{0}$ (Indeterminate).
* Method A (Factoring via Difference of Squares):
  Notice that $x - 4 = (\sqrt{x})^2 - 2^2 = (\sqrt{x} - 2)(\sqrt{x} + 2)$:
  $$\frac{x^2 - 16}{\sqrt{x} - 2} = \frac{(x - 4)(x + 4)}{\sqrt{x} - 2} = \frac{(\sqrt{x} - 2)(\sqrt{x} + 2)(x + 4)}{\sqrt{x} - 2}$$
* Cancel the vanishing factor $(\sqrt{x} - 2)$:
  $$L = \lim_{x \to 4} (\sqrt{x} + 2)(x + 4) = (\sqrt{4} + 2)(4 + 4) = (2 + 2)(8) = 4 \times 8 = \mathbf{32}$$

---

### 3. W7_T3: One-Sided Limits on Piecewise Functions with Absolute Values

**Problem:** Let $f(x) = \frac{x^2 - 9}{|x - 3|}$.
1. Find $\lim_{x \to 3^+} f(x)$.
2. Find $\lim_{x \to 3^-} f(x)$.
3. Does $\lim_{x \to 3} f(x)$ exist?

**Solution:**
* Factor the numerator: $x^2 - 9 = (x - 3)(x + 3)$.
* **Part 1 (Right-Hand Limit $x \to 3^+$):**
  When $x > 3$, $x - 3 > 0$, so $|x - 3| = +(x - 3)$:
  $$\lim_{x \to 3^+} \frac{(x - 3)(x + 3)}{x - 3} = \lim_{x \to 3^+} (x + 3) = 3 + 3 = \mathbf{6}$$
* **Part 2 (Left-Hand Limit $x \to 3^-$):**
  When $x < 3$, $x - 3 < 0$, so $|x - 3| = -(x - 3)$:
  $$\lim_{x \to 3^-} \frac{(x - 3)(x + 3)}{-(x - 3)} = \lim_{x \to 3^-} -(x + 3) = -(3 + 3) = \mathbf{-6}$$
* **Part 3 (Two-Sided Limit):**
  Since $\text{LHL} = -6 \ne +6 = \text{RHL}$:
  $$\mathbf{\lim_{x \to 3} f(x) \quad \text{DOES NOT EXIST (DNE)}}$$

---

### 4. W7_T4: Standard Trigonometric Limits with Substitutions

**Problem:** Evaluate:
$$L = \lim_{x \to 0} \frac{\sin(5x)}{\sin(3x)}$$

**Solution:**
1. Direct substitution yields $\frac{\sin 0}{\sin 0} = \frac{0}{0}$.
2. Divide numerator and denominator by $x$:
   $$L = \lim_{x \to 0} \frac{\frac{\sin(5x)}{x}}{\frac{\sin(3x)}{x}}$$
3. Multiply and balance the constants:
   $$\frac{\sin(5x)}{x} = 5 \cdot \frac{\sin(5x)}{5x} \quad \text{and} \quad \frac{\sin(3x)}{x} = 3 \cdot \frac{\sin(3x)}{3x}$$
4. Since $x \to 0 \implies 5x \to 0$ and $3x \to 0$, apply the standard limit $\lim_{u \to 0} \frac{\sin u}{u} = 1$:
   $$L = \frac{5 \cdot 1}{3 \cdot 1} = \mathbf{\frac{5}{3}}$$

---

### 5. W7_T5: Limits at Infinity for Radical Differences

**Problem:** Evaluate:
$$L = \lim_{x \to \infty} \left(\sqrt{x^2 + 6x} - x\right)$$

**Solution:**
* Direct evaluation yields $[\infty - \infty]$ (Indeterminate).
* Rationalize by multiplying and dividing by the conjugate $\left(\sqrt{x^2 + 6x} + x\right)$:
  $$L = \lim_{x \to \infty} \frac{(\sqrt{x^2 + 6x} - x)(\sqrt{x^2 + 6x} + x)}{\sqrt{x^2 + 6x} + x}$$
  $$= \lim_{x \to \infty} \frac{(x^2 + 6x) - x^2}{\sqrt{x^2 + 6x} + x} = \lim_{x \to \infty} \frac{6x}{\sqrt{x^2 + 6x} + x}$$
* Factor $x$ out of the square root ($\sqrt{x^2 + 6x} = \sqrt{x^2(1 + 6/x)} = x\sqrt{1 + 6/x}$ for $x > 0$):
  $$= \lim_{x \to \infty} \frac{6x}{x\left(\sqrt{1 + \frac{6}{x}} + 1\right)} = \lim_{x \to \infty} \frac{6}{\sqrt{1 + \frac{6}{x}} + 1}$$
* Since $\lim_{x \to \infty} \frac{6}{x} = 0$:
  $$L = \frac{6}{\sqrt{1 + 0} + 1} = \frac{6}{1 + 1} = \frac{6}{2} = \mathbf{3}$$

---

### 6. W7_T6: Enforcing Continuity by Finding Unknown Parameters

**Problem:** Find the values of constants $a$ and $b$ such that the function $f(x)$ is continuous everywhere on $\mathbb{R}$:
$$f(x) = \begin{cases} 2x + 1 & \text{if } x < 1 \\ ax + b & \text{if } 1 \le x < 3 \\ x^2 - 2 & \text{if } x \ge 3 \end{cases}$$

**Solution:**
1. The individual pieces are linear and quadratic polynomials, which are continuous everywhere.
2. We must enforce continuity at the two "border transition points": $x = 1$ and $x = 3$.
3. **Continuity at $x = 1$:**
   * $\text{LHL} = \lim_{x \to 1^-} (2x + 1) = 2(1) + 1 = 3$
   * $\text{RHL} = \lim_{x \to 1^+} (ax + b) = a(1) + b = a + b$
   * $f(1) = a(1) + b = a + b$
   * Equating:
     $$\mathbf{a + b = 3} \quad \text{--- (Equation 1)}$$
4. **Continuity at $x = 3$:**
   * $\text{LHL} = \lim_{x \to 3^-} (ax + b) = 3a + b$
   * $\text{RHL} = \lim_{x \to 3^+} (x^2 - 2) = 3^2 - 2 = 9 - 2 = 7$
   * $f(3) = 3^2 - 2 = 7$
   * Equating:
     $$\mathbf{3a + b = 7} \quad \text{--- (Equation 2)}$$
5. **Solve the Linear System:**
   Subtract Equation 1 from Equation 2:
   $$(3a + b) - (a + b) = 7 - 3 \implies 2a = 4 \implies \mathbf{a = 2}$$
   Substitute $a = 2$ into Equation 1:
   $$2 + b = 3 \implies \mathbf{b = 1}$$
* **Result:** $a = 2, b = 1$ makes $f(x)$ continuous everywhere on $\mathbb{R}$.

---

### 7. W7_T7: Applying the Intermediate Value Theorem (IVT)

**Problem:** Prove that the polynomial equation $x^3 - 3x - 1 = 0$ has a real root in the open interval $(1, 2)$.

**Solution:**
1. Let $f(x) = x^3 - 3x - 1$.
2. Because $f(x)$ is a polynomial, it is continuous on all of $\mathbb{R}$, and therefore **continuous on the closed interval $[1, 2]$**.
3. Evaluate $f$ at the endpoints:
   $$f(1) = 1^3 - 3(1) - 1 = 1 - 3 - 1 = \mathbf{-3} \quad (< 0)$$
   $$f(2) = 2^3 - 3(2) - 1 = 8 - 6 - 1 = \mathbf{+1} \quad (> 0)$$
4. Notice that $f(1) < 0$ and $f(2) > 0$. Zero ($0$) lies strictly between $f(1)$ and $f(2)$:
   $$f(1) = -3 < 0 < 1 = f(2)$$
5. By the **Intermediate Value Theorem (Bolzano's Theorem)**, there exists at least one real number $c \in (1, 2)$ such that:
   $$f(c) = 0 \iff c^3 - 3c - 1 = 0$$
   *(Q.E.D. The equation is guaranteed to have a root between 1 and 2).*

---

## Sequences, Limits & Continuity in Data Science & Machine Learning

In artificial intelligence and data science, limits and continuity are not abstract textbook formalities — they are the operational engine of every training algorithm:

### 1. The Derivative (Gradient) as a Limit
In machine learning, we optimize models by minimizing a Loss Function $L(w)$.  
The **Gradient** $\nabla L(w)$ dictates the direction of steepest ascent, defined as the limit:

$$\boxed{\frac{dL}{dw} = \lim_{h \to 0} \frac{L(w + h) - L(w)}{h}}$$

Without the theory of limits, differentiation would collapse into the undefined fraction $\frac{0}{0}$!

---

### 2. Convergence of Gradient Descent Sequences
In machine learning, model training produces an **infinite sequence of parameter vectors**:

$$w_0, w_1, w_2, w_3, \dots, w_t, w_{t+1}, \dots$$

generated by the iterative recurrence relation:
$$w_{t+1} = w_t - \eta \, \nabla L(w_t)$$
where $\eta > 0$ is the learning rate.
* **Convergence Criterion:** The model is successfully trained if and only if the sequence of weights **converges to a finite limit**:
  $$\lim_{t \to \infty} w_t = w^* \quad \text{where } \nabla L(w^*) = 0$$
* If the learning rate $\eta$ is chosen too large, the sequence **diverges by oscillation**, causing loss explosion!

---

### 3. Why Neural Networks Require Continuous Activation Functions
The celebrated **Backpropagation algorithm** uses the Chain Rule to transmit errors backwards through network layers:
$$\frac{\partial L}{\partial w_1} = \frac{\partial L}{\partial y} \cdot \frac{\partial y}{\partial z} \cdot \frac{\partial z}{\partial w_1}$$
* If an activation function has a **jump discontinuity** (like the old Heaviside step function $H(x)$ used in early Perceptrons), the derivative at the jump does not exist ($\lim \to \infty$), completely halting gradient flow!
* Modern deep learning uses **continuous functions**:
  * **Sigmoid:** $\sigma(z) = \frac{1}{1 + e^{-z}}$ (Smooth, continuous on $\mathbb{R}$).
  * **Tanh:** Continuous everywhere.
  * **ReLU:** $f(z) = \max(0, z)$ (Continuous everywhere, though non-differentiable at the single point $z = 0$).
  * **GELU & Swish:** Smooth, continuously differentiable everywhere.

---

### 4. Vanishing and Exploding Gradients as Asymptotic Limits
In deep architectures with $L$ layers:
$$\text{Gradient Magnitude} \propto \prod_{l=1}^L W_l$$
* If the matrix norms satisfy $\|W_l\| < 1$, as depth $L \to \infty$:
  $$\lim_{L \to \infty} (0.9)^L = 0 \quad \text{(\textbf{Vanishing Gradient Problem})}$$
* If $\|W_l\| > 1$, as depth $L \to \infty$:
  $$\lim_{L \to \infty} (1.2)^L = \infty \quad \text{(\textbf{Exploding Gradient Problem})}$$
Understanding sequence limits led directly to modern architectures like **Residual Connections (ResNets)** and **Layer Normalization**, which maintain bounded gradient limits.

---

## Week 7 Master Summary & Exam Revision Quick Sheet

### Core Concepts & Formulas Summary

| Mathematical Concept | Formal Definition / Condition | Evaluation Method / Test | Key Property / Trap |
| :--- | :--- | :--- | :--- |
| **Sequence Convergence** | $\lim_{n \to \infty} a_n = L$ ($L$ is finite real) | Degree comparison for rational sequences. | Alternating $(-1)^n$ and unbounded sequences diverge. |
| **Limit of Function** | $\lim_{x \to c} f(x) = L$ | Approaching from both sides ($x \ne c$). | $f(c)$ does not need to exist for limit to exist! |
| **Existence of Limit** | $\lim_{x \to c^-} f(x) = \lim_{x \to c^+} f(x) = L$ | $\text{LHL} = \text{RHL}$. | If $\text{LHL} \ne \text{RHL}$, the two-sided limit **DNE**. |
| **Indeterminate Form** $\left[\frac{0}{0}\right]$ | Direct substitution yields $0/0$. | Factor $(x - c)$, rationalize conjugates, or use standard limits. | $\frac{0}{0}$ does NOT mean $0$ or undefined; it means "do more algebra!" |
| **Squeeze Theorem** | $g(x) \le f(x) \le h(x)$ and $\lim g = \lim h = L$ | Sandwiches trapped function. | Bound trigonometric functions: $-1 \le \sin \theta \le 1$. |
| **Standard Trig Limit** | $\lim_{x \to 0} \frac{\sin x}{x} = 1$ | $x$ MUST be in radians. | $\lim_{x \to 0} \frac{\sin(kx)}{x} = k$. |
| **Horizontal Asymptote** | Line $y = L \iff \lim_{x \to \pm\infty} f(x) = L$ | Long-term end behavior as $x \to \pm\infty$. | Reciprocal: $\lim_{x \to \infty} \frac{1}{x^p} = 0$. |
| **Vertical Asymptote** | Line $x = c \iff \lim_{x \to c^\pm} f(x) = \pm\infty$ | Denominator approaches $0$ while numerator $\ne 0$. | Output blows up without bound. |
| **Continuity at a Point** | $\lim_{x \to c} f(x) = f(c)$ | 1. $f(c)$ defined; 2. Limit exists; 3. Limit equals $f(c)$. | All 3 conditions must hold simultaneously! |
| **Intermediate Value Thm** | $f$ continuous on $[a, b] \implies$ attains every value between $f(a)$ and $f(b)$. | Bolzano's root test: $f(a) \cdot f(b) < 0 \implies \exists c$ where $f(c) = 0$. | Requires strict continuity; fails if graph has a jump. |

---

### Top 5 Exam Traps to Avoid in Week 7

> [!CAUTION] Top 5 Pitfalls for Week 7 Tests & Assignments
> 1. **Confusing Limit Existence with Continuity:**
>    * A limit can exist at a hole where the function is completely undefined!
>    * Continuity requires that the limit exists **AND** matches the filled-in value: $\lim_{x \to c} f(x) = f(c)$.
> 2. **Forgetting Absolute Value Branching in One-Sided Limits:**
>    * Remember $|x - c| = +(x - c)$ when approaching from the right ($x \to c^+$), but $|x - c| = -(x - c)$ when approaching from the left ($x \to c^-$)!
> 3. **Treating $\frac{0}{0}$ as Zero or Undefined:**
>    * $\frac{0}{0}$ is an **Indeterminate Form**. It carries no numerical value by itself; you must factor, conjugate, or simplify to find the true underlying limit.
> 4. **Applying the Squeeze Theorem Without Proving Equal Bounds:**
>    * To use $g(x) \le f(x) \le h(x)$, you must verify that $\lim g(x)$ and $\lim h(x)$ converge to the **exact same number $L$**!
> 5. **Applying the Intermediate Value Theorem on Discontinuous Functions:**
>    * IVT guarantees root existence *only* if the function is verified to be continuous across the entire closed interval $[a, b]$. Always check for vertical asymptotes or holes inside $[a, b]$ first!
