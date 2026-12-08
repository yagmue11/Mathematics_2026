### Problem 12. Several Rules at Once

For

$$
f(x)=(x^2+1)^3e^x
$$

compute the derivative. Before calculating, write down a plan: which rule applies to the whole expression and which rule applies to one of its factors. Finally, organize the result by factoring out common factors.

#### Solution

**Plan:**
1. The overall structure of $f(x)$ is a product of two functions, $u(x)=(x^2+1)^3$ and $v(x)=e^x$, so apply the **product rule** first.
2. Differentiating the first factor $u(x)=(x^2+1)^3$ requires the **chain rule** (outer power $w^3$, inner polynomial $x^2+1$).
3. Differentiating the second factor $v(x)=e^x$ uses the basic exponential rule $(e^x)'=e^x$.

**Calculation:**

$$
\begin{aligned}
f'(x) &= \left((x^2+1)^3\right)' e^x + (x^2+1)^3 (e^x)' \\
&= 3(x^2+1)^2(2x)e^x + (x^2+1)^3 e^x \\
&= 6x(x^2+1)^2 e^x + (x^2+1)^3 e^x.
\end{aligned}
$$

**Factoring out common factors:** Factor out $(x^2+1)^2 e^x$:

$$
\begin{aligned}
f'(x) &= (x^2+1)^2 e^x \left(6x + (x^2+1)\right) \\
&= (x^2+1)^2(x^2+6x+1)e^x.
\end{aligned}
$$