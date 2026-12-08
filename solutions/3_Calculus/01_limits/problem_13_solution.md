### Exercise 13. Fundamental Trigonometric Limit

Using

$$
\lim_{x\to0}\frac{\sin x}{x}=1,
$$

compute

$$
\lim_{x\to0}\frac{\sin5x}{x},\qquad \lim_{x\to0}\frac{\sin2x}{\sin3x}.
$$

In each case, show how you reduce the expression to the fundamental limit.

#### Solution

For the first limit, multiply and divide by $5$ to match the argument $5x$ of the sine function:

$$
\lim_{x\to0}\frac{\sin 5x}{x} = \lim_{x\to0}\left(5\cdot\frac{\sin 5x}{5x}\right).
$$

Substituting $u = 5x$ (so $u\to 0$ as $x\to 0$) yields

$$
\begin{aligned}
\lim_{x\to0}\frac{\sin 5x}{x} &= 5\lim_{u\to 0}\frac{\sin u}{u} \\
&= 5\cdot 1 \\
&= 5.
\end{aligned}
$$

For the second limit, divide both the numerator and denominator by $x$ (for $x\neq 0$) and adjust the constants to match the arguments $2x$ and $3x$:

$$
\begin{aligned}
\lim_{x\to0}\frac{\sin 2x}{\sin 3x} &= \lim_{x\to0}\frac{\frac{\sin 2x}{x}}{\frac{\sin 3x}{x}} \\
&= \lim_{x\to0}\frac{2\cdot\frac{\sin 2x}{2x}}{3\cdot\frac{\sin 3x}{3x}}.
\end{aligned}
$$

Using $\lim_{x\to 0}\frac{\sin 2x}{2x} = 1$ and $\lim_{x\to 0}\frac{\sin 3x}{3x} = 1$ gives

$$
\begin{aligned}
\lim_{x\to0}\frac{\sin 2x}{\sin 3x} &= \frac{2\cdot 1}{3\cdot 1} \\
&= \frac{2}{3}.
\end{aligned}
$$