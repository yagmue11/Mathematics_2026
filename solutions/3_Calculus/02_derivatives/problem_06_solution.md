### Problem 6. Product Rule and Trigonometry

For

$$
f(x)=x\sin x+\cos x
$$

compute the derivative and simplify the result. Then compute $f'(0)$ and interpret the direction of the tangent line at that point.

#### Solution

Apply the sum rule to $x\sin x$ and $\cos x$, using the product rule on the first term:

$$
\begin{aligned}
f'(x) &= (x)'\sin x + x(\sin x)' + (\cos x)' \\
&= 1\cdot\sin x + x\cos x - \sin x \\
&= x\cos x.
\end{aligned}
$$

Evaluate the derivative at $x=0$:

$$
f'(0) = 0 \cdot \cos 0 = 0 \cdot 1 = 0.
$$

**Geometric interpretation:** Since $f'(0)=0$, the tangent line to the graph at $(0,1)$ has slope $0$, meaning it is horizontal (parallel to the $x$-axis).