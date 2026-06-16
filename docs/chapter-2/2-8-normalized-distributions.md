## 2.8 Normalized and Unnormalized Probability Distributions

### 1. Why This Section Matters

In earlier sections, probability distributions had to satisfy the **properness** requirement:

$$
P(\Omega)=1
$$

This means:

> The total probability of all possible outcomes must be 1.

For discrete random variables, this means:

$$
\sum_x P(X=x)=1
$$

For continuous random variables, this means:

$$
\int_{-\infty}^{\infty} p(x) dx=1
$$

However, in real modeling, we often first define a function that gives each outcome a **score**, but these scores do not yet add up to 1.

Such a function is called an **unnormalized probability distribution**.



### 2. Normalized vs. Unnormalized Probability Distributions

A **normalized probability distribution** is a proper probability distribution.

This means that all probabilities add up to 1.

For example:

| Outcome | Probability |
|---|---:|
| $a$ | 0.2 |
| $b$ | 0.3 |
| $c$ | 0.5 |

These probabilities add up to 1:

$$
0.2+0.3+0.5=1
$$

So this is normalized.

An **unnormalized probability distribution** gives non-negative scores, but the scores do not necessarily add up to 1.

For example:

| Outcome | Score |
|---|---:|
| $a$ | 2 |
| $b$ | 3 |
| $c$ | 5 |

These scores add up to:

$$
2+3+5=10
$$

not 1.

So these are not probabilities yet.

But they can be turned into probabilities by dividing each score by the total score.


### 3. The Core Idea of Normalization

Suppose we have an unnormalized function:

$$
F(x)
$$

This function gives each value $x$ a non-negative score.

To convert $F(x)$ into a proper probability distribution $P(X=x)$, we divide by the total mass.


$$
P(X=x)=\frac{1}{Z}F(x)
$$

This means:

> The normalized probability of $x$ equals the unnormalized score of $x$, divided by the total score.

Equivalently:

$$
P(X=x)=\frac{F(x)}{Z}
$$



### 4. What Is $Z$?

$Z$ is called the **normalizing constant** or **partition function**.

For a discrete distribution:

$$
Z \doteq \sum_x F(x)
$$

This means:

> $Z$ is the sum of all unnormalized scores.

For a continuous density:

$$
Z \doteq \int_{-\infty}^{\infty} f(x) dx
$$

This means:

> $Z$ is the total area under the unnormalized density function.

The purpose of $Z$ is to make the final distribution add up to 1.



### 5. A Simple Discrete Example

Suppose we have three outcomes:

$$
\Omega=\{a,b,c\}
$$

and an unnormalized function $F$:

| Outcome | $F(x)$ |
|---|---:|
| $a$ | 2 |
| $b$ | 3 |
| $c$ | 5 |

First compute $Z$:

$$
Z=2+3+5=10
$$

Then divide each score by $Z$:

$$
P(a)=\frac{2}{10}=0.2
$$

$$
P(b)=\frac{3}{10}=0.3
$$

$$
P(c)=\frac{5}{10}=0.5
$$

Now the probabilities add up to 1:

$$
0.2+0.3+0.5=1
$$

So the normalized distribution is:

| Outcome | Unnormalized score $F(x)$ | Normalized probability $P(x)$ |
|---|---:|---:|
| $a$ | 2 | 0.2 |
| $b$ | 3 | 0.3 |
| $c$ | 5 | 0.5 |



### 6. Why We Use $\propto$

Levy writes:

$$
P(x) \propto F(x)
$$

This is read as:

```text
P(x) is proportional to F(x)
```

This means:

> $F(x)$ gives the relative strength or score of $x$, but it is not yet a probability.

The exact probability is obtained by normalization:

$$
P(x)=\frac{F(x)}{Z}
$$

So:

$$
P(x) \propto F(x)
$$

is a shorter way of saying:

$$
P(x)=\frac{F(x)}{\sum_x F(x)}
$$

for the discrete case.



### 7. Why $\propto$ Is Useful

The symbol $\propto$ is useful because sometimes we only need relative scores.

For example, suppose:

$$
F(a)=2
$$

and:

$$
F(b)=4
$$

Then:

$$
F(b)
$$

is twice as large as:

$$
F(a)
$$

So $b$ should be twice as probable as $a$ after normalization.

Even before calculating the final probabilities, we already know the relative relationship:

$$
P(b)=2P(a)
$$

After normalization:

$$
Z=2+4=6
$$

$$
P(a)=\frac{2}{6}=\frac{1}{3}
$$

$$
P(b)=\frac{4}{6}=\frac{2}{3}
$$

So $b$ is still twice as probable as $a$.

Normalization changes the scale, but it preserves the relative proportions.



### 8. Normalization in Bayesian Reasoning

This connects to Bayes’ rule.

In Bayesian inference, we often write:

$$
P(h|d) \propto P(d|h)P(h)
$$

This means:

> The posterior probability of hypothesis $h$ given data $d$ is proportional to the likelihood times the prior.

The full form is:

$$
P(h|d)=\frac{P(d|h)P(h)}{P(d)}
$$

Here:

$$
P(d)
$$

acts like the normalizing constant.

It makes sure that all posterior probabilities add up to 1.

So in Bayesian models and RSA models, normalization is very common.

---




In Bayes’ rule:

$$
P(h \mid d)=\frac{P(d \mid h)P(h)}{P(d)}
$$

the denominator $P(d)$ is the **total probability of the data**.

If there are several possible hypotheses, then $P(d)$ is calculated by summing over all hypotheses:

$$
P(d)=\sum_h P(d \mid h)P(h)
$$

This means:

> The probability of observing the data $d$ is the sum of all possible ways that $d$ could have been produced.

Suppose we have three possible hypotheses:

$$
h_1,\quad h_2,\quad h_3
$$

Then:

$$
P(d)=P(d \mid h_1)P(h_1)+P(d \mid h_2)P(h_2)+P(d \mid h_3)P(h_3)
$$

So the components are:

| Component         | Meaning                                           |
| ----------------- | ------------------------------------------------- |
| $h$               | a possible hypothesis                             |
| $P(h)$            | prior probability of that hypothesis              |
| $P(d \mid h)$     | likelihood of the data if that hypothesis is true |
| $P(d \mid h)P(h)$ | unnormalized score for that hypothesis            |
| $\sum_h$          | add the scores across all possible hypotheses     |

A simple example:

| Hypothesis | Prior $P(h)$ | Likelihood $P(d \mid h)$ | Product $P(d \mid h)P(h)$ |
| ---------- | -----------: | -----------------------: | ------------------------: |
| $h_1$      |          0.5 |                      0.8 |                      0.40 |
| $h_2$      |          0.3 |                      0.4 |                      0.12 |
| $h_3$      |          0.2 |                      0.1 |                      0.02 |

Then:

$$
P(d)=0.40+0.12+0.02=0.54
$$

Now each posterior is computed by dividing its product by $P(d)$:

$$
P(h_1 \mid d)=\frac{0.40}{0.54}=0.741
$$

$$
P(h_2 \mid d)=\frac{0.12}{0.54}=0.222
$$

$$
P(h_3 \mid d)=\frac{0.02}{0.54}=0.037
$$

The three posterior probabilities add up to 1:

$$
0.741+0.222+0.037=1
$$

So $P(d)$ is the **normalizing constant**. It turns the unnormalized scores:

$$
P(d \mid h)P(h)
$$

into a proper probability distribution over hypotheses.








---

### 9. Linguistic Example: Word Orders of S, O, and V

Levy gives a linguistic example involving the three major constituents of a simple transitive clause:

| Symbol | Meaning |
| ------ | ------- |
| $S$    | subject |
| $O$    | object  |
| $V$    | verb    |

The possible total orderings are:

$$
SOV
$$

$$
SVO
$$

$$
VSO
$$

$$
OSV
$$

$$
OVS
$$

$$
VOS
$$

There are six possible orders.

Levy wants to build a probability distribution over these six word orders.



### 10. Pairwise Precedence Preferences

Instead of assigning a separate probability to each of the six word orders, Levy defines preferences over pairs of constituents.

There are three constituent pairs:

| Pair  | Preference Parameter | Meaning                           |
| ----- | -------------------- | --------------------------------- |
| $SO$ | $\gamma_1$           | preference for $S$ to precede $O$ |
| $SV$ | $\gamma_2$           | preference for $S$ to precede $V$ |
| $OV$ | $\gamma_3$           | preference for $O$ to precede $V$ |

The symbol:

$$
\prec
$$

means:

```text
precedes
```

So:

$$
S \prec O
$$

means:

```text
S precedes O
```

The parameters are:

$$
\gamma_1, \gamma_2, \gamma_3
$$

Each parameter ranges between 0 and 1.

For example:

$$
\gamma_1=0.9
$$

means:

> There is a strong preference for $S$ to precede $O$.


### 11. Constructing the Unnormalized Score $F(X)$


The idea is:

> A word order gets a high score if it satisfies strong precedence preferences.

For each word order, we multiply together:

1. the preference parameters it satisfies;
2. the opposite values $1-\gamma_i$ for preferences it violates.

For example, consider:

$$
SOV
$$

This order satisfies all three preferences:

$$
S \prec O
$$

$$
S \prec V
$$

$$
O \prec V
$$

So:

$$
F(SOV)=\gamma_1\gamma_2\gamma_3
$$



### 12. Example: $SVO$

Now consider:

$$
SVO
$$

This order satisfies:

$$
S \prec O
$$

and:

$$
S \prec V
$$

But it violates:

$$
O \prec V
$$

because in $SVO$, $V$ comes before $O$.

So:

$$
F(SVO)=\gamma_1\gamma_2(1-\gamma_3)
$$

The term:

$$
1-\gamma_3
$$

appears because the order violates the preference $O \prec V$.



### 13. Why the Distribution Is Unnormalized

If these were three separate Bernoulli trials, there would be:

$$
2^3=8
$$

possible outcomes.

But for actual word orders of three constituents, there are only:

$$
3! = 6
$$

possible total orderings.

This creates a problem.

Some combinations of pairwise precedence relations are logically impossible.

For example:

$$
S \prec O
$$

$$
V \prec S
$$

$$
O \prec V
$$

Together, these imply a cycle:

```text
S before O
O before V
V before S
```

This is impossible because it says each item must come before another in a circular way.

So the mass function $F$ assigns scores based on eight logical combinations, but only six correspond to possible word orders.

As a result, the total mass assigned to possible word orders is not necessarily 1.

Therefore, $F$ is an **unnormalized** or **improper** probability distribution.



### 14. The Eight Logical Combinations

Levy lists eight possible combinations of pairwise precedence relations.

Two of them are impossible.

| No. | $SO$   | $SV$   | $OV$   | Outcome    | $F(X)$                                 |
| --: | ------- | ------- | ------- | ---------- | -------------------------------------- |
|   1 | $\prec$ | $\prec$ | $\prec$ | $SOV$      | $\gamma_1\gamma_2\gamma_3$             |
|   2 | $\prec$ | $\prec$ | $\succ$ | $SVO$      | $\gamma_1\gamma_2(1-\gamma_3)$         |
|   3 | $\prec$ | $\succ$ | $\prec$ | impossible | $\gamma_1(1-\gamma_2)\gamma_3$         |
|   4 | $\prec$ | $\succ$ | $\succ$ | $VSO$      | $\gamma_1(1-\gamma_2)(1-\gamma_3)$     |
|   5 | $\succ$ | $\prec$ | $\prec$ | $OSV$      | $(1-\gamma_1)\gamma_2\gamma_3$         |
|   6 | $\succ$ | $\prec$ | $\succ$ | impossible | $(1-\gamma_1)\gamma_2(1-\gamma_3)$     |
|   7 | $\succ$ | $\succ$ | $\prec$ | $OVS$      | $(1-\gamma_1)(1-\gamma_2)\gamma_3$     |
|   8 | $\succ$ | $\succ$ | $\succ$ | $VOS$      | $(1-\gamma_1)(1-\gamma_2)(1-\gamma_3)$ |

The two impossible rows are removed from the actual probability distribution.

Then we normalize over the remaining six possible orders.


### 15. Normalizing the Word-Order Model

To get a proper probability distribution, we calculate:

$$
Z=\sum_X F(X)
$$

where $X$ ranges only over the six possible word orders:

$$
SOV, SVO, VSO, OSV, OVS, VOS
$$

Then:

$$
P(X)=\frac{F(X)}{Z}
$$

For example:

$$
P(SOV)=\frac{F(SOV)}{Z}
$$

That is:

$$
P(SOV)=\frac{\gamma_1\gamma_2\gamma_3}{Z}
$$

This turns the unnormalized scores into proper probabilities.



### 16. Normalizing Constant in This Example

Levy notes that if all eight logical combinations were possible, the total mass would be 1.

But two combinations are impossible.

So the normalizing constant can be written as:

$$
Z=1-F(X_3)-F(X_6)
$$

where $X_3$ and $X_6$ are the two impossible combinations.

This means:

> The total possible mass is 1, but we subtract the mass assigned to impossible outcomes.

Then we divide the six possible word-order scores by this remaining mass.



### 17. Why This Model Is Interesting

A fully general multinomial model over six word orders would require five independent parameters.

But Levy’s constituent-order model uses only three parameters:

$$
\gamma_1,\gamma_2,\gamma_3
$$

This makes the model simpler.

The model does not freely assign a separate probability to every word order.

Instead, it explains word-order probability using pairwise precedence preferences.

This is useful because it connects probabilities to linguistic structure.



### 18. Empirical Frequencies of Word Orders

Levy compares the model with empirical frequencies from the World Atlas of Language Structures.

| Order               | $SOV$ | $SVO$ | $VSO$ | $OSV$ | $OVS$ | $VOS$ |
| ------------------- | ----: | ----: | ----: | ----: | ----: | ----: |
| Number of languages |   566 |   488 |    95 |    25 |    11 |     4 |
| Relative frequency  | 0.476 | 0.410 | 0.080 | 0.021 | 0.009 | 0.003 |
| Model probability   | 0.414 | 0.414 | 0.103 | 0.046 | 0.011 | 0.011 |

The model probabilities use:

$$
\gamma_1=0.9
$$

$$
\gamma_2=0.8
$$

$$
\gamma_3=0.5
$$

These values encode the following ideas:

| Parameter  | Value | Interpretation                                           |
| ---------- | ----: | -------------------------------------------------------- |
| $\gamma_1$ |   0.9 | strong preference for $S \prec O$                        |
| $\gamma_2$ |   0.8 | strong preference for $S \prec V$                        |
| $\gamma_3$ |   0.5 | no strong preference between $O \prec V$ and $V \prec O$ |

The model is not perfect, but it captures the broad pattern:

* subject-initial orders are common;
* $VSO$ is less common;
* object-initial orders are rare.



### 19. Important Conceptual Point

The parameters:

$$
\gamma_1,\gamma_2,\gamma_3
$$

look like probabilities.

But after normalization, they may not exactly equal the actual marginal probabilities of the corresponding precedence relations in the final distribution.

Why?

Because normalization changes the distribution.

Also, the possible word orders are constrained: not all combinations of pairwise preferences are logically possible.

So we should treat the $\gamma_i$ values as **preference parameters**, not necessarily as direct observed probabilities.


### 20. Connection to RSA and Probabilistic Pragmatics

The idea of unnormalized probability is very important in RSA.

In RSA, we often compute a score first.

For example, a pragmatic listener may be defined as:

$$
P_{L_1}(s|u) \propto P_{S_1}(u|s)P(s)
$$

This means:

> The listener’s posterior belief about state $s$ is proportional to the speaker’s probability of producing utterance $u$ in state $s$, times the prior probability of $s$.

The right-hand side gives an unnormalized score.

To get a proper probability distribution, we normalize over all possible states:

$$
P_{L_1}(s|u) =
\frac{P_{S_1}(u|s)P(s)}
{\sum_{s'}P_{S_1}(u|s')P(s')}
$$

Here the denominator is the normalizing constant.

So the logic is the same:

```text
score first
normalize second
```



### 21. Key Terms

| Term                                  | Meaning                                                               |
| ------------------------------------- | --------------------------------------------------------------------- |
| normalized probability distribution   | a probability distribution whose total probability is 1               |
| unnormalized probability distribution | a non-negative scoring function whose total mass is not necessarily 1 |
| improper distribution                 | another name for an unnormalized distribution                         |
| proper distribution                   | a normalized probability distribution                                 |
| normalizing constant                  | the total mass used to rescale scores into probabilities              |
| partition function                    | another name for the normalizing constant                             |
| $\propto$                             | “is proportional to”                                                  |
| precedence relation                   | an ordering relation such as $S \prec O$                              |
| parameter                             | a value controlling a model                                           |
| $\gamma_i$                            | a pairwise word-order preference parameter                            |
