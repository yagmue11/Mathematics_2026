### Exercise 7. Limit at a Point and Canceling a Factor

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

#### Solution

Direct substitution of $x=3$ gives the indeterminate form $\frac{0}{0}$. Factoring the numerator yields

$$
x^2-4x+3 = (x-1)(x-3).
$$

For all $x\neq 3$, the factor $x-3$ is nonzero and cancels:

$$
\begin{aligned}
\lim_{x\to3}\frac{x^2-4x+3}{x-3} &= \lim_{x\to3}\frac{(x-1)(x-3)}{x-3} \\
&= \lim_{x\to3}(x-1) \\
&= 3-1 \\
&= 2.
\end{aligned}
$$

By definition, $\lim_{x\to a}f(x)$ depends only on the values of $f(x)$ for $x$ arbitrarily close to $a$ with $x\neq a$. Because $x\neq 3$ throughout the limiting process, the rational expression equals $x-1$ at every point considered, even though the original function is undefined at $x=3$.