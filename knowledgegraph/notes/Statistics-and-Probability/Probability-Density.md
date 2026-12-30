# Definition of Probability Density
Given an n-dimensional random variable $X$, the probability density function evaluated at a point $\mathbf{x} \in \mathbb{R}^n$ is the 'probability per unit volume', defined as this limit:
$$
p(\mathbf{x}) = \lim_{r \rightarrow 0} \frac{P(X \in B_r(\mathbf{x}))}{\text{Volume}(B_r(\mathbf{x}))} 
$$
Where $B_r(\mathbf{x})$ is the ball of radius $r$ centered around $\mathbf{x}$.

# Change of Variables
## Definition
Let $X$ be a random variable, and let $p_X$ its probability distribution.

Let $T$ be a differentiable and invertible function, and define a random variable $Y = T(X)$.

Then the density of $Y$ is given by:
$$
p_Y(y) = \frac{p_X(x)}{|\operatorname{det}(J_T(x))|}
$$
Where $x = T^{-1}(y)$, and $J_T$ is the Jacobian of $T$ at $x$.


## Intuition
### Naive Approach
Naively, we could map the probability density directly, using $p_Y(y) = p_X(x)$ $y=T(x)$.

This falls apart when we consider basic cases. For instance, if $p_X = \mathcal{U}(0, 1)$ and $T = 2$, then the previous formula tells us the density $p_Y$ should be 1 everywhere inside $(0,2)$, which is not a valid probability distribution. The naive attempt does not account for the way the transformation may stretch or distort volume.

### Actual Approach
Instead, lets us return to the definition of probabilty density, and consider the probability mass in a tiny region (ball) around $\mathbf{x}$.

When we apply the transformation $T$, this ball spreads out by a factor of $|\operatorname{det}(J_T(\mathbf{x}))|$. This is because $J_T$ approximates $T$ locally, and its determinant is the factor by which $J_T$ stretches space (see notes on determinants).

Since this ball is stretched by a factor of $|\operatorname{det}(J_T(\mathbf{x}))|$, the density is diulated by a factor of $\frac{1}{|\operatorname{det}(J_T(\mathbf{x}))|}$. This gives us the factor in the formula.


Last Reviewed 12/30/26
