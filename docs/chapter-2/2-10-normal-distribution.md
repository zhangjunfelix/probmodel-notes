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
