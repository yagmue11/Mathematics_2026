### Exercise 5. The Classical Limit Leading to the Number $e$

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

#### Solution

By the definition of Euler's number $e$, the sequence $a_n=\left(1+\frac{1}{n}\right)^n$ is strictly increasing and bounded above, and its limit is

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.718281828.
$$

Evaluating $a_n$ for selected values of $n$ illustrates this gradual approach:

| $n$ | Expression | Approximate Value |
|---|---|---|
| $1$ | $(1+1)^1$ | $2.00000$ |
| $10$ | $(1+0.1)^{10}$ | $2.59374$ |
| $100$ | $(1+0.01)^{100}$ | $2.70481$ |
| $1000$ | $(1+0.001)^{1000}$ | $2.71692$ |
| $10000$ | $(1+0.0001)^{10000}$ | $2.71815$ |

The numerical values increase steadily and approach $e \approx 2.71828$, agreeing with the first four decimal places by $n=10000$. However, computing a finite number of terms cannot establish a limit because limits describe asymptotic behavior for arbitrarily large $n$. A finite table cannot rule out that the sequence might eventually level off at a slightly different number, exceed $e$, or change behavior beyond the largest tested index.