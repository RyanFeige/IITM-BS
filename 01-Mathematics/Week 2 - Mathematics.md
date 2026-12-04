
# Week 2: Coordinate Geometry, Straight Lines & Foundations of Linear Regression

> [!INFO] Course & Study Guide Metadata
> **Course:** IIT Madras BS in Data Science & Applications — Mathematics 1 (Mathematics for Data Science I)  
> **Playlist Reference:** [Foundational Mathematics Week 2](https://www.youtube.com/playlist?list=PLZ2ps__7DhBZYDZo9A0pZ_i0xhstrk5cR)  
> **Target Audience:** Students & Data Science Learners (Intuitive, easy-to-understand explanations with full mathematical rigor, step-by-step derivations, geometric visualizations, and complete lecture coverage)

---

## Table of Contents

> [!toc]+ Table of Contents — Quick Navigation
> 1. [[#W2_L12 Rectangular Coordinate System Axes, Points & Quadrants|W2_L12: Rectangular Coordinate System: Axes, Points & Quadrants]]
> 2. [[#W2_L13 Distance Formula Derivation via Pythagoras & Applications|W2_L13: Distance Formula: Derivation via Pythagoras & Applications]]
> 3. [[#W2_L14 Section Formula Internal & External Division of Line Segments|W2_L14: Section Formula: Internal & External Division of Line Segments]]
> 4. [[#W2_L15 Area of a Triangle in Coordinate Geometry & Collinearity|W2_L15: Area of a Triangle in Coordinate Geometry & Collinearity]]
> 5. [[#W2_L16 Slope of a Line Rise over Run & Angle of Inclination|W2_L16: Slope of a Line: Rise over Run & Angle of Inclination]]
> 6. [[#W2_L17 Parallel & Perpendicular Lines Slope Conditions & Intersection Angle|W2_L17: Parallel & Perpendicular Lines: Slope Conditions & Intersection Angle]]
> 7. [[#W2_L18 Representation of a Line 1 Point-Slope & Two-Point Forms|W2_L18: Representation of a Line 1: Point-Slope & Two-Point Forms]]
> 8. [[#W2_L19 Representation of a Line 2 Slope-Intercept & Intercept Forms|W2_L19: Representation of a Line 2: Slope-Intercept & Intercept Forms]]
> 9. [[#Lec 19A Rectangular Coordinate System & Elementary Applications|Lec 19A: Rectangular Coordinate System & Elementary Applications]]
> 10. [[#Week 2 Applied Tutorials Data Science & Word Problems (W2_T1 – W2_T9)|Week 2 Applied Tutorials: Data Science & Word Problems (W2_T1 – W2_T9)]]
> 11. [[#W2_L20 General Equation of a Line Forms Conversions & Geometric Properties|W2_L20: General Equation of a Line: Forms Conversions & Geometric Properties]]
> 12. [[#W2_L21 Equations of Parallel & Perpendicular Lines in General Form|W2_L21: Equations of Parallel & Perpendicular Lines in General Form]]
> 13. [[#W2_L22 Equation of a Perpendicular Line Through a Given Point|W2_L22: Equation of a Perpendicular Line Through a Given Point]]
> 14. [[#W2_L23 Perpendicular Distance of a Point from a Line & Distance Between Parallel Lines|W2_L23: Perpendicular Distance of a Point from a Line & Distance Between Parallel Lines]]
> 15. [[#W2_L24 Straight Line Fit Vertical Distance, Residuals & The Birth of Linear Regression|W2_L24: Straight Line Fit: Vertical Distance, Residuals & The Birth of Linear Regression]]
> 16. [[#Lec 25 Master Review of Straight Lines & Slopes|Lec 25: Master Review of Straight Lines & Slopes]]
> 17. [[#Week 2 Master Summary & Exam Revision Quick Sheet|Week 2 Master Summary & Exam Revision Quick Sheet]]

---

## W2_L12: Rectangular Coordinate System: Axes, Points & Quadrants

### 1. Motivation: Why Coordinate Geometry?
In classical Euclidean geometry, shapes, lines, and points are studied synthetically (measuring with physical straightedges and compasses). In the 17th century, French mathematician and philosopher **René Descartes** revolutionized mathematics by merging algebra with geometry (giving birth to **Analytic Geometry** or **Cartesian Geometry**):
* Every geometric point in a plane is assigned a unique algebraic address: an **ordered pair of real numbers** $(x, y)$.
* Every geometric shape (a line, a circle, a parabola, or a curve) is described by an **algebraic equation**.
* In Data Science, this is the foundational bedrock: an observation or feature vector (e.g., [Height, Weight], [Income, Age], [Current, Voltage]) is simply a point in a coordinate space!

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 640 370" width="640" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-arrow" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.8"/>
    </marker>
  </defs>
  <!-- Quadrant Tints -->
  <rect x="320" y="32" width="275" height="160" fill="#34d399" fill-opacity="0.07" rx="4"/>
  <rect x="45" y="32" width="275" height="160" fill="#38bdf8" fill-opacity="0.07" rx="4"/>
  <rect x="45" y="192" width="275" height="150" fill="#a78bfa" fill-opacity="0.07" rx="4"/>
  <rect x="320" y="192" width="275" height="150" fill="#fbbf24" fill-opacity="0.07" rx="4"/>
  <!-- Subtle Grid -->
  <g stroke="currentColor" stroke-opacity="0.1" stroke-width="1">
    <line x1="110" y1="32" x2="110" y2="342"/><line x1="170" y1="32" x2="170" y2="342"/>
    <line x1="230" y1="32" x2="230" y2="342"/><line x1="290" y1="32" x2="290" y2="342"/>
    <line x1="350" y1="32" x2="350" y2="342"/><line x1="380" y1="32" x2="380" y2="342"/>
    <line x1="410" y1="32" x2="410" y2="342"/><line x1="470" y1="32" x2="470" y2="342"/>
    <line x1="530" y1="32" x2="530" y2="342"/>
    <line x1="45" y1="72" x2="595" y2="72"/><line x1="45" y1="102" x2="595" y2="102"/>
    <line x1="45" y1="132" x2="595" y2="132"/><line x1="45" y1="162" x2="595" y2="162"/>
    <line x1="45" y1="222" x2="595" y2="222"/><line x1="45" y1="252" x2="595" y2="252"/>
    <line x1="45" y1="282" x2="595" y2="282"/><line x1="45" y1="312" x2="595" y2="312"/>
  </g>
  <!-- Axes -->
  <line x1="45" y1="192" x2="600" y2="192" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.8" marker-start="url(#w2-arrow)" marker-end="url(#w2-arrow)"/>
  <line x1="320" y1="345" x2="320" y2="26" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.8" marker-start="url(#w2-arrow)" marker-end="url(#w2-arrow)"/>
  <text x="610" y="196" fill="currentColor" font-size="13" font-weight="700">X</text>
  <text x="320" y="18" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">Y</text>
  <!-- Example Point P(3, 4) with Abscissa & Ordinate Projections -->
  <line x1="320" y1="72" x2="410" y2="72" stroke="#34d399" stroke-width="1.5" stroke-dasharray="5,4"/>
  <line x1="410" y1="192" x2="410" y2="72" stroke="#fbbf24" stroke-width="1.5" stroke-dasharray="5,4"/>
  <circle cx="410" cy="72" r="5" fill="#fbbf24" stroke="var(--background-primary, #1e1e2e)" stroke-width="1.5"/>
  <text x="420" y="65" fill="#fbbf24" font-size="13" font-weight="700">P(3, 4)</text>
  <text x="365" y="64" fill="#34d399" font-size="11" text-anchor="middle">x = 3 (abscissa)</text>
  <text x="418" y="138" fill="#fbbf24" font-size="11">y = 4 (ordinate)</text>
  <text x="410" y="208" fill="currentColor" opacity="0.8" font-size="11" text-anchor="middle">3</text>
  <text x="310" y="76" fill="currentColor" opacity="0.8" font-size="11" text-anchor="end">4</text>
  <!-- Origin -->
  <circle cx="320" cy="192" r="4" fill="currentColor"/>
  <text x="309" y="209" fill="currentColor" font-size="12" font-weight="600" text-anchor="end">O(0, 0)</text>
  <!-- Quadrant Labels -->
  <text x="520" y="128" fill="#34d399" font-size="14" font-weight="700" text-anchor="middle">Quadrant I</text>
  <text x="520" y="146" fill="currentColor" opacity="0.85" font-size="11.5" text-anchor="middle">(x &gt; 0, y &gt; 0) • (+, +)</text>
  <text x="175" y="102" fill="#38bdf8" font-size="14" font-weight="700" text-anchor="middle">Quadrant II</text>
  <text x="175" y="120" fill="currentColor" opacity="0.85" font-size="11.5" text-anchor="middle">(x &lt; 0, y &gt; 0) • (−, +)</text>
  <text x="175" y="268" fill="#a78bfa" font-size="14" font-weight="700" text-anchor="middle">Quadrant III</text>
  <text x="175" y="286" fill="currentColor" opacity="0.85" font-size="11.5" text-anchor="middle">(x &lt; 0, y &lt; 0) • (−, −)</text>
  <text x="465" y="268" fill="#fbbf24" font-size="14" font-weight="700" text-anchor="middle">Quadrant IV</text>
  <text x="465" y="286" fill="currentColor" opacity="0.85" font-size="11.5" text-anchor="middle">(x &gt; 0, y &lt; 0) • (+, −)</text>
</svg>
</div>

### 2. Anatomy of the Rectangular Coordinate System
The system is called **Rectangular** (or **Orthogonal**) because the reference axes intersect at a right angle ($90^\circ$):
1. **The $X$-axis:** A horizontal real number line extending infinitely to the left (negative numbers) and to the right (positive numbers).
2. **The $Y$-axis:** A vertical real number line extending infinitely downwards (negative numbers) and upwards (positive numbers).
3. **The Origin ($O$):** The unique point of intersection of the two perpendicular axes, having coordinates:
   $$O = (0, 0)$$
4. **Coordinates of a Point $P(x, y)$:**
   * **Abscissa ($x$-coordinate):** The directed perpendicular distance of the point from the $Y$-axis. (Positive if to the right of the $Y$-axis, negative if to the left).
   * **Ordinate ($y$-coordinate):** The directed perpendicular distance of the point from the $X$-axis. (Positive if above the $X$-axis, negative if below).

> [!NOTE]
> Order strictly matters! $(3, 4) \ne (4, 3)$. $(3, 4)$ means moving $3$ units horizontally and $4$ units vertically. $(4, 3)$ means moving $4$ units horizontally and $3$ units vertically.

---

### 3. The Four Quadrants & The Parity Rule
The two perpendicular axes divide the infinite 2D plane into four infinite quarters called **Quadrants**, numbered counter-clockwise starting from the upper-right:

| Quadrant | Sign of $x$ | Sign of $y$ | Sign Signature | Characteristic Parity / Behavior | Example Point |
| :---: | :---: | :---: | :---: | :---: | :---: |
| **Quadrant I** | $x > 0$ | $y > 0$ | $(+, +)$ | Both positive (Same parity) | $(3, 4)$ |
| **Quadrant II** | $x < 0$ | $y > 0$ | $(-, +)$ | Opposite signs | $(-5, 2)$ |
| **Quadrant III** | $x < 0$ | $y < 0$ | $(-, -)$ | Both negative (Same parity) | $(-3, -4)$ |
| **Quadrant IV** | $x > 0$ | $y < 0$ | $(+, -)$ | Opposite signs | $(5, -2)$ |

> [!IMPORTANT] The Quadrant Parity Rule (Crucial Concept from Lecture)
> * **Odd Quadrants (I and III):** The $x$ and $y$ coordinates share the **same sign** ($x \cdot y > 0$).
> * **Even Quadrants (II and IV):** The $x$ and $y$ coordinates have **opposite signs** ($x \cdot y < 0$).

---

### 4. Points on the Coordinate Axes (Boundary Cases)
Points that lie directly on the axes do **not belong to any quadrant**:
* **Points on the $X$-axis:** The vertical displacement is zero. Every point on the $X$-axis has the form:
  $$(x, 0)$$
  *Example:* $(5, 0)$ lies on the positive $X$-axis; $(-4, 0)$ lies on the negative $X$-axis.
* **Points on the $Y$-axis:** The horizontal displacement is zero. Every point on the $Y$-axis has the form:
  $$(0, y)$$
  *Example:* $(0, 5)$ lies on the positive $Y$-axis; $(0, -3)$ lies on the negative $Y$-axis.
* **The Origin $(0, 0)$:** Lies simultaneously on both the $X$-axis and the $Y$-axis.

---

## W2_L13: Distance Formula: Derivation via Pythagoras & Applications

### 1. Distance of a Point from the Origin
Suppose we have a point $P(3, 4)$ on the Cartesian plane. What is its straight-line Euclidean distance from the origin $O(0, 0)$?

**Derivation:**
1. Drop a perpendicular line from $P(3, 4)$ to the $X$-axis, meeting the axis at point $Q(3, 0)$.
2. The segment $OQ$ lies on the $X$-axis and has length $|3 - 0| = 3$ units.
3. The segment $QP$ is vertical and has length $|4 - 0| = 4$ units.
4. Triangle $\triangle OQP$ is a right-angled triangle with the right angle at $Q$.
5. Applying the **Pythagorean Theorem**:
   $$OP^2 = OQ^2 + QP^2 = 3^2 + 4^2 = 9 + 16 = 25$$
   $$d(O, P) = OP = \sqrt{25} = 5 \text{ units}$$

**Generalization for any point $P(x, y)$:**
$$d(O, P) = \sqrt{x^2 + y^2}$$

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 700 280" width="700" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-dist-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.75"/>
    </marker>
  </defs>
  <!-- Left Panel: From Origin -->
  <rect x="8" y="8" width="332" height="264" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="174" y="30" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">(a) Distance from Origin O(0, 0)</text>
  <line x1="36" y1="222" x2="316" y2="222" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-dist-arr)"/>
  <line x1="65" y1="248" x2="65" y2="48" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-dist-arr)"/>
  <text x="322" y="226" fill="currentColor" font-size="12" font-weight="600">X</text>
  <text x="65" y="42" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Y</text>
  <polygon points="65,222 238,222 238,84" fill="#38bdf8" fill-opacity="0.13"/>
  <path d="M 226 222 L 226 210 L 238 210" fill="none" stroke="currentColor" stroke-opacity="0.65" stroke-width="1.4"/>
  <line x1="65" y1="222" x2="238" y2="222" stroke="#38bdf8" stroke-width="2.2"/>
  <line x1="238" y1="222" x2="238" y2="84" stroke="#34d399" stroke-width="2.2"/>
  <line x1="65" y1="222" x2="238" y2="84" stroke="#fbbf24" stroke-width="2.6"/>
  <circle cx="65" cy="222" r="4" fill="currentColor"/>
  <circle cx="238" cy="222" r="3.5" fill="#38bdf8"/>
  <circle cx="238" cy="84" r="4.5" fill="#fbbf24"/>
  <text x="56" y="240" fill="currentColor" font-size="11.5" text-anchor="middle">O(0, 0)</text>
  <text x="242" y="240" fill="#38bdf8" font-size="11.5" text-anchor="middle">Q(x, 0)</text>
  <text x="246" y="78" fill="#fbbf24" font-size="12" font-weight="700">P(x, y)</text>
  <text x="152" y="239" fill="#38bdf8" font-size="12" font-weight="600" text-anchor="middle">x</text>
  <text x="248" y="158" fill="#34d399" font-size="12" font-weight="600">y</text>
  <text x="136" y="138" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">d = √(x² + y²)</text>
  <!-- Right Panel: Between Two Arbitrary Points -->
  <rect x="358" y="8" width="334" height="264" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="525" y="30" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">(b) Distance Between P(x₁, y₁) &amp; R(x₂, y₂)</text>
  <line x1="382" y1="222" x2="668" y2="222" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-dist-arr)"/>
  <line x1="406" y1="248" x2="406" y2="48" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-dist-arr)"/>
  <text x="674" y="226" fill="currentColor" font-size="12" font-weight="600">X</text>
  <text x="406" y="42" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Y</text>
  <polygon points="454,174 616,174 616,74" fill="#34d399" fill-opacity="0.13"/>
  <line x1="454" y1="174" x2="454" y2="222" stroke="currentColor" stroke-opacity="0.3" stroke-dasharray="4,3"/>
  <line x1="616" y1="174" x2="616" y2="222" stroke="currentColor" stroke-opacity="0.3" stroke-dasharray="4,3"/>
  <path d="M 604 174 L 604 162 L 616 162" fill="none" stroke="currentColor" stroke-opacity="0.65" stroke-width="1.4"/>
  <line x1="454" y1="174" x2="616" y2="174" stroke="#38bdf8" stroke-width="2.2"/>
  <line x1="616" y1="174" x2="616" y2="74" stroke="#34d399" stroke-width="2.2"/>
  <line x1="454" y1="174" x2="616" y2="74" stroke="#fbbf24" stroke-width="2.6"/>
  <circle cx="454" cy="174" r="4.5" fill="#fbbf24"/>
  <circle cx="616" cy="174" r="3.5" fill="#38bdf8"/>
  <circle cx="616" cy="74" r="4.5" fill="#fbbf24"/>
  <text x="444" y="166" fill="#fbbf24" font-size="11.5" font-weight="700" text-anchor="end">P(x₁, y₁)</text>
  <text x="622" y="185" fill="#38bdf8" font-size="11">Q(x₂, y₁)</text>
  <text x="620" y="67" fill="#fbbf24" font-size="11.5" font-weight="700">R(x₂, y₂)</text>
  <text x="454" y="238" fill="currentColor" opacity="0.7" font-size="10.5" text-anchor="middle">x₁</text>
  <text x="616" y="238" fill="currentColor" opacity="0.7" font-size="10.5" text-anchor="middle">x₂</text>
  <text x="535" y="191" fill="#38bdf8" font-size="11.5" font-weight="600" text-anchor="middle">|x₂ − x₁|</text>
  <text x="625" y="128" fill="#34d399" font-size="11.5" font-weight="600">|y₂ − y₁|</text>
  <text x="520" y="110" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">d</text>
</svg>
</div>

---

### 2. Distance Between Any Two Arbitrary Points in the Plane
Let $P(x_1, y_1)$ and $R(x_2, y_2)$ be any two distinct points in the plane.

**Step-by-Step Derivation:**
1. Drop a vertical line from $R(x_2, y_2)$ parallel to the $Y$-axis.
2. Drop a horizontal line from $P(x_1, y_1)$ parallel to the $X$-axis.
3. These two auxiliary lines intersect at point $Q(x_2, y_1)$, forming a right-angled triangle $\triangle PQR$ with the right angle at $Q$.
4. Determine the lengths of the legs:
   * Horizontal leg $PQ = |x_2 - x_1|$ (change in horizontal position $\Delta x$).
   * Vertical leg $QR = |y_2 - y_1|$ (change in vertical position $\Delta y$).
5. By the Pythagorean Theorem:
   $$PR^2 = PQ^2 + QR^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2$$
6. Taking the principal (positive) square root:

$$\boxed{d(P, R) = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}}$$

> [!TIP]
> **Key Properties of Euclidean Distance:**
> 1. **Non-negativity:** $d(P, R) \ge 0$, and $d(P, R) = 0 \iff P = R$.
> 2. **Symmetry:** Because $(x_2 - x_1)^2 = (x_1 - x_2)^2$, the order in which you pick the points does not matter: $d(P, R) = d(R, P)$.
> 3. **Triangle Inequality:** For any three points $P, Q, R$: $d(P, R) \le d(P, Q) + d(Q, R)$.

---

### 3. Worked Examples from Lecture
* **Example 1 (Horizontal Distance):** Find the distance between $P(-1, 2)$ and $R(5, 2)$.
  * Both points have identical $y$-coordinates ($y_1 = y_2 = 2$).
  * $d = \sqrt{(5 - (-1))^2 + (2 - 2)^2} = \sqrt{6^2 + 0} = |5 - (-1)| = 6 \text{ units}$.
* **Example 2 (Two Arbitrary Points):** Find the distance between $P(-1, 2)$ and $R(5, 6)$.
  * Here, $x_1 = -1, y_1 = 2$ and $x_2 = 5, y_2 = 6$.
  * Auxiliary right angle point $Q = (x_2, y_1) = (5, 2)$.
  * Horizontal side $PQ = 5 - (-1) = 6$.
  * Vertical side $QR = 6 - 2 = 4$.
  * $d = \sqrt{6^2 + 4^2} = \sqrt{36 + 16} = \sqrt{52} = \sqrt{4 \times 13} = 2\sqrt{13} \approx 7.21 \text{ units}$.

---

## W2_L14: Section Formula: Internal & External Division of Line Segments

### 1. The Core Geometric Problem
Suppose two distinct points $A(x_1, y_1)$ and $B(x_2, y_2)$ form a line segment $AB$. A third point $P(x, y)$ lies on the segment $AB$ and divides it into two segments $AP$ and $PB$ such that the ratio of their lengths is $m : n$:
$$\frac{AP}{PB} = \frac{m}{n}$$
Our objective is to compute the exact coordinates $(x, y)$ of $P$ using only $(x_1, y_1), (x_2, y_2), m,$ and $n$.

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 620 315" width="620" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-sec-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.75"/>
    </marker>
  </defs>
  <!-- Axes -->
  <line x1="45" y1="260" x2="575" y2="260" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w2-sec-arr)"/>
  <line x1="70" y1="285" x2="70" y2="24" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w2-sec-arr)"/>
  <text x="585" y="264" fill="currentColor" font-size="13" font-weight="700">X</text>
  <text x="70" y="16" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">Y</text>
  <!-- Similar Right Triangles -->
  <polygon points="140,210 320,210 320,135" fill="#38bdf8" fill-opacity="0.14"/>
  <polygon points="320,135 464,135 464,75" fill="#34d399" fill-opacity="0.14"/>
  <!-- Right angle boxes -->
  <path d="M 308 210 L 308 198 L 320 198" fill="none" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.4"/>
  <path d="M 452 135 L 452 123 L 464 123" fill="none" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.4"/>
  <!-- Equal angle arcs at A and P -->
  <path d="M 170 210 A 30 30 0 0 0 167.7 198.5" fill="none" stroke="#fbbf24" stroke-width="1.8"/>
  <path d="M 350 135 A 30 30 0 0 0 347.7 123.5" fill="none" stroke="#fbbf24" stroke-width="1.8"/>
  <!-- Vertical drop lines to X-axis -->
  <line x1="140" y1="210" x2="140" y2="260" stroke="currentColor" stroke-opacity="0.32" stroke-dasharray="4,3"/>
  <line x1="320" y1="210" x2="320" y2="260" stroke="currentColor" stroke-opacity="0.32" stroke-dasharray="4,3"/>
  <line x1="464" y1="135" x2="464" y2="260" stroke="currentColor" stroke-opacity="0.32" stroke-dasharray="4,3"/>
  <!-- Triangle legs & main segment AB -->
  <line x1="140" y1="210" x2="320" y2="210" stroke="#38bdf8" stroke-width="2"/>
  <line x1="320" y1="210" x2="320" y2="135" stroke="#38bdf8" stroke-width="2"/>
  <line x1="320" y1="135" x2="464" y2="135" stroke="#34d399" stroke-width="2"/>
  <line x1="464" y1="135" x2="464" y2="75" stroke="#34d399" stroke-width="2"/>
  <line x1="140" y1="210" x2="320" y2="135" stroke="#fbbf24" stroke-width="2.8"/>
  <line x1="320" y1="135" x2="464" y2="75" stroke="#a78bfa" stroke-width="2.8"/>
  <!-- Points -->
  <circle cx="140" cy="210" r="4.5" fill="#38bdf8"/>
  <circle cx="320" cy="135" r="5" fill="#fbbf24" stroke="var(--background-primary, #1e1e2e)" stroke-width="1.5"/>
  <circle cx="464" cy="75" r="4.5" fill="#34d399"/>
  <circle cx="320" cy="210" r="3" fill="#38bdf8"/>
  <circle cx="464" cy="135" r="3" fill="#34d399"/>
  <!-- Labels -->
  <text x="128" y="205" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="end">A(x₁, y₁)</text>
  <text x="308" y="122" fill="#fbbf24" font-size="12.5" font-weight="700" text-anchor="end">P(x, y)</text>
  <text x="472" y="70" fill="#34d399" font-size="12" font-weight="700">B(x₂, y₂)</text>
  <text x="328" y="222" fill="#38bdf8" font-size="11.5">Q(x, y₁)</text>
  <text x="472" y="140" fill="#34d399" font-size="11.5">R(x₂, y)</text>
  <text x="220" y="160" fill="#fbbf24" font-size="13" font-weight="700">m</text>
  <text x="385" y="94" fill="#a78bfa" font-size="13" font-weight="700">n</text>
  <text x="230" y="227" fill="#38bdf8" font-size="11.5" text-anchor="middle">x − x₁</text>
  <text x="392" y="152" fill="#34d399" font-size="11.5" text-anchor="middle">x₂ − x</text>
  <text x="328" y="176" fill="#38bdf8" font-size="11.5">y − y₁</text>
  <text x="472" y="109" fill="#34d399" font-size="11.5">y₂ − y</text>
  <text x="140" y="278" fill="currentColor" opacity="0.75" font-size="11.5" text-anchor="middle">x₁</text>
  <text x="320" y="278" fill="#fbbf24" font-size="11.5" font-weight="600" text-anchor="middle">x</text>
  <text x="464" y="278" fill="currentColor" opacity="0.75" font-size="11.5" text-anchor="middle">x₂</text>
  <text x="530" y="210" fill="currentColor" opacity="0.7" font-size="11.5">△AQP ~ △PRB</text>
</svg>
</div>

---

### 2. Complete Derivation Using Similar Triangles
1. Construct two right-angled triangles:
   * Drop a horizontal line from $A(x_1, y_1)$ and a vertical line from $P(x, y)$, meeting at $Q(x, y_1)$.
   * Drop a horizontal line from $P(x, y)$ and a vertical line from $B(x_2, y_2)$, meeting at $R(x_2, y)$.
2. Calculate the sides of $\triangle AQP$ and $\triangle PRB$:
   * $AQ = x - x_1$, $\quad QP = y - y_1$
   * $PR = x_2 - x$, $\quad RB = y_2 - y$
3. **Similarity Analysis:**
   * $\angle AQP = \angle PRB = 90^\circ$ (both are right angles).
   * $\angle PAQ = \angle BPR$ (corresponding angles since horizontal lines $AQ \parallel PR$).
   * By the **AAA (Angle-Angle-Angle) Similarity Criterion**:
     $$\triangle AQP \sim \triangle PRB$$
4. Since the triangles are similar, the ratios of corresponding sides are equal:
   $$\frac{AP}{PB} = \frac{AQ}{PR} = \frac{QP}{RB}$$
5. **Solving for the $x$-coordinate:**
   $$\frac{m}{n} = \frac{x - x_1}{x_2 - x}$$
   $$m(x_2 - x) = n(x - x_1)$$
   $$mx_2 - mx = nx - nx_1$$
   $$mx + nx = mx_2 + nx_1$$
   $$(m + n)x = mx_2 + nx_1 \implies \boxed{x = \frac{mx_2 + nx_1}{m + n}}$$
6. **Solving for the $y$-coordinate:**
   $$\frac{m}{n} = \frac{y - y_1}{y_2 - y}$$
   $$m(y_2 - y) = n(y - y_1)$$
   $$my_2 - my = ny - ny_1$$
   $$(m + n)y = my_2 + ny_1 \implies \boxed{y = \frac{my_2 + ny_1}{m + n}}$$

---

### 3. The Section Formula (Internal Division)
$$\boxed{P(x, y) = \left( \frac{mx_2 + nx_1}{m + n}, \; \frac{my_2 + ny_1}{m + n} \right)}$$

> [!IMPORTANT]
> **Memory Trick (Cross-Multiplication Rule):**
> * Multiply ratio $m$ (distance from $A$) by the coordinates of the **opposite point** $B(x_2, y_2)$.
> * Multiply ratio $n$ (distance from $B$) by the coordinates of the **opposite point** $A(x_1, y_1)$.
> * Divide the sum by $(m + n)$.

---

### 4. The Midpoint Formula (Special Case: $m : n = 1 : 1$)
When point $P$ is the exact midpoint $M$ of segment $AB$, the ratio is $1 : 1$ ($m = 1, n = 1$):
$$\boxed{M = \left( \frac{x_1 + x_2}{2}, \; \frac{y_1 + y_2}{2} \right)}$$
The midpoint is simply the **arithmetic average** of the respective coordinates.

---

### 5. External Division
If a point $P$ lies on the line extension outside segment $AB$ such that $\frac{AP}{PB} = \frac{m}{n}$ ($m \ne n$):
$$\boxed{P(x, y) = \left( \frac{mx_2 - nx_1}{m - n}, \; \frac{my_2 - ny_1}{m - n} \right)}$$
*(In internal division, $n$ is positive; in external division, $n$ is replaced by $-n$).*

---

## W2_L15: Area of a Triangle in Coordinate Geometry & Collinearity

### 1. Problem Formulation
Given three points $A(x_1, y_1)$, $B(x_2, y_2)$, and $C(x_3, y_3)$ in the coordinate plane. If they do not lie on a single straight line, they form a triangle $\triangle ABC$. How can we compute the exact area without measuring perpendicular heights with physical instruments?

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 640 315" width="640" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-tri-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.75"/>
    </marker>
  </defs>
  <!-- Axes -->
  <line x1="45" y1="252" x2="575" y2="252" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w2-tri-arr)"/>
  <line x1="75" y1="280" x2="75" y2="24" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w2-tri-arr)"/>
  <text x="584" y="256" fill="currentColor" font-size="13" font-weight="700">X</text>
  <text x="75" y="16" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">Y</text>
  <!-- Trapezoid ABED (+) -->
  <polygon points="155,142 295,62 295,252 155,252" fill="#38bdf8" fill-opacity="0.14"/>
  <!-- Trapezoid BEFC (+) -->
  <polygon points="295,62 465,172 465,252 295,252" fill="#34d399" fill-opacity="0.14"/>
  <!-- Subtracted Trapezoid ADFC (-) -->
  <polygon points="155,142 465,172 465,252 155,252" fill="#f87171" fill-opacity="0.16" stroke="#f87171" stroke-opacity="0.45" stroke-dasharray="4,3"/>
  <!-- Perpendiculars to X-axis -->
  <line x1="155" y1="142" x2="155" y2="252" stroke="currentColor" stroke-opacity="0.45" stroke-dasharray="4,3" stroke-width="1.4"/>
  <line x1="295" y1="62" x2="295" y2="252" stroke="currentColor" stroke-opacity="0.45" stroke-dasharray="4,3" stroke-width="1.4"/>
  <line x1="465" y1="172" x2="465" y2="252" stroke="currentColor" stroke-opacity="0.45" stroke-dasharray="4,3" stroke-width="1.4"/>
  <!-- Triangle ABC -->
  <polygon points="155,142 295,62 465,172" fill="none" stroke="#fbbf24" stroke-width="2.6" stroke-linejoin="round"/>
  <!-- Vertices -->
  <circle cx="155" cy="142" r="4.5" fill="#fbbf24"/>
  <circle cx="295" cy="62" r="4.5" fill="#fbbf24"/>
  <circle cx="465" cy="172" r="4.5" fill="#fbbf24"/>
  <circle cx="155" cy="252" r="3" fill="currentColor" opacity="0.7"/>
  <circle cx="295" cy="252" r="3" fill="currentColor" opacity="0.7"/>
  <circle cx="465" cy="252" r="3" fill="currentColor" opacity="0.7"/>
  <!-- Labels -->
  <text x="145" y="136" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="end">A(x₁, y₁)</text>
  <text x="295" y="48" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">B(x₂, y₂)</text>
  <text x="475" y="169" fill="#fbbf24" font-size="12" font-weight="700">C(x₃, y₃)</text>
  <text x="155" y="270" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">D(x₁, 0)</text>
  <text x="295" y="270" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">E(x₂, 0)</text>
  <text x="465" y="270" fill="currentColor" font-size="11" font-weight="600" text-anchor="middle">F(x₃, 0)</text>
  <text x="225" y="132" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="middle">+ ABED</text>
  <text x="380" y="138" fill="#34d399" font-size="11" font-weight="600" text-anchor="middle">+ BEFC</text>
  <text x="310" y="218" fill="#f87171" font-size="11.5" font-weight="600" text-anchor="middle">− ADFC (subtracted)</text>
  <!-- Legend -->
  <rect x="442" y="24" width="178" height="66" rx="8" fill="currentColor" fill-opacity="0.04" stroke="currentColor" stroke-opacity="0.16"/>
  <text x="454" y="43" fill="#fbbf24" font-size="11.5" font-weight="700">Area(△ABC) =</text>
  <text x="454" y="61" fill="#38bdf8" font-size="11">  Area(ABED) + <tspan fill="#34d399">Area(BEFC)</tspan></text>
  <text x="454" y="78" fill="#f87171" font-size="11">  − Area(ADFC)</text>
</svg>
</div>

---

### 2. Derivation Using Coordinate Trapezoids
1. Drop perpendiculars from vertices $A, B, C$ down to the $X$-axis, meeting at points $D(x_1, 0)$, $E(x_2, 0)$, and $F(x_3, 0)$ respectively.
2. This partitions the region under the triangle into three trapezoids:
   * Trapezoid $ABED$ (formed by vertical parallel sides $AD$ and $BE$)
   * Trapezoid $BEFC$ (formed by vertical parallel sides $BE$ and $CF$)
   * Trapezoid $ADFC$ (formed by vertical parallel sides $AD$ and $CF$)
3. Recall that the area of a trapezoid with parallel sides $h_1, h_2$ and width $w$ is:
   $$\text{Area} = \frac{1}{2}(h_1 + h_2) \cdot w$$
4. Geometrically, the area of $\triangle ABC$ is:
   $$\text{Area}(\triangle ABC) = \text{Area}(\text{Trapezoid } ABED) + \text{Area}(\text{Trapezoid } BEFC) - \text{Area}(\text{Trapezoid } ADFC)$$
5. Express each area algebraically:
   * $\text{Area}(ABED) = \frac{1}{2}(y_1 + y_2)(x_2 - x_1)$
   * $\text{Area}(BEFC) = \frac{1}{2}(y_2 + y_3)(x_3 - x_2)$
   * $\text{Area}(ADFC) = \frac{1}{2}(y_1 + y_3)(x_3 - x_1)$
6. Expanding, combining like terms, and factoring:
   $$\text{Area} = \frac{1}{2} \Big[ x_1(y_2 - y_3) + x_2(y_3 - y_1) + x_3(y_1 - y_2) \Big]$$
7. Because coordinates can yield a negative value depending on whether the vertices are ordered clockwise or counter-clockwise, and area is physically non-negative, we take the absolute value:

$$\boxed{\text{Area}(\triangle ABC) = \frac{1}{2} \Big| x_1(y_2 - y_3) + x_2(y_3 - y_1) + x_3(y_1 - y_2) \Big|}$$

---

### 3. The Determinant Representation (Shoelace Formula)
In compact linear algebra notation, the area of $\triangle ABC$ is given by:
$$\text{Area} = \frac{1}{2} \left| \det \begin{pmatrix} x_1 & y_1 & 1 \\ x_2 & y_2 & 1 \\ x_3 & y_3 & 1 \end{pmatrix} \right|$$

> [!TIP] The Shoelace Mnemonic
> Write vertices in order and loop back to the start:
> $$\begin{matrix} x_1 & y_1 \\ x_2 & y_2 \\ x_3 & y_3 \\ x_1 & y_1 \end{matrix} \implies \text{Area} = \frac{1}{2} \Big| (x_1 y_2 + x_2 y_3 + x_3 y_1) - (y_1 x_2 + y_2 x_3 + y_3 x_1) \Big|$$

---

### 4. Condition for Collinearity of Three Points
Three points $A(x_1, y_1), B(x_2, y_2),$ and $C(x_3, y_3)$ lie on the **same straight line** (collinear) if and only if the triangle formed by them has **zero area**:

$$\boxed{A, B, C \text{ are collinear} \iff x_1(y_2 - y_3) + x_2(y_3 - y_1) + x_3(y_1 - y_2) = 0}$$

---

## W2_L16: Slope of a Line: Rise over Run & Angle of Inclination

### 1. Intuition: What is Slope?
Two points uniquely determine a straight line. But how can we quantify its steepness and direction?
* If you walk up a hill, the steepness is the ratio of how much you go up (**rise**) compared to how much you go forward (**run**).
* In coordinate geometry, the steepness of a non-vertical line is called its **Slope** (denoted by $m$).

$$\boxed{m = \frac{\text{Rise}}{\text{Run}} = \frac{\Delta y}{\Delta x} = \frac{y_2 - y_1}{x_2 - x_1} \quad (x_1 \ne x_2)}$$

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 600 280" width="600" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-slp-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.75"/>
    </marker>
  </defs>
  <!-- Axes -->
  <line x1="40" y1="226" x2="555" y2="226" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w2-slp-arr)"/>
  <line x1="76" y1="258" x2="76" y2="20" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w2-slp-arr)"/>
  <text x="564" y="230" fill="currentColor" font-size="13" font-weight="700">X</text>
  <text x="76" y="14" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">Y</text>
  <!-- Rise-Run Triangle -->
  <polygon points="220,181 440,181 440,71" fill="#38bdf8" fill-opacity="0.12"/>
  <path d="M 428 181 L 428 169 L 440 169" fill="none" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.4"/>
  <!-- Line through (130, 226), (220, 181), (440, 71) -->
  <line x1="90" y1="246" x2="510" y2="36" stroke="#fbbf24" stroke-width="2.6"/>
  <!-- Angle arcs θ -->
  <path d="M 164 226 A 34 34 0 0 0 160.4 210.8" fill="none" stroke="#a78bfa" stroke-width="2"/>
  <path d="M 254 181 A 34 34 0 0 0 250.4 165.8" fill="none" stroke="#a78bfa" stroke-width="2"/>
  <!-- Run & Rise legs -->
  <line x1="220" y1="181" x2="440" y2="181" stroke="#38bdf8" stroke-width="2.2"/>
  <line x1="440" y1="181" x2="440" y2="71" stroke="#34d399" stroke-width="2.2"/>
  <!-- Points -->
  <circle cx="220" cy="181" r="4.5" fill="#fbbf24"/>
  <circle cx="440" cy="71" r="4.5" fill="#fbbf24"/>
  <circle cx="440" cy="181" r="3" fill="#38bdf8"/>
  <!-- Labels -->
  <text x="208" y="174" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="end">(x₁, y₁)</text>
  <text x="448" y="66" fill="#fbbf24" font-size="12" font-weight="700">(x₂, y₂)</text>
  <text x="448" y="191" fill="#38bdf8" font-size="11">(x₂, y₁)</text>
  <text x="172" y="219" fill="#a78bfa" font-size="13" font-weight="700">θ</text>
  <text x="262" y="174" fill="#a78bfa" font-size="13" font-weight="700">θ</text>
  <text x="330" y="200" fill="#38bdf8" font-size="12" font-weight="600" text-anchor="middle">Run = Δx = x₂ − x₁</text>
  <text x="450" y="130" fill="#34d399" font-size="12" font-weight="600">Rise = Δy = y₂ − y₁</text>
</svg>
</div>

---

### 2. Angle of Inclination ($\theta$)
* **Definition:** The angle $\theta$ that a straight line makes with the **positive direction of the $X$-axis**, measured in the **counter-clockwise direction**.
* **Valid Domain of Inclination:**
  $$0^\circ \le \theta < 180^\circ \quad (\text{or } 0 \le \theta < \pi)$$
* **Trigonometric Connection:**
  In the right-angled triangle formed by the rise and run:
  $$\tan \theta = \frac{\text{Opposite}}{\text{Adjacent}} = \frac{y_2 - y_1}{x_2 - x_1}$$
  $$\boxed{m = \tan \theta}$$

---

### 3. The Four Geometric Behaviors of Slope

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 720 195" width="720" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <!-- Panel 1: Horizontal -->
  <rect x="6" y="6" width="168" height="183" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <line x1="24" y1="108" x2="156" y2="108" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.3"/>
  <line x1="90" y1="138" x2="90" y2="34" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.3"/>
  <line x1="28" y1="74" x2="152" y2="74" stroke="#38bdf8" stroke-width="2.6"/>
  <text x="90" y="156" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">Horizontal (θ = 0°)</text>
  <text x="90" y="175" fill="currentColor" opacity="0.85" font-size="11" text-anchor="middle">Slope m = 0</text>
  <!-- Panel 2: Acute (m > 0) -->
  <rect x="186" y="6" width="168" height="183" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <line x1="204" y1="108" x2="336" y2="108" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.3"/>
  <line x1="270" y1="138" x2="270" y2="34" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.3"/>
  <line x1="220" y1="132" x2="328" y2="38" stroke="#34d399" stroke-width="2.6"/>
  <path d="M 272 108 A 24 24 0 0 0 266 92.3" fill="none" stroke="#a78bfa" stroke-width="1.8"/>
  <text x="278" y="99" fill="#a78bfa" font-size="11" font-weight="700">θ</text>
  <text x="270" y="156" fill="#34d399" font-size="12" font-weight="700" text-anchor="middle">Acute (0° &lt; θ &lt; 90°)</text>
  <text x="270" y="175" fill="currentColor" opacity="0.85" font-size="11" text-anchor="middle">Positive Slope (m &gt; 0)</text>
  <!-- Panel 3: Vertical (Undefined) -->
  <rect x="366" y="6" width="168" height="183" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <line x1="384" y1="108" x2="516" y2="108" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.3"/>
  <line x1="450" y1="138" x2="450" y2="34" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.3"/>
  <line x1="484" y1="36" x2="484" y2="136" stroke="#f87171" stroke-width="2.6"/>
  <path d="M 484 98 L 494 98 L 494 108" fill="none" stroke="#a78bfa" stroke-width="1.6"/>
  <text x="450" y="156" fill="#f87171" font-size="12" font-weight="700" text-anchor="middle">Vertical (θ = 90°)</text>
  <text x="450" y="175" fill="currentColor" opacity="0.85" font-size="11" text-anchor="middle">Slope UNDEFINED</text>
  <!-- Panel 4: Obtuse (m < 0) -->
  <rect x="546" y="6" width="168" height="183" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <line x1="564" y1="108" x2="696" y2="108" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.3"/>
  <line x1="630" y1="138" x2="630" y2="34" stroke="currentColor" stroke-opacity="0.55" stroke-width="1.3"/>
  <line x1="580" y1="42" x2="684" y2="134" stroke="#fbbf24" stroke-width="2.6"/>
  <path d="M 677 108 A 22 22 0 0 0 638.5 93.4" fill="none" stroke="#a78bfa" stroke-width="1.8"/>
  <text x="668" y="88" fill="#a78bfa" font-size="11" font-weight="700">θ</text>
  <text x="630" y="156" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">Obtuse (90° &lt; θ &lt; 180°)</text>
  <text x="630" y="175" fill="currentColor" opacity="0.85" font-size="11" text-anchor="middle">Negative Slope (m &lt; 0)</text>
</svg>
</div>

1. **Horizontal Line ($\theta = 0^\circ$):**
   * The line is parallel to the $X$-axis; $y$ does not change ($\Delta y = 0$).
   * $m = \tan 0^\circ = \mathbf{0}$.
2. **Acute Inclination ($0^\circ < \theta < 90^\circ$):**
   * The line slants upward from left to right.
   * $\tan \theta > 0 \implies \mathbf{m > 0}$ (Positive slope $\to$ **increasing function**).
3. **Vertical Line ($\theta = 90^\circ$):**
   * The line is parallel to the $Y$-axis; $x$ does not change ($\Delta x = 0$).
   * $m = \tan 90^\circ = \frac{\Delta y}{0} \implies \mathbf{\text{UNDEFINED}}$ (Division by zero!).
4. **Obtuse Inclination ($90^\circ < \theta < 180^\circ$):**
   * The line slants downward from left to right.
   * By trigonometry: $\tan \theta = \tan(180^\circ - (180^\circ - \theta)) = -\tan(180^\circ - \theta) < 0$.
   * $\mathbf{m < 0}$ (Negative slope $\to$ **decreasing function**).

---

## W2_L17: Parallel & Perpendicular Lines: Slope Conditions & Intersection Angle

### 1. Does Slope Uniquely Identify a Line?
* **No!** Slope determines *direction* (angle), not *location*.
* Infinitely many parallel lines have the exact same slope. To uniquely fix a line in 2D space, you need **two independent pieces of information** (e.g., a slope and a point, or two distinct points).

---

### 2. Condition for Parallel Lines ($l_1 \parallel l_2$)
Two non-vertical lines $l_1$ and $l_2$ with slopes $m_1$ and $m_2$ are parallel if and only if their angles of inclination are identical:
$$\theta_1 = \theta_2 \implies \tan \theta_1 = \tan \theta_2$$

$$\boxed{l_1 \parallel l_2 \iff m_1 = m_2}$$

---

### 3. Condition for Perpendicular Lines ($l_1 \perp l_2$)
Let $l_1$ and $l_2$ be two non-vertical intersecting lines with inclinations $\alpha$ and $\beta$. If they are perpendicular ($90^\circ$ angle):

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 680 250" width="680" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-pp-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.75"/>
    </marker>
  </defs>
  <!-- Left Panel: Parallel Lines -->
  <rect x="8" y="8" width="322" height="234" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="169" y="30" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">Parallel Lines (l₁ ∥ l₂): m₁ = m₂</text>
  <line x1="28" y1="196" x2="306" y2="196" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-pp-arr)"/>
  <line x1="55" y1="222" x2="55" y2="48" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-pp-arr)"/>
  <text x="313" y="200" fill="currentColor" font-size="12" font-weight="600">X</text>
  <text x="55" y="42" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Y</text>
  <line x1="76" y1="216" x2="210" y2="56" stroke="#38bdf8" stroke-width="2.4"/>
  <line x1="146" y1="216" x2="280" y2="56" stroke="#34d399" stroke-width="2.4"/>
  <path d="M 118 196 A 25 25 0 0 0 109.1 176.8" fill="none" stroke="#38bdf8" stroke-width="1.8"/>
  <path d="M 188 196 A 25 25 0 0 0 179.1 176.8" fill="none" stroke="#34d399" stroke-width="1.8"/>
  <text x="124" y="186" fill="#38bdf8" font-size="12" font-weight="700">θ₁</text>
  <text x="194" y="186" fill="#34d399" font-size="12" font-weight="700">θ₂</text>
  <text x="214" y="64" fill="#38bdf8" font-size="12" font-weight="700">l₁</text>
  <text x="284" y="64" fill="#34d399" font-size="12" font-weight="700">l₂</text>
  <text x="169" y="226" fill="currentColor" opacity="0.8" font-size="11" text-anchor="middle">θ₁ = θ₂ ⟹ tan θ₁ = tan θ₂</text>
  <!-- Right Panel: Perpendicular Lines -->
  <rect x="348" y="8" width="324" height="234" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="510" y="30" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">Perpendicular Lines (l₁ ⊥ l₂): m₁·m₂ = −1</text>
  <line x1="368" y1="196" x2="646" y2="196" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-pp-arr)"/>
  <line x1="395" y1="222" x2="395" y2="48" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-pp-arr)"/>
  <text x="653" y="200" fill="currentColor" font-size="12" font-weight="600">X</text>
  <text x="395" y="42" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Y</text>
  <!-- Intersection at (520, 126). l1 passes through (426, 196) and (520, 126) [dx=94, dy=-70, slope ~ -0.745]; perp l2 has dx=70, dy=94 -> (520+70, 126+94)=(590,220) & (450, 32) -->
  <!-- Wait let's make l1 go through (426, 196) -> (520, 126) -> (600, 66) and l2 go through (460, 46) -> (520, 126) -> (572.5, 196) -->
  <line x1="406" y1="211" x2="608" y2="60" stroke="#38bdf8" stroke-width="2.4"/>
  <line x1="454" y1="38" x2="588" y2="216" stroke="#fbbf24" stroke-width="2.4"/>
  <!-- 90 deg right angle square at (520, 126) -->
  <path d="M 510.4 133.2 L 503.2 123.6 L 512.8 116.4" fill="none" stroke="#a78bfa" stroke-width="1.8"/>
  <!-- Angle alpha at (426, 196) and beta = alpha + 90 at (572.5, 196) -->
  <path d="M 454 196 A 28 28 0 0 0 448.4 179.2" fill="none" stroke="#38bdf8" stroke-width="1.8"/>
  <path d="M 598 196 A 25 25 0 0 0 557.5 176" fill="none" stroke="#fbbf24" stroke-width="1.8"/>
  <text x="462" y="186" fill="#38bdf8" font-size="12" font-weight="700">α</text>
  <text x="582" y="172" fill="#fbbf24" font-size="11.5" font-weight="700">β = α + 90°</text>
  <text x="614" y="64" fill="#38bdf8" font-size="12" font-weight="700">l₁</text>
  <text x="444" y="50" fill="#fbbf24" font-size="12" font-weight="700">l₂</text>
  <text x="522" y="108" fill="#a78bfa" font-size="11" font-weight="700" text-anchor="middle">90°</text>
</svg>
</div>

**Proof:**
1. By the exterior angle theorem of a triangle:
   $$\beta = \alpha + 90^\circ$$
2. Taking the tangent on both sides:
   $$m_2 = \tan \beta = \tan(90^\circ + \alpha)$$
3. Using the trigonometric co-function identity $\tan(90^\circ + \alpha) = -\cot \alpha = -\frac{1}{\tan \alpha}$:
   $$m_2 = -\frac{1}{m_1}$$
4. Multiplying both sides by $m_1$:

$$\boxed{l_1 \perp l_2 \iff m_1 \cdot m_2 = -1 \quad \left(\text{or } m_2 = -\frac{1}{m_1}\right)}$$

> [!NOTE]
> The slope of a perpendicular line is the **negative reciprocal** of the original line's slope.  
> *Exception:* A horizontal line ($m = 0$) and a vertical line ($m = \text{undefined}$) are perpendicular, but their slopes cannot be multiplied to equal $-1$ because $0 \times \text{undefined}$ is indeterminate.

---

### 4. Acute Angle Between Two Intersecting Lines
If two non-vertical lines $l_1$ and $l_2$ intersect with slopes $m_1$ and $m_2$ ($1 + m_1 m_2 \ne 0$):
* From the triangle exterior angle theorem: $\theta_2 = \theta_1 + \theta \implies \theta = \theta_2 - \theta_1$.
* By the tangent subtraction formula:
  $$\tan \theta = \tan(\theta_2 - \theta_1) = \frac{\tan \theta_2 - \tan \theta_1}{1 + \tan \theta_1 \tan \theta_2} = \frac{m_2 - m_1}{1 + m_1 m_2}$$
* Since intersecting lines form two supplementary pairs of angles (one acute and one obtuse), the **acute angle $\theta$** is guaranteed by the absolute value:

$$\boxed{\tan \theta = \left| \frac{m_2 - m_1}{1 + m_1 m_2} \right|}$$

---

## W2_L18: Representation of a Line 1: Point-Slope & Two-Point Forms

### 1. Horizontal and Vertical Lines
* **Horizontal line** passing through $(x_0, y_0)$:
  * Since $y$ never changes, every point has $y$-coordinate equal to $y_0$.
  * Slope $m = 0$.
  * Equation: $\boxed{y = y_0}$
* **Vertical line** passing through $(x_0, y_0)$:
  * Since $x$ never changes, every point has $x$-coordinate equal to $x_0$.
  * Slope $m$ is undefined.
  * Equation: $\boxed{x = x_0}$

*Lecture Example:* Find equations of lines parallel to the coordinate axes passing through $(5, 7)$:
* Line parallel to $X$-axis (horizontal): $y = 7$.
* Line parallel to $Y$-axis (vertical): $x = 5$.

---

### 2. Point-Slope Form
Suppose a non-vertical line passes through a known fixed point $P_1(x_1, y_1)$ and has a known slope $m$.
* Let $P(x, y)$ be any arbitrary point on this line.
* By definition of slope:
  $$m = \frac{y - y_1}{x - x_1}$$
* Multiplying by $(x - x_1)$:

$$\boxed{y - y_1 = m(x - x_1)}$$

*Lecture Example:* Find the equation of the line passing through $(5, 6)$ with slope $m = -2$:
$$y - 6 = -2(x - 5)$$
$$y - 6 = -2x + 10 \implies y = 16 - 2x \implies 2x + y = 16$$

---

### 3. Two-Point Form
Suppose a line passes through two distinct points $P_1(x_1, y_1)$ and $P_2(x_2, y_2)$ where $x_1 \ne x_2$.
1. First, calculate the unique slope:
   $$m = \frac{y_2 - y_1}{x_2 - x_1}$$
2. Substitute this slope into the Point-Slope form using point $P_1$:

$$\boxed{y - y_1 = \left( \frac{y_2 - y_1}{x_2 - x_1} \right) (x - x_1) \quad \text{or} \quad \frac{y - y_1}{y_2 - y_1} = \frac{x - x_1}{x_2 - x_1}}$$

---

## W2_L19: Representation of a Line 2: Slope-Intercept & Intercept Forms

### 1. What is an Intercept?
* **$y$-intercept ($c$):** The value of $y$ where the line crosses the $Y$-axis (point $(0, c)$).
* **$x$-intercept ($d$ or $a$):** The value of $x$ where the line crosses the $X$-axis (point $(d, 0)$).

---

### 2. Slope-Intercept Form (with $y$-intercept $c$)
When a line has slope $m$ and crosses the $Y$-axis at $(0, c)$, we apply the point-slope form with point $(0, c)$:
$$y - c = m(x - 0) \implies \boxed{y = mx + c}$$

* **Special Case:** If the line passes through the origin $(0, 0)$, $c = 0$, so:
  $$y = mx$$

---

### 3. Slope-Intercept Form (with $x$-intercept $d$)
When a line has slope $m$ and crosses the $X$-axis at $(d, 0)$, we apply the point-slope form with point $(d, 0)$:
$$\boxed{y = m(x - d)}$$

*Lecture Example 1:* Find the line with slope $m = 1/2$ and $y$-intercept $c = -3/2$:
$$y = \frac{1}{2}x - \frac{3}{2} \implies 2y = x - 3 \implies x - 2y - 3 = 0$$
*(Notice: Setting $y = 0 \implies x = 3$, so its $x$-intercept is $3$).*

*Lecture Example 2:* Find the line with slope $m = 1/2$ and $x$-intercept $d = 4$:
$$y = \frac{1}{2}(x - 4) \implies 2y = x - 4 \implies x - 2y - 4 = 0$$

---

### 4. Two-Intercept Form ($\frac{x}{a} + \frac{y}{b} = 1$)
Suppose a line makes non-zero intercepts:
* $x$-intercept $= a \implies \text{passes through } (a, 0)$
* $y$-intercept $= b \implies \text{passes through } (0, b)$

**Derivation using Two-Point Form:**
$$\frac{y - 0}{b - 0} = \frac{x - a}{0 - a} \implies \frac{y}{b} = \frac{x - a}{-a} = -\frac{x}{a} + 1$$
Adding $\frac{x}{a}$ to both sides:

$$\boxed{\frac{x}{a} + \frac{y}{b} = 1}$$

*Lecture Example:* Find the line with $x$-intercept $a = -3$ and $y$-intercept $b = 3$:
$$\frac{x}{-3} + \frac{y}{3} = 1 \implies -x + y = 3 \implies y = x + 3$$

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 520 230" width="520" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-int-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.75"/>
    </marker>
  </defs>
  <line x1="40" y1="178" x2="465" y2="178" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w2-int-arr)"/>
  <line x1="115" y1="210" x2="115" y2="20" stroke="currentColor" stroke-opacity="0.75" stroke-width="1.6" marker-end="url(#w2-int-arr)"/>
  <text x="474" y="182" fill="currentColor" font-size="12.5" font-weight="700">X</text>
  <text x="115" y="14" fill="currentColor" font-size="12.5" font-weight="700" text-anchor="middle">Y</text>
  <polygon points="115,178 345,178 115,58" fill="#38bdf8" fill-opacity="0.14"/>
  <path d="M 115 166 L 127 166 L 127 178" fill="none" stroke="currentColor" stroke-opacity="0.6" stroke-width="1.4"/>
  <line x1="70" y1="34.5" x2="405" y2="209.3" stroke="#fbbf24" stroke-width="2.6"/>
  <circle cx="115" cy="58" r="4.5" fill="#34d399"/>
  <circle cx="345" cy="178" r="4.5" fill="#38bdf8"/>
  <text x="104" y="54" fill="#34d399" font-size="12" font-weight="700" text-anchor="end">(0, b)</text>
  <text x="345" y="196" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="middle">(a, 0)</text>
  <text x="104" y="195" fill="currentColor" opacity="0.8" font-size="11" text-anchor="end">O(0, 0)</text>
  <text x="202" y="142" fill="#38bdf8" font-size="12.5" font-weight="700" text-anchor="middle">Area = ½ |a · b|</text>
  <text x="278" y="82" fill="#fbbf24" font-size="12.5" font-weight="700">x/a + y/b = 1</text>
</svg>
</div>

> [!TIP]
> **Data Science / Geometric Application:**
> The area of the right-angled triangle formed by the line $\frac{x}{a} + \frac{y}{b} = 1$ with the coordinate axes is simply:
> $$\text{Area} = \frac{1}{2} |a \cdot b|$$

---

## Lec 19A: Rectangular Coordinate System & Elementary Applications

### 1. Geometric Shape Verification Using Distance Formula
A classic application of coordinate geometry is proving the geometric nature of polygons given only the coordinates of their vertices:

1. **Equilateral Triangle:** All 3 side lengths are strictly equal:
   $$d(A, B) = d(B, C) = d(C, A)$$
2. **Isosceles Triangle:** Exactly 2 side lengths are equal.
3. **Right-Angled Triangle:** The three side lengths satisfy the converse of the Pythagorean Theorem:
   $$d(A, B)^2 + d(B, C)^2 = d(A, C)^2$$
4. **Parallelogram:** Opposite sides are equal in length, and diagonals bisect each other (their midpoints coincide!).
5. **Rectangle:** A parallelogram with equal diagonals ($d(A, C) = d(B, D)$).
6. **Rhombus:** All 4 sides equal in length, and diagonals are perpendicular bisectors of each other.
7. **Square:** A rhombus with equal diagonals ($d(A, C) = d(B, D)$).

---

### 2. The Concept of Locus & Perpendicular Bisectors
* **Definition of Locus:** The mathematical path or set of all points $(x, y)$ that satisfy a given geometric condition.
* **Equidistant Locus:** Find the locus of a point $P(x, y)$ equidistant from two fixed points $A(x_1, y_1)$ and $B(x_2, y_2)$:
  $$d(P, A) = d(P, B) \implies d(P, A)^2 = d(P, B)^2$$
  $$(x - x_1)^2 + (y - y_1)^2 = (x - x_2)^2 + (y - y_2)^2$$
  Expanding both sides cancels $x^2$ and $y^2$, leaving a linear equation in $x$ and $y$:
  $$2(x_2 - x_1)x + 2(y_2 - y_1)y + (x_1^2 + y_1^2 - x_2^2 - y_2^2) = 0$$
  This linear locus is the **perpendicular bisector** of segment $AB$!

---

## Week 2 Applied Tutorials: Data Science & Word Problems (W2_T1 – W2_T9)

### Tutorial 1 (W2_T1): Mobile Phone Price Depreciation Modeling
* **Problem:** A tech retail company tracks the selling price of a flagship smartphone over time. In month $t_1 = 1$, the price is ₹30,000. In month $t_2 = 5$, the price depreciates to ₹28,000.
* **Mathematical Modeling:**
  * Points: $(t_1, P_1) = (1, 30000)$ and $(t_2, P_2) = (5, 28000)$.
  * Slope $m = \frac{28000 - 30000}{5 - 1} = \frac{-2000}{4} = -500$ ₹/month.
  * Negative slope signifies a **decreasing function** (depreciation at ₹500 every month).
  * Line equation: $P - 30000 = -500(t - 1) \implies P(t) = 30500 - 500t$.

---

### Tutorial 2 (W2_T2): Triangular Field Watering Cost
* **Problem:** A triangular agricultural field has vertices $A(1, 1), B(9, 1),$ and $C(1, 7)$. Watering costs ₹10 per square unit. Calculate the total cost to water the field.
* **Step-by-step Solution:**
  * Observe the coordinates: Side $AB$ lies on the horizontal line $y = 1$ with length $|9 - 1| = 8$.
  * Side $AC$ lies on the vertical line $x = 1$ with length $|7 - 1| = 6$.
  * Since horizontal and vertical lines meet at $90^\circ$, $\triangle ABC$ is a right-angled triangle!
  * $\text{Area} = \frac{1}{2} \times \text{base} \times \text{height} = \frac{1}{2} \times 8 \times 6 = 24 \text{ sq units}$.
  * Alternatively, by the coordinate formula:
    $$\text{Area} = \frac{1}{2} |1(1 - 7) + 9(7 - 1) + 1(1 - 1)| = \frac{1}{2} |-6 + 54 + 0| = \frac{48}{2} = 24$$
  * $\text{Total Cost} = 24 \times ₹10 = \mathbf{₹240}$.

---

### Tutorial 3 (W2_T3): Meeting Point of Two Friends via Section Formula
* **Problem:** Friend A is at $A(x_1, y_1)$ and Friend B is at $B(x_2, y_2)$. They travel towards each other along straight segment $AB$ to meet at point $P$. Their speeds are in the ratio $4 \text{ km/h} : 6 \text{ km/h}$, and they travel for the exact same amount of time.
* **Solution:**
  * Distance $=$ Speed $\times$ Time.
  * Since time is identical: $\frac{\text{Distance } AP}{\text{Distance } PB} = \frac{\text{Speed}_A}{\text{Speed}_B} = \frac{4}{6} = \frac{2}{3}$.
  * The meeting point $P$ divides $AB$ internally in the ratio $m : n = 2 : 3$.
  * Apply Section Formula:
    $$P = \left( \frac{2x_2 + 3x_1}{2 + 3}, \; \frac{2y_2 + 3y_1}{2 + 3} \right) = \left( \frac{2x_2 + 3x_1}{5}, \; \frac{2y_2 + 3y_1}{5} \right)$$

---

### Tutorial 4 (W2_T4): Line Analysis & Bounded Region
* **Problem:** Given the line equation $7y = 56 - 8x$.
  1. Find its intercepts and plot it.
  2. Determine the set of $y$-coordinates for points contained in the triangular region bounded by the line and the coordinate axes.
* **Solution:**
  * Rewrite in standard form: $8x + 7y = 56$.
  * Divide by 56 to obtain intercept form:
    $$\frac{8x}{56} + \frac{7y}{56} = 1 \implies \frac{x}{7} + \frac{y}{8} = 1$$
  * $x$-intercept is $a = 7$ (point $(7, 0)$); $y$-intercept is $b = 8$ (point $(0, 8)$).
  * For any point inside or on the boundary of this triangle in the first quadrant, the $y$-coordinates satisfy:
    $$\text{Range of } y = [0, 8]$$

---

### Tutorial 5 (W2_T5): Piecewise Linear Cell Phone Billing Function
* **Problem:** A mobile plan charges a monthly fixed rental of ₹50 which includes 400 free minutes. Every additional minute beyond 400 is charged at 20 paise (₹0.20 per minute). What is the total bill if a user consumes 700 minutes?
* **Mathematical Formulation:**
  * Let $t$ be total minutes used, and $C(t)$ be the monthly bill.
  * Piecewise Linear Function:
    $$C(t) = \begin{cases} 50, & \text{if } t \le 400 \\ 50 + 0.20(t - 400), & \text{if } t > 400 \end{cases}$$
  * For $t = 700$ minutes:
    * Additional minutes $= 700 - 400 = 300$ minutes.
    * Additional charge $= 300 \times 0.20 = \frac{300}{5} = ₹60$.
    * Total Bill $= 50 + 60 = \mathbf{₹110}$.

---

### Tutorial 6 (W2_T6): Quadrilateral Diagonals & Ratio Test
* **Problem:** Four points $K(-4, 4), L, M, N$ form a quadrilateral. Diagonals $KM$ and $LN$ intersect at point $R$. $R$ cuts diagonal $KM$ in the ratio $4 : 2 = 2 : 1$.
* **Analysis:**
  * Coordinates of $R$ are calculated using the section formula on segment $KM$ with ratio $2 : 1$.
  * Slopes $m_1 = \text{slope}(KM)$ and $m_2 = \text{slope}(LN)$ are verified to test whether the diagonals intersect orthogonally ($m_1 \cdot m_2 = -1$).

---

### Tutorial 9 (W2_T9): Commute Equations with Speed Transitions
* **Problem:** Ramesh and Suresh travel to office (starts at 9:30 AM). Suresh departs at 8:50 AM, Ramesh at 9:00 AM at identical initial speeds. At 9:20 AM, they realize they might be late and adjust their speeds linearly.
* **Mathematical Concept:** Linear kinematic modeling $d(t) = v \cdot t + d_0$. Formulating piecewise linear distance-time trajectories to find the exact speed required to reach the origin/destination simultaneously at $t = 9:30 \text{ AM}$.

---

## W2_L20: General Equation of a Line: Forms Conversions & Geometric Properties

### 1. The General Linear Form
Every straight line in the 2D Cartesian plane can be expressed as a first-degree linear polynomial equation in two variables $x$ and $y$:

$$\boxed{Ax + By + C = 0}$$
where $A, B, C \in \mathbb{R}$ and $A$ and $B$ are **not both zero** ($A^2 + B^2 > 0$).

---

### 2. Systematic Conversion to All Classical Forms

```mermaid
flowchart TD
    G["General Form: Ax + By + C = 0"] -->|"Isolate y (valid when B ≠ 0)"| SI["Slope-Intercept Form: y = mx + c<br/>m = −A/B ,  c = −C/B"]
    G -->|"Divide by −C (valid when C ≠ 0)"| IF["Intercept Form: x/a + y/b = 1<br/>a = −C/A ,  b = −C/B"]
    G -->|"Special Case: B = 0"| V["Vertical Line: x = −C/A<br/>(Slope is undefined)"]
    G -->|"Special Case: C = 0"| O["Passes Through Origin (0, 0)<br/>(No non-zero intercept form)"]
```

#### Conversion 1: To Slope-Intercept Form ($y = mx + c$)
Starting with $Ax + By + C = 0$, isolate $y$:
$$By = -Ax - C \implies y = \left( -\frac{A}{B} \right)x + \left( -\frac{C}{B} \right) \quad (\text{if } B \ne 0)$$
Comparing with $y = mx + c$:
$$\boxed{\text{Slope } m = -\frac{A}{B}, \quad y\text{-intercept } c = -\frac{C}{B}}$$
* **Special Case ($B = 0$):** $Ax + C = 0 \implies x = -\frac{C}{A}$. This is a vertical line; its slope is undefined.

#### Conversion 2: To Intercept Form ($\frac{x}{a} + \frac{y}{b} = 1$)
Move $C$ to the right-hand side:
$$Ax + By = -C$$
Divide both sides by $-C$ (assuming $C \ne 0$):
$$\frac{Ax}{-C} + \frac{By}{-C} = 1 \implies \frac{x}{-C/A} + \frac{y}{-C/B} = 1$$
Comparing with $\frac{x}{a} + \frac{y}{b} = 1$:
$$\boxed{x\text{-intercept } a = -\frac{C}{A}, \quad y\text{-intercept } b = -\frac{C}{B}}$$
* **Special Case ($C = 0$):** $Ax + By = 0$ passes through the origin $(0, 0)$. Both intercepts are 0, so it cannot be written in standard intercept form.

---

### 3. Comprehensive Worked Example from Lecture
**Problem:** Given the line $3x - 4y + 12 = 0$. Find its slope, $x$-intercept, and $y$-intercept.
* **Method 1 (Slope-Intercept Form):**
  $$4y = 3x + 12 \implies y = \frac{3}{4}x + 3$$
  * Slope $m = \frac{3}{4}$.
  * $y$-intercept $c = 3$ (crosses $Y$-axis at $(0, 3)$).
* **Method 2 (Intercept Form):**
  $$3x - 4y = -12 \implies \frac{3x}{-12} - \frac{4y}{-12} = 1 \implies \frac{x}{-4} + \frac{y}{3} = 1$$
  * $x$-intercept $a = -4$ (crosses $X$-axis at $(-4, 0)$).
  * $y$-intercept $b = 3$.

---

## W2_L21: Equations of Parallel & Perpendicular Lines in General Form

### 1. Two Lines in General Form
Consider two lines:
$$L_1: A_1 x + B_1 y + C_1 = 0 \implies m_1 = -\frac{A_1}{B_1}$$
$$L_2: A_2 x + B_2 y + C_2 = 0 \implies m_2 = -\frac{A_2}{B_2}$$

---

### 2. Parallel Lines Condition
$L_1 \parallel L_2 \iff m_1 = m_2$:
$$-\frac{A_1}{B_1} = -\frac{A_2}{B_2} \implies \frac{A_1}{B_1} = \frac{A_2}{B_2} \implies \boxed{\frac{A_1}{A_2} = \frac{B_1}{B_2} \iff A_1 B_2 - A_2 B_1 = 0}$$

* **Distinct Parallel Lines:** $\frac{A_1}{A_2} = \frac{B_1}{B_2} \ne \frac{C_1}{C_2}$ (Lines have same slope, different intercepts $\to$ no intersection).
* **Coincident (Identical) Lines:** $\frac{A_1}{A_2} = \frac{B_1}{B_2} = \frac{C_1}{C_2}$ (Same line $\to$ infinite intersections).

> [!TIP] Rule for Writing Parallel Family of Lines
> Any line parallel to $Ax + By + C = 0$ has identical $x$ and $y$ coefficients and differs only by a constant:
> $$\boxed{Ax + By + k = 0}$$

---

### 3. Perpendicular Lines Condition
$L_1 \perp L_2 \iff m_1 \cdot m_2 = -1$:
$$\left( -\frac{A_1}{B_1} \right) \left( -\frac{A_2}{B_2} \right) = -1 \implies \frac{A_1 A_2}{B_1 B_2} = -1 \implies \boxed{A_1 A_2 + B_1 B_2 = 0}$$

> [!TIP] Rule for Writing Perpendicular Family of Lines
> To make a line perpendicular to $Ax + By + C = 0$, **swap the coefficients of $x$ and $y$, negate one of them**, and change the constant:
> $$\boxed{Bx - Ay + k = 0}$$

---

## W2_L22: Equation of a Perpendicular Line Through a Given Point

### The Benchmark Problem from Lecture
**Problem:** Find the equation of the line that is perpendicular to $x - 2y + 3 = 0$ and passes through the point $(-1, 2)$.

#### Solution via Method 1 (Slope-Intercept Approach):
1. Find the slope of the given line $x - 2y + 3 = 0$:
   $$2y = x + 3 \implies y = \frac{1}{2}x + \frac{3}{2} \implies m_1 = \frac{1}{2}$$
2. The slope $m_2$ of the perpendicular line must satisfy $m_1 m_2 = -1$:
   $$m_2 = -\frac{1}{m_1} = -\frac{1}{1/2} = -2$$
3. Use the Point-Slope form through $(-1, 2)$:
   $$y - y_1 = m_2(x - x_1)$$
   $$y - 2 = -2(x - (-1))$$
   $$y - 2 = -2(x + 1) = -2x - 2$$
   $$2x + y - 2 + 2 = 0 \implies \boxed{2x + y = 0}$$

#### Solution via Method 2 (Coefficients Swap Shortcut):
1. Given line: $1x - 2y + 3 = 0$ ($A = 1, B = -2$).
2. Perpendicular line family: $Bx - Ay + k = 0 \implies -2x - (1)y + k = 0 \implies 2x + y + k' = 0$.
3. Substitute the known point $(-1, 2)$ to solve for $k'$:
   $$2(-1) + (2) + k' = 0 \implies -2 + 2 + k' = 0 \implies k' = 0$$
4. Therefore, the required equation is:
   $$\boxed{2x + y = 0}$$
*(Both methods yield the exact same answer; Method 2 is fast and eliminates algebraic sign errors).*

---

## W2_L23: Perpendicular Distance of a Point from a Line & Distance Between Parallel Lines

### 1. Shortest Distance is Perpendicular Distance
Given a point $P(x_0, y_0)$ and a straight line $L: Ax + By + C = 0$.
* Among all straight paths from $P$ to points on line $L$, the **perpendicular line segment** $PM$ is the unique shortest path.
* Any other point $K$ on line $L$ forms a right triangle $\triangle PMK$ where $PK$ is the hypotenuse, and hypotenuse $> PM$.

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 700 265" width="700" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-pd-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.75"/>
    </marker>
  </defs>
  <!-- Left Panel: Point to Line -->
  <rect x="8" y="8" width="332" height="249" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="174" y="30" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">(a) Shortest Distance: Point P to Line L</text>
  <line x1="28" y1="210" x2="318" y2="210" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-pd-arr)"/>
  <line x1="60" y1="238" x2="60" y2="48" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-pd-arr)"/>
  <text x="325" y="214" fill="currentColor" font-size="12" font-weight="600">X</text>
  <text x="60" y="42" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Y</text>
  <!-- Line L through R(60, 130) and Q(230, 210) -->
  <line x1="35" y1="118.2" x2="285" y2="235.9" stroke="#38bdf8" stroke-width="2.4"/>
  <!-- Slanted PK (dashed coral) -->
  <line x1="194" y1="88" x2="206" y2="198.7" stroke="#f87171" stroke-width="1.8" stroke-dasharray="5,4"/>
  <!-- Perpendicular PM (amber) -->
  <line x1="194" y1="88" x2="153.5" y2="174" stroke="#fbbf24" stroke-width="2.4"/>
  <!-- Right angle box at M -->
  <path d="M 158.6 163.1 L 169.5 168.2 L 164.4 179.1" fill="none" stroke="#fbbf24" stroke-width="1.6"/>
  <!-- Points -->
  <circle cx="194" cy="88" r="4.5" fill="#fbbf24"/>
  <circle cx="153.5" cy="174" r="3.5" fill="#fbbf24"/>
  <circle cx="206" cy="198.7" r="3.5" fill="#f87171"/>
  <circle cx="60" cy="130" r="3" fill="#38bdf8"/>
  <circle cx="230" cy="210" r="3" fill="#38bdf8"/>
  <!-- Labels -->
  <text x="194" y="76" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="middle">P(x₀, y₀)</text>
  <text x="163" y="130" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="end">d</text>
  <text x="208" y="138" fill="#f87171" font-size="11" font-weight="600">PK &gt; d</text>
  <text x="145" y="189" fill="#fbbf24" font-size="11.5" font-weight="700" text-anchor="end">M</text>
  <text x="212" y="195" fill="#f87171" font-size="11.5" font-weight="600">K</text>
  <text x="53" y="122" fill="#38bdf8" font-size="10.5" text-anchor="end">R</text>
  <text x="234" y="224" fill="#38bdf8" font-size="10.5">Q</text>
  <text x="268" y="246" fill="#38bdf8" font-size="11" font-weight="600" text-anchor="end">L: Ax + By + C = 0</text>
  <!-- Right Panel: Parallel Lines Distance -->
  <rect x="358" y="8" width="334" height="249" rx="10" fill="currentColor" fill-opacity="0.03" stroke="currentColor" stroke-opacity="0.14"/>
  <text x="525" y="30" fill="currentColor" font-size="13" font-weight="700" text-anchor="middle">(b) Distance Between Parallel Lines</text>
  <line x1="378" y1="210" x2="668" y2="210" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-pd-arr)"/>
  <line x1="402" y1="238" x2="402" y2="48" stroke="currentColor" stroke-opacity="0.7" stroke-width="1.5" marker-end="url(#w2-pd-arr)"/>
  <text x="675" y="214" fill="currentColor" font-size="12" font-weight="600">X</text>
  <text x="402" y="42" fill="currentColor" font-size="12" font-weight="600" text-anchor="middle">Y</text>
  <!-- Parallel Lines L1 & L2 -->
  <line x1="388" y1="158" x2="648" y2="71" stroke="#38bdf8" stroke-width="2.4"/>
  <line x1="388" y1="223" x2="648" y2="136" stroke="#34d399" stroke-width="2.4"/>
  <!-- Perpendicular segment d -->
  <line x1="518" y1="114.5" x2="537.6" y2="173" stroke="#fbbf24" stroke-width="2.4"/>
  <path d="M 521 124 L 530.5 120.8 L 527.3 111.3" fill="none" stroke="#fbbf24" stroke-width="1.5"/>
  <path d="M 534.6 163.5 L 544.1 160.3 L 547.3 169.8" fill="none" stroke="#fbbf24" stroke-width="1.5"/>
  <circle cx="518" cy="114.5" r="3.5" fill="#fbbf24"/>
  <circle cx="537.6" cy="173" r="3.5" fill="#fbbf24"/>
  <text x="646" y="64" fill="#38bdf8" font-size="11.5" font-weight="700" text-anchor="end">L₁: Ax + By + C₁ = 0</text>
  <text x="646" y="156" fill="#34d399" font-size="11.5" font-weight="700" text-anchor="end">L₂: Ax + By + C₂ = 0</text>
  <text x="538" y="146" fill="#fbbf24" font-size="12.5" font-weight="700">d</text>
  <text x="530" y="236" fill="currentColor" opacity="0.85" font-size="11" text-anchor="middle">d = |C₁ − C₂| / √(A² + B²)</text>
</svg>
</div>

---

### 2. Complete Derivation of the Perpendicular Distance Formula
1. Let line $L: Ax + By + C = 0$ intersect the axes at:
   * $Q\left(-\frac{C}{A}, 0\right)$ (on the $X$-axis)
   * $R\left(0, -\frac{C}{B}\right)$ (on the $Y$-axis)
2. Consider triangle $\triangle PQR$ formed by the given point $P(x_0, y_0)$ and the two intercepts $Q$ and $R$.
3. The area of $\triangle PQR$ can be computed in two different ways:
   * **Way A (Base & Height):**
     $$\text{Area} = \frac{1}{2} \cdot \text{Base}(QR) \cdot \text{Height}(d)$$
   * **Way B (Coordinate Formula):**
     $$\text{Area} = \frac{1}{2} \left| x_0(y_Q - y_R) + x_Q(y_R - y_0) + x_R(y_0 - y_Q) \right|$$
4. Length of base $QR$ via Distance Formula:
   $$QR = \sqrt{\left(0 - \left(-\frac{C}{A}\right)\right)^2 + \left(-\frac{C}{B} - 0\right)^2} = \sqrt{\frac{C^2}{A^2} + \frac{C^2}{B^2}} = \sqrt{\frac{C^2(A^2 + B^2)}{A^2 B^2}} = \frac{|C|}{|AB|} \sqrt{A^2 + B^2}$$
5. Evaluating Way B:
   $$\text{Area} = \frac{1}{2} \left| x_0\left(0 - \left(-\frac{C}{B}\right)\right) + \left(-\frac{C}{A}\right)\left(-\frac{C}{B} - y_0\right) + 0 \right|$$
   $$\text{Area} = \frac{1}{2} \left| \frac{C x_0}{B} + \frac{C^2}{AB} + \frac{C y_0}{A} \right| = \frac{|C|}{2|AB|} \left| A x_0 + B y_0 + C \right|$$
6. Equating Way A and Way B:
   $$\frac{1}{2} \cdot \left( \frac{|C|}{|AB|} \sqrt{A^2 + B^2} \right) \cdot d = \frac{|C|}{2|AB|} \left| A x_0 + B y_0 + C \right|$$
   Canceling $\frac{|C|}{2|AB|}$ from both sides and solving for $d$:

$$\boxed{d = \frac{|A x_0 + B y_0 + C|}{\sqrt{A^2 + B^2}}}$$

* **Distance of Origin $(0, 0)$ from the Line:**
  $$\boxed{d = \frac{|C|}{\sqrt{A^2 + B^2}}}$$

*Lecture Example:* Find the distance from $(-1, 2)$ to the line $x - 2y + 3 = 0$:
$$d = \frac{|1(-1) - 2(2) + 3|}{\sqrt{1^2 + (-2)^2}} = \frac{|-1 - 4 + 3|}{\sqrt{1 + 4}} = \frac{|-2|}{\sqrt{5}} = \frac{2}{\sqrt{5}} \text{ units}$$

---

### 3. Distance Between Two Parallel Lines
Let $L_1: Ax + By + C_1 = 0$ and $L_2: Ax + By + C_2 = 0$ be two parallel lines.
* Choose any arbitrary point $(x_1, y_1)$ on line $L_1$. Then $Ax_1 + By_1 = -C_1$.
* The perpendicular distance from this point to line $L_2$ is:
  $$d = \frac{|Ax_1 + By_1 + C_2|}{\sqrt{A^2 + B^2}} = \frac{|-C_1 + C_2|}{\sqrt{A^2 + B^2}}$$

$$\boxed{d = \frac{|C_1 - C_2|}{\sqrt{A^2 + B^2}}}$$

> [!WARNING]
> Before applying this formula, make sure the coefficients of $x$ and $y$ ($A$ and $B$) are identical in both equations. If one equation is $2x + 4y + 6 = 0$ and the other is $x + 2y - 5 = 0$, divide the first equation by 2 before subtracting constants!

---

## W2_L24: Straight Line Fit: Vertical Distance, Residuals & The Birth of Linear Regression

### 1. The Physics Experiment: Ohm's Law ($V = IR$)
Consider an experimental setup measuring the relationship between electrical current ($I$, in amperes) and voltage ($V$, in volts) across a resistor:
* **Physical Law:** $V = I \cdot R$
* **Mathematical Equation:** If $y = V$ and $x = I$, then $y = mx$, where slope $m = R$ (resistance).
* **Theoretical Origin Constraint:** At zero current, voltage is zero $\implies$ the line must pass through $(0, 0)$ ($c = 0$).

Now, an experimenter records real laboratory data:

| Current $I$ (Amperes, $x$) | 1 | 5 | 7 | 8 | 9 | 10 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Observed Voltage $V$ (Volts, $y$)** | 2 | 4 | 8 | 9 | 8.7 | 9 |

Because of instrument noise, temperature changes, and measurement tolerance, the observed data points **do not lie on a single straight line**.

---

### 2. The Big Conceptual Question: Perpendicular vs. Vertical Distance
In pure geometry (W2_L23), the distance from a point to a line is the **perpendicular distance**.
**Why do Data Scientists use VERTICAL distance instead of perpendicular distance when fitting a regression line?**

<div style="display:flex;justify-content:center;margin:1.2em 0;">
<svg viewBox="0 0 660 310" width="660" style="max-width:100%;height:auto;font-family:Inter,system-ui,sans-serif;" xmlns="http://www.w3.org/2000/svg">
  <defs>
    <marker id="w2-reg-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="currentColor" opacity="0.75"/>
    </marker>
    <marker id="w2-res-arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 1.5 L 9 5 L 0 8.5 z" fill="#34d399"/>
    </marker>
  </defs>
  <!-- Subtle Grid -->
  <g stroke="currentColor" stroke-opacity="0.09" stroke-width="1">
    <line x1="126" y1="30" x2="126" y2="260"/><line x1="172" y1="30" x2="172" y2="260"/>
    <line x1="218" y1="30" x2="218" y2="260"/><line x1="264" y1="30" x2="264" y2="260"/>
    <line x1="310" y1="30" x2="310" y2="260"/><line x1="356" y1="30" x2="356" y2="260"/>
    <line x1="402" y1="30" x2="402" y2="260"/><line x1="448" y1="30" x2="448" y2="260"/>
    <line x1="494" y1="30" x2="494" y2="260"/><line x1="540" y1="30" x2="540" y2="260"/>
    <line x1="80" y1="218" x2="590" y2="218"/><line x1="80" y1="176" x2="590" y2="176"/>
    <line x1="80" y1="134" x2="590" y2="134"/><line x1="80" y1="92" x2="590" y2="92"/>
    <line x1="80" y1="50" x2="590" y2="50"/>
  </g>
  <!-- Axes -->
  <line x1="60" y1="260" x2="600" y2="260" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.7" marker-end="url(#w2-reg-arr)"/>
  <line x1="80" y1="278" x2="80" y2="22" stroke="currentColor" stroke-opacity="0.8" stroke-width="1.7" marker-end="url(#w2-reg-arr)"/>
  <text x="610" y="264" fill="currentColor" font-size="12.5" font-weight="700">x (Current I)</text>
  <text x="80" y="14" fill="currentColor" font-size="12.5" font-weight="700" text-anchor="middle">y (Voltage V)</text>
  <!-- Other vertical residual guides -->
  <g stroke="#34d399" stroke-opacity="0.5" stroke-width="1.4" stroke-dasharray="3,3">
    <line x1="126" y1="218" x2="126" y2="232.7"/>
    <line x1="310" y1="176" x2="310" y2="157.1"/>
    <line x1="448" y1="71" x2="448" y2="100.4"/>
    <line x1="494" y1="77.3" x2="494" y2="81.5"/>
    <line x1="540" y1="71" x2="540" y2="62.6"/>
  </g>
  <!-- Regression Line: y_hat = 0.9x + 0.4 -->
  <line x1="80" y1="251.6" x2="586" y2="43.7" stroke="#38bdf8" stroke-width="2.6"/>
  <text x="588" y="36" fill="#38bdf8" font-size="12" font-weight="700" text-anchor="end">Model: ŷ = mx + c</text>
  <!-- Highlighted point (7, 8) -> (402, 92) -->
  <!-- Guide down to xi on X-axis -->
  <line x1="402" y1="119.3" x2="402" y2="260" stroke="currentColor" stroke-opacity="0.35" stroke-dasharray="4,3"/>
  <text x="402" y="278" fill="currentColor" font-size="11.5" font-weight="600" text-anchor="middle">xᵢ = 7</text>
  <!-- Vertical residual (OLS) -->
  <line x1="402" y1="92" x2="402" y2="117" stroke="#34d399" stroke-width="2.5" marker-end="url(#w2-res-arr)"/>
  <!-- Perpendicular distance (Geometric - NOT used) -->
  <line x1="402" y1="92" x2="411.6" y2="115.3" stroke="#f87171" stroke-width="1.8" stroke-dasharray="4,3"/>
  <path d="M 403.3 118.7 L 399.9 110.4 L 408.2 107.0" fill="none" stroke="#f87171" stroke-width="1.4"/>
  <!-- Data Points -->
  <circle cx="126" cy="218" r="4" fill="#fbbf24"/>
  <circle cx="310" cy="176" r="4" fill="#fbbf24"/>
  <circle cx="448" cy="71" r="4" fill="#fbbf24"/>
  <circle cx="494" cy="77.3" r="4" fill="#fbbf24"/>
  <circle cx="540" cy="71" r="4" fill="#fbbf24"/>
  <!-- Highlighted Point & Predicted Point -->
  <circle cx="402" cy="92" r="5.5" fill="#fbbf24" stroke="var(--background-primary, #1e1e2e)" stroke-width="1.5"/>
  <circle cx="402" cy="119.3" r="4" fill="#38bdf8"/>
  <!-- Annotations -->
  <text x="388" y="83" fill="#fbbf24" font-size="12" font-weight="700" text-anchor="end">Observed (xᵢ, yᵢ)</text>
  <text x="394" y="135" fill="#38bdf8" font-size="11.5" font-weight="600" text-anchor="end">Predicted (xᵢ, ŷᵢ)</text>
  <text x="295" y="109" fill="#34d399" font-size="11.5" font-weight="700" text-anchor="middle">Vertical Residual eᵢ = yᵢ − ŷᵢ</text>
  <text x="424" y="106" fill="#f87171" font-size="10.5" font-weight="600">Perpendicular (NOT used)</text>
</svg>
</div>

> [!IMPORTANT] The Data Science Insight: Why Vertical Distance?
> 1. In our experiment, the experimenter **directly controls** the current $x$ using a precision dial (e.g., exactly 7.0 amperes). The value of $x$ is treated as an **exact, independent variable without error**.
> 2. The error, uncertainty, and measurement noise exist solely in the **observed outcome variable $y$** (the voltmeter reading).
> 3. Asking for perpendicular distance asks "how far did both $x$ and $y$ shift?", which is physically meaningless when $x$ was fixed at 7 amperes!
> 4. We want to know: *For a fixed current $x_i$, how much did our model's predicted voltage $\hat{y}_i = mx_i + c$ differ from the actual measured voltage $y_i$?*
> 5. This difference is parallel to the $Y$-axis: the **Vertical Distance (Residual)**!

---

### 3. Residuals (Errors)
For each observed data point $(x_i, y_i)$:
* Predicted value by the model: $\hat{y}_i = m x_i + c$
* **Residual (Error $e_i$):**
  $$\boxed{e_i = y_i - \hat{y}_i = y_i - (m x_i + c)}$$

---

### 4. Why Not Minimize the Sum of Errors ($\sum e_i$)?
* If a data point lies above the line, $y_i > \hat{y}_i \implies e_i > 0$ (positive error).
* If a data point lies below the line, $y_i < \hat{y}_i \implies e_i < 0$ (negative error).
* If you simply sum the errors:
  $$\sum_{i=1}^n e_i$$
  positive errors and negative errors cancel each other out! A completely terrible line that is miles away from the data points could have $\sum e_i = 0$.

---

### 5. Why Not Minimize the Sum of Absolute Errors ($\sum |e_i|$)?
* While absolute values prevent cancellation, the function $f(e) = |e|$ has a sharp "V-shaped" corner at $e = 0$.
* It is **non-differentiable** at zero, making it difficult to solve analytically with calculus and gradient optimization.

---

### 6. The Solution: Sum of Squared Errors (SSE) / Residual Sum of Squares (RSS)
By squaring each residual before summing:
1. Squares are strictly positive ($e_i^2 \ge 0$), completely preventing cancellations.
2. Large errors are penalized much more heavily than small errors (a residual of 4 contributes 16 to the penalty; a residual of 1 contributes only 1).
3. The resulting function is smooth, convex, continuous, and everywhere differentiable:

$$\boxed{\text{SSE}(m, c) = \sum_{i=1}^n e_i^2 = \sum_{i=1}^n \Big[ y_i - (m x_i + c) \Big]^2}$$

* In Machine Learning and Statistics, dividing SSE by the number of observations $n$ gives the ubiquitous **Mean Squared Error (MSE)** loss function:
  $$\text{MSE}(m, c) = \frac{1}{n} \sum_{i=1}^n \Big[ y_i - (m x_i + c) \Big]^2$$
* Finding the optimal slope $m^*$ and intercept $c^*$ that minimize this quadratic parabola is the fundamental formulation of **Ordinary Least Squares (OLS) Linear Regression**!

---

## Lec 25: Master Review of Straight Lines & Slopes

Lecture 25 synthesizes the entire Week 2 curriculum into a cohesive conceptual framework:

1. **Hierarchy of Geometric Objects:**
   * $0$-dimensional: Points $(x, y)$.
   * $1$-dimensional: Lines ($Ax + By + C = 0$).
   * $2$-dimensional: Regions, Polygons, and Triangles ($\text{Area} > 0$).
2. **The Dual Role of Slope ($m$):**
   * Geometrically: Direction vector and inclination angle ($m = \tan \theta$).
   * Analytically: Marginal rate of change in calculus ($\frac{dy}{dx}$), feature sensitivity/weight in machine learning ($w = m$).
3. **The Family of Linear Models:**
   * Any physical law exhibiting proportional change ($y \propto x$) is represented by a straight line.
   * Finding parameters $(m, c)$ from noisy empirical data is the bridge between pure coordinate geometry and applied Data Science.

---

## Week 2 Master Summary & Exam Revision Quick Sheet

### 1. Master Formula Table: Straight Line Representations

| Form Name                | Algebraic Equation                                      | Required Information                   | When to Use in Problems                                                        |
| :----------------------- | :------------------------------------------------------ | :------------------------------------- | :----------------------------------------------------------------------------- |
| **Point-Slope Form**     | $y - y_1 = m(x - x_1)$                                  | One point $(x_1, y_1)$ & Slope $m$     | Standard when slope and a passing point are known.                             |
| **Two-Point Form**       | $\frac{y - y_1}{y_2 - y_1} = \frac{x - x_1}{x_2 - x_1}$ | Two points $(x_1, y_1)$ & $(x_2, y_2)$ | When connecting two observed data points.                                      |
| **Slope-Intercept Form** | $y = mx + c$                                            | Slope $m$ & $y$-intercept $c$          | Default form in algebra, functions & ML models.                                |
| **Intercept Form**       | $\frac{x}{a} + \frac{y}{b} = 1$                         | $x$-intercept $a$ & $y$-intercept $b$  | Quick sketching; calculating axis-triangle area $\frac{1}{2}\lvert ab \rvert$. |
| **General Linear Form**  | $Ax + By + C = 0$                                       | Coefficients $A, B, C$                 | Canonical form; distance & intersection computations.                          |
| **Horizontal Line**      | $y = b$                                                 | $y$-intercept $b$ (Slope $m = 0$)      | Parallel to $X$-axis.                                                          |
| **Vertical Line**        | $x = a$                                                 | $x$-intercept $a$ (Slope undefined)    | Parallel to $Y$-axis.                                                          |

---

### 2. Quick Decision Guide: Which Line Form Should You Use?

```mermaid
flowchart LR
    Start{"What information is given?"}
    Start -->|"Slope m & 1 point (x₁, y₁)"| PS["Use Point-Slope Form<br/>y − y₁ = m(x − x₁)"]
    Start -->|"Two points (x₁, y₁) & (x₂, y₂)"| TP["Use Two-Point Form<br/>Compute m first, then Point-Slope"]
    Start -->|"Slope m & y-intercept c"| SI["Use Slope-Intercept Form<br/>y = mx + c"]
    Start -->|"x-intercept a & y-intercept b"| IF["Use Intercept Form<br/>x/a + y/b = 1"]
    Start -->|"Distance or parallel/perp lines"| GF["Use General Form<br/>Ax + By + C = 0"]
```

---

### 3. Geometric Conditions & Invariants Quick Sheet

| Concept / Formula | Mathematical Expression | Key Condition / Notes |
| :--- | :--- | :--- |
| **Distance Between Two Points** | $d = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2}$ | Derived from Pythagoras; symmetric |
| **Distance from Origin** | $d = \sqrt{x^2 + y^2}$ | Special case with $(x_1, y_1) = (0, 0)$ |
| **Section Formula (Internal)** | $P = \left(\dfrac{mx_2 + nx_1}{m + n}, \; \dfrac{my_2 + ny_1}{m + n}\right)$ | Divides $AB$ internally in ratio $m : n$ |
| **Midpoint Formula** | $M = \left(\dfrac{x_1 + x_2}{2}, \; \dfrac{y_1 + y_2}{2}\right)$ | Special case $m : n = 1 : 1$ |
| **Section Formula (External)** | $P = \left(\dfrac{mx_2 - nx_1}{m - n}, \; \dfrac{my_2 - ny_1}{m - n}\right)$ | Replace $n$ with $-n$ ($m \ne n$) |
| **Triangle Area** | $\text{Area} = \frac{1}{2} \left\lvert x_1(y_2 - y_3) + x_2(y_3 - y_1) + x_3(y_1 - y_2) \right\rvert$ | Always non-negative via $\lvert \cdot \rvert$ |
| **Collinearity Test** | $x_1(y_2 - y_3) + x_2(y_3 - y_1) + x_3(y_1 - y_2) = 0$ | Equivalent to $\text{Area}(\triangle ABC) = 0$ |
| **Slope Between Two Points** | $m = \dfrac{y_2 - y_1}{x_2 - x_1} = \tan \theta$ | $x_1 \ne x_2$; $0^\circ \le \theta < 180^\circ$ |
| **Parallel Lines Condition** | $m_1 = m_2 \quad \text{or} \quad \dfrac{A_1}{A_2} = \dfrac{B_1}{B_2}$ | Family: $Ax + By + k = 0$ |
| **Perpendicular Lines Condition** | $m_1 \cdot m_2 = -1 \quad \text{or} \quad A_1 A_2 + B_1 B_2 = 0$ | Family: $Bx - Ay + k = 0$ |
| **Acute Angle Between Lines** | $\tan \theta = \left\lvert \dfrac{m_2 - m_1}{1 + m_1 m_2} \right\rvert$ | Valid when $1 + m_1 m_2 \ne 0$ |
| **Perpendicular Distance (Point)** | $d = \dfrac{\lvert A x_0 + B y_0 + C \rvert}{\sqrt{A^2 + B^2}}$ | Shortest distance from $(x_0, y_0)$ to $L$ |
| **Distance Between Parallel Lines** | $d = \dfrac{\lvert C_1 - C_2 \rvert}{\sqrt{A^2 + B^2}}$ | Match $A, B$ coefficients first! |
| **Regression Residual** | $e_i = y_i - \hat{y}_i = y_i - (m x_i + c)$ | Measured vertically along $Y$-axis |
| **Sum of Squared Errors (SSE)** | $\text{SSE} = \sum_{i=1}^n \left[ y_i - (m x_i + c) \right]^2$ | Minimized in Ordinary Least Squares (OLS) |

---

### 4. Exam Traps & Common Mistakes to Avoid
> [!CAUTION]
> 1. **Zero Division in Slope:** Never write slope as a real number for vertical lines ($x = c$). State explicitly that the slope is **undefined** and inclination is $90^\circ$.
> 2. **Perpendicular Slope Sign Error:** If line 1 has slope $-\frac{3}{4}$, the perpendicular slope is positive $+\frac{4}{3}$, NOT $-\frac{4}{3}$.
> 3. **Distance Between Parallel Lines:** Before applying $d = \frac{|C_1 - C_2|}{\sqrt{A^2 + B^2}}$, ensure the coefficients $A$ and $B$ are identical across both equations.
> 4. **Triangle Area Order:** Always wrap the shoelace/coordinate area expansion in an **absolute value** sign; physical areas cannot be negative.
> 5. **Vertical Distance vs Perpendicular Distance:** In Linear Regression problems, always measure error vertically parallel to the $Y$-axis ($e_i = y_i - \hat{y}_i$), not orthogonally to the line.
