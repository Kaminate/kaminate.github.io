---
title: "Probability Part IV"
date: 2026-10-15
draft: true
---

- [Probability Part I]({{<ref "posts/probability-part-1">}})
- [Probability Part II]({{<ref "posts/probability-part-2">}})
- [Probability Part III]({{<ref "posts/probability-part-3">}})
- [Probability Part IV]({{<ref "posts/probability-part-4">}}) $\leftarrow$ you are here

$$
\gdef\dx{\thinspace \mathrm{d}x}
\gdef\dm{\thinspace \mathrm{d}m}
\gdef\dr{\thinspace \mathrm{d}r}
\gdef\dt{\thinspace \mathrm{d}t}
\gdef\dw{\thinspace \mathrm{d}\omega}
\gdef\iidsim{\overset{\mathrm{iid}}{\sim}}
$$

$\gdef\dx{\thinspace \mathrm{d}x}$
$\gdef\dm{\thinspace \mathrm{d}m}$
$\gdef\dr{\thinspace \mathrm{d}r}$
$\gdef\dt{\thinspace \mathrm{d}t}$
$\gdef\dw{\thinspace \mathrm{d}\omega}$
$\gdef\iidsim{\overset{\mathrm{iid}}{\sim}}$

## Intro

In [Part I]({{<ref "posts/probability-part-1">}}), [Part II]({{<ref "posts/probability-part-2">}}), and [Part III]({{<ref "posts/probability-part-3">}}), we built up from the basics to **random variables**, **joint random variables**, and **Monte Carlo integration**. In this post we will expand on **Monte Carlo integration** with sampling using the **inversion method**, **importance sampling**, and **importance resampling**.

## Inversion Method Sampling


Recall that **Monte Carlo integration** tells us that we can estimate an integral by averaging 
**random variables** divided by their probability distributions.

{{<katex>}}
$$
\hat{I}^{(n)}
=
\frac{1}{n}\sum_{i=1}^n\frac{f(X_i)}{p(X_i)}
\approx
\int f(x) \dx
$$
{{</katex>}}

However, these random samples must still be drawn from said distribution. How do we draw from $p$? One important method is the **inversion method**, which maps uniform samples from $[0,1)$ to the given probability distribution by inverting the CDF.

There's a couple things I want to elaborate on related to https://pbr-book.org/4ed/Monte_Carlo_Integration/Sampling_Using_the_Inversion_Method.

In the example where they sample a linear function defined over $[0,1]$, given $a,b \ge 0$
$$
f(x) = (1-x)a + xb
$$

{{<br>}}
![](lerp_a_b.png)
{{<br>}}

Here, $f(x)$ is an unnormalized density that defines the shape of the distribution we want to sample from, _not_ the integral we are trying to estimate using Monte Carlo.

- The x-axis here is the sample value $x$.
- The y-axis here is the unnormalized density $f(x)$ of the sample. We want to normalize it to get a **PDF** $p(x)$.

So the first thing they do here is integrate the function. This isn't to compute the CDF, the goal here instead is to get the total "weight". The inverse of this weight is a normalization constant - multiplying the original function by the normalization constant produces a function whose integral is $1$, this way it can be used as a PDF. 

This integral is given by

{{<katex>}}
$$
\begin{aligned}
\int_0^1 f(x) \dx &= \int_0^1 \left( (1-x)a+xb \right) \dx
             \\[1em] &= a \int_0^1 (1-x) \dx + b \int_0^1 x \dx
             \\[1em] &= a \left[ x - \frac{x^2}{2} \right]_0^1 +  b \left[ \frac{x^2}{2} \right]_0^1
             \\[1em] &= \frac{a}{2} + \frac{b}{2}
             \\[1em] &= \frac{a+b}{2}.
\end{aligned}
$$
{{</katex>}}

So $f(x)$ is normalized by dividing by its integral to give the PDF

{{<katex>}}
$$
\begin{aligned}
p(x)    &= \frac{   f(x) }{\int_0^1 f(x) \dx} 
\\[1em] &= \frac{   f(x) }{ \left( \frac{a+b}{2} \right)  } 
\\[1em] &= \frac{ 2 f(x) }{ a+b}.
\end{aligned}
$$
{{</katex>}}


Now the PDF can be integrated from $0$ to $x$ to give its CDF

{{<katex>}}
$$
\begin{aligned}
P(x)    &= \int_0^x p(x') \dx'
\\[1em] &= \int_0^x \left( \frac{ 2 f(x') }{ a+b} \right) \dx'
\\[1em] &= \frac{2}{a+b} \int_0^x  f(x') \dx'
\\[1em] &= \frac{2}{a+b} \int_0^x \left( (1-x')a+x' b \right) \dx'
\\[1em] &= \frac{2}{a+b} \left( a \int_0^x (1-x') \dx' + b \int_0^x x' \dx' \right)
\\[1em] &= \frac{2}{a+b} \left( a \left[ x' - \frac{x'^2}{2} \right]_0^x + b \left[ \frac{x'^2}{2} \right]_0^x \right)
\\[1em] &= \frac{2}{a+b} \left( a \left[ x - \frac{x^2}{2} \right]     + b \left[ \frac{x^2}{2} \right]     \right)
\\[1em] &= \frac{ a \left[ 2x - x^2 \right] + b x^2  }{a+b} 
\\[1em] &= \frac{ x\left( a \left[ 2 - x \right] + b x \right) }{a+b} 
\end{aligned}
$$
{{</katex>}}

Inverting $\xi=P(X)$ to solve for $X$ is the same as in [PBRT](https://pbr-book.org/4ed/Monte_Carlo_Integration/Sampling_Using_the_Inversion_Method).

## Types of estimators

Note: $X\sim p$ means samples $X$ are drawn from distribution $p$.

{{<br>}}

Given the following two estimators, $\hat{I}$ and $\hat{\mu}$, what is the difference between them?

{{<katex>}}
$$
\hat{I} = \frac{1}{n} \sum_{i=1}^n \frac{ f(X_i) }{p(X_i)}, \quad X_i \iidsim p
$$
{{</katex>}}

{{<katex>}}
$$
\hat{\mu} = \frac{1}{n} \sum_{i=1}^n f(X_i), \quad X_i \iidsim p.
$$
{{</katex>}}

Well, we've seen $\hat{I}$ before - it estimates the integral $I$
$$
I = E_p \left[ \frac{f(X)}{p(X)} \right] = \int f(x) \dx.
$$

Whereas $\hat{\mu}$ estimates the **expected value** $\mu$
$$
\mu = E_p[ f(X) ] = \int f(x) \thinspace p(x) \dx.
$$

The point is that these estimators use the same samples but estimate different quantities.

## Importance Sampling (IS)


For **importance sampling**, we're going to focus on the **expected value** estimator $\hat{\mu}$.

{{<katex>}}
$$
\begin{aligned}
\mu &= E_p[ f(X) ] = \int f(x) \thinspace p(x) \dx
\\[1em]\hat{\mu} &= \frac{1}{n} \sum_{i=1}^n f(X_i), \quad X_i \iidsim p.
\end{aligned}
$$
{{</katex>}}

**Importance sampling** is a technique where we generate samples from an *importance distribution* $q$, also called a *proposal distribution*, instead of from $p$. Maybe $p$ is hard to sample from, but easy to evaluate. Maybe the shape of $q$ can be chosen to reduce variance. In any case, we require $q(x) > 0$ wherever $f(x)\thinspace p(x) \neq 0$.

{{<katex>}}
$$
\begin{aligned}
E_p[ f(X) ] &= \int f(x) \thinspace p(x) \dx
 \\[1em] &= \int \frac{ f(x) \thinspace p(x) }{ q(x) } q(x) \dx
\\[1em] &= E_q \left[ \frac{ f(X) \thinspace p(X)}{ q(X) } \right]
\\[1em] &\approx \frac{1}{n} \sum_{i=1}^n \frac{ f(X_i) \thinspace p(X_i)  } { q(X_i) }, \quad X_i \iidsim q
\end{aligned}
$$
{{</katex>}}

Now the *importance weight* $w$

$$
w(x) = \dfrac{p(x)}{q(x)}
$$

corrects for sampling from $q$ instead of $p$, so the weighted sample average still estimates $E_p[f(X)]$.
{{<br>}}
Rewritten in terms of $w$, our estimator becomes:

{{<katex>}}
$$
\begin{aligned}
E_p[ f(X) ] &= E_q \left[ f(X) \thinspace w(X) \right]
\\[1em] &\approx \frac{1}{n} \sum_{i=1}^n f(X_i) \thinspace w(X_i) , \quad X_i \iidsim q
\end{aligned}
$$
{{</katex>}}

## Importance Resampling (IR)

**Importance Resampling** (IR), also known as **Sampling Importance Resampling** (SIR), is a method that can generate samples $\widetilde{X}^i$ from a difficult target distribution $p$ on domain $\Omega$. It does so by first sampling $X^i$ from an easier proposal distribution $q$, then resampling those with probabilities proportional to their importance weights.

Given:
- $p_0$: The **target function**. Easy to evaluate, hard to sample from, and possibly unnormalized.
- $q_0$: The **proposal function**. Easy to evaluate, easy to sample from, and possibly unnormalized.
- $Z_q = \int_\Omega q_0(x) \dx$: Constant used to normalize $q_0$.
- $q = q_0 / Z_q$: The **proposal distribution** that each $X^i$ is drawn from.

Never needed:
- $Z_p = \int_\Omega p_0(x) \dx$: Constant used to normalize $p_0$.
- $p = p_0 / Z_p$: The **target distribution** that each $\widetilde{X}^i$ approximately follows.

{{<br>}}
![](IR_p_and_q.png)
{{<br>}}

So for example say we start out with $M=5$ distinct *proposal samples* $X^i$

$$
\left( X^1, X^2, X^3, X^4, X^5 \right) \iidsim q
$$

and these may be resampled into $N=4$ *resampled samples* $\widetilde{X}^i$
$$
\left( \widetilde{X}^1, \widetilde{X}^2, \widetilde{X}^3, \widetilde{X}^4  \right)= \left( X^3, X^3, X^4, X^4 \right)
$$

Each resampling draw $\widetilde{X}$ selects *proposal sample* $X^i$ with probability proportional to its *importance weight* $w(X^i)$.

{{<katex>}}
$$
\begin{aligned}
\Pr( \widetilde{X} = X^i ) &\propto w( X^i ),
\end{aligned}
$$
{{</katex>}}

where $w(X^i)$, the *importance weight*, is like the one from the previous **importance sampling** section, but with $p_0$ instead of $p$ 
$$
w(X^i) = \dfrac{p_0(X^i)}{q(X^i)}.
$$


To make these probabilities sum to $1$, we must normalize the *importance weights*. The result, $\tilde{w}(X^i)$, is the *normalized importance weight*.
$$
\Pr( \widetilde{X} = X^i ) = \frac{ w(X^i)}{\sum_{j=1}^M w(X^j) } = \tilde{w}(X^i)
$$

> **Note:** Any of these four choices 
> $$
> w=\frac{p}{q}, \frac{p_0}{q}, \frac{p}{q_0}, \text{ or } \frac{p_0}{q_0}
> $$
> gives the same $\tilde{w}$, since they only differ by a constant factor that cancels out.
> They're all valid for Importance Resampling.
> However, we will stick with $w = p_0 / q$, which we'll reuse later for Resampled Importance Sampling.

The probability that a single resampled sample $\widetilde{X}$ falls into a region $A$ is:

{{<katex>}}
$$
\begin{aligned}
\Pr( \widetilde{X} \in A ) &= \sum_{i=1}^M \Pr( \widetilde{X} = X^i ) \,  1_{\lbrace X^i \in A \rbrace }
\\[2em] &= \sum_{i=1}^M \tilde{w}(X^i) \,  1_{\lbrace X^i \in A \rbrace }
\\[2em] &= \sum_{i=1}^M \left(  \frac{w(X^i)}{\sum_{j=1}^M w( X^j)} \right) \,  1_{\lbrace X^i \in A \rbrace }
\\[2em] &= \frac{ \sum_{i=1}^M w(X^i) \,  1_{\lbrace X^i \in A \rbrace } }
                  { \sum_{j=1}^M w(X^j)}
\\[2em] &= \frac{ \frac{1}{M} \sum_{i=1}^M w(X^i) \,  1_{\lbrace X^i \in A \rbrace } }
                  { \frac{1}{M} \sum_{j=1}^M w( X^j) }

\\\\ & \qquad\downarrow \footnotesize\text{due to LLN}

\\[1em] &\xrightarrow[M \to \infty]{} \frac{ \mathbb{E}_q \left[w(X) \,  1_{\lbrace X \in A \rbrace }\right] }
                                             { \mathbb{E}_q \left[w(X) \right] }

\\[2em] &= \frac{ \mathbb{E}_q \left[w(X) \,  1_{\lbrace X \in A \rbrace }\right] }
                                             { \mathbb{E}_q \left[ \frac{p_0(X)}{q(X)} \right] }

\\[2em] &= \frac{ \mathbb{E}_q \left[w(X) \,  1_{\lbrace X \in A \rbrace }\right] }
                                             { \int_\Omega \frac{ p_0(x)}{q(x)} \,  q(x) \dx}

\\[2em] &= \frac{ \mathbb{E}_q \left[w(X) \,  1_{\lbrace X \in A \rbrace }\right] } { \int_\Omega  p_0(x)  \dx}
\\[2em] &= \frac{ \mathbb{E}_q \left[w(X) \,  1_{\lbrace X \in A \rbrace }\right] } { Z_p }
\\[2em] &= \frac{1}{Z_p} \, \mathbb{E}_q \left[w(X) \,  1_{\lbrace X \in A \rbrace }\right]
\\[2em] &= \frac{1}{Z_p} \, \mathbb{E}_q \left[ \frac{p_0(X)}{q(X)} \,  1_{\lbrace X \in A \rbrace }\right] 
\\[2em] &= \frac{1}{Z_p} \, \int_\Omega \left( \frac{p_0(x)}{q(x)} \,  1_{\lbrace x \in A \rbrace } \right) q(x) \dx
\\[2em] &= \frac{1}{Z_p} \, \int_\Omega p_0(x) \,  1_{\lbrace x \in A \rbrace } \dx
\\[2em] &= \frac{1}{Z_p} \, \int_A p_0(x) \dx
\\[2em] &= \int_A p(x) \dx
\end{aligned}
$$
{{</katex>}}


**Note:** The _indicator variable_ $1_{\lbrace X^i \in A \rbrace}$ is defined as:
{{<katex>}}
$$
1_{\lbrace X^i \in A \rbrace} =
\begin{cases}
1, & \text{if } X^i \in A,\\
0, & \text{otherwise}.
\end{cases}
$$
{{</katex>}}

Thus, for sufficiently large $M$,
$$
\widetilde{X} \mathrel{\dot\sim} p
$$

This graph from [Talbot (2005)](#sources), shows this convergence.

![](talbot_ir.png)



IR pros:
- IR can generate samples approximately distributed according to target functions that are hard to sample but easy to evaluate, like $p_0 = L\thinspace f_r \cos(\theta)$, using a suitable proposal distribution $q$.
- IR doesn't require the target function $p_0$ to be normalized, so we never need to compute $Z_p$.

A major con of IR is PDF _intractability_. 

Although $\widetilde{X}$ is approximately distributed according to $p$, its exact PDF, $p_{\widetilde{X}}$, is generally intractable to evaluate - we don't even know what it is!  So using $p(\widetilde{X})$ instead of $p_{\widetilde{X}}(\widetilde{X})$ generally introduces bias without some magical correction factor... more on that later.

### IR Example

![](IR_ex.png)

Say we want to generate samples approximately distributed according to target distribution $p$ on the interval $[0,5]$, with density

{{<katex>}}
$$
\begin{aligned}
p_0(x) &= | x(x-2)(x-4)(x-5) |.
\\[1em]Z_p &=\int_0^5 p_0(x) \dx
\\[1em] p(x) &= \frac{ p_0(x) }{ Z_p }
\end{aligned}
$$
{{</katex>}}

Although $p_0(x)$ is easy to evaluate, it's nontrivial to sample from $p$. So instead let's sample from a linear proposal distribution $q$, then resample using importance weights. We never need to evaluate $Z_p$ or $p$.

{{<katex>}}
$$
\begin{aligned}
q_0(x) &= 12-2x,
\\[1em] Z_q &= \int_0^5 q_0(x) \dx 
\\[1em] q(x) &= \frac{q_0(x)}{Z_q}
\\[1em]      &= \frac{12-2x}{35}
\end{aligned}
$$
{{</katex>}}

To sample from $q$, first we need the CDF ${F_q}$

{{<katex>}}
$$
\begin{aligned}
F_q(x) &= \int_0^x q(t) \dt
\\[1em] &= \int_0^x \frac{12-2t}{35} \dt
\\[1em] &= \frac{1}{35}\int_0^x 12-2t \dt
\\[1em] &= \frac{1}{35} \left(\int_0^x 12 \dt  - \int_0^x 2t \dt  \right)
\\[1em] &= \frac{1}{35} \left( \left[  12t \right]_0^x - \left[ t^2 \right]_0^x  \right)
\\[1em] &= \frac{12x  - x^2}{35}, \quad x \in [0,5]
\end{aligned}
$$
{{</katex>}}


And then we need its inverse ${F_q^{-1}}$

$$
x = F_q(F_q^{-1}(x)) = \frac{  12 F_q^{-1}(x) - (F_q^{-1}(x))^2}{35}
$$

Substituting $y= F_q^{-1}(x)$,

{{<katex>}}
$$
x = \frac{  12 y - y^2}{35} 
\\[1em] y^2 - 12y + 35x = 0
$$
{{</katex>}}

Which can be solved by the quadratic formula
$$
y= 6 \pm \sqrt{36-35x}
$$
We need $y \in [0,5]$, so we choose the minus sign
$$
F_q^{-1}(x) =  6 - \sqrt{36-35x}, \quad x \in [0,1]
$$

A sample $X \sim q$ is generated by
{{<katex>}}
$$
\xi \sim \operatorname{Uniform}(0,1)
\\[1em] X = F_q^{-1}(\xi)
$$
{{</katex>}}

We put this in the function `Sample_from_q` and use it to draw our proposal samples $\lbrace X^1, \dots, X^M \rbrace$.
Next, we draw $\widetilde{X}$ by selecting $X^i$ with probability

$$
\Pr( \widetilde{X} = X^i ) = \tilde{w}(X^i) = \frac{w(X^i)}{\sum_{j=1}^M w(X^j)}
$$

We pass the weights $w(X^i) = \dfrac{p_0(X^i) }{ q(X^i)}$ to `std::discrete_distribution`, which normalizes them into $\tilde{w}(X^i)$ for us.

```cpp
#include <array>
#include <random>
#include <cmath>

std::default_random_engine rng{ 0 };
std::uniform_real_distribution< float > u{};

float p_0( float x )
{
   return std::abs( x * ( x - 2 )* ( x - 4 )* ( x - 5 ) );
}

float q( float x )
{
   return ( 12 - 2 * x ) / 35;
}

float Sample_from_q()
{
   float xi { u( rng ) };
   return 6 - std::sqrt( 36 - 35 * xi );
}

int main()
{
   const int M{ 10 };
   const int N{ 10 };
   std::array< float, M > proposal_samples{}; // ~ q
   std::array< float, M > importance_weights{}; // w = p_0 / q
   std::array< float, N > resampled_samples{}; // approximately ~ p
   
   for( int i{}; i < M; ++i )
   {
      const float X{ Sample_from_q() };
      proposal_samples[ i ] = X;
      importance_weights[ i ] = p_0( X ) / q( X );
   }

   std::discrete_distribution< int > normalized_importance( // w~
      importance_weights.begin(),
      importance_weights.end() );

   for( int i{}; i < N; ++i)
   {
      const int j { normalized_importance( rng ) };
      resampled_samples[ i ] = proposal_samples[ j ];
   }
}
```


## Resampled Importance Sampling (RIS)

**Resampled Importance Sampling (RIS)** builds upon **Importance Resampling (IR/SIR)** to reduce variance for Monte Carlo integration.


{{<br>}}
> (Yup, **Sampling Importance Resampling** (IR/SIR) and **Resampled Importance Sampling** (RIS) are two separate techniques. That's not confusing at all... /s)

{{<br>}}

Anyway, we want to estimate an integral

$$
I = \int_\Omega f(x) \dx
$$

The normal Monte Carlo estimator $\hat{I}_{MC}$ works when $p$ is normalized and is easy to sample from.

{{<katex>}}
$$
I \approx \hat{I}_{MC} = \frac{1}{N}\sum_{i=1}^N \frac{ f( X^i ) }{p(X^i)}
$$
{{</katex>}}

The **Resampled Importance Sampling** Monte Carlo estimator starts by generating $M$ "bad" samples $X$ from $q$,
but then uses **SIR** to turn those into $N$ "good" samples $\widetilde{X}$ approximately distributed according to $p$.
A correction weight $w^*$ accounts for $p_0$ being unnormalized, and for $\widetilde{X}$ only approximately following $p$.

{{<katex>}}
$$
\hat{I}_{RIS} = \frac{1}{N}\sum_{i=1}^N
\frac
{ f( \widetilde{X}^i ) }
{ p_0( \widetilde{X}^i ) }
\,
w^*,
\quad w^* = \frac{1}{M}\sum_{j=1}^M w( X^j ),
\quad w(X^j) = \frac{p_0(X^j)}{q(X^j)}
$$
{{</katex>}}

Unlike in IR, $q$ must be normalized in the importance weight.

The basic RIS estimator is thus

{{<katex>}}
$$
\begin{aligned}
&\boxed
{
   \hat{I}_{RIS} =
   \frac{1}{N}\sum_{i=1}^N
   \frac { f( \widetilde{X}^i ) } { p_0( \widetilde{X}^i ) }
   \cdot
   \frac{1}{M}\sum_{j=1}^M \frac{p_0(X^j)}{q(X^j)}
}
\\\\ &\qquad\downarrow \footnotesize\text{as }N , M \to \infty
\\[1em] &= \mathbb{E}_{p}\left[ \frac{f}{p_0} \right] \cdot \mathbb{E}_{q}\left[ \frac{p_0}{q} \right]
\\[1em] &= \frac{I}{Z_p} \cdot Z_p
\\[1em] &= I
\end{aligned}
$$
{{</katex>}}

### RIS Example: Environment Map + Shadows
For example, say we want to estimate the direct lighting at a point from an environment map, with shadows.

{{<katex>}}
$$
I = \int f(\omega) \dw, \qquad f(\omega) = L(\omega) \, f_r(\omega) \cos(\theta) \, V(\omega)
$$
{{</katex>}}

where
- $L(\omega)$ is a texture lookup into the environment map from direction $\omega$.

- $V(\omega)$ is an expensive visibility check that shoots a shadow ray in direction $\omega$

{{<katex>}}
$$
V(\omega) =
\begin{cases}
1, & \text{the raytrace succeeds / is unoccluded } \\
0, & \text{otherwise}.
\end{cases}
$$
{{</katex>}}

There are many ways we could chop up $f$ into $p_0$, but here we'll pick it to be most of $f$ but without $V$.

$$
p_0(\omega) = L(\omega) \thinspace f_r(\omega) \thinspace \cos(\theta)
$$


Having $p_0$ be mostly shaped like $f$ should reduce variance,
as the resampled samples $\widetilde{X}^i$ favor important directions,
such as bright samples with large values of $L$.
We also want $p_0$ to be cheap to evaluate, which is why we leave out the expensive $V$.

To generate proposal samples $X^j \sim q$, let's just pick a uniform random direction on the hemisphere.

$$
q(\omega) = \dfrac{1}{2\pi}
$$

Since $f / p_0 = V$, the RIS estimator becomes

{{<katex>}}
$$
\hat{I}_{RIS} =
\underbrace{
\frac{1}{N}\sum_{i=1}^N V( \widetilde{X}^i )
}_{\text{average visibility}}
\cdot
\underbrace{
\frac{1}{M}\sum_{j=1}^M \frac{p_0(X^j)}{q(X^j)}
}_{\text{light without shadows}}
$$
{{</katex>}}

So although we do $M$ environment texture fetches, we only trace $N$ shadow rays.

### Proof of unbiasedness:

Starting with the identity

- [Conditional Expected Value fundamental property]({{<ref "posts/probability-part-3/#fundamental-property">}})

{{<katex>}}
$$
\mathbb{E}_{f_{\mathbf{X}}}
   \left[
   \textcolor{seagreen}{r(\mathbf{X})} \,
   \mathbb{E}[ \textcolor{steelblue}{ Y } \mid \textcolor{chocolate}{ \mathbf{X} } ]
   \right]
= \mathbb{E}_{f_{\mathbf{X}Y}}\left[ \textcolor{seagreen}{r(\mathbf{X})} \, \textcolor{steelblue}{Y} \right]
$$
{{</katex>}}

And requiring $p(x) > 0$ and $q(x) > 0$ wherever $f(x) \neq 0$, we'll make the following substitutions:

{{<katex>}}
$$
\begin{aligned}
\textcolor{chocolate}{\mathbf{X}} &= \textcolor{chocolate}{( X^1, \dots, X^M)}                        \\[1em]
\textcolor{chocolate}{f_\mathbf{X}(x^1, \dots, x^M)} &= \textcolor{chocolate}{\prod_{j=1}^M q(x^j)  } \\[1em]
\textcolor{seagreen}{r(\mathbf{X})} &= \textcolor{seagreen}{\frac{1}{M}\sum_{j=1}^M w(X^j)}            \\[1.5em]
\textcolor{steelblue}{Y} &= \textcolor{steelblue}{\frac{1}{N}\sum_{i=1}^N \frac{f(\widetilde{X}^i)}{p_0(\widetilde{X}^i)} }

\\[1em]
\Pr(\widetilde{X}  =  X^k  \mid   \mathbf{X} ) &= \tilde{w}(X^k) = \dfrac{w(X^k)}{  \sum_{j=1}^M w(X^j)} 

\end{aligned}
$$
{{</katex>}}

Note that the fundamental property was defined for scalar $X$, but it works for vector $\mathbf{X}$ too.


Plugging in the RIS estimator $\hat{I}_{RIS} $,

{{<katex>}}
$$
\begin{aligned}

\mathbb{E}_{f_{\mathbf{X}\widetilde{X}}}\left[ \hat{I}_{RIS} \right]

&=
\mathbb{E}_{f_{\mathbf{X}\widetilde{X}}}\left[ \textcolor{seagreen}{r(\mathbf{X})} \textcolor{steelblue}{Y} \right]
\\[1em]&=
\mathbb{E}_{ \textcolor{chocolate}{ f_{\mathbf{X}}}}
\left[
   \mathbb{E}
   \left[ 
      \textcolor{steelblue}
      {
         \frac{1}{N}\sum_{i=1}^N
         \frac { f( \widetilde{X}^i ) } { p_0( \widetilde{X}^i ) }
      }
      \; \middle| \; \textcolor{chocolate}{\mathbf{X}}
   \right]
   \cdot \, 
   \textcolor{seagreen}{\frac{1}{M}\sum_{j=1}^M w(X^j) }
\right]


\\\\ & \qquad\downarrow \footnotesize\text{due to linearity} \\

\\&= \mathbb{E}_{ f_{\mathbf{X}}}
\left[
   \frac{1}{N}\sum_{i=1}^N
   \mathbb{E}
   \left[ 
      \frac { f( \widetilde{X}^i ) } { p_0( \widetilde{X}^i ) }
      \; \middle| \; \mathbf{X}
   \right]
   \cdot \, 
   \frac{1}{M}\sum_{j=1}^M w(X^j) 
\right]

\\\\ & \qquad\downarrow \footnotesize\text{since they're IID}  \mid \mathbf{X} \\

\\ &= \mathbb{E}_{f_{\mathbf{X}}}
\left[
   \frac{1}{N} \cdot N \cdot
   \mathbb{E}
   \left[ 
      \frac { f( \widetilde{X} ) } { p_0( \widetilde{X} ) }
      \; \middle| \; \mathbf{X}
   \right]
   \cdot \, 
   \frac{1}{M}\sum_{j=1}^M w(X^j) 
\right]

\\[2em] &= \mathbb{E}_{f_{\mathbf{X}}}
\left[
   \mathbb{E}
   \left[ 
      \frac { f( \widetilde{X} ) } { p_0( \widetilde{X} ) }
      \; \middle| \; \mathbf{X}
   \right]
   \cdot \, 
   \frac{1}{M}\sum_{j=1}^M w(X^j) 
\right]


\\\\ & \qquad\downarrow \footnotesize\text{by discrete LOTUS} \\

\\&= \mathbb{E}_{f_{\mathbf{X}}}
\left[
   \sum_{k=1}^M
   \left( 
      \frac{f(X^k)}{p_0(X^k)}
      \cdot
      \Pr(\widetilde{X} = X^k \mid \mathbf{X} )
   \right)
   \cdot \, 
   \frac{1}{M}\sum_{j=1}^M w(X^j) 
\right]

\\[2em] &= \mathbb{E}_{f_{\mathbf{X}}}
\left[
   \sum_{k=1}^M
   \left( 
      \frac{f(X^k)}{p_0(X^k)}
      \cdot
      \frac{ w(X^k)}{  \sum_{j=1}^M w(X^j)}
   \right)
   \cdot \, 
   \frac{1}{M}\sum_{j=1}^M w(X^j) 
\right]

\\\\ & \qquad\downarrow \footnotesize\text{cancelling } \textstyle\sum_{j=1}^M w(X^j)

\\[2em] &= \mathbb{E}_{f_{\mathbf{X}}}
\left[
   \frac{1}{M}
   \sum_{k=1}^M
   \left(
      \frac{f(X^k)}{p_0(X^k)}
      \cdot
      w(X^k)
   \right)
\right]

\\\\ & \qquad\downarrow \footnotesize\text{due to linearity}

\\[2em] &= \frac{1}{M} \sum_{k=1}^M
\mathbb{E}_q
\left[
   \frac{f(X^k)}{p_0(X^k)}
   \cdot
   w(X^k)
\right]

\\\\ & \qquad\downarrow \footnotesize\text{since they're IID}

\\[2em] &= \mathbb{E}_{q}
\left[
   \frac{f(X)}{p_0(X)}
   \cdot
   w(X)
\right]

\\[2em] &= \mathbb{E}_{q}
\left[
   \frac{f(X)}{p_0(X)}
   \cdot
   \frac{p_0(X)}{q(X)}
\right]

\\[2em] &= \mathbb{E}_{q} \left[ \frac{f(X)}{q(X)} \right]
\\[2em] &= \int \frac{f(x)}{q(x)} q(x) \dx
\\[2em] &= \int f(x) \dx

\end{aligned}
$$
{{</katex>}}

### Variance of the RIS estimator

If we define a Monte Carlo estimator with sample count $n$ and density $g$ as

{{<katex>}}
$$
\hat{I}_g^{(n)} = \frac{1}{n} \sum_{i=1}^n \frac{f(X^i)}{g(X^i)}, \qquad X^i \iidsim g
$$
{{</katex>}}

then the variance of the RIS estimator is derived in Talbot (2005) as a combination of two variances

{{<katex>}}
$$
\begin{aligned}
\mathbb{V}\left[\hat{I}_{RIS}\right] &=
\mathbb{V}\left[\hat{I}_q^{(M)}\right] + \left(1-\frac{1}{M}\right)
\mathbb{V}\left[\hat{I}_p^{(N)}\right]

\\ &= 
\underbrace{\frac{1}{M}
\mathbb{V}_q\left[ \frac{f(X)}{q(X)} \right]}_{\text{variance from proposals}} +

\underbrace{
\left(1-\frac{1}{M}\right) \frac{1}{N}

\mathbb{V}_p\left[ \frac{f(X)}{p(X)} \right] }_{\text{variance from resampling}}
\end{aligned}
$$
{{</katex>}}

The proposal count $M$ is like a slider between the two variances.

- If $M=1$, we get purely proposal variance $\mathbb{V}\left[\hat{I}_q^{(1)}\right]$.

- As $M \rightarrow \infty$, it approaches the resampling variance $\mathbb{V}\left[\hat{I}_p^{(N)}\right]$.

Is RIS worth it? Without it, we'd do regular Monte Carlo with $q$, since $p$ is too hard to sample from. That has a variance of

{{<katex>}}
$$
\mathbb{V}\left[\hat{I}_q^{(N)}\right] = \frac{1}{N} \mathbb{V}_q\left[\frac{f(X)}{q(X)}\right]
$$
{{</katex>}}

However, as $M \to \infty$, the variance of RIS approaches $\mathbb{V}\left[\hat{I}_p^{(N)}\right]$. So with enough proposals, RIS is better when

{{<katex>}}
$$
\underbrace{ \mathbb{V}\left[\hat{I}_p^{(N)}\right] }_{\text{RIS}}
<
\underbrace{ \mathbb{V}\left[\hat{I}_q^{(N)}\right] }_{\text{without RIS}}
$$
{{</katex>}}

which happens when $p$ is shaped more like $f$ than $q$ is.
Also, $p_0$ has to be *much* cheaper to evaluate than $f$, since we evaluate it $M$ times. Otherwise, we could've spent that time on more regular samples instead.


## Sources


- [Sampling Using the Inversion Method - PBRT, 4th ed.](https://pbr-book.org/4ed/Monte_Carlo_Integration/Sampling_Using_the_Inversion_Method)

- [Improving Efficiency - PBRT, 4th ed.](https://pbr-book.org/4ed/Monte_Carlo_Integration/Improving_Efficiency)

- [Importance Sampling - Monte Carlo Theory, Methods and Examples, Art B. Owen, ch. 9](https://artowen.su.domains/mc/Ch-var-is.pdf)

- [SMC tutorial 2: the need to resample when using Importance Sampling - Peter Green, Distributed Algorithms CDT](https://www.youtube.com/watch?v=PNhA5mxZ6yE)

- [Understanding the math behind ReSTIR DI - Jiayin Cao](https://agraphicsguynotes.com/posts/understanding_the_math_behind_restir_di)

- [Importance Resampling for Global Illumination - Justin F. Talbot](https://scholarsarchive.byu.edu/cgi/viewcontent.cgi?article=1662&context=etd) 
