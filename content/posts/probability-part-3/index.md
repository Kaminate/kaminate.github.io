---
title: "Probability Part III"
date: 2026-10-14
draft: false
---

- [Probability Part I]({{< ref "posts/probability-part-1" >}})
- [Probability Part II]({{< ref "posts/probability-part-2" >}})
- [Probability Part III]({{< ref "posts/probability-part-3" >}}) $\leftarrow$ you are here
- [Probability Part IV]({{< ref "posts/probability-part-4" >}})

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

In [Part I]({{< ref "posts/probability-part-1" >}}), and [Part II]({{< ref "posts/probability-part-2" >}}), we covered the basics of probability, leading up to **random variables** and their use in **Monte Carlo integration**. In this post, we'll explore tuples of random variables, called **joint random variables**, and their distributions.

## Joint Random Variable

A random experiment is modeled by a probability space $(S, \mathcal{S}, \mathbb{P})$, where:
- $S$ - [Set of outcomes]({{< ref "posts/probability-part-1/#set-of-outcomes" >}})
- $\mathcal{S}$ - [Event space]({{< ref "posts/probability-part-1/#event-space" >}})
- $\mathbb{P}$ - [Probability measure]({{< ref "posts/probability-part-1/#probability-measure" >}}) $\mathbb{P} : \mathcal{S} \to [0,1]$, which assigns probabilities to events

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
> The [_preimage_ **event**]({{< ref "posts/probability-part-1/#preimage-event" >}}) of $A$ under $X$ is
> $$\lbrace X \in A \rbrace = X^{-1}(A) = \lbrace s \in S : X(s) \in A \rbrace \in \mathcal{S}.$$
>
> {{<br>}}
>
> The [probability distribution]({{< ref "posts/probability-part-1/#probability-distribution" >}}) $\mathbb{P}_X$ of $X$ assigns $A$ the probability of that event
> $$\mathbb{P}_X(A) = \mathbb{P}(X \in A) = \mathbb{P}\left(X^{-1}(A)\right).$$
>
> {{<br>}}
>
> As shorthand (see [notation examples]({{< ref "posts/probability-part-1/#notation-examples" >}})), for a single value we write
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

 
## Independence

If $X$ and $Y$ are independent, then for all $x, y$

$$
f_{XY}( x, y ) = f_X(x) \thinspace f_Y(y).
$$

Now suppose that instead of $X$ and $Y$, we have a sequence $\mathbf{X}$ of $n$ independent random variables $X_i : S \to T$, each taking values in the same set $T$ with common density $g$.

$$
\mathbf{X} = (X_1, \dots, X_n)
$$

Then for all $(x_1, \dots, x_n) \in T^n$, the **joint density** $f_{\mathbf{X}}$ of $\mathbf{X}$ is

$$
f_{\mathbf{X}}(x_1, \dots, x_n) = \prod_{i=1}^n g(x_i).
$$

We say that $\mathbf{X}$ is a sequence of $n$ **independent, identically distributed** (**IID**) variables, or that $\mathbf{X}$ is a **random sample** of size $n$, where each $X_i$ is a sample draw from common density $g$ with observed value $x_i$.

## Conditional Expected Value

Okay, going back to the joint random variable $(X,Y)$ again.

Suppose we observe $X=x_0$.

{{<br>}}

The **conditional probability density function** of $Y$ given $X=x_0$ is defined

$$
f_Y( y \mid x_0) = \frac{ f_{XY}(x_0,y) }{ f_X(x_0)}
$$

The **conditional expected value of $Y$ given $X=x_0$** is a single number: the average of $Y$ over the outcomes where $X=x_0$. It is defined as

{{<katex>}}
$$
\mathbb{E}( Y \mid X=x_0) =
\begin{cases}
\displaystyle \sum_{y \in T_Y} y \, f_Y( y \mid x_0 ), & \text{if } Y \text{ is discrete} \\[2em]
\displaystyle \int_{T_Y} y \, f_Y( y \mid x_0 ) \dy,   & \text{if } Y \text{ is continuous}
\end{cases}
$$
{{</katex>}}

Doing this for every possible value $x$ gives a function of $x$, called the **regression function** of $Y$ based on $X$
$$
v(x) = \mathbb{E}(Y \mid X=x)
$$

And if we plug $X$ into the regression function, we get a random variable $v(X)$, called the **conditional expected value of $Y$ given $X$**, denoted $\mathbb{E}(Y \mid X)$.

{{<katex>}}
$$
v(X) = \mathbb{E}(Y \mid X) =
\begin{cases}
\displaystyle \sum_{y \in T_Y} y \, f_Y( y \mid X ),  & \text{if } Y \text{ is discrete} \\[2em]
\displaystyle \int_{T_Y} y \, f_Y( y \mid X ) \dy,    & \text{if } Y \text{ is continuous}
\end{cases}
$$
{{</katex>}}


## Fundamental Property

$\mathbb{E}(Y \mid X)$ has the following fundamental property:

{{<br>}}

For every function $r : T_X \to \mathbb{R}$,

{{<katex>}}
$$
\begin{aligned}
\boxed{\mathbb{E}_{f_X}\left[ r(X) \, \mathbb{E}(Y \mid X) \right]}
&= \int_{T_X} r(x) \, \mathbb{E}(Y \mid X = x) \, f_X(x) \, \dx \\
&= \int_{T_X} r(x) \left( \int_{T_Y} y \, f_Y(y \mid x) \, \dy \right) f_X(x) \, \dx \\
&= \int_{T_X} \int_{T_Y} r(x) \, y \, f_{XY}(x, y) \, \dy \, \dx \\
&= \boxed{\mathbb{E}\left[ r(X) \, Y \right]}
\end{aligned}
$$
{{</katex>}}

<!--

^ for the above, i should probably note that
we're using the Y is continuous case and
i should maybe replace the final line
  &= \boxed{\mathbb{E}\left[ r(X) \, Y \right]}
  with 
  &= \boxed{\mathbb{E}_{f_{XY}}\left[ r(X) \, Y \right]}

actually that said, how does line 2 become 3?

  does it use The **conditional probability density function** of $Y$ given $X=x_0$ is defined

    $$
    f_Y( y \mid x_0) = \frac{ f_{XY}(x_0,y) }{ f_X(x_0)}
    $$
  
  and the f_x(x) cancels?


-->

## Coming up next

In [Part IV]({{< ref "posts/probability-part-4" >}}) we will look at sampling using the **inversion method**, **importance sampling**, and **importance resampling**.

## Sources

- [Joint Distributions - Kyle Siegrist, LibreTexts](https://stats.libretexts.org/Bookshelves/Probability_Theory/Probability_Mathematical_Statistics_and_Stochastic_Processes_(Siegrist)/03:_Distributions/3.04:_Joint_Distributions)

- [Conditional Expected Value - Kyle Siegrist, LibreTexts](https://stats.libretexts.org/Bookshelves/Probability_Theory/Probability_Mathematical_Statistics_and_Stochastic_Processes_(Siegrist)/04:_Expected_Value/4.07:_Conditional_Expected_Value)