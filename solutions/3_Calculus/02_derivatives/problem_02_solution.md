### Problem 2. Powers, Roots, and the Domain

For

$$
f(x)=2\sqrt{x}-\frac{3}{x^2}+x^{3/2}
$$

1. rewrite the function using powers,
2. determine the domain,
3. compute the derivative,
4. compare the domain of the function with the domain of its derivative.

#### Solution

1. **Rewriting using powers:** Using $\sqrt{x}=x^{1/2}$ and $\frac{1}{x^2}=x^{-2}$,

$$
f(x) = 2x^{1/2} - 3x^{-2} + x^{3/2}.
$$

2. **Domain of $f$:** The terms $\sqrt{x}$ and $x^{3/2} = (\sqrt{x})^3$ require $x \ge 0$, while $\frac{3}{x^2}$ requires $x \neq 0$. Combining these conditions gives

$$
D_f = (0, \infty).
$$

3. **Derivative of $f$:** Apply the power rule to each term for $x > 0$:

$$
\begin{aligned}
f'(x) &= 2\cdot\frac{1}{2}x^{-1/2} - 3(-2)x^{-3} + \frac{3}{2}x^{1/2} \\
&= x^{-1/2} + 6x^{-3} + \frac{3}{2}x^{1/2} \\
&= \frac{1}{\sqrt{x}} + \frac{6}{x^3} + \frac{3}{2}\sqrt{x}.
\end{aligned}
$$

4. **Comparison of domains:** In $f'(x)$, the terms $\frac{1}{\sqrt{x}}$ and $\frac{6}{x^3}$ require $x > 0$ and $x \neq 0$, while $\sqrt{x}$ requires $x \ge 0$. Thus,

$$
D_{f'} = (0, \infty).
$$

Here, the domain of $f'$ is identical to the domain of $f$ ($D_{f'} = D_f = (0,\infty)$) because the boundary point $x=0$ was already excluded from $D_f$ due to division by $x^2$.