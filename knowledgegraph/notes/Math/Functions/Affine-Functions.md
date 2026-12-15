# Difference Properties of Affine Functions

## Property 1 - Difference Property of Affine Functions
In an affine function, a change on the input side always results in the same change on the output side, regardless what the starting input is.

This follows from the fact that the slope/derivative of an affine function is the same everywhere (regardless of the input at which the slope/derivative is computed).


## Property 2 - Superposition of Differences in Affine Functions
### Linear Functions - Superposition Property

One key property of linear functions is superposition. If $g$ is linear, then $g(x+y) = g(x) + g(y)$. In other words, for a linear function, summing on the input side is the same as summing on the output side.

### Relation to Affine Functions
Now suppose a function $k(x)$ is affine. Then $k(x) - k(0)$ is a linear function in $x$ that follows the superposition property. In an equation:
$$
k(x + y) - k(0) = k(x) - k(0) + k(y) - k(0)
$$


### Proving the Superposition of Differences Property of Affine Functions
Since $k - k(0)$ is linear, we have that:

$$
k(c + x + y) - k(0) = k(c + x) - k(0) + k(c + y) - k(0) + k(-c) - k(0)
$$

By linearity of $k - k(0)$:

$$
\Rightarrow k(c + x + y) - k(0) = k(c + x) - k(0) + k(c + y) - k(0) - \left[k(c) - k(0)\right]
$$

$$
\Rightarrow k(c + x + y) - k(0) = k(c + x) - k(0) + k(c + y) - k(0) + k(0) - k(c)
$$
The $k(0)$ terms cancel, giving us:
$$
\Rightarrow k(c + x + y) = k(c + x) + k(c + y) - k(c)
$$
Or
$$
\boxed{
\Rightarrow k(c + x + y) - k(c) = k(c + x) - k(c) + k(c + y) - k(c)
}
$$

In words, suppose we have a an affine function $k$ evaluated at a point $c$. Then we change the input to $k$ by $x + y$. We can view the resulting change on the output side as the sum of two changes: 
- The change in the output resulting from changing the input by $x$, and
- The change in the output resulting from changing the input by $y$.

In short, for an affine function, summing two changes on the input side is the same as summing their changes on the output side. This parallels the superposition property for linear functions.

### Alternative Argument Based on Derivatives
This property also results from the fact that the slope/derivative of an affine function is the same everywhere. We can write
$$
k(c + x + y) - k(c) = \left[k(c + x + y) - k(c+y)\right] + \left[k(c + y) - k(c)\right]
$$
But the first difference $\left[k(c + x + y) - k(c+y)\right] = \left[k(c + x) - k(c)\right]$, since it does not matter if the starting point is $c+y$ or $c$, as long as we change the input by $y$ the change in the output will be the same. Thus, we get

$$
\boxed{
\Rightarrow k(c + x + y) - k(c) = k(c + x) - k(c) + k(c + y) - k(c)
}
$$

Last Reviewed: 12/14/2026
