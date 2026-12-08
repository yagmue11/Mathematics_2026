### Exercise 10. Continuity of a Piecewise Function

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

#### Solution

A function $f$ is continuous at $x=2$ if and only if

$$
\lim_{x\to 2^-}f(x) = \lim_{x\to 2^+}f(x) = f(2).
$$

Compute the three quantities separately:

1. **Left-hand limit:** For $x < 2$, $f(x)=ax+1$, so

$$
\lim_{x\to 2^-}f(x) = \lim_{x\to 2^-}(ax+1) = 2a+1.
$$

2. **Right-hand limit:** For $x > 2$, $f(x)=x^2-1$, so

$$
\lim_{x\to 2^+}f(x) = \lim_{x\to 2^+}(x^2-1) = 2^2-1 = 3.
$$

3. **Function value:** At $x=2$, the second branch applies ($x\ge 2$), giving

$$
f(2) = 2^2-1 = 3.
$$

The right-hand limit and the function value already agree ($\lim_{x\to 2^+}f(x)=f(2)=3$). For continuity at $x=2$, the left-hand limit must equal this common value:

$$
2a+1 = 3 \implies 2a = 2 \implies a = 1.
$$

Thus, $f$ is continuous at $x=2$ when $a=1$.