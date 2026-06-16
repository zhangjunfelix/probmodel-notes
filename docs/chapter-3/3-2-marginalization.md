## 3.2 Marginalization

### 1. Basic Idea

In multivariate probability, we often start with a **joint distribution**.

For two variables, this is:

$$
P(X,Y)
$$

or more explicitly:

$$
P(X=x,Y=y)
$$

This tells us the probability of $X$ and $Y$ together.

But sometimes we do not care about both variables.

We may only care about one of them.

For example:

```text
We know the joint probability of object position and pronominality.

But we only want the probability of object position.
```

This process is called **marginalization**.

The basic idea is:

```text
Start with a joint distribution.

Remove the variable that is not currently important.

Do this by summing over all possible values of that variable.
```



### 2. Why It Is Called Marginalization

The name comes from probability tables.

Suppose we have a joint probability table:

| $X$ / $Y$    | $Y=1$ | $Y=2$ | Row total |
| ------------ | ----: | ----: | --------: |
| $X=1$        |  0.10 |  0.20 |      0.30 |
| $X=2$        |  0.25 |  0.45 |      0.70 |
| Column total |  0.35 |  0.65 |      1.00 |

The inside cells are joint probabilities:

$$
P(X=x,Y=y)
$$

The row totals and column totals are in the **margins** of the table.

These totals are called **marginal probabilities**.

For example:

$$
P(X=1)=0.10+0.20=0.30
$$

This value appears in the right margin of the table.

So:

```text
joint probabilities are inside the table

marginal probabilities are in the margins of the table
```

That is why the process is called **marginalization**.


### 3. Marginalization with Two Variables

Suppose we have two random variables:

$$
X
$$

and:

$$
Y
$$

The joint distribution is:

$$
P(X=x,Y=y)
$$

If we only want the probability of $X=x$, we sum over all possible values of $Y$:

$$
P(X=x)=\sum_y P(X=x,Y=y)
$$

This means:

```text
To get the probability of X=x,
add together all joint probabilities where X=x,
no matter what Y is.
```

In plain English:

```text
Ignore Y by adding over all possible Y values.
```

---

### 4. Another Way to Write the Same Formula

The joint probability can also be written as:

$$
P(X=x,Y=y)=P(X=x \mid Y=y)P(Y=y)
$$

Therefore:

$$
P(X=x)=\sum_y P(X=x,Y=y)
$$

can also be written as:

$$
P(X=x)=\sum_y P(X=x \mid Y=y)P(Y=y)
$$

This second formula says:

```text
For each possible value of Y:

1. take the probability of X=x given that Y=y

2. weight it by the probability of that Y value

3. add these weighted values together
```

That is why Levy says marginalization involves a **weighted sum**.

---




### Mathematical Calculation Behind the Weighted Sum Formula

We begin with the marginalization formula:

$$
P(X=x)=\sum_y P(X=x,Y=y)
$$

This says:

```text
To get the probability of X=x,
add the joint probabilities over all possible values of Y.
```

Now recall the definition of conditional probability:

$$
P(X=x \mid Y=y) =
\frac{P(X=x,Y=y)}{P(Y=y)}
$$

If we multiply both sides by $P(Y=y)$, we get:

$$
P(X=x \mid Y=y)P(Y=y) =
P(X=x,Y=y)
$$

So the joint probability can be rewritten as:

$$
P(X=x,Y=y) =
P(X=x \mid Y=y)P(Y=y)
$$

Now substitute this into the marginalization formula.

Start with:

$$
P(X=x)=\sum_y P(X=x,Y=y)
$$

Replace $P(X=x,Y=y)$ with $P(X=x \mid Y=y)P(Y=y)$:

$$
P(X=x) =
\sum_y P(X=x \mid Y=y)P(Y=y)
$$

So we have:

$$
P(X=x)=\sum_y P(X=x,Y=y)
$$

and equivalently:

$$
P(X=x) =
\sum_y P(X=x \mid Y=y)P(Y=y)
$$



#### A Concrete Example

Suppose $Y$ has two possible values:

$$
Y=y_1
$$

and:

$$
Y=y_2
$$

Then the marginalization formula is:

$$
P(X=x) =
P(X=x,Y=y_1)
+
P(X=x,Y=y_2)
$$

Using the conditional-probability form:

$$
P(X=x,Y=y_1) =
P(X=x \mid Y=y_1)P(Y=y_1)
$$

and:

$$
P(X=x,Y=y_2) =
P(X=x \mid Y=y_2)P(Y=y_2)
$$

Therefore:

$$
P(X=x) =
P(X=x \mid Y=y_1)P(Y=y_1)
+
P(X=x \mid Y=y_2)P(Y=y_2)
$$


#### Numerical Example

Suppose:

$$
P(X=x \mid Y=y_1)=0.80
$$

$$
P(Y=y_1)=0.60
$$

and:

$$
P(X=x \mid Y=y_2)=0.30
$$

$$
P(Y=y_2)=0.40
$$

Then:

$$
P(X=x) =
P(X=x \mid Y=y_1)P(Y=y_1)
+
P(X=x \mid Y=y_2)P(Y=y_2)
$$

Substitute the numbers:

$$
P(X=x) =
0.80 \times 0.60
+
0.30 \times 0.40
$$

Calculate each part:

$$
0.80 \times 0.60 = 0.48
$$

$$
0.30 \times 0.40 = 0.12
$$

Add them together:

$$
P(X=x)=0.48+0.12=0.60
$$

So:

$$
P(X=x)=0.60
$$


#### Why This Is a Weighted Sum

The formula is:

$$
P(X=x) =
\sum_y P(X=x \mid Y=y)P(Y=y)
$$

The term:

$$
P(X=x \mid Y=y)
$$

is the probability of $X=x$ under one particular value of $Y$.

The term:

$$
P(Y=y)
$$

is the weight.

So if one value of $Y$ is very common, it contributes more to the final result.

If one value of $Y$ is rare, it contributes less.

In the numerical example:

| Value of $Y$ | $P(X=x \mid Y=y)$ | Weight $P(Y=y)$ |              Contribution |
| ------------ | ----------------: | --------------: | ------------------------: |
| $y_1$        |              0.80 |            0.60 | $0.80 \times 0.60 = 0.48$ |
| $y_2$        |              0.30 |            0.40 | $0.30 \times 0.40 = 0.12$ |

Then:

$$
P(X=x)=0.48+0.12=0.60
$$

The key idea is:

```text
Marginal probability =
conditional probability under each case
×
probability of that case,
summed over all cases.
```








---

### 5. What Does “Weighted Sum” Mean?

A weighted sum means that not all cases of $Y$ contribute equally.

Each case is weighted by how likely that case is.

The formula is:

$$
P(X=x)=\sum_y P(X=x \mid Y=y)P(Y=y)
$$

Here:

| Part              | Meaning                                              |
| ----------------- | ---------------------------------------------------- |
| $P(X=x \mid Y=y)$ | probability of $X=x$ under one specific value of $Y$ |
| $P(Y=y)$          | how common that value of $Y$ is                      |
| $\sum_y$          | add over all possible values of $Y$                  |

So the marginal probability of $X=x$ is an average over different $Y$ cases.

But it is not a simple average.

It is a **weighted average**, because common values of $Y$ matter more than rare values of $Y$.


### 6. Simple Example

Suppose:

```text
X = whether a word is easy to process

Y = whether the word is frequent or rare
```

We may know:

$$
P(X=\text{easy} \mid Y=\text{frequent})=0.90
$$

and:

$$
P(X=\text{easy} \mid Y=\text{rare})=0.30
$$

Suppose frequent words are more common:

$$
P(Y=\text{frequent})=0.80
$$

and rare words are less common:

$$
P(Y=\text{rare})=0.20
$$

Then:

$$
P(X=\text{easy}) =
P(X=\text{easy} \mid Y=\text{frequent})P(Y=\text{frequent})
+
P(X=\text{easy} \mid Y=\text{rare})P(Y=\text{rare})
$$

So:

$$
P(X=\text{easy}) =
0.90 \times 0.80
+
0.30 \times 0.20
$$

$$
P(X=\text{easy})=0.72+0.06=0.78
$$

The rare-word case contributes less because rare words are less common.

This is the meaning of a weighted sum.


### 7. Discrete vs. Continuous Marginalization

For discrete variables, we use summation.

For example:

$$
P(X=x)=\sum_y P(X=x,Y=y)
$$

For continuous variables, we use integration.

For example:

$$
p(x)=\int p(x,y)dy
$$

The idea is the same in both cases.

| Type of variable being removed | Operation         |
| ------------------------------ | ----------------- |
| discrete variable              | sum over it       |
| continuous variable            | integrate over it |

So:

```text
summation and integration are two versions of the same idea:

add up all probability contribution from the variable we do not care about.
```


### 8. Historical English Example

In Section 2.4, we looked at a historical English example.

There were two variables:

```text
X = position of the object with respect to the verb

Y = pronominality of the object NP
```

The values of $X$ are:

```text
Preverbal

Postverbal
```

The values of $Y$ are:

```text
Pronoun

Not Pronoun
```

The joint probability table is:

| Object position / Pronominality | Pronoun | Not Pronoun | Row total |
| ------------------------------- | ------: | ----------: | --------: |
| Preverbal                       |   0.224 |       0.655 |     0.879 |
| Postverbal                      |   0.014 |       0.107 |     0.121 |

The inside cells are joint probabilities.

For example:

$$
P(X=\text{Preverbal},Y=\text{Pronoun})=0.224
$$

and:

$$
P(X=\text{Preverbal},Y=\text{Not Pronoun})=0.655
$$


### 9. Marginalizing Over Pronominality

Suppose we only care about object position.

That means we want:

$$
P(X=\text{Preverbal})
$$

and:

$$
P(X=\text{Postverbal})
$$

We no longer care whether the object NP is a pronoun or not.

So we sum over the values of $Y$.

For the preverbal position:

$$
P(X=\text{Preverbal}) =
P(X=\text{Preverbal},Y=\text{Pronoun})
+
P(X=\text{Preverbal},Y=\text{Not Pronoun})
$$

$$
P(X=\text{Preverbal})=0.224+0.655=0.879
$$

For the postverbal position:

$$
P(X=\text{Postverbal}) =
P(X=\text{Postverbal},Y=\text{Pronoun})
+
P(X=\text{Postverbal},Y=\text{Not Pronoun})
$$

$$
P(X=\text{Postverbal})=0.014+0.107=0.121
$$

So the marginal distribution of $X$ is:

| $X$        | $P(X)$ |
| ---------- | -----: |
| Preverbal  |  0.879 |
| Postverbal |  0.121 |

This tells us:

```text
Overall, preverbal objects are much more common than postverbal objects.
```



### 10. Visual Help: Summing Across a Row

The joint table is:

| Object position / Pronominality | Pronoun | Not Pronoun | Marginal total |
| ------------------------------- | ------: | ----------: | -------------: |
| Preverbal                       |   0.224 |       0.655 |          0.879 |
| Postverbal                      |   0.014 |       0.107 |          0.121 |

For the preverbal row:

```text
0.224  +  0.655  =  0.879

Pronoun   Not Pronoun   Preverbal total
```

For the postverbal row:

```text
0.014  +  0.107  =  0.121

Pronoun   Not Pronoun   Postverbal total
```

The marginal probabilities appear in the margin of the table.

That is the source of the name **marginalization**.



### 11. Marginalization in Bayes’ Rule

Bayes’ rule is:

$$
P(A \mid B)=\frac{P(B \mid A)P(A)}{P(B)}
$$

The denominator is:

$$
P(B)
$$

Very often, we do not know $P(B)$ directly.

Instead, we compute it by marginalizing over possible values of $A$.

If $A$ has possible values:

$$
A_1,A_2,\ldots,A_n
$$

then:

$$
P(B)=\sum_i P(B \mid A_i)P(A_i)
$$

So Bayes’ rule can be written as:

$$
P(A_i \mid B) =
\frac{P(B \mid A_i)P(A_i)}
{\sum_j P(B \mid A_j)P(A_j)}
$$

The denominator is a marginal probability because it sums over all possible values of $A$.


### 12. Why Marginalization Appears in Bayes’ Rule

Suppose:

```text
A = animacy of the object NP

B = postverbal position
```

We want:

$$
P(A \mid B)
$$

That is:

```text
Given that the object is postverbal,
what is the probability that it is animate?
```

Bayes’ rule requires:

$$
P(B)
$$

That is:

```text
the overall probability of a postverbal object
```

But postverbal objects can be animate or inanimate.

So:

$$
P(B) =
P(B \mid A=\text{Animate})P(A=\text{Animate})
+
P(B \mid A=\text{Inanimate})P(A=\text{Inanimate})
$$

This is marginalization.

We sum over the possible animacy values to get the overall probability of $B$.



### 13. Conceptual Summary

Marginalization means moving from a joint distribution to a distribution over fewer variables.

For example:

$$
P(X,Y)
\rightarrow
P(X)
$$

We do this by summing out $Y$:

$$
P(X=x)=\sum_y P(X=x,Y=y)
$$

Or, using conditional probabilities:

$$
P(X=x)=\sum_y P(X=x \mid Y=y)P(Y=y)
$$

For continuous variables:

$$
p(x)=\int p(x,y)dy
$$

The key idea is:

```text
To focus on one variable,
add up the joint probability over all possible values
of the other variable.
```

Another way to say this is:

```text
Marginalization means summing out a variable.
```



### 14. Connection to RSA

Marginalization is also important in RSA.

Suppose we have a joint distribution over states and utterances:

$$
P(s,u)
$$

Sometimes we want the probability of an utterance alone:

$$
P(u)
$$

To get this, we sum over all possible states:

$$
P(u)=\sum_s P(s,u)
$$

Similarly, if we want the probability of a state alone:

$$
P(s)
$$

we sum over all possible utterances:

$$
P(s)=\sum_u P(s,u)
$$

This is marginalization.

It is also related to the denominator in RSA listener models.

For example:

$$
P(s \mid u)=\frac{P(u \mid s)P(s)}
{\sum_{s'}P(u \mid s')P(s')}
$$

The denominator:

$$
\sum_{s'}P(u \mid s')P(s')
$$

is the marginal probability of the utterance $u$.

It sums over all possible states.

So RSA interpretation also depends on marginalization.

---



