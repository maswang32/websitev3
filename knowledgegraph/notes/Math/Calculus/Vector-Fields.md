# Vector Field Definition
A vector field is a function that assigns n-vectors to points in n-dimensional space.

# ODEs in Vector Fields
Suppose we have a point $\mathbf{x} \in \mathbb{R}^n$ whose position changes over time. In some cases, we can describe this change using a differential equation:
$$
\frac{d \mathbf{x}}{dt} = \mathbf{v}(\mathbf{x}(t)) \tag{1}
$$

The velocity $\frac{d \mathbf{x}}{dt}$ is defined by a vector field $\mathbf{v}(\mathbf{x}(t))$ called the velocity field.

At any moment, the point $\mathbf{x}$ is moving in the direction and speed given by the velocity field evaluated at its current location.

## Particle Analogy
Imagine dropping a particle in an n-dimensional pool with different currents at each location.

We make two assumptions:
- Imagine that the currents do not change over time, and remain stationary.
- Imagine that the particle has no mass and thus no momentum.

Suppose we would like to model the way that this particle moves over time. We can use Equation (1), where $\mathbf{x}(t)$ is the particle's location and $\mathbf{v}(\mathbf{x}(t))$ is the current.

## Time-Varying Velocity Fields
The velocity field itself may change with time. For instance, in the above analogy, we can relax the assumption that the currents are stationary. In this case we get a time-varying velocity field:

$$
\frac{d \mathbf{x}}{dt} = \mathbf{v}(\mathbf{x}(t), t) \tag{2}
$$

## Solution
A solution to the Equation (2) is a curve $\mathbf{x}(t)$ that satisfies equation (2). In other words, $\mathbf{x}(t)$ is such that its velocity $\frac{d \mathbf{x}}{dt}$ is equal to $\mathbf{v}(\mathbf{x}(t), t)$.

You can think of a solution to the ODE as a valid path for the point $\mathbf{x}$ (or the particle) to take.

The ODE has infinitely many solutions: one for each starting location.

However, given a starting point $\mathbf{x}(t_0) = \mathbf{x}_0$, there is a unique solution.

You can find the solution by starting at the initial point and moving according to the vector field.


Last Reviewed: 12/26/26
