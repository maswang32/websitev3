# Multivariable Differentiability
## Definition
The function $\mathbf{f} : \mathbb{R}^n \rightarrow \mathbb{R}^m$ is differentiable at the point $\mathbf{a}$ if there exists a linear transformation $\mathbf{T} : \mathbb{R}^n \rightarrow \mathbb{R}^m$ such that
$$
\lim_{\mathbf{x} \rightarrow \mathbf{a}} \frac{ \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{a}) - \mathbf{T}(\mathbf{x} - \mathbf{a}) \rVert}{\lVert \mathbf{x} - \mathbf{a} \rVert} = 0
$$
$\mathbf{T}$ is call the (total) **derivative** of $\mathbf{f}$ at $\mathbf{a}$, or $D\mathbf{f}$.

### Theorem
If $\mathbf{f}$ is differentiable at $\mathbf{a}$, then

1. The satisfying $\mathbf{T}$ is unique.

2. All partial derivatives $\frac{\partial \mathbf{f}_i}{\partial \mathbf{x}_j}$ exist at $\mathbf{a}$.

3. $\mathbf{T}$ is the matrix of partial derivatives: $\mathbf{T}_{ij} = \frac{\partial \mathbf{f}_i}{\partial \mathbf{x}_j}(\mathbf{a})$

#### Proof of Theorem
Consider $\mathbf{x} = \mathbf{a} + h\mathbf{e}_j$.

Then let us write the fraction:
$$
\frac{ \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{a}) - \mathbf{T}(\mathbf{x} - \mathbf{a}) \rVert}{\lVert \mathbf{x} - \mathbf{a} \rVert} =
$$
$$
= \frac{ \lVert \mathbf{f}(\mathbf{a} + h\mathbf{e}_j) - \mathbf{f}(\mathbf{a}) - \mathbf{T}(h\mathbf{e_j}) \rVert}{\lVert h\mathbf{e}_j \rVert}
$$

$$
= \frac{ \lVert \mathbf{f}(\mathbf{a} + h\mathbf{e}_j) - \mathbf{f}(\mathbf{a}) - \mathbf{T}(h\mathbf{e_j}) \rVert}{|h|}
$$
$$
= \left\lVert \frac{  \mathbf{f}(\mathbf{a} + h\mathbf{e}_j) - \mathbf{f}(\mathbf{a}) - \mathbf{T}(h\mathbf{e_j}) }{|h|}\right\rVert
$$
$$
= \left\lVert \frac{  \mathbf{f}(\mathbf{a} + h\mathbf{e}_j) - \mathbf{f}(\mathbf{a}) - \mathbf{T}(h\mathbf{e_j}) }{h}\right\rVert
$$
$$
= \left\lVert \frac{  \mathbf{f}(\mathbf{a} + h\mathbf{e}_j) - \mathbf{f}(\mathbf{a})}{h} - \frac{\mathbf{T}(h\mathbf{e_j}) }{h}\right\rVert
$$
$$
= \left\lVert \frac{  \mathbf{f}(\mathbf{a} + h\mathbf{e}_j) - \mathbf{f}(\mathbf{a})}{h} - \mathbf{T}(\mathbf{e_j})\right\rVert
$$
As $h \rightarrow 0$, we have that $\mathbf{x} \rightarrow \mathbf{a}$. This requires, by the definition of multivariable differentiability, that the following limit go to zero:

$$
\lim_{h \rightarrow 0} \left\lVert \frac{  \mathbf{f}(\mathbf{a} + h\mathbf{e}_j) - \mathbf{f}(\mathbf{a})}{h} - \mathbf{T}(\mathbf{e_j})\right\rVert = 0
$$

By the definition of a vector limit, 

$$
\lim_{h \rightarrow 0} \left\lVert \frac{  \mathbf{f}(\mathbf{a} + h\mathbf{e}_j) - \mathbf{f}(\mathbf{a})}{h}\right\rVert = \mathbf{T}(\mathbf{e_j})
$$
Which implies
$$
\frac{\partial \mathbf{f}}{\partial \mathbf{x}_j} (\mathbf{a}) = \mathbf{T}(\mathbf{e}_j)
$$
Or that 
$$
\frac{\partial \mathbf{f}_i}{\partial \mathbf{x}_j} (\mathbf{a}) = \left(\mathbf{T}(\mathbf{e}_j)\right)_i = \mathbf{T}_{ij}
$$
With the last equality following since $\mathbf{T}(\mathbf{e}_j)$ is the $jth$ column of $\mathbf{T}$.

This proves directly (3): $\mathbf{T}_{ij} = \frac{\partial \mathbf{f}_i}{\partial \mathbf{x}_j}(\mathbf{a})$. It follows that 
1. $\mathbf{T}$ is unique (it is equal to the partial of the $ith$ output with respect to the $jth$ input)
2. The partial derivatives of $\mathbf{f}$ at $\mathbf{a}$ exist (they are equal to the entries of $\mathbf{T}$)

Last Reviewed: 12/8/2026
