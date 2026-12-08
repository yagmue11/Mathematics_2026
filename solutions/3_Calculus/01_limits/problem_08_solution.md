### Exercise 8. A Square Root in a Function Limit

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

#### Solution

Direct substitution gives $\frac{0}{0}$. Multiply the numerator and denominator by the conjugate expression $\sqrt{x}+2$:

$$
\begin{aligned}
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4} &= \lim_{x\to4}\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)} \\
&= \lim_{x\to4}\frac{x-4}{(x-4)(\sqrt{x}+2)}.
\end{aligned}
$$

For $x \ge 0$ and $x\neq 4$, cancel the common factor $x-4$:

$$
\begin{aligned}
\lim_{x\to4}\frac{x-4}{(x-4)(\sqrt{x}+2)} &= \lim_{x\to4}\frac{1}{\sqrt{x}+2} \\
&= \frac{1}{\sqrt{4}+2} \\
&= \frac{1}{4}.
\end{aligned}
$$

Both exercises use multiplication by a conjugate $\sqrt{A}\pm B$ to apply the difference-of-squares identity $(\sqrt{A}-B)(\sqrt{A}+B)=A-B^2$ and clear a radical. In Exercise 3, this eliminated an $\infty-\infty$ cancellation as $n\to\infty$; here, it exposes the hidden zero-factor $x-4$ in the numerator so it can cancel the $x-4$ causing division by zero at $x=4$.