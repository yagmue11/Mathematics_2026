### Exercise 4. Powers and Oscillation

Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

#### Solution

1. **Sequence $a_n = \left(\frac{2}{3}\right)^n$:** Converges monotonically to $0$. Because the base $r=\frac{2}{3}$ satisfies $0 < r < 1$, multiplying by $\frac{2}{3}$ at each step strictly decreases the positive terms toward $0$:

$$
\lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0.
$$

2. **Sequence $b_n = \left(\frac{3}{2}\right)^n$:** Diverges monotonically to $\infty$. Because the base $r=\frac{3}{2} > 1$, the terms grow without upper bound:

$$
\lim_{n\to\infty}\left(\frac{3}{2}\right)^n = \infty.
$$

3. **Sequence $c_n = (-1)^n$:** Diverges by bounded oscillation. The terms alternate between two distinct values: $c_{2k}=1$ for even $n$ and $c_{2k+1}=-1$ for odd $n$. Since two subsequences converge to different limits ($1 \neq -1$), the sequence has no limit.

4. **Sequence $d_n = \frac{(-1)^n}{n}$:** Converges to $0$ via damped oscillation. Although the sign alternates with every term, the magnitude shrinks to $0$. For all $n \ge 1$,

$$
-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}.
$$

Since $\lim_{n\to\infty}\left(-\frac{1}{n}\right) = \lim_{n\to\infty}\frac{1}{n} = 0$, the Squeeze Theorem implies

$$
\lim_{n\to\infty}\frac{(-1)^n}{n} = 0.
$$