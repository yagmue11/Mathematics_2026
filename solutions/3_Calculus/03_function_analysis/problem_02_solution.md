### Problem 2. A Parabola from the Perspective of the Derivative

For $f(x)=x^2-4x+1$, find the minimum using the derivative. Compare the result with the vertex form and explain why both approaches lead to the same point.

#### Solution

**Using the derivative:**
Compute the first derivative:

$$f'(x) = 2x - 4 = 2(x-2).$$

Setting $f'(x) = 0$ gives $x = 2$. Since $f'(x) < 0$ for $x < 2$ and $f'(x) > 0$ for $x > 2$, $f$ decreases on $(-\infty, 2)$ and increases on $(2, \infty)$. Therefore, $f$ attains its global minimum at $x = 2$:

$$f(2) = 2^2 - 4(2) + 1 = -3.$$

The minimum point is $(2, -3)$.

**Comparison with the vertex form:**
Completing the square gives

$$f(x) = (x^2 - 4x + 4) - 4 + 1 = (x-2)^2 - 3.$$

Because $(x-2)^2 \ge 0$ for all $x \in \mathbb{R}$ with equality if and only if $x = 2$, the vertex of the upward-opening parabola is $(2, -3)$, giving the exact same minimum value $-3$ at $x = 2$.

**Why both approaches agree:** Geometrically, the vertex of a smooth upward-opening parabola is the unique point where the curve stops falling and begins rising, which is precisely where its tangent line is horizontal ($f'(x) = 0$).