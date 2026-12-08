### Problem 4. A Quotient and Domain Control

For

$$
f(x)=\frac{x^2+1}{x-1}
$$

determine the domain, compute the derivative, simplify the result, and explain why the restriction $x\neq1$ remains important.

#### Solution

**Domain:** Division by zero occurs when $x-1=0$, so the domain of $f$ is

$$
D_f = \mathbb{R} \setminus \{1\} = (-\infty,1) \cup (1,\infty).
$$

**Derivative and simplification:** For $x\neq 1$, apply the quotient rule $\left(\frac{u}{v}\right)' = \frac{u'v - uv'}{v^2}$ with $u(x)=x^2+1$ and $v(x)=x-1$:

$$
\begin{aligned}
f'(x) &= \frac{(2x)(x-1) - (x^2+1)(1)}{(x-1)^2} \\
&= \frac{2x^2 - 2x - x^2 - 1}{(x-1)^2} \\
&= \frac{x^2 - 2x - 1}{(x-1)^2}.
\end{aligned}
$$

**Importance of $x\neq 1$:** A function can only be differentiable at points where it is defined. Because $f(1)$ is undefined (the graph has a vertical asymptote at $x=1$), the derivative $f'(1)$ cannot exist, and the denominator $(x-1)^2$ in $f'(x)$ likewise vanishes at $x=1$.