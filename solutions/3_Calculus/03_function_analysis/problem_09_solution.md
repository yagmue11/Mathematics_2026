### Problem 9. An Oblique Asymptote

Analyze the asymptotes of

$$
f(x)=\frac{x^2+1}{x-1}.
$$

Perform polynomial division and explain why the remainder term vanishes for large $|x|$.

#### Solution

**Domain:** $D_f = \mathbb{R} \setminus \{1\}$.

**Vertical asymptote:**
At $x = 1$, the numerator approaches $2$ while the denominator approaches $0$:

$$
\lim_{x\to 1^-}\frac{x^2+1}{x-1} = -\infty, \qquad \lim_{x\to 1^+}\frac{x^2+1}{x-1} = \infty.
$$

Thus, $x = 1$ is a vertical asymptote.

**Polynomial division and oblique asymptote:**
Divide $x^2 + 1$ by $x - 1$:

$$
x^2 + 1 = (x^2 - 1) + 2 = (x+1)(x-1) + 2.
$$

Dividing through by $x - 1$ (for $x \neq 1$) gives

$$
f(x) = x + 1 + \frac{2}{x-1}.
$$

Subtracting the linear part $y = x + 1$ yields the remainder term:

$$
f(x) - (x + 1) = \frac{2}{x-1}.
$$

Taking the limit as $x \to \pm\infty$:

$$
\lim_{x\to\pm\infty}\left(f(x) - (x+1)\right) = \lim_{x\to\pm\infty}\frac{2}{x-1} = 0.
$$

Therefore, the line $y = x + 1$ is an **oblique asymptote** as both $x \to \infty$ and $x \to -\infty$.

**Why the remainder term vanishes:** Because the degree of the numerator ($2$) exceeds the degree of the denominator ($1$) by $1$, polynomial division produces a linear quotient $x + 1$ and a constant remainder $2$. Dividing that constant remainder by the linear divisor $x - 1$ yields $\frac{2}{x-1}$, whose magnitude shrinks toward $0$ as $|x|$ grows without bound.