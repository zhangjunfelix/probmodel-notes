## 2.6 Cumulative Distribution Functions (CDFs)

### Key Idea

A **cumulative distribution function (CDF)** gives the probability that a discrete random variable $X$ is **less than or equal to a certain value $x$**.  

Formally:

$$
F(x) \doteq P(X \le x)
$$

- $F(x)$ is called the **CDF**.
- $X$ is the **random variable**.
- $P(X \le x)$ is the **probability that $X$ takes a value less than or equal to $x$**.

**Plain-language interpretation:**  

> The CDF tells us the “running total” of probabilities. It accumulates all probabilities of $X$ being at or below $x$.



### Probability Mass Function (PMF) vs. CDF

- **PMF:** Gives the probability for each specific value of a discrete random variable.

  Example: a Bernoulli random variable $X$ (0 = failure, 1 = success) with parameter $\pi$:

  | $X$ | $P(X)$ |
  |---|---|
  | 0 | $1-\pi$ |
  | 1 | $\pi$ |

- **CDF:** Gives cumulative probability up to a value $x$.

  Example:

  $$
  F(x) = P(X \le x) =
  \begin{cases}
  0, & x < 0; \\
  1-\pi, & 0 \le x < 1; \\
  1, & x \ge 1
  \end{cases}
  $$

**Explanation of the equation:**

1. $x < 0$: $X$ cannot be less than 0 ⇒ $F(x) = 0$.
2. $0 \le x < 1$: Only the outcome $X=0$ is ≤ $x$ ⇒ $F(x) = P(X=0) = 1-\pi$.
3. $x \ge 1$: Both outcomes $X=0$ and $X=1$ are ≤ $x$ ⇒ $F(x) = P(X=0) + P(X=1) = 1$.

**Step-by-step example:**  

Suppose a fair coin is modeled as $X$ (0 = Tails, 1 = Heads, $\pi = 0.5$):

| $x$ | $F(x)$ Calculation | $F(x)$ Value |
|---|---|---|
| -1 | No outcomes ≤ -1 | 0 |
| 0 | Only $X=0$ ≤ 0 → $P(X=0) = 0.5$ | 0.5 |
| 1 | $X=0$ and $X=1$ ≤ 1 → $0.5 + 0.5$ | 1 |

This shows how **CDF accumulates probabilities**.


**Step Function Visualization (Figure 2.1)**

The CDF of a Bernoulli random variable is a **step function**:

- Flat at 0 until $x=0$
- Jumps to $1-\pi$ at $x=0$
- Jumps to 1 at $x=1$

**Interpretation:**  
The “jumps” correspond to the probabilities in the PMF.



### Monotonicity

- **Property:** The CDF always **increases or stays the same**; it never decreases.
- **Why:** Because as $x$ increases, you include more outcomes in $P(X \le x)$.
- **Example:**  
  For a fair coin: $F(-1)=0 \le F(0)=0.5 \le F(1)=1$.


### Quantile Function (Inverse CDF)

The **quantile function** maps a probability $p$ (0 ≤ p ≤ 1) to the **smallest $x$** such that $F(x) \ge p$:

$$
Q(p) = \min \{ x : F(x) \ge p \}
$$

**Example:** Bernoulli coin ($\pi=0.5$):

- $p=0.3$ → $Q(0.3) = 0$ (since $F(0)=0.5 ≥ 0.3$)
- $p=0.7$ → $Q(0.7) = 1$ (since $F(1)=1 ≥ 0.7$)

**Intuition:**  

> The quantile function tells us “what value of $X$ corresponds to this cumulative probability $p$?”

This is often used in **simulation and random sampling**.



### PMF Determines CDF and Vice Versa

- **From PMF → CDF:** Sum probabilities of all values ≤ $x$.  
  Example: $F(1) = P(X=0) + P(X=1)$.
- **From CDF → PMF:** Subtract consecutive values of $F(x)$:

$$
P(X=x) = F(x) - F(x^-)
$$

- $F(x^-)$ = CDF just below $x$

**Example:** Bernoulli variable, $F(0) = 1-\pi$, $F(1)=1$

$$
P(X=1) = F(1) - F(0) = 1 - (1-\pi) = \pi
$$



### Intuition and Language Example

- If $X$ = number of occurrences of a word in a corpus, $F(x)$ gives the probability that the word occurs **at most $x$ times**.
- If $X$ = number of “principal” outcomes in binomial draws, $F(1) = P(X ≤ 1)$ = probability that at most one draw is “principal”.
- CDF is useful for **thresholds** (e.g., “what is the probability that a rare event occurs ≤ k times?”).



### Summary of Terms in Section 2.6

| Term | Meaning | Example |
|---|---|---|
| CDF ($F(x)$) | Probability that $X \le x$ | Bernoulli: $F(0)=1-\pi$, $F(1)=1$ |
| PMF ($P(X=x)$) | Probability that $X = x$ | Bernoulli: $P(X=1)=\pi$, $P(X=0)=1-\pi$ |
| Quantile Function ($Q(p)$) | Smallest $x$ s.t. $F(x) ≥ p$ | Bernoulli: $p=0.3 → Q(0.3)=0$ |
| Step Function | Graphical representation of CDF | Bernoulli jumps at $x=0$ and $x=1$ |
| Monotonicity | CDF always increases | $F(-1)=0 ≤ F(0)=1-\pi ≤ F(1)=1$ |

