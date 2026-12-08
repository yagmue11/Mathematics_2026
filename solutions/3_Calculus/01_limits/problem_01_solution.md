### Exercise 1. Dominant Terms in a Sequence

Compute

$$\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.$$

Explain why the highest-degree terms determine the result.

#### Solution

Factor out $n^2$, the highest power of $n$, from both the numerator and the denominator:

$$\begin{aligned} \lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} &= \lim_{n\to\infty}\frac{n^2\left(4-\frac{3}{n}+\frac{1}{n^2}\right)}{n^2\left(2+\frac{5}{n}-\frac{7}{n^2}\right)} \\ &= \lim_{n\to\infty}\frac{4-\frac{3}{n}+\frac{1}{n^2}}{2+\frac{5}{n}-\frac{7}{n^2}}. \end{aligned}$$

As $n\to\infty$, every term with a positive power of $n$ in the denominator tends to $0$:

$$\lim_{n\to\infty}\frac{3}{n}=0,\qquad \lim_{n\to\infty}\frac{1}{n^2}=0,\qquad \lim_{n\to\infty}\frac{5}{n}=0,\qquad \lim_{n\to\infty}\frac{7}{n^2}=0.$$

Applying the arithmetic properties of limits yields

$$\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7} = \frac{4-0+0}{2+0-0} = \frac{4}{2} = 2.$$

For large values of $n$, $n^2$ grows much faster than $n$ and constant terms. Once $n^2$ is factored out, the lower-degree terms become fractions with $n$ or $n^2$ in the denominator, which vanish as $n\to\infty$. Consequently, the asymptotic ratio depends solely on the leading coefficients $4$ and $2$.