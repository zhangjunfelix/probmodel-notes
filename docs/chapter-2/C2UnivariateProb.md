# Chapter 2. Univariate Probability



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


---





## 2.3: Events and Probability Spaces

### 1. Key Idea: What Is an Event?

**Definition:** An event is a **subset of a sample space**.

In Section 2.2, we learned that the sample space is the set of all possible outcomes. The sample space is written as:

$$
\Omega
$$

An event is one part of this sample space.

In simple terms:

```text
sample space = all possible outcomes
event = some of those outcomes
```

---

### 2. A Simple Die Example

Suppose we roll a six-sided die.

The sample space is:

$$
\Omega = {1,2,3,4,5,6}
$$

This means that the possible outcomes are:

```text
1, 2, 3, 4, 5, 6
```

Now suppose we are interested in the event that the die roll is even.

The event is:

$$
E = {2,4,6}
$$

This is an event because it is a subset of the sample space.

That is:

$$
E \subset \Omega
$$

This means:

> E is contained inside Ω.

---

### 3. Events as Propositions

Levy notes that, when probability distributions are interpreted as beliefs, events are often interpreted as **propositions**.

A proposition is something that can be true or false.

For example:

```text
The die roll is even.
```

This proposition corresponds to the event:

$$
E = {2,4,6}
$$

If the die lands on 2, 4, or 6, the proposition is true.

If the die lands on 1, 3, or 5, the proposition is false.

So we can think of an event in two ways:

| Perspective                    | Meaning                             |
| ------------------------------ | ----------------------------------- |
| Mathematical perspective       | a subset of the sample space        |
| Belief/proposition perspective | something that may be true or false |

---

### 4. Negation of an Event

The negation of an event means that the event does **not** happen.

If:

$$
E = {2,4,6}
$$

then the negation of $E$ is:

$$
\Omega - E = {1,3,5}
$$

This means:

> The die roll is not even.

In words:

```text
If E = even numbers,
then Ω - E = not even numbers.
```

So:

$$
\Omega - E
$$

means:

> everything in the sample space except E.

---

### 5. What Is a Probability Space?

A probability space is a function that assigns probabilities to events.

Levy writes that a probability space $P$ on $\Omega$ is a function from events in $\Omega$ to real numbers.

In simpler words:

> A probability space tells us how likely each event is.

For example, if we roll a fair six-sided die:

$$
P({1}) = \frac{1}{6}
$$

$$
P({2}) = \frac{1}{6}
$$

$$
P({3}) = \frac{1}{6}
$$

and so on.

For the event of rolling an even number:

$$
P(E) = P({2,4,6})
$$

Because there are three even numbers out of six possible outcomes:

$$
P(E) = \frac{3}{6} = \frac{1}{2}
$$

---

### 6. The Three Axioms of Probability

Levy gives three basic rules, or axioms, that a probability space must satisfy.

**Axiom 1: Non-negativity**

$$
P(E) \geq 0
$$

This means:

> The probability of an event cannot be negative.


Probability can be zero, but it cannot be less than zero.

---

**Axiom 2: Disjoint Union**

If two events do not overlap, then the probability of either event happening is the sum of their probabilities.

Suppose:

$$
E_1 = {2,4,6}
$$

and:

$$
E_2 = {1,3,5}
$$

These two events are disjoint because they have no outcomes in common.

So:

$$
P(E_1 \cup E_2) = P(E_1) + P(E_2)
$$

Here:

$$
P(E_1) = \frac{3}{6}
$$

$$
P(E_2) = \frac{3}{6}
$$

Therefore:

$$
P(E_1 \cup E_2) = \frac{3}{6} + \frac{3}{6} = 1
$$

The symbol:

$$
\cup
$$

means **union**, or “together”.

So $E_1 \cup E_2$ means:

> the outcomes in $E_1$ or $E_2$.

---

**Axiom 3: Properness**

$$
P(\Omega) = 1
$$

This means:

> The probability of the whole sample space is 1.

In other words, something in the sample space must happen.

For a die roll:

$$
\Omega = {1,2,3,4,5,6}
$$

So:

$$
P(\Omega) = P({1,2,3,4,5,6}) = 1
$$

This means:

> If we roll the die, the result must be one of 1, 2, 3, 4, 5, or 6.

---

### 7. Important Symbols

| Symbol             | How to Read It                  | Meaning                          |
| ------------------ | ------------------------------- | -------------------------------- |
| $\Omega$           | Omega                           | the sample space                 |
| $E$                | event E                         | an event                         |
| $E \subset \Omega$ | E is a subset of Omega          | E is part of the sample space    |
| $\Omega - E$       | Omega minus E                   | the event that E does not happen |
| $P(E)$             | probability of E                | how likely event E is            |
| $E_1 \cup E_2$     | E1 union E2                     | E1 or E2                         |
| $P(\Omega)=1$      | probability of Omega equals one | the total probability is 1       |

---

### 8. Linguistic Example: Word Order

Suppose we are studying the binomial pair:

```text
principal and interest
interest and principal
```

Let:

```text
p = principal and interest
i = interest and principal
```

The sample space is:

$$
\Omega = {p,i}
$$

Now we can define an event.

For example:

$$
E = {p}
$$

This event means:

> The observed order is `principal and interest`.

The negation of this event is:

$$
\Omega - E = {i}
$$

This means:

> The observed order is not `principal and interest`; therefore, it is `interest and principal`.


---

### 9. Linguistic Example: Referents in RSA

In RSA, we often define a set of possible states.

For example:

```javascript
var objects = [
  {color: "blue", shape: "square", string: "blue square"},
  {color: "blue", shape: "circle", string: "blue circle"},
  {color: "green", shape: "square", string: "green square"}
]
```

These objects form a sample space:

$$
\Omega = {\text{blue square}, \text{blue circle}, \text{green square}}
$$

Now suppose the listener hears:

```text
blue
```

The event compatible with the utterance is:

$$
E = {\text{blue square}, \text{blue circle}}
$$

This event excludes:

```text
green square
```

because the green square is not blue.

So in an RSA model, an event can be understood as:

> the set of possible states compatible with an utterance.

---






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

```text id="cn9z7z"
p = principal and interest
i = interest and principal
```

The sample space is:

$$
\Omega = {pp, pi, ip, ii}
$$

Now define a random variable $X$:

```text id="11oegl"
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

```text id="m6fbs2"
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

```text id="3zujvh"
real outcomes
```

and:

```text id="tjvqpl"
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

```text id="wm1eg8"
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




---






## 2.7 Continuous Random Variables and Probability Density Functions

### 1. Why We Need Continuous Random Variables

In earlier sections, we studied **discrete random variables**.

A discrete random variable can take values from a finite or countably infinite set.

For example:

```text
number of heads in two coin flips: 0, 1, 2
number of p outcomes: 0, 1, 2
choice of word order: p or i
```

These values are separate and countable.

But many real-world measurements are not like this. They can vary along a continuous scale.

For example:

```text
reaction time
speech duration
pitch
formant frequency
height
weight
age
time before a child hears a certain linguistic structure
```

These variables can take many possible values along a real-number continuum.

For example, reaction time could be:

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

and so on.

So we need **continuous random variables**.

A continuous random variable can take values along a continuum of real numbers.


### 2. Discrete vs. Continuous Random Variables

The key difference is:

| Type                       | Possible Values            | Example         | Probability Tool |
| -------------------------- | -------------------------- | --------------- | ---------------- |
| discrete random variable   | separate, countable values | number of heads | PMF              |
| continuous random variable | values along a continuum   | reaction time   | PDF              |

A **discrete random variable** uses a **probability mass function**.

A **continuous random variable** uses a **probability density function**.


### 3. Probability Mass Function vs. Probability Density Function

A **probability mass function**, or **PMF**, gives probability to exact values.

For example, if $X$ is the number of heads in two coin flips:

$$
P(X=0)
$$

$$
P(X=1)
$$

$$
P(X=2)
$$

These exact values can each have positive probability.

But for a continuous random variable, we do not usually ask for the probability of one exact point.

For example:

$$
P(X = 0.5)
$$

For a continuous random variable, this probability is:

$$
P(X = 0.5) = 0
$$

This is because a single point has no width.

Instead, we ask for the probability that $X$ falls inside an interval:

$$
P(0.4 \le X \le 0.6)
$$

So the key difference is:

| Function | Used For                    | What It Gives                        |
| -------- | --------------------------- | ------------------------------------ |
| PMF      | discrete random variables   | probability of exact values          |
| PDF      | continuous random variables | density; probability comes from area |



### 4. What Is a Probability Density Function?

A **probability density function**, or **PDF**, is a function that assigns a non-negative density to every real number.

Levy writes the PDF as:

$$
p(x)
$$

The PDF must satisfy two important properties.

First, it must be non-negative:

$$
p(x) \ge 0
$$

This means:

> Density cannot be negative.

Second, the total area under the PDF curve must equal 1:

$$
\int_{-\infty}^{\infty} p(x) dx = 1
$$

This is the continuous version of the properness requirement.

For a discrete PMF, probabilities add up to 1:

$$
\sum_x P(X=x) = 1
$$

For a continuous PDF, densities integrate to 1:

$$
\int_{-\infty}^{\infty} p(x) dx = 1
$$



### 5. Understanding the Integral

The formula:

$$
\int_{-\infty}^{\infty} p(x) dx = 1
$$

means:

> If we add up all the probability density across the whole real number line, the total probability is 1.

The symbol:

$$
\int
$$

means an **integral**.

An integral calculates area under a curve.

So:

$$
\int_{-\infty}^{\infty} p(x) dx
$$

means:

> the total area under the PDF curve from negative infinity to positive infinity.

Because the random variable must take some value, the total probability must be 1.



### 6. PDF Value Is Not the Same as Probability

A PDF value is a **height**, not a probability.

For example, suppose:

$$
p(0.5)=2
$$

This does not mean:

$$
P(X=0.5)=2
$$

That would be impossible, because probabilities cannot be greater than 1.

Instead:

$$
p(0.5)=2
$$

means:

> the density curve has height 2 at $x=0.5$.

Probability comes from **area**, not height.

For an interval:

$$
P(a \le X \le b) = \int_a^b p(x) dx
$$

This means:

> The probability that $X$ falls between $a$ and $b$ is the area under the PDF curve from $a$ to $b$.



### 7. Why $P(X=x)=0$ for Continuous Variables

For a continuous random variable, the probability of one exact point is zero.

This can be written as:

$$
P(X=x)=P(x \le X \le x)
$$

The interval from $x$ to $x$ has no width.

So:

$$
P(x \le X \le x) = 
\int_x^x p(t) dt
$$

But an integral from $x$ to $x$ is zero:

$$
\int_x^x p(t)dt = 0
$$

Therefore:

$$
P(X=x)=0
$$

The key idea is:

```text
PDF value = height

Probability = area

A single point has height,
but it has no width.

No width means no area.

No area means zero probability.
```

This does not mean that the value $x$ is impossible. It only means that the probability of getting exactly one infinitely precise value is zero.

For continuous variables, probability becomes meaningful over intervals.



### 8. Example: Time Before an Infant Hears a Parasitic Gap


Suppose $X$ is:

```text
the amount of time that an infant lives before hearing a parasitic gap
```

This is naturally modeled as a continuous random variable.

Why?

Because time is continuous.

The infant might hear a parasitic gap after:

$$
100.5
$$

days, or:

$$
100.51
$$

days, or:

$$
100.501
$$

days.

There are many possible values.

Also, the time must be positive.

So the density should satisfy:

$$
p(x) > 0
$$

only when:

$$
x > 0
$$

For impossible values, such as negative time, the density should be:

$$
p(x)=0
$$

for:

$$
x \le 0
$$



### 9. The Uniform Distribution

The simplest continuous distribution is the **uniform distribution**.

A uniform distribution assigns equal density to every point inside an interval.

Suppose the interval is:

$$
[a,b]
$$

This means the random variable can take values between $a$ and $b$.

For a uniform distribution:

```text
all values between a and b are treated equally
```

The density is constant inside the interval and zero outside the interval.

Because the total area must equal 1, the height of the density must be:

$$
\frac{1}{b-a}
$$

So the PDF is:

| Condition       |          $p(x)$ |
| --------------- | --------------: |
| $a \le x \le b$ | $\frac{1}{b-a}$ |
| otherwise       |             $0$ |

This means:

* if $x$ is inside $[a,b]$, the density is $\frac{1}{b-a}$;
* if $x$ is outside $[a,b]$, the density is $0$.



### 10. Why the Uniform Density Is $\frac{1}{b-a}$

The interval $[a,b]$ has width:

$$
b-a
$$

The PDF has constant height:

$$
\frac{1}{b-a}
$$

So the total area is:

$$
\text{area} = \text{width} \times \text{height}
$$

Substitute the values:

$$
\text{area} = (b-a) \times \frac{1}{b-a}
$$

So:

$$
\text{area} = 1
$$

This satisfies the properness requirement:

$$
\int_{-\infty}^{\infty} p(x)dx = 1
$$

In plain English:

> The wider the interval, the lower the density must be, because the total area must stay equal to 1.



### 11. Notation for the Uniform Distribution

$$
X \sim U(a,b)
$$

This is read as:

```text
X is distributed uniformly on the interval from a to b
```

or:

```text
X follows a uniform distribution with parameters a and b
```

Here:

* $X$ is the random variable;
* $U$ means uniform distribution;
* $a$ is the lower boundary;
* $b$ is the upper boundary.



### 12. Example: Ancient Aramaic Documents


Suppose the written language of Ancient Aramaic was used roughly from:

$$
-1000
$$

to:

$$
-500
$$

Here negative numbers represent years B.C.E.

So the interval is:

$$
[-1000,-500]
$$

A simple model is:

$$
X \sim U(-1000,-500)
$$

This means:

> The date of an Ancient Aramaic document is modeled as uniformly distributed between 1000 B.C.E. and 500 B.C.E.

The width of the interval is:

$$
-500 - (-1000)
$$

Calculate:

$$
-500 + 1000 = 500
$$

So the interval width is:

$$
500
$$

Therefore, the density is:

$$
p(x)=\frac{1}{500}
$$

for:

$$
x \in [-1000,-500]
$$



### 13. Calculating an Interval Probability

Suppose one document is dated to:

$$
-850
$$

That is, 850 B.C.E.

We ask:

> What is the probability that another document is within 50 years of this date?

Within 50 years of $-850$ means:

$$
[-900,-800]
$$

So the probability is:

$$
P(X \in [-900,-800])
$$

Because the distribution is uniform:

$$
P(X \in [-900,-800]) = 
\int_{-900}^{-800} \frac{1}{500}dx
$$

The interval width is:

$$
-800 - (-900)
$$

which is:

$$
100
$$

So the probability is:

$$
\frac{100}{500}
$$

Therefore:

$$
P(X \in [-900,-800]) = \frac{1}{5}
$$

or:

$$
0.2
$$

This means:

> Under the simple uniform model, there is a 20% probability that another document falls within 50 years of 850 B.C.E.



### 14. Change of Variables

Levy next discusses **change of variables** for continuous probability densities.

This matters because the same real-world measurement can be expressed in different units.

For example, in phonetics, pitch can be measured in:

```text
Hertz
```

or:

```text
log-Hertz
```

The same sound can be represented using different scales.

When we change the measurement scale, the probability density changes.

This is because density depends on the unit of measurement.



### 15. Why Density Changes When Units Change

A continuous probability density is not a probability by itself.

It is probability per unit.

For example, if pitch is measured in Hertz, the density has units like:

```text
probability per Hertz
```

If we change the unit to log-Hertz, the density becomes:

```text
probability per log-Hertz
```

The total probability must still be 1, but the height of the density curve can change.

This is why Levy emphasizes that a PDF can be greater than 1.

That is not a problem.

The only requirement is:

$$
\int_{-\infty}^{\infty} p(x) dx = 1
$$

In simple terms:

```text
The height of a PDF can change when the scale changes.

But the total area under the curve must remain 1.
```



### 16. Example: Hertz and Log-Hertz

Suppose $X$ is uniformly distributed over the Hertz range:

$$
[100,1000]
$$

So:

$$
X \sim U(100,1000)
$$

Now define a new random variable:

$$
Y = \log_{10}X
$$

This means:

> $Y$ measures the same pitch on a log-Hertz scale.

The range of $Y$ is:

$$
[2,3]
$$

because:

$$
\log_{10}(100)=2
$$

and:

$$
\log_{10}(1000)=3
$$

To convert density from $X$ to $Y$, we need a change of variables.

Levy writes this idea as:

$$
X = g(Y)
$$

If:

$$
Y=\log_{10}X
$$

then:

$$
X=10^Y
$$

So:

$$
g(y)=10^y
$$

The derivative is:

$$
\frac{dg}{dy}=10^y \log 10
$$

The new density depends on both:

1. the old density at $X=g(y)$;
2. the derivative of the transformation.

The general idea is:

```text
new density = old density × stretching factor
```



### 17. Why a PDF Can Be Greater Than 1

A PMF cannot be greater than 1.

For a discrete random variable:

$$
P(X=x) \le 1
$$

because $P(X=x)$ is a probability.

But a PDF value is not a probability.

It is a density.

So it can be greater than 1.

For example:

$$
p(y)=2.5
$$

This does not mean:

$$
P(Y=y)=2.5
$$

It only means that the density curve has height 2.5 at that point.

If the interval is small, the area can still be less than 1.

For example, if the density is about 2.5 over an interval of width 0.1, the area is approximately:

$$
2.5 \times 0.1 = 0.25
$$

This is a valid probability.

The key idea is:

| PMF                     | PDF                      |
| ----------------------- | ------------------------ |
| gives probability       | gives density            |
| must be between 0 and 1 | can be greater than 1    |
| sums to 1               | integrates to 1          |
| for discrete variables  | for continuous variables |



### 18. Cumulative Distribution Function for Continuous Variables

For a continuous random variable, the CDF is again defined as:

$$
F(x)=P(X \le x)
$$

But now we compute it using an integral:

$$
F(x)=\int_{-\infty}^{x} p(t)dt
$$

This means:

> The CDF at $x$ is the area under the PDF curve from negative infinity up to $x$.

The CDF gives cumulative probability.



### 19. Interval Probability from the CDF

For continuous random variables, the probability that $X$ falls between two values $x$ and $y$ is:

$$
P(x \le X \le y) = 
\int_x^y p(t)dt
$$

This same probability can also be written using the CDF:

$$
P(x \le X \le y)=F(y)-F(x)
$$

Why?

Because:

$$
F(y)
$$

is the area from $-\infty$ to $y$.

And:

$$
F(x)
$$

is the area from $-\infty$ to $x$.

So:

$$
F(y)-F(x)
$$

leaves only the area from $x$ to $y$.

That area is exactly:

$$
P(x \le X \le y)
$$



### 20. Why the CDF Is Often Important for Continuous Variables

For continuous random variables:

$$
P(X=x)=0
$$

So exact point probabilities are not very useful.

Instead, we usually care about intervals:

$$
P(x \le X \le y)
$$

The CDF is useful because it makes interval probabilities easy:

$$
P(x \le X \le y)=F(y)-F(x)
$$

This is why Levy notes that the cumulative distribution is often more important than the density when working with continuous random variables.



### 21. Key Terms

| Term                             | Meaning                                                          |
| -------------------------------- | ---------------------------------------------------------------- |
| continuous random variable       | a random variable that can take values along a continuum         |
| continuum                        | an uncountably infinite range of values                          |
| probability density function     | a function that gives probability density over real values       |
| density                          | probability per unit; not probability itself                     |
| integral                         | mathematical operation for calculating area under a curve        |
| properness                       | total probability must equal 1                                   |
| uniform distribution             | a continuous distribution with constant density over an interval |
| parameter                        | a value that defines a distribution                              |
| change of variables              | converting a density from one measurement scale to another       |
| cumulative distribution function | function giving $P(X \le x)$                                     |
| interval probability             | probability that $X$ falls inside a range                        |



### 22. Core Formulas

**PDF properness**

$$
\int_{-\infty}^{\infty} p(x)dx = 1
$$

**Interval probability from PDF**

$$
P(a \le X \le b)=\int_a^b p(x)dx
$$

**Uniform distribution notation**

$$
X \sim U(a,b)
$$

**Uniform distribution density**

| Condition       |          $p(x)$ |
| --------------- | --------------: |
| $a \le x \le b$ | $\frac{1}{b-a}$ |
| otherwise       |             $0$ |

**Continuous CDF**

$$
F(x)=P(X \le x)=\int_{-\infty}^{x}p(t)dt
$$

**Interval probability from CDF**

$$
P(x \le X \le y)=F(y)-F(x)
$$

---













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

---








## 2.9 Expected Values and Variance

### 1. Why This Section Matters

These two ideas answer different questions.

| Concept | Main Question |
|---|---|
| Expected value | Where is the center of the distribution? |
| Variance | How spread out is the distribution? |

In simple terms:

```text
Expected value tells us the average or central tendency.

Variance tells us how much the values vary around that average.
```


### 2. Expected Value: Basic Idea

The **expected value** of a random variable $X$ is also called the:

* expectation
* mean
* average
* long-run average

It can be written in several ways:

$$
E(X)
$$

$$
E[X]
$$

$$
\langle X \rangle
$$

$$
\mu
$$

All of these refer to the same basic idea:

> The expected value is the average value of a random variable, weighted by probability.

This does not always mean that the random variable will actually take that value.

It means that if we repeated the random process many times, the average result would approach the expected value.



### 3. Expected Value for a Discrete Random Variable

For a discrete random variable $X$, the expected value is:

$$
E(X)=\sum_i x_i P(X=x_i)
$$

This means:

> Multiply each possible value by its probability, and then add all the results together.

The components are:

| Symbol     | Meaning                                |
| ---------- | -------------------------------------- |
| $X$        | random variable                        |
| $x_i$      | one possible value of $X$              |
| $P(X=x_i)$ | probability that $X$ takes value $x_i$ |
| $\sum_i$   | add over all possible values           |
| $E(X)$     | expected value of $X$                  |

The formula can be understood as:

```text
expected value = value × probability, added over all possible values
```



### 4. Simple Discrete Example

Suppose a random variable $X$ has three possible values.

| $x_i$ | $P(X=x_i)$ | $x_iP(X=x_i)$ |
| ----: | ---------: | ------------: |
|     1 |        0.2 |           0.2 |
|     2 |        0.3 |           0.6 |
|     3 |        0.5 |           1.5 |

Then:

$$
E(X)=1 \times 0.2 + 2 \times 0.3 + 3 \times 0.5
$$

So:

$$
E(X)=0.2+0.6+1.5
$$

Therefore:

$$
E(X)=2.3
$$

The expected value is:

$$
2.3
$$

Notice that $X$ can only take the values 1, 2, or 3.

It cannot actually take the value 2.3.

So expected value is not necessarily a possible outcome.

It is the probability-weighted average.



### 5. Expected Value of a Bernoulli Random Variable

A Bernoulli random variable has two possible values:

| Outcome | Value |
| ------- | ----: |
| failure |   $0$ |
| success |   $1$ |

If the success probability is $\pi$, then:

$$
P(X=1)=\pi
$$

and:

$$
P(X=0)=1-\pi
$$

The expected value is:

$$
E(X)=0 \times P(X=0) + 1 \times P(X=1)
$$

Substitute the probabilities:

$$
E(X)=0 \times (1-\pi) + 1 \times \pi
$$

The first term becomes zero:

$$
0 \times (1-\pi)=0
$$

The second term is:

$$
1 \times \pi = \pi
$$

So:

$$
E(X)=\pi
$$

This means:

> The expected value of a Bernoulli random variable is its probability of success.



### 6. Intuition for the Bernoulli Expected Value

Suppose:

$$
\pi=0.7
$$

Then:

$$
P(X=1)=0.7
$$

and:

$$
P(X=0)=0.3
$$

The expected value is:

$$
E(X)=0 \times 0.3 + 1 \times 0.7
$$

So:

$$
E(X)=0.7
$$

This means that if we repeat the Bernoulli trial many times, the average value of $X$ will be close to 0.7.

For example, if we run 100 trials, we expect about 70 successes.


### 7. Expected Value for a Continuous Random Variable

For a continuous random variable, we use an integral instead of a sum.

The expected value is:

$$
E(X)=\int_{-\infty}^{\infty} x p(x)dx
$$

This is the continuous version of:

$$
E(X)=\sum_i x_i P(X=x_i)
$$

The difference is:

| Discrete Case        | Continuous Case                    |
| -------------------- | ---------------------------------- |
| add using a sum      | add using an integral              |
| uses PMF             | uses PDF                           |
| $P(X=x_i)$           | $p(x)$                             |
| $\sum_i x_iP(X=x_i)$ | $\int_{-\infty}^{\infty} xp(x)dx$ |

The components are:

| Symbol  | Meaning                               |
| ------- | ------------------------------------- |
| $x$     | possible value of the random variable |
| $p(x)$  | probability density at $x$            |
| $dx$    | tiny interval width                   |
| $xp(x)$ | value weighted by density             |
| $\int$  | continuous summation                  |
| $E(X)$  | expected value                        |

In simple terms:

```text
For continuous variables, expected value is the center of the distribution,
computed by accumulating value × density over the whole real line.
```



### 8. Expected Value of a Uniform Distribution

For a uniform distribution on the interval:

$$
[a,b]
$$

all values between $a$ and $b$ have equal density.

The expected value is exactly in the middle of the interval:

$$
E(X)=\frac{a+b}{2}
$$

For example, suppose:

$$
X \sim U(0,10)
$$

Then:

$$
E(X)=\frac{0+10}{2}
$$

So:

$$
E(X)=5
$$

This makes sense because the distribution is evenly spread from 0 to 10.

The center is 5.



### 9. Variance: Basic Idea

The **variance** measures how spread out a random variable is.

Expected value tells us the center.

Variance tells us how far values tend to be from the center.

The variance is defined as:

$$
Var(X)=E[(X-E(X))^2]
$$

This means:

> Variance is the expected squared distance from the mean.

The components are:

| Expression      | Meaning                   |
| --------------- | ------------------------- |
| $E(X)$          | mean of $X$               |
| $X-E(X)$        | deviation from the mean   |
| $(X-E(X))^2$    | squared deviation         |
| $E[(X-E(X))^2]$ | average squared deviation |

In plain language:

```text
1. Find the mean.
2. Measure how far each value is from the mean.
3. Square those distances.
4. Take the average of the squared distances.
```


### 10. Why We Square the Deviation

If we simply averaged deviations:

$$
X-E(X)
$$

positive and negative deviations would cancel each other out.

For example:

| Value | Mean | Deviation |
| ----: | ---: | --------: |
|     2 |    5 |        -3 |
|     8 |    5 |         3 |

The deviations are:

$$
-3
$$

and:

$$
3
$$

If we add them:

$$
-3+3=0
$$

This would incorrectly suggest no variation.

So we square the deviations:

$$
(-3)^2=9
$$

$$
3^2=9
$$

Now both deviations contribute positively to the measure of spread.



### 11. Alternative Formula for Variance

Variance can also be written as:

$$
Var(X)=E[X^2]-E[X]^2
$$

This means:

> Variance equals the expected value of $X^2$ minus the square of the expected value of $X$.

The formula is useful because it is often easier to calculate.

The two forms are equivalent:

$$
Var(X)=E[(X-E(X))^2]
$$

and:

$$
Var(X)=E[X^2]-E[X]^2
$$

The first formula is more intuitive.

The second formula is often more convenient for computation.



### 12. Standard Deviation

Variance is often denoted:

$$
\sigma^2
$$

The positive square root of variance is called the **standard deviation**:

$$
\sigma = \sqrt{Var(X)}
$$

The difference is:

| Quantity           | Meaning                             |
| ------------------ | ----------------------------------- |
| variance           | average squared deviation           |
| standard deviation | typical deviation in original units |

Variance uses squared units.

Standard deviation returns to the original unit of measurement.

For example, if $X$ is measured in seconds, variance is measured in squared seconds, but standard deviation is measured in seconds.



### 13. Variance of a Bernoulli Random Variable

For a Bernoulli random variable:

$$
X \in {0,1}
$$

and:

$$
P(X=1)=\pi
$$

$$
P(X=0)=1-\pi
$$

We already know:

$$
E(X)=\pi
$$

Using the definition:

$$
Var(X)=E[(X-E(X))^2]
$$

we get:

$$
Var(X)=E[(X-\pi)^2]
$$

Because $X$ has only two values, we sum over $0$ and $1$:

$$
Var(X)=\sum_{x \in {0,1}}(x-\pi)^2P(X=x)
$$

Now calculate each part.

When:

$$
x=0
$$

the squared deviation is:

$$
(0-\pi)^2=\pi^2
$$

and:

$$
P(X=0)=1-\pi
$$

So the first part is:

$$
\pi^2(1-\pi)
$$

When:

$$
x=1
$$

the squared deviation is:

$$
(1-\pi)^2
$$

and:

$$
P(X=1)=\pi
$$

So the second part is:

$$
(1-\pi)^2\pi
$$

Therefore:

$$
Var(X)=\pi^2(1-\pi)+(1-\pi)^2\pi
$$

Factor out:

$$
\pi(1-\pi)
$$

Then:

$$
Var(X)=\pi(1-\pi)[\pi+(1-\pi)]
$$

Since:

$$
\pi+(1-\pi)=1
$$

we get:

$$
Var(X)=\pi(1-\pi)
$$

So the variance of a Bernoulli random variable is:

$$
Var(X)=\pi(1-\pi)
$$



### 14. Understanding Bernoulli Variance

The Bernoulli variance is:

$$
Var(X)=\pi(1-\pi)
$$

This value depends on $\pi$.

If:

$$
\pi=0
$$

then:

$$
Var(X)=0(1-0)=0
$$

There is no variation because the outcome is always 0.

If:

$$
\pi=1
$$

then:

$$
Var(X)=1(1-1)=0
$$

There is no variation because the outcome is always 1.

If:

$$
\pi=0.5
$$

then:

$$
Var(X)=0.5(1-0.5)
$$

So:

$$
Var(X)=0.5 \times 0.5=0.25
$$

This is the maximum variance.

The intuition is:

```text
When π = 0 or π = 1, the outcome is certain.

When π = 0.5, the outcome is most uncertain.

So the variance is largest at π = 0.5.
```



### 15. Variance of a Uniform Distribution

For a uniform distribution on:

$$
[a,b]
$$

the variance is:

$$
Var(X)=\frac{(b-a)^2}{12}
$$

The width of the interval is:

$$
b-a
$$

So the variance depends on how wide the interval is.

If the interval is narrow, the variance is small.

If the interval is wide, the variance is large.

For example, suppose:

$$
X \sim U(0,12)
$$

Then:

$$
Var(X)=\frac{(12-0)^2}{12}
$$

So:

$$
Var(X)=\frac{144}{12}
$$

Therefore:

$$
Var(X)=12
$$

The standard deviation is:

$$
\sigma=\sqrt{12}
$$

which is approximately:

$$
3.46
$$



### 16. Rescaling a Random Variable

Suppose we define a new random variable:

$$
Y=a+bX
$$

This means that $Y$ is a linear transformation of $X$.

The variance changes according to:

$$
Var(Y)=b^2Var(X)
$$

The constant $a$ does not affect variance.

Why?

Because adding $a$ only shifts all values by the same amount.

It changes the location, but not the spread.

The multiplier $b$ does affect variance.

If we multiply $X$ by $b$, then distances from the mean are also multiplied by $b$.

Because variance uses squared deviations, the variance is multiplied by:

$$
b^2
$$

So:

$$
Var(a+bX)=b^2Var(X)
$$

---



**Variance Under a Linear Transformation**

Suppose we define a new random variable:

$$
Y = a + bX
$$

This means that $Y$ is a linear transformation of $X$.

The variance changes according to:

$$
Var(Y)=b^2Var(X)
$$

This equation means:

- $a$ shifts the distribution left or right;
- $b$ stretches or shrinks the distribution;
- variance measures **squared distance from the mean**.

The mean of $Y$ is:

$$
E(Y)=a+bE(X)
$$

So the deviation of $Y$ from its mean is:

$$
Y-E(Y)
$$

Substitute $Y=a+bX$:

$$
Y-E(Y)=(a+bX)-(a+bE(X))
$$

The two $a$ terms cancel:

$$
Y-E(Y)=bX-bE(X)
$$

Factor out $b$:

$$
Y-E(Y)=b(X-E(X))
$$

Variance squares this deviation:

$$
Var(Y)=E[(Y-E(Y))^2]
$$

So:

$$
Var(Y)=E[[b(X-E(X))]^2]
$$

Because the whole expression is squared, $b$ becomes $b^2$:

$$
Var(Y)=E[b^2(X-E(X))^2]
$$

Since $b^2$ is a constant, it can be moved outside the expectation:

$$
Var(Y)=b^2E[(X-E(X))^2]
$$

But:

$$
E[(X-E(X))^2]=Var(X)
$$

Therefore:

$$
Var(Y)=b^2Var(X)
$$

The key idea is:

```text
Adding a changes location, not spread.

Multiplying by b changes the distance from the mean.

Because variance uses squared distance, the effect of b becomes b².
```







---

### 17. Example of Rescaling

Suppose:

$$
Var(X)=4
$$

and we define:

$$
Y=3+2X
$$

Here:

$$
a=3
$$

and:

$$
b=2
$$

Then:

$$
Var(Y)=2^2Var(X)
$$

So:

$$
Var(Y)=4 \times 4
$$

Therefore:

$$
Var(Y)=16
$$

The addition of 3 does not affect the variance.

Only the multiplication by 2 affects the variance.



### 18. Expected Value vs. Variance

Expected value and variance describe different aspects of a distribution.

| Quantity           | What It Measures         | Question Answered                           |
| ------------------ | ------------------------ | ------------------------------------------- |
| expected value     | center                   | Where is the distribution located?          |
| variance           | spread                   | How much do values vary around the center?  |
| standard deviation | spread in original units | What is the typical distance from the mean? |

Two distributions can have the same expected value but different variances.

For example:

| Distribution      | Mean | Spread         |
| ----------------- | ---: | -------------- |
| values close to 5 |    5 | small variance |
| values far from 5 |    5 | large variance |

So the mean alone is not enough.

We also need variance to understand the distribution.



### 19. Linguistic Interpretation

In linguistic modeling, expected value and variance are useful whenever we model uncertain quantities.

For example:

| Random Variable             | Expected Value          | Variance                          |
| --------------------------- | ----------------------- | --------------------------------- |
| reaction time               | average processing time | variability in processing time    |
| word duration               | average duration        | variability in pronunciation      |
| number of correct responses | expected accuracy       | variability across trials         |
| rating score                | average rating          | variability in judgments          |
| word frequency              | expected frequency      | variability across corpus samples |

For example, if $X$ is reaction time, then:

$$
E(X)
$$

is the average reaction time.

And:

$$
Var(X)
$$

tells us how much reaction times vary around the average.

A small variance means responses are consistent.

A large variance means responses are widely spread.

---

### 20. Key Terms

| Term               | Meaning                                           |
| ------------------ | ------------------------------------------------- |
| expected value     | probability-weighted average of a random variable |
| expectation        | another name for expected value                   |
| mean               | another name for expected value                   |
| $\mu$              | common symbol for the mean                        |
| variance           | expected squared deviation from the mean          |
| deviation          | distance from the mean                            |
| squared deviation  | deviation multiplied by itself                    |
| standard deviation | square root of variance                           |
| $\sigma^2$         | common symbol for variance                        |
| $\sigma$           | common symbol for standard deviation              |
| rescaling          | transforming a random variable by $Y=a+bX$        |

---











## 2.10 The Normal Distribution

### 1. Why the Normal Distribution Matters

The **normal distribution** is one of the most important continuous probability distributions.

It is often used when values cluster around a central point, with fewer values appearing far away from that center.

In many fields, including linguistics, psychology, phonetics, and statistics, many measurements are often modeled with a normal distribution.

Examples include:

```text
reaction times
vowel formant frequencies
speech duration
test scores
rating judgments
measurement errors
```

The normal distribution is also called the **Gaussian distribution**.

Its shape is often described as a **bell-shaped curve**.



### 2. Two Parameters of the Normal Distribution

A normal distribution is characterized by two parameters:

| Parameter  | Meaning               |
| ---------- | --------------------- |
| $\mu$      | mean / expected value |
| $\sigma^2$ | variance              |
| $\sigma$   | standard deviation    |

The mean $\mu$ controls the **center** of the distribution.

The variance $\sigma^2$ controls the **spread** of the distribution.

The standard deviation $\sigma$ is the square root of the variance:

$$
\sigma = \sqrt{\sigma^2}
$$

So if:

$$
\sigma^2 = 4
$$

then:

$$
\sigma = 2
$$



### 3. Notation for the Normal Distribution

If a random variable $X$ follows a normal distribution with mean $\mu$ and variance $\sigma^2$, we write:

$$
X \sim N(\mu,\sigma^2)
$$

This is read as:

```text
X is normally distributed with mean μ and variance σ².
```

For example:

$$
X \sim N(0,1)
$$

means:

```text
X follows a normal distribution with mean 0 and variance 1.
```



### 4. Probability Density Function of the Normal Distribution

The probability density function of the normal distribution is:

$$
p(x)=\frac{1}{\sqrt{2\pi\sigma^2}}
\exp\left[
-\frac{(x-\mu)^2}{2\sigma^2}
\right]
$$

This formula may look intimidating at first, but it can be understood piece by piece.

The formula has three main components:

1. a normalizing constant;
2. a scaling factor determined by the variance;
3. the squared distance of $x$ from the mean.


### 5. Component 1: The Normalizing Constant

The first part is:

$$
\frac{1}{\sqrt{2\pi\sigma^2}}
$$

This is the **normalizing constant**.

Its job is to make sure that the total area under the density curve equals 1.

For any probability density function, we need:

$$
\int_{-\infty}^{\infty} p(x)dx = 1
$$

So this constant makes the normal distribution a proper probability distribution.

In simple terms:

```text
The normalizing constant adjusts the height of the curve
so that the total area under the curve is exactly 1.
```


### 6. Component 2: The Scaling Factor $2\sigma^2$

Inside the exponential part, we have:

$$
2\sigma^2
$$

This appears in the denominator:

$$
-\frac{(x-\mu)^2}{2\sigma^2}
$$

The term $\sigma^2$ is the variance.

It controls how widely spread out the distribution is.

If $\sigma^2$ is large, the denominator is large. This makes the negative exponent smaller in size, so the density decreases more slowly as $x$ moves away from the mean.

The result is a wider and flatter curve.

If $\sigma^2$ is small, the denominator is small. This makes the negative exponent larger in size, so the density decreases more quickly as $x$ moves away from the mean.

The result is a narrower and taller curve.

In simple terms:

```text
Large variance → wide, flat normal curve

Small variance → narrow, tall normal curve
```



### 7. Component 3: The Squared Distance $(x-\mu)^2$

The numerator inside the exponential is:

$$
(x-\mu)^2
$$

This measures how far $x$ is from the mean $\mu$.

The expression:

$$
x-\mu
$$

is the distance from $x$ to the mean.

The expression:

$$
(x-\mu)^2
$$

is the squared distance.

Because it is squared, values above and below the mean are treated symmetrically.

For example, suppose:

$$
\mu=0
$$

Then:

$$
x=2
$$

and:

$$
x=-2
$$

are equally far from the mean.

Both have squared distance:

$$
(2-0)^2=4
$$

and:

$$
(-2-0)^2=4
$$

So the normal distribution is symmetric around its mean.



### 8. Why Density Decreases Away from the Mean

The exponent in the normal distribution is:

$$
-\frac{(x-\mu)^2}{2\sigma^2}
$$

The negative sign is important.

When $x$ is close to $\mu$, the squared distance is small.

So the exponent is close to 0.

Since:

$$
\exp(0)=1
$$

the density is high near the mean.

When $x$ is far from $\mu$, the squared distance is large.

Then the exponent becomes a large negative number.

For example:

$$
\exp(-4)
$$

is much smaller than:

$$
\exp(-1)
$$

So the density gets smaller as $x$ moves farther away from the mean.

The key idea is:

```text
The farther x is from the mean,
the lower its probability density becomes.
```



### 9. What Does $\exp$ Mean?

The expression:

$$
\exp[x]
$$

means:

$$
e^x
$$

So:

$$
\exp\left[
-\frac{(x-\mu)^2}{2\sigma^2}
\right]
$$

means:

$$
e^{-\frac{(x-\mu)^2}{2\sigma^2}}
$$

The notation $\exp[\cdot]$ is often used when the exponent is long or complex.

It makes the formula easier to read.



### 10. Shape of the Normal Distribution

The normal distribution has several important shape properties.

| Property                        | Explanation                               |
| ------------------------------- | ----------------------------------------- |
| bell-shaped                     | highest in the middle, lower at the sides |
| symmetric                       | left and right sides mirror each other    |
| centered at $\mu$               | the peak is at the mean                   |
| spread controlled by $\sigma^2$ | larger variance means wider curve         |
| total area equals 1             | it is a proper probability density        |

The mean determines where the curve is located.

The variance determines how spread out the curve is.


### 11. Example: Changing the Mean

Suppose we compare two normal distributions:

$$
X_1 \sim N(0,1)
$$

and:

$$
X_2 \sim N(2,1)
$$

They have the same variance:

$$
\sigma^2=1
$$

but different means:

$$
\mu=0
$$

and:

$$
\mu=2
$$

The second distribution has the same shape as the first one, but it is shifted to the right.

In simple terms:

```text
Changing μ moves the curve left or right.
```



### 12. Example: Changing the Variance

Suppose we compare:

$$
X_1 \sim N(0,1)
$$

and:

$$
X_2 \sim N(0,2)
$$

They have the same mean:

$$
\mu=0
$$

but different variances.

The distribution with variance 2 is more spread out.

Now compare:

$$
X_3 \sim N(0,0.5)
$$

This distribution has smaller variance, so it is narrower and taller.

In simple terms:

```text
Changing σ² changes the spread of the curve.
```



### 13. The CDF of the Normal Distribution

The cumulative distribution function, or CDF, is:

$$
F(x)=P(X \le x)
$$

For a continuous random variable, it is calculated as:

$$
F(x)=\int_{-\infty}^{x}p(t)dt
$$

For the normal distribution, the CDF does not have a simple closed-form expression.

This means:

> We usually cannot write the normal CDF as a simple formula using elementary functions.

Instead, we calculate it numerically.

Most statistical software can compute normal CDF values.

Examples include:

```text
R
Python
Excel
SPSS
JASP
Jamovi
```


### 14. Interval Probabilities for the Normal Distribution

For a continuous random variable, probability is calculated over intervals.

For example:

$$
P(a \le X \le b)
$$

For the normal distribution, this is:

$$
P(a \le X \le b)=\int_a^b p(x)dx
$$

Using the CDF, we can write:

$$
P(a \le X \le b)=F(b)-F(a)
$$

This means:

> The probability that $X$ falls between $a$ and $b$ is the cumulative probability up to $b$ minus the cumulative probability up to $a$.


### 15. Phonetics Example: F1 of the Vowel $[i]$

Levy gives an example from phonetics.

Suppose we record an adult male native speaker of American English pronouncing the vowel:

$$
[i]
$$

The F1 formant frequency of this vowel may be modeled as normally distributed with:

$$
\mu=267
$$

and standard deviation:

$$
\sigma=36.9
$$

So we can write:

$$
F1 \sim N(267,36.9^2)
$$

Here:

* $267$ Hz is the mean F1 frequency;
* $36.9$ Hz is the standard deviation;
* $36.9^2$ is the variance.



### 16. The Question in the Example

The question is:

> What is the probability that the F1 frequency falls between 225 Hz and 267 Hz?

In mathematical form:

$$
P(225 \le F1 \le 267)
$$

Because $F1$ is continuous, we compute this probability using an integral:

$$
P(225 \le F1 \le 267)=\int_{225}^{267}p(x)dx
$$

Using the CDF:

$$
P(225 \le F1 \le 267)=F(267)-F(225)
$$



### 17. Why $F(267)=0.5$

The normal distribution is symmetric around its mean.

Here the mean is:

$$
\mu=267
$$

So exactly half of the probability is below 267, and half is above 267.

Therefore:

$$
F(267)=0.5
$$

This is true for any normal distribution:

$$
F(\mu)=0.5
$$

because the mean is the center of the symmetric distribution.



### 18. Calculating the Example

We want:

$$
P(225 \le F1 \le 267)
$$

Using the CDF:

$$
P(225 \le F1 \le 267)=F(267)-F(225)
$$

From statistical software:

$$
F(267)=0.5
$$

and:

$$
F(225)=0.12
$$

So:

$$
P(225 \le F1 \le 267)=0.5-0.12
$$

Therefore:

$$
P(225 \le F1 \le 267)=0.38
$$

This means:

> There is a 38% probability that the F1 frequency falls between 225 Hz and 267 Hz.



### 19. Understanding the Result

The interval:

$$
[225,267]
$$

is below the mean but not extremely far below it.

Because the mean is:

$$
267
$$

and the standard deviation is:

$$
36.9
$$

the lower bound 225 is about:

$$
267-225=42
$$

Hz below the mean.

This is a little more than one standard deviation:

$$
\frac{42}{36.9}\approx 1.14
$$

So the interval from 225 to 267 covers the region from about 1.14 standard deviations below the mean up to the mean.

That region contains about 38% of the distribution.



### 20. Standard Normal Distribution

A normal distribution with mean 0 and variance 1 is called the **standard normal distribution**.

It is written as:

$$
X \sim N(0,1)
$$

A random variable following this distribution is called a **standard normal random variable**.

For the standard normal distribution:

$$
\mu=0
$$

and:

$$
\sigma^2=1
$$

Since:

$$
\sigma^2=1
$$

we also have:

$$
\sigma=1
$$



### 21. PDF of the Standard Normal Distribution

The normal PDF is:

$$
p(x)=\frac{1}{\sqrt{2\pi\sigma^2}}
\exp\left[
-\frac{(x-\mu)^2}{2\sigma^2}
\right]
$$

For the standard normal distribution:

$$
\mu=0
$$

and:

$$
\sigma^2=1
$$

Substitute these values into the formula:

$$
p(x)=\frac{1}{\sqrt{2\pi}}
\exp\left[
-\frac{x^2}{2}
\right]
$$

This can also be written as:

$$
p(x)=\frac{1}{\sqrt{2\pi}}e^{-x^2/2}
$$



### 22. Why the Standard Normal Distribution Is Useful

The standard normal distribution is useful because any normal random variable can be converted into a standard normal random variable.

If:

$$
X \sim N(\mu,\sigma^2)
$$

then we can define:

$$
Z=\frac{X-\mu}{\sigma}
$$

Then:

$$
Z \sim N(0,1)
$$

This process is called **standardization**.

It tells us how many standard deviations a value is from the mean.

For example, if:

$$
X=225
$$

$$
\mu=267
$$

$$
\sigma=36.9
$$

then:

$$
Z=\frac{225-267}{36.9}
$$

So:

$$
Z=\frac{-42}{36.9}
$$

Therefore:

$$
Z\approx -1.14
$$

This means:

> 225 Hz is about 1.14 standard deviations below the mean.



### 23. Key Terms

| Term                         | Meaning                                              |
| ---------------------------- | ---------------------------------------------------- |
| normal distribution          | continuous bell-shaped distribution                  |
| Gaussian distribution        | another name for the normal distribution             |
| $\mu$                        | mean / expected value                                |
| $\sigma^2$                   | variance                                             |
| $\sigma$                     | standard deviation                                   |
| PDF                          | probability density function                         |
| CDF                          | cumulative distribution function                     |
| normalizing constant         | factor that makes total area equal to 1              |
| exponential function         | function involving $e^x$                             |
| standard normal distribution | normal distribution with mean 0 and variance 1       |
| standardization              | converting a normal variable to standard normal form |
| $Z$-score                    | number of standard deviations from the mean          |

---









## 2.11 Estimating Probability Densities

### 1. Why This Section Matters

So far, we have studied definitions in probability theory and several important probability distributions.

For example:

```text
Bernoulli distribution
multinomial distribution
uniform distribution
normal distribution
```

In those cases, the probability distribution was usually given to us.

But in real research, we often face a different situation.

We have data, but we do not know the true probability distribution that generated the data.

For example, we may observe:

```text
word orders in a corpus
reaction times in an experiment
vowel formant frequencies
phonological forms in a lexicon
acceptability ratings
```

From these observations, we want to infer or estimate the probability distribution.

This is the topic of **statistical inference**.

In simple terms:

```text
Probability theory:
Given a distribution, what data should we expect?

Statistical inference:
Given data, what distribution should we infer?
```

Section 2.11 introduces simple methods for estimating probability densities from observed data.



### 2. What Does “Estimating a Probability Density” Mean?

To **estimate a probability density** means:

> Use observed data to construct an approximate probability distribution.

Suppose we observe some data:

$$
y_1, y_2, \dots, y_n
$$

We want to construct an estimated distribution:

$$
\hat{P}
$$

or an estimated density:

$$
\hat{p}(x)
$$

The hat symbol:

$$
\hat{\ }
$$

means:

```text
estimated
```

So:

$$
\hat{P}
$$

means an estimated probability distribution.

And:

$$
\hat{p}(x)
$$

means an estimated probability density function.

The estimate may not be the true underlying distribution. It is our best approximation based on the data we have observed.



### 3. Relative-Frequency Estimation for Discrete Variables

The simplest method is **relative-frequency estimation**.

This method is used for discrete outcomes.

The basic idea is:

```text
probability ≈ observed frequency
```

If an outcome occurs often in the data, we estimate that it has high probability.

If it occurs rarely, we estimate that it has low probability.



### 4. Bernoulli Example: English Binomial Order

Suppose we are interested in the English binomial:

```text
principal and interest
interest and principal
```

We define “success” as the order:

```text
principal and interest
```

Suppose we collect 10 corpus tokens.

Among them:

```text
7 tokens = principal and interest
3 tokens = interest and principal
```

The Bernoulli parameter is:

$$
\pi
$$

This parameter represents the probability of success.

Using relative-frequency estimation:

$$
\hat{\pi}=\frac{7}{10}
$$

So:

$$
\hat{\pi}=0.7
$$

This means:

> Based on the observed data, we estimate that the probability of the order “principal and interest” is 0.7.

The hat in:

$$
\hat{\pi}
$$

means that this is an estimate of the true parameter:

$$
\pi
$$

The true value may or may not be exactly 0.7.


### 5. General Formula for Relative-Frequency Estimation

Suppose we observe a discrete outcome $x$.

Let:

* $C(x)$ = count of outcome $x$;
* $N$ = total number of observations.

Then the relative-frequency estimate is:

$$
\hat{P}(X=x)=\frac{C(x)}{N}
$$

This means:

> Estimated probability equals count divided by total number of observations.

For example, if an outcome occurs 20 times in 100 observations:

$$
\hat{P}(X=x)=\frac{20}{100}=0.2
$$


### 6. Relative-Frequency Estimation for Multinomial Outcomes

Relative-frequency estimation can also be used for multinomial outcomes.

A multinomial variable has more than two possible values.

For example, in a corpus of German newspaper text, ordered pairs of grammatical functions may include:

```text
<SB, DO>
<SB, IO>
<DO, SB>
<DO, IO>
<IO, SB>
<IO, DO>
```

Here:

| Symbol | Meaning         |
| ------ | --------------- |
| $SB$   | subject         |
| $DO$   | direct object   |
| $IO$   | indirect object |

Suppose the observed counts are:

| Ordered Pair             | Count | Relative Frequency |
| ------------------------ | ----: | -----------------: |
| $\langle SB, DO \rangle$ |   478 |              0.839 |
| $\langle SB, IO \rangle$ |    59 |              0.104 |
| $\langle DO, SB \rangle$ |     1 |              0.001 |
| $\langle DO, IO \rangle$ |     3 |              0.005 |
| $\langle IO, SB \rangle$ |    20 |              0.035 |
| $\langle IO, DO \rangle$ |     9 |              0.016 |
| Total                    |   570 |              1.000 |

For each outcome, we divide its count by the total:

$$
\hat{P}(X=x)=\frac{C(x)}{570}
$$

For example:

$$
\hat{P}(\langle SB,DO\rangle)=\frac{478}{570}
$$

So:

$$
\hat{P}(\langle SB,DO\rangle)\approx 0.839
$$

This means:

> In this corpus sample, the ordered pair $\langle SB,DO\rangle$ is much more frequent than the other ordered pairs.


### 7. Why Relative-Frequency Estimation Is Intuitive

Relative-frequency estimation is intuitive because it directly reflects the data.

If we see many examples of one outcome, we assign it high probability.

If we see few examples, we assign it low probability.

In plain language:

```text
Count how often each outcome occurs.
Divide by the total number of observations.
Use the result as the estimated probability.
```

However, this method has limitations, especially when the outcome space is large or continuous.



### 8. Why Relative Frequency Fails for Continuous Variables

Relative-frequency estimation works naturally for discrete variables.

But it does not work well for continuous variables.

Suppose $X$ is a continuous variable, such as:

```text
F0 frequency
reaction time
speech duration
formant frequency
```

If we treat every exact value as a separate outcome, we get a serious problem.

For example, suppose we observe many F0 values close to:

$$
119 \text{ Hz}
$$

but no observation is exactly:

$$
119 \text{ Hz}
$$

Then relative-frequency estimation would give:

$$
\hat{P}(F0=119)=0
$$

This is misleading because many observed values may be very close to 119 Hz.

The problem is called **data sparsity**.



### 9. Data Sparsity

**Data sparsity** means that the number of possible outcomes is very large compared with the number of observations.

For continuous variables, the number of possible exact values is infinite.

So exact repetitions may be rare or impossible.

This makes relative-frequency estimation unsuitable.

In simple terms:

```text
For continuous variables, exact values are too specific.

We need methods that estimate probability over regions or neighborhoods.
```

This motivates methods such as:

```text
histograms
kernel density estimation
```



### 10. Histograms for Continuous Density Estimation

A **histogram** estimates a continuous density by dividing the range of the variable into bins.

The steps are:

```text
1. Divide the range into K equally spaced bins.
2. Count how many observations fall into each bin.
3. Normalize the counts.
4. Use the normalized bin heights as an estimate of density.
```

For example, suppose we measure F0 frequency.

We may divide the range into 5 Hz bins:

```text
95–100 Hz
100–105 Hz
105–110 Hz
110–115 Hz
...
```

Then we count how many observations fall into each bin.



### 11. Histogram Calculation

Suppose we have 100 observations and one bin contains 10 observations.

The relative frequency of that bin is:

$$
\frac{10}{100}=0.1
$$

If the bin width is 5 Hz, then the estimated density height is:

$$
\frac{0.1}{5}=0.02
$$

Why divide by bin width?

Because for continuous densities:

```text
probability = area
```

The area of a histogram bar is:

$$
\text{height} \times \text{width}
$$

So if the probability mass in the bin is 0.1 and the width is 5, the height must be:

$$
\frac{0.1}{5}=0.02
$$

Then:

$$
0.02 \times 5 = 0.1
$$

So the area of the bar equals the estimated probability for that bin.


### 12. Weaknesses of Histograms

Histograms are useful, but they have two important weaknesses.

First, a histogram can assign zero density to intervals where no observation occurs.

This can be misleading.

For example, if no observation falls between 150 and 155 Hz, the histogram may assign zero density to that interval, even if nearby values are common.

Second, the shape of the histogram depends heavily on bin placement.

For example, 5 Hz bins starting at 95 Hz may produce a different-looking histogram from 5 Hz bins starting at 94 Hz.

So the estimate can be sensitive to arbitrary choices.

In simple terms:

```text
Histograms are easy to understand,
but they can be too rough and too dependent on bin choices.
```



### 13. Kernel Density Estimation: Basic Idea

A more flexible method is **kernel density estimation**, often abbreviated as **KDE**.

The main idea is:

> Instead of putting each observation into one bin, place a small smooth distribution around each observation.

Each observation contributes probability density to nearby values.

Then we average all these small distributions.

In plain language:

```text
Each data point spreads some probability around itself.

Nearby values receive more probability.

Farther values receive less probability.
```




---


**Visual Aid: Histogram vs. Kernel Density Estimation**

A histogram puts each observation into one bin.

```text
Histogram idea:

observation → goes into one box only

[100-105] [105-110] [110-115] [115-120]
    █         ███        ██        █
```

Kernel density estimation spreads probability around each observation.

KDE idea:

each observation creates a small smooth bump
```text
      /\        /\        /\
     /  \      /  \      /  \
----/----\----/----\----/----\----
   x1        x2        x3
```

The final KDE is the average of all the bumps:

many small bumps → one smooth density curve



---

### 14. What Is a Kernel?

A **kernel** is a weighting function.

It tells us how relevant one observation is to a point of interest.

For an observation:

$$
x_i
$$

the kernel gives a function:

$$
K(x_i,x)
$$

This tells us how much density the observation $x_i$ contributes to the point $x$.

The kernel must distribute total probability mass 1.

For a discrete space:

$$
\sum_x K(x_i,x)=1
$$

For a continuous space:

$$
\int_x K(x_i,x)dx=1
$$

This means:

> Each observation contributes one full unit of probability mass, spread over the outcome space.




### 15. KDE with One Observation

If we have only one observation:

$$
x_1
$$

then the kernel density estimate is:

$$
\hat{p}(X=x)=K(x_1,x)
$$

This means:

> The estimated density is just the kernel centered on the single observation.

For example, if the observation is:

$$
120 \text{ Hz}
$$

then KDE places a small distribution centered at 120 Hz.

Values close to 120 Hz receive high density.

Values far from 120 Hz receive low density.



### 16. KDE with Many Observations

If we have observations:

$$
x_1,x_2,\dots,x_n
$$

then the kernel density estimate at point $x$ is:

$$
\hat{p}(x)=\frac{1}{n}\sum_{i=1}^{n}K(x_i,x)
$$

This means:

> The estimated density at $x$ is the average contribution from all observed data points.

The components are:

| Symbol         | Meaning                                                 |
| -------------- | ------------------------------------------------------- |
| $\hat{p}(x)$   | estimated density at point $x$                          |
| $n$            | number of observations                                  |
| $x_i$          | the $i$-th observation                                  |
| $K(x_i,x)$     | kernel contribution from observation $x_i$ to point $x$ |
| $\sum_{i=1}^n$ | add contributions from all observations                 |
| $\frac{1}{n}$  | average the contributions                               |

In simple terms:

```text
KDE = average of many small probability clouds,
one cloud centered on each observation.
```



### 17. Normal Kernel

For continuous variables, a common kernel is the **normal kernel**.

A normal kernel places a normal distribution around each observation.

If the observation is:

$$
x_i
$$

then the kernel is centered at:

$$
x_i
$$

The bandwidth is often written as:

$$
b
$$

The bandwidth controls the spread of each kernel.

The KDE using a normal kernel is:

$$
\hat{p}(X=x) = 
\frac{1}{n\sqrt{2\pi b^2}}
\sum_{i=1}^{n}
\exp\left[
-\frac{(x-x_i)^2}{2b^2}
\right]
$$

This formula means:

> Put a normal curve around each observation $x_i$, then average all the curves.


### 18. Understanding the Normal-Kernel Formula

The formula is:

$$
\hat{p}(X=x) =
\frac{1}{n\sqrt{2\pi b^2}}
\sum_{i=1}^{n}
\exp\left[
-\frac{(x-x_i)^2}{2b^2}
\right]
$$

The main components are:

| Component      | Meaning                                    |
| -------------- | ------------------------------------------ |
| $x$            | point where we estimate density            |
| $x_i$          | one observed data point                    |
| $x-x_i$        | distance between $x$ and observation $x_i$ |
| $(x-x_i)^2$    | squared distance                           |
| $b$            | bandwidth                                  |
| $b^2$          | variance of the kernel                     |
| $\exp[\cdot]$  | exponential decay with distance            |
| $\sum_{i=1}^n$ | add contributions from all observations    |
| $\frac{1}{n}$  | average over observations                  |

If $x$ is close to $x_i$, then:

$$
(x-x_i)^2
$$

is small.

So the kernel contribution is large.

If $x$ is far from $x_i$, then:

$$
(x-x_i)^2
$$

is large.

So the kernel contribution is small.



### 19. Bandwidth

The **bandwidth** controls how smooth the KDE is.

For the normal kernel, the bandwidth is the standard deviation of the kernel.

If the bandwidth is small:

```text
each observation creates a narrow peak
the density follows the data very closely
the estimate may be too jagged
```

If the bandwidth is large:

```text
each observation creates a wide bump
the density becomes smoother
the estimate may hide important details
```

So bandwidth controls the balance between:

```text
fitting the data closely
generalizing beyond the data
```



### 20. Normal Kernel Example

Suppose we have three observations:

$$
100,\quad 110,\quad 120
$$

Using KDE, we place a small normal curve around each observation.

The estimated density is the average of these three curves.

At:

$$
x=110
$$

the observation 110 contributes strongly.

The observations 100 and 120 also contribute, but less strongly.

At:

$$
x=115
$$

both 110 and 120 contribute substantially.

So KDE gives smooth density between observed values.

This is why KDE avoids the problem of assigning zero density to gaps between observations.


### 21. Rectangular Kernel

Another possible kernel is the **rectangular kernel**.

A rectangular kernel spreads probability uniformly over a fixed interval around each observation.

For example, if the bandwidth is:

$$
b=20
$$

and the observation is:

$$
x_i=120
$$

then the rectangular kernel spreads probability over an interval centered at 120.

The idea is:

```text
nearby values inside the window receive equal weight
values outside the window receive zero weight
```

Compared with the normal kernel, the rectangular kernel is less smooth.



### 22. KDE and Non-Zero Density

One advantage of KDE is that it usually gives non-zero density to values near observations.

For example, even if no observed F0 value is exactly:

$$
119 \text{ Hz}
$$

KDE may still assign positive density to 119 Hz if nearby observations exist.

This is because nearby observations contribute density to 119 Hz.

In simple terms:

```text
KDE generalizes from observed data to nearby unobserved values.
```


### 23. Non-Parametric Estimation

Histogram-based and kernel-based methods are often called **non-parametric estimation**.

A non-parametric method does not assume a fixed simple family such as:

```text
normal distribution
uniform distribution
Bernoulli distribution
```

Instead, the estimated density can become more complex as the amount of data increases.

In density estimation:

```text
Non-parametric estimation:
the shape of the estimated distribution can grow more complex with more data.

Parametric estimation:
the distribution is restricted to a pre-specified family of models.
```

For example, if we assume that F0 values follow a normal distribution, then we estimate only the parameters:

$$
\mu
$$

and:

$$
\sigma^2
$$

That is parametric estimation.

But if we use KDE, the shape is built directly from the data.

That is non-parametric estimation.



### 24. KDE for Discrete Densities

Kernel density estimation can also be used for discrete outcomes.

This is useful when:

```text
the number of possible outcomes is large
the number of observations is relatively small
many possible outcomes are unattested
```

This situation is common in language.

For example, we may want to estimate probabilities over possible phonological forms.

Some possible forms occur in the lexicon.

Other possible forms do not occur, but they may still be phonologically plausible.

A relative-frequency estimate would assign zero probability to unattested forms.

KDE can avoid this by giving probability to forms similar to attested forms.



### 25. Example: CVC Lexical Forms

Levy gives a toy example involving consonant-vowel-consonant forms.

The phonemes are:

```text
/t/, /p/, /k/, /æ/, /ʌ/, /ʊ/
```

The possible CVC forms include combinations such as:

```text
/pæt/
/tʊt/
/kʌp/
```

There are 27 possible forms.

Some occur in English.

Others do not.

The goal is to estimate a probability distribution over possible forms.



### 26. String-Edit Distance

To define similarity between forms, Levy uses string-edit distance.

For these three-phoneme sequences, the distance is simply:

> the number of positions at which two forms differ.

For example:

$$
D(\text{/pæt/}, \text{/tʊt/}) = 2
$$

Why?

Compare the two strings:

| Position | /pæt/ | /tʊt/ | Same or Different |
| -------: | ----- | ----- | ----------------- |
|        1 | /p/   | /t/   | different         |
|        2 | /æ/   | /ʊ/   | different         |
|        3 | /t/   | /t/   | same              |

There are two different positions.




### 27. Discrete Kernel Based on Similarity

Levy defines a kernel where more similar forms receive higher scores.

The kernel is proportional to:

$$
K(x,x') \propto \frac{1}{(1+D(x,x'))^3}
$$

This means:

> The larger the distance between two forms, the smaller the kernel value.

If two forms are identical, then:

$$
D(x,x')=0
$$

So the unnormalized kernel score is:

$$
\frac{1}{(1+0)^3}=1
$$

If two forms differ in one position:

$$
D(x,x')=1
$$

Then:

$$
\frac{1}{(1+1)^3}=\frac{1}{8}
$$

If two forms differ in two positions:

$$
D(x,x')=2
$$

Then:

$$
\frac{1}{(1+2)^3}=\frac{1}{27}
$$

If two forms differ in three positions:

$$
D(x,x')=3
$$

Then:

$$
\frac{1}{(1+3)^3}=\frac{1}{64}
$$

So similarity decreases quickly with distance.



### 28. Why the Kernel Uses $\propto$

The formula:

$$
K(x,x') \propto \frac{1}{(1+D(x,x'))^3}
$$

uses proportionality because the raw scores may not sum to 1.

A kernel must satisfy:

$$
\sum_x K(x_i,x)=1
$$

So we need to normalize the scores.

For each observation $x_i$, define a normalizing constant:

$$
Z_i=
\sum_{x_j}
\frac{1}{(1+D(x_i,x_j))^3}
$$

Then:

$$
K(x_i,x') =
\frac{1}{Z_i}
\frac{1}{(1+D(x_i,x'))^3}
$$

This is the same normalization idea from Section 2.8.

In simple terms:

```text
First compute similarity scores.

Then divide by the total score.

The result is a proper kernel distribution.
```



### 29. What KDE Does for Unattested Forms

Relative-frequency estimation assigns zero probability to unattested forms.

For example, if a possible CVC form is not in the observed lexicon, relative frequency gives:

$$
\hat{P}(x)=0
$$

But KDE can assign non-zero probability to unattested forms if they are similar to attested forms.

This is important for modeling linguistic judgments.

For example, speakers may judge an unattested nonce word as relatively natural if it is similar to many real words.

KDE captures this idea by assigning probability according to neighborhood density.



### 30. KDE and Exemplar Models

KDE is closely related to **exemplar models**.

An exemplar model stores observed examples and uses them to judge new cases.

In KDE, to estimate the probability of a new point $x$, we compare $x$ to all observed examples:

$$
x_1,x_2,\dots,x_n
$$

The KDE formula is:

$$
\hat{p}(x)=\frac{1}{n}\sum_{i=1}^{n}K(x_i,x)
$$

This explicitly requires access to the whole dataset.

In language modeling, such stored examples are called **exemplars**.

So KDE is naturally an exemplar-based method.



### 31. Core Components of an Exemplar Model

Levy emphasizes that an exemplar model depends on two key choices:

1. the representation of possible exemplars;
2. the similarity metric between exemplars.

For phonological forms, the representation might be:

```text
phoneme sequences
```

The similarity metric might be:

```text
string-edit distance
```

For syntactic structures, the representation might be:

```text
parse trees
dependency structures
constructional patterns
```

The similarity metric might compare structural overlap.

In KDE, the kernel defines the similarity metric.



### 32. Criticism of Exemplar Models

A common criticism is psychological plausibility.

Exemplar models often require storing all observed examples and comparing new items against all stored examples.

This may seem cognitively expensive.

For example:

```text
Does a speaker store every linguistic experience?
Does a speaker search all stored examples whenever judging a new form?
```

Levy does not take a strong position on this issue here.

But he notes that later methods will not always require exhaustive storage and recall of the full dataset.



### 33. Evaluating Estimated Probability Densities

There are many ways to estimate a density from the same dataset.

Different methods encode different learning biases.

For example:

```text
relative frequency gives zero probability to unseen outcomes
KDE spreads probability to similar outcomes
histograms depend on bin choices
parametric models impose a distributional shape
```

So we need ways to evaluate estimated densities.

Section 2.11 discusses two approaches:

```text
classification accuracy
likelihood
```



### 34. Classification Accuracy

Classification accuracy is mainly used for discrete outcomes.

The idea is simple:

> Use the estimated distribution to predict the most likely outcome, then check how often the prediction is correct.

For example, in the German grammatical function data, the most frequent outcome is:

$$
\langle SB,DO\rangle
$$

So without any further information, the best prediction for a new observation is:

$$
\langle SB,DO\rangle
$$

If we make three predictions and the actual outcomes are:

```text
<SB, DO>
<SB, IO>
<SB, DO>
```

then two predictions are correct.

So classification accuracy is:

$$
\frac{2}{3}
$$



### 35. Formula for Classification Accuracy

If we make $n$ predictions and $c$ of them are correct, then:

$$
\text{Accuracy}=\frac{c}{n}
$$

For example, if 45 predictions are correct out of 57:

$$
\text{Accuracy}=\frac{45}{57}
$$

So:

$$
\text{Accuracy}\approx 0.79
$$

This means:

> The model correctly predicted about 79% of the held-out observations.



### 36. Held-Out Evaluation

In real data analysis, we often obtain a dataset all at once.

To evaluate a model, we can split the data into two parts:

```text
training data
held-out test data
```

The steps are:

```text
1. Remove a small part of the dataset.
2. Use the remaining data to estimate the density.
3. Test the estimate on the removed data.
```

The removed data is called **held-out data**.

This is useful because it tests whether the estimate generalizes to new data.



### 37. Example of Held-Out Evaluation

Suppose the German grammatical-function dataset has:

$$
570
$$

observations.

We hold out 10%:

$$
57
$$

observations.

Suppose the held-out observations include:

```text
45 examples of <SB, DO>
7 examples of <SB, IO>
3 examples of <IO, SB>
2 examples of <IO, DO>
```

The model trained on the remaining 90% still predicts:

$$
\langle SB,DO\rangle
$$

for every held-out observation.

It gets 45 correct.

So accuracy is:

$$
\frac{45}{57}
$$

Therefore:

$$
\text{Accuracy}\approx 0.79
$$



### 38. Cross-Validation

Held-out evaluation has a weakness:

> The evaluation is based only on a small portion of the data.

This can be noisy.

A more robust method is **cross-validation**.

In cross-validation, we split the dataset into $k$ parts, called **folds**.

Then we repeat held-out evaluation $k$ times.

Each fold serves once as the held-out test set.

The results are averaged.


### 39. $k$-Fold Cross-Validation

The steps are:

```text
1. Split the data into k equal parts.
2. Use k-1 parts for training.
3. Use the remaining part for testing.
4. Repeat this process k times.
5. Average the evaluation scores.
```

For example, in 4-fold cross-validation:

```text
Fold 1 is tested, folds 2–4 are used for training.
Fold 2 is tested, folds 1, 3, 4 are used for training.
Fold 3 is tested, folds 1, 2, 4 are used for training.
Fold 4 is tested, folds 1–3 are used for training.
```

This gives a more stable estimate of model performance.



### 40. Leave-One-Out Cross-Validation

A special case is **leave-one-out cross-validation**.

If there are $n$ observations, then there are $n$ folds.

Each time:

```text
one observation is held out
the model is trained on all the others
the held-out observation is tested
```

This uses as much training data as possible.

It can be useful when computation is fast.


### 41. Why Classification Accuracy Is Limited

Classification accuracy is easy to understand, but it is brittle.

It discards much information from the estimated distribution.

For example, suppose we are predicting between:

```text
day and night
night and day
```

If:

$$
\hat{P}(d)=0.51
$$

we predict:

$$
d
$$

If:

$$
\hat{P}(d)=0.99
$$

we also predict:

$$
d
$$

Classification accuracy treats these two cases the same.

But they are very different probability estimates.

A model with 0.99 confidence makes a much stronger prediction than a model with 0.51 confidence.

Classification accuracy ignores this difference.

Also, classification accuracy does not work naturally for continuous variables.

For continuous variables, exact outcomes are not predicted in the same way.

This motivates likelihood-based evaluation.



### 42. Likelihood-Based Evaluation

**Likelihood** evaluates how much probability or density an estimated model assigns to the observed data.

Suppose we have an estimated distribution:

$$
\hat{P}
$$

and observed data:

$$
y
$$

The likelihood is:

$$
P(y|\hat{P})
$$

This is read as:

```text
the probability of the observed data y under the estimated distribution P-hat
```

In simple terms:

```text
A good model assigns high probability to the data that actually occur.
```


### 43. Likelihood for Independent Observations

Suppose the observations are:

$$
y_1,y_2,\dots,y_n
$$

If we assume they are independent, then the likelihood of the whole dataset is the product of the likelihoods of individual observations:

$$
P(y|\hat{P})=\prod_{i=1}^{n}P(y_i|\hat{P})
$$

This means:

> Multiply the probability of each observation under the estimated model.

For example, if there are three observations:

$$
y_1,y_2,y_3
$$

then:

$$
P(y|\hat{P}) =
P(y_1|\hat{P})P(y_2|\hat{P})P(y_3|\hat{P})
$$



### 44. Why We Use Log-Likelihood

Likelihoods can become extremely small.

For example, if we multiply many probabilities smaller than 1:

$$
0.1 \times 0.2 \times 0.05 \times \cdots
$$

the product quickly becomes tiny.

This can cause computational underflow.

To avoid this, we use **log-likelihood**.

The log of a product is the sum of logs.

So:

$$
\log P(y|\hat{P}) =
\sum_{i=1}^{n}\log P(y_i|\hat{P})
$$

This is easier and more stable to compute.

In simple terms:

```text
likelihood multiplies probabilities

log-likelihood adds log probabilities
```

---

### 45. Components of the Log-Likelihood Formula

The formula is:

$$
\log P(y|\hat{P}) =
\sum_{i=1}^{n}\log P(y_i|\hat{P})
$$

The components are:

| Component        | Meaning                            |                                                   |
| ---------------- | ---------------------------------- | ------------------------------------------------- |
| $y$              | full dataset                       |                                                   |
| $y_i$            | one observation                    |                                                   |
| $\hat{P}$        | estimated probability distribution |                                                   |
| $P(y_i \| \hat{P})$                          | probability/density assigned to observation $y_i$ |
| $\log$           | logarithm                          |                                                   |
| $\sum_{i=1}^{n}$ | add over all observations          |                                                   |
| $\log P(y        \| \hat{P})$                          | total log-likelihood of the dataset               |

A higher log-likelihood means the model assigns more probability to the observed data.



### 46. Training Likelihood vs. Held-Out Likelihood

Likelihood can be evaluated on:

```text
training data
held-out data
cross-validated data
```

But evaluating likelihood on the same data used to estimate the model can be dangerous.

Why?

Because a model can fit the training data too closely.

This is called **overfitting**.



### 47. Overfitting

**Overfitting** means:

> The model captures the observed data too closely and fails to generalize well to new data.

In KDE, overfitting can happen when the bandwidth is too small.

A very small bandwidth places a narrow peak around each observation.

This gives high density to the exact training observations.

So the training likelihood becomes very high.

But the model may assign low density to nearby new observations.

In plain language:

```text
The model memorizes the data instead of learning a general pattern.
```



### 48. Bandwidth and Overfitting

In KDE, bandwidth controls smoothness.

| Bandwidth | Result                                |
| --------- | ------------------------------------- |
| too small | very jagged density; overfits data    |
| moderate  | balances fit and generalization       |
| too large | too smooth; misses important patterns |

If bandwidth is very small, the KDE puts most probability mass around the observed points.

This increases likelihood on the training data.

But it may reduce likelihood on held-out data.

So training likelihood alone can be misleading.



### 49. Cross-Validated Likelihood

Cross-validated likelihood evaluates the model on data not used for training.

This gives a better estimate of generalization.

In Levy’s F0 example, narrow bandwidths give high likelihood on the training data.

But cross-validated likelihood shows that the best bandwidth is not extremely small.

Instead, it reaches a maximum at an intermediate bandwidth.

The lesson is:

```text
Good models must balance complexity and generalization.
```



### 50. Complexity and Generalization

A density estimate can be too simple or too complex.

If it is too simple, it misses important patterns.

If it is too complex, it fits noise in the observed data.

The goal is to find a balance.

This is one of the central problems in statistical inference.

In simple terms:

```text
A model should fit the data,
but it should also generalize to new data.
```



### 51. Key Terms

| Term                           | Meaning                                                            |
| ------------------------------ | ------------------------------------------------------------------ |
| statistical inference          | inferring a distribution or model from data                        |
| density estimation             | estimating a probability distribution from observations            |
| relative-frequency estimation  | estimating probability as observed count divided by total count    |
| data sparsity                  | problem where many possible outcomes have few or no observations   |
| histogram                      | density estimate based on bins                                     |
| bin                            | interval used to group continuous observations                     |
| kernel                         | weighting function centered on an observation                      |
| kernel density estimation      | density estimation by averaging kernels over observations          |
| bandwidth                      | parameter controlling kernel width and smoothness                  |
| normal kernel                  | kernel shaped like a normal distribution                           |
| rectangular kernel             | kernel with uniform density over a local window                    |
| non-parametric estimation      | estimation method whose complexity can grow with data              |
| string-edit distance           | measure of difference between strings                              |
| exemplar model                 | model that stores observed examples and compares new items to them |
| classification accuracy        | proportion of correct predictions                                  |
| held-out evaluation            | evaluation on data removed from training                           |
| cross-validation               | repeated held-out evaluation across folds                          |
| leave-one-out cross-validation | cross-validation with one observation held out each time           |
| likelihood                     | probability of observed data under a model                         |
| log-likelihood                 | logarithm of likelihood                                            |
| overfitting                    | fitting training data too closely and generalizing poorly          |

---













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

---










