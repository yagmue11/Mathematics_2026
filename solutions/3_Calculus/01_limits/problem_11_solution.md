### Exercise 11. An n-th Root

Compute

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n}.
$$

Explain which term dominates and why the transformation looks different from the case of a quotient of polynomials.

#### Solution

Factor out the dominant exponential term $5^n$ inside the $n$-th root:

$$
\begin{aligned}
\lim_{n\to\infty}\sqrt[n]{5^n+2^n} &= \lim_{n\to\infty}\sqrt[n]{5^n\left(1+\left(\frac{2}{5}\right)^n\right)} \\
&= \lim_{n\to\infty} 5\sqrt[n]{1+\left(\frac{2}{5}\right)^n}.
\end{aligned}
$$

Since $0 < \frac{2}{5} < 1$, we have $\lim_{n\to\infty}\left(\frac{2}{5}\right)^n = 0$. Furthermore, for all $n \ge 1$,

$$
1 < 1+\left(\frac{2}{5}\right)^n < 2,
$$

and taking $n$-th roots gives

$$
1 < \sqrt[n]{1+\left(\frac{2}{5}\right)^n} < \sqrt[n]{2}.
$$

Because $\lim_{n\to\infty}\sqrt[n]{2} = 1$, the Squeeze Theorem implies $\lim_{n\to\infty}\sqrt[n]{1+\left(\frac{2}{5}\right)^n} = 1$. Therefore,

$$
\lim_{n\to\infty}\sqrt[n]{5^n+2^n} = 5 \cdot 1 = 5.
$$

The term $5^n$ dominates because an exponential with base $5$ grows exponentially faster than $2^n$ (their ratio $(2/5)^n$ decays to $0$). Unlike a quotient of polynomials—where a common power $n^k$ is factored out and canceled between numerator and denominator—here $5^n$ is factored out inside a single $n$-th root so that $\sqrt[n]{5^n}=5$ separates cleanly as a constant factor outside the radical.