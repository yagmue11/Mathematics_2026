### Exercise 12. Exponential Function Limit

Compute

$$
\lim_{x\to0}(1+3x)^{1/x}.
$$

Connect the result with the limit from Exercise 5 and show the appropriate transformation.

#### Solution

Rewrite the exponent $\frac{1}{x}$ as $\frac{3}{3x}$ so that the base and exponent share the same variable quantity $3x$:

$$
\lim_{x\to0}(1+3x)^{1/x} = \lim_{x\to0}\left((1+3x)^{1/(3x)}\right)^3.
$$

Introduce the substitution $u = 3x$. As $x\to 0$, $u\to 0$. Using the continuous version of the classical limit from Exercise 5, $\lim_{u\to 0}(1+u)^{1/u} = e$, and the continuity of the cubic function $y \mapsto y^3$, we obtain

$$
\begin{aligned}
\lim_{x\to0}(1+3x)^{1/x} &= \left(\lim_{u\to 0}(1+u)^{1/u}\right)^3 \\
&= e^3.
\end{aligned}
$$

Setting $u=\frac{1}{n}$ transforms the sequence limit $\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n=e$ into the continuous limit $\lim_{u\to 0^+}(1+u)^{1/u}=e$, which holds for two-sided limits $u\to 0$ as well. Scaling the perturbation from $u$ to $3x$ requires matching the reciprocal exponent $\frac{1}{3x}$, leaving an outer power of $3$ that raises the base limit $e$ to $e^3$.