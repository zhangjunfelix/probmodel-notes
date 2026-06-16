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
