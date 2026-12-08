### Problem 8. The Second Derivative

For

$$
f(x)=x^4-4x^2
$$

find the local extrema, intervals of convexity and concavity, and inflection points. Sketch the graph and mark all the identified features on it.

#### Solution

**Domain and symmetry:** $D_f = \mathbb{R}$, and $f(-x) = f(x)$, so $f$ is an even function (symmetric about the $y$-axis).

**First derivative and local extrema:**

$$
f'(x) = 4x^3 - 8x = 4x(x^2 - 2) = 4x(x - \sqrt{2})(x + \sqrt{2}).
$$

The critical points are $x = -\sqrt{2}$, $x = 0$, and $x = \sqrt{2}$:
- On $(-\infty, -\sqrt{2})$: $f'(x) < 0$ ($f$ decreases).
- On $(-\sqrt{2}, 0)$: $f'(x) > 0$ ($f$ increases).
- On $(0, \sqrt{2})$: $f'(x) < 0$ ($f$ decreases).
- On $(\sqrt{2}, \infty)$: $f'(x) > 0$ ($f$ increases).

Therefore:
- **Local (and global) minima:** at $(-\sqrt{2}, -4)$ and $(\sqrt{2}, -4)$, since $f(\pm\sqrt{2}) = 4 - 8 = -4$.
- **Local maximum:** at $(0, 0)$, since $f(0) = 0$.

**Second derivative, convexity, and inflection points:**

$$
f''(x) = 12x^2 - 8 = 4(3x^2 - 2).
$$

Setting $f''(x) = 0$ gives $x^2 = \frac{2}{3}$, so $x = -\sqrt{\frac{2}{3}}$ and $x = \sqrt{\frac{2}{3}}$.
- For $x \in \left(-\infty, -\sqrt{\frac{2}{3}}\right) \cup \left(\sqrt{\frac{2}{3}}, \infty\right)$: $f''(x) > 0$, so $f$ is **convex** (concave up).
- For $x \in \left(-\sqrt{\frac{2}{3}}, \sqrt{\frac{2}{3}}\right)$: $f''(x) < 0$, so $f$ is **concave** (concave down).

Evaluating $f$ at $x = \pm\sqrt{\frac{2}{3}}$:

$$
f\left(\pm\sqrt{\frac{2}{3}}\right) = \left(\frac{2}{3}\right)^2 - 4\left(\frac{2}{3}\right) = \frac{4}{9} - \frac{24}{9} = -\frac{20}{9}.
$$

Since $f''$ changes sign at both points, the **inflection points** are $\left(-\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$ and $\left(\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$.

**Description of the graph:**
- The graph has a smooth "W" shape symmetric about the $y$-axis, crossing the $x$-axis at $(-2, 0)$ and $(2, 0)$ and touching it tangentially at the local peak $(0, 0)$.
- Between the inflection points $\left(\pm\sqrt{\frac{2}{3}}, -\frac{20}{9}\right)$, the central arch bends downward; outside them, the curve bends upward through the two bottoms $(\pm\sqrt{2}, -4)$ and rises toward $+\infty$ as $x \to \pm\infty$.