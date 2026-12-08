### Problem 5. The Chain Rule as Working Through Layers

For

$$
f(x)=(3x^2-2x+1)^5
$$

identify the inner and outer functions, compute their derivatives, and combine the result according to the chain rule. Explain the origin of the additional factor.

#### Solution

Decompose $f(x) = g(h(x))$ into two layers:
- **Outer function:** $g(u) = u^5$, with derivative $g'(u) = 5u^4$.
- **Inner function:** $u = h(x) = 3x^2 - 2x + 1$, with derivative $h'(x) = 6x - 2$.

Combine these using the chain rule $f'(x) = g'(h(x)) \cdot h'(x)$:

$$
\begin{aligned}
f'(x) &= 5(3x^2-2x+1)^4 \cdot (6x-2) \\
&= 10(3x-1)(3x^2-2x+1)^4.
\end{aligned}
$$

**Origin of the additional factor:** The derivative $g'(u)=5u^4$ measures how fast the outer power changes with respect to the intermediate quantity $u$, not with respect to $x$. Multiplying by $h'(x)=6x-2$ converts the rate of change per unit change in $u$ into the rate of change per unit change in $x$.