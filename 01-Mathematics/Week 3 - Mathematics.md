# Week 3: Quadratic Functions, Equations, Parabolas & Optimization

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Mathematics 1 (Mathematics for Data Science I)  
> **Playlist Reference:** [Foundational Mathematics Week 3](https://www.youtube.com/playlist?list=PLZ2ps__7DhBZYDZo9A0pZ_i0xhstrk5cR)  
> **Related Notes:** [[Week 1 - Mathematics]], [[Week 2 - Mathematics]], [[Week 4 - Mathematics]]  
> **Target Audience:** Students & Data Science Learners (Intuitive, easy-to-understand explanations with full mathematical rigor, step-by-step derivations, and complete lecture & tutorial coverage)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#Linear Systems, Intersections & Cost Modeling Tutorials (W3_T1 – W3_T9)|Linear Systems, Intersections & Cost Modeling Tutorials (W3_T1 – W3_T9)]]
> 2. [[#W3_L1A Introduction to Quadratic Functions, Parabolas & The Vertex|W3_L1A: Introduction to Quadratic Functions, Parabolas & The Vertex]]
> 3. [[#W3_L1B Domain, Range & Business Optimization Applications|W3_L1B: Domain, Range & Business Optimization Applications]]
> 4. [[#W3_L1C & W3_L2A Slope of a Quadratic Function & The Derivative Intuition|W3_L1C & W3_L2A: Slope of a Quadratic Function & The Derivative Intuition]]
> 5. [[#W3_L2 Solving Quadratic Equations Graphically & Concept of Roots|W3_L2: Solving Quadratic Equations Graphically & Concept of Roots]]
> 6. [[#W3_Part B Surface of Revolution Cone Formation by Rotating a Line|W3_Part B: Surface of Revolution: Cone Formation by Rotating a Line]]
> 7. [[#W3_L2B Three-Point Graphing Technique & Mid-Week Summary|W3_L2B: Three-Point Graphing Technique & Mid-Week Summary]]
> 8. [[#W3_L3A Solving Quadratic Equations by Factorization & Intercept Form|W3_L3A: Solving Quadratic Equations by Factorization & Intercept Form]]
> 9. [[#W3_L3B Solving Quadratic Equations by Completing the Square|W3_L3B: Solving Quadratic Equations by Completing the Square]]
> 10. [[#W3_L4 The Quadratic Formula, The Discriminant & Nature of Roots|W3_L4: The Quadratic Formula, The Discriminant & Nature of Roots]]
> 11. [[#W3_Part A Standard Form vs Vertex Form of a Parabola|W3_Part A: Standard Form vs Vertex Form of a Parabola]]
> 12. [[#W3_L4A Master Review & Synthesis of Week 3 Theory|W3_L4A: Master Review & Synthesis of Week 3 Theory]]
> 13. [[#Applied Problem Tutorials Science, Engineering & Transformations|Applied Problem Tutorials: Science, Engineering & Transformations]]
> 14. [[#Week 3 Master Summary & Exam Revision Quick Sheet|Week 3 Master Summary & Exam Revision Quick Sheet]]

---

## Linear Systems, Intersections & Cost Modeling Tutorials (W3_T1 – W3_T9)

Week 3 begins by bridging the straight-line coordinate geometry developed in Week 2 with systems of linear equations and data-driven economic models.

### 1.1 W3_T9: Point of Intersection of Two Lines & System Classifications
Given two non-vertical lines in general linear form:
$$L_1: A_1 x + B_1 y + C_1 = 0$$
$$L_2: A_2 x + B_2 y + C_2 = 0$$

Finding their point of intersection is algebraically equivalent to solving a system of two simultaneous linear equations with two unknowns.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 250" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-ax-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <!-- Panel 1: Intersecting -->
  <rect x="10" y="10" width="230" height="230" rx="8" fill="#38bdf8" fill-opacity="0.05" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="125" y="30" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">Intersecting Lines</text>
  <text x="125" y="46" fill="#94a3b8" font-size="11" text-anchor="middle">Unique Solution (x*, y*)</text>
  <line x1="25" y1="130" x2="225" y2="130" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-ax-arr)"/>
  <line x1="50" y1="200" x2="50" y2="60" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-ax-arr)"/>
  <line x1="45" y1="175" x2="195" y2="85" stroke="#38bdf8" stroke-width="2.2"/>
  <line x1="55" y1="75" x2="185" y2="185" stroke="#f43f5e" stroke-width="2.2"/>
  <circle cx="120" cy="130" r="4.5" fill="#34d399"/>
  <text x="125" y="215" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="middle">Slopes Differ: m₁ ≠ m₂</text>
  <text x="125" y="230" fill="#94a3b8" font-size="10" text-anchor="middle">Consistent &amp; Independent</text>

  <!-- Panel 2: Parallel -->
  <rect x="265" y="10" width="230" height="230" rx="8" fill="#fbbf24" fill-opacity="0.05" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="380" y="30" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">Parallel Lines</text>
  <text x="380" y="46" fill="#94a3b8" font-size="11" text-anchor="middle">No Solution (0 Solutions)</text>
  <line x1="280" y1="130" x2="480" y2="130" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-ax-arr)"/>
  <line x1="305" y1="200" x2="305" y2="60" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-ax-arr)"/>
  <line x1="310" y1="180" x2="440" y2="80" stroke="#fbbf24" stroke-width="2.2"/>
  <line x1="340" y1="195" x2="470" y2="95" stroke="#fbbf24" stroke-width="2.2"/>
  <text x="380" y="215" fill="#fbbf24" font-size="11" font-weight="600" text-anchor="middle">Same Slope: m₁ = m₂</text>
  <text x="380" y="230" fill="#94a3b8" font-size="10" text-anchor="middle">c₁ ≠ c₂ • Inconsistent</text>

  <!-- Panel 3: Coincident -->
  <rect x="520" y="10" width="230" height="230" rx="8" fill="#34d399" fill-opacity="0.05" stroke="#34d399" stroke-width="1.5"/>
  <text x="635" y="30" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">Coincident Lines</text>
  <text x="635" y="46" fill="#94a3b8" font-size="11" text-anchor="middle">Infinite Solutions</text>
  <line x1="535" y1="130" x2="735" y2="130" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-ax-arr)"/>
  <line x1="560" y1="200" x2="560" y2="60" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-ax-arr)"/>
  <line x1="565" y1="180" x2="705" y2="80" stroke="#34d399" stroke-width="4" stroke-opacity="0.4"/>
  <line x1="565" y1="180" x2="705" y2="80" stroke="#34d399" stroke-width="1.8"/>
  <text x="635" y="215" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Identical: m₁ = m₂, c₁ = c₂</text>
  <text x="635" y="230" fill="#94a3b8" font-size="10" text-anchor="middle">Consistent &amp; Dependent</text>
</svg>
</div>

#### Analytical Methods:
1. **Substitution Method:** Solve for one variable in terms of the other from $L_1$ (e.g., $y = -\frac{A_1 x + C_1}{B_1}$), and substitute into $L_2$.
2. **Elimination Method:** Multiply $L_1$ and $L_2$ by suitable constants to make the coefficients of one variable identical, then subtract the equations.
3. **Determinant / Cross-Multiplication Formula (Cramer's Rule for $2 \times 2$):**
   $$\frac{x}{B_1 C_2 - B_2 C_1} = \frac{-y}{A_1 C_2 - A_2 C_1} = \frac{1}{A_1 B_2 - A_2 B_1}$$
   $$x^* = \frac{B_1 C_2 - B_2 C_1}{A_1 B_2 - A_2 B_1}, \quad y^* = \frac{C_1 A_2 - C_2 A_1}{A_1 B_2 - A_2 B_1}$$

#### Geometric Trichotomy Table:

| Relationship | Ratio Condition | Slope Condition | Number of Common Points | System Classification |
| :--- | :---: | :---: | :---: | :---: |
| **Intersecting** | $\frac{A_1}{A_2} \ne \frac{B_1}{B_2}$ | $m_1 \ne m_2$ | Exactly $1$ unique point | Consistent & Independent |
| **Parallel** | $\frac{A_1}{A_2} = \frac{B_1}{B_2} \ne \frac{C_1}{C_2}$ | $m_1 = m_2, c_1 \ne c_2$ | $0$ (Never intersect) | Inconsistent |
| **Coincident** | $\frac{A_1}{A_2} = \frac{B_1}{B_2} = \frac{C_1}{C_2}$ | $m_1 = m_2, c_1 = c_2$ | $\infty$ (Infinite common points) | Consistent & Dependent |

---

### 1.2 W3_T1: Equipment Cost Analysis & Depreciation Model
In corporate economics and data science, machinery values depreciate linearly over time.
* **Initial Capital Expenditure (CapEx):** $C_0$
* **Annual Depreciation Rate:** $d$ (₹/year)
* **Useful Lifetime:** $T$ years
* **Salvage / Buyback Value at year $t$:**
  $$V(t) = C_0 - d \cdot t$$
* **Net Cost to Company over $t$ years:**
  $$\text{Net Cost}(t) = C_0 - V(t) + \text{Operating Costs}(t)$$

**Benchmark Problem (Equipment A vs Equipment B for Vijay over $T = 12$ years):**
* Machine A has lower initial cost but steep annual depreciation.
* Machine B has higher initial cost but strong salvage retention (flat depreciation line).
* By modeling both as linear cost functions $C_A(t) = m_A t + c_A$ and $C_B(t) = m_B t + c_B$, the intersection point $t^*$ represents the **breakeven horizon**:
  * For $t < t^*$, Equipment A is more cost-effective.
  * For $t > t^*$ (such as Vijay's 12-year window), Equipment B yields a lower total annualized cost.

---

### 1.3 W3_T2: Geometry of Multiple Lines, Intersection Sets & Bounded Regions
Given a system of multiple linear inequalities and lines:
1. **Parallelism & Perpendicularity Construction:** Use point-slope form $y - y_0 = m(x - x_0)$ to generate orthogonal grids.
2. **Cardinality of Intersection Sets:** For $k$ lines in general position (no three lines concurrent, no two parallel), the total number of intersection points is given by combinations:
   $$|S_{\text{intersections}}| = \binom{k}{2} = \frac{k(k - 1)}{2}$$
3. **Domain & Range of Bounded Regions:** When lines enclose a polygonal region (e.g., triangle or quadrilateral), the **Domain** is the horizontal projection $[x_{\min}, x_{\max}]$ and the **Range** is the vertical projection $[y_{\min}, y_{\max}]$ of the vertices.

---

### 1.4 W3_T3: Financial Portfolio & Stock Market Linear Systems
Suppose two investors buy shares of two companies, Company M (price $p_M$) and Company N (price $p_N$):
* Lincoln buys $q_{L, M}$ of M and $q_{L, N}$ of N for total outlay $E_L$:
  $$q_{L, M} p_M + q_{L, N} p_N = E_L$$
* Lila buys $q_{l, M}$ of M and $q_{l, N}$ of N for total outlay $E_l$:
  $$q_{l, M} p_M + q_{l, N} p_N = E_l$$

Solving by elimination:
$$p_N = \frac{q_{L, M} E_l - q_{l, M} E_L}{q_{L, M} q_{l, N} - q_{l, M} q_{L, N}}$$
This demonstrates how basic linear algebra uncovers unobserved market asset prices from aggregate portfolio transactions.

---

### 1.5 W3_T4: Perpendicular Line with Fixed Distance from Origin
Find the equation of lines perpendicular to $y = 5x$ that lie at a perpendicular distance $d = \sqrt{26}$ from the origin $(0, 0)$.

**Step-by-Step Derivation:**
1. Slope of original line: $m_1 = 5$.
2. Slope of perpendicular line: $m_2 = -\frac{1}{m_1} = -\frac{1}{5}$.
3. Slope-intercept form of perpendicular line:
   $$y = -\frac{1}{5}x + c \iff x + 5y - 5c = 0$$
   Here, $A = 1, B = 5, C = -5c$.
4. Apply Perpendicular Distance Formula from $(0, 0)$:
   $$d = \frac{|A(0) + B(0) + C|}{\sqrt{A^2 + B^2}} = \frac{|-5c|}{\sqrt{1^2 + 5^2}} = \frac{5|c|}{\sqrt{26}}$$
5. Equate to target distance $\sqrt{26}$:
   $$\frac{5|c|}{\sqrt{26}} = \sqrt{26} \implies 5|c| = 26 \implies |c| = \frac{26}{5} \implies c = \pm \frac{26}{5}$$
6. **Result:** There are exactly **two symmetric lines**:
   $$x + 5y - 26 = 0 \quad \text{and} \quad x + 5y + 26 = 0$$
> [!NOTE]
> The $\pm$ sign arises naturally from the absolute value: one line passes above the origin, and the other passes symmetrically below the origin.

---

### 1.6 W3_T5: Triangle Area via Euclidean Distance & Perpendicular Height
Rather than using the coordinate shoelace determinant, we can verify triangle area via synthetic-analytic mechanics:
1. **Choose Base Line:** Pick two vertices $A(x_1, y_1)$ and $B(x_2, y_2)$.
   * Compute base length: $b = d(A, B) = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$.
   * Form the linear equation of the line $AB$: $A x + B y + C = 0$.
2. **Compute Altitude (Height):** Use the perpendicular distance from the third vertex $C(x_3, y_3)$ to line $AB$:
   $$h = d(C, \text{Line } AB) = \frac{|A x_3 + B y_3 + C|}{\sqrt{A^2 + B^2}}$$
3. **Compute Area:**
   $$\text{Area} = \frac{1}{2} \cdot b \cdot h$$
Both formulas yield identically equal results, reinforcing mathematical consistency.

---

### 1.7 W3_T6: Shortest Distance & Kinematics Problem
* Road equation: $x + y - 10 = 0$ ($A = 1, B = 1, C = -10$).
* Ravi is at $P(5, 1)$ and needs to intercept the road in minimum time.
* The shortest path between a point and a straight line is always the **perpendicular line segment**.

**Calculation:**
$$d_{\min} = \frac{|1(5) + 1(1) - 10|}{\sqrt{1^2 + 1^2}} = \frac{|6 - 10|}{\sqrt{2}} = \frac{4}{\sqrt{2}} = 2\sqrt{2} \text{ units}$$
* If 1 unit represents 1 kilometer, $d_{\min} = 2\sqrt{2} \approx 2.828\text{ km}$.
* Given time taken $t = 2\text{ minutes} = \frac{2}{60}\text{ hr} = \frac{1}{30}\text{ hr}$:
  $$\text{Speed } v = \frac{d}{t} = \frac{2\sqrt{2}}{\frac{1}{30}} = 60\sqrt{2} \approx 84.85\text{ km/h}$$

---

### 1.8 W3_T7: Anthropological Femur-to-Height Modeling & SSE Comparison
Anthropologists estimate adult human height ($H$) from fossilized femur length ($f$). Suppose two competing models are proposed:
* Model 1: $\hat{H}_1(f) = 2.4 f + 60$
* Model 2: $\hat{H}_2(f) = 2.1 f + 72$

Given a benchmark data table of observed pairs $(f_i, H_i)_{i=1}^n$:
$$\text{SSE} = \sum_{i=1}^n (H_i - \hat{H}(f_i))^2$$
The model with the **strictly lower SSE (Sum of Squared Errors)** is chosen as the superior empirical fit. This is the cornerstone of model selection in Machine Learning.

---

### 1.9 W3_T8: Parallel Lines at a Fixed Euclidean Separation
To find lines parallel to $3x - 4y + 7 = 0$ at a distance $d = 3$ units:
1. Any parallel line has the form $3x - 4y + k = 0$.
2. Distance between parallel lines formula:
   $$d = \frac{|k - 7|}{\sqrt{3^2 + (-4)^2}} = \frac{|k - 7|}{5}$$
3. Set equal to 3:
   $$\frac{|k - 7|}{5} = 3 \implies |k - 7| = 15$$
   $$k - 7 = 15 \implies k = 22 \quad \text{or} \quad k - 7 = -15 \implies k = -8$$
4. Two parallel lines: $3x - 4y + 22 = 0$ and $3x - 4y - 8 = 0$.

---

## W3_L1A: Introduction to Quadratic Functions, Parabolas & The Vertex

### 2.1 Transition from Linear to Non-Linear Functions
In Week 2, we studied linear functions $f(x) = mx + c$. A linear model assumes that the rate of change is strictly constant. However, in nature, economics, and physics:
* Profits rise, reach a maximum, and then decline as markets saturate.
* Projectiles fired into the air ascend, decelerate under gravity, peak, and descend.
* Stopping distances of cars grow with the square of speed.
These phenomena require a **degree 2 polynomial function** — the **Quadratic Function**.

---

### 2.2 Algebraic Definition of a Quadratic Function ($a \ne 0$)
A real-valued function $f: \mathbb{R} \to \mathbb{R}$ is called a **Quadratic Function** if it can be written in the form:

$$\boxed{f(x) = ax^2 + bx + c}$$

where $a, b, c \in \mathbb{R}$ are constant real coefficients, and **$a \ne 0$**.

> [!IMPORTANT]
> **Why MUST $a \ne 0$?**
> If $a = 0$, the quadratic term $ax^2$ disappears:
> $$f(x) = 0 \cdot x^2 + bx + c = bx + c$$
> The function degenerates into a simple **linear function** (or a constant function if $b = 0$). The term $ax^2$ gives the curve its characteristic curvature!

---

### 2.3 Geometry of the Parabola: Concavity & The $y$-Intercept
The graph of every quadratic function $y = ax^2 + bx + c$ is a smooth, continuous, U-shaped curve known as a **Parabola**.

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 720 250" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-cv-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <!-- Left: a > 0 Convex -->
  <rect x="15" y="10" width="330" height="230" rx="8" fill="#34d399" fill-opacity="0.05" stroke="#34d399" stroke-width="1.5"/>
  <text x="180" y="32" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">Case 1: a &gt; 0 (Convex)</text>
  <text x="180" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">Opens Upwards • Vertex is MINIMUM</text>
  <line x1="35" y1="160" x2="325" y2="160" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-cv-arr)"/>
  <line x1="180" y1="210" x2="180" y2="60" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-cv-arr)"/>
  <!-- Axis of symmetry dashed -->
  <line x1="180" y1="65" x2="180" y2="200" stroke="#34d399" stroke-width="1" stroke-dasharray="4,3" opacity="0.7"/>
  <!-- Parabola -->
  <path d="M 90 85 Q 180 200, 270 85" fill="none" stroke="#34d399" stroke-width="2.5"/>
  <circle cx="180" cy="142" r="4.5" fill="#34d399"/>
  <text x="180" y="130" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Vertex V(h, k) [MIN]</text>
  <text x="180" y="228" fill="#94a3b8" font-size="10" text-anchor="middle">Axis of Symmetry: x = h = −b/(2a)</text>

  <!-- Right: a < 0 Concave -->
  <rect x="375" y="10" width="330" height="230" rx="8" fill="#f43f5e" fill-opacity="0.05" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="540" y="32" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">Case 2: a &lt; 0 (Concave)</text>
  <text x="540" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">Opens Downwards • Vertex is MAXIMUM</text>
  <line x1="395" y1="120" x2="685" y2="120" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-cv-arr)"/>
  <line x1="540" y1="210" x2="540" y2="60" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-cv-arr)"/>
  <!-- Axis of symmetry dashed -->
  <line x1="540" y1="65" x2="540" y2="200" stroke="#f43f5e" stroke-width="1" stroke-dasharray="4,3" opacity="0.7"/>
  <!-- Parabola -->
  <path d="M 450 195 Q 540 80, 630 195" fill="none" stroke="#f43f5e" stroke-width="2.5"/>
  <circle cx="540" cy="138" r="4.5" fill="#f43f5e"/>
  <text x="540" y="156" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Vertex V(h, k) [MAX]</text>
  <text x="540" y="228" fill="#94a3b8" font-size="10" text-anchor="middle">Axis of Symmetry: x = h = −b/(2a)</text>
</svg>
</div>

1. **Concavity (Direction of Opening):**
   * **If $a > 0$:** The parabola **opens upwards** ($\cup$). As $x \to \pm\infty$, $ax^2 \to +\infty$.
   * **If $a < 0$:** The parabola **opens downwards** ($\cap$). As $x \to \pm\infty$, $ax^2 \to -\infty$.
2. **The $y$-Intercept:**
   Set $x = 0$:
   $$f(0) = a(0)^2 + b(0) + c = c$$
   The parabola always crosses the vertical $Y$-axis at the single point:
   $$\boxed{(0, c)}$$

---

### 2.4 Derivation of the Axis of Symmetry: $x = -\frac{b}{2a}$
Every parabola is bilaterally symmetric about a vertical line called the **Axis of Symmetry**. If you fold the graph along this line, the left and right halves match identically.

**Algebraic Derivation via Completing the Square:**
Start with $y = ax^2 + bx + c$. Factor out $a$ from the first two terms:
$$y = a\left[x^2 + \frac{b}{a}x\right] + c$$
Complete the square inside the bracket by adding and subtracting $\left(\frac{b}{2a}\right)^2 = \frac{b^2}{4a^2}$:
$$y = a\left[x^2 + 2\cdot \frac{b}{2a}x + \left(\frac{b}{2a}\right)^2 - \frac{b^2}{4a^2}\right] + c$$
$$y = a\left[\left(x + \frac{b}{2a}\right)^2 - \frac{b^2}{4a^2}\right] + c$$
Distribute $a$:
$$y = a\left(x + \frac{b}{2a}\right)^2 - \frac{b^2}{4a} + c$$
$$y = a\left(x + \frac{b}{2a}\right)^2 + \left(c - \frac{b^2}{4a}\right)$$
Using a common denominator $\frac{4ac - b^2}{4a} = -\frac{b^2 - 4ac}{4a}$:

$$\boxed{y = a\left(x + \frac{b}{2a}\right)^2 - \frac{b^2 - 4ac}{4a}}$$

**Symmetry Argument:**
Notice that the variable $x$ appears **only** inside the squared term $\left(x + \frac{b}{2a}\right)^2$.
* Because $(+\delta)^2 = (-\delta)^2$, the function evaluates to the exact same $y$-value whether $x$ is $\delta$ units to the right of $-\frac{b}{2a}$ or $\delta$ units to the left!
* Therefore, the vertical line dividing the parabola symmetrically is:

$$\boxed{x = -\frac{b}{2a}}$$

---

### 2.5 Vertex Coordinates & Global Extrema (Minima vs Maxima)
The **Vertex** is the sharpest turning point of the parabola where it crosses its axis of symmetry.
Since the squared term $\left(x + \frac{b}{2a}\right)^2 \ge 0$ for all real numbers $x$, its minimum possible value is $0$, which occurs when:
$$x + \frac{b}{2a} = 0 \iff x = -\frac{b}{2a}$$

Substituting $x = -\frac{b}{2a}$ into the function:
$$k = f\left(-\frac{b}{2a}\right) = a\left(-\frac{b}{2a}\right)^2 + b\left(-\frac{b}{2a}\right) + c = \frac{ab^2}{4a^2} - \frac{b^2}{2a} + c = \frac{b^2 - 2b^2 + 4ac}{4a} = \frac{4ac - b^2}{4a} = -\frac{D}{4a}$$
where $D = b^2 - 4ac$ is the discriminant.

$$\boxed{\text{Vertex } V(h, k) = \left(-\frac{b}{2a}, c - \frac{b^2}{4a}\right) = \left(-\frac{b}{2a}, -\frac{D}{4a}\right)}$$

#### Extrema Characterization:
* **When $a > 0$:** $a\left(x + \frac{b}{2a}\right)^2 \ge 0$. The vertex represents the **Global Minimum**:
  $$f_{\min} = c - \frac{b^2}{4a} = -\frac{D}{4a} \quad \text{at } x = -\frac{b}{2a}$$
  There is NO maximum value ($f(x) \to +\infty$).
* **When $a < 0$:** $a\left(x + \frac{b}{2a}\right)^2 \le 0$. The vertex represents the **Global Maximum**:
  $$f_{\max} = c - \frac{b^2}{4a} = -\frac{D}{4a} \quad \text{at } x = -\frac{b}{2a}$$
  There is NO minimum value ($f(x) \to -\infty$).

---

## W3_L1B: Domain, Range & Business Optimization Applications

### 3.1 Domain and Range of Quadratic Functions
1. **Domain:** Quadratic functions are polynomials defined for every real number without division by zero or square roots of negative numbers:
   $$\boxed{\text{Domain}(f) = \mathbb{R} = (-\infty, \infty)}$$
2. **Range:** The set of all possible output values $y = f(x)$ generated as $x$ varies over $\mathbb{R}$:
   * **If $a > 0$ (Minimum at $k$):**
     $$\boxed{\text{Range}(f) = [k, \infty) = \left[c - \frac{b^2}{4a}, \infty\right) = \left[-\frac{D}{4a}, \infty\right)}$$
   * **If $a < 0$ (Maximum at $k$):**
     $$\boxed{\text{Range}(f) = (-\infty, k] = \left(-\infty, c - \frac{b^2}{4a}\right] = \left(-\infty, -\frac{D}{4a}\right]}$$

#### Fully Worked Example:
Find the domain, range, vertex, and axis of symmetry of $f(x) = 2x^2 - 8x + 3$.
* Identify coefficients: $a = 2, b = -8, c = 3$.
* Since $a = 2 > 0$, the parabola opens upwards (has a global minimum).
* Axis of symmetry:
  $$x = -\frac{b}{2a} = -\frac{-8}{2(2)} = \frac{8}{4} = 2$$
* Vertex $y$-coordinate $k$:
  $$k = f(2) = 2(2)^2 - 8(2) + 3 = 2(4) - 16 + 3 = 8 - 16 + 3 = -5$$
* Vertex: $(2, -5)$.
* Domain: $(-\infty, \infty)$.
* Range: $[-5, \infty)$.

---

### 3.2 Real-World Application: Profit Maximization via Optimal Pricing
A classic data science and economics problem is setting the selling price of a product to maximize total profit.

**The Economic Setup:**
* Let $p$ be the unit price of a product.
* Market research shows that demand (quantity sold, $q$) is a linear decreasing function of price:
  $$q(p) = 1000 - 10p \quad (\text{Demand Function})$$
* Production cost per unit is constant: $C_{\text{unit}} = 20$ ₹/unit.
* Total Cost: $C_{\text{total}}(p) = 20 \cdot q(p) = 20(1000 - 10p) = 20000 - 200p$.
* Total Revenue: $\text{Revenue}(p) = p \cdot q(p) = p(1000 - 10p) = 1000p - 10p^2$.
* Total Profit Function:
  $$P(p) = \text{Revenue} - \text{Cost} = (1000p - 10p^2) - (20000 - 200p)$$
  $$P(p) = -10p^2 + 1200p - 20000$$

**Mathematical Analysis:**
* This is a quadratic function of price $p$ with coefficients:
  $$a = -10, \quad b = 1200, \quad c = -20000$$
* Since $a = -10 < 0$, the parabola opens **downwards**, ensuring a unique **maximum profit** at the vertex!
* Optimal Price $p^*$:
  $$p^* = -\frac{b}{2a} = -\frac{1200}{2(-10)} = \frac{1200}{20} = 60\text{ ₹}$$
* Maximum Profit:
  $$P(60) = -10(60)^2 + 1200(60) - 20000 = -10(3600) + 72000 - 20000 = -36000 + 72000 - 20000 = 16000\text{ ₹}$$
* Units sold at optimal price: $q(60) = 1000 - 10(60) = 400$ units.

---

## W3_L1C & W3_L2A: Slope of a Quadratic Function & The Derivative Intuition

### 4.1 Constant vs Changing Slope: The Secant Line
In a linear function $y = mx + c$, the slope is uniform everywhere: between any two points, the ratio $\frac{\Delta y}{\Delta x} = m$ is identical.
For a non-linear curve like a parabola, the steepness changes from point to point!

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 620 270" width="620" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-sec-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="600" height="250" rx="8" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="310" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Secant Line vs. Tangent Line</text>

  <!-- Axes -->
  <line x1="45" y1="210" x2="575" y2="210" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w3-sec-arr)"/>
  <line x1="75" y1="230" x2="75" y2="55" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w3-sec-arr)"/>
  <text x="580" y="214" fill="currentColor" opacity="0.6" font-size="11">X</text>
  <text x="75" y="48" fill="currentColor" opacity="0.6" font-size="11" text-anchor="middle">Y</text>

  <!-- Curve y = f(x) -->
  <path d="M 90 200 Q 230 185, 480 75" fill="none" stroke="#a78bfa" stroke-width="2.5"/>
  <text x="495" y="80" fill="#a78bfa" font-size="11" font-weight="600">y = f(x)</text>

  <!-- Points P and Q -->
  <circle cx="210" cy="175" r="4.5" fill="#34d399"/>
  <text x="195" y="165" fill="#34d399" font-size="11" font-weight="700">P(x, f(x))</text>

  <circle cx="380" cy="120" r="4.5" fill="#38bdf8"/>
  <text x="395" y="115" fill="#38bdf8" font-size="11" font-weight="700">Q(x+Δx, f(x+Δx))</text>

  <!-- Secant Line through P & Q -->
  <line x1="125" y1="202" x2="475" y2="89" stroke="#38bdf8" stroke-width="1.8" stroke-dasharray="5,3"/>
  <text x="485" y="102" fill="#38bdf8" font-size="11">Secant Line (Average Rate = Δy/Δx)</text>

  <!-- Tangent Line at P -->
  <line x1="100" y1="205" x2="350" y2="135" stroke="#34d399" stroke-width="2"/>
  <text x="360" y="145" fill="#34d399" font-size="11">Tangent Line (Instantaneous Rate = f'(x))</text>

  <!-- Coordinate projections -->
  <line x1="210" y1="175" x2="210" y2="210" stroke="currentColor" opacity="0.3" stroke-dasharray="2,2"/>
  <line x1="380" y1="120" x2="380" y2="210" stroke="currentColor" opacity="0.3" stroke-dasharray="2,2"/>
  <text x="210" y="225" fill="currentColor" opacity="0.7" font-size="10" text-anchor="middle">x</text>
  <text x="380" y="225" fill="currentColor" opacity="0.7" font-size="10" text-anchor="middle">x + Δx</text>
</svg>
</div>

* **Secant Line:** A straight line connecting two distinct points on the parabola: $P(x, f(x))$ and $Q(x + \Delta x, f(x + \Delta x))$.
* **Average Slope:**
  $$m_{\text{secant}} = \frac{f(x + \Delta x) - f(x)}{\Delta x}$$

---

### 4.2 Derivation of Instantaneous Slope: $m(x) = 2ax + b$
To find the exact slope of the curve at a single point $P(x, y)$, we let the second point $Q$ slide closer and closer to $P$ by making $\Delta x \to 0$.

**Step-by-Step Derivation:**
1. Let $f(x) = ax^2 + bx + c$.
2. Compute $f(x + \Delta x)$:
   $$f(x + \Delta x) = a(x + \Delta x)^2 + b(x + \Delta x) + c = a(x^2 + 2x\Delta x + (\Delta x)^2) + bx + b\Delta x + c$$
   $$f(x + \Delta x) = ax^2 + 2ax\Delta x + a(\Delta x)^2 + bx + b\Delta x + c$$
3. Calculate the difference $f(x + \Delta x) - f(x)$:
   $$f(x + \Delta x) - f(x) = [ax^2 + 2ax\Delta x + a(\Delta x)^2 + bx + b\Delta x + c] - [ax^2 + bx + c]$$
   Notice that the original terms $ax^2, bx, c$ cancel out completely:
   $$f(x + \Delta x) - f(x) = 2ax\Delta x + a(\Delta x)^2 + b\Delta x = \Delta x \cdot (2ax + b + a\Delta x)$$
4. Divide by $\Delta x$:
   $$\frac{f(x + \Delta x) - f(x)}{\Delta x} = 2ax + b + a\Delta x$$
5. Take the limit as $\Delta x \to 0$:

$$\boxed{m(x) = \lim_{\Delta x \to 0} \frac{f(x + \Delta x) - f(x)}{\Delta x} = 2ax + b}$$

> [!TIP]
> This linear expression $2ax + b$ is the **derivative** $f'(x)$ or the **Instantaneous Slope Function** of the quadratic curve!

---

### 4.3 Tangent Lines & The Critical Turning Point (Slope $= 0$)
* The line that grazes the parabola at point $(x_0, y_0)$ with slope $m = 2ax_0 + b$ is the **Tangent Line**.
* **Equation of Tangent Line at $(x_0, y_0)$:**
  $$y - y_0 = (2ax_0 + b)(x - x_0)$$

#### What happens when the slope is ZERO ($m = 0$)?
Set the slope expression to zero:
$$2ax + b = 0 \iff 2ax = -b \iff \boxed{x = -\frac{b}{2a}}$$
This is **precisely the Axis of Symmetry and the Vertex** of the parabola!
* At the vertex, the tangent line is **completely horizontal** ($m = 0$).
* This confirms geometrically that the turning point of a smooth curve occurs where the rate of change momentarily pauses.

---

### 4.4 Monotonicity Intervals & Bridge to Machine Learning (Gradient Descent)

For an upward parabola ($a > 0$):
* When $x < -\frac{b}{2a} \implies 2ax + b < 0 \implies$ **Slope is negative** (Function is **strictly decreasing**).
* When $x = -\frac{b}{2a} \implies 2ax + b = 0 \implies$ **Slope is zero** (Global minimum).
* When $x > -\frac{b}{2a} \implies 2ax + b > 0 \implies$ **Slope is positive** (Function is **strictly increasing**).

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 660 210" width="660" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-slp-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="640" height="190" rx="8" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="330" y="30" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Slope Behavior Across a Convex Parabola (a &gt; 0)</text>

  <!-- Left Region: Slope < 0 -->
  <rect x="30" y="45" width="175" height="50" rx="6" fill="#f43f5e" fill-opacity="0.07" stroke="#f43f5e" stroke-width="1"/>
  <text x="117" y="66" fill="#f43f5e" font-size="11" font-weight="700" text-anchor="middle">Slope &lt; 0 (Decreasing)</text>
  <text x="117" y="82" fill="#94a3b8" font-size="10" text-anchor="middle">x &lt; −b/(2a)</text>

  <!-- Center Region: Slope = 0 -->
  <rect x="242" y="45" width="175" height="50" rx="6" fill="#fbbf24" fill-opacity="0.07" stroke="#fbbf24" stroke-width="1"/>
  <text x="330" y="66" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">Slope = 0 (Vertex)</text>
  <text x="330" y="82" fill="#94a3b8" font-size="10" text-anchor="middle">x = −b/(2a) • Extrema</text>

  <!-- Right Region: Slope > 0 -->
  <rect x="455" y="45" width="175" height="50" rx="6" fill="#34d399" fill-opacity="0.07" stroke="#34d399" stroke-width="1"/>
  <text x="542" y="66" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Slope &gt; 0 (Increasing)</text>
  <text x="542" y="82" fill="#94a3b8" font-size="10" text-anchor="middle">x &gt; −b/(2a)</text>

  <!-- U-shape Parabola Arc -->
  <path d="M 90 120 Q 330 185, 570 120" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <!-- Tangent arrows -->
  <line x1="90" y1="120" x2="160" y2="155" stroke="#f43f5e" stroke-width="2"/>
  <circle cx="330" cy="152" r="5" fill="#fbbf24"/>
  <line x1="300" y1="152" x2="360" y2="152" stroke="#fbbf24" stroke-width="2"/>
  <line x1="500" y1="155" x2="570" y2="120" stroke="#34d399" stroke-width="2"/>
  <text x="330" y="178" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">Vertex V(h, k)</text>
</svg>
</div>

> **Why this matters for Data Science:**
> In Machine Learning, the Loss Function (such as Mean Squared Error) is typically quadratic in its parameters ($L(w) = aw^2 + bw + c$). 
> The celebrated **Gradient Descent** algorithm iteratively updates weights in the opposite direction of the slope:
> $$w_{\text{new}} = w_{\text{old}} - \eta \cdot \text{Slope}(w_{\text{old}})$$
> Because the slope pushes you towards the point where slope $= 0$, the algorithm converges directly to the vertex — finding the optimal model parameters!

---

## W3_L2: Solving Quadratic Equations Graphically & Concept of Roots

### 5.1 Function vs Equation: The Geometric Meaning of Roots
It is vital to distinguish between two related concepts:
* **Quadratic Function:** $y = ax^2 + bx + c$. This represents an entire infinite set of ordered pairs $(x, y)$ that plot as a 2D curve.
* **Quadratic Equation:** $ax^2 + bx + c = 0$. This represents a specific constraint: we are asking for which values of $x$ is the output $y = 0$?

Geometrically, the line $y = 0$ is the **$X$-axis**. Therefore:
$$\boxed{\text{Roots of } ax^2 + bx + c = 0 \iff X\text{-intercepts of the parabola } y = ax^2 + bx + c}$$

---

### 5.2 The Three Graphical Cases (Two Roots, One Root, No Real Roots)

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 760 250" width="760" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-rt-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <!-- Case 1: D > 0 -->
  <rect x="10" y="10" width="230" height="230" rx="8" fill="#38bdf8" fill-opacity="0.05" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="125" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Case 1: D &gt; 0</text>
  <text x="125" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">2 Distinct Real Roots</text>
  <line x1="25" y1="140" x2="225" y2="140" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-rt-arr)"/>
  <line x1="50" y1="200" x2="50" y2="60" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-rt-arr)"/>
  <path d="M 60 80 Q 125 195, 190 80" fill="none" stroke="#38bdf8" stroke-width="2.5"/>
  <circle cx="85" cy="140" r="4.5" fill="#38bdf8"/>
  <circle cx="165" cy="140" r="4.5" fill="#38bdf8"/>
  <text x="85" y="160" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">x₁</text>
  <text x="165" y="160" fill="#38bdf8" font-size="11" font-weight="700" text-anchor="middle">x₂</text>
  <text x="125" y="218" fill="#38bdf8" font-size="11" text-anchor="middle">Crosses X-axis Twice</text>

  <!-- Case 2: D = 0 -->
  <rect x="265" y="10" width="230" height="230" rx="8" fill="#fbbf24" fill-opacity="0.05" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="380" y="32" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">Case 2: D = 0</text>
  <text x="380" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">1 Repeated Real Root</text>
  <line x1="280" y1="140" x2="480" y2="140" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-rt-arr)"/>
  <line x1="305" y1="200" x2="305" y2="60" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-rt-arr)"/>
  <path d="M 320 80 Q 380 140, 440 80" fill="none" stroke="#fbbf24" stroke-width="2.5"/>
  <circle cx="380" cy="140" r="4.5" fill="#fbbf24"/>
  <text x="380" y="160" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">x₁ = x₂</text>
  <text x="380" y="218" fill="#fbbf24" font-size="11" text-anchor="middle">Touches X-axis at Vertex</text>

  <!-- Case 3: D < 0 -->
  <rect x="520" y="10" width="230" height="230" rx="8" fill="#f43f5e" fill-opacity="0.05" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="635" y="32" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">Case 3: D &lt; 0</text>
  <text x="635" y="48" fill="#94a3b8" font-size="11" text-anchor="middle">No Real Roots (2 Complex)</text>
  <line x1="535" y1="160" x2="735" y2="160" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-rt-arr)"/>
  <line x1="560" y1="200" x2="560" y2="60" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-rt-arr)"/>
  <path d="M 580 70 Q 635 125, 690 70" fill="none" stroke="#f43f5e" stroke-width="2.5"/>
  <text x="635" y="145" fill="#f43f5e" font-size="11" text-anchor="middle">Floats Entirely Above/Below</text>
  <text x="635" y="218" fill="#94a3b8" font-size="11" text-anchor="middle">Never Touches X-axis</text>
</svg>
</div>

1. **Two Distinct Real Intersections ($D > 0$):**
   * The parabola plunges through the $X$-axis at two distinct points $(x_1, 0)$ and $(x_2, 0)$.
   * The equation has **two distinct real roots**.
2. **One Tangent Point ($D = 0$):**
   * The parabola turns exactly on the $X$-axis; its vertex touches the axis: $(h, 0)$.
   * The equation has **one repeated real root** (also called a double root) $x_1 = x_2 = -\frac{b}{2a}$.
3. **No Intersection ($D < 0$):**
   * The parabola floats entirely above the $X$-axis (if $a > 0$) or sinks entirely below it (if $a < 0$).
   * The equation has **zero real roots** (its roots are complex conjugates in $\mathbb{C}$).

---

## W3_Part B: Surface of Revolution: Cone Formation by Rotating a Line

### 6.1 Generation of 3D Surfaces from 2D Lines
When a 2D curve or line segment in the coordinate plane is rotated $360^\circ$ around a fixed straight line (the **axis of revolution**), it sweeps out a three-dimensional surface called a **Surface of Revolution**.
* If you rotate a circle about its diameter $\to$ you generate a **Sphere**.
* If you rotate a horizontal line segment about the $X$-axis $\to$ you generate a **Cylinder**.
* If you rotate an inclined line segment passing through the origin $\to$ you generate a **Cone**!

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 540 250" width="540" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-cn-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="520" height="230" rx="8" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="270" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Formation of a Right Circular Cone (Revolution of y = mx)</text>

  <!-- Axes -->
  <line x1="40" y1="140" x2="490" y2="140" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w3-cn-arr)"/>
  <line x1="120" y1="210" x2="120" y2="55" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w3-cn-arr)"/>
  <text x="495" y="144" fill="currentColor" opacity="0.6" font-size="11">X</text>
  <text x="120" y="48" fill="currentColor" opacity="0.6" font-size="11" text-anchor="middle">Y</text>

  <!-- Generator Line y = mx -->
  <line x1="120" y1="140" x2="380" y2="60" stroke="#38bdf8" stroke-width="2.5"/>
  <text x="390" y="60" fill="#38bdf8" font-size="11" font-weight="600">Generator Line: y = mx</text>

  <!-- Lower Mirror Generator Line -->
  <line x1="120" y1="140" x2="380" y2="220" stroke="#38bdf8" stroke-width="2.5" stroke-opacity="0.7"/>

  <!-- Circular Base (Ellipse) -->
  <ellipse cx="380" cy="140" rx="28" ry="80" fill="#a78bfa" fill-opacity="0.12" stroke="#a78bfa" stroke-width="2"/>
  <line x1="380" y1="60" x2="380" y2="220" stroke="#a78bfa" stroke-width="1" stroke-dasharray="3,3"/>

  <!-- Origin / Apex Point -->
  <circle cx="120" cy="140" r="5" fill="#f43f5e"/>
  <text x="105" y="160" fill="#f43f5e" font-size="11" font-weight="700">Apex (Origin)</text>

  <text x="380" y="238" fill="#a78bfa" font-size="10" text-anchor="middle">Circular cross-section swept by 360° rotation</text>
</svg>
</div>

---

### 6.2 Right Circular Cone Anatomy, Surface Area & Volume
Consider a line segment $y = \frac{r}{h} x$ defined for $x \in [0, h]$:
* When $x = 0$, $y = 0$ (the **Apex** at the origin).
* When $x = h$, $y = r$ (the radius of the circular base).
* Revolving this line around the $X$-axis generates a right circular cone of height $h$ and base radius $r$.

#### Key Geometric Formulas:
1. **Slant Height ($l$):** By Pythagoras:
   $$l = \sqrt{r^2 + h^2}$$
2. **Curved Surface Area (CSA):**
   $$\text{CSA} = \pi r l = \pi r \sqrt{r^2 + h^2}$$
3. **Total Surface Area (TSA):**
   $$\text{TSA} = \text{CSA} + \text{Base Area} = \pi r l + \pi r^2 = \pi r (l + r)$$
4. **Volume ($V$):**
   $$V = \frac{1}{3} \pi r^2 h$$

---

## W3_L2B: Three-Point Graphing Technique & Mid-Week Summary

### 7.1 The Fast 3-Point Graphing Algorithm
Plotting a parabola by calculating 10 or 15 points in a table is tedious. In practice, any parabola can be sketched accurately using just **three strategic anchor points**:

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 600 270" width="600" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-anc-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <rect x="10" y="10" width="580" height="250" rx="8" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="300" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">The 3-Point Anchor Graphing Method</text>

  <!-- Axes -->
  <line x1="40" y1="180" x2="540" y2="180" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w3-anc-arr)"/>
  <line x1="80" y1="230" x2="80" y2="55" stroke="currentColor" stroke-width="1.2" opacity="0.4" marker-end="url(#w3-anc-arr)"/>
  <text x="545" y="184" fill="currentColor" opacity="0.6" font-size="11">X</text>
  <text x="80" y="48" fill="currentColor" opacity="0.6" font-size="11" text-anchor="middle">Y</text>

  <!-- Axis of Symmetry x = h -->
  <line x1="260" y1="55" x2="260" y2="230" stroke="#34d399" stroke-width="1.2" stroke-dasharray="4,3"/>
  <text x="260" y="242" fill="#34d399" font-size="10" font-weight="600" text-anchor="middle">Axis of Symmetry (x = h)</text>

  <!-- Parabola -->
  <path d="M 70 85 Q 260 215, 450 85" fill="none" stroke="#38bdf8" stroke-width="2.5"/>

  <!-- Point 1: Y-intercept (0, c) -->
  <circle cx="80" cy="90" r="5" fill="#f43f5e"/>
  <text x="95" y="85" fill="#f43f5e" font-size="11" font-weight="700">Anchor 1: (0, c)</text>

  <!-- Point 2: Vertex V(h, k) -->
  <circle cx="260" cy="155" r="5" fill="#fbbf24"/>
  <text x="260" y="142" fill="#fbbf24" font-size="11" font-weight="700" text-anchor="middle">Anchor 2: Vertex V(h, k)</text>

  <!-- Point 3: Symmetric point (2h, c) -->
  <circle cx="440" cy="90" r="5" fill="#34d399"/>
  <text x="440" y="78" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Anchor 3: (2h, c)</text>

  <!-- Symmetry guide line -->
  <line x1="80" y1="90" x2="440" y2="90" stroke="currentColor" opacity="0.25" stroke-dasharray="3,3"/>
  <text x="300" y="210" fill="#94a3b8" font-size="10" text-anchor="middle">Equidistant: Distance from Axis = |h| on both sides</text>
</svg>
</div>

#### Step-by-Step Procedure:
1. **Step 1: Compute the Vertex $(h, k)$:**
   $$h = -\frac{b}{2a}, \quad k = f(h) = ah^2 + bh + c$$
   Plot Point 1: $\mathbf{P_1(h, k)}$.
2. **Step 2: Find the $y$-Intercept:**
   Set $x = 0 \implies y = c$.
   Plot Point 2: $\mathbf{P_2(0, c)}$.
3. **Step 3: Exploit Symmetry to Find the Reflection Point:**
   Since the $y$-intercept is located at horizontal distance $|h - 0| = |h|$ from the axis of symmetry $x = h$, there must be a twin point at the exact same height $y = c$ located at horizontal distance $|h|$ to the other side:
   $$x_{\text{twin}} = h + h = 2h = -\frac{b}{a}$$
   Plot Point 3: $\mathbf{P_3\left(-\frac{b}{a}, c\right)}$.
4. **Step 4: Draw the Curve:**
   Connect the three points with a smooth, symmetric U-curve opening upwards ($a > 0$) or downwards ($a < 0$).

---

### 7.2 Visualizing Parabolic Width & Vertical Scaling
The magnitude of coefficient $|a|$ dictates how "wide" or "narrow" the parabola is:
* **Large $|a|$ (e.g., $y = 5x^2$):** Rapid vertical growth $\implies$ Narrow, steep parabola.
* **Small $|a|$ (e.g., $y = \frac{1}{5}x^2$):** Slow vertical growth $\implies$ Wide, broad parabola.
* **Standard ($y = x^2$):** Baseline template.

---

## W3_L3A: Solving Quadratic Equations by Factorization & Intercept Form

### 8.1 The Zero Product Property & Middle-Term Splitting
The most fundamental algebraic tool for solving equations is the:
$$\boxed{A \cdot B = 0 \iff A = 0 \quad \text{or} \quad B = 0}$$

If a quadratic expression $ax^2 + bx + c$ can be factored into two linear binomials:
$$a(x - p)(x - q) = 0$$
then by the Zero Product Property, the solutions are simply:
$$x - p = 0 \implies x = p \quad \text{or} \quad x - q = 0 \implies x = q$$

#### Splitting the Middle Term Technique:
To factor $ax^2 + bx + c$:
1. Find two numbers $u$ and $v$ such that:
   * Their product equals $a \cdot c$: $u \cdot v = a \cdot c$
   * Their sum equals $b$: $u + v = b$
2. Rewrite the middle term $bx$ as $ux + vx$:
   $$ax^2 + ux + vx + c$$
3. Factor by grouping terms in pairs.

**Worked Example:** Solve $2x^2 - 5x - 3 = 0$.
* $a = 2, b = -5, c = -3$.
* Target product: $a \cdot c = 2(-3) = -6$. Target sum: $b = -5$.
* Two numbers: $-6$ and $+1$ (since $-6 \cdot 1 = -6$ and $-6 + 1 = -5$).
* Split:
  $$2x^2 - 6x + 1x - 3 = 0$$
  $$2x(x - 3) + 1(x - 3) = 0$$
  $$(2x + 1)(x - 3) = 0$$
* Solutions:
  $$2x + 1 = 0 \implies x = -\frac{1}{2}, \quad x - 3 = 0 \implies x = 3$$

---

### 8.2 The Intercept Form: $y = a(x - p)(x - q)$
When a quadratic function has real roots $p$ and $q$, it can be written directly in **Intercept Form** (or **Factored Form**):

$$\boxed{y = a(x - p)(x - q)}$$

Expanding this product using the **FOIL** method (First, Outer, Inner, Last):
$$y = a[x^2 - qx - px + pq] = a[x^2 - (p + q)x + pq]$$
$$y = ax^2 - a(p + q)x + a(pq)$$

Comparing this term-by-term with the standard form $y = ax^2 + bx + c$:
* Linear term: $-a(p + q) = b \implies p + q = -\frac{b}{a}$
* Constant term: $a(pq) = c \implies pq = \frac{c}{a}$

---

### 8.3 Vieta’s Relations & Symmetry of Roots
These fundamental equations discovered by French mathematician François Viète are known as **Vieta's Formulas**:

$$\boxed{\text{Sum of Roots: } p + q = -\frac{b}{a}}$$
$$\boxed{\text{Product of Roots: } p \cdot q = \frac{c}{a}}$$

#### The Geometric Connection to the Vertex:
The horizontal midpoint between the two $x$-intercepts $p$ and $q$ is:
$$\text{Midpoint} = \frac{p + q}{2} = \frac{-\frac{b}{a}}{2} = -\frac{b}{2a}$$
This reveals that **the Axis of Symmetry is always the exact geometric arithmetic mean of the roots**:
$$h = \frac{p + q}{2}$$

> [!WARNING]
> **Limitations of Factoring:**
> Factorization works beautifully when roots are clean integers or simple rationals. However, if the roots involve irrational square roots (e.g., $\frac{3 \pm \sqrt{7}}{2}$) or complex numbers, spotting factors by mental inspection is nearly impossible. This motivates completing the square!

---

## W3_L3B: Solving Quadratic Equations by Completing the Square

### 9.1 Geometric & Algebraic Intuition of Perfect Squares
The identity of a perfect square trinomial is:
$$(x + k)^2 = x^2 + 2kx + k^2$$

Geometrically, consider a square of side $x$ (area $x^2$) and two rectangles of sides $x$ and $k$ (each of area $kx$, totaling $2kx$). To complete a larger square of side $(x + k)$, you must add the missing corner piece of area $k^2$!

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 540 270" width="540" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <rect x="10" y="10" width="520" height="250" rx="8" fill="currentColor" fill-opacity="0.02" stroke="currentColor" stroke-opacity="0.1" stroke-width="1"/>
  <text x="270" y="32" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">Geometric Completion of the Square</text>

  <!-- Main Square x * x -->
  <rect x="80" y="55" width="130" height="130" fill="#38bdf8" fill-opacity="0.15" stroke="#38bdf8" stroke-width="2"/>
  <text x="145" y="125" fill="#38bdf8" font-size="16" font-weight="700" text-anchor="middle">x²</text>
  <text x="145" y="145" fill="#94a3b8" font-size="11" text-anchor="middle">(Large Square)</text>

  <!-- Right Rectangle x * k -->
  <rect x="210" y="55" width="60" height="130" fill="#34d399" fill-opacity="0.15" stroke="#34d399" stroke-width="2"/>
  <text x="240" y="125" fill="#34d399" font-size="14" font-weight="700" text-anchor="middle">kx</text>
  <text x="240" y="145" fill="#94a3b8" font-size="10" text-anchor="middle">(Rect)</text>

  <!-- Bottom Rectangle k * x -->
  <rect x="80" y="185" width="130" height="50" fill="#34d399" fill-opacity="0.15" stroke="#34d399" stroke-width="2"/>
  <text x="145" y="215" fill="#34d399" font-size="14" font-weight="700" text-anchor="middle">kx</text>

  <!-- Missing Corner Square k * k -->
  <rect x="210" y="185" width="60" height="50" fill="#f43f5e" fill-opacity="0.2" stroke="#f43f5e" stroke-width="2" stroke-dasharray="4,3"/>
  <text x="240" y="212" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">k²</text>
  <text x="240" y="226" fill="#f43f5e" font-size="9" text-anchor="middle">(Added!)</text>

  <!-- Dimension Labels -->
  <text x="145" y="50" fill="currentColor" opacity="0.7" font-size="11" text-anchor="middle">x</text>
  <text x="240" y="50" fill="currentColor" opacity="0.7" font-size="11" text-anchor="middle">k</text>
  <text x="70" y="125" fill="currentColor" opacity="0.7" font-size="11" text-anchor="end">x</text>
  <text x="70" y="215" fill="currentColor" opacity="0.7" font-size="11" text-anchor="end">k</text>

  <!-- Callout Explanation -->
  <text x="320" y="110" fill="currentColor" font-size="12" font-weight="600">Expression: x² + 2kx</text>
  <text x="320" y="135" fill="#f43f5e" font-size="12" font-weight="600">+ Add k² to complete:</text>
  <text x="320" y="160" fill="#34d399" font-size="13" font-weight="700">⇒ (x + k)²</text>
  <text x="320" y="195" fill="#94a3b8" font-size="10">Here k = b / (2a)</text>
</svg>
</div>

---

### 9.2 Step-by-Step Universal Algorithm for Completing the Square
Given any quadratic equation:
$$ax^2 + bx + c = 0 \quad (a \ne 0)$$

1. **Step 1: Divide the entire equation by $a$** to make the leading coefficient $1$:
   $$x^2 + \frac{b}{a}x + \frac{c}{a} = 0$$
2. **Step 2: Move the constant term to the right-hand side:**
   $$x^2 + \frac{b}{a}x = -\frac{c}{a}$$
3. **Step 3: Identify the coefficient of $x$**, take half of it, and square it:
   $$\text{Half of coefficient} = \frac{b}{2a} \implies \text{Squared} = \left(\frac{b}{2a}\right)^2 = \frac{b^2}{4a^2}$$
4. **Step 4: Add this square to BOTH sides of the equation** to maintain equality:
   $$x^2 + \frac{b}{a}x + \frac{b^2}{4a^2} = -\frac{c}{a} + \frac{b^2}{4a^2}$$
5. **Step 5: Factor the left-hand side as a perfect square binomial** and combine fractions on the right:
   $$\left(x + \frac{b}{2a}\right)^2 = \frac{b^2 - 4ac}{4a^2}$$
6. **Step 6: Take the square root of both sides:**
   $$x + \frac{b}{2a} = \pm \sqrt{\frac{b^2 - 4ac}{4a^2}} = \pm \frac{\sqrt{b^2 - 4ac}}{2a}$$
7. **Step 7: Solve for $x$:**
   $$x = -\frac{b}{2a} \pm \frac{\sqrt{b^2 - 4ac}}{2a} = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

---

## W3_L4: The Quadratic Formula, The Discriminant & Nature of Roots

### 10.1 Rigorous Derivation of the Quadratic Formula
By completing the square on the general equation $ax^2 + bx + c = 0$, we have derived the world's most famous formula in algebra:

$$\boxed{x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}}$$

---

### 10.2 The Discriminant $\Delta = b^2 - 4ac$ & Root Classification
The expression under the square root determines ("discriminates") the nature and count of the solutions. We denote it by:
$$\boxed{D = \Delta = b^2 - 4ac}$$

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 260" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-tree-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="#38bdf8"/>
    </marker>
  </defs>

  <!-- Root Node -->
  <rect x="290" y="15" width="160" height="40" rx="8" fill="#38bdf8" fill-opacity="0.15" stroke="#38bdf8" stroke-width="2"/>
  <text x="370" y="40" fill="#38bdf8" font-size="14" font-weight="700" text-anchor="middle"> D = b² − 4ac</text>

  <!-- Branch Lines -->
  <path d="M 320 55 L 140 100" fill="none" stroke="#38bdf8" stroke-width="1.5"/>
  <path d="M 370 55 L 370 100" fill="none" stroke="#fbbf24" stroke-width="1.5"/>
  <path d="M 420 55 L 600 100" fill="none" stroke="#f43f5e" stroke-width="1.5"/>

  <!-- Left Node: D > 0 -->
  <rect x="30" y="100" width="220" height="60" rx="8" fill="#38bdf8" fill-opacity="0.07" stroke="#38bdf8" stroke-width="1.5"/>
  <text x="140" y="122" fill="#38bdf8" font-size="13" font-weight="700" text-anchor="middle">D &gt; 0</text>
  <text x="140" y="140" fill="currentColor" font-size="11" text-anchor="middle">2 Distinct Real Roots</text>

  <!-- Sub-branches of D > 0 -->
  <line x1="85" y1="160" x2="85" y2="185" stroke="#34d399" stroke-width="1.2"/>
  <line x1="195" y1="160" x2="195" y2="185" stroke="#a78bfa" stroke-width="1.2"/>

  <rect x="25" y="185" width="120" height="55" rx="6" fill="#34d399" fill-opacity="0.08" stroke="#34d399" stroke-width="1"/>
  <text x="85" y="205" fill="#34d399" font-size="11" font-weight="700" text-anchor="middle">Perfect Square</text>
  <text x="85" y="223" fill="currentColor" font-size="10" text-anchor="middle">Rational Roots</text>

  <rect x="155" y="185" width="120" height="55" rx="6" fill="#a78bfa" fill-opacity="0.08" stroke="#a78bfa" stroke-width="1"/>
  <text x="215" y="205" fill="#a78bfa" font-size="11" font-weight="700" text-anchor="middle">Non-Square</text>
  <text x="215" y="223" fill="currentColor" font-size="10" text-anchor="middle">Irrational Roots</text>

  <!-- Middle Node: D = 0 -->
  <rect x="280" y="100" width="180" height="110" rx="8" fill="#fbbf24" fill-opacity="0.07" stroke="#fbbf24" stroke-width="1.5"/>
  <text x="370" y="125" fill="#fbbf24" font-size="13" font-weight="700" text-anchor="middle">D = 0</text>
  <text x="370" y="148" fill="currentColor" font-size="11" text-anchor="middle">1 Repeated Real Root</text>
  <text x="370" y="172" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">x = −b / (2a)</text>
  <text x="370" y="195" fill="#94a3b8" font-size="10" text-anchor="middle">(Touches X-axis at Vertex)</text>

  <!-- Right Node: D < 0 -->
  <rect x="490" y="100" width="220" height="110" rx="8" fill="#f43f5e" fill-opacity="0.07" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="600" y="125" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">D &lt; 0</text>
  <text x="600" y="148" fill="currentColor" font-size="11" text-anchor="middle">2 Complex Conjugate Roots</text>
  <text x="600" y="172" fill="#f43f5e" font-size="12" font-weight="700" text-anchor="middle">x = (−b ± i√|D|) / (2a)</text>
  <text x="600" y="195" fill="#94a3b8" font-size="10" text-anchor="middle">(No Real X-Intercepts)</text>
</svg>
</div>

#### Complete Root Classification Matrix (for real coefficients $a, b, c \in \mathbb{R}$):

| Discriminant Value | Graphical Interpretation | Algebraic Nature of Roots | Exact Formula for Roots |
| :---: | :---: | :---: | :---: |
| **$D > 0$** | Parabola crosses $X$-axis twice | Two distinct real roots | $x = \frac{-b \pm \sqrt{D}}{2a}$ |
| **$D = 0$** | Parabola touches $X$-axis once (tangent at vertex) | One real repeated root (double root) | $x = -\frac{b}{2a}$ |
| **$D < 0$** | Parabola does not touch or cross $X$-axis | Two complex conjugate roots (no real roots) | $x = \frac{-b \pm i\sqrt{\lvert D \rvert}}{2a}$ |

#### Rational vs Irrational Roots (when coefficients are rational: $a, b, c \in \mathbb{Q}$):
* **If $D > 0$ and $D$ is a perfect square** (e.g., $D = 1, 4, 9, 16, 25, \dots$): $\sqrt{D}$ is an integer or rational number $\implies$ The roots are **rational numbers** ($\in \mathbb{Q}$).
* **If $D > 0$ and $D$ is NOT a perfect square** (e.g., $D = 2, 3, 5, 7, 13, \dots$): $\sqrt{D}$ is irrational $\implies$ The roots are **irrational numbers** ($\in \mathbb{R} \setminus \mathbb{Q}$).

---

### 10.3 Conjugate Root Theorems (Irrational & Complex Conjugates)
1. **Irrational Conjugate Pairs:**
   If $a, b, c \in \mathbb{Q}$ and one root is $p + \sqrt{q}$ (where $\sqrt{q}$ is irrational), then the second root **must** be its conjugate:
   $$x_1 = p + \sqrt{q} \iff x_2 = p - \sqrt{q}$$
2. **Complex Conjugate Pairs:**
   If $a, b, c \in \mathbb{R}$ and one root is the complex number $\alpha + i\beta$ (where $\beta \ne 0$), then the second root **must** be its complex conjugate:
   $$x_1 = \alpha + i\beta \iff x_2 = \alpha - i\beta$$

---

## W3_Part A: Standard Form vs Vertex Form of a Parabola

### 11.1 The Vertex Form: $y = a(x - h)^2 + k$
While standard form $y = ax^2 + bx + c$ displays the $y$-intercept $(0, c)$ explicitly, the **Vertex Form** reveals the geometry and location of the parabola directly:

$$\boxed{y = a(x - h)^2 + k}$$

* $(h, k)$ is the **Vertex** of the parabola.
* $x = h$ is the **Axis of Symmetry**.
* $a$ is the **Vertical Stretch / Orientation Factor**:
  * $a > 0$: Opens upwards; minimum value $= k$.
  * $a < 0$: Opens downwards; maximum value $= k$.

---

### 11.2 Bi-directional Conversion Formulas

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 680 180" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-cv-fwd" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#38bdf8"/>
    </marker>
    <marker id="w3-cv-bwd" viewBox="0 0 10 10" refX="2" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 9 1.5 L 0 5 L 9 8.5 z" fill="#34d399"/>
    </marker>
  </defs>

  <!-- Left: Standard Form -->
  <rect x="20" y="30" width="230" height="120" rx="10" fill="#38bdf8" fill-opacity="0.07" stroke="#38bdf8" stroke-width="1.8"/>
  <text x="135" y="60" fill="#38bdf8" font-size="14" font-weight="700" text-anchor="middle">Standard Form</text>
  <text x="135" y="88" fill="currentColor" font-size="15" font-family="monospace" text-anchor="middle">y = ax² + bx + c</text>
  <text x="135" y="125" fill="#94a3b8" font-size="11" text-anchor="middle">y-intercept is (0, c)</text>

  <!-- Transition Arrows & Formulas in Middle -->
  <line x1="260" y1="65" x2="410" y2="65" stroke="#38bdf8" stroke-width="2" marker-end="url(#w3-cv-fwd)"/>
  <text x="335" y="55" fill="#38bdf8" font-size="10" font-weight="700" text-anchor="middle">h = −b/(2a),  k = c − b²/(4a)</text>

  <line x1="270" y1="115" x2="420" y2="115" stroke="#34d399" stroke-width="2" marker-start="url(#w3-cv-bwd)"/>
  <text x="345" y="132" fill="#34d399" font-size="10" font-weight="700" text-anchor="middle">Expand: b = −2ah,  c = ah² + k</text>

  <!-- Right: Vertex Form -->
  <rect x="430" y="30" width="230" height="120" rx="10" fill="#34d399" fill-opacity="0.07" stroke="#34d399" stroke-width="1.8"/>
  <text x="545" y="60" fill="#34d399" font-size="14" font-weight="700" text-anchor="middle">Vertex Form</text>
  <text x="545" y="88" fill="currentColor" font-size="15" font-family="monospace" text-anchor="middle">y = a(x − h)² + k</text>
  <text x="545" y="125" fill="#94a3b8" font-size="11" text-anchor="middle">Vertex is directly V(h, k)</text>
</svg>
</div>

#### Example Conversion 1 (Standard to Vertex):
Convert $y = 3x^2 - 12x + 7$ to vertex form:
* $a = 3, b = -12, c = 7$.
* $h = -\frac{b}{2a} = -\frac{-12}{2(3)} = \frac{12}{6} = 2$.
* $k = f(2) = 3(2)^2 - 12(2) + 7 = 3(4) - 24 + 7 = 12 - 24 + 7 = -5$.
* Vertex form: $y = 3(x - 2)^2 - 5$.

#### Example Conversion 2 (Vertex to Standard):
Convert $y = -2(x + 3)^2 + 8$ to standard form:
* Expand: $y = -2(x^2 + 6x + 9) + 8 = -2x^2 - 12x - 18 + 8 = -2x^2 - 12x - 10$.
* Coefficients: $a = -2, b = -12, c = -10$.

---

### 11.3 Reconstructing Parabola Equations from Geometric Data
**Problem:** A parabola has its vertex at $V(2, 3)$ and passes through the point $P(4, 11)$. Find its standard quadratic equation.

**Solution:**
1. Start with Vertex Form:
   $$y = a(x - h)^2 + k$$
2. Substitute vertex coordinates $(h, k) = (2, 3)$:
   $$y = a(x - 2)^2 + 3$$
3. Substitute the given point $(x, y) = (4, 11)$ to solve for $a$:
   $$11 = a(4 - 2)^2 + 3$$
   $$11 = a(2)^2 + 3 \implies 11 = 4a + 3 \implies 4a = 8 \implies a = 2$$
4. Substitute $a = 2$ back into the vertex form:
   $$y = 2(x - 2)^2 + 3$$
5. Expand to standard form:
   $$y = 2(x^2 - 4x + 4) + 3 = 2x^2 - 8x + 8 + 3 = 2x^2 - 8x + 11$$

---

## W3_L4A: Master Review & Synthesis of Week 3 Theory

### 12.1 Master Comparison Table of the Three Canonical Forms

| Feature / Property | Standard Form | Vertex Form | Factored / Intercept Form |
| :--- | :---: | :---: | :---: |
| **Algebraic Equation** | $y = ax^2 + bx + c$ | $y = a(x - h)^2 + k$ | $y = a(x - p)(x - q)$ |
| **Explicit Geometric Feature** | $y$-intercept $(0, c)$ | Vertex $(h, k)$ | $x$-intercepts $(p, 0)$ and $(q, 0)$ |
| **Axis of Symmetry** | $x = -\frac{b}{2a}$ | $x = h$ | $x = \frac{p + q}{2}$ |
| **Global Extrema** | Value $= c - \frac{b^2}{4a}$ | Value $= k$ | Value $= f\left(\frac{p+q}{2}\right)$ |
| **Slope Expression** | $m(x) = 2ax + b$ | $m(x) = 2a(x - h)$ | $m(x) = 2ax - a(p+q)$ |
| **Best Used When...** | Doing algebraic calculus or regression | Finding max/min or plotting vertex | Solving equations or finding roots |

---

### 12.2 Unified Roadmap for Problem-Solving
When faced with any quadratic problem:
1. **If asked for Roots / Zeroes:** Check if easily factorable $\to$ if not, compute discriminant $D = b^2 - 4ac$ and apply Quadratic Formula.
2. **If asked for Maximum / Minimum / Optimal Value:** Find vertex $h = -\frac{b}{2a}$ and compute $k = f(h)$, or set derivative/slope $2ax + b = 0$.
3. **If asked to Sketch:** Compute vertex $(h, k)$, $y$-intercept $(0, c)$, and symmetric point $(-b/a, c)$.
4. **If asked for Existence of Solutions:** Evaluate sign of $D$.

---

## Applied Problem Tutorials: Science, Engineering & Transformations

### 13.1 Parabola Tangency & Single Root Condition ($k$-Value Analysis)
**Benchmark Problem (W4_T2):**
Find the value(s) of $k$ such that the parabola $f(x) = x^2 - 6x + k$ touches the $X$-axis at exactly one point.

**Analytical Method 1 (Discriminant Condition):**
* A quadratic touches the $X$-axis at exactly one point $\iff$ it has a repeated real root $\iff D = 0$.
* $a = 1, b = -6, c = k$.
* $D = b^2 - 4ac = (-6)^2 - 4(1)(k) = 36 - 4k$.
* Set $D = 0$:
  $$36 - 4k = 0 \implies 4k = 36 \implies \mathbf{k = 9}$$

**Analytical Method 2 (Vertex Geometry):**
* For the parabola to touch the $X$-axis, the vertex must lie on the axis $\implies k_v = 0$.
* $h = -\frac{-6}{2(1)} = 3$.
* $f(3) = 3^2 - 6(3) + k = 9 - 18 + k = k - 9$.
* Set $f(3) = 0 \implies k - 9 = 0 \implies \mathbf{k = 9}$.

---

### 13.2 Sideways Parabolas: $x = f(y)$ & Why $y^2 = 4ax$ is NOT a Function

#### Sideways Parabola Mechanics (W4_T3):
When the roles of $x$ and $y$ are reversed:
$$x = ay^2 + by + c \quad (a \ne 0)$$
* The parabola opens **horizontally**:
  * Opens to the **right** if $a > 0$.
  * Opens to the **left** if $a < 0$.
* Axis of symmetry is a horizontal line:
  $$y = -\frac{b}{2a}$$
* Vertex:
  $$V(h, k) = \left(c - \frac{b^2}{4a}, -\frac{b}{2a}\right)$$

<div style="display:flex;justify-content:center;margin:1.4em 0;">
<svg viewBox="0 0 740 260" width="740" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w3-vh-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 2 L 8 5 L 0 8 z" fill="currentColor" opacity="0.4"/>
    </marker>
  </defs>

  <!-- Left: Vertical Parabola -->
  <rect x="15" y="10" width="340" height="240" rx="8" fill="#34d399" fill-opacity="0.05" stroke="#34d399" stroke-width="1.5"/>
  <text x="185" y="32" fill="#34d399" font-size="13" font-weight="700" text-anchor="middle">Vertical: y = f(x) [IS a Function]</text>
  <line x1="35" y1="160" x2="335" y2="160" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-vh-arr)"/>
  <line x1="185" y1="205" x2="185" y2="55" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-vh-arr)"/>
  <!-- Parabola -->
  <path d="M 100 80 Q 185 190, 270 80" fill="none" stroke="#34d399" stroke-width="2.5"/>
  <!-- Vertical line test pass -->
  <line x1="225" y1="65" x2="225" y2="195" stroke="#38bdf8" stroke-width="1.5" stroke-dasharray="4,3"/>
  <circle cx="225" cy="138" r="4" fill="#38bdf8"/>
  <text x="185" y="222" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">Passes Vertical Line Test (1 Output per Input)</text>

  <!-- Right: Horizontal Parabola -->
  <rect x="385" y="10" width="340" height="240" rx="8" fill="#f43f5e" fill-opacity="0.05" stroke="#f43f5e" stroke-width="1.5"/>
  <text x="555" y="32" fill="#f43f5e" font-size="13" font-weight="700" text-anchor="middle">Horizontal: x = f(y) [NOT a Function of x]</text>
  <line x1="405" y1="130" x2="705" y2="130" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-vh-arr)"/>
  <line x1="500" y1="205" x2="500" y2="55" stroke="currentColor" stroke-width="1" opacity="0.3" marker-end="url(#w3-vh-arr)"/>
  <!-- Horizontal Parabola -->
  <path d="M 660 70 Q 520 130, 660 190" fill="none" stroke="#f43f5e" stroke-width="2.5"/>
  <!-- Vertical line test fail -->
  <line x1="610" y1="55" x2="610" y2="205" stroke="#f43f5e" stroke-width="1.5" stroke-dasharray="4,3"/>
  <circle cx="610" cy="85" r="4" fill="#f43f5e"/>
  <circle cx="610" cy="175" r="4" fill="#f43f5e"/>
  <text x="615" y="80" fill="#f43f5e" font-size="10">(x₀, +y₀)</text>
  <text x="615" y="185" fill="#f43f5e" font-size="10">(x₀, −y₀)</text>
  <text x="555" y="222" fill="#f43f5e" font-size="11" font-weight="600" text-anchor="middle">Fails Vertical Line Test (2 Outputs for 1 Input)</text>
</svg>
</div>

#### Why $y^2 = 4ax$ Fails to be a Function of $x$ (W4_T7):
* Solving for $y$:
  $$y = \pm \sqrt{4ax} = \pm 2\sqrt{ax}$$
* For any input $x > 0$, there are **two distinct outputs**: $+2\sqrt{ax}$ and $-2\sqrt{ax}$.
* By definition, a mathematical function must assign **exactly one unique output** to each valid input.
* It fails the **Vertical Line Test**; thus, $y^2 = 4ax$ is a **geometric relation**, not a function $y = f(x)$! (It can only be treated as two separate functions: $f_1(x) = +2\sqrt{ax}$ and $f_2(x) = -2\sqrt{ax}$).

---

### 13.3 Real-World Vehicle Fuel Economy Optimization (W4_T4)
Automotive fuel mileage $M(v)$ (in km/liter) as a function of cruising speed $v$ (in km/h) is modeled as:
$$M(v) = -0.005 v^2 + 0.8 v - 12 \quad \text{for } v \in [30, 140]$$

1. Since $a = -0.005 < 0$, the parabola opens downwards, having a maximum at the vertex.
2. Optimal speed for peak fuel efficiency:
   $$v^* = -\frac{b}{2a} = -\frac{0.8}{2(-0.005)} = \frac{0.8}{0.01} = \mathbf{80\text{ km/h}}$$
3. Maximum mileage achieved:
   $$M(80) = -0.005(80)^2 + 0.8(80) - 12 = -0.005(6400) + 64 - 12 = -32 + 64 - 12 = \mathbf{20\text{ km/l}}$$

---

### 13.4 Chemical Engineering Multi-Factor Production Optimization (W4_T5)
A chemical synthesis reaction rate depends on two linear purity factors:
* Catalyst reaction speed: $f_1(x) = 2x + 10$
* Reagent dissolution stability: $f_2(x) = 50 - x$
where $x$ represents reaction temperature ($^\circ\text{C}$).

Total production rate $R(x)$ is the product of these factors:
$$R(x) = f_1(x) \cdot f_2(x) = (2x + 10)(50 - x) = 100x - 2x^2 + 500 - 10x = -2x^2 + 90x + 500$$
* Leading coefficient $a = -2 < 0 \implies$ maximum exists.
* Optimal operating temperature:
  $$x^* = -\frac{b}{2a} = -\frac{90}{2(-2)} = \frac{90}{4} = \mathbf{22.5^\circ\text{C}}$$
* Maximum production rate:
  $$R(22.5) = -2(22.5)^2 + 90(22.5) + 500 = -2(506.25) + 2025 + 500 = -1012.5 + 2525 = \mathbf{1512.5\text{ units/hr}}$$

---

### 13.5 Rate-of-Change & Social Media Growth Models (W4_T8)
Suppose the rate of increase of likes on a viral video advertisement per second is proportional to elapsed time $t$:
$$\text{Rate}(t) = k \cdot t$$
The cumulative likes function $L(t)$ that produces this linearly increasing rate of change is a quadratic function:
$$L(t) = a t^2 + b t + c$$
* At launch ($t = 0$), $L(0) = 0 \implies c = 0$.
* If the instantaneous rate of likes is $m(t) = 2at = 4t$, then $a = 2$.
* Total likes at $t = 60$ seconds:
  $$L(60) = 2(60)^2 = 2(3600) = \mathbf{7200\text{ likes}}$$
* Domain of the active campaign: $t \in [0, 60]$.

---

### 13.6 Intersections of Two Quadratic Curves & Curve Reflections (W5_T1 & W5_T7)

#### Intersections of Two Parabolas:
To find the intersection of $y = f(x) = x^2 - 4x + 3$ and $y = g(x) = -x^2 + 2x + 11$:
1. Equate the two expressions:
   $$x^2 - 4x + 3 = -x^2 + 2x + 11$$
2. Move all terms to the left:
   $$2x^2 - 6x - 8 = 0$$
3. Divide by 2:
   $$x^2 - 3x - 4 = 0 \implies (x - 4)(x + 1) = 0$$
4. $x$-coordinates: $x_1 = 4, x_2 = -1$.
5. Corresponding $y$-coordinates:
   * For $x = 4$: $y = 4^2 - 4(4) + 3 = 3 \implies (4, 3)$.
   * For $x = -1$: $y = (-1)^2 - 4(-1) + 3 = 1 + 4 + 3 = 8 \implies (-1, 8)$.

#### Curve Reflections Across a Line:
* Reflecting a curve $y = f(x)$ across the **$X$-axis** replaces $y$ with $-y \implies y = -f(x)$.
* Reflecting a curve $y = f(x)$ across the **$Y$-axis** replaces $x$ with $-x \implies y = f(-x)$.

---

### 13.7 Kinematics & Projectile Motion Collision (W5_T6)
A classic physics application of quadratics:
* Trajectory of a projectile fired with speed $u$ at angle $\theta$:
  $$y(t) = (u\sin\theta) t - \frac{1}{2}g t^2, \quad x(t) = (u\cos\theta) t$$
* Eliminating parameter $t = \frac{x}{u\cos\theta}$ yields the **parabolic trajectory equation**:
  $$y(x) = (\tan\theta) x - \left(\frac{g}{2u^2 \cos^2\theta}\right) x^2$$
* This is a quadratic of the form $y = -Ax^2 + Bx$, proving mathematically that all ballistic trajectories under uniform gravity are inverted parabolas!
* Setting collision conditions with a moving target involves solving simultaneous linear-quadratic equations.

---

### 13.8 Advanced Vieta’s Symmetric Expressions & Parameter Sets (W5_T4 & W5_T5)
Let $\alpha$ and $\beta$ be the roots of $ax^2 + bx + c = 0$. By Vieta's relations:
$$\alpha + \beta = -\frac{b}{a}, \quad \alpha\beta = \frac{c}{a}$$

Frequently tested symmetric algebraic expressions:
1. **Sum of Squares:**
   $$\alpha^2 + \beta^2 = (\alpha + \beta)^2 - 2\alpha\beta = \left(-\frac{b}{a}\right)^2 - 2\left(\frac{c}{a}\right) = \frac{b^2 - 2ac}{a^2}$$
2. **Sum of Reciprocals:**
   $$\frac{1}{\alpha} + \frac{1}{\beta} = \frac{\alpha + \beta}{\alpha\beta} = \frac{-\frac{b}{a}}{\frac{c}{a}} = -\frac{b}{c}$$
3. **Absolute Difference of Roots:**
   $$|\alpha - \beta| = \sqrt{(\alpha - \beta)^2} = \sqrt{(\alpha + \beta)^2 - 4\alpha\beta} = \sqrt{\frac{b^2}{a^2} - \frac{4c}{a}} = \frac{\sqrt{b^2 - 4ac}}{|a|} = \frac{\sqrt{D}}{|a|}$$

---

## Week 3 Master Summary & Exam Revision Quick Sheet

<div style="border: 1.5px solid rgba(56,189,248,0.35); border-radius: 12px; padding: 1.5em 1.8em; margin: 1.5em 0; background: rgba(56,189,248,0.03); box-shadow: 0 4px 20px rgba(0,0,0,0.05); font-family: Inter, system-ui, sans-serif;">
  <div style="font-weight: 700; font-size: 1.05em; color: #38bdf8; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 1.2em; display: flex; align-items: center; gap: 8px;">
    <span>📐</span> Week 3 Master Formula Cheat Sheet
  </div>

  <div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 12px;">
    <div style="background: rgba(255,255,255,0.03); padding: 12px 14px; border-radius: 8px; border-left: 3px solid #38bdf8;">
      <div style="font-weight: 600; color: #38bdf8; font-size: 0.9em; margin-bottom: 4px;">1. General Quadratic Form</div>
      <div>$f(x) = ax^2 + bx + c$, with $a \neq 0$.</div>
    </div>

    <div style="background: rgba(255,255,255,0.03); padding: 12px 14px; border-radius: 8px; border-left: 3px solid #34d399;">
      <div style="font-weight: 600; color: #34d399; font-size: 0.9em; margin-bottom: 4px;">2. Concavity &amp; Direction</div>
      <div>$a &gt; 0$: Opens UP (Minimum) &bull; $a &lt; 0$: Opens DOWN (Maximum).</div>
    </div>

    <div style="background: rgba(255,255,255,0.03); padding: 12px 14px; border-radius: 8px; border-left: 3px solid #fbbf24;">
      <div style="font-weight: 600; color: #fbbf24; font-size: 0.9em; margin-bottom: 4px;">3. Vertex Coordinates &amp; Axis of Symmetry</div>
      <div>Axis: $x = -\frac{b}{2a}$ &bull; Vertex $V(h, k) = \left(-\frac{b}{2a}, c - \frac{b^2}{4a}\right) = \left(-\frac{b}{2a}, -\frac{D}{4a}\right)$.</div>
    </div>

    <div style="background: rgba(255,255,255,0.03); padding: 12px 14px; border-radius: 8px; border-left: 3px solid #a78bfa;">
      <div style="font-weight: 600; color: #a78bfa; font-size: 0.9em; margin-bottom: 4px;">4. Domain &amp; Range</div>
      <div>Domain: $(-\infty, \infty)$ &bull; Range ($a &gt; 0$): $[k, \infty)$ &bull; Range ($a &lt; 0$): $(-\infty, k]$.</div>
    </div>

    <div style="background: rgba(255,255,255,0.03); padding: 12px 14px; border-radius: 8px; border-left: 3px solid #f43f5e;">
      <div style="font-weight: 600; color: #f43f5e; font-size: 0.9em; margin-bottom: 4px;">5. Quadratic Formula &amp; Discriminant</div>
      <div>$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ &bull; $D = b^2 - 4ac$ ($D&gt;0$: 2 real roots, $D=0$: 1 root, $D&lt;0$: 2 complex).</div>
    </div>

    <div style="background: rgba(255,255,255,0.03); padding: 12px 14px; border-radius: 8px; border-left: 3px solid #38bdf8;">
      <div style="font-weight: 600; color: #38bdf8; font-size: 0.9em; margin-bottom: 4px;">6. Vieta's Formulas &amp; Forms</div>
      <div>$\alpha + \beta = -\frac{b}{a}$, $\alpha\beta = \frac{c}{a}$ &bull; Vertex: $y = a(x - h)^2 + k$ &bull; Intercept: $y = a(x - p)(x - q)$.</div>
    </div>
  </div>
</div>

### Top 5 Traps & Common Exam Pitfalls to Avoid:
1. **The Sign Error in Axis of Symmetry:**
   Remember the negative sign! $h = -\frac{b}{2a}$, NOT $\frac{b}{2a}$. If $b$ is negative, $-\frac{b}{2a}$ becomes positive.
2. **Forgetting $a \ne 0$:**
   If a question gives $(k - 2)x^2 + 4x + 5 = 0$ and asks for values of $k$ where this is a quadratic, always state $k - 2 \ne 0 \implies k \ne 2$.
3. **Discriminant Non-Negativity:**
   When an exam asks for "real roots", the condition is $D \ge 0$ (which includes both distinct $D > 0$ and repeated $D = 0$). Only use $D > 0$ when the problem specifies *distinct* real roots.
4. **Range Brackets:**
   The vertex $y$-value $k$ is an achievable output, so ALWAYS use a square bracket at $k$: $[k, \infty)$ or $(-\infty, k]$, NEVER $(k, \infty)$.
5. **Horizontal Parabolas Are NOT Functions:**
   $x = ay^2 + by + c$ defines $x$ as a function of $y$, but $y$ is NOT a function of $x$ because it fails the Vertical Line Test.
