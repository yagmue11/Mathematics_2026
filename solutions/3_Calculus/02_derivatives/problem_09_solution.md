### Problem 9. A Logarithm and the Chain Rule

For

$$
f(x)=\ln(x^2+1)
$$

compute the derivative. Then determine the sign of $f'(x)$ for $x<0$, $x=0$, and $x>0$, and describe qualitatively how the function behaves around zero.

#### Solution

Since $x^2+1 \ge 1 > 0$ for all $x\in\mathbb{R}$, the function is defined everywhere. Apply the chain rule with outer function $g(u)=\ln u$ ($g'(u)=\frac{1}{u}$) and inner function $u=x^2+1$ ($u'=2x$):

$$
\begin{aligned}
f'(x) &= \frac{1}{x^2+1} \cdot (2x) \\
&= \frac{2x}{x^2+1}.
\end{aligned}
$$

**Sign analysis of $f'(x)$:** Because the denominator $x^2+1$ is strictly positive for all $x\in\mathbb{R}$, the sign of $f'(x)$ matches the sign of the numerator $2x$:
- For $x < 0$: $f'(x) < 0$.
- For $x = 0$: $f'(0) = 0$.
- For $x > 0$: $f'(x) > 0$.

**Qualitative behavior around zero:** The function decreases on $(-\infty,0)$, levels off with a horizontal tangent at $(0,0)$, and increases on $(0,\infty)$, forming a smooth local (and global) minimum at $x=0$.