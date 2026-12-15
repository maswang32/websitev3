Let $f$ be a function from $\mathbb{R}^d \rightarrow \mathbb{R}$, and $\mathbf{x} \in \mathbb{R}^d$ be its input.

# Affine Approximations
We can imagine an affine approximation of $f$, called $f_{aff}$. The affine approximation has the same value as $f$ at $\mathbf{x}$ and also the same slope. In other words,
$$
f(\mathbf{x}) = f_{aff}(\mathbf{x})
$$
$$
f'(\mathbf{x}) = f'_{aff}(\mathbf{x})
$$
You can think of an affine approximation as an approximation of $f$ at $\mathbf{x}$ of order 1. It matches the 0th and 1st derivatives of $f$, but nothing beyond that.

Suppose we express $f$ as a Taylor polynomial. The coefficients on the Taylor expansion determine its derivatives. Thus, in this case, $f_{aff}$ has degree 0 and degree 1 terms that match the degree 0 and 1 terms in the Taylor expansion of $f$. However, $f_{aff}$ has _no_ terms of degree higher than 1.

Last Reviewed: 12/14/2026
