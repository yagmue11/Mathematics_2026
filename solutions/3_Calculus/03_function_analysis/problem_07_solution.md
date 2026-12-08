### Problem 7. A Trigonometric Function

On $[0,2\pi]$, find the intervals of monotonicity and the extrema of

$$
f(x)=\sin x+\cos x.
$$

Include the endpoints of the interval and compare the function values at the critical points and at the endpoints.

#### Solution

**First derivative and critical points:**
Compute $f'(x)$ on $[0, 2\pi]$:

$$
f'(x) = \cos x - \sin x.
$$

Setting $f'(x) = 0$ gives $\sin x = \cos x$. Since $\cos x = 0$ does not satisfy this equation, dividing by $\cos x$ yields $\tan x = 1$, whose solutions in $[0, 2\pi]$ are

$$
x_1 = \frac{\pi}{4}, \qquad x_2 = \frac{5\pi}{4}.
$$

**Sign analysis and monotonicity:**
- On $\left(0, \frac{\pi}{4}\right)$: $\cos x > \sin x \implies f'(x) > 0$ ($f$ is increasing on $\left[0, \frac{\pi}{4}\right]$).
- On $\left(\frac{\pi}{4}, \frac{5\pi}{4}\right)$: $\cos x < \sin x \implies f'(x) < 0$ ($f$ is decreasing on $\left[\frac{\pi}{4}, \frac{5\pi}{4}\right]$).
- On $\left(\frac{5\pi}{4}, 2\pi\right)$: $\cos x > \sin x \implies f'(x) > 0$ ($f$ is increasing on $\left[\frac{5\pi}{4}, 2\pi\right]$).

**Comparison of values at critical points and endpoints:**

| Point $x$ | Role | Value $f(x) = \sin x + \cos x$ |
|---|---|---|
| $0$ | Left endpoint | $\sin 0 + \cos 0 = 1$ |
| $\frac{\pi}{4}$ | Interior critical point | $\frac{\sqrt{2}}{2} + \frac{\sqrt{2}}{2} = \sqrt{2} \approx 1.414$ |
| $\frac{5\pi}{4}$ | Interior critical point | $-\frac{\sqrt{2}}{2} - \frac{\sqrt{2}}{2} = -\sqrt{2} \approx -1.414$ |
| $2\pi$ | Right endpoint | $\sin 2\pi + \cos 2\pi = 1$ |

**Classification of extrema on $[0, 2\pi]$:**
- **Global maximum:** $\sqrt{2}$ at $x = \frac{\pi}{4}$.
- **Global minimum:** $-\sqrt{2}$ at $x = \frac{5\pi}{4}$.
- **Boundary local minimum:** $1$ at $x = 0$ (since $f$ increases immediately to the right of $0$).
- **Boundary local maximum:** $1$ at $x = 2\pi$ (since $f$ increases immediately to the left of $2\pi$).