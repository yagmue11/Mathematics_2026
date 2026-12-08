### Problem 11. Derivative from the Definition

Using only

$$
f'(x)=\lim_{h\to0}\frac{f(x+h)-f(x)}h,
$$

find the derivative of $f(x)=x^2$. Compare the result with the power rule and indicate where the limit is used in the calculation.

#### Solution

Substitute $f(x)=x^2$ and $f(x+h)=(x+h)^2$ into the definition of the derivative:

$$
\begin{aligned}
f'(x) &= \lim_{h\to0}\frac{(x+h)^2 - x^2}{h} \\
&= \lim_{h\to0}\frac{x^2 + 2xh + h^2 - x^2}{h} \\
&= \lim_{h\to0}\frac{2xh + h^2}{h}.
\end{aligned}
$$

For $h\neq 0$, factor $h$ out of the numerator and cancel it with the denominator:

$$
\begin{aligned}
f'(x) &= \lim_{h\to0}\frac{h(2x + h)}{h} \\
&= \lim_{h\to0}(2x + h).
\end{aligned}
$$

Now evaluate the limit as $h\to 0$:

$$
f'(x) = 2x + 0 = 2x.
$$

**Comparison and role of the limit:**
- **Comparison with the power rule:** Applying the power rule $(x^n)' = nx^{n-1}$ for $n=2$ yields $2x^{2-1} = 2x$, matching the result from the definition.
- **Where the limit is used:** Algebraic simplification removes the $\frac{0}{0}$ indeterminate form for $h\neq 0$, reducing the difference quotient to $2x+h$. The limit is then used in the final step $\lim_{h\to 0}(2x+h) = 2x$ to send the increment $h$ to zero and eliminate the remaining $+h$ term.