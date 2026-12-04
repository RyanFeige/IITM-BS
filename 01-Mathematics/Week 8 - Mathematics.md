# Week 8: Derivatives, Tangents, Linear Approximations & Critical Points

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Mathematics 1 (Mathematics for Data Science I)  
> **Playlist Reference:** [Foundational Mathematics Week 8](https://www.youtube.com/playlist?list=PLZ2ps__7DhBbWJi0MKTOAj1ExFoSRrKuV)  
> **Related Notes:** [[Week 1 - Mathematics]], [[Week 2 - Mathematics]], [[Week 3 - Mathematics]], [[Week 4 - Mathematics]], [[Week 5 - Mathematics]], [[Week 6 - Mathematics]], [[Week 7 - Mathematics]]  
> **Target Audience:** Students & Data Science Learners (Intuitive, easy-to-understand explanations with full mathematical rigor, step-by-step derivations, responsive CSS/SVG diagrams, and complete lecture & tutorial coverage)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#Course Orientation & Week 8 Thematic Overview|Course Orientation & Week 8 Thematic Overview]]
> 2. [[#W8_L1 Differentiability and the Formal Definition of the Derivative|W8_L1: Differentiability and the Formal Definition of the Derivative]]
> 3. [[#W8_L2 Rules of Differentiation & Standard Derivatives|W8_L2: Rules of Differentiation & Standard Derivatives]]
> 4. [[#W8_L3 L'Hôpital’s Rule for Indeterminate Forms|W8_L3: L'Hôpital’s Rule for Indeterminate Forms]]
> 5. [[#W8_L4 Tangent Lines, Normal Lines & Linear Approximations|W8_L4: Tangent Lines, Normal Lines & Linear Approximations]]
> 6. [[#W8_L5 Critical Points, Monotonicity & Extrema (Optimization)|W8_L5: Critical Points, Monotonicity & Extrema (Optimization)]]
> 7. [[#W8_L6 Global Extrema on Closed Intervals (Extreme Value Theorem)|W8_L6: Global Extrema on Closed Intervals (Extreme Value Theorem)]]
> 8. [[#Applied Problem Tutorials & Graded Assignment Walkthroughs (W8_T1 – W8_T7)|Applied Problem Tutorials & Graded Assignment Walkthroughs (W8_T1 – W8_T7)]]
> 9. [[#Derivatives, Tangents & Optimization in Data Science & Machine Learning|Derivatives, Tangents & Optimization in Data Science & Machine Learning]]
> 10. [[#Week 8 Master Summary & Exam Revision Quick Sheet|Week 8 Master Summary & Exam Revision Quick Sheet]]

---

## Course Orientation & Week 8 Thematic Overview

In [[Week 7 - Mathematics]], we unlocked the secret of limits: how to analyze a function as our input $x$ approaches a target number $c$ without ever needing to touch $c$. We also learned that continuity means drawing a graph without lifting our pen.

Now, in **Week 8**, we use limits to solve the foundational question of calculus:
> *"How fast is a system changing at one single, frozen instant in time?"*

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 205" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w8-ov-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- Box 1: Differentiability -->
  <rect x="15" y="25" width="165" height="155" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.8"/>
  <text x="97" y="52" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">1. Derivative</text>
  <text x="97" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">LHD = RHD Criterion</text>
  <text x="97" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">lim [f(x+h) − f(x)] / h</text>
  <text x="97" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Smoothness Test</text>
  <text x="97" y="148" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="middle">Diff. ⟹ Continuous</text>

  <!-- Arrow 1 -> 2 -->
  <line x1="180" y1="102" x2="200" y2="102" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w8-ov-arr)"/>

  <!-- Box 2: Rules & L'Hopital -->
  <rect x="205" y="25" width="165" height="155" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.8"/>
  <text x="287" y="52" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">2. Rules &amp; Limits</text>
  <text x="287" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Algebraic Engine</text>
  <text x="287" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">Product, Quotient, Chain</text>
  <text x="287" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">L'Hôpital [0/0] &amp; [∞/∞]</text>
  <text x="287" y="148" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Fast Differentiation</text>

  <!-- Arrow 2 -> 3 -->
  <line x1="370" y1="102" x2="390" y2="102" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w8-ov-arr)"/>

  <!-- Box 3: Tangents & Linear Approx -->
  <rect x="395" y="25" width="165" height="155" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.8"/>
  <text x="477" y="52" fill="#a78bfa" font-size="13" font-weight="700" text-anchor="middle">3. Linear Approx.</text>
  <text x="477" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Tangents &amp; Normals</text>
  <text x="477" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">f(a) + f'(a)(x − a)</text>
  <text x="477" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">Local Linearization</text>
  <text x="477" y="148" fill="#a78bfa" font-size="11" font-weight="600" text-anchor="middle">Error &amp; Concavity</text>

  <!-- Arrow 3 -> 4 -->
  <line x1="560" y1="102" x2="580" y2="102" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w8-ov-arr)"/>

  <!-- Box 4: Critical Points -->
  <rect x="585" y="25" width="160" height="155" rx="10" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.8"/>
  <text x="665" y="52" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">4. Optimization</text>
  <text x="665" y="72" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Critical Points</text>
  <text x="665" y="96" fill="#94a3b8" font-size="10.5" text-anchor="middle">f'(c) = 0 or DNE</text>
  <text x="665" y="114" fill="#94a3b8" font-size="10.5" text-anchor="middle">1st &amp; 2nd Deriv. Tests</text>
  <text x="665" y="148" fill="#fbbf24" font-size="11" font-weight="600" text-anchor="middle">Local &amp; Global Extrema</text>
</svg>
</div>

### The Transition from Average to Instantaneous
* In ordinary algebra, we compute the **average rate of change** between two distant points $(x_1, y_1)$ and $(x_2, y_2)$ using the slope of a **secant line**:
  $$m_{\text{sec}} = \frac{\Delta y}{\Delta x} = \frac{f(x_2) - f(x_1)}{x_2 - x_1}$$
* In calculus, we shrink the interval $\Delta x$ closer and closer to $0$. As the second point slides along the curve toward the first, the secant line rotates into the **tangent line**. The slope of this tangent line is the **instantaneous rate of change**—defined as the **Derivative**:
  $$f'(x) = \lim_{\Delta x \to 0} \frac{\Delta y}{\Delta x} = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 295" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w8-sec-ax" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.5"/>
    </marker>
    <marker id="w8-sec-gold" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#fbbf24"/>
    </marker>
    <linearGradient id="w8-curveGrad" x1="0%" y1="100%" x2="100%" y2="0%">
      <stop offset="0%" stop-color="#3b82f6"/>
      <stop offset="100%" stop-color="#a78bfa"/>
    </linearGradient>
  </defs>

  <!-- Theme-Adaptive Card Frame -->
  <rect x="10" y="10" width="720" height="275" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>

  <!-- Axes -->
  <line x1="45" y1="230" x2="690" y2="230" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w8-sec-ax)"/>
  <line x1="90" y1="265" x2="90" y2="25" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w8-sec-ax)"/>
  <text x="698" y="234" fill="currentColor" opacity="0.6" font-size="11" font-weight="600">x</text>
  <text x="90" y="21" fill="currentColor" opacity="0.6" font-size="11" font-weight="600" text-anchor="middle">y</text>

  <!-- Parabolic Smooth Curve: M 120 215 Q 340 205 600 45 -->
  <path d="M 120 215 Q 340 205 600 45" fill="none" stroke="url(#w8-curveGrad)" stroke-width="3.2"/>
  <text x="610" y="49" fill="#a78bfa" font-size="12.5" font-weight="700">y = f(x)</text>

  <!-- Exact Secant 1 (distant: passes through P(279,190) and Q1(523,90)) -->
  <line x1="200" y1="222" x2="575" y2="68" stroke="#94a3b8" stroke-width="1.5" stroke-dasharray="5,4"/>
  <text x="580" y="70" fill="#94a3b8" font-size="10.5">Secant (h₁ large)</text>

  <!-- Exact Secant 2 (closer: passes through P(279,190) and Q2(423,139)) -->
  <line x1="180" y1="225" x2="530" y2="101" stroke="#38bdf8" stroke-width="1.7" stroke-dasharray="4,3"/>
  <text x="536" y="103" fill="#38bdf8" font-size="10.5" font-weight="600">Secant (h₂ smaller)</text>

  <!-- Exact Limiting Tangent Line at P(279,190) -->
  <line x1="130" y1="229" x2="540" y2="120" stroke="#f43f5e" stroke-width="2.4"/>
  <text x="546" y="124" fill="#f43f5e" font-size="11.5" font-weight="700">Tangent: slope = f'(a)</text>

  <!-- Vertical Projection Lines -->
  <line x1="279" y1="190" x2="279" y2="230" stroke="#f43f5e" stroke-width="1.2" stroke-dasharray="3,3"/>
  <line x1="423" y1="139" x2="423" y2="230" stroke="#38bdf8" stroke-width="1.2" stroke-dasharray="3,3"/>
  <line x1="523" y1="90" x2="523" y2="230" stroke="#94a3b8" stroke-width="1.2" stroke-dasharray="3,3"/>

  <!-- Axis Tick Labels -->
  <text x="279" y="246" fill="#f43f5e" font-size="11.5" font-weight="700" text-anchor="middle">a</text>
  <text x="423" y="246" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="middle">a + h₂</text>
  <text x="523" y="246" fill="#94a3b8" font-size="11" font-weight="600" text-anchor="middle">a + h₁</text>

  <!-- Exact Points on Curve -->
  <circle cx="279" cy="190" r="5" fill="#f43f5e"/>
  <text x="268" y="176" fill="#f43f5e" font-size="11.5" font-weight="700" text-anchor="end">P(a, f(a))</text>

  <circle cx="423" cy="139" r="4.5" fill="#38bdf8"/>
  <text x="412" y="128" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="end">Q₂</text>

  <circle cx="523" cy="90" r="4.5" fill="#94a3b8"/>
  <text x="515" y="78" fill="#94a3b8" font-size="11" font-weight="600" text-anchor="end">Q₁</text>

  <!-- Horizontal Shrinking Arrow h -> 0 -->
  <line x1="518" y1="264" x2="288" y2="264" stroke="#fbbf24" stroke-width="1.8" marker-end="url(#w8-sec-gold)"/>
  <text x="403" y="278" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">h → 0 (Q slides toward P)</text>
</svg>
</div>

Why does this matter for Data Science?

* **Machine Learning Training:** When training a neural network or linear regression, we define a Loss function $L(w)$. Finding the optimal parameters means calculating the derivative $\frac{\partial L}{\partial w}$ to adjust the weights in the direction of steepest descent.
* **Sensitivity Analysis:** Derivatives measure how fragile or sensitive an output prediction is to tiny perturbations in raw input data.
* **Optimization:** Maximizing revenue, minimizing manufacturing error, or finding the optimal hyperparameters all boil down to locating where the derivative equals zero ($f'(x) = 0$).

---

## W8_L1: Differentiability and the Formal Definition of the Derivative

### 1. The Formal Limit Definition of the Derivative
Let $f$ be a function defined on an open interval containing $x$. The **derivative of $f$ at $x$**, denoted by $f'(x)$ (Lagrange notation) or $\frac{df}{dx}$ (Leibniz notation), is defined by:

$$f'(x) = \lim_{h \to 0} \frac{f(x + h) - f(x)}{h}$$

provided this limit exists as a finite real number.

#### Alternative Point-Form Definition
To test differentiability at a specific isolated coordinate $x = c$:
$$f'(c) = \lim_{x \to c} \frac{f(x) - f(c)}{x - c}$$
*(Both forms are mathematically identical: substituting $x = c + h$ transforms the point-form into the $h$-form).*

---

### 2. Left-Hand Derivative (LHD) vs. Right-Hand Derivative (RHD)
Just as with ordinary limits in [[Week 7 - Mathematics]], a derivative limit exists **if and only if** the rate of change approaching from the left equals the rate of change approaching from the right.

1. **Left-Hand Derivative (LHD) at $c$:**
   $$f'_-(c) = \lim_{h \to 0^-} \frac{f(c + h) - f(c)}{h} = \lim_{x \to c^-} \frac{f(x) - f(c)}{x - c}$$
2. **Right-Hand Derivative (RHD) at $c$:**
   $$f'_+(c) = \lim_{h \to 0^+} \frac{f(c + h) - f(c)}{h} = \lim_{x \to c^+} \frac{f(x) - f(c)}{x - c}$$

> [!IMPORTANT] Fundamental Criterion for Differentiability
> A function $f(x)$ is **differentiable at $x = c$** if and only if:
> 1. $f(c)$ is defined.
> 2. Both $f'_-(c)$ and $f'_+(c)$ exist as finite real numbers.
> 3. $f'_-(c) = f'_+(c)$.
>
> If $f'_-(c) \ne f'_+(c)$, the tangent direction is ambiguous, and $f'(c)$ **Does Not Exist (DNE)**.

---

### 3. Differentiability Implies Continuity (The Core Theorem)

> [!NOTE] Theorem: Differentiability $\implies$ Continuity
> If a function $f$ is differentiable at $x = c$, then $f$ must be continuous at $x = c$.

#### Rigorous Proof:
We want to prove that $\lim_{x \to c} f(x) = f(c)$, which is equivalent to proving $\lim_{x \to c} [f(x) - f(c)] = 0$.  
For any $x \ne c$, we can rewrite the difference algebraically:
$$f(x) - f(c) = \frac{f(x) - f(c)}{x - c} \cdot (x - c)$$

Taking the limit as $x \to c$ on both sides and applying the product law of limits:
$$\lim_{x \to c} [f(x) - f(c)] = \left(\lim_{x \to c} \frac{f(x) - f(c)}{x - c}\right) \cdot \left(\lim_{x \to c} (x - c)\right)$$
Since $f$ is differentiable at $c$, the first factor is the finite number $f'(c)$:
$$\lim_{x \to c} [f(x) - f(c)] = f'(c) \cdot (c - c) = f'(c) \cdot 0 = 0$$
$$\implies \lim_{x \to c} f(x) = f(c)$$
Therefore, $f$ is continuous at $c$. $\blacksquare$

---

### 4. The Converse is FALSE: Continuity Does NOT Imply Differentiability

> [!WARNING] The Great Calculus Trap
> Just because a function is continuous at a point does **NOT** mean it is differentiable there!  
> A curve can be unbroken and smooth, or it can be unbroken and sharp. Differentiability requires both **unbrokenness (continuity)** AND **smoothness (no sharp kinks)**.

#### The Classic Counterexample: Absolute Value $f(x) = |x|$ at $x = 0$
We know from [[Week 7 - Mathematics]] that $f(x) = |x|$ is continuous everywhere on $\mathbb{R}$. Let us compute its one-sided derivatives at $x = 0$:
* **Right-Hand Derivative:**
  $$f'_+(0) = \lim_{h \to 0^+} \frac{|0 + h| - |0|}{h} = \lim_{h \to 0^+} \frac{|h|}{h} = \lim_{h \to 0^+} \frac{h}{h} = +1$$
* **Left-Hand Derivative:**
  $$f'_-(0) = \lim_{h \to 0^-} \frac{|0 + h| - |0|}{h} = \lim_{h \to 0^-} \frac{|h|}{h} = \lim_{h \to 0^-} \frac{-h}{h} = -1$$

Since $\text{LHD} = -1 \ne +1 = \text{RHD}$, the two-sided limit does not exist.  
Hence, $f(x) = |x|$ is **continuous at $x = 0$, but NOT differentiable at $x = 0$**.

---

### 5. The Four Failure Modes of Differentiability
A function fails to have a derivative at $x = c$ in exactly four geometric scenarios:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 205" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Card 1: Corner / Sharp V-shape -->
  <g transform="translate(10, 10)">
    <rect width="176" height="185" rx="10" fill="#f43f5e" fill-opacity="0.06" stroke="#f43f5e" stroke-width="1.5"/>
    <path d="M 28 50 L 88 122 L 148 50" fill="none" stroke="#f43f5e" stroke-width="2.8" stroke-linejoin="miter"/>
    <circle cx="88" cy="122" r="4.5" fill="#fbbf24"/>
    <text x="88" y="152" fill="currentColor" font-size="12" font-weight="700" text-anchor="middle">1. Corner / Kink</text>
    <text x="88" y="169" fill="#94a3b8" font-size="10.5" text-anchor="middle">LHD ≠ RHD (e.g. |x|)</text>
  </g>

  <!-- Card 2: Cusp (concave-down wings meeting vertically) -->
  <g transform="translate(198, 10)">
    <rect width="176" height="185" rx="10" fill="#f59e0b" fill-opacity="0.06" stroke="#f59e0b" stroke-width="1.5"/>
    <path d="M 25 65 Q 83 65 88 124 Q 93 65 151 65" fill="none" stroke="#f59e0b" stroke-width="2.8"/>
    <circle cx="88" cy="124" r="4.5" fill="#fbbf24"/>
    <text x="88" y="152" fill="currentColor" font-size="12" font-weight="700" text-anchor="middle">2. Cusp</text>
    <text x="88" y="169" fill="#94a3b8" font-size="10.5" text-anchor="middle">Slopes → ±∞ (e.g. x²/³)</text>
  </g>

  <!-- Card 3: True Vertical Tangent at (88, 85) -->
  <g transform="translate(386, 10)">
    <rect width="176" height="185" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.5"/>
    <path d="M 28 122 C 66 122 88 110 88 85 C 88 60 110 48 148 48" fill="none" stroke="#38bdf8" stroke-width="2.8"/>
    <line x1="88" y1="28" x2="88" y2="136" stroke="#fbbf24" stroke-width="1.6" stroke-dasharray="4,3"/>
    <circle cx="88" cy="85" r="4.5" fill="#fbbf24"/>
    <text x="88" y="152" fill="currentColor" font-size="12" font-weight="700" text-anchor="middle">3. Vertical Tangent</text>
    <text x="88" y="169" fill="#94a3b8" font-size="10.5" text-anchor="middle">Slope m → ∞ (e.g. x¹/³)</text>
  </g>

  <!-- Card 4: Jump Discontinuity aligned at x = 88 -->
  <g transform="translate(574, 10)">
    <rect width="176" height="185" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.5"/>
    <line x1="88" y1="54" x2="88" y2="112" stroke="#94a3b8" stroke-width="1.2" stroke-dasharray="3,3"/>
    <line x1="28" y1="115" x2="84" y2="115" stroke="#a78bfa" stroke-width="2.8"/>
    <line x1="88" y1="52" x2="148" y2="52" stroke="#a78bfa" stroke-width="2.8"/>
    <circle cx="88" cy="115" r="4.5" fill="none" stroke="#a78bfa" stroke-width="2.2"/>
    <circle cx="88" cy="52" r="4.5" fill="#a78bfa"/>
    <text x="88" y="152" fill="currentColor" font-size="12" font-weight="700" text-anchor="middle">4. Discontinuity</text>
    <text x="88" y="169" fill="#94a3b8" font-size="10.5" text-anchor="middle">Broken graph (Jump/Hole)</text>
  </g>
</svg>
</div>

1. **Corner / Sharp Turn:** The curve suddenly changes direction; the left tangent slope and right tangent slope do not match ($f'_-(c) \ne f'_+(c)$).
2. **Cusp:** The curve approaches a sharp point where the slopes from both sides blow up to opposite infinities ($f'_-(c) \to -\infty$ and $f'_+(c) \to +\infty$). Example: $f(x) = x^{2/3}$ at $x = 0$.
3. **Vertical Tangent Line:** The curve is continuous and smooth, but becomes completely vertical at that instant. The secant slope limit is infinite ($\lim_{h \to 0} \frac{f(c+h)-f(c)}{h} = \infty$). Since $\infty$ is not a real number, the derivative does not exist. Example: $f(x) = x^{1/3}$ at $x = 0$.
4. **Discontinuity:** Any hole, jump, or asymptote automatically destroys differentiability (by the contrapositive: if not continuous, then not differentiable).

---

## W8_L2: Rules of Differentiation & Standard Derivatives

Computing derivatives using the limit definition (First Principles) is algebraically tedious for complex equations. Mathematicians derived universal algebraic rules that allow us to differentiate any formula instantly.

### 1. Fundamental Algebraic Rules

#### Constant Rule:
$$\frac{d}{dx}[c] = 0$$
*Intuition:* A constant horizontal line $y = c$ never rises or falls; its slope is identically zero.

#### Power Rule:
For any real number $n \in \mathbb{R}$:
$$\frac{d}{dx}[x^n] = n x^{n-1}$$

*Examples:*

* $\frac{d}{dx}[x^3] = 3x^2$
* $\frac{d}{dx}[\sqrt{x}] = \frac{d}{dx}[x^{1/2}] = \frac{1}{2} x^{-1/2} = \frac{1}{2\sqrt{x}}$
* $\frac{d}{dx}\left[\frac{1}{x}\right] = \frac{d}{dx}[x^{-1}] = -1 x^{-2} = -\frac{1}{x^2}$

#### Constant Multiple Rule & Sum/Difference Rule:
$$\frac{d}{dx}[c \cdot f(x)] = c \cdot f'(x)$$
$$\frac{d}{dx}[f(x) \pm g(x)] = f'(x) \pm g'(x)$$

---

### 2. The Product Rule
When two functions multiply each other, their rate of change is **not** simply the product of their derivatives!

> [!IMPORTANT] The Product Rule Formula
> $$\frac{d}{dx}[u(x) \cdot v(x)] = u'(x) \cdot v(x) + u(x) \cdot v'(x)$$
> *"Derivative of the first times the second, plus the first times derivative of the second."*

#### Intuitive Geometric Proof (Expanding Rectangle):
Imagine a rectangle of width $u$ and height $v$. Its area is $A = u \cdot v$.  
If both sides expand by tiny increments $\Delta u$ and $\Delta v$, the new area is:
$$A + \Delta A = (u + \Delta u)(v + \Delta v) = uv + u\Delta v + v\Delta u + \Delta u\Delta v$$
Subtracting original area $A = uv$:
$$\Delta A = v \Delta u + u \Delta v + \Delta u \Delta v$$
Dividing by $\Delta x$ and taking the limit $\Delta x \to 0$:
$$\frac{dA}{dx} = v \frac{du}{dx} + u \frac{dv}{dx} + \lim_{\Delta x \to 0}\left(\frac{\Delta u}{\Delta x} \cdot \Delta v\right)$$
Since $v$ is continuous, $\lim \Delta v = 0$, so the third term vanishes completely:
$$\frac{d}{dx}[uv] = u'v + uv' \quad \blacksquare$$

---

### 3. The Quotient Rule
When one function divides another:

> [!IMPORTANT] The Quotient Rule Formula
> $$\frac{d}{dx}\left[\frac{u(x)}{v(x)}\right] = \frac{u'(x) \cdot v(x) - u(x) \cdot v'(x)}{[v(x)]^2} \quad (v(x) \ne 0)$$
> *Memory Mnemonic:* **"Low d-High minus High d-Low, over the square of what's Below."**

*Example:* Differentiate $f(x) = \frac{x^2 + 1}{x - 3}$.

* Let $u = x^2 + 1 \implies u' = 2x$
* Let $v = x - 3 \implies v' = 1$
$$f'(x) = \frac{(2x)(x - 3) - (x^2 + 1)(1)}{(x - 3)^2} = \frac{2x^2 - 6x - x^2 - 1}{(x - 3)^2} = \frac{x^2 - 6x - 1}{(x - 3)^2}$$

---

### 4. The Chain Rule (Composite Functions)
In machine learning and physics, functions are nested inside one another: $y = f(g(x))$.

> [!IMPORTANT] The Chain Rule Formula
> **Leibniz Form:** If $y = f(u)$ and $u = g(x)$, then:
> $$\frac{dy}{dx} = \frac{dy}{du} \cdot \frac{du}{dx}$$
> **Lagrange Form:**
> $$\frac{d}{dx}[f(g(x))] = f'(g(x)) \cdot g'(x)$$
> *"Differentiate the outside function while keeping the inside untouched, then multiply by the derivative of the inside."*

*Physical Intuition:* Imagine three connected gears: Gear $A$ turns 3 times faster than Gear $B$, and Gear $B$ turns 2 times faster than Gear $C$. How much faster does Gear $A$ turn relative to Gear $C$?  
$$\frac{dA}{dC} = \frac{dA}{dB} \cdot \frac{dB}{dC} = 3 \cdot 2 = 6 \text{ times faster!}$$

*Example:* Differentiate $y = (3x^4 - 5x + 2)^7$.

* Outside function: $f(u) = u^7 \implies f'(u) = 7u^6$
* Inside function: $u = 3x^4 - 5x + 2 \implies u' = 12x^3 - 5$
$$\frac{dy}{dx} = 7(3x^4 - 5x + 2)^6 \cdot (12x^3 - 5)$$

---

### 5. Summary Tables: Algebraic Rules & Elementary Derivatives

#### Algebraic Differentiation Rules

| Rule Name | Function Expression | Derivative Formula | Common Pitfall to Avoid |
| :--- | :--- | :--- | :--- |
| **Constant Rule** | $c$ | $0$ | Derivative of any constant (like $e^2$ or $\pi$) is $0$. |
| **Constant Multiple** | $c \cdot f(x)$ | $c \cdot f'(x)$ | Constants pull cleanly outside the derivative. |
| **Sum / Difference** | $f(x) \pm g(x)$ | $f'(x) \pm g'(x)$ | Differentiate term by term independently. |
| **Product Rule** | $u(x) \cdot v(x)$ | $u'v + uv'$ | Never multiply derivatives directly: $(uv)' \ne u'v'$. |
| **Quotient Rule** | $\frac{u(x)}{v(x)}$ | $\frac{u'v - uv'}{v^2}$ | Order in numerator matters ($u'v$ comes first). |
| **Chain Rule** | $f(g(x))$ | $f'(g(x)) \cdot g'(x)$ | Always multiply by the inner derivative $g'(x)$. |

#### Standard Elementary Derivatives

| Function Class | Function $f(x)$ | Derivative $f'(x)$ | Domain & Restrictions |
| :--- | :--- | :--- | :--- |
| **Constant** | $c$ | $0$ | All $x \in \mathbb{R}$ |
| **Linear** | $ax + b$ | $a$ | All $x \in \mathbb{R}$ |
| **Power** | $x^n$ | $n x^{n-1}$ | Valid for all real $n$ where $x^n$ is real |
| **Natural Exponential** | $e^x$ | $e^x$ | Unique function equal to its own derivative |
| **General Exponential** | $a^x$ | $a^x \ln(a)$ | $a > 0, a \ne 1$ |
| **Natural Logarithm** | $\ln(x)$ | $\frac{1}{x}$ | $x > 0$ |
| **General Logarithm** | $\log_a(x)$ | $\frac{1}{x \ln(a)}$ | $x > 0, a > 0, a \ne 1$ |
| **Sine** | $\sin(x)$ | $\cos(x)$ | $x$ measured in radians |
| **Cosine** | $\cos(x)$ | $-\sin(x)$ | $x$ measured in radians |
| **Tangent** | $\tan(x)$ | $\sec^2(x)$ | $x \ne \frac{\pi}{2} + k\pi$ |
| **Secant** | $\sec(x)$ | $\sec(x)\tan(x)$ | $x \ne \frac{\pi}{2} + k\pi$ |
| **Cotangent** | $\cot(x)$ | $-\csc^2(x)$ | $x \ne k\pi$ |
| **Cosecant** | $\csc(x)$ | $-\csc(x)\cot(x)$ | $x \ne k\pi$ |

---

## W8_L3: L'Hôpital’s Rule for Indeterminate Forms

In [[Week 7 - Mathematics]], we encountered limits that produced the indeterminate form $\left[\frac{0}{0}\right]$. While simple polynomials can be factored, limits involving transcendental functions (such as $\lim_{x \to 0} \frac{e^x - 1}{\sin x}$) resist standard algebraic factoring.

**L'Hôpital’s Rule** provides a direct calculus pipeline to resolve indeterminate forms using derivatives.

### 1. The Core Theorem

> [!NOTE] L'Hôpital's Rule Theorem
> Let $f$ and $g$ be differentiable on an open interval around $c$ (except possibly at $c$ itself), with $g'(x) \ne 0$ near $c$.  
> If:
> $$\lim_{x \to c} f(x) = 0 \quad \text{and} \quad \lim_{x \to c} g(x) = 0 \quad \left[\text{Form } \frac{0}{0}\right]$$
> OR
> $$\lim_{x \to c} f(x) = \pm\infty \quad \text{and} \quad \lim_{x \to c} g(x) = \pm\infty \quad \left[\text{Form } \frac{\infty}{\infty}\right]$$
> Then:
> $$\lim_{x \to c} \frac{f(x)}{g(x)} = \lim_{x \to c} \frac{f'(x)}{g'(x)}$$
> provided the limit on the right exists or is $\pm\infty$. The rule applies equally to one-sided limits ($x \to c^+, x \to c^-$) and limits at infinity ($x \to \pm\infty$).

#### Intuition: Race of Instantaneous Rates
Why does this work? Near $x = c$, by linear approximation:
$$f(x) \approx f(c) + f'(c)(x - c) = 0 + f'(c)(x - c)$$
$$g(x) \approx g(c) + g'(c)(x - c) = 0 + g'(c)(x - c)$$
Taking their ratio:
$$\frac{f(x)}{g(x)} \approx \frac{f'(c)(x - c)}{g'(c)(x - c)} = \frac{f'(c)}{g'(c)}$$
The limit of the ratio of values is determined entirely by the **ratio of their instantaneous speeds**!

> [!CAUTION] Crucial Warning: Do NOT Use the Quotient Rule!
> When applying L'Hôpital’s Rule, differentiate the numerator $f(x)$ independently and differentiate the denominator $g(x)$ independently:
> $$\frac{f'(x)}{g'(x)} \quad \textbf{NOT} \quad \left(\frac{f}{g}\right)'$$

---

### 2. Repeated Application
If taking the derivative once still produces an indeterminate form $\left[\frac{0}{0}\right]$ or $\left[\frac{\infty}{\infty}\right]$, and the functions remain differentiable, L'Hôpital’s Rule can be applied a second (or third) time:
$$\lim_{x \to c} \frac{f(x)}{g(x)} = \lim_{x \to c} \frac{f'(x)}{g'(x)} = \lim_{x \to c} \frac{f''(x)}{g''(x)}$$

#### Example:
Evaluate $\lim_{x \to 0} \frac{e^x - 1 - x}{x^2}$.
1. **Check Form:** Direct substitution $x = 0 \implies \frac{e^0 - 1 - 0}{0^2} = \frac{0}{0}$ (Indeterminate).
2. **First Application:**
   $$\lim_{x \to 0} \frac{\frac{d}{dx}[e^x - 1 - x]}{\frac{d}{dx}[x^2]} = \lim_{x \to 0} \frac{e^x - 1}{2x}$$
3. **Check Form Again:** Direct substitution $x = 0 \implies \frac{e^0 - 1}{2(0)} = \frac{0}{0}$ (Still indeterminate).
4. **Second Application:**
   $$\lim_{x \to 0} \frac{\frac{d}{dx}[e^x - 1]}{\frac{d}{dx}[2x]} = \lim_{x \to 0} \frac{e^x}{2} = \frac{e^0}{2} = \frac{1}{2}$$

---

### 3. Converting Other Indeterminate Forms to $\left[\frac{0}{0}\right]$ or $\left[\frac{\infty}{\infty}\right]$

L'Hôpital's Rule can **only** be executed directly on fractions of the form $\frac{0}{0}$ or $\frac{\infty}{\infty}$. Other indeterminate forms must first be converted algebraically:

| Indeterminate Form | Algebraic Expression | Conversion Technique | Target L'Hôpital Form |
| :--- | :--- | :--- | :--- |
| **Indeterminate Quotient** | $\frac{f(x)}{g(x)}$ | Already a valid fraction! Apply L'Hôpital directly. | $\left[\frac{0}{0}\right]$ or $\left[\frac{\infty}{\infty}\right]$ |
| **Indeterminate Product** | $f(x) \cdot g(x)$ ($0 \cdot \infty$) | Rewrite as $\frac{f(x)}{1/g(x)}$ or $\frac{g(x)}{1/f(x)}$. | $\left[\frac{0}{0}\right]$ or $\left[\frac{\infty}{\infty}\right]$ |
| **Indeterminate Difference** | $f(x) - g(x)$ ($\infty - \infty$) | Combine via common denominator, factor, or conjugate. | $\left[\frac{0}{0}\right]$ or $\left[\frac{\infty}{\infty}\right]$ |
| **Exponential Forms** | $[f(x)]^{g(x)}$ ($1^\infty, 0^0, \infty^0$) | Set $y = f^g$, take $\ln y = g \ln f$, find $\lim \ln y$, then $e^{\lim \ln y}$. | Converts to $[0 \cdot \infty] \to \left[\frac{0}{0}\right]$ |

*Product Example:* $\lim_{x \to 0^+} x \ln x = \lim_{x \to 0^+} \frac{\ln x}{1/x} = \lim_{x \to 0^+} \frac{1/x}{-1/x^2} = \lim_{x \to 0^+} (-x) = 0$.

---

## W8_L4: Tangent Lines, Normal Lines & Linear Approximations

### 1. Equations of Tangent and Normal Lines
Because the derivative $f'(x_0)$ represents the exact slope of the curve at point $P(x_0, f(x_0))$, we can construct precise geometric lines through that point.

#### The Tangent Line Equation
Using the point-slope formula $y - y_0 = m(x - x_0)$ with slope $m = f'(x_0)$:
$$y - f(x_0) = f'(x_0)(x - x_0)$$
$$\implies T(x) = f(x_0) + f'(x_0)(x - x_0)$$

#### The Normal Line Equation
The **Normal Line** is the line perpendicular to the tangent line at the point of tangency.  
Recall from [[Week 2 - Mathematics]] that perpendicular lines have negative reciprocal slopes:
$$m_{\text{normal}} = -\frac{1}{m_{\text{tangent}}} = -\frac{1}{f'(x_0)} \quad (\text{provided } f'(x_0) \ne 0)$$
$$y - f(x_0) = -\frac{1}{f'(x_0)}(x - x_0)$$

---

### 2. Linear Approximation (Tangent Line Approximation)
Near a chosen base point $x = a$, any differentiable curve looks almost identical to its tangent line. If we zoom into a smooth curve on Desmos or GeoGebra, the curve flattens out into a straight line.

> [!NOTE] Linear Approximation Definition
> For $x$ close to $a$, the function $f(x)$ is approximated by its tangent line $L(x)$:
> $$f(x) \approx L(x) = f(a) + f'(a)(x - a)$$
> where:
> * $a$ is the **base point** (a value where $f(a)$ and $f'(a)$ are easy to compute exactly).
> * $\Delta x = (x - a)$ is the small change in the input.
> * $df = f'(a) \Delta x$ is the linear estimate of the change in the output.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 265" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w8-lin-ax" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.5"/>
    </marker>
  </defs>

  <!-- Theme-Adaptive Card Frame -->
  <rect x="10" y="10" width="720" height="245" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>

  <!-- Axes -->
  <line x1="50" y1="215" x2="685" y2="215" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w8-lin-ax)"/>
  <line x1="80" y1="235" x2="80" y2="25" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w8-lin-ax)"/>
  <text x="693" y="219" fill="currentColor" opacity="0.6" font-size="11" font-weight="600">x</text>
  <text x="80" y="21" fill="currentColor" opacity="0.6" font-size="11" font-weight="600" text-anchor="middle">y</text>

  <!-- Exact Concave-Down Curve: M 110 200 Q 300 40 600 60 -->
  <path d="M 110 200 Q 300 40 600 60" fill="none" stroke="#38bdf8" stroke-width="3"/>
  <text x="610" y="64" fill="#38bdf8" font-size="12.5" font-weight="700">y = f(x)</text>

  <!-- Exact Tangent Line at (256.5, 110): slope = -0.4245 -->
  <line x1="120" y1="168" x2="475" y2="17" stroke="#f43f5e" stroke-width="2.4"/>
  <text x="482" y="25" fill="#f43f5e" font-size="12" font-weight="700">Tangent L(x)</text>

  <!-- Base Point a (t = 0.35 -> x = 256.5, y = 110) -->
  <line x1="256.5" y1="110" x2="256.5" y2="215" stroke="#fbbf24" stroke-width="1.4" stroke-dasharray="3,3"/>
  <circle cx="256.5" cy="110" r="5" fill="#fbbf24"/>
  <text x="256.5" y="232" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">a</text>
  <text x="246" y="102" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="end">(a, f(a))</text>

  <!-- Target Point x (t = 0.65 -> x = 403.5, curve y = 68, tangent y = 47.6) -->
  <line x1="403.5" y1="68" x2="403.5" y2="215" stroke="#94a3b8" stroke-width="1.4" stroke-dasharray="3,3"/>
  <text x="403.5" y="232" fill="currentColor" opacity="0.85" font-size="12" font-weight="700" text-anchor="middle">x</text>

  <!-- Vertical Error Bracket between L(x) at y=47.6 and f(x) at y=68 -->
  <line x1="403.5" y1="48" x2="403.5" y2="68" stroke="#ef4444" stroke-width="3.2"/>
  <circle cx="403.5" cy="48" r="4.5" fill="#f43f5e"/>
  <circle cx="403.5" cy="68" r="4.5" fill="#38bdf8"/>

  <!-- Clean Non-overlapping Labels on Right of x -->
  <text x="418" y="50" fill="#f43f5e" font-size="11" font-weight="700">L(x) (Linear Approx.)</text>
  <text x="418" y="63" fill="#ef4444" font-size="10.5" font-weight="700">Error E(x) = |L(x) − f(x)|</text>
  <text x="418" y="77" fill="#38bdf8" font-size="11" font-weight="700">f(x) (True Value)</text>
</svg>
</div>

#### Overestimate vs. Underestimate (Role of Concavity):
* If the curve is **concave down** ($f''(x) < 0$), the tangent line lies **above** the curve. The approximation $L(x)$ is an **overestimate** ($L(x) > f(x)$).
* If the curve is **concave up** ($f''(x) > 0$), the tangent line lies **below** the curve. The approximation $L(x)$ is an **underestimate** ($L(x) < f(x)$).

---

## W8_L5: Critical Points, Monotonicity & Extrema (Optimization)

The most ubiquitous task in data science is **optimization**: finding the lowest loss, the maximum classification accuracy, or the most efficient allocation of resources. This requires identifying peak and trough points on a function.

### 1. Definitions: Stationary Points vs. Critical Points

> [!NOTE] Definition: Critical Point
> A point $x = c$ in the **domain** of $f$ is called a **Critical Point** if either:
> 1. $f'(c) = 0$ (The tangent line is horizontal; also called a **Stationary Point**), OR
> 2. $f'(c)$ **Does Not Exist** (A sharp corner, cusp, or vertical tangent).

*Key Trap:* If $f(c)$ is not defined (such as at a vertical asymptote or a hole), $c$ is **not** in the domain, and therefore cannot be a critical point!

---

### 2. Fermat's Theorem on Local Extrema

> [!NOTE] Fermat’s Interior Extremum Theorem
> If $f$ has a local maximum or local minimum at an interior point $x = c$, and if $f'(c)$ exists, then:
> $$f'(c) = 0$$

*Consequence:* To find local peaks and valleys, we only need to look at **critical points**!  
*Caution:* The converse is **not** true. A critical point is merely a *candidate*. Not every critical point is an extremum!
* *Example:* For $f(x) = x^3$, $f'(x) = 3x^2 \implies f'(0) = 0$. So $x = 0$ is a critical point. But $x = 0$ is neither a local maximum nor a local minimum—it is a horizontal point of inflection!

---

### 3. Monotonicity (Increasing / Decreasing Test)
A function's derivative tells us the direction of its graph:

| Sign of Derivative on Interval $(a, b)$ | Geometric Meaning | Behavior of Function |
| :--- | :--- | :--- |
| $\mathbf{f'(x) > 0}$ | Slopes are positive | $f$ is **strictly increasing** ($\nearrow$) |
| $\mathbf{f'(x) < 0}$ | Slopes are negative | $f$ is **strictly decreasing** ($\searrow$) |
| $\mathbf{f'(x) = 0}$ | Slopes are horizontal | $f$ is **constant** ($\to$) |

---

### 4. The First Derivative Test for Local Extrema
Suppose $c$ is a critical point of a continuous function $f$:

1. **Local Maximum:** If $f'(x)$ changes sign from **positive to negative** ($+ \to -$) as $x$ increases through $c$ (the graph climbs, reaches peak $c$, then falls).
2. **Local Minimum:** If $f'(x)$ changes sign from **negative to positive** ($- \to +$) as $x$ increases through $c$ (the graph descends, reaches trough $c$, then climbs).
3. **No Extremum:** If $f'(x)$ does not change sign ($+ \to +$ or $- \to -$), then $c$ is neither a maximum nor a minimum.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 225" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Sub-card 1: Local Max (exact vertex at (110, 80)) -->
  <g transform="translate(15, 15)">
    <rect width="220" height="195" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.5"/>
    <path d="M 30 140 Q 110 20 190 140" fill="none" stroke="#34d399" stroke-width="2.8"/>
    <line x1="62" y1="80" x2="158" y2="80" stroke="#fbbf24" stroke-width="2" stroke-dasharray="4,3"/>
    <circle cx="110" cy="80" r="5" fill="#fbbf24"/>
    <text x="52" y="114" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">f'(x) &gt; 0</text>
    <text x="168" y="114" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">f'(x) &lt; 0</text>
    <text x="110" y="166" fill="#34d399" font-size="12.5" font-weight="700" text-anchor="middle">Local Maximum (+ to −)</text>
    <text x="110" y="182" fill="#94a3b8" font-size="10.5" text-anchor="middle">f''(c) &lt; 0 (Concave Down)</text>
  </g>

  <!-- Sub-card 2: Local Min (exact vertex at (110, 115)) -->
  <g transform="translate(270, 15)">
    <rect width="220" height="195" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.5"/>
    <path d="M 30 55 Q 110 175 190 55" fill="none" stroke="#38bdf8" stroke-width="2.8"/>
    <line x1="62" y1="115" x2="158" y2="115" stroke="#fbbf24" stroke-width="2" stroke-dasharray="4,3"/>
    <circle cx="110" cy="115" r="5" fill="#fbbf24"/>
    <text x="52" y="92" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">f'(x) &lt; 0</text>
    <text x="168" y="92" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">f'(x) &gt; 0</text>
    <text x="110" y="166" fill="#38bdf8" font-size="12.5" font-weight="700" text-anchor="middle">Local Minimum (− to +)</text>
    <text x="110" y="182" fill="#94a3b8" font-size="10.5" text-anchor="middle">f''(c) &gt; 0 (Concave Up)</text>
  </g>

  <!-- Sub-card 3: Inflection Point (exact horizontal tangent at (110, 95)) -->
  <g transform="translate(525, 15)">
    <rect width="220" height="195" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.5"/>
    <path d="M 30 142 Q 65 95 110 95 Q 155 95 190 48" fill="none" stroke="#a78bfa" stroke-width="2.8"/>
    <line x1="62" y1="95" x2="158" y2="95" stroke="#fbbf24" stroke-width="2" stroke-dasharray="4,3"/>
    <circle cx="110" cy="95" r="5" fill="#fbbf24"/>
    <text x="54" y="134" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">f'(x) &gt; 0</text>
    <text x="166" y="72" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">f'(x) &gt; 0</text>
    <text x="110" y="166" fill="#a78bfa" font-size="12.5" font-weight="700" text-anchor="middle">Inflection Point (+ to +)</text>
    <text x="110" y="182" fill="#94a3b8" font-size="10.5" text-anchor="middle">f''(c) = 0 (No Extremum)</text>
  </g>
</svg>
</div>

---

### 5. Concavity & The Second Derivative Test
The second derivative $f''(x) = \frac{d^2 y}{dx^2}$ is the rate of change of the slope.

| Condition at $c$ (given $f'(c) = 0$) | Concavity Shape | Tangent Position | Conclusion |
| :--- | :--- | :--- | :--- |
| $\mathbf{f''(c) < 0}$ | Concave Down ($\cap$) | Above curve (spills water) | **Local Maximum** |
| $\mathbf{f''(c) > 0}$ | Concave Up ($\cup$) | Below curve (holds water) | **Local Minimum** |
| $\mathbf{f''(c) = 0}$ | Concavity may change | May cross curve at inflection | **Test Inconclusive** (use 1st Deriv. Test!) |

* **Point of Inflection:** A point on the curve where the concavity switches from concave up to concave down, or vice versa (requires $f''(c) = 0$ or undefined, **and** a sign change in $f''(x)$ across $c$).

---

## W8_L6: Global Extrema on Closed Intervals (Extreme Value Theorem)

In real-world data science problems, we operate within restricted parameter boundaries (e.g., probability $p \in [0, 1]$, learning rate $\alpha \in [10^{-5}, 1.0]$).

### 1. The Extreme Value Theorem (EVT)
Recall from [[Week 7 - Mathematics]]:
> [!NOTE] Extreme Value Theorem
> If a real-valued function $f$ is **continuous** on a **closed and bounded interval** $[a, b]$, then $f$ is guaranteed to attain both an **Absolute (Global) Maximum** and an **Absolute (Global) Minimum** at least once on $[a, b]$.

### 2. The Closed Interval Method (The Candidate Test)
To find absolute extrema of a continuous function on $[a, b]$:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 175" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w8-evt-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- Step 1 -->
  <rect x="15" y="20" width="165" height="135" rx="10" fill="#38bdf8" fill-opacity="0.06" stroke="#38bdf8" stroke-width="1.6"/>
  <text x="97" y="45" fill="#38bdf8" font-size="12.5" font-weight="700" text-anchor="middle">Step 1: Critical Pts</text>
  <text x="97" y="72" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Solve f'(x) = 0</text>
  <text x="97" y="92" fill="#94a3b8" font-size="10.5" text-anchor="middle">and find where</text>
  <text x="97" y="108" fill="#94a3b8" font-size="10.5" text-anchor="middle">f'(x) is undefined</text>
  <text x="97" y="136" fill="#38bdf8" font-size="10.5" font-weight="600" text-anchor="middle">Candidate Peaks/Valleys</text>

  <line x1="180" y1="88" x2="200" y2="88" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w8-evt-arr)"/>

  <!-- Step 2 -->
  <rect x="205" y="20" width="165" height="135" rx="10" fill="#a78bfa" fill-opacity="0.06" stroke="#a78bfa" stroke-width="1.6"/>
  <text x="287" y="45" fill="#a78bfa" font-size="12.5" font-weight="700" text-anchor="middle">Step 2: Filter to (a, b)</text>
  <text x="287" y="72" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Keep cᵢ ∈ (a, b)</text>
  <text x="287" y="92" fill="#94a3b8" font-size="10.5" text-anchor="middle">Discard any points</text>
  <text x="287" y="108" fill="#94a3b8" font-size="10.5" text-anchor="middle">outside [a, b]</text>
  <text x="287" y="136" fill="#a78bfa" font-size="10.5" font-weight="600" text-anchor="middle">Domain Check</text>

  <line x1="370" y1="88" x2="390" y2="88" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w8-evt-arr)"/>

  <!-- Step 3 -->
  <rect x="395" y="20" width="165" height="135" rx="10" fill="#fbbf24" fill-opacity="0.06" stroke="#fbbf24" stroke-width="1.6"/>
  <text x="477" y="45" fill="#fbbf24" font-size="12.5" font-weight="700" text-anchor="middle">Step 3: Evaluate All</text>
  <text x="477" y="72" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Plug into f(x):</text>
  <text x="477" y="92" fill="#94a3b8" font-size="10.5" text-anchor="middle">Compute f(cᵢ) and</text>
  <text x="477" y="108" fill="#94a3b8" font-size="10.5" text-anchor="middle">endpoints f(a), f(b)</text>
  <text x="477" y="136" fill="#fbbf24" font-size="10.5" font-weight="600" text-anchor="middle">Never Skip Endpoints!</text>

  <line x1="560" y1="88" x2="580" y2="88" stroke="#38bdf8" stroke-width="1.8" marker-end="url(#w8-evt-arr)"/>

  <!-- Step 4 -->
  <rect x="585" y="20" width="160" height="135" rx="10" fill="#34d399" fill-opacity="0.06" stroke="#34d399" stroke-width="1.6"/>
  <text x="665" y="45" fill="#34d399" font-size="12.5" font-weight="700" text-anchor="middle">Step 4: Compare</text>
  <text x="665" y="72" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">Pick Global Winners</text>
  <text x="665" y="92" fill="#94a3b8" font-size="10.5" text-anchor="middle">Largest = Global Max</text>
  <text x="665" y="108" fill="#94a3b8" font-size="10.5" text-anchor="middle">Smallest = Global Min</text>
  <text x="665" y="136" fill="#34d399" font-size="10.5" font-weight="600" text-anchor="middle">EVT Guaranteed</text>
</svg>
</div>

#### Complete Worked Example:
Find the absolute maximum and minimum of $f(x) = 2x^3 - 3x^2 - 12x + 5$ on the closed interval $[0, 3]$.
1. **Differentiate:**
   $$f'(x) = 6x^2 - 6x - 12 = 6(x^2 - x - 2) = 6(x - 2)(x + 1)$$
2. **Find Critical Points ($f'(x) = 0$):**
   $$x = 2 \quad \text{and} \quad x = -1$$
3. **Filter to $[0, 3]$:**
   * $x = 2$ lies inside $[0, 3]$ $\implies$ **Keep**.
   * $x = -1$ lies outside $[0, 3]$ $\implies$ **Discard!**
4. **Evaluate at critical points and boundaries:**
   * Left endpoint $x = 0$:  
     $$f(0) = 2(0)^3 - 3(0)^2 - 12(0) + 5 = \mathbf{5}$$
   * Critical point $x = 2$:  
     $$f(2) = 2(8) - 3(4) - 12(2) + 5 = 16 - 12 - 24 + 5 = \mathbf{-15}$$
   * Right endpoint $x = 3$:  
     $$f(3) = 2(27) - 3(9) - 12(3) + 5 = 54 - 27 - 36 + 5 = \mathbf{-4}$$
5. **Conclusion:**
   * **Absolute Maximum:** $5$ at $x = 0$.
   * **Absolute Minimum:** $-15$ at $x = 2$.

---

## Applied Problem Tutorials & Graded Assignment Walkthroughs (W8_T1 – W8_T7)

### Tutorial W8_T1: Computing Derivatives from First Principles
**Problem:** Derive the derivative of $f(x) = \frac{1}{\sqrt{x}}$ for $x > 0$ strictly using the limit definition.

**Step-by-Step Solution:**
1. Setup the difference quotient:
   $$f'(x) = \lim_{h \to 0} \frac{\frac{1}{\sqrt{x+h}} - \frac{1}{\sqrt{x}}}{h}$$
2. Combine fractions in the numerator:
   $$f'(x) = \lim_{h \to 0} \frac{\frac{\sqrt{x} - \sqrt{x+h}}{\sqrt{x}\sqrt{x+h}}}{h} = \lim_{h \to 0} \frac{\sqrt{x} - \sqrt{x+h}}{h \sqrt{x}\sqrt{x+h}}$$
3. Rationalize the numerator by multiplying numerator and denominator by $(\sqrt{x} + \sqrt{x+h})$:
   $$\frac{(\sqrt{x} - \sqrt{x+h})(\sqrt{x} + \sqrt{x+h})}{h \sqrt{x}\sqrt{x+h}(\sqrt{x} + \sqrt{x+h})} = \frac{x - (x + h)}{h \sqrt{x}\sqrt{x+h}(\sqrt{x} + \sqrt{x+h})} = \frac{-h}{h \sqrt{x}\sqrt{x+h}(\sqrt{x} + \sqrt{x+h})}$$
4. Cancel the nonzero factor $h$:
   $$= \lim_{h \to 0} \frac{-1}{\sqrt{x}\sqrt{x+h}(\sqrt{x} + \sqrt{x+h})}$$
5. Substitute $h = 0$:
   $$f'(x) = \frac{-1}{\sqrt{x}\sqrt{x}(\sqrt{x} + \sqrt{x})} = \frac{-1}{x \cdot (2\sqrt{x})} = -\frac{1}{2x^{3/2}} = -\frac{1}{2}x^{-3/2}$$
   *(Matches the Power Rule: $\frac{d}{dx}[x^{-1/2}] = -\frac{1}{2}x^{-3/2}$).* $\blacksquare$

---

### Tutorial W8_T2: Differentiability of Piecewise Functions
**Problem:** Find constants $a$ and $b$ so that the function is differentiable everywhere:
$$f(x) = \begin{cases} ax^2 + 1, & x \le 1 \\ 2x + b, & x > 1 \end{cases}$$

**Step-by-Step Solution:**
For $f$ to be differentiable at $x = 1$, it must satisfy two conditions:
1. **Condition 1: $f$ must be continuous at $x = 1$.**
   * $\lim_{x \to 1^-} f(x) = a(1)^2 + 1 = a + 1$
   * $\lim_{x \to 1^+} f(x) = 2(1) + b = 2 + b$
   * Equating limits:
     $$a + 1 = 2 + b \implies a - b = 1 \quad \text{--- (Equation 1)}$$
2. **Condition 2: Left-Hand Derivative must equal Right-Hand Derivative at $x = 1$.**
   * For $x < 1$: $f'(x) = \frac{d}{dx}[ax^2 + 1] = 2ax \implies f'_-(1) = 2a(1) = 2a$
   * For $x > 1$: $f'(x) = \frac{d}{dx}[2x + b] = 2 \implies f'_+(1) = 2$
   * Equating derivatives:
     $$2a = 2 \implies \mathbf{a = 1}$$
3. **Solve for $b$:**
   * Substituting $a = 1$ into Equation 1:
     $$1 - b = 1 \implies \mathbf{b = 0}$$
*Final Answer:* $a = 1, b = 0$.

---

### Tutorial W8_T3: Advanced Chain Rule & Implicit Differentiation
**Problem:** Find the slope of the tangent line to the ellipse $x^2 + 4y^2 = 25$ at the point $(3, 2)$.

**Step-by-Step Solution:**
1. Differentiate both sides with respect to $x$, applying the Chain Rule to $y^2$ (since $y$ is an implicit function of $x$):
   $$\frac{d}{dx}[x^2] + \frac{d}{dx}[4y^2] = \frac{d}{dx}[25]$$
   $$2x + 4 \cdot \left(2y \frac{dy}{dx}\right) = 0$$
   $$2x + 8y \frac{dy}{dx} = 0$$
2. Isolate $\frac{dy}{dx}$:
   $$8y \frac{dy}{dx} = -2x \implies \frac{dy}{dx} = -\frac{2x}{8y} = -\frac{x}{4y}$$
3. Evaluate at $(x_0, y_0) = (3, 2)$:
   $$m = \left.\frac{dy}{dx}\right|_{(3, 2)} = -\frac{3}{4(2)} = -\frac{3}{8}$$
*Equation of Tangent Line:* $y - 2 = -\frac{3}{8}(x - 3) \implies 3x + 8y = 25$.

---

### Tutorial W8_T4: Indeterminate Forms via L'Hôpital's Rule
**Problem:** Evaluate $\lim_{x \to 0} \frac{\sin(3x) - 3x}{x^3}$.

**Step-by-Step Solution:**
1. Check Form: $x = 0 \implies \frac{\sin(0) - 0}{0} = \frac{0}{0}$ (Indeterminate).
2. Apply L'Hôpital 1:
   $$\lim_{x \to 0} \frac{3\cos(3x) - 3}{3x^2} = \lim_{x \to 0} \frac{\cos(3x) - 1}{x^2}$$
   Check Form: $x = 0 \implies \frac{1 - 1}{0} = \frac{0}{0}$.
3. Apply L'Hôpital 2:
   $$\lim_{x \to 0} \frac{-3\sin(3x)}{2x}$$
   Check Form: $x = 0 \implies \frac{0}{0}$.
4. Apply L'Hôpital 3:
   $$\lim_{x \to 0} \frac{-9\cos(3x)}{2} = \frac{-9\cos(0)}{2} = -\frac{9}{2}$$

---

### Tutorial W8_T5: Exponential Indeterminate Limit $[1^\infty]$
**Problem:** Evaluate $\lim_{x \to 0} (1 + 2x)^{1/x}$.

**Step-by-Step Solution:**
1. Check Form: As $x \to 0$, base $(1 + 2x) \to 1$ and exponent $1/x \to \infty$. Form is $[1^\infty]$.
2. Let $y = (1 + 2x)^{1/x}$. Take the natural log:
   $$\ln y = \ln\left((1 + 2x)^{1/x}\right) = \frac{1}{x} \ln(1 + 2x) = \frac{\ln(1 + 2x)}{x}$$
3. Take the limit as $x \to 0$:
   $$\lim_{x \to 0} \ln y = \lim_{x \to 0} \frac{\ln(1 + 2x)}{x} \quad \left[\text{Form } \frac{0}{0}\right]$$
4. Apply L'Hôpital's Rule:
   $$\lim_{x \to 0} \frac{\frac{2}{1 + 2x}}{1} = \frac{2}{1 + 0} = 2$$
5. Solve for $y$:
   $$\ln(L) = 2 \implies L = e^2$$

---

### Tutorial W8_T6: Linear Approximation in Practice
**Problem:** Use linear approximation to approximate the numerical value of $\sqrt{26}$.

**Step-by-Step Solution:**
1. Choose function and base point:
   * Function: $f(x) = \sqrt{x} = x^{1/2}$
   * Base point: $a = 25$ (the closest integer with a clean square root)
   * Target point: $x = 26 \implies \Delta x = 26 - 25 = 1$
2. Compute $f(a)$ and $f'(a)$:
   * $f(25) = \sqrt{25} = 5$
   * $f'(x) = \frac{1}{2\sqrt{x}} \implies f'(25) = \frac{1}{2\sqrt{25}} = \frac{1}{10} = 0.1$
3. Apply formula $L(x) = f(a) + f'(a)(x - a)$:
   $$\sqrt{26} \approx 5 + 0.1(26 - 25) = 5 + 0.1(1) = \mathbf{5.1}$$
*(True value: $\sqrt{26} \approx 5.0990195$. The linear approximation error is only $0.00098$ or under $0.02\%$!).*

---

### Tutorial W8_T7: Optimization & Critical Point Classification
**Problem:** Find all critical points of $f(x) = x^4 - 4x^3$ and classify them using the Second Derivative Test.

**Step-by-Step Solution:**
1. Compute first derivative:
   $$f'(x) = 4x^3 - 12x^2 = 4x^2(x - 3)$$
2. Set $f'(x) = 0$:
   $$4x^2(x - 3) = 0 \implies x = 0 \quad \text{or} \quad x = 3$$
   Critical points are at $x = 0$ and $x = 3$.
3. Compute second derivative:
   $$f''(x) = 12x^2 - 24x = 12x(x - 2)$$
4. Test critical point $x = 3$:
   $$f''(3) = 12(3)(3 - 2) = 36 > 0 \implies \text{Concave Up} \implies \mathbf{\text{Local Minimum at } x = 3}$$
   Value: $f(3) = 3^4 - 4(3)^3 = 81 - 108 = -27$.
5. Test critical point $x = 0$:
   $$f''(0) = 0 \implies \text{Second Derivative Test is }\textbf{Inconclusive}!$$
6. Apply First Derivative Test around $x = 0$:
   * For $x \in (-1, 0)$, pick $x = -0.5$: $f'(-0.5) = 4(-0.5)^2(-0.5 - 3) = 4(0.25)(-3.5) = -3.5 < 0$.
   * For $x \in (0, 1)$, pick $x = 0.5$: $f'(0.5) = 4(0.5)^2(0.5 - 3) = 4(0.25)(-2.5) = -2.5 < 0$.
   * Because $f'(x)$ is negative on both sides of $x = 0$ (no sign change), $x = 0$ is **neither a maximum nor a minimum** (it is a horizontal inflection point).

---

## Derivatives, Tangents & Optimization in Data Science & Machine Learning

Calculus is not just an academic exercise—it is the computational engine powering every major machine learning model.

### 1. Gradient Descent: Moving Along the Tangent
In ML, we have a parameter $w$ and a loss function $J(w)$. To find the weights that minimize prediction error, we take iterative steps in the direction opposite to the slope:

$$w_{t+1} = w_t - \eta \cdot J'(w_t)$$

where $\eta > 0$ is the **learning rate**.
* If $J'(w_t) > 0$ (positive slope), the loss is increasing; subtracting moves us leftward ($\leftarrow$) toward the valley.
* If $J'(w_t) < 0$ (negative slope), the loss is decreasing; subtracting a negative moves us rightward ($\rightarrow$) toward the valley.
* At the minimum (critical point), $J'(w^*) = 0$, and weight updates naturally stop.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 245" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w8-gd-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#fbbf24"/>
    </marker>
    <marker id="w8-gd-ax" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.5"/>
    </marker>
  </defs>

  <!-- Theme-Adaptive Card Frame -->
  <rect x="10" y="10" width="720" height="225" rx="10" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>

  <!-- Axes -->
  <line x1="65" y1="200" x2="680" y2="200" stroke="currentColor" stroke-width="1.2" opacity="0.35" marker-end="url(#w8-gd-ax)"/>
  <text x="688" y="204" fill="currentColor" opacity="0.6" font-size="11" font-weight="600">w</text>

  <!-- Exact Loss Bowl: M 110 35 Q 370 285 630 35 -->
  <path d="M 110 35 Q 370 285 630 35" fill="none" stroke="#818cf8" stroke-width="3.2"/>
  <text x="640" y="42" fill="#818cf8" font-size="12.5" font-weight="700">Loss J(w)</text>

  <!-- Left Point w0 (t = 0.18 -> (204, 109), exact tangent slope = +0.615) -->
  <line x1="155" y1="79" x2="253" y2="139" stroke="#f43f5e" stroke-width="2" stroke-dasharray="4,3"/>
  <circle cx="204" cy="109" r="5" fill="#f43f5e"/>
  <text x="200" y="68" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">w₀: J'(w₀) &lt; 0</text>

  <!-- Step Arrow 1: w0 -> w1 -->
  <path d="M 212 117 Q 245 142 278 145" fill="none" stroke="#fbbf24" stroke-width="2" marker-end="url(#w8-gd-arr)"/>
  <text x="242" y="158" fill="#fbbf24" font-size="10.5" font-weight="700" text-anchor="middle">Step +</text>

  <!-- Point w1 (t = 0.34 -> (287, 147)) -->
  <circle cx="287" cy="147" r="4.5" fill="#fbbf24"/>
  <text x="287" y="135" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">w₁</text>

  <!-- Exact Minimum Point w* (t = 0.50 -> (370, 160)) -->
  <line x1="312" y1="160" x2="428" y2="160" stroke="#34d399" stroke-width="2.4"/>
  <circle cx="370" cy="160" r="6" fill="#34d399"/>
  <text x="370" y="186" fill="#34d399" font-size="11.5" font-weight="700" text-anchor="middle">Optimal w*: J'(w*) = 0</text>

  <!-- Right Point w (t = 0.80 -> (526, 115), exact tangent slope = -0.577) -->
  <line x1="475" y1="144" x2="577" y2="86" stroke="#f43f5e" stroke-width="2" stroke-dasharray="4,3"/>
  <circle cx="526" cy="115" r="5" fill="#f43f5e"/>
  <text x="530" y="72" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">w: J'(w) &gt; 0</text>

  <!-- Step Arrow 2: right w -> valley -->
  <path d="M 516 123 Q 480 148 442 152" fill="none" stroke="#fbbf24" stroke-width="2" marker-end="url(#w8-gd-arr)"/>
  <text x="484" y="162" fill="#fbbf24" font-size="10.5" font-weight="700" text-anchor="middle">Step −</text>
</svg>
</div>

---

### 2. Learning Rate and Linear Approximation Violation
Linear approximation tells us:
$$J(w + \Delta w) \approx J(w) + J'(w)\Delta w$$
This approximation is valid **only for small steps** ($\Delta w \to 0$).
* If the learning rate $\eta$ is chosen **too small**, convergence is agonizingly slow.
* If $\eta$ is chosen **too large**, the step leaves the region where the linear tangent is a valid approximation, causing gradient descent to **overshoot, oscillate, or blow up to infinity**!

---

### 3. Activation Functions & Backpropagation Derivatives
During neural network training, gradients propagate backward layer-by-layer via the Chain Rule. Every layer multiplies by the derivative of its activation function:

1. **Sigmoid Function:**
   $$\sigma(z) = \frac{1}{1 + e^{-z}}$$
   Its derivative has a beautiful symmetric form:
   $$\sigma'(z) = \sigma(z)(1 - \sigma(z))$$
   *The Vanishing Gradient Trap:* Since $\sigma(z) \in (0, 1)$, its maximum possible derivative occurs at $z = 0$, where $\sigma'(0) = 0.5(1 - 0.5) = 0.25$.  
   In a 10-layer network, $(0.25)^{10} \approx 9.5 \times 10^{-7} \approx 0$. Gradients vanish to zero, preventing deep layers from learning!
2. **ReLU Function (Rectified Linear Unit):**
   $$f(z) = \max(0, z) \implies f'(z) = \begin{cases} 1, & z > 0 \\ 0, & z < 0 \\ \text{undefined}, & z = 0 \end{cases}$$
   Because the derivative is strictly $1$ for all positive inputs, ReLU completely prevents the vanishing gradient problem in deep neural networks.

---

### 4. Newton’s Method for Quadratic Optimization
While Gradient Descent uses the First Derivative (linear approximation), **Newton's Optimization Method** fits a parabola using both the First and Second Derivatives (Taylor quadratic approximation):
$$J(w) \approx J(w_0) + J'(w_0)(w - w_0) + \frac{1}{2}J''(w_0)(w - w_0)^2$$
Setting the derivative of this parabola to zero yields the celebrated **Newton update step**:
$$w_{t+1} = w_t - \frac{J'(w_t)}{J''(w_t)}$$
* In multiple dimensions, $J'(w)$ becomes the **Gradient vector** $\nabla J$, and $J''(w)$ becomes the **Hessian matrix** $H$. Newton's method converges quadratically (much faster than gradient descent), but requires computing matrix inverses.

---

## Week 8 Master Summary & Exam Revision Quick Sheet

### Core Concepts & Formulas Summary

| Mathematical Concept | Formal Definition / Condition | Evaluation Method / Test | Key Property / Trap |
| :--- | :--- | :--- | :--- |
| **Derivative Definition** | $f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$ | First principles limit evaluation. | Measures instantaneous tangent slope. |
| **Differentiability** | $\text{LHD} = \text{RHD}$ finite at $x = c$ | One-sided difference quotients. | Differentiability $\implies$ Continuity. (Converse is false!). |
| **Power Rule** | $\frac{d}{dx}[x^n] = n x^{n-1}$ | Bring power down, reduce power by 1. | Valid for all real powers $n \in \mathbb{R}$. |
| **Product Rule** | $(uv)' = u'v + uv'$ | Differentiate one at a time and sum. | $(uv)' \ne u'v'$! |
| **Quotient Rule** | $\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$ | Low d-High minus High d-Low over Low$^2$. | Mind the minus sign order in numerator! |
| **Chain Rule** | $\frac{d}{dx}[f(g(x))] = f'(g(x)) \cdot g'(x)$ | Outer derivative times inner derivative. | Do not forget to multiply by inner derivative $g'(x)$. |
| **L'Hôpital's Rule** | $\lim \frac{f}{g} = \lim \frac{f'}{g'}$ | Apply ONLY if form is $\left[\frac{0}{0}\right]$ or $\left[\frac{\infty}{\infty}\right]$. | Differentiate numerator and denominator separately (no quotient rule). |
| **Tangent Line** | $y - f(a) = f'(a)(x - a)$ | Point-slope formula with $m = f'(a)$. | Normal line slope is $-1/f'(a)$. |
| **Linear Approx.** | $f(x) \approx f(a) + f'(a)(x - a)$ | Tangent line evaluation for $x \approx a$. | Overestimate if $f'' < 0$; underestimate if $f'' > 0$. |
| **Critical Point** | $c \in \text{Domain}$ where $f'(c) = 0$ or DNE | Solve $f'(x) = 0$ and check non-differentiable points. | Candidates for local extrema (Fermat's Theorem). |
| **First Derivative Test** | Sign change of $f'(x)$ across $c$ | $+ \to - \implies$ Max; $- \to + \implies$ Min. | No sign change $\implies$ Inflection point (no extremum). |
| **Second Derivative Test** | Check sign of $f''(c)$ when $f'(c) = 0$ | $f''(c) < 0 \implies$ Max; $f''(c) > 0 \implies$ Min. | Inconclusive if $f''(c) = 0$ (must use 1st Deriv. Test). |
| **Closed Interval Method** | Extreme Value Theorem on $[a, b]$ | Compare critical values $f(c_i)$ with endpoints $f(a), f(b)$. | Must test boundary endpoints! |

---

### Top 5 Exam Traps to Avoid in Week 8

> [!CAUTION] Top 5 Pitfalls for Week 8 Tests & Assignments
> 1. **Assuming Continuity Implies Differentiability:**
>    * Continuous graphs with corners ($|x|$), cusps ($x^{2/3}$), or vertical tangents ($x^{1/3}$) have **NO derivative** at those points. Never assume a continuous function can be differentiated everywhere!
> 2. **Using the Quotient Rule Inside L'Hôpital's Rule:**
>    * When applying L'Hôpital’s Rule to $\lim \frac{f(x)}{g(x)}$, differentiate the top and bottom individually: $\frac{f'(x)}{g'(x)}$. Do **not** compute $\left(\frac{f}{g}\right)'$!
> 3. **Applying L'Hôpital's Rule When Not Indeterminate:**
>    * If direct substitution gives a determinate value like $\frac{0}{5} = 0$ or $\frac{3}{2}$, applying L'Hôpital will yield completely incorrect answers. **Always check the form first!**
> 4. **Forgetting to Test Boundary Endpoints for Absolute Extrema:**
>    * On a closed interval $[a, b]$, the absolute maximum or minimum frequently occurs at the endpoints $x = a$ or $x = b$, where $f'(x) \ne 0$. Always evaluate $f(a)$ and $f(b)$ alongside your critical points.
> 5. **Missing the Inner Derivative in the Chain Rule:**
>    * When differentiating $\sin(x^3)$ or $e^{5x^2}$, never write $\cos(x^3)$ or $e^{5x^2}$. You must multiply by the derivative of the inside: $3x^2 \cos(x^3)$ and $10x e^{5x^2}$.
