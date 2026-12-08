### Problem 4. A Function with Two Vertical Asymptotes

Analyze

$$
f(x)=\frac1{x^2-1}.
$$

Determine the domain, asymptotes, sign, and monotonicity on the intervals of the domain. Explain why each interval must be analyzed separately.

#### Solution

**Domain:** Factoring the denominator gives $x^2 - 1 = (x-1)(x+1)$, so

$$
D_f = \mathbb{R} \setminus \{-1, 1\} = (-\infty, -1) \cup (-1, 1) \cup (1, \infty).
$$

**Asymptotes:**
- **Vertical asymptotes:** At $x = -1$ and $x = 1$:

$$
\lim_{x\to -1^-}\frac{1}{x^2-1} = \infty, \qquad \lim_{x\to -1^+}\frac{1}{x^2-1} = -\infty,
$$

$$
\lim_{x\to 1^-}\frac{1}{x^2-1} = -\infty, \qquad \lim_{x\to 1^+}\frac{1}{x^2-1} = \infty.
$$

Hence, $x = -1$ and $x = 1$ are vertical asymptotes.

- **Horizontal asymptote:**

$$
\lim_{x\to\pm\infty}\frac{1}{x^2-1} = 0.
$$

Hence, $y = 0$ is a horizontal asymptote.

**Sign of $f(x)$:**
- On $(-\infty, -1)$: $x^2 - 1 > 0 \implies f(x) > 0$.
- On $(-1, 1)$: $x^2 - 1 < 0 \implies f(x) < 0$.
- On $(1, \infty)$: $x^2 - 1 > 0 \implies f(x) > 0$.

**Monotonicity and extrema:**
Compute the first derivative on $D_f$:

$$
f'(x) = \frac{-2x}{(x^2-1)^2}.
$$

Since $(x^2-1)^2 > 0$ on $D_f$, the sign of $f'(x)$ is opposite to the sign of $x$:
- On $(-\infty, -1)$: $x < 0 \implies f'(x) > 0$ ($f$ is strictly increasing).
- On $(-1, 0)$: $x < 0 \implies f'(x) > 0$ ($f$ is strictly increasing).
- On $(0, 1)$: $x > 0 \implies f'(x) < 0$ ($f$ is strictly decreasing).
- On $(1, \infty)$: $x > 0 \implies f'(x) < 0$ ($f$ is strictly decreasing).

At $x = 0$, $f$ has a local maximum with value $f(0) = -1$.

**Why each interval must be analyzed separately:** The vertical asymptotes at $x = -1$ and $x = 1$ break the domain into three disconnected intervals across which $f$ jumps between $+\infty$ and $-\infty$. Even though $f'(x) > 0$ on both $(-\infty, -1)$ and $(-1, 0)$, the function is not increasing across the union $(-\infty, 0) \setminus \{-1\}$ because values on $(-1, 0)$ are negative while values on $(-\infty, -1)$ are positive.