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








