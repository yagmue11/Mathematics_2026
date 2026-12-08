### Exercise 3. A Square Root and Removing an Indeterminate Form

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

#### Solution

Direct evaluation gives the indeterminate form $\infty-\infty$. Multiply and divide by the conjugate expression $\sqrt{n^2+5n}+n$:

$$
\begin{aligned}
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right) &= \lim_{n\to\infty}\frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n} \\
&= \lim_{n\to\infty}\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n} \\
&= \lim_{n\to\infty}\frac{5n}{\sqrt{n^2+5n}+n}.
\end{aligned}
$$

For $n > 0$, $\sqrt{n^2+5n} = n\sqrt{1+\frac{5}{n}}$. Factoring $n$ out of the numerator and denominator gives

$$
\begin{aligned}
\lim_{n\to\infty}\frac{5n}{n\left(\sqrt{1+\frac{5}{n}}+1\right)} &= \lim_{n\to\infty}\frac{5}{\sqrt{1+\frac{5}{n}}+1} \\
&= \frac{5}{\sqrt{1+0}+1} \\
&= \frac{5}{2}.
\end{aligned}
$$

Multiplying by the conjugate uses the identity $(a-b)(a+b)=a^2-b^2$ to eliminate the square root in the numerator and cancel the competing $n^2$ terms. This converts a subtraction of two unbounded quantities ($\infty-\infty$) into a quotient where the denominator is a sum of positive unbounded quantities ($\infty+\infty$), which is no longer indeterminate.