### Exercise 14. A $0/0$ Limit with Trigonometry

Compute

$$
\lim_{x\to0}\frac{1-\cos x}{x^2}.
$$

Justify the result without using l'Hôpital's rule, using a trigonometric identity and the fundamental limit.

#### Solution

Multiply the numerator and denominator by $1+\cos x$ and apply the Pythagorean identity $1-\cos^2 x = \sin^2 x$:

$$
\begin{aligned}
\lim_{x\to0}\frac{1-\cos x}{x^2} &= \lim_{x\to0}\frac{(1-\cos x)(1+\cos x)}{x^2(1+\cos x)} \\
&= \lim_{x\to0}\frac{1-\cos^2 x}{x^2(1+\cos x)} \\
&= \lim_{x\to0}\frac{\sin^2 x}{x^2(1+\cos x)} \\
&= \lim_{x\to0}\left(\left(\frac{\sin x}{x}\right)^2 \cdot \frac{1}{1+\cos x}\right).
\end{aligned}
$$

Using $\lim_{x\to 0}\frac{\sin x}{x} = 1$ and $\lim_{x\to 0}\cos x = \cos 0 = 1$,

$$
\begin{aligned}
\lim_{x\to0}\frac{1-\cos x}{x^2} &= 1^2 \cdot \frac{1}{1+1} \\
&= \frac{1}{2}.
\end{aligned}
$$

Alternatively, applying the half-angle identity $1-\cos x = 2\sin^2\left(\frac{x}{2}\right)$ directly gives

$$
\lim_{x\to0}\frac{2\sin^2(x/2)}{x^2} = \frac{1}{2}\lim_{x\to0}\left(\frac{\sin(x/2)}{x/2}\right)^2 = \frac{1}{2}\cdot 1^2 = \frac{1}{2}.
$$