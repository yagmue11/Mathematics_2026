### Problem 12. A Function with an Absolute Value

Analyze

$$
f(x)=|x^2-4|.
$$

First sketch $x^2-4$, then explain the effect of the absolute value. Indicate the points where the derivative does not exist and justify the reason geometrically.

#### Solution

**1. Behavior of $g(x) = x^2 - 4$:**
- $g(x) = x^2 - 4$ is an upward-opening parabola symmetric about the $y$-axis.
- Its vertex (global minimum) is at $(0, -4)$, and its $x$-intercepts are $(-2, 0)$ and $(2, 0)$.
- $g(x) \ge 0$ for $x \in (-\infty, -2] \cup [2, \infty)$, and $g(x) < 0$ for $x \in (-2, 2)$.

**2. Effect of the absolute value on $f(x) = |x^2 - 4|$:**
Writing $f$ as a piecewise function:

$$
f(x) =
\begin{cases}
x^2 - 4, & x \le -2 \text{ or } x \ge 2, \\
4 - x^2, & -2 < x < 2.
\end{cases}
$$

(In standard non-`\text` form:)

$$
f(x) =
\begin{cases}
x^2 - 4, & |x| \ge 2, \\
4 - x^2, & |x| < 2.
\end{cases}
$$

Geometrically, the outer branches on $(-\infty, -2]$ and $[2, \infty)$ lie above the $x$-axis and remain unchanged, while the negative parabolic arc on $(-2, 2)$ is reflected across the $x$-axis into a downward-opening arch with a local maximum at $(0, 4)$ and global minima of $0$ at $(-2, 0)$ and $(2, 0)$.

**3. Points of non-differentiability and geometric justification:**
Differentiating each smooth piece gives

$$
f'(x) =
\begin{cases}
2x, & |x| > 2, \\
-2x, & |x| < 2.
\end{cases}
$$

At $x = -2$ and $x = 2$, the one-sided derivatives do not match:
- At $x = -2$: $f'_-(-2) = 2(-2) = -4$, whereas $f'_+(-2) = -2(-2) = 4$.
- At $x = 2$: $f'_-(2) = -2(2) = -4$, whereas $f'_+(2) = 2(2) = 4$.

Therefore, $f$ is **not differentiable at $x = -2$ and $x = 2$**. Geometrically, reflecting the negative portion across the $x$-axis reverses the slope from $\pm 4$ to $\mp 4$ abruptly at the $x$-intercepts, creating sharp corners ("kinks") where no unique tangent line exists.