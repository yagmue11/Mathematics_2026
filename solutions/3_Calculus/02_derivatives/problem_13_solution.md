### Problem 13. A Multi-Layer Composition

For

$$
f(x)=e^{\sin(x^2)}
$$

compute the derivative. First write the layers

$$
x\longrightarrow x^2\longrightarrow \sin(x^2)\longrightarrow e^{\sin(x^2)}
$$

and explain why differentiation moves through them in the reverse order.

#### Solution

**Layers of composition:**

$$
x \longrightarrow u = x^2 \longrightarrow v = \sin u \longrightarrow y = e^v.
$$

**Calculation:** Apply the chain rule sequentially from the outermost layer to the innermost layer:

$$
\begin{aligned}
f'(x) &= \frac{dy}{dv} \cdot \frac{dv}{du} \cdot \frac{du}{dx} \\
&= e^{\sin(x^2)} \cdot \cos(x^2) \cdot 2x \\
&= 2x\cos(x^2)e^{\sin(x^2)}.
\end{aligned}
$$

**Why differentiation moves in reverse order:** The value of $f(x)$ is produced by applying $x^2$ first, then $\sin$, and finally the exponential function $e^{(\cdot)}$ on the outside. To differentiate $f(x)$ with respect to $x$, one must first differentiate the outermost operation ($e^v$) while keeping its interior argument $v=\sin(x^2)$ intact, and then successively peel off each inner layer ($\sin u$, then $x^2$) until reaching the independent variable $x$.