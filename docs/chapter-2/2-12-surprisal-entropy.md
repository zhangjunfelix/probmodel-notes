## 2.12 Surprisal, Entropy, and Relative Entropy

### 1. Why This Section Matters

Probability can be understood as a way to measure **uncertainty**.

If an event is very predictable, we are not surprised when it happens.

If an event is very unlikely, we are very surprised when it happens.

Section 2.12 introduces several important concepts from **information theory**:

```text
surprisal
entropy
cross entropy
relative entropy
KL divergence
```

These concepts help us answer questions such as:

```text
How surprising is this word?

How uncertain is this distribution?

How much information does an outcome give us?

How different are two probability distributions?
```

In language modeling, these ideas are important because language comprehension often involves prediction.

For example:

```text
The more unexpected a word is,
the more information it carries.
```


### 2. Probability and Uncertainty

If we are very uncertain about an outcome, the probability mass is spread across many possible outcomes.

If we are very certain about an outcome, most of the probability mass is concentrated on one outcome.

Compare these two distributions:

| Outcome | Distribution A | Distribution B |
| ------- | -------------: | -------------: |
| $x_1$   |           0.90 |           0.25 |
| $x_2$   |           0.05 |           0.25 |
| $x_3$   |           0.03 |           0.25 |
| $x_4$   |           0.02 |           0.25 |

Distribution A is less uncertain.

One outcome is very likely:

$$
P(x_1)=0.90
$$

Distribution B is more uncertain.

All outcomes are equally likely:

$$
P(x_1)=P(x_2)=P(x_3)=P(x_4)=0.25
$$

The concepts in this section quantify this intuition.



### 3. Information and Surprise

When we learn the actual outcome of an uncertain event, we gain information.

The amount of information depends on how unexpected the outcome was.

If an outcome was already very likely, it gives little new information.

If an outcome was unlikely, it gives much more information.

In simple terms:

```text
high probability  → low surprisal

low probability   → high surprisal
```

For example:

| Event                      | Probability |  |Intuition             |
| -------------------------- | ----------: | -|-------------------- |
| common word appears        |        high | |not very surprising   |
| rare word appears          |         low | |very surprising       |
| fair coin lands heads      |         0.5 | |moderately surprising |
| very unlikely event occurs |       0.001 | |highly surprising     |

---

### 4. Surprisal: Basic Definition

The **surprisal** of an outcome $x$ is defined as:

$$
I(x)=\log_2 \frac{1}{P(x)}
$$

This is equivalent to:

$$
I(x)=-\log_2 P(x)
$$

Here:

* $I(x)$ = surprisal of outcome $x$;
* $P(x)$ = probability of outcome $x$;
* $\log_2$ = logarithm with base 2.

The unit of surprisal is the **bit**.



### 5. Why the Formula Uses $\frac{1}{P(x)}$

The formula is:

$$
I(x)=\log_2 \frac{1}{P(x)}
$$

If $P(x)$ is large, then:

$$
\frac{1}{P(x)}
$$

is small.

If $P(x)$ is small, then:

$$
\frac{1}{P(x)}
$$

is large.

So rare events produce larger surprisal.

Example:

|         $P(x)$ | $\frac{1}{P(x)}$ | Surprisal |
| -------------: | ---------------: | --------: |
|              1 |                1 |    0 bits |
|  $\frac{1}{2}$ |                2 |     1 bit |
|  $\frac{1}{4}$ |                4 |    2 bits |
|  $\frac{1}{8}$ |                8 |    3 bits |
| $\frac{1}{16}$ |               16 |    4 bits |

The pattern is:

```text
Every time probability is cut in half,
surprisal increases by 1 bit.
```



### 6. Why Surprisal Uses Log Base 2

Surprisal is measured in **bits**.

A bit is the amount of information conveyed by the outcome of a fair two-way choice.

For example, a fair coin has two equally likely outcomes:

```text
Heads
Tails
```

Each outcome has probability:

$$
P(x)=\frac{1}{2}
$$

So the surprisal is:

$$
I(x)=\log_2 \frac{1}{1/2}
$$

$$
=\log_2 2
$$

$$
=1
$$

Therefore, one fair coin flip gives 1 bit of information.

---


**mathematics behind **log base 2****:



**1. Definition**

The logarithm base 2 of a positive number $x$ is the power to which 2 must be raised to get $x$:

$$
\log_2(x) = y \quad \Longleftrightarrow \quad 2^y = x
$$

**Example:**

* $\log_2 8 = 3$ because $2^3 = 8$
* $\log_2 0.5 = -1$ because $2^{-1} = 0.5$



**2. Properties of Logarithms**

**Product rule**

$$
\log_2(xy) = \log_2 x + \log_2 y
$$

**Quotient rule**

$$
\log_2\frac{x}{y} = \log_2 x - \log_2 y
$$

**Power rule**

$$
\log_2(x^k) = k \log_2 x
$$

**Inverse property**

$$
2^{\log_2 x} = x
$$



**3. Conversion to Other Bases**

If you know natural logarithms (base $e$):

$$
\log_2 x = \frac{\ln x}{\ln 2}
$$

This is useful in computation because most calculators have $\ln$ (natural log) but not $\log_2$.



**4. Interpretation in Information Theory**

* $\log_2 x$ is used to measure **bits of information**.
* One bit corresponds to a **binary choice** (two equally likely outcomes).
* For example, if an event has probability $P(x) = 1/8$, the surprisal is:

$$
I(x) = -\log_2 P(x) = -\log_2(1/8) = 3 \text{ bits}
$$

> This means it takes 3 binary questions (yes/no) to identify the outcome in an optimal encoding.







---

### 7. Surprisal as Minimum Coding Length

Surprisal can also be interpreted as a coding cost.

The surprisal of an event is the minimum number of bits required to encode or communicate that event, assuming we know the underlying probability distribution.

In simple terms:

```text
common outcomes can be encoded with short codes

rare outcomes require longer codes
```

For example:

| Outcome Type | Probability | |Code Length |
| ------------ | ---------- | --|--------- |
| very common  |        high | |short       |
| very rare    |         low | |long        |

This is why surprisal connects probability with information.



### 8. Simple Word Example

Suppose a word has probability:

$$
P(\text{the})=\frac{1}{8}
$$

Then its surprisal is:

$$
I(\text{the})=\log_2 \frac{1}{1/8}
$$

$$
=\log_2 8
$$

$$
=3
$$

So observing this word gives:

$$
3
$$

bits of information.

Now suppose another word has probability:

$$
P(\text{therefore})=\frac{1}{64}
$$

Then:

$$
I(\text{therefore})=\log_2 64
$$

$$
=6
$$

So the rarer word carries more information.



### 9. Surprisal and Word Prediction

In language comprehension, surprisal can be used to describe how unexpected a word is in context.

For example:

```text
The cat drank the ...
```

A likely continuation is:

```text
milk
```

An unlikely continuation is:

```text
democracy
```

If the probability of `milk` is high, its surprisal is low.

If the probability of `democracy` is low, its surprisal is high.

In psycholinguistics, higher surprisal is often associated with greater processing difficulty.



### 10. Brown Corpus Example

Levy discusses the relative frequencies of words appearing as the first word and second word of sentences in the parsed Brown corpus.

The idea is:

1. Estimate word probabilities from relative frequencies.
2. Use those probabilities to calculate surprisal.
3. Compare how much information different words convey.

If a frequent word appears as the first word of a sentence, it has lower surprisal.

If a rare word appears, it has higher surprisal.

In the Brown corpus example, even the ten most common first words convey fewer than 6 bits of information.

This means that these common words are relatively predictable compared with the many possible words that could occur.



### 11. From Surprisal to Entropy

Surprisal measures the information content of one outcome.

Entropy measures the average surprisal of the whole distribution.

In other words:

```text
surprisal = information from one outcome

entropy = expected information from the distribution
```

Entropy answers the question:

> On average, how much information do we get when we observe an outcome from this distribution?



### 12. Entropy: Definition

The entropy of a discrete random variable $X$ is:

$$
H(X)=\sum_x P(x)\log_2 \frac{1}{P(x)}
$$

This can also be written as:

$$
H(X)=-\sum_x P(x)\log_2 P(x)
$$

These two formulas are equivalent because:

$$
\log_2 \frac{1}{P(x)}=-\log_2 P(x)
$$

The entropy is the expected surprisal.

So we can also write:

$$
H(X)=E[I(X)]
$$



### 13. Components of the Entropy Formula

The formula is:

$$
H(X)=\sum_x P(x)\log_2 \frac{1}{P(x)}
$$

The components are:

| Component                   | Meaning                        |
| --------------------------- | ------------------------------ |
| $H(X)$                      | entropy of random variable $X$ |
| $x$                         | one possible outcome           |
| $P(x)$                      | probability of outcome $x$     |
| $\log_2 \frac{1}{P(x)}$     | surprisal of outcome $x$       |
| $P(x)\log_2 \frac{1}{P(x)}$ | probability-weighted surprisal |
| $\sum_x$                    | add over all possible outcomes |

In plain language:

```text
Entropy = probability-weighted average surprisal.
```



### 14. Example: Fair Coin Entropy

A fair coin has two outcomes:

| Outcome | Probability |
| ------- | ----------: |
| Heads   |         0.5 |
| Tails   |         0.5 |

The entropy is:

$$
H(X)=
0.5\log_2\frac{1}{0.5}
+
0.5\log_2\frac{1}{0.5}
$$

Since:

$$
\frac{1}{0.5}=2
$$

and:

$$
\log_2 2=1
$$

we get:

$$
H(X)=0.5 \times 1 + 0.5 \times 1
$$

$$
H(X)=1
$$

So a fair coin has entropy:

$$
1 \text{ bit}
$$

This means that each fair coin flip gives 1 bit of information on average.



### 15. Example: Biased Coin Entropy

Now suppose the coin is biased.

| Outcome | Probability |
| ------- | ----------: |
| Heads   |         0.9 |
| Tails   |         0.1 |

The entropy is:

$$
H(X)=
0.9\log_2\frac{1}{0.9}
+
0.1\log_2\frac{1}{0.1}
$$

Approximate values:

$$
\log_2\frac{1}{0.9}\approx 0.152
$$

$$
\log_2\frac{1}{0.1}\approx 3.322
$$

So:

$$
H(X)\approx 0.9 \times 0.152 + 0.1 \times 3.322
$$

$$
H(X)\approx 0.137 + 0.332
$$

$$
H(X)\approx 0.469
$$

The biased coin has entropy about:

$$
0.469 \text{ bits}
$$

This is lower than the fair coin entropy.

Why?

Because the biased coin is more predictable.



### 16. Entropy and Uncertainty

Entropy is highest when the distribution is most uncertain.

For two outcomes, entropy is highest when both outcomes have probability:

$$
0.5
$$

Entropy is lowest when one outcome has probability 1 and the other has probability 0.

Compare:

| Distribution |    Entropy | |Interpretation      |
| ------------ | ---------: | -|------------------ |
| $(0.5, 0.5)$ |      1 bit | |maximum uncertainty |
| $(0.9, 0.1)$ | 0.469 bits | |lower uncertainty   |
| $(1.0, 0.0)$ |     0 bits | |no uncertainty      |

The key idea is:

```text
More uncertainty → higher entropy

Less uncertainty → lower entropy
```



### 17. Visual Intuition for Entropy

Consider two probability distributions.

Low entropy:

```text
Outcome probabilities:

A: ██████████ 0.90
B: █          0.10
```

High entropy:

```text
Outcome probabilities:

A: █████ 0.50
B: █████ 0.50
```

In the first distribution, we can predict $A$ most of the time.

In the second distribution, we are maximally uncertain.

So the second distribution has higher entropy.



### 18. Entropy in Language

Entropy is useful for measuring uncertainty in language.

For example:

```text
entropy of possible next words
entropy of possible parts of speech
entropy of possible syntactic structures
entropy of possible referents
```

If there are many possible next words and their probabilities are spread out, entropy is high.

If one next word is very likely, entropy is low.

For example:

```text
I drink a cup of ...
```

The next word is relatively predictable.

Possible continuation:

```text
tea
coffee
water
```

Entropy is relatively low.

But in:

```text
The committee discussed ...
```

many different continuations are possible.

Entropy is higher.



### 19. First Words and Second Words in a Sentence

Levy compares entropy for first words and second words in the Brown corpus.

The word-level entropy values are:

| Position    | Entropy |
| ----------- | ------: |
| first word  |    7.21 |
| second word |    9.51 |

The second word has higher entropy.

This suggests that there is more uncertainty about the second word than about the first word.

However, Levy notes that these values should be treated cautiously because the data are sparse.

Many words occur only a few times, and many possible words do not appear at all.



### 20. Part-of-Speech Entropy

Levy also compares entropy for parts of speech of the first and second words.

The POS-level entropy values are:

| Position        | Entropy |
| --------------- | ------: |
| first-word POS  |    3.33 |
| second-word POS |     3.8 |

Again, the second-word position has higher entropy.

But the difference is smaller than at the word level.

Why?

Part-of-speech categories are much fewer than word types.

So POS distributions are less sparse and less detailed than word distributions.

In simple terms:

```text
Word-level prediction is more specific.

POS-level prediction is more general.
```


### 21. Cross Entropy: Basic Idea

Entropy uses one probability distribution.

But sometimes we need to compare two probability distributions.

Suppose we have two distributions over the same outcomes:

```text
P = true distribution
Q = guess distribution
```

The **cross entropy** of $P$ relative to $Q$ is:

$$
H(P,Q)=\sum_x P(x)\log_2\frac{1}{Q(x)}
$$

This measures:

> How many bits are needed on average to encode outcomes drawn from $P$, if we use $Q$ as our model or guess?



### 22. Components of Cross Entropy

The formula is:

$$
H(P,Q)=\sum_x P(x)\log_2\frac{1}{Q(x)}
$$

The components are:

| Component                   | Meaning                                              |
| --------------------------- | ---------------------------------------------------- |
| $P(x)$                      | true probability of outcome $x$                      |
| $Q(x)$                      | guessed or model probability of outcome $x$          |
| $\log_2 \frac{1}{Q(x)}$     | code length assigned by the guess distribution       |
| $P(x)\log_2 \frac{1}{Q(x)}$ | true-frequency-weighted coding cost                  |
| $H(P,Q)$                    | average coding cost when using $Q$ for data from $P$ |

The important distinction is:

```text
P tells us how often events really occur.

Q tells us what probabilities our model assumes.
```



### 23. Entropy vs. Cross Entropy

Entropy:

$$
H(P)=\sum_x P(x)\log_2\frac{1}{P(x)}
$$

Cross entropy:

$$
H(P,Q)=\sum_x P(x)\log_2\frac{1}{Q(x)}
$$

The difference is:

| Quantity      | Uses True Distribution | Uses Guess Distribution | Meaning                                    |
| ------------- | ---------------------- | ----------------------- | ------------------------------------------ |
| entropy       | $P$                    | $P$                     | best possible average coding cost          |
| cross entropy | $P$                    | $Q$                     | average coding cost when using wrong model |

Entropy is the ideal case.

Cross entropy is what happens when we use a guessed distribution $Q$ instead of the true distribution $P$.



### 24. Simple Example of Cross Entropy

Suppose the true distribution is:

| Outcome | $P(x)$ |
| ------- | -----: |
| $A$     |    0.5 |
| $B$     |    0.5 |

But our guessed distribution is:

| Outcome | $Q(x)$ |
| ------- | -----: |
| $A$     |    0.9 |
| $B$     |    0.1 |

The cross entropy is:

$$
H(P,Q)=
0.5\log_2\frac{1}{0.9}
+
0.5\log_2\frac{1}{0.1}
$$

Approximate values:

$$
\log_2\frac{1}{0.9}\approx 0.152
$$

$$
\log_2\frac{1}{0.1}\approx 3.322
$$

So:

$$
H(P,Q)\approx 0.5 \times 0.152 + 0.5 \times 3.322
$$

$$
H(P,Q)\approx 0.076 + 1.661
$$

$$
H(P,Q)\approx 1.737
$$

The entropy of the true distribution $P$ is:

$$
H(P)=1
$$

So using $Q$ instead of $P$ requires more bits on average.



### 25. Relative Entropy / KL Divergence

The **relative entropy** is also called the **Kullback-Leibler divergence**, or **KL divergence**.

It measures how much worse it is to use $Q$ instead of $P$.

It is defined as:

$$
D(P \Vert Q)=\sum_x P(x)\log_2\frac{P(x)}{Q(x)}
$$

It can also be understood as:

$$
D(P \Vert Q)=H(P,Q)-H(P)
$$

So:

```text
KL divergence = cross entropy - entropy
```

In simple terms:

> KL divergence is the extra number of bits needed when we encode data from $P$ using the guess distribution $Q$.



### 26. Components of KL Divergence

The formula is:

$$
D(P \Vert Q)=\sum_x P(x)\log_2\frac{P(x)}{Q(x)}
$$

The components are:

| Component                 | Meaning                                       |
| ------------------------- | --------------------------------------------- |
| $P$                       | true or reference distribution                |
| $Q$                       | guess or model distribution                   |
| $P(x)$                    | true probability of outcome $x$               |
| $Q(x)$                    | guessed probability of outcome $x$            |
| $\frac{P(x)}{Q(x)}$       | ratio between true and guessed probabilities  |
| $\log_2\frac{P(x)}{Q(x)}$ | log difference between $P$ and $Q$            |
| $D(P \Vert Q)$            | penalty for using $Q$ when data come from $P$ |

The symbol:

$$
\Vert
$$

is read as:

```text
relative to
```

So:

$$
D(P \Vert Q)
$$

can be read as:

```text
KL divergence from Q to P
```

or:

```text
the penalty for using Q to approximate P
```



### 27. Simple KL Divergence Example

Using the previous example:

| Outcome | $P(x)$ | $Q(x)$ |
| ------- | -----: | -----: |
| $A$     |    0.5 |    0.9 |
| $B$     |    0.5 |    0.1 |

We already calculated:

$$
H(P,Q)\approx 1.737
$$

and:

$$
H(P)=1
$$

So:

$$
D(P \Vert Q)=H(P,Q)-H(P)
$$

$$
D(P \Vert Q)=1.737-1
$$

$$
D(P \Vert Q)=0.737
$$

This means:

> Using $Q$ instead of $P$ costs about 0.737 extra bits per outcome on average.


### 28. Important Properties of KL Divergence

KL divergence has several important properties.

First:

$$
D(P \Vert Q)\ge 0
$$

It is never negative.

Second:

$$
D(P \Vert Q)=0
$$

only when:

$$
P=Q
$$

This means:

> There is no penalty only when the guessed distribution is exactly the same as the true distribution.

Third, KL divergence is not symmetric.

Usually:

$$
D(P \Vert Q)\ne D(Q \Vert P)
$$

This means that the direction matters.

Using $Q$ to approximate $P$ is not necessarily the same as using $P$ to approximate $Q$.


### 29. Why KL Divergence Can Be Infinite

KL divergence can become infinite if $Q(x)=0$ for an outcome that has positive probability under $P$.

Suppose:

$$
P(x)>0
$$

but:

$$
Q(x)=0
$$

Then the ratio is:

$$
\frac{P(x)}{Q(x)}
$$

which involves division by zero.

This means the model $Q$ says that outcome $x$ is impossible, but the true distribution $P$ says it can happen.

In coding terms:

```text
Q assigns no code to an event that can actually occur.
```

So the penalty becomes infinite.

This is why zero probabilities can be dangerous in probabilistic modeling.



### 30. POS Example 

Levy compares two distributions over part-of-speech tags:

| Distribution | Meaning                           |
| ------------ | --------------------------------- |
| $P_1$        | POS distribution for first words  |
| $P_2$        | POS distribution for second words |

He reports:

$$
D(P_1 \Vert P_2)=0.92
$$

This means:

> If we use the second-word POS distribution $P_2$ to encode or predict first-word POS tags from $P_1$, we pay an extra cost of 0.92 bits on average.

This is a large difference relative to the entropy values of the distributions.

It indicates that the POS distributions for first and second words are quite different.



### 31. Visual Summary: Surprisal, Entropy, Cross Entropy, KL Divergence

```text
One outcome:
----------------
Surprisal
How surprising is this outcome?


One distribution:
----------------
Entropy
How uncertain is this distribution on average?


Two distributions:
----------------
Cross entropy
How costly is it to use Q to encode data from P?


Two distributions:
----------------
KL divergence
How many extra bits do we pay for using Q instead of P?
```



### 32. Conceptual Comparison

| Concept       | Formula                                           | Main Question                                  |
| ------------- | ------------------------------------------------- | ---------------------------------------------- |
| surprisal     | $I(x)=\log_2\frac{1}{P(x)}$                       | How surprising is one outcome?                 |
| entropy       | $H(X)=\sum_x P(x)\log_2\frac{1}{P(x)}$            | How uncertain is one distribution?             |
| cross entropy | $H(P,Q)=\sum_x P(x)\log_2\frac{1}{Q(x)}$          | How costly is it to use $Q$ for data from $P$? |
| KL divergence | $D(P \Vert Q)=\sum_x P(x)\log_2\frac{P(x)}{Q(x)}$ | How much worse is $Q$ than $P$?                |



### 33. A Step-by-Step Relationship

The four concepts are connected.

**Step 1: Surprisal**

For one outcome:

$$
I(x)=\log_2\frac{1}{P(x)}
$$

**Step 2: Entropy**

Average surprisal under the true distribution:

$$
H(P)=\sum_x P(x)\log_2\frac{1}{P(x)}
$$

**Step 3: Cross Entropy**

Average surprisal when using a guessed distribution $Q$:

$$
H(P,Q)=\sum_x P(x)\log_2\frac{1}{Q(x)}
$$

**Step 4: KL Divergence**

Extra cost of using $Q$ instead of $P$:

$$
D(P \Vert Q)=H(P,Q)-H(P)
$$

or:

$$
D(P \Vert Q)=\sum_x P(x)\log_2\frac{P(x)}{Q(x)}
$$



### 34. Connection to Language Modeling

These concepts are central to probabilistic models of language.

In language modeling:

| Concept       | Linguistic Interpretation                      |
| ------------- | ---------------------------------------------- |
| surprisal     | unexpectedness of a word                       |
| entropy       | uncertainty about the next word                |
| cross entropy | how well a model predicts language data        |
| KL divergence | how different two linguistic distributions are |

For example:

```text
A highly predictable word has low surprisal.

A context with many possible continuations has high entropy.

A bad language model has high cross entropy.

Two genres with very different word distributions have high KL divergence.
```



### 35. Connection to RSA

In RSA and probabilistic pragmatics, these concepts are also useful.

For example:

| Concept       | RSA Interpretation                               |
| ------------- | ------------------------------------------------ |
| surprisal     | how unexpected an utterance or interpretation is |
| entropy       | listener uncertainty over possible states        |
| cross entropy | cost of using one model to approximate another   |
| KL divergence | difference between prior and posterior beliefs   |

For instance, after hearing an utterance, a listener may become less uncertain about the intended state.

This can be understood as a reduction in entropy.

If the posterior distribution is very different from the prior distribution, the utterance has strongly changed the listener’s beliefs.



### 36. Key Terms

| Term                        | Meaning                                                                                   |
| --------------------------- | ----------------------------------------------------------------------------------------- |
| information theory          | mathematical study of information, uncertainty, and communication                         |
| surprisal                   | information content of a single outcome                                                   |
| Shannon information content | another name for surprisal                                                                |
| self-information            | another name for surprisal                                                                |
| bit                         | unit of information based on log base 2                                                   |
| entropy                     | expected surprisal of a distribution                                                      |
| uncertainty                 | degree to which outcomes are unpredictable                                                |
| cross entropy               | average coding cost when using guess distribution $Q$ for data from true distribution $P$ |
| relative entropy            | another name for KL divergence                                                            |
| KL divergence               | penalty for using $Q$ to approximate $P$                                                  |
| source coding theorem       | theorem about limits of data compression                                                  |
| noisy channel theorem       | theorem about limits of reliable communication through noise                              |
