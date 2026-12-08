### Exercise 9. One-Sided Limits and an Asymptote

Analyze the left-hand and right-hand limits of

$$
f(x)=\frac1{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

#### Solution

As $x$ approaches $2$, the numerator remains $1$ while the denominator $x-2$ approaches $0$:

- **Left-hand limit ($x\to 2^-$):** When $x < 2$, the denominator $x-2$ is negative and approaches $0$. Hence,

$$
\lim_{x\to 2^-}\frac{1}{x-2} = -\infty.
$$

- **Right-hand limit ($x\to 2^+$):** When $x > 2$, the denominator $x-2$ is positive and approaches $0$. Hence,

$$
\lim_{x\to 2^+}\frac{1}{x-2} = \infty.
$$

The two-sided limit $\lim_{x\to 2}\frac{1}{x-2}$ does not exist, both because the one-sided limits are infinite and because they tend toward opposite infinities ($-\infty \neq \infty$).

The line $x=2$ is a **vertical asymptote** of the graph of $f$. Geometrically, the graph is a hyperbola shifted $2$ units to the right:

- To the left of $x=2$, the branch falls steeply downward along the line $x=2$ toward $-\infty$.
- To the right of $x=2$, the branch rises steeply upward along the line $x=2$ toward $+\infty$.
- As $x\to\pm\infty$, $f(x)\to 0$, so the $x$-axis ($y=0$) serves as the horizontal asymptote.