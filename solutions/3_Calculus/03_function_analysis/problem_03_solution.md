### Problem 3. A Rational Function

Analyze the domain, zeros, asymptotes, and monotonicity of

$$
f(x)=\frac{x+1}{x-2}.
$$

Finally, sketch a graph consistent with all the information obtained.

#### Solution

**Domain:** Division by zero occurs at $x = 2$, so

$$
D_f = \mathbb{R} \setminus \{2\} = (-\infty, 2) \cup (2, \infty).
$$

**Zeros and $y$-intercept:**
- Setting $f(x) = 0$ gives $x + 1 = 0$, so the unique zero is $x = -1$.
- At $x = 0$, the $y$-intercept is $f(0) = -\frac{1}{2}$.

**Asymptotes:**
- **Vertical asymptote:** Analyzing one-sided limits at $x = 2$:

$$
\lim_{x\to 2^-}\frac{x+1}{x-2} = -\infty, \qquad \lim_{x\to 2^+}\frac{x+1}{x-2} = \infty.
$$

Thus, $x = 2$ is a vertical asymptote.

- **Horizontal asymptote:** Analyzing limits at infinity:

$$
\lim_{x\to\pm\infty}\frac{x+1}{x-2} = \lim_{x\to\pm\infty}\frac{1+\frac{1}{x}}{1-\frac{2}{x}} = 1.
$$

Thus, $y = 1$ is a horizontal asymptote.

**Monotonicity:**
Differentiate $f$ on $D_f$:

$$
f'(x) = \frac{1\cdot(x-2) - (x+1)\cdot 1}{(x-2)^2} = \frac{-3}{(x-2)^2}.
$$

Since $(x-2)^2 > 0$ for all $x \neq 2$, we have $f'(x) < 0$ throughout the domain. Consequently, $f$ is strictly decreasing on $(-\infty, 2)$ and strictly decreasing on $(2, \infty)$, with no local extrema.

**Description of the graph:**
- The graph is a rectangular hyperbola centered at the intersection of the asymptotes $(2, 1)$.
- On $(-\infty, 2)$, the left branch starts just below $y = 1$ as $x \to -\infty$, decreases through $(-1, 0)$ and $\left(0, -\frac{1}{2}\right)$, and drops toward $-\infty$ along $x = 2$.
- On $(2, \infty)$, the right branch descends from $+\infty$ along $x = 2$ and approaches $y = 1$ from above as $x \to \infty$.