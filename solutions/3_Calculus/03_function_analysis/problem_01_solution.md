### Problem 1. A Cubic Polynomial

Analyze the monotonicity and extrema of

$$f(x)=x^3-3x^2+2.$$

Sketch the graph based on the results and mark the critical points.

#### Solution

**Domain:** $D_f = \mathbb{R}$.

**First derivative and critical points:**

$$f'(x) = 3x^2 - 6x = 3x(x-2).$$

Setting $f'(x) = 0$ gives the critical points $x = 0$ and $x = 2$.

**Sign analysis and monotonicity:**
- On $(-\infty, 0)$: $3x < 0$ and $x-2 < 0$, so $f'(x) > 0$ ($f$ is strictly increasing).
- On $(0, 2)$: $3x > 0$ and $x-2 < 0$, so $f'(x) < 0$ ($f$ is strictly decreasing).
- On $(2, \infty)$: $3x > 0$ and $x-2 > 0$, so $f'(x) > 0$ ($f$ is strictly increasing).

**Local extrema:**
- At $x = 0$, $f'$ changes sign from $+$ to $-$, so $f$ has a local maximum at $(0, 2)$ with value $f(0) = 2$.
- At $x = 2$, $f'$ changes sign from $-$ to $+$, so $f$ has a local minimum at $(2, -2)$ with value $f(2) = 2^3 - 3(2)^2 + 2 = -2$.

**Description of the graph:**
- As $x \to -\infty$, $f(x) \to -\infty$; as $x \to \infty$, $f(x) \to \infty$.
- The curve rises from the third quadrant to a local peak at $(0, 2)$, descends through $(1, 0)$ to a local trough at $(2, -2)$, and then rises indefinitely into the first quadrant.