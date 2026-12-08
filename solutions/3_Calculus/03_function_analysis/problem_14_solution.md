### Problem 14. Reconstructing Information from the Derivative

It is known that

$$
f'(x)=(x-1)(x+2).
$$

Determine the monotonicity and the locations of the extrema, and sketch a possible qualitative shape of the function. Then, for

$$
g(x)=\frac{x^3}{3}+\frac{x^2}{2}-2x
$$

verify that $g'(x)=(x-1)(x+2)$, and compare the specific graph with the earlier qualitative sketch.

#### Solution

**1. Monotonicity and extrema of $f$:**
The zeros of $f'(x) = (x-1)(x+2)$ are $x = -2$ and $x = 1$. Since $f'$ is an upward-opening quadratic:
- On $(-\infty, -2)$: $f'(x) > 0 \implies f$ is **strictly increasing**.
- On $(-2, 1)$: $f'(x) < 0 \implies f$ is **strictly decreasing**.
- On $(1, \infty)$: $f'(x) > 0 \implies f$ is **strictly increasing**.

Consequently:
- $f$ has a **local maximum** at $x = -2$.
- $f$ has a **local minimum** at $x = 1$.

*(Note: $f''(x) = 2x + 1$, so $f$ also has an inflection point at $x = -\frac{1}{2}$.)*

**2. Qualitative shape of $f$:**
Any antiderivative $f$ rises from $-\infty$ to a local peak at $x = -2$, descends to a local trough at $x = 1$, and then rises indefinitely toward $+\infty$. Because $f'$ determines only slopes, the vertical position of the entire curve is undetermined up to an additive constant $C$.

**3. Verification for $g(x) = \frac{x^3}{3} + \frac{x^2}{2} - 2x$:**
Differentiating $g(x)$ term by term:

$$
\begin{aligned}
g'(x) &= \frac{3x^2}{3} + \frac{2x}{2} - 2 \\
&= x^2 + x - 2 \\
&= (x-1)(x+2).
\end{aligned}
$$

**4. Comparison of $g$ with the qualitative sketch:**
The specific function $g$ has the exact shape predicted by the qualitative analysis—rising to a peak at $x = -2$, falling to a trough at $x = 1$, and rising thereafter—with its vertical placement fixed by $g(0) = 0$:
- Local maximum value: $g(-2) = \frac{(-2)^3}{3} + \frac{(-2)^2}{2} - 2(-2) = -\frac{8}{3} + 2 + 4 = \frac{10}{3}$.
- Local minimum value: $g(1) = \frac{1}{3} + \frac{1}{2} - 2 = -\frac{7}{6}$.

Every other function $f$ satisfying $f'(x) = (x-1)(x+2)$ is a vertical shift $f(x) = g(x) + C$ of this specific graph.