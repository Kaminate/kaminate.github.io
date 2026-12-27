---
title: "Probability Part III"
date: 2026-10-14
draft: false
---

- [Probability Part I]({{<ref "posts/probability-part-1">}})
- [Probability Part II]({{<ref "posts/probability-part-2">}})
- [Probability Part III]({{<ref "posts/probability-part-3">}}) $\leftarrow$ you are here
<!--
- [Probability Part IV]({{<ref "posts/probability-part-4">}})
-->

$$
\gdef\dx{\thinspace \mathrm{d}x}
\gdef\dy{\thinspace \mathrm{d}y}
\gdef\dm{\thinspace \mathrm{d}m}
\gdef\dr{\thinspace \mathrm{d}r}
$$

$\gdef\dx{\thinspace \mathrm{d}x}$
$\gdef\dy{\thinspace \mathrm{d}y}$
$\gdef\dm{\thinspace \mathrm{d}m}$
$\gdef\dr{\thinspace \mathrm{d}r}$


## Intro

In [Part I]({{<ref "posts/probability-part-1">}}), and [Part II]({{<ref "posts/probability-part-2">}}), we covered the basics of probability, leading up to **random variables** and their **expected value** and **variance**. In this post, we'll explore tuples of random variables, called **joint random variables**, and their distributions. Independence then lets us build up to the **law of large numbers** and **Monte Carlo integration**.

## Joint Random Variable

A random experiment is modeled by a probability space $(S, \mathcal{S}, \mathbb{P})$, where:
- $S$ - [Set of outcomes]({{<ref "posts/probability-part-1/#set-of-outcomes">}})
- $\mathcal{S}$ - [Event space]({{<ref "posts/probability-part-1/#event-space">}})
- $\mathbb{P}$ - [Probability measure]({{<ref "posts/probability-part-1/#probability-measure">}}) $\mathbb{P} : \mathcal{S} \to [0,1]$, which assigns probabilities to events

{{<br>}}

Suppose we have two random variables

{{<katex>}}
$$
X : S \to T_X \\[1em]
Y : S \to T_Y
$$
{{</katex>}}

The pair $(X,Y)$ is a **joint random variable**. Given random outcome $s \in S$, it takes on the value

$$
\left( X(s), Y(s) \right) \in T_X \times T_Y
$$

{{<br>}}

Throughout this post, the following denote individual values

$$ x \in T_X , \quad y \in T_Y, $$

and sets of values (whose preimages are events)

$$
A \subseteq T_X , \quad B \subseteq T_Y.
$$

> **Recall**:
>
> ---
>
> The [_preimage_ **event**]({{<ref "posts/probability-part-1/#preimage-event">}}) of $A$ under $X$ is
> $$\lbrace X \in A \rbrace = X^{-1}(A) = \lbrace s \in S : X(s) \in A \rbrace \in \mathcal{S}.$$
>
> {{<br>}}
>
> The [probability distribution]({{<ref "posts/probability-part-1/#probability-distribution">}}) $\mathbb{P}_X$ of $X$ assigns $A$ the probability of that event
> $$\mathbb{P}_X(A) = \mathbb{P}(X \in A) = \mathbb{P}\left(X^{-1}(A)\right).$$
>
> {{<br>}}
>
> As shorthand (see [notation examples]({{<ref "posts/probability-part-1/#notation-examples">}})), for a single value we write
> $$\lbrace X = x \rbrace = \lbrace X \in \lbrace x \rbrace \rbrace.$$
>
> ---

The distributions of $X$ and $Y$ are called **marginal distributions**, and are given by

{{<katex>}}
$$
\begin{aligned}
\mathbb{P}_X( A )
&= \mathbb{P}\left( X \in A \right) \\
&= \mathbb{P}\left( X \in A, \, Y \in T_Y \right) \\
&= \mathbb{P}\left( (X,Y) \in A \times T_Y \right)
\\[1em]

\mathbb{P}_Y( B )
&= \mathbb{P}\left( Y \in B \right) \\ 
&= \mathbb{P}\left( X \in T_X, \, Y \in B \right) \\ 
&= \mathbb{P}\left( (X,Y) \in T_X \times B \right)
\end{aligned}
$$
{{</katex>}}

### Joint Distribution

The distribution of $(X,Y)$ is called the **joint distribution**, and is given by

{{<katex>}}
$$
\begin{aligned}
\mathbb{P}_{XY}( A \times B ) &= \mathbb{P}\left( X \in A,\ Y \in B \right)
\\ &= \mathbb{P}\left(\lbrace X \in A \rbrace \cap \lbrace Y \in B \rbrace\right)
\\ &= \mathbb{P}\left( (X,Y) \in A \times B \right)
\end{aligned}
$$
{{</katex>}}

Let the joint distribution of $(X,Y)$ be given by a **joint density** function $f_{XY}$, as shown below for the discrete, continuous, and mixed cases.

{{<br>}}

| $X$        | $Y$        | {{<katex>}} $\mathbb{P}(X \in A,\ Y \in B)$ {{</katex>}}                         |
| ---        | ---        | ---                                                                                |
| Discrete   | Discrete   | {{<katex>}} $\displaystyle = \sum_{x \in A} \sum_{y \in B} f_{XY}(x,y)$ {{</katex>}} |
| Continuous | Continuous | {{<katex>}} $\displaystyle = \int_A \int_B f_{XY}(x,y) \dy \dx$ {{</katex>}}         |
| Discrete   | Continuous | {{<katex>}} $\displaystyle = \sum_{x \in A} \int_B f_{XY}(x,y) \dy$ {{</katex>}}     |
| Continuous | Discrete   | {{<katex>}} $\displaystyle = \int_A \sum_{y \in B} f_{XY}(x,y) \dx$ {{</katex>}}     |

{{<br>}}

Taking $A = \lbrace x \rbrace$ and $B = \lbrace y \rbrace$ recovers the discrete pointwise form $$f_{XY}(x,y) = \mathbb{P}(X = x,\ Y = y).$$

{{<br>}}

The **marginal density** functions can be found in terms of the **joint density**. The marginal density $f_X$ is in terms of the marginal distribution $\mathbb{P}_X$

{{<katex>}}
$$
\begin{aligned}
\mathbb{P}_X(A) &= \left\{ \begin{array}{ll}
  \displaystyle \sum_{x \in A} f_X(x), & X \text{ disc.} \\[2em]
  \displaystyle \int_{A} f_X(x)\,dx, & X \text{ cont.}
\end{array} \right\} = \mathbb{P}(X \in A,\ Y \in T_Y) \\[3em]
&= \begin{cases}
  \displaystyle \sum_{x \in A} f_X(x) = \left\{ \begin{array}{ll}
    \displaystyle \sum_{x \in A} \sum_{y \in T_Y} f_{XY}(x,y), & Y \text{ disc.} \\[1.5em]
    \displaystyle \sum_{x \in A} \int_{T_Y} f_{XY}(x,y)\,dy, & Y \text{ cont.}
  \end{array} \right\}, & X \text{ disc.} \\[5em]
  \displaystyle \int_A f_X(x)\,dx = \left\{ \begin{array}{ll}
    \displaystyle \int_A \sum_{y \in T_Y} f_{XY}(x,y)\,dx, & Y \text{ disc.} \\[1.5em]
    \displaystyle \int_A \int_{T_Y} f_{XY}(x,y)\,dy\,dx, & Y \text{ cont.}
  \end{array} \right\}, & X \text{ cont.}
\end{cases}
\end{aligned}
$$
{{</katex>}}

Since this holds for every $A$, the outside $\sum$ or $\int$ can be dropped. Doing the same for $f_Y$ gives the following table:

{{<br>}}

| Case              | Marginal Density function                                                      |
| ---               | ---                                                                            |
| $Y$ is discrete   | {{<katex>}} $\displaystyle f_X(x) = \sum_{y \in T_Y} f_{XY}(x,y)$ {{</katex>}} |
| $X$ is discrete   | {{<katex>}} $\displaystyle f_Y(y) = \sum_{x \in T_X} f_{XY}(x,y)$ {{</katex>}} |
| $Y$ is continuous | {{<katex>}} $\displaystyle f_X(x) = \int_{T_Y} f_{XY}(x,y) \dy$   {{</katex>}} |
| $X$ is continuous | {{<katex>}} $\displaystyle f_Y(y) =\int_{T_X} f_{XY}(x,y) \dx$    {{</katex>}} |

{{<br>}}

## Two-variable LOTUS

[LOTUS]({{<ref "posts/probability-part-2/#law-of-the-unconscious-statistician">}}) extends to functions of two random variables. For any function $g(x,y)$, we integrate against the joint density:

{{<katex>}}
$$
\mathbb{E} \left[g(X,Y) \right] = \iint g(x,y) \, f_{XY}(x,y) \dy \dx
$$
{{</katex>}}


## Expected Value Linearity

Using two-variable LOTUS, we can prove that expected value is linear (shown for continuous $X$ and $Y$):

{{<katex>}}
$$
\begin{aligned}
\boxed{
\mathbb{E}[ aX + bY] }
        &= \iint ( ax + by ) \, f_{XY}(x,y) \dy \dx
\\[1em] &= a \iint  x \, f_{XY}(x,y) \dy \dx &&+ b \iint y \, f_{XY}(x,y) \dy \dx 
\\[1em] &= a \int x \left( \int f_{XY}(x,y) \dy \right) \dx &&+ b \int y \left( \int f_{XY}(x,y) \dx \right) \dy
\\[1em] &= a \int x \, f_X(x)  \dx &&+ b \int y \, f_{Y}(y) \dy
\\[1em] &= \boxed{ a \, \mathbb{E}[X]  + b \, \mathbb{E}[Y] }
\end{aligned}
$$
{{</katex>}}

This extends to any finite sum, for example:
$$
\mathbb{E} \left[ \sum_{i=1}^n a_i \thinspace X_i \right]
= \sum_{i=1}^n a_i \thinspace \mathbb{E}  [ X_i ] 
$$
 
## Independence

$X$ and $Y$ are **independent** if knowing the value of one tells you nothing about the other.

$$
\mathbb{P}(X \in A,\ Y \in B) = \mathbb{P}(X \in A) \thinspace \mathbb{P}(Y \in B).
$$

For their densities, if $X$ and $Y$ are independent, then for all $x, y$

$$
f_{XY}( x, y ) = f_X(x) \thinspace f_Y(y).
$$

### Expected Value of Independent Products

Using two-variable LOTUS, we can prove that, for independent $X$ and $Y$ and any functions $r$ and $s$, the expected value of the product is the product of the expected values (shown for continuous $X$ and $Y$):

{{<katex>}}
$$
\begin{aligned}
\boxed{ \mathbb{E} \left[ r(X) \, s(Y) \right] }
        &= \iint r(x) \, s(y) \, f_{XY}(x,y) \dy \dx
\\[1em] &= \iint r(x) \, s(y) \, f_X(x) \, f_Y(y) \dy \dx
\\[1em] &= \left( \int r(x) \, f_X(x) \dx \right) \left( \int s(y) \, f_Y(y) \dy \right)
\\[1em] &= \boxed{ \mathbb{E}[r(X)] \, \mathbb{E}[s(Y)] }
\end{aligned}
$$
{{</katex>}}

The simplest case, with $r(x) = x$ and $s(y) = y$, gives 
$$\mathbb{E}[XY] = \mathbb{E}[X] \thinspace \mathbb{E}[Y]$$

### IID

Now suppose that instead of $X$ and $Y$, we have a sequence $\mathbf{X}$ of $n$ independent random variables $X_i : S \to T$, each taking values in the same set $T$ with common density $g$.

$$
\mathbf{X} = (X_1, \dots, X_n)
$$

Then for all $(x_1, \dots, x_n) \in T^n$, the **joint density** $f_{\mathbf{X}}$ of $\mathbf{X}$ is

$$
f_{\mathbf{X}}(x_1, \dots, x_n) = \prod_{i=1}^n g(x_i).
$$

We say that $\mathbf{X}$ is a sequence of $n$ **independent, identically distributed** (**IID**) variables, or that $\mathbf{X}$ is a **random sample** of size $n$, where each $X_i$ is a sample draw from common density $g$ with observed value $x_i$.

## Law of Large Numbers

If we _sample from the distribution of $X$_, that is re-run the same experiment independently, we create an **IID** sequence of **random variables** $(X_1, X_2, \dots)$, each with the same distribution as $X$. The _sample mean_ $\overline{X}_n$ after $n$ runs is:

$$
\overline{X}_n = \frac{1}{n} \sum _{i=1}^n X_i
$$

$\overline{X}_n$ is itself a **random variable**, whose realized value is the average of the realized values of $X_1, \dots, X_n$.

{{<br>}}

The **law of large numbers** (LLN) informally states that as the number of samples increases, the _sample mean_ converges to the **expected value**.

{{<katex>}}
$$
\overline{X}_n 
\xrightarrow[n \to \infty]{}
\mathbb{E}_p[X]
$$
{{</katex>}}


## Monte Carlo Integration

It's time for the big boy, **Monte Carlo integration**!

{{<br>}}

Monte Carlo techniques use repeated random sampling, and are so named after the famous Casino de Monte-Carlo in Monaco. **Monte Carlo integration** is a clever technique that rewrites an integral as an **expected value**, and approximates it with a _sample mean_.

{{<katex>}}
$$
\hat{I}^{(n)}
=
\frac{1}{n}\sum_{i=1}^n\frac{f(X_i)}{p(X_i)}
\approx
\int f(x) \thinspace \dx
$$
{{</katex>}}

### Derivation

We want to estimate the __integral__ $I$ of a __function__ $f$:

$$
I = \int f(x) \thinspace \dx.
$$

Do we have anything in our toolbox that contains an __integral__ of a __function__?\
We do! By [**LOTUS**]({{<ref "posts/probability-part-2/#law-of-the-unconscious-statistician">}}), the **expected value** of a function $g(X)$ is:
$$
\mathbb{E}_p\left[g(X)\right] = \int g(x) \thinspace p(x) \thinspace \dx
$$

Let's set that **expected value** equal to $I$.

$$
\mathbb{E}_p\left[g(X)\right] = \int g(x) \thinspace p(x) \thinspace \dx = \int f(x) \thinspace \dx = I
$$

Now we have a relationship between $g$, $f$, and $p$:
$$
g(x) \thinspace p(x)=f(x).
$$

Solving for $g$, we can rewrite our **expected value** in terms of the function $f$ we're trying to integrate, and any **PDF** $p$ that can sample where $f$ is nonzero. We no longer need $g$.

$$
\mathbb{E}_p\left[\frac{f(X)}{p(X)}\right] = \int f(x) \thinspace \dx = I.
$$

Now the **LLN** informally tells us that the _sample mean_ converges to the **expected value**.

Define the single-sample **random variable**

$$
\hat{I}^{(1)} = \frac{f(X)}{p(X)} , \qquad
\mathbb{E}_p\left[\hat{I}^{(1)}\right]
= I.
$$

Then draw independent samples $(X_1, \dots, X_n)$ from $p$. Each sample gives an independent single-sample estimate:

$$
\hat{I}_i^{(1)} = \frac{f(X_i)}{p(X_i)}.
$$

Their _sample mean_ converges to $I$:

{{<katex>}}
$$
\begin{aligned}
\hat{I}^{(n)}
&= \frac{1}{n} \sum_{i=1}^n \hat{I}_i^{(1)}
&&\xrightarrow[n \to \infty]{}
\mathbb{E}_p\left[ \hat{I}^{(1)}\right] \\[1em]

&= \frac{1}{n} \sum_{i=1}^n \frac{f(X_i)}{p(X_i)}
&&\xrightarrow[n \to \infty]{}
I
\end{aligned}
$$
{{</katex>}}


This gives us the full definition of **Monte Carlo integration**

{{<katex>}}
$$
\hat{I}^{(n)}
=
\frac{1}{n}\sum_{i=1}^n\frac{f(X_i)}{p(X_i)}
\approx
\int f(x) \thinspace \dx
$$
{{</katex>}}

The estimator is also **unbiased**, that is its expected value is exactly $I$ for _any_ $n$. By linearity of expected value:

{{<katex>}}
$$
\begin{aligned}
\mathbb{E}_p\left[\hat{I}^{(n)}\right]
&= \frac{1}{n}\sum_{i=1}^n \mathbb{E}_p\left[\hat{I}_i^{(1)}\right]
\\[1em]&= \frac{1}{n}\sum_{i=1}^n I
\\[1em]&= I
\end{aligned}
$$
{{</katex>}}

### Example: Sum of a vector

Say we want to compute the sum $S$ of the numbers in a vector
$$
v=( 10, 13, 43, 74, 25 )
$$

$$
S = \sum_{k=1}^{5} v_k
$$

We could use a simple loop,

```cpp
#include <array>
#include <iostream>
#include <numeric>
int main()
{
    const std::array v { 10, 13, 43, 74, 25 };
    const int S { std::accumulate( v.begin(), v.end(), 0 ) };
    std::cout << "S = " << S << '\n';
}
```

```txt
S = 165
```

but that's _stupid_. We want to do this with **Monte Carlo integration**, with a million samples.

{{<br>}}

The Monte Carlo estimator also works for finite sums.

{{<katex>}}
$$
\hat{S}^{(n)}
=
\frac{1}{n}\sum_{i=1}^n\frac{v_{X_i}}{p(X_i)} \approx \sum_{k=1}^5 v_k
$$
{{</katex>}}

The **random variable** $X$ is uniform over $(1, 2, 3, 4, 5)$, so its distribution is
$$
p(X_i)=\frac{1}{5}.
$$

Here, $v_{X_i}$ is a random element of the vector $v$, selected using the random sample index $X_i$.  Thus our estimator becomes:
{{<katex>}}
$$
\begin{aligned}
\hat{S}^{(n)}
&=
\frac{1}{n}\sum_{i=1}^n\frac{v_{X_i}}{ ( \frac{1}{5} )} \\[2em]
&=\frac{5}{n}\sum_{i=1}^n v_{X_i}.
\end{aligned}
$$
{{</katex>}}

Then our code becomes 
```cpp
#include <array>
#include <iostream>
#include <numeric>
#include <random>
#include <span>

float EstimateSum( std::span< const int > v, const int n = 1000000 )
{
   std::default_random_engine rng{ 0 };
   std::uniform_int_distribution< int > X{ 0, ( int )v.size() - 1 };

   int result{};
   for( int i{}; i < n; ++i )
      result += v[ X( rng ) ];
      
   return ( 5.0f / n ) * result;
}

int main()
{
    const std::array v { 10, 13, 43, 74, 25 };
    const float S { EstimateSum( v ) };
    std::cout << "S is approximately equal to " << S << '\n';
}
```

```txt
S is approximately equal to 164.873
```

### Example: $\int_0^\pi \sin(x) \thinspace \mathrm{d}x$

Let's find an _estimator_ $\hat{I}^{(n)}$ for the integral

$$
\hat{I}^{(n)} \approx \int_0^\pi \sin(x) \thinspace \dx
$$

According to **Monte Carlo integration**, we can estimate an integral by averaging the values $\dfrac{f(X_i)}{p(X_i)}$.
{{<katex>}}
$$
\hat{I}^{(n)}
=
\frac{1}{n}\sum_{i=1}^n\frac{f(X_i)}{p(X_i)}
\approx
\int f(x) \thinspace \dx
$$
{{</katex>}}

We already have $f(x) = \sin(x)$, the function we want to integrate. We need to draw samples $X_i$ from a **random variable** $X$ with an appropriate **PDF** $p$. We'll let $X$ be uniformly distributed on the integration bounds $[0, \pi]$, so its **PDF** is
$$
p(x) = \frac{1}{ \pi }.
$$

Samples $X_i$ are easy to generate: draw a uniform random number from $0$ to $\pi$.

The _estimator_ is thus:

{{<katex>}}
$$
\begin{aligned}
\hat{I}^{(n)}
&= \frac{1}{n}\sum_{i=1}^n\frac{f(X_i)}{p(X_i)} \\[1em]
&= \frac{1}{n} \sum _{i=1}^n \frac{ \left( \sin(X_i) \right) }{ \left( \dfrac{1}{\pi} \right) }\\[1em]
&= \frac{\pi}{n} \sum _{i=1}^n \sin(X_i)
\end{aligned}
$$
{{</katex>}}

The intuition is that, because $p$ is uniform, our _estimator_ approximates the area under the curve as the width of the interval times the average height of the function.

{{<katex>}}
$$
\hat{I}^{(n)}
=
\underbrace{\pi}_{\text{width}}
\cdot
\underbrace{\frac{1}{n}\sum_{i=1}^n\sin(X_i)}_{\text{average height}}
$$
{{</katex>}}


```cpp
#include <cmath>
#include <iostream>
#include <numbers>
#include <random>

float EstimateIntegral( const int n = 1000000 )
{
   std::default_random_engine rng{ 0 };
   std::uniform_real_distribution< float > X{ 0, std::numbers::pi_v< float > };

   float result{};
   for( int i{}; i < n; ++i)
      result += std::sin( X( rng ) );

   return ( std::numbers::pi_v<float> / n ) * result;
}

int main()
{
   std::cout << "Integral estimate: " << EstimateIntegral() << std::endl;
}
```

```txt
Integral estimate: 2.00179
```

### Variance of the Monte Carlo Estimator

Currently, only **Monte Carlo** integration is capable of solving the general rendering equation. However, due to its random nature, **variance** shows up as noise in the rendered image. Reducing variance improves image quality. So first we need a way to measure the variance of a Monte Carlo estimator.

Plugging in our unbiased estimator 

{{<katex>}}
$$
\hat{I}^{(n)}
=
\frac{1}{n}\sum_{i=1}^n Y_i, \quad \text{ where } Y_i=\dfrac{f(X_i)}{p(X_i)} 
$$
{{</katex>}}

 into the equation of variance,

$$
\mathbb{V}[Z] = \mathbb{E}[Z^2] - \mathbb{E}[Z]^2
$$

 we get

{{<katex>}}
$$
\begin{aligned}
\boxed{
\mathbb{V} \left[ \hat{I}^{(n)} \right] }
&= \mathbb{E} \left[ \left(\hat{I}^{(n)} \right)^2 \right]
 - \mathbb{E} \left[ \hat{I}^{(n)} \right]^2
\\[1em] &= \mathbb{E} \left[ \left(\hat{I}^{(n)} \right)^2 \right] - I^2
\\[1em] &= \mathbb{E} \left[ \left( \frac{1}{n}\sum_{i=1}^n Y_i \right)^2 \right] - I^2
\\[1em] &= \mathbb{E} \left[ \frac{1}{n^2}\sum_{i=1}^n \sum_{j=1}^n Y_i Y_j \right] - I^2
\\[1em] &=  \frac{1}{n^2}\sum_{i=1}^n \sum_{j=1}^n \mathbb{E} \left[ Y_i Y_j \right] - I^2
\\[1em] &=  \frac{1}{n^2} \left( \sum_{i=1}^n \mathbb{E}[ Y_i^2 ] + \sum_{i \neq j}  \mathbb{E} [ Y_i ] \mathbb{E}[Y_j ] \right) - I^2
\\[1em] &=  \frac{1}{n^2} \left( n \, \mathbb{E}[ Y_1^2 ] + \sum_{i \neq j}  I^2 \right) - I^2
\\[1em] &=  \frac{1}{n^2} \left( n \, \mathbb{E}[ Y_1^2 ] + n(n-1)  I^2 \right) - I^2
\\[1em] &=  \frac{1}{n} \, \mathbb{E}[ Y_1^2 ] + \frac{n-1}{n}I^2 - I^2
\\[1em] &=  \frac{1}{n} \, \mathbb{E}[ Y_1^2 ] + \left( \frac{n-1}{n} - 1 \right) I^2
\\[1em] &=  \frac{1}{n} \, \mathbb{E}[ Y_1^2 ] - \frac{1}{n} \, I^2
\\[1em] &=  \frac{1}{n}  \left( \mathbb{E}[ Y_1^2 ] - I^2 \right)
\\[1em] &= \boxed{ \frac{1}{n}  \mathbb{V}[Y_1] }
\end{aligned}
$$
{{</katex>}}

The estimator's variance $\sigma^2$ shrinks as $\dfrac{1}{n}$, so the standard deviation $\sigma$ shrinks as $\dfrac{1}{\sqrt{n}}$.

Halving the noise takes 4 times as many samples.
 
## Conditional Expected Value

Okay, going back to the joint random variable $(X,Y)$ again.

Suppose we observe $X=x_0$.

{{<br>}}

The **conditional probability density function** of $Y$ given $X=x_0$ is defined

$$
f_{Y \mid X}( y \mid x_0) = \frac{ f_{XY}(x_0,y) }{ f_X(x_0)}
$$

The **conditional expected value of $Y$ given $X=x_0$** is a single number: the average of $Y$ over the outcomes where $X=x_0$. It is defined as

{{<katex>}}
$$
\mathbb{E}_{f_{Y \mid X}}[ Y \mid x_0 ] =
\begin{cases}
\displaystyle \sum_{y \in T_Y} y \, f_{Y \mid X}( y \mid x_0 ), & \text{if } Y \text{ is discrete} \\[2em]
\displaystyle \int_{T_Y} y \, f_{Y \mid X}( y \mid x_0 ) \dy,   & \text{if } Y \text{ is continuous}
\end{cases}
$$
{{</katex>}}

Treating $x$ as a variable instead of a fixed value gives a function of $x$, called the **regression function** of $Y$ based on $X$
{{<katex>}}
$$
\begin{aligned}
v(x) &= \mathbb{E}_{f_{Y \mid X}}[ Y \mid x ] \\
&= \mathbb{E}[ Y \mid X=x ]
\end{aligned}
$$
{{</katex>}}

And if we plug $X$ into the regression function, we get a random variable $v(X)$, called the **conditional expected value of $Y$ given $X$**, denoted $\mathbb{E}[ Y \mid X ]$.

{{<katex>}}
$$
v(X) = \mathbb{E}[ Y \mid X ] =
\begin{cases}
\displaystyle \sum_{y \in T_Y} y \, f_{Y \mid X}( y \mid X ),  & \text{if } Y \text{ is discrete} \\[2em]
\displaystyle \int_{T_Y} y \, f_{Y \mid X}( y \mid X ) \dy,    & \text{if } Y \text{ is continuous}
\end{cases}
$$
{{</katex>}}


### Fundamental Property

$\mathbb{E}[ Y \mid X ]$ has the following fundamental property:

{{<br>}}

For every function $r : T_X \to \mathbb{R}$,

{{<katex>}}
$$
\begin{aligned}
\boxed{\mathbb{E}_{f_X}\left[ r(X) \, \mathbb{E}[ Y \mid X ] \right]}
&= \int_{T_X} r(x) \, \mathbb{E}[ Y \mid X =x ] \, f_X(x) \, \dx \\
&= \int_{T_X} r(x) \left( \int_{T_Y} y \, f_{Y \mid X}(y \mid x) \, \dy \right) f_X(x) \, \dx \\
&= \int_{T_X} r(x) \int_{T_Y} y \, \left( \frac{ f_{XY}(x, y) }{ f_X(x) } \right) \dy \, f_X(x) \, \dx \\
&= \int_{T_X} \int_{T_Y} r(x) \, y \, f_{XY}(x, y) \, \dy \, \dx \\
&= \boxed{\mathbb{E}_{f_{XY}}\left[ r(X) \, Y \right]}
\end{aligned}
$$
{{</katex>}}

(note: the above assumes continuous $X$ and $Y$)

Setting $r(X)=1$ gives the **Law of Total Expectation**

{{<katex>}}
$$
\begin{aligned}
\mathbb{E}_{f_X}\left[ \mathbb{E}[ Y \mid X ] \right] &= \mathbb{E}_{f_{XY}}\left[  Y \right]
                                                    \\ &= \mathbb{E}_{f_Y}\left[  Y \right]
\end{aligned}
$$
{{</katex>}}

## Homework

### Question 1
{{<indent-open>}}
Prove $\mathbb{V}[aX] = a^2\thinspace\mathbb{V}[X]$.
{{<details-open "Answer">}}

Starting with the variance equation

$$
\mathbb{V}[X] = \mathbb{E}[X^2] - \mathbb{E}[X]^2,
$$

plug in $aX$ for $X$ and use linearity to pull out the constants

{{<katex>}}
$$
\begin{aligned}
\mathbb{V}[aX] &= \mathbb{E}[(aX)^2] -  \mathbb{E}[aX]^2
            \\ &= a^2(\mathbb{E}[X^2]) - a^2(\mathbb{E}[X]^2)
            \\ &= a^2(\mathbb{E}[X^2] - \mathbb{E}[X]^2)
            \\ &= a^2\mathbb{V}[X].
\end{aligned}
$$
{{</katex>}}
{{<details-close>}}
{{<indent-close>}}

### Question 2
{{<indent-open>}}
Prove $\mathbb{V}[X+Y] = \mathbb{V}[X] + \mathbb{V}[Y]$ for independent $X, Y$.

{{<details-open "Answer">}}

{{<katex>}}
$$
\begin{aligned}
\mathbb{V}[X+Y] &= \mathbb{E} \left[(X+Y)^2\right] - \mathbb{E}[X+Y]^2
             \\ &= \mathbb{E} [X^2 + 2 XY + Y^2] - \left(\mathbb{E}[X] + \mathbb{E}[Y]\right)^2
             \\ &= \mathbb{E} [X^2] + 2\,\mathbb{E}[XY] + \mathbb{E}[Y^2]
             \\ &\quad - \mathbb{E}[X]^2 - 2\,\mathbb{E}[X]\,\mathbb{E}[Y] - \mathbb{E}[Y]^2
             \\ &= \mathbb{V} [X] + \mathbb{V} [Y] + 2\left( \mathbb{E}[XY] - \mathbb{E}[X]\,\mathbb{E}[Y] \right)
             \\ &= \mathbb{V} [X] + \mathbb{V} [Y]
\end{aligned}
$$
{{</katex>}}

The last step uses independence: $\mathbb{E}[XY] = \mathbb{E}[X] \thinspace \mathbb{E}[Y]$.

{{<details-close>}}
{{<indent-close>}}

### Question 3
{{<indent-open>}}
Let $\hat{I}^{(n)}=\dfrac{1}{n} \sum_{i=1}^n Y_i$ as before.

Using your answers to Questions 1 and 2, show that $\mathbb{V}[\hat{I}^{(n)}] = \dfrac{1}{n}\mathbb{V}[Y_1]$, without ever writing $\mathbb{E}$.

{{<details-open "Answer">}}

{{<katex>}}
$$
\begin{aligned}
\mathbb{V}\left[\hat{I}^{(n)}\right] &= \mathbb{V}\left[ \frac{1}{n} \sum_{i=1}^n Y_i \right]
                             \\[1em] &= \frac{1}{n^2}\,\mathbb{V}\left[  \sum_{i=1}^n Y_i \right]
                             \\[1em] &= \frac{1}{n^2} \sum_{i=1}^n \mathbb{V}[Y_i]
                             \\[1em] &= \frac{1}{n^2} \left( n \, \mathbb{V}[Y_1] \right)
                             \\[1em] &= \frac{1}{n}  \mathbb{V}[  Y_1 ] 
\end{aligned}
$$
{{</katex>}}
{{<details-close>}}
{{<indent-close>}}

### Question 4
{{<indent-open>}}
Suppose we wanted to estimate $\int_0^1 x^2\dx$ with Monte Carlo, and we're deciding to use either $p(x) = 1$ or $q(x) = 2x$ for the density.

Find $\mathbb{V}[Y_1]$ for each. Which density is better, and by what factor?

{{<details-open "Answer">}}

{{<katex>}}
$$
\begin{aligned}
\mathbb{V}_{p}[Y_1] &= \mathbb{E}_p\left[ Y_1 ^2 \right] - \mathbb{E}_p\left[ Y_1 \right]^2 
            \\[1em] &= \mathbb{E}_p\left[\frac{f(X_1)^2}{p(X_1)^2}\right] - I^2
            \\[1em] &= \int_0^1 \frac{f(x)^2}{p(x)^2} \, p(x) \dx  - \left(\frac{1}{3}\right)^2
            \\[1em] &= \int_0^1 \frac{f(x)^2}{p(x)}  \dx  - \frac{1}{9}
            \\[1em] &= \int_0^1 \frac{( x^2 )^2}{1} \dx  - \frac{1}{9}
            \\[1em] &= \left[ \frac{x^5}{5}  \right]_0^1   - \frac{1}{9}
            \\[1em] &= \frac{1}{5}   - \frac{1}{9}
            \\[1em] &= \frac{4}{45}
\end{aligned}
$$
{{</katex>}}

{{<katex>}}
$$
\begin{aligned}
\mathbb{V}_{q}[Y_1] &= \mathbb{E}_q\left[ Y_1 ^2 \right] - \mathbb{E}_q\left[ Y_1 \right]^2 
            \\[1em] &= \mathbb{E}_q\left[\frac{f(X_1)^2}{q(X_1)^2}\right] - I^2
            \\[1em] &= \int_0^1 \frac{f(x)^2}{q(x)^2} \, q(x) \dx  - \left(\frac{1}{3}\right)^2
            \\[1em] &= \int_0^1 \frac{f(x)^2}{q(x)}  \dx  - \frac{1}{9}
            \\[1em] &= \int_0^1 \frac{( x^2 )^2}{2x} \dx  - \frac{1}{9}
            \\[1em] &= \int_0^1 \frac{ x^3 }{2} \dx  - \frac{1}{9}
            \\[1em] &= \left[ \frac{x^4}{8}  \right]_0^1   - \frac{1}{9}
            \\[1em] &= \frac{1}{8}   - \frac{1}{9}
            \\[1em] &= \frac{1}{72}
\end{aligned}
$$
{{</katex>}}

$q(x)=2x$ is the better density.
The estimator's variance is $\dfrac{\mathbb{V}_p[Y_1]}{\mathbb{V}_q[Y_1]} = 6.4$ times lower than that of $p(x)=1$.
In other words, $100$ samples from $q$ are as good as $640$ samples from $p$.

{{<details-close>}}
{{<indent-close>}}

### Question 5
{{<indent-open>}}
You draw one sample and reuse it $n$ times, so $X_1 = X_2 = \dots = X_n$.
Is the estimator still unbiased?
What's its variance?

{{<details-open "Answer">}}

Our new estimator is the same as the 1-sample estimator
$$
\frac{1}{n} \sum_{i=1}^n \frac{f(X_1)}{p(X_1)} = \frac{f(X_1)}{p(X_1)} = \hat{I}^{(1)}
$$

So although it's unbiased, its variance is $\mathbb{V}[Y_1]$ instead of $\dfrac{1}{n}\mathbb{V}[Y_1]$, and increasing $n$ doesn't help.

{{<details-close>}}
{{<indent-close>}}

### Question 6
{{<indent-open>}}

Which $p$ would make the variance zero when estimating $\int_0^1  x^2 \dx$?

{{<details-open "Answer">}}

Starting with the variance of the Monte Carlo estimator
$$
\mathbb{V}\left[ \hat{I}^{(n)} \right] = \frac{1}{n}\mathbb{V}[Y_1]
$$
Setting it to $0$ gives

{{<katex>}}
$$
\begin{aligned}
0 &= \frac{1}{n}\mathbb{V}[Y_1]
\\[1em] &= \mathbb{V}[Y_1]
\\[1em] &= \mathbb{E}\left[\left(Y_1 - \mathbb{E}[Y_1] \right)^2\right]
\\[1em] &= (Y_1 - \mathbb{E}[Y_1] )^2
\\[1em] &= Y_1 - \mathbb{E}[Y_1]
\\[1em] &= \frac{f(x)}{p(x)} - \mathbb{E}[Y_1]
\end{aligned}
$$
{{</katex>}}

Since our estimator is unbiased,
$$
\mathbb{E}\left[\hat{I}^{(n)}\right] = \mathbb{E}\left[\hat{I}^{(1)}\right] = \mathbb{E}\left[Y_1\right] = I = \int_0^1 x^2 \dx,
$$
so solving for $p(x)$ gives

{{<katex>}}
$$
\begin{aligned}
p(x) &= \frac{f(x)}{\mathbb{E}[Y_1]}
\\[1em]&= \frac{x^2}{ \int_0^1 x^2 \dx }
\\[2em]&= \frac{x^2}{ \left[ \dfrac{x^3}{3}\right]_0^1 }
\\[3em]&= 3x^2.
\end{aligned}
$$
{{</katex>}}

Plugging $p$ back into our estimator, we have

{{<katex>}}
$$
\begin{aligned}
\frac{1}{n} \sum_{i=1}^n \frac{X_i^2}{3X_i^2} &= \frac{1}{n} \sum_{i=1}^n \frac{1}{3}
\\[1em] &= \frac{1}{3}
\\[1em] &= I.
\end{aligned}
$$
{{</katex>}}

Of course, this is impractical: normalizing $p$ requires the very integral it's used to estimate.

{{<details-close>}}
{{<indent-close>}}


## Coming up next

Next, <!-- In [Part IV]({{<ref "posts/probability-part-4">}}) --> we will look at sampling using the **inversion method**, **importance sampling**, and **importance resampling**.

## Sources

- [Joint Distributions - Kyle Siegrist, LibreTexts](https://stats.libretexts.org/Bookshelves/Probability_Theory/Probability_Mathematical_Statistics_and_Stochastic_Processes_(Siegrist)/03:_Distributions/3.04:_Joint_Distributions)

- [Conditional Expected Value - Kyle Siegrist, LibreTexts](https://stats.libretexts.org/Bookshelves/Probability_Theory/Probability_Mathematical_Statistics_and_Stochastic_Processes_(Siegrist)/04:_Expected_Value/4.07:_Conditional_Expected_Value)