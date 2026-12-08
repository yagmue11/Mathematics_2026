### Exercise 6. From a Sequence to a Function — Limit at Infinity

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

#### Solution

Factor out $x^2$ from the numerator and denominator (for $x > 0$):

$$
\begin{aligned}
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} &= \lim_{x\to\infty}\frac{x^2\left(3-\frac{1}{x}+\frac{1}{x^2}\right)}{x^2\left(5+\frac{4}{x}-\frac{2}{x^2}\right)} \\
&= \lim_{x\to\infty}\frac{3-\frac{1}{x}+\frac{1}{x^2}}{5+\frac{4}{x}-\frac{2}{x^2}}.
\end{aligned}
$$

Since $\lim_{x\to\infty}\frac{1}{x}=0$ and $\lim_{x\to\infty}\frac{1}{x^2}=0$,

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2} = \frac{3-0+0}{5+0-0} = \frac{3}{5}.
$$

- **What stays the same:** The algebraic manipulation (factoring out the dominant power of the variable) and the limit laws for sums, quotients, and negative powers tending to $0$ are identical to those in Exercise 1.
- **What changes:** The domain changes from the discrete set of positive integers $n\in\mathbb{N}$ to a continuous ray of real numbers $x\in(a,\infty)$. Instead of requiring the expression to stay close to $\frac{3}{5}$ for all integers $n > N$, the function limit requires it to stay close to $\frac{3}{5}$ for all real numbers $x > M$.