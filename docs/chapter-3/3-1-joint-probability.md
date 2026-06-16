# 3.1 Joint Probability Mass and Density Functions

### 1. From Univariate to Multivariate Probability

In Chapter 2, we mainly studied **univariate probability**.

This means that we considered **one random variable** at a time.

For example:

```text
X = the F1 value of a vowel
```

or:

```text
X = the number of times a word appears
```

A random variable maps outcomes in a sample space to real numbers:

$$
X:\Omega \rightarrow \mathbb{R}
$$

But sometimes one number is not enough.

For example, a vowel is often described by more than one acoustic measurement.

We may need both:

```text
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

```text
F1 = 700 Hz

F2 = 1700 Hz
```

The vowel is not fully described by F1 alone.

It is also not fully described by F2 alone.

We want to ask questions such as:

```text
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

```text
X = F1

Y = F2
```

Then the joint distribution describes values like:

```text
F1 = 500 Hz and F2 = 1000 Hz

F1 = 600 Hz and F2 = 1200 Hz

F1 = 700 Hz and F2 = 1500 Hz
```

The key idea is:

```text
A joint distribution is a probability distribution over combinations of values.
```


### 4. Joint Probability Mass Function

If all random variables are **discrete**, we use a **joint probability mass function**.

For two discrete random variables $X$ and $Y$, we write:

$$
P(X=x,Y=y)
$$

This means:

```text 
the probability that X equals x and Y equals y
```

For example, suppose:

```text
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

```text
X = outcome of the first coin

Y = outcome of the second coin
```

Each variable can take two values:

```text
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

```text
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

```text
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

```text
probability = area under density curve
```

Two variables:

```text 
probability = volume under density surface
```

For example:

$$
P(480 \le X \le 530,\ 940 \le Y \le 1020)
$$

means:

```text 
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

```text 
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

```text 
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

```text 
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

```text 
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

```text 
If the base rectangle is wide and the density is high,
the volume is large.

If the base rectangle is small or the density is low,
the volume is small.
```

A useful analogy is a small box:

```text 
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

```text 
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

```text 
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

```text 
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

```text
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

```text 
X = F1

Y = F2
```

then:

$$
F(530,1020)
$$

means:

```text 
the probability that F1 is at most 530 Hz
and F2 is at most 1020 Hz
```



### 13. Visual Intuition for the Joint CDF

For one variable, the CDF is:

$$
F(x)=P(X\le x)
$$

This means:

```text 
all values from the far left up to x
````

Visually:

```text 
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

```text 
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

```text 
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

```text
all points below 1020 on the F2 axis
and
all points to the left of 530 on the F1 axis
```

So the key idea is:

```text 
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

```text 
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

```text
X is between 480 and 530
and
Y is between 940 and 1020
```

If $X$ is F1 and $Y$ is F2, this means:

```text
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

```text
X must fall between 480 and 530

Y must fall between 940 and 1020
```

Visually, this selects a rectangle on the $X$-$Y$ plane:

```text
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

```text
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

```text
F1 is between 480 Hz and 530 Hz

F2 is between 940 Hz and 1020 Hz
```

So the target region is not everything below one point.
It is only the box-shaped area between two $X$ boundaries and two $Y$ boundaries.

```text
left boundary   = X = 480
right boundary  = X = 530
lower boundary  = Y = 940
upper boundary  = Y = 1020
```

The main idea is:

```text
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

```text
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

```text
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

```text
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

```text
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

```text
s = state

u = utterance
```

A joint probability could be written as:

$$
P(s,u)
$$

This means:

```text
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

```text
X has value x and Y has value y
```

Conditional probability:

$$
P(X=x \mid Y=y)
$$

means:

```text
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

```text
To get the probability of X=x,
sum over all possible values of Y.
```

For continuous variables:

$$
p(x)=\int p(x,y)dy
$$

This means:

```text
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







