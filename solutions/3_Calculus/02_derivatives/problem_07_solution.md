### Problem 7. A Trigonometric Composition

For

$$
f(x)=\sin(x^2+1)
$$

compute the derivative. Explicitly identify the outer function, the inner function, and the derivative of the inner function. Finally, determine the sign of $f'(0)$.

#### Solution

Identify the components of the composition $f(x) = g(h(x))$:
- **Outer function:** $g(u) = \sin u$, with derivative $g'(u) = \cos u$.
- **Inner function:** $u = h(x) = x^2 + 1$.
- **Derivative of the inner function:** $h'(x) = 2x$.

Apply the chain rule $f'(x) = g'(h(x)) \cdot h'(x)$:

$$
\begin{aligned}
f'(x) &= \cos(x^2+1) \cdot 2x \\
&= 2x\cos(x^2+1).
\end{aligned}
$$

Evaluate at $x=0$:

$$
f'(0) = 2(0)\cos(0^2+1) = 0.
$$

**Sign of $f'(0)$:** The value $f'(0) = 0$ is neither positive nor negative (it is zero, indicating a horizontal tangent at $x=0$).