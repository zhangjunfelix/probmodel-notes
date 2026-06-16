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
