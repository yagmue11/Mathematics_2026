### Problem 6. A Logarithmic Function

Analyze the domain, zero, and monotonicity of

$$
f(x)=\ln x-x+1.
$$

Explain why the analysis must begin with the domain.

#### Solution

**Domain:** The natural logarithm $\ln x$ is defined only for positive real numbers, so

$$
D_f = (0, \infty).
$$

**Monotonicity and extrema:**
Differentiate $f$ on $(0, \infty)$:

$$
f'(x) = \frac{1}{x} - 1 = \frac{1-x}{x}.
$$

For $x > 0$, the denominator is positive, so the sign of $f'(x)$ is determined by $1 - x$:
- On $(0, 1)$: $1 - x > 0 \implies f'(x) > 0$ ($f$ is strictly increasing).
- On $(1, \infty)$: $1 - x < 0 \implies f'(x) < 0$ ($f$ is strictly decreasing).

Thus, $f$ attains its unique global maximum on $(0, \infty)$ at $x = 1$, where

$$
f(1) = \ln 1 - 1 + 1 = 0.
$$

**Zero:**
Since $f$ strictly increases up to $f(1) = 0$ on $(0, 1)$ and strictly decreases below $0$ on $(1, \infty)$, we have $f(x) < 0$ for all $x \in (0, \infty) \setminus \{1\}$. Hence, $x = 1$ is the unique zero of $f$.

**Why the analysis must begin with the domain:** The formula for the derivative $f'(x) = \frac{1-x}{x}$ is algebraically defined for $x < 0$ as well, where $\frac{1-x}{x} < 0$. Without restricting the domain to $(0, \infty)$ first, one would falsely analyze intervals such as $(-\infty, 0)$ where the original function $f(x) = \ln x - x + 1$ does not exist.