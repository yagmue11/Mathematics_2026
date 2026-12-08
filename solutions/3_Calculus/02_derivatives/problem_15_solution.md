### Problem 15. The Difference Quotient as a Check of the Derivative

Choose one function from the problem set and a point $x_0$ at which the derivative exists. Compute $f'(x_0)$ exactly, and then calculate

$$
\frac{f(x_0+h)-f(x_0)}h
$$

for $h=1$, $0.1$, and $0.01$. Compare the values with $f'(x_0)$ and explain why the difference quotient approaching a single number is consistent with the definition of the derivative, while a few computations do not replace a limit argument.

#### Solution

**Choice of function and point:** Select $f(x) = x^2 - 3x + 1$ from Problem 10 at the point $x_0 = 2$.

1. **Exact derivative:** From Problem 10, $f'(x) = 2x - 3$, so

$$
f'(2) = 2(2) - 3 = 1.
$$

2. **Difference quotients:** Note that $f(2) = 2^2 - 3(2) + 1 = -1$. Compute $\frac{f(2+h)-f(2)}{h}$ for $h=1$, $0.1$, and $0.01$:

- For $h = 1$:

$$
\frac{f(3)-f(2)}{1} = \frac{(3^2 - 3(3) + 1) - (-1)}{1} = \frac{1 - (-1)}{1} = 2.
$$

- For $h = 0.1$:

$$
\frac{f(2.1)-f(2)}{0.1} = \frac{(2.1^2 - 3(2.1) + 1) - (-1)}{0.1} = \frac{-0.89 - (-1)}{0.1} = \frac{0.11}{0.1} = 1.1.
$$

- For $h = 0.01$:

$$
\frac{f(2.01)-f(2)}{0.01} = \frac{(2.01^2 - 3(2.01) + 1) - (-1)}{0.01} = \frac{-0.9899 - (-1)}{0.01} = \frac{0.0101}{0.01} = 1.01.
$$

| $h$ | $f(2+h)$ | Difference Quotient $\frac{f(2+h)-f(2)}{h}$ |
|---|---|---|
| $1$ | $1$ | $2$ |
| $0.1$ | $-0.89$ | $1.1$ |
| $0.01$ | $-0.9899$ | $1.01$ |

**Comparison and explanation:** As $h$ shrinks toward $0$, the secant slopes $2$, $1.1$, and $1.01$ move steadily closer to the exact tangent slope $f'(2) = 1$, which is consistent with $f'(2) = \lim_{h\to 0}\frac{f(2+h)-f(2)}{h}$. However, three positive step sizes cannot replace a limit proof because:
1. They check only three specific values of $h > 0$ and ignore infinitely many smaller increments $0 < h < 0.01$ where a general function could oscillate or jump.
2. They test only $h > 0$ (the right-hand difference quotient) and provide no verification that the left-hand difference quotient ($h < 0$) approaches the same value.