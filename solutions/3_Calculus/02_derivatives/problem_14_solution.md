### Problem 14. Continuity and Differentiability of a Piecewise Function

Investigate the behavior at $x=0$ of

$$
f(x)=
\begin{cases}
x^2,&x\ge0, \\
ax,&x<0.
\end{cases}
$$

For which values of $a$ is the function continuous? For which values do the one-sided derivatives exist and agree? For which value of $a$ is the function differentiable? Explain why continuity alone is not sufficient.

#### Solution

1. **Continuity at $x=0$:** Compute the one-sided limits and the function value at $x=0$:

$$
\begin{aligned}
\lim_{x\to 0^-}f(x) &= \lim_{x\to 0^-}(ax) = 0, \\
\lim_{x\to 0^+}f(x) &= \lim_{x\to 0^+}(x^2) = 0, \\
f(0) &= 0^2 = 0.
\end{aligned}
$$

Since $\lim_{x\to 0^-}f(x) = \lim_{x\to 0^+}f(x) = f(0) = 0$ regardless of $a$, the function is continuous at $x=0$ for **all $a\in\mathbb{R}$**.

2. **One-sided derivatives at $x=0$:** Compute the left-hand and right-hand derivatives using difference quotients:

$$
\begin{aligned}
f'_-(0) &= \lim_{h\to 0^-}\frac{f(0+h)-f(0)}{h} = \lim_{h\to 0^-}\frac{ah - 0}{h} = a, \\
f'_+(0) &= \lim_{h\to 0^+}\frac{f(0+h)-f(0)}{h} = \lim_{h\to 0^+}\frac{h^2 - 0}{h} = \lim_{h\to 0^+}h = 0.
\end{aligned}
$$

Both one-sided derivatives exist for all $a\in\mathbb{R}$, and they agree ($f'_-(0) = f'_+(0)$) if and only if $a = 0$.

3. **Differentiability at $x=0$:** Because $f$ is continuous at $x=0$ for all $a$ and its one-sided derivatives agree only when $a=0$, $f$ is differentiable at $x=0$ solely for **$a = 0$** (with $f'(0)=0$).

**Why continuity alone is not sufficient:** Continuity ensures that the two branches meet without a gap at $(0,0)$ for every $a$. However, if $a\neq 0$, the left branch approaches $(0,0)$ with nonzero slope $a$ while the right branch arrives with slope $0$, creating a sharp corner (kink) where no unique tangent line exists.