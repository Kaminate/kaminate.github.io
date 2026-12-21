---
title: "Probability Part II"
date: 2026-10-11
draft: false
---

- [Probability Part I]({{< ref "posts/probability-part-1" >}})
- [Probability Part II]({{< ref "posts/probability-part-2" >}}) $\leftarrow$ you are here
- [Probability Part III]({{< ref "posts/probability-part-3" >}})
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

Last time, in [Part I]({{< ref "posts/probability-part-1" >}}), we covered the basic concepts leading up to **random variables** and their distributions. In this post, we will look at the **expected value** and **variance** of a **random variable**, and the **law of the unconscious statistician**. Along the way, we'll introduce the following terms:

{{<br>}}

| Term                                         | Notation                        |
| ---                                          | :---:                           |
| Expected Value of $X$ under distribution $p$ | $\mathbb{E}_p[X]$               |
| Variance of $X$ under distribution $p$       | $\mathbb{V}_p[X]$               |

## Expected Value

The **expected value** $\mathbb{E}_p[X]$ of a **random variable** $X$ with distribution $p$ is the probability-weighted average of its possible values. Intuitively, it represents the average value we would observe over many _independent_ repetitions of the same experiment.

{{<br>}}

For a discrete **random variable**: 

{{<katex>}}
$$
\mathbb{E}_p[X] = \sum_x x \,  p(x)
$$
{{</katex>}}

The sum is taken over all possible values $x$ of $X$. Here, $p(x)$ is the **probability mass function** (PMF) $p_X(x)$, the probability that $X=x$.

{{<br>}}

For a continuous **random variable**:


{{<katex>}}
$$
\mathbb{E}_p[X] = \int x \,  p(x) \, \dx
$$
{{</katex>}}

The integral is taken over all possible values $x$ of $X$. Here, $p(x)$ is the **probability density function** (PDF) $f_X(x)$, the probability density at $x$.

{{<br>}}

---

Note: The **expected value** of a constant $c\in\mathbb{R}$ is the constant itself. \
The constant $c$ can be thought of as a discrete **random variable** that takes the value $c$ with probability $1$.
$$
\mathbb{E}[c]=c
$$

---

{{<br>}}

The **expected value** of $X$ is also called the _mean_ of the distribution of $X$ and is frequently denoted $\mu$. In physics, the mean is the center of mass, the balance point.

![](mean_discrete.png)
![](mean_continuous.png)

### Moment

The **moment** of $X$ about $a \in \mathbb{R}$ of order $n \in \mathbb{N}$ is defined as
$$
\mathbb{E}\big[ (X-a)^n \big]
$$

|                                                                        |                                   |
| ---                                                                    | ---                               |
| **Moments** about $0$ are referred to as _moments_, or _raw moments_.  | $ \mathbb{E}[ X^n ]$              |
| **Moments** about $\mu = \mathbb{E}[X]$ are referred to as _central moments_.          | $\mathbb{E}\big[ (X-\mu)^n \big]$ |

{{<br>}}

Note that the _first central moment_ is always $0$, as

{{<katex>}}
$$
\begin{aligned}
\mathbb{E}\big[(X-\mu)^1\big] &= \mathbb{E}[X] - \mathbb{E}[\mu] \\
                              &= \mathbb{E}[X] - \mu             \\
                              &= 0
\end{aligned}
$$
{{</katex>}}

We will revisit **moments** when we discuss **variance**.

### Example: Fair Die

Let's get the **expected value** of a fair die roll.

{{<br>}}

First, let $S=T=\lbrace 1,2,3,4,5,6 \rbrace$ and define our **random variable** $X : S \to T$ as an identity mapping. The measurement $X(s) = s $ is simply the number rolled.

{{<br>}}

Since the die is fair, the **PMF** $p(x) = \dfrac{1}{6}$ for each possible value of $x$. The **expected value** is:

{{<katex>}}
$$
\begin{aligned}
\mathbb{E}_p[X] &= \sum_x x \,  p(x)                   \\[1em]
                &= ( 1 )( \frac{1}{6} ) + 
                   ( 2 )( \frac{1}{6} ) + 
                   ( 3 )( \frac{1}{6} ) + 
                   ( 4 )( \frac{1}{6} ) + 
                   ( 5 )( \frac{1}{6} ) + 
                   ( 6 )( \frac{1}{6} )                \\[1em]
                &= \frac{ 1 + 2 + 3 + 4 + 5 + 6 }{ 6 } \\[1em]
                &= \frac{ 21 }{ 6 }                     \\[1em]
                &= 3.5
\end{aligned}
$$
{{</katex>}}

Although we can't actually roll the value $3.5$, it represents the average value we would approach over many independent rolls.

### Example: Weighted Die

Now let's say we're gambling for money, and higher rolls win.  To give ourselves a little bit of an unfair advantage, we bring out a weighted die where the probability of rolling a $6$ is twice as likely as rolling any of the other numbers.

{{<katex>}}
$$
p(x) = \begin{cases}
            \dfrac{1}{7}, \, x \in \lbrace 1, 2, 3, 4, 5 \rbrace \\[2em]
            \dfrac{2}{7}, \, x = 6 
          \end{cases}
$$
{{</katex>}}

The **expected value** is then:
{{<katex>}}
$$
\begin{aligned}
\mathbb{E}_p[X] &= \sum_x x \,  p(x)                     \\[1em]
                &= ( 1 )( \frac{1}{7} ) + 
                   ( 2 )( \frac{1}{7} ) + 
                   ( 3 )( \frac{1}{7} ) + 
                   ( 4 )( \frac{1}{7} ) + 
                   ( 5 )( \frac{1}{7} ) + 
                   ( 6 )( \frac{2}{7} )                  \\[1em]
                &= \frac{ 1 + 2 + 3 + 4 + 5 + 2(6)}{ 7 } \\[1em]
                &\approx 3.86
\end{aligned}
$$
{{</katex>}}

So our weighted die has an **expected value** of approximately $3.86$, a little higher than the fair die's **expected value** of $3.5$.


### Example: Dart throw

Now let's look at the **expected value** of a continuous **random variable**. We're going to reuse the [dart throwing experiment]({{< ref "posts/probability-part-1/#continuous-random-variable" >}}) from part 1, where a dart lands uniformly over the area of a circular target of radius $R$. The **random variable** $X$ measures the distance from the bullseye, and we've already derived the PDF $p(r)$ as:

{{<katex>}}
$$
p(r) = \begin{cases}
            \dfrac{2r}{R^2}, \quad 0 < r < R \\[1em]
            0, \quad \text{otherwise}
          \end{cases}
$$
{{</katex>}}

The **expected value** $\mathbb{E}_p[X]$ is calculated as follows:

{{<katex>}}
$$
\begin{aligned}
\mathbb{E}_p[X] &= \int _0^R r \,  p(r) \, \dr                      \\[1em]
                &= \int _0^R r \,  ( \frac{2r}{R^2} )  \, \dr       \\[1em]
                &= \frac{2}{R^2} \int _0^R r^2  \, \dr              \\[1em]
                &= \frac{2}{R^2} \left[ \frac{r^3}{3} \right] _0^R  \\[1em]
                &= \frac{2}{R^2} ( \frac{R^3}{3} )                  \\[1em]
                &= \frac{2}{3} R
\end{aligned}
$$
{{</katex>}}

So on average, we would expect the dart to land two-thirds of the way from the center to the edge.

## Law of the Unconscious Statistician

The **law of the unconscious statistician** (LOTUS) is a theorem for finding the **expected value** of a _function_ $g$ of a **random variable** $X$.  It is so named because people often use it without consciously realizing that it requires a theorem.


{{<br>}}

Applying $g$ to $X$ produces another **random variable** $g(X)$, which has its own **probability distribution**. However, the distribution of $g(X)$ is not needed: **LOTUS** shows us that the **expected value** $\mathbb{E}[g(X)]$ can be computed using only the distribution of $X$.

{{<br>}}

The discrete case with **PMF** $p_X$ is:

{{<katex>}}
$$
\mathbb{E}_{p_X}[g(X)] = \sum_x g(x) \, p_X(x)
$$
{{</katex>}}

And the continuous case with **PDF** $f_X$ is:

{{<katex>}}
$$
\mathbb{E}_{f_X}[g(X)] = \int g(x) \, f_X(x) \, \dx
$$
{{</katex>}}


## Variance

**Variance** measures how widely a **random variable** can deviate from its **expected value**, and is defined as the _second central moment_ of $X$, where $\mu = \mathbb{E} [  X ]$:

{{<katex>}}
$$
\begin{aligned}
\mathbb{V}[X]
&= \mathbb{E}\left[(X-\mu)^2\right] \\
&= \mathbb{E}\left[X^2-2\mu X+\mu^2\right] \\
&= \mathbb{E}[X^2]- \mathbb{E}[2\mu X]+ \mathbb{E}[ \mu^2 ] \\
&= \mathbb{E}[X^2]-2\mu^2 + \mu^2 \\
&= \mathbb{E}[X^2]-\mu^2
\end{aligned}
$$
{{</katex>}}

If $X$ is discrete with PMF $p_X$, then:

{{<katex>}}
$$
\mathbb{V}_{p_X}[X] = \sum _{x \in S} (x-\mu)^2 \, p_X(x)
$$
{{</katex>}}

If $X$ is continuous with PDF $f_X$, then:

{{<katex>}}
$$
\mathbb{V}_{f_X}[X] = \int _S (x - \mu)^2 \, f_X(x) \, \dx
$$
{{</katex>}}


**Variance** is often denoted as $\sigma^2$, and its positive square root, **standard deviation**, as $\sigma$.


### Aside: Moment of Inertia



{{< figure src="moment_of_inertia_about_mu.jpg"  >}}

In physics, the _moment of inertia_ $I_\mu$ of a mass distribution along a line measures its resistance to rotation about its center of mass $\mu$.

{{<katex>}}
$$
\begin{aligned}
I_\mu &= \int (x-\mu)^2 \, \dm               \\
      &= \int (x-\mu)^2 \, \rho(x) \, \dx ,
\end{aligned}
$$
{{</katex>}}

where:

{{<br>}}

| Quantity           | Expression                          |
| ---                | ---                                 |
| Position           | $x$                                 |
| Differential mass  | $\dm=\rho(x) \thinspace \dx$        |
| Mass density       | $\rho(x)$                           |
| Differential width | $\dx$                               |

{{<br>}}

For the probability analogue, normalize the mass density by its total mass to obtain a **PDF**:

{{<br>}}

| Quantity           | Expression                          |
| ---                | ---                                 |
| Total mass         | $M = \int \rho(x) \thinspace \dx$   |
| PDF                | $f_X(x) = \dfrac{\rho(x)}{M}$       |

{{<br>}}

Then, the **variance** is equal to the _moment of inertia_ divided by total mass:

{{<katex>}}
$$
\begin{aligned}
\mathbb{V}_{f_X}[X] &= \mathbb{E}_{f_X} \left[ (X-\mu)^2 \right]  \\
                            &= \int (x-\mu)^2 \, f_X(x) \, \dx             \\
                            &= \int (x-\mu)^2 \, \frac{\rho(x)}{M} \, \dx  \\
                            &= \frac{I_\mu}{M}.
\end{aligned}
$$
{{</katex>}}


Sneak peek for the 3D _inertia tensor_, after normalizing the mass density into a **PDF**:

{{<katex>}}
$$
\begin{aligned}
\operatorname{Cov}(\mathbf X)
&= \mathbb E\left[(\mathbf X-\boldsymbol\mu)^{\otimes 2}\right] \\[1em]
&=
\begin{bmatrix}
\mathbb{V}[X_1] & \operatorname{Cov}(X_1,X_2) & \operatorname{Cov}(X_1,X_3) \\
\operatorname{Cov}(X_2,X_1) & \mathbb{V}[X_2] & \operatorname{Cov}(X_2,X_3) \\
\operatorname{Cov}(X_3,X_1) & \operatorname{Cov}(X_3,X_2) & \mathbb{V}[X_3]
\end{bmatrix}\\[2em]
&= \frac{\operatorname{tr}(\mathbf I_\mu)\mathbf 1-\mathbf I_\mu}{2M}.
\end{aligned}
$$
{{</katex>}}

## Coming up next

We now have the **expected value**, **LOTUS**, and **variance** of a single **random variable**. In [Part III]({{< ref "posts/probability-part-3" >}}) we will look at tuples of **random variables**, called **joint random variables**, and independence, and use them to build up to the **law of large numbers** and **Monte Carlo integration**.

## Sources

- [Definitions and Basic Properties - Kyle Siegrist, LibreTexts](https://stats.libretexts.org/Bookshelves/Probability_Theory/Probability_Mathematical_Statistics_and_Stochastic_Processes_(Siegrist)/04%3A_Expected_Value/4.01%3A_Definitions_and_Basic_Properties)

- [Variance - Kyle Siegrist, LibreTexts](https://stats.libretexts.org/Bookshelves/Probability_Theory/Probability_Mathematical_Statistics_and_Stochastic_Processes_(Siegrist)/04%3A_Expected_Value/4.03%3A_Variance)


