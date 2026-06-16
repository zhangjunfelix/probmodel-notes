## 2.4: Conditional Probability, Bayes’ Rule, and Independence

### 1. Why This Section Matters

Section 2.4 introduces three very important ideas in probability theory:

1. **conditional probability**
2. **Bayes’ rule**
3. **conditional independence**

These ideas are central to probabilistic models of language.

In language research, we often want to ask questions like:


**What is the probability of one linguistic property, given another linguistic property?**


For example:

**What is the probability that an object is a pronoun, given that it appears after the verb?**


or:


**What is the probability that a speaker intended a certain meaning, given the utterance we heard?**


These are conditional probability questions.

In RSA and probabilistic pragmatics, this kind of reasoning is especially important because listeners often infer hidden meanings, intentions, or states from observable utterances.

---

### 2. Conditional Probability

**Definition:** Conditional probability is the probability of one event, given that another event has occurred or is already known.

Levy defines the conditional probability of event $B$ given event $A$ as:

$$
P(B|A) \equiv \frac{P(A \cap B)}{P(A)}
$$

This formula can be read as:

> The probability of $B$ given $A$ equals the probability that both $A$ and $B$ happen, divided by the probability that $A$ happens.

---

**How to read the notation**

| Symbol        | How to Read It         | Meaning                             |                                |
| ------------- | ---------------------- | ----------------------------------- | ------------------------------ |
| $P(B\|A)$           | probability of B given A            | how likely B is, if A is known |
| $A \cap B$    | A intersection B       | A and B happen together             |                                |
| $P(A \cap B)$ | probability of A and B | probability that both events happen |                                |
| $P(A)$        | probability of A       | probability that A happens          |                                |

The vertical bar $|$ means **given**.

So:

$$
P(B|A)
$$

is read as:

```text
probability of B given A
```

The symbol $\cap$ means **intersection**.

So:

$$
A \cap B
$$

means:

```text
A and B
```

---

### 3. Intuitive Meaning of Conditional Probability

Conditional probability means that we are no longer considering the whole sample space.

Instead, we narrow our attention to the cases where $A$ is true.

Then we ask:

> Within those cases, how often is $B$ also true?

So the formula:

$$
P(B|A) = \frac{P(A \cap B)}{P(A)}
$$

means:


**among all A cases, what proportion are also B cases?**


This is easier to understand with a linguistic example.

---

### 4. Linguistic Example: Old English Object Position and Pronominality

Levy uses an example from Old English word order.

In Old English, the object in a transitive sentence could appear either 'before the verb' or 'after the verb'

These are called:

| Term              | Meaning                            |
| ----------------- | ---------------------------------- |
| preverbal object  | the object appears before the verb |
| postverbal object | the object appears after the verb  |

Levy also discusses whether the object is a **pronoun** or **not a pronoun**.

This gives us two linguistic dimensions:

1. object position: preverbal vs. postverbal
2. object type: pronoun vs. not pronoun

The corpus frequencies are:

| Object Position   | Pronoun | Not Pronoun |
| ----------------- | ------: | ----------: |
| Object Preverbal  |   0.224 |       0.655 |
| Object Postverbal |   0.014 |       0.107 |

For the moment, Levy treats these frequencies directly as probabilities.

---

### 5. The Question

The question is:

> What is the probability that an object is a pronoun, given that it is postverbal?

In mathematical notation:

$$
P(\text{Pronoun}|\text{Postverbal})
$$



---

### 6. Defining the Events

Let:

$$
A = \text{Postverbal}
$$

and:

$$
B = \text{Pronoun}
$$

Then the question becomes:

$$
P(B|A)
$$

or:

$$
P(\text{Pronoun}|\text{Postverbal})
$$

Using the conditional probability formula:

$$
P(B|A) = \frac{P(A \cap B)}{P(A)}
$$

we need two things:

1. $P(A \cap B)$
2. $P(A)$

---

### 7. Step 1: Find $P(A \cap B)$

$P(A \cap B)$ means:

```text
probability that the object is both postverbal and a pronoun
```

From the table:

| Object Position   | Pronoun | Not Pronoun |
| ----------------- | ------: | ----------: |
| Object Preverbal  |   0.224 |       0.655 |
| Object Postverbal |   0.014 |       0.107 |

The value for **Postverbal + Pronoun** is:

$$
P(\text{Postverbal} \cap \text{Pronoun}) = 0.014
$$

So:

$$
P(A \cap B) = 0.014
$$

---

### 8. Step 2: Find $P(A)$

$P(A)$ means:

```text
probability that the object is postverbal
```

There are two kinds of postverbal objects in the table:

1. postverbal pronouns
2. postverbal non-pronouns

So we add the two values in the postverbal row:

$$
P(\text{Postverbal}) = 0.014 + 0.107
$$

Therefore:

$$
P(\text{Postverbal}) = 0.121
$$

So:

$$
P(A) = 0.121
$$

---

### 9. Step 3: Compute the Conditional Probability

Now we can calculate:

$$
P(\text{Pronoun}|\text{Postverbal}) = \frac {P(\text{Postverbal} \cap \text{Pronoun})}{P(\text{Postverbal})}
$$

Substitute the numbers:

$$
P(\text{Pronoun}|\text{Postverbal}) = \frac{0.014}{0.014 + 0.107}
$$

Since:

$$
0.014 + 0.107 = 0.121
$$

we get:

$$
P(\text{Pronoun}|\text{Postverbal}) = \frac{0.014}{0.121}
$$

Therefore:

$$
P(\text{Pronoun}|\text{Postverbal}) \approx 0.116
$$

This means:

> Among postverbal objects, about 11.6% are pronouns.

---

### 10. Why the Result Is Not $0.014$

A common misunderstanding is to think that the answer should simply be:

$$
0.014
$$

But $0.014$ means:

> the probability that an object is both postverbal and a pronoun, among all objects.

That is:

$$
P(\text{Postverbal} \cap \text{Pronoun})
$$

But the question asks:

> among postverbal objects only, how many are pronouns?

That is why we divide by:

$$
P(\text{Postverbal})
$$

So:

$$
P(\text{Pronoun}|\text{Postverbal})
\neq
P(\text{Postverbal} \cap \text{Pronoun})
$$

Instead:

$$
P(\text{Pronoun}|\text{Postverbal}) = \frac{P(\text{Postverbal} \cap \text{Pronoun})}{P(\text{Postverbal})}
$$

---

### 11. Conditional Probability in Plain English

The formula:

$$
P(B|A) = \frac{P(A \cap B)}{P(A)}
$$

can be translated as:

```text
First restrict attention to cases where A is true.
Then ask what proportion of those cases also have B.
```

For the Old English example:

```text
First restrict attention to postverbal objects.
Then ask what proportion of those postverbal objects are pronouns.
```

---

### 12. The Chain Rule

Levy next introduces the **chain rule**.

The chain rule is a way to decompose the probability of several events happening together.

For events:

$$
E_1, E_2, \dots, E_n
$$

the chain rule is:

$$
P(E_1 \cap E_2 \cap \cdots \cap E_n) = P(E_n|E_1 \cap E_2 \cap \cdots \cap E_{n-1})
\cdots P(E_2|E_1) P(E_1)
$$

This formula looks difficult, but the idea is simple.

It says:

> The probability of several events happening together can be written as a sequence of conditional probabilities.

---

### 13. A Simpler Version of the Chain Rule

For two events, the chain rule is:

$$
P(A \cap B) = P(B|A)P(A)
$$

This comes directly from the definition of conditional probability.

We know:

$$
P(B|A) = \frac{P(A \cap B)}{P(A)}
$$

Multiply both sides by $P(A)$:

$$
P(B|A)P(A) = P(A \cap B)
$$

So:

$$
P(A \cap B) = P(B|A)P(A)
$$

---

### 14. Chain Rule with Three Events

For three events:

$$
A, B, C
$$

the chain rule is:

$$
P(A \cap B \cap C) = P(C|A \cap B)P(B|A)P(A)
$$

This means:

```text
probability of A, B, and C
=
probability of A
×
probability of B given A
×
probability of C given A and B
```

This is useful because complex probabilities can be broken into smaller parts.

---

### 15. Why the Chain Rule Matters for Language

In language, many events happen in sequence.

For example, a sentence is a sequence of words:

```text
The child ate the cake.
```

A language model may ask:

$$
P(w_1, w_2, w_3, w_4, w_5)
$$

Using the chain rule, this can be decomposed as:

$$
P(w_1, w_2, w_3, w_4, w_5) = 
P(w_1)
P(w_2|w_1)
P(w_3|w_1,w_2)
P(w_4|w_1,w_2,w_3)
P(w_5|w_1,w_2,w_3,w_4)
$$

In plain English:


**The probability of a sentence can be built from the probability of each word given the previous words.**


This idea is fundamental to probabilistic language modeling.

---

### 16. Bayes’ Rule

Levy then introduces **Bayes’ rule**, also called **Bayes’ theorem**.

Bayes’ rule is:

$$
P(A|B) = \frac{P(B|A)P(A)}{P(B)}
$$

This formula expresses one conditional probability in terms of the reverse conditional probability.

That is, it helps us compute:

$$
P(A|B)
$$

using:

$$
P(B|A)
$$

This is extremely important because sometimes $P(B|A)$ is easier to know than $P(A|B)$.

---

### 17. How to Read Bayes’ Rule

Bayes’ rule:

$$
P(A|B) = \frac{P(B|A)P(A)}{P(B)}
$$

can be read as:

> The probability of $A$ after observing $B$ equals the probability that $B$ would occur if $A$ were true, multiplied by the prior probability of $A$, divided by the overall probability of $B$.

Important terms:

| Term       | Formula | Simple Meaning                       |                                   |
| ---------- | ------- | ------------------------------------ | --------------------------------- |
| posterior | $P(A \| B)$   | belief in $A$ after observing $B$ |
| likelihood | $P(B \| A)$   | how likely $B$ is if $A$ is true  |
| prior      | $P(A)$  | belief in $A$ before observing $B$   |                                   |
| evidence   | $P(B)$  | overall probability of observing $B$ |                                   |

So Bayes’ rule can be summarized as:

```text
posterior = likelihood × prior / evidence
```

Or:

$$
\text{posterior} = \frac{\text{likelihood} \times \text{prior}}{\text{evidence}}
$$

---

### 18. Bayes’ Rule with Background Information

Levy also gives a more complex version:

$$
P(A|B,I) = \frac{P(B|A,I)P(A|I)}{P(B|I)}
$$

Here $I$ means background information.

This version means:

> Given some background information $I$, how should belief in $A$ change after learning $B$?

The terms are:

| Term | Meaning |                                                       |
| ---- | ------- | ----------------------------------------------------- |
| $P(A \| I)$     | prior belief in $A$, given background information $I$ |
| $P(B \| A,I)$   | likelihood of $B$, if $A$ is true and $I$ is known    |
| $P(B \| I)$     | probability of $B$, given background information $I$  |
| $P(A \| B,I)$   | posterior belief in $A$, after learning $B$           |

---

### 19. Bayes’ Rule as Belief Updating

The most important conceptual point is that Bayes’ rule is a method for **updating beliefs**.

Before observing new information, we have a prior belief:

$$
P(A|I)
$$

Then we observe new information:

$$
B
$$

After observing $B$, we update our belief:

$$
P(A|B,I)
$$

This updated belief is called the **posterior**.

So the process is:

```text
prior belief + new evidence → posterior belief
```

This is called **Bayesian inference**.

---

### 20. Linguistic Example: Animacy and Object Position

Levy gives a second Old English word order example.

This time, the question concerns the relationship between:

1. object position
2. object animacy

Assume every object is either: `animate` or `inanimate`

The given probabilities are:

$$
P(\text{Object Animate}) = 0.4
$$

$$
P(\text{Object Postverbal}|\text{Object Animate}) = 0.7
$$

$$
P(\text{Object Postverbal}|\text{Object Inanimate}) = 0.8
$$

The question is:

> **How likely is an object to be animate, given that it is postverbal?**

In notation:

$$
P(\text{Object Animate}|\text{Object Postverbal})
$$

---

### 21. Simplifying the Notation

Levy simplifies the notation.

| Full Expression   | Short Form |
| ----------------- | ---------- |
| Object Animate    | Anim       |
| Object Inanimate  | Inanim     |
| Object Preverbal  | PreV       |
| Object Postverbal | PostV      |

So the question becomes:

$$
P(\text{Anim}|\text{PostV})
$$

Using Bayes’ rule:

$$
P(\text{Anim}|\text{PostV}) =
\frac{P(\text{PostV}|\text{Anim})P(\text{Anim})}{P(\text{PostV})}
$$

---

### 22. Identifying the Known Values

We know:

$$
P(\text{Anim}) = 0.4
$$

We also know:

$$
P(\text{PostV}|\text{Anim}) = 0.7
$$

So the numerator is:

$$
P(\text{PostV}|\text{Anim})P(\text{Anim}) = 0.7 \times 0.4
$$

But we do not directly know the denominator:

$$
P(\text{PostV})
$$

This is the difficult part.

---

### 23. Calculating the Denominator

The denominator $P(\text{PostV})$ means:

> the overall probability that an object is postverbal.

There are two possible types of objects:

1. animate objects
2. inanimate objects

So a postverbal object can be:

```text
postverbal and animate
```

or:

```text
postverbal and inanimate
```

Therefore:

$$
P(\text{PostV}) = 
P(\text{PostV} \cap \text{Anim})
+
P(\text{PostV} \cap \text{Inanim})
$$

---

### 24. Rewriting the Two Parts

Using the definition of conditional probability:

$$
P(\text{PostV} \cap \text{Anim}) = 
P(\text{PostV}|\text{Anim})P(\text{Anim})
$$

and:

$$
P(\text{PostV} \cap \text{Inanim}) =
P(\text{PostV}|\text{Inanim})P(\text{Inanim})
$$

We know:

$$
P(\text{Anim}) = 0.4
$$

So:

$$
P(\text{Inanim}) = 1 - 0.4 = 0.6
$$

This follows because every object is assumed to be either animate or inanimate.

---

### 25. Expanded Bayes’ Rule

Now we can rewrite Bayes’ rule as:

$$
P(\text{Anim}|\text{PostV}) =
\frac{P(\text{PostV}|\text{Anim})P(\text{Anim})}
{P(\text{PostV}|\text{Anim})P(\text{Anim}) + P(\text{PostV}|\text{Inanim})P(\text{Inanim})}
$$

This version is useful because all the values are now known.

---

### 26. Step-by-Step Calculation

Substitute the numbers:

$$
P(\text{Anim}|\text{PostV}) =
\frac{0.7 \times 0.4}
{0.7 \times 0.4 + 0.8 \times 0.6}
$$

Calculate the numerator:

$$
0.7 \times 0.4 = 0.28
$$

Calculate the second part of the denominator:

$$
0.8 \times 0.6 = 0.48
$$

So the denominator is:

$$
0.28 + 0.48 = 0.76
$$

Therefore:

$$
P(\text{Anim}|\text{PostV}) =
\frac{0.28}{0.76}
$$

So:

$$
P(\text{Anim}|\text{PostV}) \approx 0.3684
$$

---

### 27. Interpreting the Result

Before knowing that the object is postverbal, the probability that it is animate is:

$$
P(\text{Anim}) = 0.4
$$

After learning that it is postverbal, the probability becomes:

$$
P(\text{Anim}|\text{PostV}) \approx 0.3684
$$

So the probability decreases:

$$
0.4 \rightarrow 0.3684
$$

This means:

> Learning that the object is postverbal slightly reduces the probability that it is animate.

Why?

Because inanimate objects are more likely to be postverbal:

$$
P(\text{PostV}|\text{Inanim}) = 0.8
$$

while animate objects are slightly less likely to be postverbal:

$$
P(\text{PostV}|\text{Anim}) = 0.7
$$

So when we observe that an object is postverbal, this observation provides weak evidence in favor of inanimacy.

---

### 28. General Form with an Exhaustive Partition

Levy explains that, in Bayes’ rule, the denominator is often the most difficult part.

A common strategy is to divide the sample space into an exhaustive partition:

$$
A_1, A_2, \dots, A_n
$$

An exhaustive partition means:

> the alternatives cover all possibilities and do not overlap.

In the animacy example, the partition is:

$$
{\text{Anim}, \text{Inanim}}
$$

The general form is:

$$
P(A|B) =
\frac{P(B|A)P(A)}
{\sum_{j=1}^{n} P(B|A_j)P(A_j)}
$$

The denominator sums over all possible alternatives.

This denominator is sometimes hard to compute, but it is necessary because it normalizes the probabilities.

---

### 29. Why the Denominator Matters

In Bayes’ rule:

$$
P(A|B) = \frac{P(B|A)P(A)}{P(B)}
$$

the denominator $P(B)$ makes sure the posterior probabilities add up properly.

In the animacy example, the denominator asks:

> How likely is postverbal position overall?

It considers both ways that postverbal position can happen:

```text
PostV because the object is animate
PostV because the object is inanimate
```

So:

$$
P(\text{PostV}) = 
P(\text{PostV}|\text{Anim})P(\text{Anim})
+
P(\text{PostV}|\text{Inanim})P(\text{Inanim})
$$

Without the denominator, we would only know how strongly one hypothesis predicts the evidence. We would not know how it compares to the alternatives.

---

### 30. Bayes’ Rule in RSA

Bayes’ rule is central to RSA models.

In RSA, a listener hears an utterance and tries to infer the intended state.

The listener asks:

> Which state is most likely, given the utterance?

In notation:

$$
P(s|u)
$$

This is a conditional probability:

```text
probability of state s given utterance u
```

A simplified Bayesian listener may reason as follows:

$$
P(s|u) \propto P(u|s)P(s)
$$

This means:

```text
posterior belief about state
is proportional to
likelihood of utterance given state
×
prior probability of state
```

This is the RSA version of Bayesian inference.

---




### 31. Conditional Independence

Events $A$ and $B$ are conditionally independent given information $C$ if:

$$
P(A \cap B|C) = P(A|C)P(B|C)
$$

This is written symbolically as:

$$
A \perp B \mid C
$$

This is read as:

```text
A is independent of B given C
```

or:

```text
A and B are conditionally independent given C
```

---

### 32. Intuitive Meaning of Conditional Independence

Conditional independence means:

> Once we know $C$, learning $A$ gives us no additional information about $B$.

In other words, under the condition $C$, $A$ and $B$ no longer influence each other.

So:

$$
A \perp B \mid C
$$

means:

```text
given C, A tells us nothing more about B
given C, B tells us nothing more about A
```

---

### 33. Conditional Independence vs. Dependence

If $A$ and $B$ are independent given $C$, then knowing $A$ does not change the probability of $B$.

That is:

$$
P(B|A,C) = P(B|C)
$$

This means:

```text
after C is known, A gives no extra information about B
```

But if:

$$
P(B|A,C) \neq P(B|C)
$$

then $A$ and $B$ are conditionally dependent given $C$.

---

### 34. Example: Three Coins in a Pouch

Suppose your friend gives you a pouch with three coins:

1. one two-headed coin
2. one two-tailed coin
3. one regular fair coin

You randomly choose one coin from the pouch and flip it twice.

Let:

$$
A = \text{the first flip is Heads}
$$

and:

$$
B = \text{the second flip is Heads}
$$

Let $C$ be your state of knowledge before inspecting the coin:


**You know there are three possible coins, but you do not know which coin you selected.**


---

### 35. Why the Two Flips Are Dependent Before Inspecting the Coin

If the first flip is Heads, this gives you information about which coin you probably selected.

For example, if the first flip is Heads, then you definitely did not choose the two-tailed coin.

So the first flip affects your belief about the second flip.

In notation:

$$
P(B|A = \text{Heads}, C) > P(B|C)
$$

This means:

> Given the original uncertainty $C$, learning that the first flip is Heads makes the second flip more likely to be Heads.

Therefore, $A$ and $B$ are not conditionally independent given $C$.

---

### 36. Why the Two Flips Become Independent After Inspecting the Coin

Now suppose you inspect the coin before flipping it.

Let $D$ be the new state of knowledge after inspecting the coin.

Once you know which coin you selected, the dependence disappears.

For example:

* if you know it is the two-headed coin, both flips will be Heads
* if you know it is the two-tailed coin, both flips will be Tails
* if you know it is the fair coin, the flips are independent fair-coin flips

In this new state of knowledge:

$$
A \perp B \mid D
$$

This means:

> Once the identity of the coin is known, the two flip outcomes are conditionally independent given that knowledge.

---

### 37. Why Conditional Independence Depends on Knowledge

A crucial point is:

> Whether two events are independent can depend on what information is already known.

The same two events $A$ and $B$ may be:

```text
dependent given C
```

but:

```text
independent given D
```

This is why conditional independence is not only about events. It is also about the information state.

In language modeling, this is very important.

For example, two linguistic choices may appear related because both are influenced by a hidden factor, such as:

* genre
* speaker identity
* discourse context
* syntactic structure
* semantic role
* pragmatic purpose

Once that hidden factor is known, the apparent dependency may disappear.

---

### 38. Linguistic Interpretation of Conditional Independence

Suppose we study whether two linguistic features are related:

1. word order
2. pronoun use

At first, they may seem dependent.

But perhaps both are influenced by a third factor:

```text
information status
```

For example, given vs. new information may affect both:

* whether a noun phrase is pronominal
* where it appears in the sentence

If we control for information status, the direct dependency between word order and pronoun use may become weaker or disappear.

This would be an example of conditional independence:

$$
\text{Word Order} \perp \text{Pronoun Use} \mid \text{Information Status}
$$

This means:

> once information status is known, word order and pronoun use may no longer provide extra information about each other.

---

### 39. Why This Section Is Difficult

This section is difficult because it introduces several related but different concepts.

| Concept                  | Main Question                                        |
| ------------------------ | ---------------------------------------------------- |
| conditional probability  | How likely is $B$ if $A$ is known?                   |
| chain rule               | How can a complex joint probability be decomposed?   |
| Bayes’ rule              | How should belief in $A$ change after observing $B$? |
| conditional independence | Does $A$ still tell us about $B$ after $C$ is known? |

It is important not to mix them up.

---


### 40. Core Formulas

**Conditional probability**

$$
P(B|A) = \frac{P(A \cap B)}{P(A)}
$$

**Two-event chain rule**

$$
P(A \cap B) = P(B|A)P(A)
$$

**General chain rule**

$$
P(E_1 \cap E_2 \cap \cdots \cap E_n) = 
P(E_n|E_1 \cap E_2 \cap \cdots \cap E_{n-1})
\cdots
P(E_2|E_1)
P(E_1)
$$

**Bayes’ rule**

$$
P(A|B) = \frac{P(B|A)P(A)}{P(B)}
$$

**Bayes’ rule with background information**

$$
P(A|B,I) = \frac{P(B|A,I)P(A|I)}{P(B|I)}
$$

**Bayes’ rule with exhaustive partition**

$$
P(A|B) = \frac{P(B|A)P(A)}
{\sum_{j=1}^{n} P(B|A_j)P(A_j)}
$$

**Conditional independence**

$$
P(A \cap B|C) = P(A|C)P(B|C)
$$

**Conditional independence notation**

$$
A \perp B \mid C
$$

---



### 41. Why We Sometimes Use $\propto$ Instead of $=$

In Bayesian inference and RSA models, we sometimes write:

$$
P(s|u) \propto P(u|s)P(s)
$$

Here, $\propto$ means **“is proportional to”**.

This does **not** mean that the two sides are exactly equal. It means:

> $P(u|s)P(s)$ gives us a relative score for each possible state, but we still need to normalize the scores into probabilities.

The full Bayes’ rule is:

$$
P(s|u) = \frac{P(u|s)P(s)}{P(u)}
$$

The denominator $P(u)$ is the same for all possible states $s$, because the utterance $u$ is already fixed. So when we are only comparing states, we can temporarily ignore $P(u)$ and write:

$$
P(s|u) \propto P(u|s)P(s)
$$

For example:

| State | $P(u \mid s)$ | $P(s)$ | Score  $P(u \mid s)P(s)$ |
|---|---:|---:|---:|
| $s_1$ | 0.8 | 0.5 | 0.4 |
| $s_2$ | 0.4 | 0.5 | 0.2 |

The scores are:

$$
s_1 = 0.4
$$

$$
s_2 = 0.2
$$

But these are not final probabilities because:

$$
0.4 + 0.2 = 0.6
$$

To turn them into probabilities, we divide each score by the total score:

$$
P(s_1|u) = \frac{0.4}{0.4+0.2} = 0.667
$$

$$
P(s_2|u) = \frac{0.2}{0.4+0.2} = 0.333
$$

Now the probabilities add up to 1:

$$
0.667 + 0.333 = 1
$$

So the difference is:

> $=$:     exact equality; final probability      
> $\propto$:    proportional to; relative score before normalization




---












