# Continuity
## Continuity at a point
$f$ is continuous at a point $\mathbf{a}$ if 
$$
\lim_{\mathbf{x} \rightarrow \mathbf{a}} f(\mathbf{x}) = f(\mathbf{a})
$$
Or equivalently, if for all $\epsilon > 0$, there exists $\delta > 0$ such that
$$
0 < \lVert \mathbf{x} - \mathbf{a} \rVert < \delta \Rightarrow \lVert f(\mathbf{x}) - f(\mathbf{a})\rVert < \epsilon
$$

## Continuity of a Function
$f$ is a continuous function if it is continuous at every point in its domain.


# Lipschitz Continuity of a Function
$f$ is Lipschitz continuous if there exists a constant $C$ such that
$$
\lVert f(\mathbf{x}) - f(\mathbf{y}) \rVert \leq C \lVert \mathbf{x} - \mathbf{y} \rVert
$$

This is a stronger requirement than continuity:
1. Continuity means that at any given point, the function cannot change too fast. Lipschitz requires this globally.
2. Lipschitz continuous implies continuous: 
    1. Choose $\delta = \epsilon / C$
    2. $\lVert \mathbf{x} - \mathbf{y} \rVert < \epsilon / C$
    3. $C\lVert \mathbf{x} - \mathbf{y} \rVert < \epsilon$
    4. $\lVert f(\mathbf{x}) - f(\mathbf{y}) \rVert <  C\lVert \mathbf{x} - \mathbf{y} \rVert < \epsilon$.
3. But a continuous function does not imply Lipschitz continuous. For instance, the function $1/x$ is continuous, but not Lipschitz continuous. Same with $x^2$, since the slope is unbounded.

Last Reviewed: 12/26/26
