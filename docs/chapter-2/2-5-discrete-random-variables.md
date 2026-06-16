## 2.5 Discrete Random Variables and Probability Mass Functions

### 1. What Is a Discrete Random Variable?

A **discrete random variable** $X$ is a function from the sample space $\Omega$ to a **finite or countably infinite set of numbers**.

- It assigns a number to each possible outcome in the sample space.
- Formally, for each $x$ in the range of $X$, we define the event:

$$
A = \{\omega \in \Omega : X(\omega) = x\}
$$

Then the probability of $X$ taking the value $x$ is:

$$
P(X = x) = P(A)
$$

**Intuition:** A random variable summarizes the aspect of the outcome that we care about. It may group multiple outcomes together if they share the same feature of interest.

---





**More on Random Variables**

In the context of **probabilistic modeling**, the term **random variable** can be understood like this:



**1. Basic Idea**

A **random variable** is a **function** that assigns a number to each possible outcome in the sample space of an experiment.

* The “random” part refers to the fact that which outcome occurs is uncertain.
* The “variable” part refers to the fact that the value depends on the outcome.

Formally, if:

$$
\Omega = \text{set of all possible outcomes}
$$

then a random variable $X$ is a function:

$$
X : \Omega \to \mathbb{R}
$$

so that each outcome $\omega \in \Omega$ gets mapped to a number $X(\omega)$.



**2. Why It Is Useful**

* A random variable **summarizes an outcome** into something we can work with mathematically.
* Instead of dealing with all possible details of the sample space, we focus on a **feature of interest**.

**Example:**
Suppose we flip two coins:

$$
\Omega = {HH, HT, TH, TT}
$$

We can define a random variable $X$ = number of heads. Then:

| Outcome | $X$ |
| ------- | --- |
| HH      | 2   |
| HT      | 1   |
| TH      | 1   |
| TT      | 0   |

* Here, $X$ captures **how many heads appear**.
* We don’t care about the exact order (HT vs TH); both are mapped to the same value.



**3. Key Intuition**

1. **Random:** The outcome is uncertain; different results can occur.
2. **Variable:** The number assigned depends on which outcome occurs.
3. **Function:** Formally, it is a mapping from outcomes to numbers.
4. **Focus:** A random variable lets us focus on the **aspect of interest** rather than all details.



**4. Connection to Discrete Random Variables**

* A **discrete random variable** has **separate, countable values**.
* Example: number of successes, number of heads, or word-order counts.
* You can assign a probability to each possible value using a **probability mass function (PMF)**.



**Summary in plain language:**

> A random variable is a way to convert uncertain, random outcomes into numerical values we can work with. It acts as a bridge between the **raw sample space** and the **mathematical probabilities** we want to calculate.





---



**A simple diagram: sample space → random variable values**

Suppose we flip two coins.

The sample space is:

$$
\Omega = \{HH, HT, TH, TT\}
$$

Now define a random variable $X$ as:

```text
X = the number of Heads
````

Then the mapping is:

```text
Sample space outcome        Random variable value
HH                          X(HH) = 2
HT                          X(HT) = 1
TH                          X(TH) = 1
TT                          X(TT) = 0
```

We can visualize this as:

```text
            HH  -------->  2
            HT  -------->  1
X: Ω → ℝ
            TH  -------->  1
            TT  -------->  0
```

This means:

* the **sample space** contains the original outcomes;
* the **random variable** $X$ assigns a number to each outcome;
* different outcomes can be mapped to the **same value**.

For example:

$$
X(HT) = 1
$$

and:

$$
X(TH) = 1
$$

So although $HT$ and $TH$ are different outcomes, they are treated the same by $X$ because both contain exactly one Head.


So the random variable turns raw outcomes into numerical values that we can assign probabilities to.


Here is an even shorter version:

$$
\Omega = \{HH, HT, TH, TT\}
$$

Define $X$ = number of Heads.

$$
X(HH)=2,\quad X(HT)=1,\quad X(TH)=1,\quad X(TT)=0
$$

So:

```text
HH, HT, TH, TT   →   2, 1, 1, 0
````

This shows that a random variable maps outcomes in the sample space to numbers.









---


### $A = {\omega \in \Omega : X(\omega) = x}$

This equation defines an **event** from a random variable.

$$
A = {\omega \in \Omega : X(\omega) = x}
$$

Read it slowly as:

> $A$ is the set of all outcomes $\omega$ in the sample space $\Omega$ such that the random variable $X$ maps $\omega$ to the value $x$.

Or more simply:

> $A$ contains all original outcomes whose $X$ value is $x$.

### Breaking it down

| Symbol              | Meaning                                                  |
| ------------------- | -------------------------------------------------------- |
| $\Omega$            | the sample space; all possible outcomes                  |
| $\omega$            | one particular outcome inside $\Omega$                   |
| $\omega \in \Omega$ | $\omega$ is an outcome in the sample space               |
| $X$                 | a random variable                                        |
| $X(\omega)$         | the value assigned by $X$ to outcome $\omega$            |
| $x$                 | one possible value of $X$                                |
| $A$                 | the event containing all outcomes whose $X$ value is $x$ |

The colon `:` means **“such that”**.

So:

$$
{\omega \in \Omega : X(\omega) = x}
$$

means:

> the set of all $\omega$ in $\Omega$ such that $X(\omega)$ equals $x$.

### Example

Suppose:

$$
\Omega = {pp, pi, ip, ii}
$$

and $X$ counts how many times $p$ occurs.

| Outcome $\omega$ | $X(\omega)$ |
| ---------------- | ----------: |
| $pp$             |           2 |
| $pi$             |           1 |
| $ip$             |           1 |
| $ii$             |           0 |

Now suppose we choose:

$$
x = 1
$$

Then $A$ is:

$$
A = {\omega \in \Omega : X(\omega) = 1}
$$

This means:

> Find all outcomes where the number of $p$ outcomes is 1.

Those outcomes are:

$$
pi
$$

and:

$$
ip
$$

So:

$$
A = {pi, ip}
$$

### Plain-English version

The equation:

$$
A = {\omega \in \Omega : X(\omega) = x}
$$

means:

> To find the event $A$, collect all outcomes in the sample space that have the same value $x$ under the random variable $X$.

In the example:

$$
A = {pi, ip}
$$

because both $pi$ and $ip$ are mapped to the value 1 by $X$.





---


### More on Discrete Random Variables

A **discrete random variable** is easier to understand if we separate the phrase into three parts.

**1. Plain-language explanation**

A **random variable** is not really “random” in the sense that the function itself changes randomly.

Instead, the **outcome is random**, and the random variable gives a **number** to that outcome.

In simple terms:

> A discrete random variable is a rule that takes each possible outcome and turns it into a number.

For example, suppose we observe two tokens of the binomial pair:

```text 
p = principal and interest
i = interest and principal
```

The sample space is:

$$
\Omega = {pp, pi, ip, ii}
$$

Now define a random variable $X$:

```text 
X = the number of p outcomes
```

Then:

| Outcome $\omega$ | Meaning           | $X(\omega)$ |
| ---------------- | ----------------- | ----------: |
| $pp$             | two $p$ outcomes  |           2 |
| $pi$             | one $p$ outcome   |           1 |
| $ip$             | one $p$ outcome   |           1 |
| $ii$             | zero $p$ outcomes |           0 |

So $X$ does not give us the full original outcome. It gives us a **summary** of the outcome.

For example:

$$
X(pp) = 2
$$

means:

> If the outcome is $pp$, then the value of $X$ is 2.

And:

$$
X(pi) = 1
$$

means:

> If the outcome is $pi$, then the value of $X$ is 1.

The random variable helps us focus on one feature of the outcome:

```text 
How many times does p occur?
```

It ignores other information that may not matter for the current question.

For example, $pi$ and $ip$ are different outcomes, but they both have the same value:

$$
X(pi) = 1
$$

$$
X(ip) = 1
$$

So $X$ groups them together.

**2. Why is it called “discrete”?**

A random variable is **discrete** when its possible values are separate and countable.

For example:

$$
X = 0, 1, 2
$$

These values are separate. There is no value like:

$$
1.37
$$

in this example.

So this is discrete.

Other examples of discrete random variables:

| Random Variable                     | Possible Values              |
| ----------------------------------- | ---------------------------- |
| number of heads in 3 coin flips     | $0,1,2,3$                    |
| number of correct answers on a test | $0,1,2,\dots,n$              |
| whether a response is correct       | $0,1$                        |
| which syntactic category appears    | noun, verb, adjective, etc.  |
| which referent is chosen            | object 1, object 2, object 3 |

In language research, many variables are discrete because they involve categories or counts.

**3. Mathematical explanation**

Mathematically, a discrete random variable $X$ is a function from the sample space $\Omega$ to a finite or countably infinite set of values.

We can write:

$$
X: \Omega \rightarrow \mathbb{R}
$$

This means:

> $X$ maps each outcome in $\Omega$ to a real number.

More explicitly:

$$
\omega \in \Omega
$$

means:

> $\omega$ is one possible outcome in the sample space.

Then:

$$
X(\omega)
$$

means:

> the value assigned to outcome $\omega$ by the random variable $X$.

In the binomial example:

$$
\Omega = {pp, pi, ip, ii}
$$

and:

$$
X(pp) = 2
$$

$$
X(pi) = 1
$$

$$
X(ip) = 1
$$

$$
X(ii) = 0
$$

So the range of $X$ is:

$$
{0,1,2}
$$

The **range** means the set of possible values that $X$ can take.

**4. Random variable vs. sample space**

This distinction is very important.

The **sample space** contains the original outcomes:

$$
\Omega = {pp, pi, ip, ii}
$$

The **random variable** maps those outcomes to values:

$$
X: {pp, pi, ip, ii} \rightarrow {0,1,2}
$$

So:

| Level           | Example            | Meaning                         |
| --------------- | ------------------ | ------------------------------- |
| sample space    | ${pp, pi, ip, ii}$ | original possible outcomes      |
| random variable | $X$                | a rule for summarizing outcomes |
| values of $X$   | ${0,1,2}$          | possible numerical summaries    |

A random variable is therefore a bridge between:

```text 
real outcomes
```

and:

```text 
numbers we can calculate with
```

**5. From random variable to probability**

Once we define $X$, we can ask:

$$
P(X = x)
$$

This means:

> What is the probability that the random variable $X$ has value $x$?

For example:

$$
P(X = 1)
$$

means:

> What is the probability that exactly one $p$ occurs?

From the sample space:

$$
\Omega = {pp, pi, ip, ii}
$$

The outcomes with $X = 1$ are:

$$
{pi, ip}
$$

So:

$$
P(X = 1) = P({pi, ip})
$$

If all four original outcomes are equally likely:

$$
P(pp)=P(pi)=P(ip)=P(ii)=\frac{1}{4}
$$

then:

$$
P(X=1)=P(pi)+P(ip)
$$

$$
P(X=1)=\frac{1}{4}+\frac{1}{4}=\frac{1}{2}
$$

**6. The formal definition again**

Now the formal definition should be clearer:

$$
A = {\omega \in \Omega : X(\omega) = x}
$$

This means:

> $A$ is the set of all outcomes $\omega$ in the sample space $\Omega$ whose random-variable value is $x$.

Then:

$$
P(X=x)=P(A)
$$

This means:

> The probability that $X$ equals $x$ is the probability of all outcomes that $X$ maps to $x$.

For $x=1$:

$$
A = {pi, ip}
$$

So:

$$
P(X=1)=P({pi,ip})
$$

**7. A very simple summary**

```text 
Sample space:
all possible outcomes

Random variable:
a rule that gives each outcome a value

Discrete random variable:
a random variable whose values are separate and countable

Probability mass function:
the probability of each value of the random variable
```

The key idea is:

> A discrete random variable lets us turn complex outcomes into countable values that we can assign probabilities to.

















---






### 2. Example: Two Tokens of an English Binomial

Suppose we draw two tokens from the binomial pair $\{p, i\}$:

```text
p = principal and interest
i = interest and principal
````

The sample space is:

$$
\Omega = {pp, pi, ip, ii}
$$

Define a random variable $X$:

```text
X = total number of p outcomes
```

| $\omega$ | $X(\omega)$ | Probability of outcome |
| -------- | ----------: | ---------------------: |
| $pp$     |           2 |          $\frac{1}{4}$ |
| $pi$     |           1 |          $\frac{1}{4}$ |
| $ip$     |           1 |          $\frac{1}{4}$ |
| $ii$     |           0 |          $\frac{1}{4}$ |

The value $X = 1$ occurs in two outcomes: $ pi $ and $ip$

So:

$$
P(X = 1) = P(pi) + P(ip)
$$

Since:

$$
P(pi) = \frac{1}{4}
$$

and:

$$
P(ip) = \frac{1}{4}
$$

we get:

$$
P(X = 1) = \frac{1}{4} + \frac{1}{4} = \frac{1}{2}
$$

The probability mass function of $X$ is therefore:

| Value of $X$ | Meaning          |   Probability |
| ------------ | ---------------- | ------------: |
| $0$          | no $p$ outcome   | $\frac{1}{4}$ |
| $1$          | one $p$ outcome  | $\frac{1}{2}$ |
| $2$          | two $p$ outcomes | $\frac{1}{4}$ |

---

### 3. Probability Mass Function

A **probability mass function**, often abbreviated as **PMF**, maps each value of a discrete random variable to its probability.

In simple words:

```text
A PMF tells us how much probability belongs to each possible value of X.
```

For the binomial example:

$$
P(X = 0) = \frac{1}{4}
$$

$$
P(X = 1) = \frac{1}{2}
$$

$$
P(X = 2) = \frac{1}{4}
$$

These probabilities must add up to 1:

$$
\frac{1}{4} + \frac{1}{2} + \frac{1}{4} = 1
$$

So the PMF is a proper probability distribution over the possible values of $X$.

---


### A primer: PMF VS. PDF

**Probability Mass Function (PMF)**

* **Definition:** A PMF assigns a probability to each value of a **discrete random variable**.
* **Use:** Works for **discrete outcomes**, e.g., coin flips, number of successes, word choices.
* **Equation:**
  $$
  P(X = x)
  $$
  gives the probability that the random variable $X$ takes value $x$.
* **Properties:**

  1. $0 \le P(X=x) \le 1$
  2. Sum over all possible $x$ equals 1 (**properness**):
     $$
     \sum_x P(X=x) = 1
     $$
* **Example:** Two token draws from a binomial pair ${p, i}$:

| Outcome | $X$ = # of “p” | $P(X=x)$ |
| ------- | -------------- | -------- |
| pp      | 2              | 1/4      |
| pi      | 1              | 1/4      |
| ip      | 1              | 1/4      |
| ii      | 0              | 1/4      |

* **Intuition:** PMF tells you **how probability is distributed across specific, discrete values**.



**Probability Density Function (PDF)**

* **Definition:** A PDF is a function for a **continuous random variable**. It does **not give probabilities for exact values** because for continuous variables, $P(X=x) = 0$.

* **Use:** Works for continuous outcomes, e.g., reaction time, height, acoustic measurements.

* **Property:** The **area under the PDF curve** over an interval gives the probability:
  $$
  P(a \le X \le b) = \int_a^b f(x) dx
  $$
  where $f(x)$ is the PDF.

* **Normalization:**
  $$
  \int_{-\infty}^{\infty} f(x) dx = 1
  $$

* **Example:** If $X$ = reaction time in seconds:

  * PDF might peak at 0.5 s (most likely response time).
  * Probability that $0.4 \le X \le 0.6$ s = area under the curve from 0.4 to 0.6.

* **Intuition:** PDF shows **density of probability across a continuous range**, unlike PMF which assigns exact probabilities to discrete points.



**Key Differences**

| Feature                   | PMF                          | PDF                                |
| ------------------------- | ---------------------------- | ---------------------------------- |
| Variable type             | Discrete                     | Continuous                         |
| Probability at a point    | Non-zero                     | Zero                               |
| Probability over interval | Sum of probabilities         | Area under curve                   |
| Notation                  | $P(X=x)$                     | $f(x)$                             |
| Examples                  | Number of heads, word choice | Reaction time, height, temperature |



---



### Why $P(X=x)=0$ for a Continuous Random Variable

For a **continuous random variable**, there are infinitely many possible values.

For example, suppose $X$ is reaction time in seconds. In theory, $X$ could be:

$$
0.5
$$

or:

$$
0.51
$$

or:

$$
0.501
$$

or:

$$
0.5001
$$

or:

$$
0.500000001
$$

and so on.

There are infinitely many possible values between any two numbers.

Therefore, probability is not assigned to one exact point, such as:

$$
X = 0.5
$$

Instead, probability is assigned to an **interval**, such as:

$$
0.4 \le X \le 0.6
$$

For a continuous variable:

$$
P(X=x)=0
$$

because a single exact point has **no width**.

A probability density function gives probability through **area**:

$$
P(a \le X \le b) = \int_a^b f(x)dx
$$

If the interval has no width, such as from $x$ to $x$, then the area is zero:

$$
P(X=x) = P(x \le X \le x)
$$

$$
= \int_x^x f(t)dt
$$

$$
= 0
$$



**$P(X = x)$**
- **Meaning:** Probability that the random variable $X$ takes the exact value $x$.
- **Context:** For continuous variables, a single point has no width, so this probability is zero.

**$P(x \le X \le x)$**
- **Meaning:** Probability that $X$ falls in the interval from $x$ to $x$.
- **Explanation:** The interval has no width, so it represents only the single point $x$.

**$\int_x^x f(t) dt$**
- **Meaning:** Integral of the probability density function $f(t)$ from $x$ to $x$.
- **Components:**
  - $f(t)$: the probability density function (PDF); gives “density” of probability at each point $t$.
  - $dt$: infinitesimal width of the interval over which we accumulate probability.
  - **Limits of integration $x$ to $x$:** the start and end of the interval; here, no width ($x - x = 0$).
- **Interpretation:** Area under the curve of $f(t)$ over a zero-width interval, which equals 0.




This does **not** mean that the value $x$ is impossible. It only means that the probability of getting **exactly** one infinitely precise value is zero.

For continuous variables, probability becomes meaningful over intervals.










---

### 4. What the Random Variable Does

The original sample space is:

$$
\Omega = {pp, pi, ip, ii}
$$

But the random variable $X$ does not preserve every detail of the sample space.

It only keeps the information we care about:

```text
How many times does p occur?
```

So:

| Outcome | Full outcome information                | Value kept by $X$ |
| ------- | --------------------------------------- | ----------------: |
| $pp$    | first token is $p$, second token is $p$ |                 2 |
| $pi$    | first token is $p$, second token is $i$ |                 1 |
| $ip$    | first token is $i$, second token is $p$ |                 1 |
| $ii$    | first token is $i$, second token is $i$ |                 0 |

Notice that $pi$ and $ip$ are different outcomes in the sample space, but they have the same value of $X$:

$$
X(pi) = 1
$$

$$
X(ip) = 1
$$

So the random variable groups them together.

**Important point:** A random variable helps us focus on the distinctions that matter for our research question.

---

### 5. Equivalence Classes

Because $X$ maps different outcomes to values, it partitions the sample space into groups.

These groups are called **equivalence classes**.

In this example:

| Value of $X$ | Outcomes in the equivalence class |
| ------------ | --------------------------------- |
| $X = 0$      | ${ii}$                            |
| $X = 1$      | ${pi, ip}$                        |
| $X = 2$      | ${pp}$                            |

The outcomes $pi$ and $ip$ belong to the same equivalence class because they both contain exactly one $p$.

This is useful because sometimes we do not care about every detail of the outcome. We only care about a summary.

---

### 6. Bernoulli Trials

A **Bernoulli trial** is an experiment with exactly two possible outcomes.

These two outcomes are usually called:

```text
success
failure
```

They are represented numerically as:

| Outcome | Number |
| ------- | -----: |
| success |      1 |
| failure |      0 |

A coin flip can be treated as a Bernoulli trial:

| Coin outcome | Bernoulli value |
| ------------ | --------------: |
| Heads        |               1 |
| Tails        |               0 |

A binomial word-order choice can also be treated as a Bernoulli trial:

| Word order                     | Bernoulli value |
| ------------------------------ | --------------: |
| $p$ = `principal and interest` |               1 |
| $i$ = `interest and principal` |               0 |

---

### 7. Bernoulli Distribution

The **Bernoulli distribution** describes the probabilities of a Bernoulli random variable.

It has one parameter:

$$
\pi
$$

The parameter $\pi$ is the probability of success.

So:

$$
P(X = 1) = \pi
$$

and:

$$
P(X = 0) = 1 - \pi
$$

The full probability mass function is:

$$
P(X = x) =
\begin{cases}
\pi & \text{if } x = 1; \
1-\pi & \text{if } x = 0; \
0 & \text{otherwise}
\end{cases}
$$

This means:

* if $x = 1$, the probability is $\pi$
* if $x = 0$, the probability is $1-\pi$
* if $x$ is anything else, the probability is $0$

---

### 8. Example: Fair Coin as a Bernoulli Random Variable

Suppose:

```text
Heads = success = 1
Tails = failure = 0
```

For a fair coin:

$$
\pi = 0.5
$$

So:

$$
P(X = 1) = 0.5
$$

and:

$$
P(X = 0) = 1 - 0.5 = 0.5
$$

This means heads and tails are equally likely.

---

### 9. Example: Binomial Word Order as a Bernoulli Random Variable

Suppose we model the word order of the binomial pair:

```text
principal and interest
interest and principal
```

Let:

```text
success = principal and interest
failure = interest and principal
```

If there is no ordering preference, then:

$$
\pi = 0.5
$$

So:

$$
P(\text{principal and interest}) = 0.5
$$

and:

$$
P(\text{interest and principal}) = 0.5
$$

This is just like a fair coin.

But if corpus data show that `principal and interest` is more common, we might estimate:

$$
\pi = 0.7
$$

Then:

$$
P(\text{principal and interest}) = 0.7
$$

and:

$$
P(\text{interest and principal}) = 0.3
$$

This means the word-order choice is still Bernoulli, but the two outcomes are not equally likely.

---

### 10. Parametric Family of Probability Distributions

Levy describes the Bernoulli distribution as a **parametric family of probability distributions**.

This phrase sounds difficult, but the idea is simple.

A **parametric family** is a group of probability distributions that have the same general form but differ in parameter values.

For the Bernoulli distribution, the parameter is:

$$
\pi
$$

Different values of $\pi$ give different Bernoulli distributions.

| $\pi$ | Interpretation                         |
| ----: | -------------------------------------- |
|     0 | success never happens                  |
|   0.2 | success is unlikely                    |
|   0.5 | success and failure are equally likely |
|   0.8 | success is likely                      |
|     1 | success always happens                 |

So the Bernoulli distribution is not just one distribution. It is a family of distributions indexed by $\pi$.

---

### 11. Multinomial Trials

A **multinomial trial** generalizes the Bernoulli trial.

A Bernoulli trial has two possible outcomes.

A multinomial trial has:

$$
r \geq 2
$$

possible outcomes.

We can label the outcomes as:

$$
c_1, c_2, \dots, c_r
$$

For example, if we randomly choose one letter from a text, the possible outcomes are:

```text
a, b, c, d, ..., z
```

There are 26 possible outcomes.

So this is a multinomial trial.

---

### 12. Multinomial Trial Probabilities

For a multinomial trial, each possible outcome has a probability.

For outcomes:

$$
c_1, c_2, \dots, c_r
$$

we assign probabilities:

$$
\pi_1, \pi_2, \dots, \pi_r
$$

These probabilities must add up to 1:

$$
\pi_1 + \pi_2 + \cdots + \pi_r = 1
$$

Levy notes that only $r-1$ of these parameters are independent.

Why?

Because once we know the first $r-1$ probabilities, the final probability is determined by the requirement that all probabilities add up to 1.

So:

$$
\pi_r = 1 - \sum_{i=1}^{r-1} \pi_i
$$

For example, if there are three outcomes:

$$
c_1, c_2, c_3
$$

and we know:

$$
\pi_1 = 0.2
$$

$$
\pi_2 = 0.5
$$

then:

$$
\pi_3 = 1 - 0.2 - 0.5 = 0.3
$$

---

### 13. Multinomial Probability Mass Function

The probability mass function for a multinomial trial is:

$$
P(X = x) =
\begin{cases}
\pi_1 & \text{if } x = c_1; \
\pi_2 & \text{if } x = c_2; \
\dots; \
\pi_{r-1} & \text{if } x = c_{r-1}; \
1 - \sum_{i=1}^{r-1} \pi_i & \text{if } x = c_r; \
0 & \text{otherwise}
\end{cases}
$$

The multinomial probability mass function can be written as:

| Condition | $P(X=x)$ |
|---|---:|
| $x = c_1$ | $\pi_1$ |
| $x = c_2$ | $\pi_2$ |
| $\vdots$ | $\vdots$ |
| $x = c_{r-1}$ | $\pi_{r-1}$ |
| $x = c_r$ | $1 - \sum_{i=1}^{r-1}\pi_i$ |
| otherwise | $0$ |
This means:

* if the outcome is $c_1$, the probability is $\pi_1$
* if the outcome is $c_2$, the probability is $\pi_2$
* and so on
* if the outcome is not one of the possible outcomes, the probability is $0$

---

### 14. Example: Letters in *Alice in Wonderland*

Levy gives an example using *Alice in Wonderland*.

Imagine the following procedure:

1. Take *Alice in Wonderland* from the bookshelf.
2. Open to a random page.
3. Put your finger randomly on the page.
4. Record the letter your finger is resting on.
5. If your finger lands on punctuation or a space, ignore it and try again.

This can be modeled as a multinomial trial with 26 possible outcomes:

```text
a, b, c, d, ..., z
```

The probability of each letter can be approximated by its relative frequency in the book.

For example:

$$
\pi_e = 0.126
$$

$$
\pi_t = 0.099
$$

$$
\pi_a = 0.082
$$

This means:

| Letter | Approximate Probability |
| ------ | ----------------------: |
| e      |                   0.126 |
| t      |                   0.099 |
| a      |                   0.082 |

So if we randomly land on a letter, `e` is more likely than `t`, and `t` is more likely than `a`.

---

### 15. Why Multinomial Trials Matter for Language

Many linguistic choices involve more than two possibilities.

For example:

| Linguistic Question                       | Possible Outcomes                       |
| ----------------------------------------- | --------------------------------------- |
| Which letter appears?                     | a, b, c, ..., z                         |
| Which word appears next?                  | all words in the vocabulary             |
| Which syntactic category appears?         | noun, verb, adjective, preposition, ... |
| Which referent is intended?               | object 1, object 2, object 3, ...       |
| Which response does a participant choose? | option A, option B, option C, ...       |

A Bernoulli model is useful when there are only two outcomes.

A multinomial model is useful when there are more than two outcomes.

---

### 16. Important Distinction: Sample Space vs. Random Variable

This section also helps clarify the difference between the sample space and the random variable.

The **sample space** contains the original possible outcomes.

The **random variable** maps those outcomes to numbers or categories we care about.

For example:

$$
\Omega = {pp, pi, ip, ii}
$$

This is the sample space.

The random variable $X$ counts the number of $p$ outcomes:

| $\omega$ | $X(\omega)$ |
| -------- | ----------: |
| $pp$     |           2 |
| $pi$     |           1 |
| $ip$     |           1 |
| $ii$     |           0 |

The PMF gives probabilities over the values of $X$:

| $X$ |        $P(X)$ |
| --: | ------------: |
|   0 | $\frac{1}{4}$ |
|   1 | $\frac{1}{2}$ |
|   2 | $\frac{1}{4}$ |

So we move from:

```text
outcomes in the sample space
```

to:

```text
values of the random variable
```

This is a very important conceptual step.

---

### 17. Connection to RSA

In RSA, we often define possible states and utterances.

For example:

```javascript
var objects = [
  {color: "blue", shape: "square", string: "blue square"},
  {color: "blue", shape: "circle", string: "blue circle"},
  {color: "green", shape: "square", string: "green square"}
]
```

The sample space might be:

$$
\Omega = {\text{blue square}, \text{blue circle}, \text{green square}}
$$

A random variable could map each object to its color:

| Object       | Color random variable |
| ------------ | --------------------- |
| blue square  | blue                  |
| blue circle  | blue                  |
| green square | green                 |

This random variable ignores shape and focuses only on color.

Another random variable could map each object to its shape:

| Object       | Shape random variable |
| ------------ | --------------------- |
| blue square  | square                |
| blue circle  | circle                |
| green square | square                |

This random variable ignores color and focuses only on shape.

So random variables are useful because they allow us to focus on different aspects of the same sample space.

---



### 18. Core Formulas

**Random variable probability**

$$
P(X = x) = P(A)
$$

where:

$$
A = {\omega \in \Omega : X(\omega) = x}
$$

**Bernoulli distribution**

$$
P(X = x) =
\begin{cases}
\pi & \text{if } x = 1 \
1-\pi & \text{if } x = 0 \
0 & \text{otherwise}
\end{cases}
$$

**Multinomial final parameter**

$$
\pi_r = 1 - \sum_{i=1}^{r-1} \pi_i
$$

**Multinomial probability mass function**

$$
P(X = x) =
\begin{cases}
\pi_1 & \text{if } x = c_1 \
\pi_2 & \text{if } x = c_2 \
\vdots & \vdots \
\pi_{r-1} & \text{if } x = c_{r-1} \
1 - \sum_{i=1}^{r-1} \pi_i & \text{if } x = c_r \
0 & \text{otherwise}
\end{cases}
$$

---





