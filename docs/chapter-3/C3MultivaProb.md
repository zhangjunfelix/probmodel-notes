# Chapter 3. Multivariate Probability


## Chapter 3 Multivariate Probability

## 3.1 Joint Probability Mass and Density Functions

### 1. From Univariate to Multivariate Probability

In Chapter 2, we mainly studied **univariate probability**.

This means that we considered **one random variable** at a time.

For example:

```text id="aeglh3"
X = the F1 value of a vowel
```

or:

```text id="fvf4yu"
X = the number of times a word appears
```

A random variable maps outcomes in a sample space to real numbers:

$$
X:\Omega \rightarrow \mathbb{R}
$$

But sometimes one number is not enough.

For example, a vowel is often described by more than one acoustic measurement.

We may need both:

```text id="dxuzim"
F1 = first formant

F2 = second formant
```

So instead of one random variable, we need two random variables:

$$
X = F1
$$

$$
Y = F2
$$

Now we are interested in the probability of two values together.

This leads to **joint probability**.



### 2. Why We Need Joint Distributions

Suppose we study the vowel /æ/.

A single vowel token may have:

```text id="v34xuv"
F1 = 700 Hz

F2 = 1700 Hz
```

The vowel is not fully described by F1 alone.

It is also not fully described by F2 alone.

We want to ask questions such as:

```text id="h2ub9f"
What is the probability that F1 is around 700 Hz
and F2 is around 1700 Hz?
```

This is a question about the **joint behavior** of two variables.

So we need a probability distribution over pairs of values:

$$
(X,Y)
$$

instead of just one value:

$$
X
$$


### 3. Basic Idea of a Joint Distribution

A **joint distribution** describes how two or more random variables behave together.

For two random variables $X$ and $Y$, the joint distribution tells us probabilities for combinations such as:

$$
X=x,\quad Y=y
$$

For example:

```text id="tfr8nr"
X = F1

Y = F2
```

Then the joint distribution describes values like:

```text id="b8ohxg"
F1 = 500 Hz and F2 = 1000 Hz

F1 = 600 Hz and F2 = 1200 Hz

F1 = 700 Hz and F2 = 1500 Hz
```

The key idea is:

```text id="m07m4f"
A joint distribution is a probability distribution over combinations of values.
```


### 4. Joint Probability Mass Function

If all random variables are **discrete**, we use a **joint probability mass function**.

For two discrete random variables $X$ and $Y$, we write:

$$
P(X=x,Y=y)
$$

This means:

```text id="gm2123"
the probability that X equals x and Y equals y
```

For example, suppose:

```text id="n20g4j"
X = syntactic role of the first noun phrase

Y = syntactic role of the second noun phrase
```

Then we might ask:

$$
P(X=\text{subject},Y=\text{object})
$$

This is a joint probability because it concerns two variables at the same time.


### 5. A Simple Discrete Example

Suppose we toss two coins.

Let:

```text id="q35825"
X = outcome of the first coin

Y = outcome of the second coin
```

Each variable can take two values:

```text id="opj76l"
H = heads

T = tails
```

The possible joint outcomes are:

| $X$ | $Y$ | Joint outcome |
| --- | --- | ------------- |
| H   | H   | $(H,H)$       |
| H   | T   | $(H,T)$       |
| T   | H   | $(T,H)$       |
| T   | T   | $(T,T)$       |

If the coins are fair, then:

$$
P(X=H,Y=H)=\frac{1}{4}
$$

$$
P(X=H,Y=T)=\frac{1}{4}
$$

$$
P(X=T,Y=H)=\frac{1}{4}
$$

$$
P(X=T,Y=T)=\frac{1}{4}
$$

This whole table is a joint probability mass function.



### 6. Joint Probability Density Function

If all random variables are **continuous**, we use a **joint probability density function**.

For two continuous random variables $X$ and $Y$, we write:

$$
p(X=x,Y=y)
$$

or simply:

$$
p(x,y)
$$

This is called a **joint density**.

For example:

```text id="c04py6"
X = F1 of a vowel

Y = F2 of a vowel
```

Then:

$$
p(x,y)
$$

describes the density around the point:

$$
(F1=x,F2=y)
$$

Important:

```text id="k5tzgo"
For continuous variables, p(x,y) is density, not direct probability.
```

So:

$$
p(500,1000)
$$

is not the probability that:

$$
F1=500,\quad F2=1000
$$

Rather, it is the density at that point.

To get probability, we need an area or region.


### 7. Continuous Joint Probability as Volume

For one continuous variable, probability is area under a curve.

For two continuous variables, probability is volume under a surface.

One variable:

```text id="r3p88q"
probability = area under density curve
```

Two variables:

```text id="h0bcfn"
probability = volume under density surface
```

For example:

$$
P(480 \le X \le 530,\ 940 \le Y \le 1020)
$$

means:

```text id="j8lwm3"
the probability that X is between 480 and 530
and Y is between 940 and 1020
```

This probability corresponds to the volume under the joint density surface over that rectangular region.

---


### What Does “Volume Under the Surface” Mean?

For two continuous variables, we have:

$$
X = F1
$$

$$
Y = F2
$$

The joint density is:

$$
p(x,y)
$$

This means that every point $(x,y)$ has a **density height**.

So the graph has three dimensions:

| Dimension | Meaning |
|---|---|
| $X$ axis | value of $X$, for example F1 |
| $Y$ axis | value of $Y$, for example F2 |
| height | density value $p(x,y)$ |

So we can imagine the joint density as a surface above the $X$-$Y$ plane:

```text id="density-surface-3d"
                 height = p(x,y)
                       ^
                       |
                       |          density surface
                       |             /\
                       |            /  \
                       |           /    \
                       |          /      \
                       |_________/________\________ X
                      /
                     /
                    Y
````

Now suppose we want:

$$
P(480 \le X \le 530,\ 940 \le Y \le 1020)
$$

This first selects a rectangle on the bottom plane:

```text id="xy-rectangle-bottom"
Bottom X-Y plane:

        Y
        ^
1020 ---|       +---------+
        |       | target  |
 940 ---|-------+---------+
        |
        +-------|---------|----> X
               480       530
```

But probability is not just this flat rectangle.

We must look at the density surface **above** this rectangle.

Imagine lifting the rectangle upward until it reaches the density surface.
The space between the rectangle and the surface is the **volume**.

```text id="volume-under-surface"
                 height = p(x,y)
                       ^
                       |
                       |          density surface
                       |             /\
                       |            /██\
                       |           /████\
                       |          /██████\
                       |_________/████████\________ X
                      /          ████████
                     /          ████████
                    Y          target rectangle
```

The shaded block-like region is the probability.

So:

$$
P(480 \le X \le 530,\ 940 \le Y \le 1020)
$$

means:

> the total density above the rectangle where $480 \le X \le 530$ and $940 \le Y \le 1020$.

Mathematically:

$$
P(480 \le X \le 530,\ 940 \le Y \le 1020) =
\int_{480}^{530}
\int_{940}^{1020}
p(x,y) dy dx
$$

The key idea is:

```text id="volume-core-idea"
area of the base rectangle
×
density height above that rectangle
=
probability volume
```

If the density is roughly constant over the rectangle, we can think approximately:

$$
\text{probability}
\approx
\text{base area}
\times
\text{average density height}
$$

For example:

```text id="rectangular-prism-example"
If the base rectangle is wide and the density is high,
the volume is large.

If the base rectangle is small or the density is low,
the volume is small.
```

A useful analogy is a small box:

```text id="box-analogy"
             density height
                  ↑
                  |
              +-------+
             /       /|
            /       / |
           +-------+  |
           |       |  |
           |       |  |
           |       | /
           +-------+
        base rectangle
```

The **bottom** of the box is the region of $X$ and $Y$ values.

The **height** of the box is density.

The **volume** of the box is probability.

So:

```text id="area-volume-summary"
one variable:
probability = area under a curve

two variables:
probability = volume under a surface
```
<!--
![Continuous Joint Probability as Volume](../assets/images/jointprobasvolume.png)
-->



<p align="center">
  <img src="../assets/images/jointprobasvolume.png" alt="Continuous Joint Probability as Volume" width="600px">
</p>  

**Continuous Joint Probability as Volume(GPT5.5)**

---

### 8. General Notation for Joint Densities

For several random variables:

$$
X_1,X_2,\ldots,X_N
$$

the joint density can be written as:

$$
p(X_1=x_1,X_2=x_2,\ldots,X_N=x_N)
$$

For short, we often write:

$$
p(x_1,x_2,\ldots,x_N)
$$

This shorter notation is common because the random variables are usually clear from context.

For two variables, this becomes:

$$
p(X=x,Y=y)
$$

or simply:

$$
p(x,y)
$$

For three variables, this becomes:

$$
p(X=x,Y=y,Z=z)
$$

or simply:

$$
p(x,y,z)
$$


### 9. Reading the Notation

The expression:

$$
p(X_1=x_1,X_2=x_2,\ldots,X_N=x_N)
$$

can be read as:

```text id="aer7r5"
the joint probability or density
that X1 takes value x1,
X2 takes value x2,
and so on
```

The expression:

$$
p(x_1,x_2,\ldots,x_N)
$$

is a shorter way to say the same thing.

The difference is only notational.

Long version:

$$
p(X_1=x_1,X_2=x_2)
$$

Short version:

$$
p(x_1,x_2)
$$



### 10. Discrete, Continuous, and Mixed Cases

There are three common cases.

| Type of variables             | Function      | How to get probabilities                                              |
| ----------------------------- | ------------- | --------------------------------------------------------------------- |
| all discrete                  | joint PMF     | sum probabilities                                                     |
| all continuous                | joint PDF     | integrate density                                                     |
| mixed discrete and continuous | joint density | sum over discrete dimensions and integrate over continuous dimensions |

For example:

```text id="oqfzhr"
Discrete + discrete:
sum over possible values.

Continuous + continuous:
integrate over regions.

Discrete + continuous:
sum over the discrete part and integrate over the continuous part.
```

In many discussions, Levy uses the term **joint density** broadly.

This can include both probability mass functions and probability density functions, depending on the variables involved.



### 11. Joint Cumulative Distribution Function

For a single random variable, the cumulative distribution function is:

$$
F(x)=P(X\le x)
$$

This gives the probability that $X$ falls at or below $x$.

For multiple random variables, we use the **joint cumulative distribution function**.

For two variables:

$$
F(x,y)=P(X\le x,Y\le y)
$$

For many variables:

$$
F(x_1,\ldots,x_N)=P(X_1\le x_1,\ldots,X_N\le x_N)
$$

This is the probability that all variables fall below their specified values.



### 12. Meaning of the Joint CDF

For two variables:

$$
F(x,y)=P(X\le x,Y\le y)
$$

This means:

```text id="xieihl"
X is at or below x
and
Y is at or below y
```

For example:

$$
F(530,1020)
$$

means:

$$
P(X\le 530,Y\le 1020)
$$

If:

```text id="oy7zxh"
X = F1

Y = F2
```

then:

$$
F(530,1020)
$$

means:

```text id="jckrvw"
the probability that F1 is at most 530 Hz
and F2 is at most 1020 Hz
```



### 13. Visual Intuition for the Joint CDF

For one variable, the CDF is:

$$
F(x)=P(X\le x)
$$

This means:

```text id="one-variable-cdf"
all values from the far left up to x
````

Visually:

```text id="one-variable-cdf-visual"
X-axis:

<====================|
                     x

shaded part = X ≤ x
```

For two variables, the joint CDF is:

$$
F(x,y)=P(X\le x,Y\le y)
$$

This means that **both conditions must be true**:

```text id="two-variable-cdf-conditions"
X must be at or below x

Y must be at or below y
```

So the joint CDF covers a **rectangle** on the $X$-$Y$ plane.

For example:

$$
F(530,1020)
$$

means:

$$
P(F1\le 530,F2\le 1020)
$$

This includes all points whose $F1$ value is no greater than 530 and whose $F2$ value is no greater than 1020.

Visually:

```text id="joint-cdf-region"
        F2
        ^
        |
1020 ---+████████████
        |████████████
        |████████████
        |████████████
        |
        +------------+------------> F1
                     530
```

The shaded rectangle represents:

$$
F(530,1020)
$$

That is:

```text id="joint-cdf-meaning"
all points below 1020 on the F2 axis
and
all points to the left of 530 on the F1 axis
```

So the key idea is:

```text id="joint-cdf-key-idea"
One-variable CDF:
area to the left of x

Two-variable joint CDF:
rectangle down-left from the point (x,y)
```

In this example, the point is:

$$
(530,1020)
$$

The joint CDF includes the entire down-left region from that point:

```text id="down-left-region"
        F2
        ^
        |
1020 ---+████████████  ← boundary for F2
        |████████████
        |████████████
        |████████████
        |
        +------------+------------> F1
                     530
                     ↑
              boundary for F1
```




### 14. Probability of a Rectangular Region

Often, we do not want the probability of everything below a point.

Instead, we want the probability of a rectangle.

For example:

$$
P(480 \le X \le 530,\ 940 \le Y \le 1020)
$$

This means:

```text id="r8vnfa"
X is between 480 and 530
and
Y is between 940 and 1020
```

If $X$ is F1 and $Y$ is F2, this means:

```text id="snmc9a"
F1 is between 480 Hz and 530 Hz
and
F2 is between 940 Hz and 1020 Hz
```

This is a rectangular region in two-dimensional space.

---


### Visual Help: Probability of a Rectangular Region

For the joint CDF, we looked at everything **down-left from one point**.

But sometimes we want only a **smaller rectangular region**.

For example:

$$
P(480 \le X \le 530,\ 940 \le Y \le 1020)
$$

This means that the point must satisfy two conditions:

```text id="rectangle-two-conditions"
X must fall between 480 and 530

Y must fall between 940 and 1020
```

Visually, this selects a rectangle on the $X$-$Y$ plane:

```text id="rectangular-region-visual"
        Y
        ^
        |
1020 ---+          +---------+
        |          |         |
        |          | target  |
        |          | region  |
 940 ---+----------+---------+
        |
        |
        +----------+---------+--------> X
                  480       530
```

The shaded version is:

```text id="rectangular-region-shaded"
        Y
        ^
        |
1020 ---+          █████████
        |          █████████
        |          █████████
        |          █████████
 940 ---+----------█████████
        |
        |
        +----------+---------+--------> X
                  480       530
```

This rectangle includes only the points where:

$$
480 \le X \le 530
$$

and:

$$
940 \le Y \le 1020
$$

If:

$$
X=F1
$$

and:

$$
Y=F2
$$

then the rectangle means:

```text id="formant-rectangle-meaning"
F1 is between 480 Hz and 530 Hz

F2 is between 940 Hz and 1020 Hz
```

So the target region is not everything below one point.
It is only the box-shaped area between two $X$ boundaries and two $Y$ boundaries.

```text id="rectangle-key-idea"
left boundary   = X = 480
right boundary  = X = 530
lower boundary  = Y = 940
upper boundary  = Y = 1020
```

The main idea is:

```text id="rectangular-region-summary"
A rectangular region is selected by two limits for X
and two limits for Y.
```





---


### 15. The Rectangle Formula

The probability of the rectangle:

$$
480 \le X \le 530
$$

and:

$$
940 \le Y \le 1020
$$

is:

$$
P(480 \le X \le 530,\ 940 \le Y \le 1020)
$$

This can be computed from the joint CDF as:

$$
F(530,1020)-F(530,940)-F(480,1020)+F(480,940)
$$

So:

$$
P(480 \le X \le 530,\ 940 \le Y \le 1020) =
F(530,1020)-F(530,940)-F(480,1020)+F(480,940)
$$

This formula is very important.

It is the two-dimensional version of subtracting cumulative probabilities.

---

### 16. Why the Rectangle Formula Works

The formula is:

$$
F(530,1020)-F(530,940)-F(480,1020)+F(480,940)
$$

To understand it, think of four corners of a rectangle.

| Corner      | CDF value     | Meaning                         |
| ----------- | ------------- | ------------------------------- |
| upper right | $F(530,1020)$ | everything below 530 and 1020   |
| lower right | $F(530,940)$  | region below 530 and below 940  |
| upper left  | $F(480,1020)$ | region below 480 and below 1020 |
| lower left  | $F(480,940)$  | region below 480 and below 940  |

We start with:

$$
F(530,1020)
$$

This includes too much.

It includes the target rectangle, but also includes areas below and to the left.

So we subtract:

$$
F(530,940)
$$

and:

$$
F(480,1020)
$$

But the lower-left region has been subtracted twice.

Therefore, we add it back once:

$$
+F(480,940)
$$

This is called an **inclusion-exclusion** pattern.



### 17. Visual Explanation of Inclusion and Exclusion

We want only the middle rectangle:

```text id="t8msam"
        Y
        ^
1020 ---|       +---------+
        |       | target  |
 940 ---|-------+---------+
        |
        +-------|---------|----> X
               480       530
```

Start with the big rectangle up to the upper-right corner:

$$
F(530,1020)
$$

```text id="r38qqt"
        Y
        ^
1020 ---|████████████
        |████████████
 940 ---|████████████
        |████████████
        +-------------> X
              530
```

Subtract the part below $Y=940$:

$$
-F(530,940)
$$

Subtract the part left of $X=480$:

$$
-F(480,1020)
$$

But the lower-left part was subtracted twice, so add it back:

$$
+F(480,940)
$$

Final result:

```text id="cpl7pq"
        Y
        ^
1020 ---|       █████
        |       █████
 940 ---|-------█████
        |
        +-------|----|----> X
               480  530
```

This is exactly the target region.

<p align="center">
  <img src="../assets/images/probasrect.png" alt="" width="600px">
</p> 

### 18. Connection to the One-Dimensional CDF

For one variable, we have:

$$
P(a\le X\le b)=F(b)-F(a)
$$

For two variables, we need four terms:

$$
P(a\le X\le b,\ c\le Y\le d) =
F(b,d)-F(b,c)-F(a,d)+F(a,c)
$$

The two-dimensional formula is just a generalized version of the one-dimensional formula.

Compare:

| Case          | Formula                                                    |
| ------------- | ---------------------------------------------------------- |
| one variable  | $P(a\le X\le b)=F(b)-F(a)$                                 |
| two variables | $P(a\le X\le b,\ c\le Y\le d)=F(b,d)-F(b,c)-F(a,d)+F(a,c)$ |

The logic is the same:

```text id="f5p6dy"
Use cumulative probabilities,
subtract unwanted regions,
and add back regions that were subtracted too many times.
```



### 19. General Rectangle Formula

For two random variables $X$ and $Y$, the general formula is:

$$
P(a\le X\le b,\ c\le Y\le d) = 
F(b,d)-F(b,c)-F(a,d)+F(a,c)
$$

Where:

| Symbol   | Meaning                   |
| -------- | ------------------------- |
| $a$      | lower bound for $X$       |
| $b$      | upper bound for $X$       |
| $c$      | lower bound for $Y$       |
| $d$      | upper bound for $Y$       |
| $F(b,d)$ | CDF at upper-right corner |
| $F(b,c)$ | CDF at lower-right corner |
| $F(a,d)$ | CDF at upper-left corner  |
| $F(a,c)$ | CDF at lower-left corner  |



### 20. Vowel Formant Example

Suppose:

$$
X=F1
$$

and:

$$
Y=F2
$$

We want the probability that a vowel token lies in this region:

$$
480 \le F1 \le 530
$$

and:

$$
940 \le F2 \le 1020
$$

Then:

$$
P(480 \le F1 \le 530,\ 940 \le F2 \le 1020)
$$

is calculated as:

$$
F(530,1020)-F(530,940)-F(480,1020)+F(480,940)
$$

This gives the probability that the vowel token falls inside the rectangular acoustic region.


### 21. Joint Probability and Linguistic Data

Joint probability is useful in linguistics because many linguistic objects are multidimensional.

Examples:

| Linguistic object     | Random variables                   |
| --------------------- | ---------------------------------- |
| vowel token           | F1, F2                             |
| word                  | frequency, length                  |
| sentence              | length, syntactic complexity       |
| speaker               | age, dialect, speech rate          |
| utterance             | literal meaning, pragmatic meaning |
| experimental response | response choice, reaction time     |

For example, in phonetics:

$$
p(F1,F2)
$$

describes the joint density of vowel formants.

In psycholinguistics:

$$
p(\text{response},\text{reaction time})
$$

could describe both what response a participant gives and how long they take.

In RSA:

$$
P(s,u)
$$

could describe a joint distribution over states and utterances.



### 22. Connection to RSA

In RSA models, we often reason about multiple variables at once.

For example:

```text id="iegu6y"
s = state

u = utterance
```

A joint probability could be written as:

$$
P(s,u)
$$

This means:

```text id="hwnjgh"
the probability of state s and utterance u occurring together
```

From a joint distribution, we can later derive important quantities such as:

> $ P(s)  $   
> $P(u)$     
> $P(s \mid u)  $   
> $P(u \mid s) $   


This is why joint probability is central to probabilistic pragmatics.

A listener wants to infer:

$$
P(s \mid u)
$$

But this conditional probability is closely related to the joint probability:

$$
P(s,u)
$$

because:

$$
P(s \mid u)=\frac{P(s,u)}{P(u)}
$$

So joint probability helps connect states, utterances, and interpretations.


### 23. Important Distinction: Joint vs. Conditional

Joint probability:

$$
P(X=x,Y=y)
$$

means:

```text id="sugxe6"
X has value x and Y has value y
```

Conditional probability:

$$
P(X=x \mid Y=y)
$$

means:

```text id="qvmy41"
the probability that X has value x,
given that Y has value y
```

They are related, but they are not the same.

The relationship is:

$$
P(X=x,Y=y)=P(X=x \mid Y=y)P(Y=y)
$$

or:

$$
P(X=x,Y=y)=P(Y=y \mid X=x)P(X=x)
$$

This relationship will become very important in later sections.



### 24. Important Distinction: Joint vs. Marginal

A joint distribution concerns multiple variables.

For example:

$$
P(X=x,Y=y)
$$

A marginal distribution concerns only one variable.

For example:

$$
P(X=x)
$$

or:

$$
P(Y=y)
$$

The marginal distribution can be obtained from the joint distribution.

For discrete variables:

$$
P(X=x)=\sum_y P(X=x,Y=y)
$$

This means:

```text id="sxmzao"
To get the probability of X=x,
sum over all possible values of Y.
```

For continuous variables:

$$
p(x)=\int p(x,y)dy
$$

This means:

```text id="kgab07"
To get the density of X,
integrate over all possible values of Y.
```

This process is called **marginalization**.

---
The term **marginalization** comes from an old way of writing probability tables.

Suppose we have a joint probability table for two variables, $X$ and $Y$:

| $X$ / $Y$    | $Y=1$ | $Y=2$ | Row total |
| ------------ | ----: | ----: | --------: |
| $X=1$        |  0.10 |  0.20 |      0.30 |
| $X=2$        |  0.25 |  0.45 |      0.70 |
| Column total |  0.35 |  0.65 |      1.00 |

The inside cells are **joint probabilities**:

$$
P(X=x,Y=y)
$$

For example:

$$
P(X=1,Y=2)=0.20
$$

But if we only care about $X$, we sum across the values of $Y$:

$$
P(X=1)=P(X=1,Y=1)+P(X=1,Y=2)
$$

$$
P(X=1)=0.10+0.20=0.30
$$

This result appears in the **margin** of the table, in the row total column.

That is why it is called **marginalization**.

The key idea is:

```text
joint probabilities are inside the table

marginal probabilities are in the margins of the table
```

So when we say:

$$
P(X=x)=\sum_y P(X=x,Y=y)
$$

we are “summing out” $Y$ to get the probability of $X$ alone.

In plain English:

```text
Marginalization means removing one variable by adding over all its possible values.
```

For continuous variables, we do the same idea with integration:

$$
p(x)=\int p(x,y)dy
$$

Here we “integrate out” $Y$ to get the marginal density of $X$.


---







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

```text id="marginalization-basic-question"
We know the joint probability of object position and pronominality.

But we only want the probability of object position.
```

This process is called **marginalization**.

The basic idea is:

```text id="marginalization-basic-idea"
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

```text id="why-marginalization"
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

```text id="sum-over-y"
To get the probability of X=x,
add together all joint probabilities where X=x,
no matter what Y is.
```

In plain English:

```text id="marginalization-plain-english"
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

```text id="weighted-sum-meaning"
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

```text id="basic-marginalization"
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

```text id="weighted-sum-key"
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

```text id="simple-example-variables"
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

```text id="sum-integrate-same-idea"
summation and integration are two versions of the same idea:

add up all probability contribution from the variable we do not care about.
```


### 8. Historical English Example

In Section 2.4, we looked at a historical English example.

There were two variables:

```text id="historical-english-variables"
X = position of the object with respect to the verb

Y = pronominality of the object NP
```

The values of $X$ are:

```text id="x-values"
Preverbal

Postverbal
```

The values of $Y$ are:

```text id="y-values"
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

```text id="english-result"
Overall, preverbal objects are much more common than postverbal objects.
```



### 10. Visual Help: Summing Across a Row

The joint table is:

| Object position / Pronominality | Pronoun | Not Pronoun | Marginal total |
| ------------------------------- | ------: | ----------: | -------------: |
| Preverbal                       |   0.224 |       0.655 |          0.879 |
| Postverbal                      |   0.014 |       0.107 |          0.121 |

For the preverbal row:

```text id="preverbal-row"
0.224  +  0.655  =  0.879

Pronoun   Not Pronoun   Preverbal total
```

For the postverbal row:

```text id="postverbal-row"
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

```text id="bayes-example"
A = animacy of the object NP

B = postverbal position
```

We want:

$$
P(A \mid B)
$$

That is:

```text id="bayes-question"
Given that the object is postverbal,
what is the probability that it is animate?
```

Bayes’ rule requires:

$$
P(B)
$$

That is:

```text id="denominator-meaning"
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

```text id="marginalization-key-idea"
To focus on one variable,
add up the joint probability over all possible values
of the other variable.
```

Another way to say this is:

```text id="summing-out"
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


















## 3.3 Linearity of Expectation, Covariance, Correlation, and Variance of Sums

This section introduces several important tools for working with **multiple random variables**.

The main ideas are:

```text id="section-3-3-overview"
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

```text id="rescaling-meaning"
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

```text id="expectation-rescaling-key"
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

```text id="expectation-sum-meaning"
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

```text id="linear-combination-meaning"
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

```text id="linearity-convenience"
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

```text id="x-deviation"
how far X is from its average
```

The term:

$$
Y-E(Y)
$$

means:

```text id="y-deviation"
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

```text id="covariance-intuition"
positive covariance:
X and Y tend to be high together or low together

negative covariance:
X tends to be high when Y is low, and low when Y is high

zero covariance:
there is no linear tendency for X and Y to move together
```



### 8. Visual Intuition for Covariance

Positive covariance:

```text id="positive-covariance-visual"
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

```text id="negative-covariance-visual"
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

```text id="zero-covariance-visual"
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

```text id="old-english-variables"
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

```text id="ex-meaning"
The expected value of X is the probability that the object is postverbal.
```

Similarly:

$$
E(Y)=P(Y=1)=0.762
$$

That is:

```text id="ey-meaning"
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

```text id="coding-reminder"
X=1 means Postverbal

Y=1 means Not Pronoun
```

So a positive covariance means:

```text id="old-english-cov-interpretation"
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

```text id="independence-covariance"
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

```text id="covariance-scaling-key"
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

```text id="variance-scaling-key"
Adding a constant does not change variance.

Multiplying by b multiplies variance by b².
```



### 16. Correlation: Why We Need It

Covariance is useful, but it depends on the scale of the variables.

For example:

```text id="covariance-scale-problem"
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

```text id="positive-correlation"
When X increases, Y tends to increase.
```

Negative correlation:

```text id="negative-correlation"
When X increases, Y tends to decrease.
```

Zero correlation:

```text id="zero-correlation"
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

```text id="variance-sum-question"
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

```text id="variance-sum-meaning"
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

```text id="positive-covariance-sum"
positive covariance increases the variance of the sum
```

If $X$ and $Y$ tend to move in opposite directions, their sum becomes less variable.

That is:

```text id="negative-covariance-sum"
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

```text id="positive-covariance-sum-visual"
X high  → Y high  → X+Y very high
X low   → Y low   → X+Y very low

Result: the sum varies a lot.
```

Negative covariance:

```text id="negative-covariance-sum-visual"
X high  → Y low
X low   → Y high

Result: the sum is more stable.
```

Independence:

```text id="independent-sum-visual"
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

```text id="independent-variance-sum"
For independent random variables,
the variance of the sum is the sum of the variances.
```

This is very useful in probability modeling.

---







