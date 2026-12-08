### Exercise 15. Observation Versus Proof

Choose one sequence and one function from this set. For the sequence, compute several values for increasingly large $n$. For the function, prepare a table of values with arguments approaching the limit point from the left and right. Sketch the behavior of both objects.

Compare the observation with the analytical result and explain why a finite number of calculations or a sketch does not constitute a proof that the limit exists.

#### Solution

**1. Sequence choice:** $a_n = \frac{4n^2-3n+1}{2n^2+5n-7}$ from Exercise 1 (analytical limit: $2$).

Evaluating $a_n$ for increasing values of $n$:

| $n$ | $a_n$ (exact fraction) | $a_n$ (decimal approximation) |
|---|---|---|
| $10$ | $\frac{371}{243}$ | $1.52675$ |
| $50$ | $\frac{9851}{5243}$ | $1.87889$ |
| $100$ | $\frac{39701}{20493}$ | $1.93730$ |
| $1000$ | $\frac{3997001}{2004993}$ | $1.99352$ |
| $10000$ | $\frac{399970001}{200049993}$ | $1.99935$ |

- **Behavior on a plot:** Plotting the discrete points $(n, a_n)$ shows a sequence of dots starting below $2$ and rising steadily toward the horizontal dashed line $y=2$, narrowing the vertical gap with every tenfold increase in $n$.

**2. Function choice:** $f(x) = \frac{x^2-4x+3}{x-3}$ from Exercise 7 as $x\to 3$ (analytical limit: $2$).

Evaluating $f(x)$ for values of $x$ approaching $3$ from the left ($x < 3$) and from the right ($x > 3$):

| $x$ (left of $3$) | $f(x)$ | $x$ (right of $3$) | $f(x)$ |
|---|---|---|---|
| $2.9$ | $1.9$ | $3.1$ | $2.1$ |
| $2.99$ | $1.99$ | $3.01$ | $2.01$ |
| $2.999$ | $1.999$ | $3.001$ | $2.001$ |
| $2.9999$ | $1.9999$ | $3.0001$ | $2.0001$ |

- **Behavior on a graph:** The graph of $f$ is the straight line $y=x-1$ with an open circle (removable discontinuity) at the point $(3, 2)$. As $x$ moves toward $3$ from either side along the line, the height $y$ approaches $2$.

In both cases, the numerical tables and geometric sketches accurately reflect the analytical limit of $2$. However, a finite table or drawing is only empirical evidence, not a mathematical proof, for three reasons:

1. **Unchecked infinitely many inputs:** A limit requires the inequality $|f(x)-L| < \varepsilon$ to hold for all $x$ within some punctured neighborhood $0 < |x-a| < \delta$ (or all $n > N$). Testing finitely many points leaves infinitely many points untested where the expression could oscillate wildly or jump.
2. **Resolution limits of sketches:** A graph drawn at finite resolution cannot distinguish between a function approaching $2$ and a function approaching $2.00000001$, nor can it reveal microscopic discontinuities or high-frequency oscillations near the limit point.
3. **Floating-point rounding:** Numerical evaluations at extreme proximity to a limit point suffer from rounding and cancellation errors in finite-precision arithmetic, which can produce artificial values that contradict the true analytical limit.