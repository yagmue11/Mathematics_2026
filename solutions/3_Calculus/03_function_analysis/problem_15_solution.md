### Problem 15. Find the Error in the Monotonicity Analysis

For the function

$$
f(x)=x^3-3x
$$

the derivative was correctly computed as

$$
f'(x)=3(x-1)(x+1).
$$

However, a student wrote the following conclusion:

> The derivative is positive between its zeros and negative outside them. Therefore, the function is decreasing on $(-\infty,-1)\cup(1,\infty)$, increasing on $(-1,1)$, has a local minimum at $x=-1$, and a local maximum at $x=1$.

1. Without differentiating again, explain why merely identifying the zeros of the derivative does not justify the stated sign chart, and find the error in the student's reasoning.
2. Construct the correct sign chart for $f'(x)$.
3. Give the correct intervals of monotonicity and the character of the extrema.
4. In each of the three intervals, choose one simple test point and show that the sign of the derivative confirms your classification.

#### Solution

**1. Diagnosis of the error:**
Finding the zeros $x = -1$ and $x = 1$ of $f'(x)$ only divides the real line into the three intervals $(-\infty, -1)$, $(-1, 1)$, and $(1, \infty)$ on which $f'$ keeps a constant sign; it does not by itself tell whether those signs are positive or negative.

The student's error lies in reversing the sign pattern of the quadratic $f'(x) = 3(x-1)(x+1) = 3x^2 - 3$. Because its leading coefficient $3$ is positive, the parabola opens upward: it is **positive** outside its roots ($|x| > 1$) and **negative** between its roots ($-1 < x < 1$), which is the exact opposite of what the student claimed.

**2. Correct sign chart for $f'(x) = 3(x-1)(x+1)$:**

| Interval | Sign of $(x+1)$ | Sign of $(x-1)$ | Sign of $f'(x) = 3(x-1)(x+1)$ | Behavior of $f(x)$ |
|---|---|---|---|---|
| $(-\infty, -1)$ | $-$ | $-$ | $+$ | Strictly increasing |
| $(-1, 1)$ | $+$ | $-$ | $-$ | Strictly decreasing |
| $(1, \infty)$ | $+$ | $+$ | $+$ | Strictly increasing |

**3. Correct monotonicity and extrema:**
- **Strictly increasing:** on $(-\infty, -1)$ and on $(1, \infty)$.
- **Strictly decreasing:** on $(-1, 1)$.
- **Local maximum:** at $x = -1$ ($f'$ changes from $+$ to $-$), with value $f(-1) = (-1)^3 - 3(-1) = 2$.
- **Local minimum:** at $x = 1$ ($f'$ changes from $-$ to $+$), with value $f(1) = 1^3 - 3(1) = -2$.

**4. Verification with test points:**
- On $(-\infty, -1)$, test $x = -2$:

$$
f'(-2) = 3(-2 - 1)(-2 + 1) = 3(-3)(-1) = 9 > 0 \quad (\text{increasing}).
$$

- On $(-1, 1)$, test $x = 0$:

$$
f'(0) = 3(0 - 1)(0 + 1) = 3(-1)(1) = -3 < 0 \quad (\text{decreasing}).
$$

- On $(1, \infty)$, test $x = 2$:

$$
f'(2) = 3(2 - 1)(2 + 1) = 3(1)(3) = 9 > 0 \quad (\text{increasing}).
$$