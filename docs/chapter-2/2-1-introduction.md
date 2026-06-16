## 2.1: What Are Probabilities, and What Do They Have to Do with Language?

### 1. Why This Section Matters

This section introduces one of the most basic questions in probabilistic modeling:

> What are probabilities, and why do we need them in the study of language?

Roger Levy begins with a familiar example: **flipping a coin**. Then he moves to a linguistic example: **word ordering**, especially English binomials such as:

```text
principal and interest
interest and principal
```

A **binomial** is an expression made of two words joined by *and* or *or*, such as `salt and pepper`, `bread and butter`, or `principal and interest`.


The basic idea is that probability helps us describe and reason about situations where there is **uncertainty**.

In language, many things are uncertain:

* which word order a speaker will choose
* which word a speaker will say next
* which meaning a listener will infer
* which syntactic structure a sentence has
* which referent a speaker intends
* which pragmatic interpretation is most likely

So probability is not just a mathematical tool. It is a way to model uncertainty in language use and language understanding.

---

### 2. The Coin-Flipping Example

Levy begins with a simple example.

Suppose you and your friend want to decide who serves first in a tennis game. Your friend flips a coin and says that it is a **fair coin**.

In probability notation, this means:

$$
P(\text{Heads}) = P(\text{Tails}) = \frac{1}{2}
$$

This says:

> The probability of getting heads is the same as the probability of getting tails.
> Each outcome has probability one half.

In decimal form:

$$
\frac{1}{2} = 0.5
$$

So we can also write:

$$
P(\text{Heads}) = P(\text{Tails}) = 0.5
$$

---

### 3. Important Terms

| Term        | Simple Explanation                                | Example                                                  |
| ----------- | ------------------------------------------------- | -------------------------------------------------------- |
| experiment  | a repeatable procedure with uncertain outcomes    | flipping a coin                                          |
| outcome     | one possible result of an experiment              | Heads or Tails                                           |
| probability | a number that represents how likely an outcome is | $P(\text{Heads}) = 0.5$                                  |
| fair coin   | a coin where heads and tails are equally likely   | heads = 0.5, tails = 0.5                                 |
| uncertainty | not knowing exactly what will happen              | we do not know whether the coin will land heads or tails |

---

### 4. Two Interpretations of Probability

Levy introduces two major ways of understanding probability:

1. the **frequentist interpretation**
2. the **Bayesian interpretation**

These two views are important because they lead to different ways of thinking about statistical inference.

**4.1 Frequentist Interpretation**

The frequentist view understands probability as **long-run frequency**.

For example:

$$
P(\text{Heads}) = 0.5
$$

means:

> If we flip the coin many, many times, about 50% of the outcomes will be heads.

So the frequentist interpretation is based on repeated observations.

**Example**

If we flip a fair coin 1000 times, we may get something like:

| Outcome | Count | Relative Frequency |
| ------- | ----: | -----------------: |
| Heads   |   502 |              0.502 |
| Tails   |   498 |              0.498 |

The numbers may not be exactly 500 and 500, but if the coin is fair and we flip it many times, the relative frequencies should get close to:

$$
0.5
$$

**Key Point**

For frequentists, probability is about what happens **in the long run**.

**4.2 Bayesian Interpretation**

The Bayesian view understands probability as a **degree of belief**.

For example:

$$
P(\text{Heads}) = 0.5
$$

means:

> Based on what I know, I believe heads and tails are equally likely.

This interpretation is especially useful when we do not have repeated observations, or when we want to model someone’s beliefs.

**Example**

Suppose I hear the utterance:

```text
The speaker said: "blue."
```

In an RSA model, the listener may ask:

> Which object did the speaker probably intend?

The listener may assign probabilities to different possible referents:

| Possible Referent | Listener's Belief |
| ----------------- | ----------------: |
| blue square       |              0.50 |
| blue circle       |              0.50 |
| green square      |              0.00 |

This is a Bayesian-style use of probability because probability represents the listener’s belief about possible intended meanings.

**Key Point**

For Bayesians, probability is about **rational belief under uncertainty**.

---

### 5. Why Probability Is Useful for Language

After the coin example, Levy moves to language.

The linguistic example concerns **word ordering** in English binomials.

A binomial is an expression that joins two words with *and*, such as:

```text
salt and pepper
bread and butter
principal and interest
```

Sometimes both orders are possible:

```text
principal and interest
interest and principal
```

A linguist might ask:

> Is one order preferred over the other?

If there is no ordering preference, we can model the two orders as equally likely:

$$
P(p) = P(i) = \frac{1}{2}
$$

Here:

| Symbol | Meaning                  |
| ------ | ------------------------ |
| $p$    | `principal and interest` |
| $i$    | `interest and principal` |

So the formula means:

> The probability of observing `principal and interest` is equal to the probability of observing `interest and principal`.

---



### 6. A Simple Linguistic Example

Suppose we search a corpus and find 100 examples of the binomial pair `{principal, interest}`.

We find:

| Order                  | Count |
| ---------------------- | ----: |
| principal and interest |    70 |
| interest and principal |    30 |

Then we can estimate:

$$
P(\text{principal and interest}) = \frac{70}{100} = 0.7
$$

and:

$$
P(\text{interest and principal}) = \frac{30}{100} = 0.3
$$

This means that `principal and interest` is more frequent, and therefore more probable in this corpus.

---

### 7. Why This Requires Simplification

Levy points out that probability models require simplification.

In the coin example, we ignore many details:

* the force of the flip
* the air movement
* the exact position of the coin
* the possibility that the coin lands on its edge
* the possibility that something strange happens

We simplify the situation to only two outcomes:

```text
Heads
Tails
```

The same is true in language modeling.

For the binomial example, we simplify the situation to two possible word orders:

```text
principal and interest
interest and principal
```

We ignore many other factors, such as:

* genre
* register
* speaker identity
* historical period
* discourse context
* collocational habits
* semantic differences between the two nouns

This simplification is useful because it allows us to build a clear model.

---

### 8. Core Mathematical Idea

The core mathematical idea of this section is simple:

A probability model requires:

```text
possible outcomes + probability assigned to each outcome
```

For example:

$$
\Omega = {\text{Heads}, \text{Tails}}
$$

and:

$$
P(\text{Heads}) = 0.5
$$

$$
P(\text{Tails}) = 0.5
$$

For the binomial example:

$$
\Omega = {p, i}
$$

where:

```text
p = principal and interest
i = interest and principal
```

and if there is no ordering preference:

$$
P(p) = P(i) = 0.5
$$


---

### 9. Terms to Remember

| Term                    | Meaning                                                          |
| ----------------------- | ---------------------------------------------------------------- |
| probability             | a formal measure of uncertainty                                  |
| frequentist probability | probability as long-run frequency                                |
| Bayesian probability    | probability as rational degree of belief                         |
| experiment              | a repeatable procedure with uncertain outcomes                   |
| outcome                 | a possible result                                                |
| word-order preference   | the tendency for one word order to occur more often than another |
| binomial                | a two-part expression such as `principal and interest`           |
| model                   | a simplified formal representation of a phenomenon               |

---





## 2.2: Sample Spaces

### 1. Key Idea: What Is a Sample Space?

**Definition:** The sample space is the **set of all possible outcomes** of a probability experiment. It is the foundation of any probability distribution.  
**Symbol:** Conventionally denoted as **Ω (Omega)**.  

**Example in Language:**  
Consider the English binomial pair `{principal, interest}`. The two possible orderings can be represented as:

$$
\Omega = \{p, i\}
$$

where:

- **p** = `principal and interest`  
- **i** = `interest and principal` .

---

### 2. Sample Spaces for Multiple Observations

If we observe **two tokens** of the same binomial, the possible outcomes multiply:

$$
\Omega = \{pp, pi, ip, ii\}
$$

This represents all sequences of two observed tokens:

- **pp** = first token `principal and interest`, second token `principal and interest`  
- **pi** = first token `principal and interest`, second token `interest and principal`  
- **ip** = first token `interest and principal`, second token `principal and interest`  
- **ii** = first token `interest and principal`, second token `interest and principal` .

---

### 3. Types of Sample Spaces

Sample spaces can vary in size and type:

1. **Finite sample spaces** – a limited number of outcomes  
   - Example: The set of all syntactic categories {Noun, Verb, Adjective, …}  
2. **Countably infinite sample spaces** – outcomes can be listed one by one, but the list is infinite  
   - Example: The set of integers {…,-2,-1,0,1,2,…}  
   - Example: The set of all possible phrase-structure trees in a language  
3. **Uncountably infinite sample spaces** – outcomes form a continuum  
   - Example: The set of all real numbers, used in modeling continuous variables such as acoustic measurements .





