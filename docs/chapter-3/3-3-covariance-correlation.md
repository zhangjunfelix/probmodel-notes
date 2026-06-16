# 3.3 Linearity of Expectation, Covariance, Correlation, and Variance of Sums

This section introduces several important tools for working with **multiple random variables**.

The main ideas are:

```text
1. Linearity of expectation:
   how expectations behave when random variables are added or rescaled.

2. Covariance:
   how two random variables vary together.

3. Correlation:
   a standardized version of covariance.

4. Variance of sums:
   how the variance of a sum depends on individual variances and covariances.
```


### 1. Linearity of Expectation: Basic Idea

The **expectation** of a random variable is its long-run average value.

Linearity of expectation tells us that expectation behaves very nicely under addition and scaling.

There are two main rules.



### 2. Rule One: Rescaling a Random Variable

Suppose:

$$
Y=a+bX
$$

This means that $Y$ is created from $X$ by:

```text
adding a constant a

and

multiplying X by b
```

Then:

$$
E(Y)=a+bE(X)
$$

So expectation changes in exactly the same way as the random variable itself.

For example, suppose:

$$
Y=3+2X
$$

and:

$$
E(X)=5
$$

Then:

$$
E(Y)=3+2E(X)
$$

$$
E(Y)=3+2\times 5
$$

$$
E(Y)=13
$$

The key idea is:

```text
If you shift and scale a random variable,
its expectation shifts and scales in the same way.
```

---


You start with:

$$
Y=a+bX
$$

This means that every value of $Y$ is made from a value of $X$ by first multiplying $X$ by $b$, then adding $a$.

So if $X$ takes some possible value $x$, then $Y$ takes the value:

$$
a+bx
$$

Now we want the expected value of $Y$:

$$
E(Y)
$$

Since:

$$
Y=a+bX
$$

we can write:

$$
E(Y)=E(a+bX)
$$

Now use the linearity of expectation.

First, expectation of a constant is the constant itself:

$$
E(a)=a
$$

Second, a constant multiplier can be moved outside expectation:

$$
E(bX)=bE(X)
$$

So:

$$
E(a+bX)=E(a)+E(bX)
$$

Then:

$$
E(a+bX)=a+bE(X)
$$

Therefore:

$$
E(Y)=a+bE(X)
$$

So the full derivation is:

$$
Y=a+bX
$$

$$
E(Y)=E(a+bX)
$$

$$
E(Y)=E(a)+E(bX)
$$

$$
E(Y)=a+bE(X)
$$

**Numerical Example**

Suppose:

$$
Y=3+2X
$$

This means:

$$
a=3
$$

and:

$$
b=2
$$

Suppose also:

$$
E(X)=5
$$

Then:

$$
E(Y)=a+bE(X)
$$

Substitute the values:

$$
E(Y)=3+2E(X)
$$

$$
E(Y)=3+2\times 5
$$

$$
E(Y)=3+10
$$

$$
E(Y)=13
$$

So:

$$
E(Y)=13
$$

The key idea is:

```text
If X has an average value,
then a + bX has an average value of a + b times that average.
```









---

### 3. Rule Two: Expectation of a Sum

Suppose:

$$
Y=X_1+X_2+\cdots+X_n
$$

Then:

$$
E(Y)=E(X_1)+E(X_2)+\cdots+E(X_n)
$$

Or more compactly:

$$
E\left(\sum_i X_i\right)=\sum_i E(X_i)
$$

This means:

```text
The expectation of a sum is the sum of the expectations.
```

For example, if:

$$
E(X_1)=2
$$

$$
E(X_2)=5
$$

$$
E(X_3)=4
$$

then:

$$
E(X_1+X_2+X_3)=E(X_1)+E(X_2)+E(X_3) = 2+5+4=11
$$

Importantly, this rule holds even if the random variables are dependent.

That is why linearity of expectation is so useful.


### 4. Expectation of a Linear Combination

Now combine the two rules.

Suppose:

$$
Y=a+\sum_i b_iX_i
$$

This means:

```text
Y is built from several random variables,
each multiplied by a coefficient,
plus a constant.
```

Then:

$$
E(Y)=a+\sum_i b_iE(X_i)
$$

For example, suppose:

$$
Y=2+3X_1+4X_2
$$

Then:

$$
E(Y)=2+3E(X_1)+4E(X_2)
$$

If:

$$
E(X_1)=5
$$

and:

$$
E(X_2)=10
$$

then:

$$
E(Y)=2+3\times 5+4\times 10
$$

$$
E(Y)=2+15+40=57
$$










---



In probability theory, **linearity** means that certain operations behave nicely with **addition** and **multiplication by constants**.

For expectation, linearity means:

$$
E(aX+bY)=aE(X)+bE(Y)
$$

More generally:

$$
E\left(a+\sum_i b_iX_i\right) =
a+\sum_i b_iE(X_i)
$$

So expectation is called **linear** because it preserves the structure of a linear expression.

#### 1. What Does “Linear” Mean?

A function is linear when it satisfies two properties.

First, multiplication by a constant can be moved outside:

$$
f(bX)=bf(X)
$$

Second, addition can be separated:

$$
f(X+Y)=f(X)+f(Y)
$$

Expectation has both properties:

$$
E(bX)=bE(X)
$$

and:

$$
E(X+Y)=E(X)+E(Y)
$$

So expectation is a **linear operator**.

#### 2. A Simple Example

Suppose:

$$
Y=3+2X
$$

Then:

$$
E(Y)=E(3+2X)
$$

Because expectation is linear:

$$
E(3+2X)=3+2E(X)
$$

If:

$$
E(X)=5
$$

then:

$$
E(Y)=3+2\times 5=13
$$

#### 3. Why This Matters

Linearity lets us break a complicated random quantity into smaller parts.

Suppose:

$$
T=X_1+X_2+X_3
$$

Then:

$$
E(T)=E(X_1)+E(X_2)+E(X_3)
$$

So instead of calculating the expectation of the whole total directly, we calculate the expectation of each piece and add them.

The important point is:

```text
Linearity of expectation works even when the random variables are dependent.
```

That is why it is very powerful.

#### 4. Contrast with Variance

Expectation is linear:

$$
E(X+Y)=E(X)+E(Y)
$$

But variance is not generally linear:

$$
Var(X+Y)\ne Var(X)+Var(Y)
$$

In fact:

$$
Var(X+Y)=Var(X)+Var(Y)+2Cov(X,Y)
$$

So variance depends on how $X$ and $Y$ move together.

Expectation does not.

#### 5. Main Idea

```text
Linearity in probability theory means that expectation respects addition and constant multiplication.
```

Or more simply:

```text
Expected value of a sum = sum of expected values.
```

and:

```text
Expected value of a scaled variable = scaled expected value.
```









---





### 5. Why Linearity of Expectation Is Convenient

Linearity of expectation allows us to calculate the expected value of a complex quantity by breaking it into simpler pieces.

The key point is:

```text
Even if random variables are dependent,
expectations can still be added.
```

This is different from variance.

For variance, dependency matters a lot.

We will see this later in the section.


### 6. Covariance: Basic Idea

Covariance measures how two random variables vary together.

For two random variables $X$ and $Y$, covariance is defined as:

$$
Cov(X,Y)=E[(X-E(X))(Y-E(Y))]
$$

This formula compares each variable to its own expectation.

The term:

$$
X-E(X)
$$

means:

```text
how far X is from its average
```

The term:

$$
Y-E(Y)
$$

means:

```text
how far Y is from its average
```

Then we multiply these deviations together and take the expectation.


### 7. Intuition Behind Covariance

The covariance formula is:

$$
Cov(X,Y)=E[(X-E(X))(Y-E(Y))]
$$

The product:

$$
(X-E(X))(Y-E(Y))
$$

can be positive or negative.

| Situation          | $X-E(X)$ | $Y-E(Y)$ |  Product | Meaning         |
| ------------------ | -------: | -------: | -------: | --------------- |
| $X$ high, $Y$ high | positive | positive | positive | move together   |
| $X$ low, $Y$ low   | negative | negative | positive | move together   |
| $X$ high, $Y$ low  | positive | negative | negative | move oppositely |
| $X$ low, $Y$ high  | negative | positive | negative | move oppositely |

So:

```text
positive covariance:
X and Y tend to be high together or low together

negative covariance:
X tends to be high when Y is low, and low when Y is high

zero covariance:
there is no linear tendency for X and Y to move together
```



### 8. Visual Intuition for Covariance

Positive covariance:

```text
Y
^
|              *
|          *
|      *
|   *
| *
+----------------> X

As X increases, Y tends to increase.
```

Negative covariance:

```text
Y
^
| *
|   *
|      *
|          *
|              *
+----------------> X

As X increases, Y tends to decrease.
```

Near-zero covariance:

```text
Y
^
|     *      *
|  *     *
|       *     *
| *        *
|    *  *
+----------------> X

There is no clear upward or downward pattern.
```



### 9. Old English Example: Variables


There are two binary variables.

Let:

```text
X = position of the object with respect to the verb

Y = pronominality of the object NP
```

Coding for $X$:

| Object position | Code |
| --------------- | ---: |
| Preverbal       |    0 |
| Postverbal      |    1 |

Coding for $Y$:

| Pronominality | Code |
| ------------- | ---: |
| Pronoun       |    0 |
| Not Pronoun   |    1 |

The joint probability table is:

| $X$ / $Y$        | $Y=0$ Pronoun | $Y=1$ Not Pronoun | Row total |
| ---------------- | ------------: | ----------------: | --------: |
| $X=0$ Preverbal  |         0.224 |             0.655 |     0.879 |
| $X=1$ Postverbal |         0.014 |             0.107 |     0.121 |
| Column total     |         0.238 |             0.762 |     1.000 |


### 10. Expected Values in the Old English Example

Because $X$ is coded as 0 or 1, it can be treated as a Bernoulli random variable.

For a Bernoulli variable:

$$
E(X)=P(X=1)
$$

Here:

$$
E(X)=P(X=1)=0.121
$$

That is:

```text
The expected value of X is the probability that the object is postverbal.
```

Similarly:

$$
E(Y)=P(Y=1)=0.762
$$

That is:

```text
The expected value of Y is the probability that the object NP is not a pronoun.
```

So:

$$
E(X)=0.121
$$

$$
E(Y)=0.762
$$



### 11. Covariance Calculation Step by Step

The covariance is:

$$
Cov(X,Y)=E[(X-E(X))(Y-E(Y))]
$$

Because $X$ and $Y$ are discrete, we compute the expectation by summing over all possible pairs of values.

There are four possible pairs:

| Case | $X$ | $Y$ | Probability |
| ---- | --: | --: | ----------: |
| 1    |   0 |   0 |       0.224 |
| 2    |   1 |   0 |       0.014 |
| 3    |   0 |   1 |       0.655 |
| 4    |   1 |   1 |       0.107 |

So:

$$
Cov(X,Y) = \sum_x\sum_y (x-E(X))(y-E(Y))P(X=x,Y=y)
$$

Substitute:

$$
E(X)=0.121
$$

$$
E(Y)=0.762
$$

Then:

$$
Cov(X,Y) =
(0-0.121)(0-0.762)(0.224)
$$

$$
+
(1-0.121)(0-0.762)(0.014)
$$

$$
+
(0-0.121)(1-0.762)(0.655)
$$

$$
+
(1-0.121)(1-0.762)(0.107)
$$

Now calculate each part.

First case:

$$
(0-0.121)(0-0.762)(0.224)
$$

$$
=(-0.121)(-0.762)(0.224)
$$

$$
=0.02066
$$

Second case:

$$
(1-0.121)(0-0.762)(0.014)
$$

$$
=(0.879)(-0.762)(0.014)
$$

$$
=-0.00938
$$

Third case:

$$
(0-0.121)(1-0.762)(0.655)
$$

$$
=(-0.121)(0.238)(0.655)
$$

$$
=-0.01886
$$

Fourth case:

$$
(1-0.121)(1-0.762)(0.107)
$$

$$
=(0.879)(0.238)(0.107)
$$

$$
=0.02238
$$

Now add them:

$$
Cov(X,Y)=0.02066-0.00938-0.01886+0.02238
$$

$$
Cov(X,Y)=0.01480
$$

So the covariance is approximately:

$$
Cov(X,Y)=0.014798
$$



### 12. Interpreting the Old English Covariance

The covariance is positive:

$$
Cov(X,Y)>0
$$

This means that $X$ and $Y$ tend to increase together.

Remember the coding:

```text
X=1 means Postverbal

Y=1 means Not Pronoun
```

So a positive covariance means:

```text
Postverbal objects are somewhat more associated with non-pronoun objects.

Or equivalently:

Pronoun objects are somewhat more associated with preverbal position.
```

The relationship is not extremely strong, but it is positive.



### 13. Independence and Covariance

If two random variables are independent, then:

$$
P(X,Y)=P(X)P(Y)
$$

In that case:

$$
Cov(X,Y)=0
$$

So:

```text
independence implies zero covariance
```

But the reverse is not always true.

Zero covariance does not always imply full independence.

It only means there is no linear tendency for the variables to move together.



### 14. Covariance and Scaling

Now suppose we rescale $X$.

Let:

$$
Z=a+bX
$$

This means $Z$ is a transformed version of $X$.

Then:

$$
Cov(Z,Y)=bCov(X,Y)
$$

Important:

```text
Adding a constant a does not affect covariance.

Multiplying by b multiplies covariance by b.
```

Why?

Because covariance depends on deviations from the mean.

If we add a constant, both the variable and its mean shift by the same amount.

So the deviation does not change.

But if we multiply by $b$, the deviations are also multiplied by $b$.


### 15. Variance as a Special Case of Covariance

Variance is covariance with itself:

$$
Var(X)=Cov(X,X)
$$

So if:

$$
Z=a+bX
$$

then:

$$
Var(Z)=b^2Var(X)
$$

This is because both sides of the covariance are scaled by $b$:

$$
Cov(a+bX,a+bX)=b^2Cov(X,X)
$$

Therefore:

$$
Var(a+bX)=b^2Var(X)
$$

The key idea is:

```text
Adding a constant does not change variance.

Multiplying by b multiplies variance by b².
```



### 16. Correlation: Why We Need It

Covariance is useful, but it depends on the scale of the variables.

For example:

```text
If word length is measured in letters,
the covariance may have one size.

If word length is measured in centimeters on a printed page,
the covariance may have another size.
```

Because of this, covariance values are hard to compare across different variable pairs.

So we use **correlation**.

Correlation is a standardized version of covariance.



### 17. Definition of Correlation

The correlation between $X$ and $Y$ is:

$$
\rho_{XY} =
\frac{Cov(X,Y)}
{\sqrt{Var(X)Var(Y)}}
$$

This divides the covariance by the product of the standard deviations.

Since:

$$
SD(X)=\sqrt{Var(X)}
$$

and:

$$
SD(Y)=\sqrt{Var(Y)}
$$

we can also write:

$$
\rho_{XY} =
\frac{Cov(X,Y)}
{SD(X)SD(Y)}
$$

Correlation is scale-free.

It always falls between:

$$
-1 \le \rho_{XY} \le 1
$$


### 18. Interpreting Correlation

| Correlation | Interpretation                       |
| ----------: | ------------------------------------ |
|    $\rho=1$ | perfect positive linear relationship |
|    $\rho>0$ | positive relationship                |
|    $\rho=0$ | no linear relationship               |
|    $\rho<0$ | negative relationship                |
|   $\rho=-1$ | perfect negative linear relationship |

Positive correlation:

```text
When X increases, Y tends to increase.
```

Negative correlation:

```text
When X increases, Y tends to decrease.
```

Zero correlation:

```text
There is no clear linear relationship.
```


### 19. Correlation in the Old English Example

We found:

$$
Cov(X,Y)\approx 0.014798 \approx 0.01
$$

For a Bernoulli random variable:

$$
Var(X)=\pi(1-\pi)
$$

Here:

$$
P(X=1)=0.121
$$

So:

$$
Var(X)=0.121(1-0.121)
$$

$$
Var(X)=0.121\times 0.879
$$

$$
Var(X)=0.106359
$$

Approximately:

$$
Var(X)\approx 0.11
$$

For $Y$:

$$
P(Y=1)=0.762
$$

So:

$$
Var(Y)=0.762(1-0.762)
$$

$$
Var(Y)=0.762\times 0.238
$$

$$
Var(Y)=0.181356
$$

Approximately:

$$
Var(Y)\approx 0.18
$$

The correlation is:

$$
\rho_{XY} =
\frac{Cov(X,Y)}
{\sqrt{Var(X)Var(Y)}}
$$

Using Levy's rounded values:

$$
\rho_{XY} =
\frac{0.01}
{\sqrt{0.11\times 0.18}}
$$

First calculate the denominator:

$$
0.11\times 0.18=0.0198
$$

$$
\sqrt{0.0198}\approx 0.1407
$$

So:

$$
\rho_{XY} =
\frac{0.01}{0.1407}
$$

$$
\rho_{XY}\approx 0.071
$$

Using the more precise covariance:

$$
\rho_{XY} =
\frac{0.014798}
{\sqrt{0.106359\times 0.181356}}
$$

The denominator is:

$$
\sqrt{0.106359\times 0.181356}
\approx 0.1389
$$

So:

$$
\rho_{XY}
\approx
\frac{0.014798}{0.1389}
$$

$$
\rho_{XY}\approx 0.107
$$

So the correlation is approximately:

$$
\rho_{XY}\approx 0.11
$$

This means there is a weak positive association between object position and pronominality.


### 20. Variance of the Sum of Random Variables

Now suppose we define a new random variable $Z$ as the sum of several random variables:

$$
Z=X_1+X_2+\cdots+X_n
$$

or:

$$
Z=\sum_{i=1}^n X_i
$$

We want to know:

$$
Var(Z)
$$

That is:

```text
How variable is the sum?
```

The general formula is:

$$
Var(Z) =
\sum_{i=1}^n Var(X_i)
+
\sum_{i\ne j} Cov(X_i,X_j)
$$

This means:

```text
The variance of a sum equals:

1. the sum of the individual variances

plus

2. the covariances among the variables.
```



### 21. Two-Variable Version

For two random variables:

$$
Z=X+Y
$$

Then:

$$
Var(X+Y)=Var(X)+Var(Y)+2Cov(X,Y)
$$

Why is there a $2Cov(X,Y)$ term?

Because in the general formula:

$$
\sum_{i\ne j} Cov(X_i,X_j)
$$

both of these appear:

$$
Cov(X,Y)
$$

and:

$$
Cov(Y,X)
$$

Since:

$$
Cov(X,Y)=Cov(Y,X)
$$

we get:

$$
Cov(X,Y)+Cov(Y,X)=2Cov(X,Y)
$$

So:

$$
Var(X+Y)=Var(X)+Var(Y)+2Cov(X,Y)
$$



### 22. Why Covariance Matters for Variance of a Sum

If $X$ and $Y$ tend to move together, their sum becomes more variable.

That is:

```text
positive covariance increases the variance of the sum
```

If $X$ and $Y$ tend to move in opposite directions, their sum becomes less variable.

That is:

```text
negative covariance decreases the variance of the sum
```

If $X$ and $Y$ are independent, then:

$$
Cov(X,Y)=0
$$

So:

$$
Var(X+Y)=Var(X)+Var(Y)
$$


### 23. Visual Intuition for Variance of a Sum

Positive covariance:

```text
X high  → Y high  → X+Y very high
X low   → Y low   → X+Y very low

Result: the sum varies a lot.
```

Negative covariance:

```text
X high  → Y low
X low   → Y high

Result: the sum is more stable.
```

Independence:

```text
X and Y do not systematically move together.

Result: variances simply add.
```


### 24. Special Case: Pairwise Independent Variables

If the variables are pairwise independent, then every covariance term is zero:

$$
Cov(X_i,X_j)=0
$$

for:

$$
i\ne j
$$

So the formula becomes:

$$
Var(Z) =
\sum_{i=1}^n Var(X_i)
$$

That is:

```text
For independent random variables,
the variance of the sum is the sum of the variances.
```

This is very useful in probability modeling.

---







