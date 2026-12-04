# Week 6: Logarithmic Functions, Properties, Equations & Modeling

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Mathematics 1 (Mathematics for Data Science I)  
> **Playlist Reference:** [Foundational Mathematics Week 6](https://www.youtube.com/playlist?list=PLZ2ps__7DhBbWJi0MKTOAj1ExFoSRrKuV)  
> **Related Notes:** [[Week 1 - Mathematics]], [[Week 2 - Mathematics]], [[Week 3 - Mathematics]], [[Week 4 - Mathematics]], [[Week 5 - Mathematics]]  
> **Target Audience:** Students & Data Science Learners (Intuitive, easy-to-understand explanations with full mathematical rigor, step-by-step derivations, responsive CSS/SVG diagrams, and complete lecture & tutorial coverage)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#Course Orientation Week 6 Thematic Overview|Course Orientation & Week 6 Thematic Overview]]
> 2. [[#W6_L1 Logarithmic Functions Definition Equivalence The Inverse of Exponentials|W6_L1: Logarithmic Functions: Definition, Equivalence & The Inverse of Exponentials]]
> 3. [[#W6_L2 Graphs of Logarithmic Functions Asymptotes Intercepts Base Comparison|W6_L2: Graphs of Logarithmic Functions: Asymptotes, Intercepts & Base Comparison]]
> 4. [[#W6_L3 The Natural Logarithm ln x Common Logarithm log10 x|W6_L3: The Natural Logarithm ($\ln x$) & Common Logarithm ($\log_{10} x$)]]
> 5. [[#W6_L4 Fundamental Laws and Properties of Logarithms|W6_L4: Fundamental Laws and Properties of Logarithms]]
> 6. [[#W6_L5 Transformations of Logarithmic Graphs Domain Analysis|W6_L5: Transformations of Logarithmic Graphs & Domain Analysis]]
> 7. [[#W6_L6 Solving Exponential Logarithmic Equations|W6_L6: Solving Exponential & Logarithmic Equations]]
> 8. [[#W6_L7 Real-World Mathematical Modeling with Logarithms|W6_L7: Real-World Mathematical Modeling with Logarithms]]
> 9. [[#Applied Problem Tutorials on Logarithmic Functions W6_T1 W6_T7|Applied Problem Tutorials on Logarithmic Functions (W6_T1 – W6_T7)]]
> 10. [[#Logarithmic Functions in Data Science Machine Learning|Logarithmic Functions in Data Science & Machine Learning]]
> 11. [[#Week 6 Master Summary Exam Revision Quick Sheet|Week 6 Master Summary & Exam Revision Quick Sheet]]

---

## Course Orientation & Week 6 Thematic Overview

In [[Week 5 - Mathematics]], we explored two foundational ideas:
1. **Exponential Functions ($f(x) = a^x$):** Functions where the variable sits in the exponent, producing explosive growth ($a > 1$) or rapid decay ($0 < a < 1$).
2. **Inverse Functions ($f^{-1}$):** A function can be inverted if and only if it is strictly **one-to-one (injective)**.

Because every standard exponential function $f(x) = a^x$ ($a > 0, a \ne 1$) passes the Horizontal Line Test with flying colors, **it is guaranteed to have a unique inverse function**.

**That inverse function is the Logarithm.**

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 210" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w6-ov-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- Box 1: Inversion of Exponential -->
  <rect x="15" y="25" width="165" height="150" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.8"/>
  <text x="97" y="52" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">1. The Inverse</text>
  <text x="97" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">aʸ = x ⟺ y = logₐ(x)</text>
  <text x="97" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Reverses Powers</text>
  <text x="97" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Domain: (0, ∞)</text>
  <text x="97" y="145" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="middle">Range: (−∞, ∞)</text>

  <!-- Arrow 1 -> 2 -->
  <line x1="180" y1="100" x2="200" y2="100" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w6-ov-arr)"/>

  <!-- Box 2: Graphs & Asymptotes -->
  <rect x="205" y="25" width="165" height="150" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.8"/>
  <text x="287" y="52" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">2. Geometry</text>
  <text x="287" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Reflection across y = x</text>
  <text x="287" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Vertical Asymptote: x = 0</text>
  <text x="287" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">x-intercept at (1, 0)</text>
  <text x="287" y="145" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Growth vs Decay Bases</text>

  <!-- Arrow 2 -> 3 -->
  <line x1="370" y1="100" x2="390" y2="100" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w6-ov-arr)"/>

  <!-- Box 3: Algebraic Laws -->
  <rect x="395" y="25" width="165" height="150" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.8"/>
  <text x="477" y="52" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">3. Laws of Logs</text>
  <text x="477" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Product, Quotient, Power</text>
  <text x="477" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">log(xy) = log x + log y</text>
  <text x="477" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Change of Base Formula</text>
  <text x="477" y="145" fill="#a78bfa" font-size="11" font-weight="600" text-anchor="middle">Turns × into +</text>

  <!-- Arrow 3 -> 4 -->
  <line x1="560" y1="100" x2="580" y2="100" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w6-ov-arr)"/>

  <!-- Box 4: Modeling & Data Science -->
  <rect x="585" y="25" width="160" height="150" rx="10" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.8"/>
  <text x="665" y="52" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">4. Modeling &amp; ML</text>
  <text x="665" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Richter, Decibel, pH</text>
  <text x="665" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Log-Likelihood &amp; MLE</text>
  <text x="665" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Cross-Entropy Loss</text>
  <text x="665" y="145" fill="#fbbf24" font-size="11" font-weight="600" text-anchor="middle">Data Normalization</text>
</svg>
</div>

---

## W6_L1: Logarithmic Functions: Definition, Equivalence & The Inverse of Exponentials

### 1. Intuition: Asking the Inverse Question
In elementary algebra:
* If you are asked: *"What is $2^3$?"* $\implies$ You compute $2 \times 2 \times 2 = \mathbf{8}$.
* But what if someone asks the reverse question:  
  **"To what power must we raise $2$ to obtain $8$?"**

The answer is **$3$**. The mathematical operator designed specifically to extract this exponent is called the **Logarithm**:

$$\log_2(8) = 3 \quad \iff \quad 2^3 = 8$$

* Read aloud as: *"The logarithm of $8$ to the base $2$ equals $3$."*

---

### 2. Formal Mathematical Definition
Let $a$ be a positive real number different from $1$ ($a > 0, a \ne 1$).  
The **Logarithmic Function with base $a$**, denoted $\log_a$, is defined as:

$$\boxed{y = \log_a(x) \quad \iff \quad a^y = x}$$

* $a$ is the **base** of the logarithm ($a > 0$ and $a \ne 1$).
* $x$ is the **argument** (or input) of the logarithm.
* $y$ is the **exponent** (or power).

> [!IMPORTANT] The Golden Rule of Logarithms
> A logarithm is simply an **exponent**!
> Whenever you see $\log_a(x)$, read it in your head as:
> *"What exponent on base $a$ produces $x$?"*

---

### 3. Why Must the Base $a > 0$ and $a \ne 1$?
The base of a logarithm inherits the exact same restrictions as the exponential function from [[Week 5 - Mathematics]]:
1. **If $a < 0$:** Negative bases like $(-2)^y = x$ yield non-real outputs for fractional exponents (e.g., $(-2)^{1/2} = \sqrt{-2} = i\sqrt{2} \notin \mathbb{R}$).
2. **If $a = 1$:** $1^y = 1$ for all real numbers $y$. It cannot produce any number other than $1$. If $x = 5$, $1^y = 5$ has no solution; if $x = 1$, $1^y = 1$ has infinitely many solutions. Thus, $a = 1$ is prohibited.
3. **If $a = 0$:** $0^y = 0$ for all $y > 0$, so no inverse function exists.

---

### 4. Why Must the Argument $x > 0$? (The Domain Constraint)
Recall the fundamental property of exponentials from [[Week 5 - Mathematics]]:
$$a^y > 0 \quad \text{for all } y \in \mathbb{R}$$
Because $x = a^y$ and $a^y$ is strictly positive:

$$\boxed{\text{Argument } x > 0 \text{ strictly}}$$

> [!WARNING] The Zero and Negative Argument Trap
> * $\log_a(0)$ is **UNDEFINED** (no real power of a positive number can yield zero: $a^y \ne 0$).
> * $\log_a(\text{negative number})$ is **UNDEFINED in the real numbers** $\mathbb{R}$.
> 
> Whenever you solve logarithmic equations or analyze functions, **every argument inside a logarithm must be strictly greater than zero**!

---

### 5. Domain and Range Swapping
Because the logarithmic function $y = \log_a(x)$ is the exact inverse of $y = a^x$:

$$\boxed{\text{Domain}(\log_a) = \text{Range}(a^x) = (0, \infty)}$$

$$\boxed{\text{Range}(\log_a) = \text{Domain}(a^x) = (-\infty, \infty) = \mathbb{R}}$$

---

### 6. Converting Fluently Between Exponential and Logarithmic Forms

| Logarithmic Form: $\log_a(x) = y$ | Exponential Form: $a^y = x$ | Thought Process: "Base to the power equals argument" |
| :--- | :--- | :--- |
| $\log_{10}(1000) = 3$ | $10^3 = 1000$ | $10$ cubed gives $1000$ |
| $\log_2(32) = 5$ | $2^5 = 32$ | $2$ to the fifth power is $32$ |
| $\log_3(81) = 4$ | $3^4 = 81$ | $3$ to the fourth power is $81$ |
| $\log_5\left(\frac{1}{25}\right) = -2$ | $5^{-2} = \frac{1}{25}$ | Negative exponent produces reciprocal fraction |
| $\log_{16}(4) = \frac{1}{2}$ | $16^{1/2} = \sqrt{16} = 4$ | Fractional exponent $1/2$ represents square root |
| $\log_7(1) = 0$ | $7^0 = 1$ | Any non-zero base raised to power $0$ is $1$ |
| $\log_b(b) = 1$ | $b^1 = b$ | Any base raised to power $1$ equals itself |

---

### 7. The Two Inverse Identity Cancellation Laws
Because $f(x) = a^x$ and $g(x) = \log_a(x)$ are inverse functions, applying them in series cancels them out completely:

1. **Logarithm of an Exponential:**
   $$\boxed{\log_a(a^x) = x \quad \text{for all } x \in \mathbb{R}}$$
   * *Example:* $\log_2(2^{17}) = 17$, $\log_{10}(10^{-4.5}) = -4.5$, $\ln(e^x) = x$.

2. **Exponential of a Logarithm:**
   $$\boxed{a^{\log_a(x)} = x \quad \text{for all } x > 0}$$
   * *Example:* $2^{\log_2(9)} = 9$, $10^{\log_{10}(142)} = 142$, $e^{\ln(5)} = 5$.

---

## W6_L2: Graphs of Logarithmic Functions: Asymptotes, Intercepts & Base Comparison

### 1. Geometric Construction: Reflection Across $y = x$
In [[Week 5 - Mathematics]], we proved that the graph of an inverse function is the geometric reflection of the original curve across the line $y = x$.
Every coordinate pair $(x, y)$ on the exponential curve $y = a^x$ swaps places to become $(y, x)$ on the logarithmic curve $y = \log_a(x)$:

| Point on Exponential $y = a^x$ | Point on Logarithmic $y = \log_a(x)$ | Geometric Significance |
| :---: | :---: | :--- |
| $(0, 1)$ | $(1, 0)$ | $X$-intercept is always $(1, 0)$ because $\log_a(1) = 0$. |
| $(1, a)$ | $(a, 1)$ | At $x = a$, the logarithmic output is $1$. |
| $\left(-1, \frac{1}{a}\right)$ | $\left(\frac{1}{a}, -1\right)$ | At $x = \frac{1}{a}$, the logarithmic output is $-1$. |
| Horizontal Asymptote: $y = 0$ | **Vertical Asymptote: $x = 0$** | The curve approaches the vertical $Y$-axis without ever touching it. |

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 340" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w6-log-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.6"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="700" height="320" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>

  <!-- Axes -->
  <line x1="50" y1="270" x2="670" y2="270" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w6-log-arr)"/>
  <line x1="160" y1="310" x2="160" y2="30" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w6-log-arr)"/>
  <text x="675" y="274" fill="currentColor" opacity="0.6" font-size="11">X</text>
  <text x="160" y="24" fill="currentColor" opacity="0.6" font-size="11" text-anchor="middle">Y</text>

  <!-- Line of Reflection y = x -->
  <line x1="110" y1="320" x2="430" y2="40" stroke="#fbbf24" stroke-width="1.6" stroke-dasharray="6,4"/>
  <text x="440" y="45" fill="#fbbf24" font-size="12" font-weight="700">y = x</text>

  <!-- Exponential Curve y = 2^x in Green -->
  <path d="M 60 268 C 110 266, 140 250, 160 215 C 180 180, 205 125, 230 65" fill="none" stroke="#34d399" stroke-width="2.6"/>
  <text x="240" y="75" fill="#34d399" font-size="12" font-weight="700">y = 2ˣ</text>

  <!-- Logarithmic Curve y = log_2(x) in Blue -->
  <path d="M 162 310 C 164 260, 180 230, 215 215 C 250 195, 305 170, 365 145" fill="none" stroke="#38bdf8" stroke-width="2.6"/>
  <text x="375" y="150" fill="#38bdf8" font-size="12" font-weight="700">y = log₂(x)</text>

  <!-- Vertical Asymptote Line x = 0 (Highlighted in Red) -->
  <line x1="160" y1="60" x2="160" y2="310" stroke="#f43f5e" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="145" y="140" fill="#f43f5e" font-size="10.5" text-anchor="end">Vert. Asymptote: x = 0</text>

  <!-- Key Paired Points -->
  <!-- (0, 1) and (1, 0) -->
  <circle cx="160" cy="215" r="4.5" fill="#34d399"/>
  <text x="145" y="210" fill="#34d399" font-size="11" font-weight="700" text-anchor="end">(0, 1)</text>
  <circle cx="215" cy="270" r="4.5" fill="#38bdf8"/>
  <text x="215" y="290" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">(1, 0)</text>

  <!-- (1, 2) and (2, 1) -->
  <circle cx="188" cy="160" r="4" fill="#34d399"/>
  <text x="175" y="155" fill="#34d399" font-size="10.5" text-anchor="end">(1, 2)</text>
  <circle cx="270" cy="188" r="4" fill="#38bdf8"/>
  <text x="282" y="195" fill="#38bdf8" font-size="10.5">(2, 1)</text>

  <!-- Connecting dashed lines between paired points -->
  <line x1="160" y1="215" x2="215" y2="270" stroke="#fbbf24" stroke-width="1.2" stroke-dasharray="3,3"/>
  <line x1="188" y1="160" x2="270" y2="188" stroke="#fbbf24" stroke-width="1.2" stroke-dasharray="3,3"/>

  <!-- Informational Callout Box -->
  <rect x="460" y="180" width="230" height="120" rx="8" fill="currentColor" fill-opacity="0.04" stroke="currentColor" stroke-opacity="0.15"/>
  <text x="575" y="202" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">Log Graph Anatomy (a &gt; 1)</text>
  <text x="470" y="224" fill="currentColor" opacity="0.85" font-size="11">• Domain: (0, ∞) [x &gt; 0 only]</text>
  <text x="470" y="244" fill="currentColor" opacity="0.85" font-size="11">• Range: (−∞, ∞) [All ℝ]</text>
  <text x="470" y="264" fill="currentColor" opacity="0.85" font-size="11">• x-intercept: (1, 0)</text>
  <text x="470" y="284" fill="currentColor" opacity="0.85" font-size="11">• Strictly Increasing &amp; Injective</text>
</svg>
</div>

---

### 2. Base Comparison: Growth ($a > 1$) vs Decay ($0 < a < 1$)

Just like exponential curves, logarithmic curves have two distinct shapes depending on whether $a > 1$ or $0 < a < 1$:

| Feature | Base $a > 1$ (e.g., $y = \log_2 x$, $y = \ln x$) | Base $0 < a < 1$ (e.g., $y = \log_{1/2} x$) |
| :--- | :--- | :--- |
| **Monotonicity** | **Strictly Increasing** | **Strictly Decreasing** |
| **Near Zero ($x \to 0^+$)** | $y \to -\infty$ (Plunges downward along $Y$-axis) | $y \to +\infty$ (Shoots upward along $Y$-axis) |
| **As $x \to +\infty$** | $y \to +\infty$ (Grows without bound, very slowly) | $y \to -\infty$ (Dives downward without bound) |
| **Vertical Asymptote** | Line $x = 0$ ($Y$-axis) | Line $x = 0$ ($Y$-axis) |
| **$x$-Intercept** | $(1, 0)$ | $(1, 0)$ |
| **Curvature** | Concave Downward ($\cap$) | Concave Upward ($\cup$) |

> [!TIP] The Extremely Slow Growth of Logarithms
> Although $\log_a(x) \to \infty$ as $x \to \infty$, it grows **slower than any positive power of $x$**!
> * $\log_{10}(10) = 1$
> * $\log_{10}(1,000,000) = 6$
> * $\log_{10}(1,000,000,000,000) = 12$
> You must multiply $x$ by a factor of a trillion just to add $12$ units to the output! This flattening behavior makes logarithms ideal for compressing astronomical ranges into human-readable numbers.

---

## W6_L3: The Natural Logarithm ($\ln x$) & Common Logarithm ($\log_{10} x$)

In science, finance, and engineering, two specific logarithmic bases are used so frequently that they have special names and notation.

### 1. The Common Logarithm ($\log_{10} x$ or simply $\log x$)
* **Base:** $a = 10$ (our everyday base-10 decimal number system).
* **Notation:** When no base is written in engineering and applied mathematics, base 10 is understood:
  $$\boxed{\log(x) \equiv \log_{10}(x)}$$
* **Historical Significance:** Before calculators existed, Scottish mathematician John Napier (~1614) invented logarithm tables with base 10. Navigators, astronomers, and engineers used log tables to convert monstrous multi-digit multiplications into simple additions!

---

### 2. The Natural Logarithm ($\ln x \equiv \log_e x$)
* **Base:** Euler's constant $e \approx 2.718281828...$ (introduced in [[Week 5 - Mathematics]]).
* **Notation:** Derived from the Latin *logarithmus naturalis*:
  $$\boxed{\ln(x) \equiv \log_e(x)}$$

#### Fundamental Identity Properties of $\ln(x)$:
1. $\ln(1) = 0$ (because $e^0 = 1$)
2. $\ln(e) = 1$ (because $e^1 = e$)
3. $\ln(e^x) = x$ for all $x \in \mathbb{R}$
4. $e^{\ln(x)} = x$ for all $x > 0$

> [!NOTE] Why is it Called "Natural"?
> In higher mathematics and calculus, base $e$ is the only base whose derivative has no messy proportionality constant:
> $$\frac{d}{dx}[\ln x] = \frac{1}{x}$$
> For any other base, $\frac{d}{dx}[\log_a x] = \frac{1}{x \ln a}$. Base $e$ is nature's own coordinate system for rates of change!

---

## W6_L4: Fundamental Laws and Properties of Logarithms

The true power of logarithms lies in their ability to **downgrade arithmetic complexity**:
* Multiplication transforms into **Addition**.
* Division transforms into **Subtraction**.
* Exponentiation transforms into **Multiplication**.

### 1. The 3 Primary Laws of Logarithms
For any positive real numbers $M, N > 0$, base $a > 0, a \ne 1$, and real exponent $p \in \mathbb{R}$:

$$\boxed{\text{\textbf{Law 1 (Product Rule):}} \quad \log_a(M \cdot N) = \log_a(M) + \log_a(N)}$$

$$\boxed{\text{\textbf{Law 2 (Quotient Rule):}} \quad \log_a\left(\frac{M}{N}\right) = \log_a(M) - \log_a(N)}$$

$$\boxed{\text{\textbf{Law 3 (Power Rule):}} \quad \log_a(M^p) = p \cdot \log_a(M)}$$

---

### 2. Complete Mathematical Proofs of the 3 Laws

> [!NOTE] Proof of Law 1 (Product Rule)
> 1. Let $x = \log_a(M)$ and $y = \log_a(N)$.
> 2. Convert each statement to exponential form:
>    $$M = a^x \quad \text{and} \quad N = a^y$$
> 3. Multiply $M$ and $N$ together:
>    $$M \cdot N = a^x \cdot a^y = a^{x + y} \quad (\text{by laws of exponents})$$
> 4. Convert this resulting statement back into logarithmic form:
>    $$\log_a(M \cdot N) = x + y$$
> 5. Substitute back $x = \log_a(M)$ and $y = \log_a(N)$:
>    $$\mathbf{\log_a(M \cdot N) = \log_a(M) + \log_a(N)} \quad \blacksquare$$

> [!NOTE] Proof of Law 2 (Quotient Rule)
> 1. Using the same substitution: $M = a^x$ and $N = a^y$.
> 2. Divide $M$ by $N$:
>    $$\frac{M}{N} = \frac{a^x}{a^y} = a^{x - y} \quad (\text{by laws of exponents})$$
> 3. Convert back to logarithmic form:
>    $$\log_a\left(\frac{M}{N}\right) = x - y = \mathbf{\log_a(M) - \log_a(N)} \quad \blacksquare$$

> [!NOTE] Proof of Law 3 (Power Rule)
> 1. Let $x = \log_a(M) \implies M = a^x$.
> 2. Raise both sides to the power $p$:
>    $$M^p = (a^x)^p = a^{p \cdot x}$$
> 3. Convert back to logarithmic form:
>    $$\log_a(M^p) = p \cdot x = \mathbf{p \cdot \log_a(M)} \quad \blacksquare$$

---

### 3. Critical Logarithmic Traps (What is NOT True)

> [!CAUTION] The 4 Most Dangerous Student Errors
> 1. **Sum of Arguments $\ne$ Sum of Logs:**
>    $$\log_a(M + N) \ne \log_a(M) + \log_a(N)$$
>    *(There is NO formula to expand $\log_a(M + N)$! Leave it as is).*
> 2. **Quotient of Logs $\ne$ Log of Difference:**
>    $$\frac{\log_a(M)}{\log_a(N)} \ne \log_a(M - N) \quad \text{and} \quad \frac{\log_a(M)}{\log_a(N)} \ne \log_a\left(\frac{M}{N}\right)$$
>    *(The quotient of two separate logarithms is a Change of Base, not a subtraction!)*
> 3. **Power of the Entire Log $\ne$ Power of Argument:**
>    $$[\log_a(M)]^p \ne p \log_a(M)$$
>    *$(\log_2 8)^2 = 3^2 = 9$, whereas $\log_2(8^2) = \log_2(64) = 6 \ne 9$!*
> 4. **Log of Zero or Negative Numbers:**
>    $$\log_a(0) = \text{undefined}, \quad \log_a(-5) = \text{undefined in } \mathbb{R}$$

---

### 4. The Change of Base Formula

Calculators and programming libraries typically provide built-in keys only for $\ln x$ (base $e$) and $\log_{10} x$ (base $10$). How do you compute a logarithm with an arbitrary base like $\log_3(50)$?

> [!IMPORTANT] The Change of Base Formula
> For any valid bases $a, b > 0$ ($a, b \ne 1$) and any argument $x > 0$:
> 
> $$\boxed{\log_a(x) = \frac{\log_b(x)}{\log_b(a)} = \frac{\ln x}{\ln a} = \frac{\log_{10} x}{\log_{10} a}}$$

#### Derivation:
1. Let $y = \log_a(x) \implies a^y = x$.
2. Take the logarithm with new base $b$ on both sides:
   $$\log_b(a^y) = \log_b(x)$$
3. Apply the Power Rule (bring down $y$):
   $$y \cdot \log_b(a) = \log_b(x)$$
4. Solve for $y$:
   $$y = \frac{\log_b(x)}{\log_b(a)} \implies \mathbf{\log_a(x) = \frac{\log_b(x)}{\log_b(a)}} \quad \blacksquare$$

#### Special Corollary: The Reciprocal Base Rule
Setting $x = b$:
$$\boxed{\log_a(b) = \frac{1}{\log_b(a)}}$$
* *Example:* If $\log_2(5) \approx 2.3219$, then $\log_5(2) = \frac{1}{2.3219} \approx 0.4307$.

---

## W6_L5: Transformations of Logarithmic Graphs & Domain Analysis

### 1. General Transformed Equation
Given the base logarithmic function $y = \log_a(x)$, we can express any transformed logarithmic curve as:

$$F(x) = c \cdot \log_a(b(x - h)) + k$$

1. **Horizontal Shift ($x - h$):**
   * The vertical asymptote shifts from $x = 0$ to the vertical line $\mathbf{x = h}$.
   * The domain becomes $\mathbf{(h, \infty)}$ (if $b > 0$) or $\mathbf{(-\infty, h)}$ (if $b < 0$).
2. **Vertical Shift ($+k$):**
   * Shifts the curve up by $k$ units (if $k > 0$) or down (if $k < 0$).
   * The reference point $(1, 0)$ shifts to $(h + 1, k)$.
3. **Horizontal Reflection ($\log_a(-x)$):**
   * Flips the curve across the vertical $Y$-axis. Domain is $(-\infty, 0)$.
4. **Vertical Reflection ($-\log_a(x)$):**
   * Flips the curve upside down across the horizontal $X$-axis.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 680 260" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w6-trans-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.6"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="660" height="240" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>

  <!-- Axes -->
  <line x1="30" y1="200" x2="640" y2="200" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w6-trans-arr)"/>
  <line x1="100" y1="240" x2="100" y2="25" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w6-trans-arr)"/>
  <text x="645" y="204" fill="currentColor" opacity="0.6" font-size="11">X</text>
  <text x="100" y="20" fill="currentColor" opacity="0.6" font-size="11" text-anchor="middle">Y</text>

  <!-- Shifted Asymptote x = 3 in Red -->
  <line x1="220" y1="30" x2="220" y2="235" stroke="#f43f5e" stroke-width="2" stroke-dasharray="5,4"/>
  <text x="220" y="248" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Asymptote: x = 3</text>

  <!-- Curve: f(x) = log_2(x - 3) + 1 -->
  <!-- At x = 4, y = log2(1) + 1 = 1 -->
  <!-- At x = 5, y = log2(2) + 1 = 2 -->
  <!-- At x = 7, y = log2(4) + 1 = 3 -->
  <!-- At x = 3.5, y = log2(0.5) + 1 = 0 -->
  <path d="M 223 235 C 226 190, 245 150, 280 135 C 340 115, 460 90, 580 75" fill="none" stroke="#38bdf8" stroke-width="2.6"/>
  <text x="590" y="78" fill="#38bdf8" font-size="12" font-weight="700">y = log₂(x − 3) + 1</text>

  <!-- Key anchor points -->
  <circle cx="280" cy="135" r="4.5" fill="#fbbf24"/>
  <text x="290" y="132" fill="#fbbf24" font-size="11" font-weight="700">(4, 1)</text>

  <circle cx="340" cy="100" r="4" fill="#38bdf8"/>
  <text x="350" y="98" fill="#38bdf8" font-size="10.5">(5, 2)</text>

  <circle cx="250" cy="200" r="4" fill="#34d399"/>
  <text x="250" y="218" fill="#34d399" font-size="10.5" text-anchor="middle">x-int: (3.5, 0)</text>
</svg>
</div>

---

### 2. Systematic Domain Analysis for Complex Arguments
To find the domain of any logarithmic expression, formulate an inequality stating that **the entire expression inside the logarithm must be strictly positive**:

$$\text{Domain of } \log_a(g(x)) \iff \boxed{g(x) > 0}$$

#### Worked Examples:

> [!EXAMPLE] Example 1: Rational Argument $\log\left(\frac{x - 4}{x + 2}\right)$
> * Condition: $\frac{x - 4}{x + 2} > 0$.
> * Critical boundary points: $x = 4$ (numerator zero) and $x = -2$ (denominator zero).
> * Sign Chart Analysis:
>   * When $x < -2$: $\frac{(-)}{(-)} = (+) > 0 \checkmark$
>   * When $-2 < x < 4$: $\frac{(-)}{(+)} = (-) < 0 \times$
>   * When $x > 4$: $\frac{(+)}{(+)} = (+) > 0 \checkmark$
> * **Domain:** $(-\infty, -2) \cup (4, \infty)$.

> [!EXAMPLE] Example 2: Radical with Logarithm $\sqrt{\log_2(x - 5)}$
> * This expression has **two nested constraints**:
>   1. **Inside the log:** Argument must be strictly positive:
>      $$x - 5 > 0 \implies x > 5 \implies (5, \infty)$$
>   2. **Inside the square root:** The entire radical argument must be non-negative ($\ge 0$):
>      $$\log_2(x - 5) \ge 0$$
>      Rewrite $0$ as $\log_2(1)$:
>      $$\log_2(x - 5) \ge \log_2(1) \implies x - 5 \ge 1 \implies x \ge 6$$
> * **Final Domain:** Intersect both conditions:
>   $$(5, \infty) \cap [6, \infty) = \mathbf{[6, \infty)}$$

---

## W6_L6: Solving Exponential & Logarithmic Equations

### 1. Types of Logarithmic Equations & Solution Strategies

#### Strategy A: Single Logarithm Equated to a Constant
$$\boxed{\log_a(g(x)) = c \iff g(x) = a^c}$$

* **Example:** Solve $\log_3(2x - 5) = 4$.
  $$2x - 5 = 3^4 = 81$$
  $$2x = 86 \implies \mathbf{x = 43}$$
  *Check validity:* $2(43) - 5 = 81 > 0 \checkmark$. Valid solution!

---

#### Strategy B: Two Logarithms Equated (One-to-One Property)
$$\boxed{\log_a(u) = \log_a(v) \iff u = v \quad (u > 0, v > 0)}$$

* **Example:** Solve $\log_5(x^2 - 6) = \log_5(x)$.
  $$x^2 - 6 = x \implies x^2 - x - 6 = 0$$
  $$(x - 3)(x + 2) = 0 \implies x = 3 \quad \text{or} \quad x = -2$$
  * **Mandatory Check in Original Equation:**
    * For $x = 3$: $\log_5(3^2 - 6) = \log_5(3) \checkmark$ (both arguments $> 0$).
    * For $x = -2$: $\log_5(-2)$ is **undefined**!
  * Therefore, $x = -2$ is an **Extraneous Solution**.
  * **True Solution:** $\mathbf{x = 3}$.

---

#### Strategy C: Multiple Logarithms on One Side (Condensing First)
Use the product/quotient laws to combine multiple logs into a single logarithm before converting:

* **Example:** Solve $\log_2(x) + \log_2(x - 2) = 3$.
  * Step 1: Condense using Product Rule:
    $$\log_2(x(x - 2)) = 3$$
  * Step 2: Convert to exponential form:
    $$x(x - 2) = 2^3 = 8$$
    $$x^2 - 2x - 8 = 0$$
  * Step 3: Factor:
    $$(x - 4)(x + 2) = 0 \implies x = 4 \quad \text{or} \quad x = -2$$
  * Step 4: Check original expressions:
    * For $x = 4$: $\log_2(4) + \log_2(2) = 2 + 1 = 3 \checkmark$.
    * For $x = -2$: $\log_2(-2)$ is undefined $\times$ (**extraneous**).
  * **Result:** $\mathbf{x = 4}$.

---

### 2. Solving Exponential Equations with Unequal Bases
When an exponential equation cannot be rewritten using a common base (e.g., $3^x = 7$), **take the natural logarithm ($\ln$) on both sides**:

$$\boxed{a^{g(x)} = b^{h(x)} \iff \ln(a^{g(x)}) = \ln(b^{h(x)}) \iff g(x) \ln a = h(x) \ln b}$$

#### Worked Problem:
Solve $5^{2x - 1} = 3^{x + 2}$ for $x$.
1. Take natural log of both sides:
   $$\ln(5^{2x - 1}) = \ln(3^{x + 2})$$
2. Bring down exponents using the Power Rule:
   $$(2x - 1) \ln 5 = (x + 2) \ln 3$$
3. Distribute:
   $$2x \ln 5 - \ln 5 = x \ln 3 + 2 \ln 3$$
4. Collect all terms containing $x$ on the left side:
   $$2x \ln 5 - x \ln 3 = 2 \ln 3 + \ln 5$$
   $$x(2 \ln 5 - \ln 3) = \ln(3^2) + \ln 5 = \ln(9 \times 5) = \ln 45$$
5. Solve for $x$:
   $$\mathbf{x = \frac{\ln 45}{2 \ln 5 - \ln 3} = \frac{\ln 45}{\ln(25/3)} \approx 1.796}$$

---

### 3. Quadratic Substitution Equations
Equations where exponents appear in quadratic ratios ($e^{2x}$ and $e^x$):

* **Example:** Solve $e^{2x} - 5e^x + 6 = 0$.
  * Substitute $u = e^x$ (noting that $u > 0$ always):
    $$u^2 - 5u + 6 = 0$$
    $$(u - 2)(u - 3) = 0 \implies u = 2 \quad \text{or} \quad u = 3$$
  * Replace $u$ with $e^x$:
    $$e^x = 2 \implies \mathbf{x = \ln 2 \approx 0.693}$$
    $$e^x = 3 \implies \mathbf{x = \ln 3 \approx 1.099}$$
  * Both solutions are valid!

---

## W6_L7: Real-World Mathematical Modeling with Logarithms

Why are logarithms everywhere in nature, physics, chemistry, and technology?  
Because **human sensory perception and physical processes operate on multiplicative (exponential) scales rather than additive scales!**

### 1. Seismology: The Richter Scale for Earthquakes
Earthquake ground vibrations span energy factors of over $1,000,000,000$. Measuring them on a linear scale would be impossible. The **Richter Scale ($R$)** measures magnitude logarithmically:

$$\boxed{R = \log_{10}\left(\frac{I}{I_0}\right)}$$

where $I$ is the measured seismic wave intensity and $I_0$ is a standard threshold intensity.

> [!IMPORTANT] The Multiplicative Jump of the Richter Scale
> Because base $10$ is used, **each increase of $1.0$ on the Richter scale represents a $10$-fold increase in wave amplitude**:
> * Magnitude $7.0$ vs Magnitude $6.0$: $\frac{10^7}{10^6} = \mathbf{10\text{ times stronger}}$.
> * Magnitude $7.0$ vs Magnitude $5.0$: $\frac{10^7}{10^5} = \mathbf{100\text{ times stronger}}$.
> * Magnitude $8.0$ vs Magnitude $5.0$: $\frac{10^8}{10^5} = \mathbf{1000\text{ times stronger}}$!

---

### 2. Acoustics: The Decibel (dB) Sound Level Scale
The human ear can detect faint sounds with an intensity of $I_0 = 10^{-12}\text{ W/m}^2$ (threshold of hearing) up to $10\text{ W/m}^2$ (threshold of physical pain) — a span of **12 orders of magnitude**!
The sound intensity level $\beta$ in **Decibels (dB)** is defined as:

$$\boxed{\beta = 10 \cdot \log_{10}\left(\frac{I}{I_0}\right) \text{ dB}}$$

* Hearing Threshold ($I = I_0$): $\beta = 10 \log_{10}(1) = \mathbf{0\text{ dB}}$.
* Whisper ($I = 10^2 I_0$): $\beta = 10 \log_{10}(10^2) = \mathbf{20\text{ dB}}$.
* Normal Conversation ($I = 10^6 I_0$): $\beta = 10 \log_{10}(10^6) = \mathbf{60\text{ dB}}$.
* Rock Concert / Jet Engine ($I = 10^{12} I_0$): $\beta = 10 \log_{10}(10^{12}) = \mathbf{120\text{ dB}}$.

---

### 3. Chemistry: The pH Scale for Acidity and Alkalinity
The concentration of hydrogen ions $[H^+]$ in chemical solutions ranges from $1\text{ M}$ down to $10^{-14}\text{ M}$. In 1909, Danish biochemist Søren Sørensen defined the **pH scale**:

$$\boxed{\text{pH} = -\log_{10}[H^+]}$$

* **Pure Water ($[H^+] = 10^{-7}\text{ M}$):** $\text{pH} = -\log_{10}(10^{-7}) = \mathbf{7.0}$ (Neutral).
* **Lemon Juice ($[H^+] = 10^{-2}\text{ M}$):** $\text{pH} = -\log_{10}(10^{-2}) = \mathbf{2.0}$ (Acidic).
* **Bleach ($[H^+] = 10^{-13}\text{ M}$):** $\text{pH} = -\log_{10}(10^{-13}) = \mathbf{13.0}$ (Basic).
* *Note:* A solution with $\text{pH} = 3$ is **$10$ times more acidic** than a solution with $\text{pH} = 4$.

---

### 4. Archaeology & Geophysics: Radiocarbon ($^{14}\text{C}$) Dating
Living organisms absorb Carbon-14 until death, after which $^{14}\text{C}$ decays with a half-life of $t_{1/2} = 5,730\text{ years}$.
From [[Week 5 - Mathematics]], the remaining amount is $N(t) = N_0 e^{-\lambda t}$, where:
$$\lambda = \frac{\ln 2}{5730} \approx 0.00012097 \text{ yr}^{-1}$$
Using logarithms to solve for the age $t$ of an artifact:

$$\boxed{t = -\frac{1}{\lambda} \ln\left(\frac{N(t)}{N_0}\right) = -\frac{5730}{\ln 2} \ln\left(\frac{N(t)}{N_0}\right)}$$

* If an ancient bone contains $25\%$ of its original $^{14}\text{C}$:
  $$t = -\frac{5730}{\ln 2} \ln(0.25) = -\frac{5730}{\ln 2} (-2 \ln 2) = 5730 \times 2 = \mathbf{11,460 \text{ years old}}.$$

---

## Applied Problem Tutorials on Logarithmic Functions (W6_T1 – W6_T7)

These tutorial problems reflect the problem-solving and graded assignment material from Week 6.

### 1. W6_T1: Evaluating Exact Logarithmic Expressions without Calculators

**Problem:** Evaluate the exact numerical value of:
$$A = \log_2(80) - \log_2(5) + \log_3(\sqrt{27}) - \ln(e^{\pi})$$

**Solution:**
1. Combine the first two terms using the Quotient Rule:
   $$\log_2(80) - \log_2(5) = \log_2\left(\frac{80}{5}\right) = \log_2(16)$$
   Since $16 = 2^4 \implies \log_2(16) = \mathbf{4}$.
2. Evaluate the third term:
   $$\sqrt{27} = (3^3)^{1/2} = 3^{3/2} \implies \log_3\left(3^{3/2}\right) = \mathbf{\frac{3}{2}} = 1.5$$
3. Evaluate the fourth term using the natural log identity:
   $$\ln(e^{\pi}) = \mathbf{\pi}$$
4. Combine results:
   $$A = 4 + 1.5 - \pi = \mathbf{5.5 - \pi} \approx 2.3584$$

---

### 2. W6_T2: Expanding and Condensing Algebraic Expressions

**Problem 1 (Expanding):** Expand $\log_b\left(\frac{x^3 \sqrt{y}}{z^5}\right)$ in terms of individual logarithms of $x, y, z$.

* Apply the Quotient Rule:
  $$= \log_b(x^3 \sqrt{y}) - \log_b(z^5)$$
* Apply the Product Rule:
  $$= \log_b(x^3) + \log_b(y^{1/2}) - \log_b(z^5)$$
* Apply the Power Rule:
  $$= \mathbf{3 \log_b(x) + \frac{1}{2} \log_b(y) - 5 \log_b(z)}$$

**Problem 2 (Condensing into a Single Logarithm):** Express as a single logarithm with coefficient $1$:
$$B = 2 \ln(x + 1) - \frac{1}{3} \ln(y) + 4 \ln(z)$$

* Bring all coefficients inside as exponents:
  $$= \ln\left((x + 1)^2\right) - \ln\left(y^{1/3}\right) + \ln\left(z^4\right)$$
* Combine terms (positive signs go to numerator, negative signs go to denominator):
  $$= \mathbf{\ln\left(\frac{(x + 1)^2 \cdot z^4}{\sqrt[3]{y}}\right)}$$

---

### 3. W6_T3: Finding Domains of Composite Logarithmic Functions

**Problem:** Determine the natural domain of:
$$f(x) = \ln(x^2 - 7x + 10) + \frac{1}{\sqrt{8 - x}}$$

**Solution:**
We must satisfy **two independent conditions simultaneously**:
1. **Condition 1 (Logarithm Argument must be strictly positive):**
   $$x^2 - 7x + 10 > 0$$
   Factor the quadratic:
   $$(x - 2)(x - 5) > 0$$
   This parabola opens upward ($a = 1 > 0$) with roots at $x = 2$ and $x = 5$.
   It is strictly positive **outside** the roots:
   $$x \in (-\infty, 2) \cup (5, \infty)$$
2. **Condition 2 (Square Root in Denominator must be strictly positive):**
   $$8 - x > 0 \implies x < 8 \implies x \in (-\infty, 8)$$
3. **Intersect both solution sets:**
   $$\text{Domain} = \Big[ (-\infty, 2) \cup (5, \infty) \Big] \cap (-\infty, 8)$$
   $$\boxed{\text{Domain} = (-\infty, 2) \cup (5, 8)}$$

---

### 4. W6_T4: Multi-Logarithmic Equations & Eliminating Extraneous Roots

**Problem:** Solve for $x \in \mathbb{R}$:
$$\log_6(x + 4) + \log_6(x - 1) = 1$$

**Solution:**
1. Combine using the Product Rule:
   $$\log_6\big((x + 4)(x - 1)\big) = 1$$
2. Convert to exponential form:
   $$(x + 4)(x - 1) = 6^1 = 6$$
3. Expand and set to zero:
   $$x^2 + 3x - 4 = 6 \implies x^2 + 3x - 10 = 0$$
4. Factor:
   $$(x + 5)(x - 2) = 0 \implies x = -5 \quad \text{or} \quad x = 2$$
5. **Mandatory Check in Original Expression:**
   * Test $x = -5$: $\log_6(-5 + 4) = \log_6(-1)$ is **undefined**! Thus $x = -5$ is **extraneous**.
   * Test $x = 2$: $\log_6(2 + 4) + \log_6(2 - 1) = \log_6(6) + \log_6(1) = 1 + 0 = 1 \checkmark$.
6. **Final Solution:** $\mathbf{x = 2}$.

---

### 5. W6_T5: Exponential Equation with Unlike Bases and Polynomial Exponents

**Problem:** Solve for $x$:
$$2^{3x - 1} = 5^{x + 1}$$

**Solution:**
1. Take the natural logarithm ($\ln$) on both sides:
   $$\ln(2^{3x - 1}) = \ln(5^{x + 1})$$
2. Apply the Power Rule:
   $$(3x - 1) \ln 2 = (x + 1) \ln 5$$
3. Expand:
   $$3x \ln 2 - \ln 2 = x \ln 5 + \ln 5$$
4. Collect $x$ terms on the left:
   $$3x \ln 2 - x \ln 5 = \ln 5 + \ln 2$$
   $$x(3 \ln 2 - \ln 5) = \ln(5 \times 2) = \ln 10$$
   Notice that $3 \ln 2 = \ln(2^3) = \ln 8$:
   $$x(\ln 8 - \ln 5) = \ln 10 \implies x \ln\left(\frac{8}{5}\right) = \ln 10$$
5. **Exact Solution:**
   $$\boxed{x = \frac{\ln 10}{\ln(8/5)} = \frac{\ln 10}{\ln(1.6)} \approx 4.899}$$

---

### 6. W6_T6: Quadratic-Form Logarithmic Equations

**Problem:** Solve for $x$:
$$(\log_2 x)^2 - \log_2(x^3) - 4 = 0$$

**Solution:**
1. Use the Power Rule on the middle term: $\log_2(x^3) = 3 \log_2 x$.
   $$(\log_2 x)^2 - 3(\log_2 x) - 4 = 0$$
2. Let $u = \log_2 x$:
   $$u^2 - 3u - 4 = 0$$
3. Factor the quadratic:
   $$(u - 4)(u + 1) = 0 \implies u = 4 \quad \text{or} \quad u = -1$$
4. Substitute back $u = \log_2 x$:
   * Case 1: $\log_2 x = 4 \implies x = 2^4 = \mathbf{16}$.
   * Case 2: $\log_2 x = -1 \implies x = 2^{-1} = \mathbf{\frac{1}{2}} = 0.5$.
5. Both values are positive ($16 > 0, 0.5 > 0$), so both are valid solutions!
   $$\mathbf{x \in \{0.5, 16\}}$$

---

### 7. W6_T7: Earthquake Magnitude Comparison Problem

**Problem:** In 2011, the Tohoku earthquake in Japan measured $M_1 = 9.0$ on the Richter scale. In 2010, the Haiti earthquake measured $M_2 = 7.0$. How many times more intense was the ground motion of the Japanese earthquake compared to the Haitian earthquake?

**Solution:**
1. By the Richter equation:
   $$M_1 = \log_{10}\left(\frac{I_1}{I_0}\right) = 9.0 \implies \frac{I_1}{I_0} = 10^{9.0}$$
   $$M_2 = \log_{10}\left(\frac{I_2}{I_0}\right) = 7.0 \implies \frac{I_2}{I_0} = 10^{7.0}$$
2. The ratio of intensities is:
   $$\frac{I_1}{I_2} = \frac{10^{9.0}}{10^{7.0}} = 10^{9.0 - 7.0} = 10^{2.0} = \mathbf{100}$$
3. **Conclusion:** The ground motion of the Tohoku earthquake was **$100$ times more powerful** than the Haiti earthquake!

---

## Logarithmic Functions in Data Science & Machine Learning

In real-world data science, machine learning, and statistical modeling, logarithms are ubiquitous.

### 1. Maximum Likelihood Estimation (MLE) & The Log-Likelihood
In statistics and machine learning, when fitting a model to $n$ independent data points, the joint probability (the **Likelihood function**) is a massive product:
$$L(\theta) = \prod_{i=1}^n P(x_i \mid \theta) = P(x_1 \mid \theta) \times P(x_2 \mid \theta) \times \dots \times P(x_n \mid \theta)$$
* **The Computational Problem:** Multiplying thousands of probabilities (each between $0$ and $1$) causes catastrophic **numerical underflow** in computers (numbers become smaller than floating-point registers can represent, rounding to zero). Furthermore, differentiating products requires complicated product rules!
* **The Logarithmic Solution:** Because $\ln(x)$ is **strictly increasing**, the parameter $\theta$ that maximizes $L(\theta)$ is identical to the parameter that maximizes the **Log-Likelihood $\ell(\theta) = \ln(L(\theta))$**:
  $$\boxed{\ell(\theta) = \ln\left(\prod_{i=1}^n P(x_i \mid \theta)\right) = \sum_{i=1}^n \ln(P(x_i \mid \theta))}$$
* The product of probabilities transforms into a clean, numerically stable **sum of logs**!

---

### 2. Binary Cross-Entropy Loss (Log Loss)
In logistic regression and neural classification networks, the standard error metric is the **Cross-Entropy Loss**:

$$\boxed{\text{Loss}(y, \hat{y}) = - \Big[ y \ln(\hat{y}) + (1 - y) \ln(1 - \hat{y}) \Big]}$$

where $y \in \{0, 1\}$ is the true label and $\hat{y} \in (0, 1)$ is the predicted probability.
* If the true label is $y = 1$: Loss $= -\ln(\hat{y})$.
  * If the model predicts $\hat{y} = 0.99$: Loss $= -\ln(0.99) \approx 0.01$ (nearly zero penalty).
  * If the model predicts $\hat{y} = 0.01$: Loss $= -\ln(0.01) \approx 4.60$ (heavy penalty).
  * If the model predicts $\hat{y} \to 0$: Loss $\to +\infty$!
* The vertical asymptote of $\ln x$ as $x \to 0^+$ serves as an **infinite penalty** against models that are confidently wrong!

---

### 3. Log Transforms for Skewed Feature Distributions
In tabular datasets, features like *Income*, *House Prices*, *City Populations*, and *Website Visits* follow heavy-tailed, power-law distributions. Most data points cluster near zero, with a few extreme outliers stretching out to millions.
* Linear regression and neural networks perform poorly on heavily skewed distributions.
* Applying a **Log Transformation** $x_{\text{new}} = \log(x + 1)$ pulls extreme outliers inwards and spreads out compressed values near zero, transforming skewed data into a well-behaved, symmetrical, bell-shaped Gaussian distribution!

---

### 4. The Logit Function: The Exact Inverse of Sigmoid
In [[Week 5 - Mathematics]], we studied the **Sigmoid Function** $\sigma(z) = \frac{1}{1 + e^{-z}}$, which converts real-valued scores $z \in (-\infty, \infty)$ into probabilities $p \in (0, 1)$.
The mathematical inverse of the sigmoid is the **Logit Function**:

$$\boxed{\text{logit}(p) = \sigma^{-1}(p) = \ln\left(\frac{p}{1 - p}\right)}$$

* $\frac{p}{1 - p}$ is the **Odds Ratio** (ratio of probability of success to failure).
* Taking the natural log gives the **Log-Odds**, which linear models fit directly:
  $$\ln\left(\frac{p}{1 - p}\right) = w_1 x_1 + w_2 x_2 + \dots + w_n x_n + b$$

---

## Week 6 Master Summary & Exam Revision Quick Sheet

### Core Concepts & Formulas Summary

| Mathematical Concept | Algebraic Expression / Formula | Key Geometric Property / Value | Crucial Constraint / Trap |
| :--- | :--- | :--- | :--- |
| **Logarithmic Definition** | $y = \log_a(x) \iff a^y = x$ | Inverse of exponential $y = a^x$. | Base $a > 0, a \ne 1$; Argument $x > 0$. |
| **Natural Logarithm** | $\ln(x) = \log_e(x)$ | Slope at $(1, 0)$ is exactly $1$. | $e \approx 2.71828...$, $\ln(e) = 1$. |
| **Common Logarithm** | $\log(x) = \log_{10}(x)$ | Measures powers of 10. | Standard notation when base is omitted. |
| **Domain & Range** | Domain: $(0, \infty)$; Range: $\mathbb{R}$ | Passes through $(1, 0)$. | Never evaluate $\log$ of $\le 0$. |
| **Vertical Asymptote** | Line $x = 0$ ($Y$-axis) | Plunges to $-\infty$ as $x \to 0^+$ (for $a > 1$). | Shifts to $x = h$ for $\log(x - h)$. |
| **Product Rule** | $\log_a(MN) = \log_a M + \log_a N$ | Turns multiplication into addition. | $\log(M + N) \ne \log M + \log N$. |
| **Quotient Rule** | $\log_a(M/N) = \log_a M - \log_a N$ | Turns division into subtraction. | $\frac{\log M}{\log N} \ne \log(M - N)$. |
| **Power Rule** | $\log_a(M^p) = p \log_a M$ | Brings exponents down as multipliers. | $[\log M]^p \ne p \log M$. |
| **Change of Base** | $\log_a x = \frac{\ln x}{\ln a} = \frac{\log_{10} x}{\log_{10} a}$ | Allows computation in any base. | Reciprocal rule: $\log_a b = \frac{1}{\log_b a}$. |
| **Identity Laws** | $\log_a(a^x) = x$ and $a^{\log_a x} = x$ | Mutual cancellation of inverses. | Holds only for valid domain $x > 0$. |

---

### Top 5 Exam Traps to Avoid in Week 6

> [!CAUTION] Top 5 Pitfalls for Week 6 Tests & Assignments
> 1. **Forgetting to Check for Extraneous Solutions:**
>    * Whenever you solve an equation by condensing logs (e.g., $\log(x) + \log(x - 3) = 1$), always substitute roots back into the **original** expression. If any root makes an argument negative or zero, discard it!
> 2. **Illegal Log Splitting:**
>    * $\log(x + y)$ CANNOT be split into $\log x + \log y$. The product rule applies to the log of a product, not the log of a sum!
> 3. **Change of Base Inversion:**
>    * Remember that $\log_a(b) = \frac{\ln b}{\ln a}$. The argument goes to the numerator, and the old base goes to the denominator!
> 4. **Ignoring Asymptote Shift in Domains:**
>    * For $f(x) = \ln(4 - x)$, the argument requires $4 - x > 0 \implies x < 4$. The domain is $(-\infty, 4)$, and the vertical asymptote is $x = 4$.
> 5. **Base $0 < a < 1$ Inequality Reversal:**
>    * When solving inequalities with base $0 < a < 1$ (like $\log_{1/2}(x) > \log_{1/2}(5)$), because the function is strictly decreasing, **you must reverse the inequality**: $x < 5$ (along with $x > 0$)!
