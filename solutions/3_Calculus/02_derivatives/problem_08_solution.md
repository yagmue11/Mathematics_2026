### Problem 8. Two Exponential Functions

For

$$
f(x)=e^{2x-3}+5^x
$$

compute the derivative. Explain why the factor $2$ appears in the first term and why $\ln5$ appears in the second.

#### Solution

Differentiate each term separately:

$$
\begin{aligned}
f'(x) &= e^{2x-3}\cdot(2x-3)' + 5^x\ln 5 \\
&= 2e^{2x-3} + 5^x\ln 5.
\end{aligned}
$$

**Origin of the extra factors:**
- **Factor $2$ in $2e^{2x-3}$:** The first term is a composition $g(h(x))$ with outer function $g(u)=e^u$ and inner linear function $h(x)=2x-3$. By the chain rule, multiplying by $h'(x)=2$ accounts for the fact that the exponent grows twice as fast as $x$.
- **Factor $\ln 5$ in $5^x\ln 5$:** Rewriting base $5$ in terms of the natural base $e$ gives $5^x = (e^{\ln 5})^x = e^{(\ln 5)x}$. Applying the chain rule to $e^{(\ln 5)x}$ brings down the derivative of the exponent $(\ln 5)x$, which is $\ln 5$.