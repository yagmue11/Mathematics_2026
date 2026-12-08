### Problem 3. The Product Rule — Why Is It Needed?

For

$$
f(x)=(x^2+1)e^x
$$

compute the derivative. Then compare the correct result with the incorrect idea

$$
f'(x)\stackrel{?}{=}(2x)e^x
$$

and explain which term is missing.

#### Solution

Since $f(x)$ is a product of $u(x)=x^2+1$ and $v(x)=e^x$, apply the product rule $(uv)' = u'v + uv'$:

$$
\begin{aligned}
f'(x) &= (x^2+1)'e^x + (x^2+1)(e^x)' \\
&= 2xe^x + (x^2+1)e^x \\
&= (x^2+2x+1)e^x \\
&= (x+1)^2 e^x.
\end{aligned}
$$

**Comparison and missing term:** The incorrect expression $(2x)e^x$ differentiates only the first factor $x^2+1$ while treating $e^x$ as a constant. Because both factors depend on $x$ and vary simultaneously, the product rule requires adding the second term $(x^2+1)(e^x)' = (x^2+1)e^x$, which accounts for the rate of change of the exponential factor.