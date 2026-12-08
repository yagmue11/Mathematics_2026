### Problem 13. A Logarithm and an Asymptote

Perform a complete analysis of

$$
f(x)=\frac{\ln x}{x},\qquad x>0.
$$

Find the maximum and the behavior at the ends of the domain. Explain which information is necessary for a correct sketch.

#### Solution

1. **Domain:** Given as $D_f = (0, \infty)$.

2. **Zeros and sign:**
- Setting $f(x) = 0$ gives $\ln x = 0 \implies x = 1$ (unique zero).
- For $x \in (0, 1)$, $\ln x < 0$ and $x > 0$, so $f(x) < 0$.
- For $x \in (1, \infty)$, $\ln x > 0$ and $x > 0$, so $f(x) > 0$.

3. **Behavior at the ends of the domain (asymptotes):**
- **Left endpoint ($x \to 0^+$):** As $x \to 0^+$, $\ln x \to -\infty$ and $\frac{1}{x} \to \infty$, so

$$
\lim_{x\to 0^+}\frac{\ln x}{x} = -\infty.
$$

Thus, the positive $y$-axis ($x = 0$) is a **vertical asymptote**.

- **Right endpoint ($x \to \infty$):** Because $x$ grows faster than $\ln x$,

$$
\lim_{x\to\infty}\frac{\ln x}{x} = 0.
$$

Thus, the positive $x$-axis ($y = 0$) is a **horizontal asymptote**.

4. **Monotonicity and maximum:**
Apply the quotient rule:

$$
f'(x) = \frac{\frac{1}{x}\cdot x - (\ln x)\cdot 1}{x^2} = \frac{1 - \ln x}{x^2}.
$$

Since $x^2 > 0$ for all $x > 0$, the sign of $f'(x)$ matches $1 - \ln x$:
- On $(0, e)$: $\ln x < 1 \implies f'(x) > 0$ ($f$ is strictly increasing).
- On $(e, \infty)$: $\ln x > 1 \implies f'(x) < 0$ ($f$ is strictly decreasing).

Therefore, $f$ attains its unique **local and global maximum** at $x = e$, with value

$$
f(e) = \frac{\ln e}{e} = \frac{1}{e} \approx 0.368.
$$

5. **Convexity and inflection point (for curvature accuracy):**

$$
f''(x) = \frac{-\frac{1}{x}\cdot x^2 - (1 - \ln x)(2x)}{x^4} = \frac{2\ln x - 3}{x^3}.
$$

Setting $f''(x) = 0$ gives $\ln x = \frac{3}{2} \implies x = e^{3/2} \approx 4.482$:
- On $(0, e^{3/2})$: $f''(x) < 0$ ($f$ is **concave**).
- On $(e^{3/2}, \infty)$: $f''(x) > 0$ ($f$ is **convex**).

The **inflection point** is $\left(e^{3/2}, \frac{3}{2e^{3/2}}\right)$.

**Information necessary for a correct sketch:**
- The domain restriction $x > 0$ and the vertical asymptote $x = 0$ (showing the curve plunging to $-\infty$ near the $y$-axis).
- The zero at $(1, 0)$ separating negative values on $(0, 1)$ from positive values on $(1, \infty)$.
- The global peak at $\left(e, \frac{1}{e}\right)$ where the curve turns downward.
- The horizontal asymptote $y = 0$ as $x \to \infty$ (together with the inflection point at $x = e^{3/2}$, which shows the curve changing from concave down to concave up so it levels off smoothly above the $x$-axis).