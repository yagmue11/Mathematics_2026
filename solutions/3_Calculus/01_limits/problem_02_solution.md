### Exercise 2. Different Growth Rates

Compute

$$\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

#### Solution

For the first limit, factor out $n^2$ from the numerator and denominator:

$$\begin{aligned} \lim_{n\to\infty}\frac{3n+1}{n^2+4} &= \lim_{n\to\infty}\frac{n^2\left(\frac{3}{n}+\frac{1}{n^2}\right)}{n^2\left(1+\frac{4}{n^2}\right)} \\ &= \lim_{n\to\infty}\frac{\frac{3}{n}+\frac{1}{n^2}}{1+\frac{4}{n^2}} \\ &= \frac{0+0}{1+0} \\ &= 0. \end{aligned}$$

For the second limit, factor out $n^2$ from the numerator and denominator:

$$\begin{aligned} \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} &= \lim_{n\to\infty}\frac{n^2\left(2n-\frac{1}{n}\right)}{n^2\left(5+\frac{1}{n^2}\right)} \\ &= \lim_{n\to\infty}\frac{2n-\frac{1}{n}}{5+\frac{1}{n^2}}. \end{aligned}$$

As $n\to\infty$, the numerator $2n-\frac{1}{n}\to\infty$ while the denominator $5+\frac{1}{n^2}\to 5$. Therefore,

$$\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1} = \infty.$$

Let $P(n)=a_p n^p+\dots+a_0$ with $a_p\neq 0$ and $Q(n)=b_q n^q+\dots+b_0$ with $b_q\neq 0$ be polynomials of degrees $p$ and $q$, respectively:

1. If $p < q$, the denominator grows faster than the numerator, so $\lim_{n\to\infty}\frac{P(n)}{Q(n)}=0$.
2. If $p = q$, the numerator and denominator grow at the same rate, so $\lim_{n\to\infty}\frac{P(n)}{Q(n)}=\frac{a_p}{b_q}$.
3. If $p > q$, the numerator grows faster than the denominator, so $\lim_{n\to\infty}\frac{P(n)}{Q(n)}=\pm\infty$, with the sign determined by the sign of $\frac{a_p}{b_q}$.