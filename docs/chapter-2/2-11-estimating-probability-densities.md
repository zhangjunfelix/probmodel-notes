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
