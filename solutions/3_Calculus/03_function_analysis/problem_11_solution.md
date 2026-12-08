### Problem 11. A Parameter and the Number of Extrema

For

$$
f_a(x)=x^3-3ax
$$

depending on $a$, determine the number of critical points and their character. Separate the parameter cases and justify why the structure of the graph changes.

#### Solution

Compute the first and second derivatives with respect to $x$:

$$
f_a'(x) = 3x^2 - 3a = 3(x^2 - a), \qquad f_a''(x) = 6x.
$$

Solving $f_a'(x) = 0$ leads to $x^2 = a$, which separates into three cases depending on the sign of $a$:

**Case 1: $a < 0$**
- Since $x^2 \ge 0 > a$, the equation $x^2 = a$ has no real solutions.
- **Number of critical points:** $0$.
- **Behavior and character:** $f_a'(x) = 3(x^2 - a) > 0$ for all $x \in \mathbb{R}$, so $f_a$ is strictly increasing everywhere and has **no extrema**.

**Case 2: $a = 0$**
- The function becomes $f_0(x) = x^3$, and $f_0'(x) = 3x^2 = 0$ gives $x = 0$.
- **Number of critical points:** $1$ (at $x = 0$).
- **Behavior and character:** Because $f_0'(x) = 3x^2 \ge 0$ on both $(-\infty, 0)$ and $(0, \infty)$, $f_0$ is strictly increasing on all of $\mathbb{R}$. Thus, $x = 0$ is **not an extremum**; it is a horizontal inflection point at $(0, 0)$.

**Case 3: $a > 0$**
- The equation $x^2 = a$ has two distinct real solutions: $x_1 = -\sqrt{a}$ and $x_2 = \sqrt{a}$.
- **Number of critical points:** $2$.
- **Behavior and character:**
  - On $(-\infty, -\sqrt{a})$: $f_a'(x) > 0$ ($f_a$ increases).
  - On $(-\sqrt{a}, \sqrt{a})$: $f_a'(x) < 0$ ($f_a$ decreases).
  - On $(\sqrt{a}, \infty)$: $f_a'(x) > 0$ ($f_a$ increases).
  - At $x_1 = -\sqrt{a}$ ($f_a''(-\sqrt{a}) = -6\sqrt{a} < 0$), $f_a$ has a **local maximum** with value $f_a(-\sqrt{a}) = (-\sqrt{a})^3 - 3a(-\sqrt{a}) = 2a\sqrt{a}$.
  - At $x_2 = \sqrt{a}$ ($f_a''(\sqrt{a}) = 6\sqrt{a} > 0$), $f_a$ has a **local minimum** with value $f_a(\sqrt{a}) = (\sqrt{a})^3 - 3a(\sqrt{a}) = -2a\sqrt{a}$.

**Justification for the structural change:** The function $f_a(x) = x^3 - 3ax$ is the sum of the cubic term $x^3$ (which always pulls upward for $x > 0$ and downward for $x < 0$) and the linear term $-3ax$. When $a \le 0$, $-3ax$ has nonnegative slope and reinforces the upward trend of $x^3$, keeping the slope positive everywhere (except at $x=0$ when $a=0$). When $a > 0$, $-3ax$ introduces a negative slope $-3a$ near the origin that temporarily overwhelms $3x^2$ on $(-\sqrt{a}, \sqrt{a})$, creating a downward dip flanked by a local peak and a local trough.