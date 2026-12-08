### Problem 5. An Exponential Function with a Maximum

Analyze the monotonicity and extrema of

$$
f(x)=xe^{-x}.
$$

Also examine the behavior as $x\to\infty$ and explain how the limit affects the shape of the graph on the right-hand side.

#### Solution

**Domain:** $D_f = \mathbb{R}$.

**First derivative and critical point:**
Apply the product rule:

$$
f'(x) = 1\cdot e^{-x} + x(-e^{-x}) = (1-x)e^{-x}.
$$

Since $e^{-x} > 0$ for all $x \in \mathbb{R}$, $f'(x) = 0$ if and only if $x = 1$.

**Sign analysis, monotonicity, and extrema:**
- On $(-\infty, 1)$: $1 - x > 0 \implies f'(x) > 0$ ($f$ is strictly increasing).
- On $(1, \infty)$: $1 - x < 0 \implies f'(x) < 0$ ($f$ is strictly decreasing).

At $x = 1$, $f$ attains a local and global maximum with value

$$
f(1) = 1\cdot e^{-1} = \frac{1}{e}.
$$

**Behavior as $x \to \infty$ and effect on the graph:**
Because the exponential function $e^x$ grows faster than any power of $x$,

$$
\lim_{x\to\infty} xe^{-x} = \lim_{x\to\infty}\frac{x}{e^x} = 0.
$$

Since $f(x) = xe^{-x} > 0$ for all $x > 0$, this limit shows that the positive $x$-axis ($y = 0$) is a horizontal asymptote on the right. After passing its peak at $\left(1, \frac{1}{e}\right)$, the graph decreases smoothly and approaches the $x$-axis asymptotically from above without ever crossing or touching it again. (On the left, $\lim_{x\to-\infty}xe^{-x} = -\infty$.)