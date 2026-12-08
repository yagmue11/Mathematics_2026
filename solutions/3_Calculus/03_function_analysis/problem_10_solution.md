### Problem 10. Complete Function Analysis

Perform a complete analysis of

$$
f(x)=\frac{x}{x^2+1}.
$$

Include the domain, symmetry, zeros, limits, monotonicity, extrema, and convexity. Finally, produce a sketch based only on this information.

#### Solution

1. **Domain:** Since $x^2 + 1 \ge 1 > 0$ for all $x \in \mathbb{R}$, $D_f = \mathbb{R}$.

2. **Symmetry:**

$$
f(-x) = \frac{-x}{(-x)^2+1} = -\frac{x}{x^2+1} = -f(x).
$$

Thus, $f$ is an **odd function**, so its graph is symmetric with respect to the origin $(0, 0)$.

3. **Zeros and sign:** Setting $f(x) = 0$ gives $x = 0$ as the unique zero. Moreover, $f(x) < 0$ for $x < 0$ and $f(x) > 0$ for $x > 0$.

4. **Limits and asymptotes:** There are no vertical asymptotes because $D_f = \mathbb{R}$. At infinity:

$$
\lim_{x\to\pm\infty}\frac{x}{x^2+1} = \lim_{x\to\pm\infty}\frac{\frac{1}{x}}{1+\frac{1}{x^2}} = 0.
$$

Thus, $y = 0$ is a horizontal asymptote as $x \to \pm\infty$.

5. **Monotonicity and extrema:**

$$
f'(x) = \frac{1\cdot(x^2+1) - x(2x)}{(x^2+1)^2} = \frac{1-x^2}{(x^2+1)^2} = \frac{(1-x)(1+x)}{(x^2+1)^2}.
$$

The critical points are $x = -1$ and $x = 1$:
- On $(-\infty, -1)$: $f'(x) < 0$ ($f$ is strictly decreasing).
- On $(-1, 1)$: $f'(x) > 0$ ($f$ is strictly increasing).
- On $(1, \infty)$: $f'(x) < 0$ ($f$ is strictly decreasing).

Therefore:
- **Local and global minimum:** at $\left(-1, -\frac{1}{2}\right)$, where $f(-1) = -\frac{1}{2}$.
- **Local and global maximum:** at $\left(1, \frac{1}{2}\right)$, where $f(1) = \frac{1}{2}$.

6. **Convexity and inflection points:**

$$
\begin{aligned}
f''(x) &= \frac{-2x(x^2+1)^2 - (1-x^2)\cdot 2(x^2+1)(2x)}{(x^2+1)^4} \\
&= \frac{2x\left(-(x^2+1) - 2(1-x^2)\right)}{(x^2+1)^3} \\
&= \frac{2x(x^2-3)}{(x^2+1)^3}.
\end{aligned}
$$

Setting $f''(x) = 0$ gives $x = -\sqrt{3}$, $x = 0$, and $x = \sqrt{3}$:
- On $(-\infty, -\sqrt{3})$: $f''(x) < 0$ ($f$ is **concave**).
- On $(-\sqrt{3}, 0)$: $f''(x) > 0$ ($f$ is **convex**).
- On $(0, \sqrt{3})$: $f''(x) < 0$ ($f$ is **concave**).
- On $(\sqrt{3}, \infty)$: $f''(x) > 0$ ($f$ is **convex**).

The three **inflection points** are $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$, $(0, 0)$, and $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$.

7. **Description of the graph:**
- Starting near $y = 0$ from below as $x \to -\infty$, the curve bends downward through the inflection point $\left(-\sqrt{3}, -\frac{\sqrt{3}}{4}\right)$ to its lowest point at $\left(-1, -\frac{1}{2}\right)$.
- It then bends upward, passing through the origin $(0, 0)$ with slope $f'(0) = 1$, reaches its highest point at $\left(1, \frac{1}{2}\right)$, passes the inflection point $\left(\sqrt{3}, \frac{\sqrt{3}}{4}\right)$, and decays asymptotically toward $y = 0$ from above as $x \to \infty$.