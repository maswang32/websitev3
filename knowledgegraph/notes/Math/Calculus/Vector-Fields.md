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

## Theorem - Lipschitz implies Uniqueness
If $\mathbf{v}$ is Lipschitz in $\mathbf{x}$, then for every initial point $\mathbf{x}(t_0) = \mathbf{x}_0$, there is a unique solution (a unique trajectory).

You can find the solution by starting at the initial point and moving according to the vector field.

In this case:
1. The ODE has infinitely many solutions: one for each starting location.
2. Two different solutions (trajectories) cannot cross the same point at the same time. Knowing the position of a particle $\mathbf{x}$ at a given time $t$ determines the rest of the trajectory, both before and after $t$. Thus, if two different trajectories cross, they are actually the same trajectory.
3. This also implies that the ODE is invertible, you can find the starting point from the ending point.


# Div, Grad, Curl
## Div
### Definition
$$
\operatorname{div} \mathbf{F} = \nabla \cdot \mathbf{F} = \sum_{i=1}^d \frac{\partial F_i}{\partial x_i}(\mathbf{x})
$$
For instance, if the vector field is 2D
$$
= \frac{\partial F_1}{\partial x_1} + \frac{\partial F_2}{\partial x_2}
$$

The divergence of a vector field at a point $\mathbf{x}$ measures the **net outflow** per unit volume for a tiny box centered around $\mathbf{x}$.

A *source* is where the divergence is positive, a *sink* is where it is negative.

### Examples
#### Postive Divergence
$$
\mathbf{F}(\mathbf{x}) = (x_1, x_2)
$$
Divergence is $2$. Every point is a source.

![div 1](vector-field-examples/div1.png)


#### Zero Divergence
$$
\mathbf{F}(\mathbf{x}) = (-x_2, x_1)
$$
This is a pure rotation:
![div 1](vector-field-examples/div2.png)


$$
\mathbf{F}(\mathbf{x}) = (-x_1, x_2)
$$
Look at any point. Some of what comes in goes out in the same direction, and some of it spreads out.
![div 3](vector-field-examples/div3.png)


$$
\mathbf{F}(\mathbf{x}) = (x_2, x_1)
$$
Another example with 0 divergence:
![div 4](vector-field-examples/div4.png)

### Intuition


#### 1D Case
Suppose we have a 1D vector field. 
At a point $\mathbf{x}$, it looks like this:

**Example 1**
$$
-> \mathbf{x} --> 
$$
1. The derivative is positive, since the arrows are getting longer (the current is getting stronger) at the point $\mathbf{x}$.
2. Thus, the divergence in this case is also positive.
3. Also observe that there is a positive **net outflow** at the point $\mathbf{x}$: there is more arrow leaving $\mathbf{x}$ than entering.

**Example 2**
$$
--> \mathbf{x} -> 
$$
1. The derivative is negative
2. The divergence is negative
3. There is a **net inflow** into the point $\mathbf{x}$.


**Example 3**
$$
<-- \mathbf{x} <-
$$
1. This is the first example, just flipped.
2. The derivative is still positive.
    1. The vector is getting shorter when we read it from left to right
    2. But the vector is also pointing in the negative direction, and shorter = less negative = positive derivative.
3. Thus, the div is positive.
4. There is a **net outflow** to the point $\mathbf{x}$.


**Example 4**
$$
<- \mathbf{x} <--
$$
1. This is the second example, just flipped.
2. The derivative is still negative.
3. Thus, the div is negative.
4. There is a **net inflow** to the point $\mathbf{x}$.


#### 2D and n-dimensional case
Suppose we have a two-dimensional vector field $\mathbf{F}$.

Let us draw a tiny box around $\mathbf{x}$ with side length $h$.
```
         ^
         |
    ------------
    |          |
--> |    x     | --->
    |          |
    ------------
         ^
         |
         |
```

The amount flowing out on the right side:
$$
\text{Right Outflow} \approx h \cdot F_1(x_1 + \frac{h}{2}, x_2)
$$ 
Note two things:
1. We only consider the $F_1$ component of the vector field, since the $F_2$ component runs parallel to the box's right face. We illustrate tihs on the diagram, the arrows are meant to indicate the components of the vector field crossing through the box's faces.
3. This is why the formula for divergence does not have any cross terms (e.g. $\frac{\partial F_1}{\partial x_2}$).
4. Since $h$ is small, we do not have to  consider variations in the vector field along the right face.

Amount flowing out on the top:
$$
\text{Top Outflow} \approx h \cdot F_2(x_1, x_2 + \frac{h}{2})
$$
Amount flowing in on the left side:
$$
\text{Left Inflow} \approx h \cdot F_1(x_1 - \frac{h}{2}, x_2)
$$ 
Amount flowing in on the bottom:
$$
\text{Bottom Inflow} \approx h \cdot F_2(x_1, x_2 - \frac{h}{2})
$$
Net outflow:
$$
\text{Net outflow} = \text{Out} - \text{In}
$$
$$
= \text{Right Outflow} + \text{Top Outflow} - \text{Left Inflow} - \text{Bottom Inflow}
$$
$$
= \left[\text{Right Outflow} - \text{Left Inflow}\right] + \left[\text{Top Outflow} - \text{Bottom Inflow}\right]
$$

$$
= \left[ h \cdot F_1(x_1 + \frac{h}{2}, x_2) - h \cdot F_1(x_1 - \frac{h}{2}, x_2)\right] + 
\left[ h \cdot F_2(x_1, x_2 + \frac{h}{2}) - h \cdot F_2(x_1, x_2 - \frac{h}{2})\right]
$$
Now to compute the net outflow per unit area, we divide by the area of the box $h^2$:

$$
\frac{\text{Net Outflow}}{\text{Area}}
= \frac{ h \cdot F_1(x_1 + \frac{h}{2}, x_2) - h \cdot F_2(x_1 - \frac{h}{2}, x_2)}{h^2}
+ \frac{ h \cdot F_2(x_1, x_2 + \frac{h}{2}) - h \cdot F_2(x_1, x_2 - \frac{h}{2})}{h^2}
$$
$$
= \frac{F_1(x_1 + \frac{h}{2}, x_2) - F_1(x_1 - \frac{h}{2}, x_2)}{h}
+ \frac{F_2(x_1, x_2 + \frac{h}{2}) - F_2(x_1, x_2 - \frac{h}{2})}{h}
$$

Now, take the limit as $h \rightarrow 0$:
$$
\lim_{h \rightarrow 0}\frac{\text{Net Outflow}}{\text{Area}}

= \lim_{h \rightarrow 0}\frac{F_1(x_1 + \frac{h}{2}, x_2) - F_1(x_1 - \frac{h}{2}, x_2)}{h}
+ \lim_{h \rightarrow 0}\frac{F_2(x_1, x_2 + \frac{h}{2}) - F_2(x_1, x_2 - \frac{h}{2})}{h}
$$
Recalling that we can split the limit of a sum into the sum of a limit.
$$
\boxed{
= \frac{\partial F_1}{d x_1} +
\frac{\partial F_2}{d x_2}
}
$$
Which is the divergence.

Notes:
1. The net outflow does not depend on how large the vectors in the field are, but rather how much they change at the point $\mathbf{x}$. A uniform vector field can have large vectors, but no net outflow anywhere.
2. The divergence is the trace of the Jacobian matrix

### Divergence of a scalar function times a vector field
Let $\mathbf{F} : \mathbb{R}^n \rightarrow \mathbb{R}^n$ be a vector field, and $g: \mathbb{R}^n \rightarrow \mathbb{R}$ be a scalar-valued function.

Then consider
$$
\operatorname{div} (g \mathbf{F}) (\mathbf{x}) = \sum_{i=1}^n \frac{\partial g F_i}{\partial x_i} (\mathbf{x})
$$
Using the product rule on each term in the sum:
$$
= \sum_{i=1}^n F_i(\mathbf{x})\frac{\partial g}{\partial x_i} (\mathbf{x}) + g(\mathbf{x}) \frac{\partial F_i}{\partial x_i} (\mathbf{x})
$$

$$
\boxed{\operatorname{div} (g \mathbf{F}) (\mathbf{x}) = \nabla g(\mathbf{x}) \cdot \mathbf{F}(\mathbf{x}) + g(\mathbf{x}) \operatorname{div} \mathbf{F} (\mathbf{x})} 
$$

## Curl
### Definition
The curl of a 2D vector field is:
$$
\operatorname{curl} \mathbf{F} = \frac{\partial F_2}{\partial x_1} - \frac{\partial F_1}{\partial x_2}
$$

### Intuition
Imagine dropping a massless cross into the vector field with four little paddles at each tip:
```
      <---
        o 
        |      ^
  | o---x---o  |
  v     |
        o
       -->

```
We want to compute the angular rotation (radians per second) of this cross, as the size of the cross goes to zero.

Let $r$ be the length of one of the four arms of the cross.

If there was just the bottom arm (and it was pinned at $\mathbf{x}$), the velocity at bottom paddle would be:
$$
v_{\text{bottom}} = F_1(x_1, x_2 - r)
$$
Since it would match the velocity of the vector field there, in the component perpendicular to the arm. The angular velocity would be:
$$
\omega_{\text{bottom}} = \frac{F_1(x_1, x_2 - r)}{r}
$$

Since there are four paddles, the overall angular velocity is:
$$
\omega = \frac{\omega_{\text{bottom}} + \omega_{\text{top}} + \omega_{\text{left}} + \omega_{\text{right}}}{4} 
$$

$$
= \frac{F_1(x_1, x_2 - r) - F_1(x_1, x_2 + r) - F_2(x_1 - r, x_2) + F_2(x_1 + r, x_2)}{4r}
$$

$$
= \frac{F_2(x_1 + r, x_2) - F_2(x_1 - r, x_2)}{4r} - \frac{F_1(x_1, x_2 + r)-F_1(x_1, x_2 - r)}{4r}
$$
Taking the limit as $r \rightarrow 0$:
$$
= \frac{1}{2} \left(\frac{\partial F_2}{\partial x_1} - \frac{\partial F_1}{\partial x_2}\right)
$$
$$
= \frac{1}{2} \operatorname{curl} \mathbf{F}
$$

Thus, the curl is twice the angular velocity of an infinitesimally small cross with paddles attached to it. 

The curl basically tells us if we dropped a cross into the vector field at a given point, how fast it would spin.

#### Circulation
We can also think of the curl as a measurement of the vector field circulating counterclockwise around the boxes edges, divided by the area of the box.

### Examples:
$$
\mathbf{F}(\mathbf{x}) = (-x_2, x_1)
$$
![curl 1](vector-field-examples/curl1.png)
This vector field has curl 2 everywhere.
$$
\mathbf{F}(\mathbf{x}) = (x_2, 0)
$$
![curl 2](vector-field-examples/curl2.png)
This vector field has curl -1.

$$
\mathbf{F}(\mathbf{x}) = \left(\frac{-x_2}{x_1^2 + x_2^2}, \frac{x_1}{x_1^2 + x_2^2}\right)
$$
![curl 3](vector-field-examples/curl3.png)
Although the vector field looks like it curls, it has curl 0 (except at the origin). At any point, the arrows appear to curl  counterclockwise, but since the outer arrows are smaller than the inner arrows, the tiny cross does not rotate.

$$
\mathbf{F}(\mathbf{x}) = (x_1, x_2)
$$
![curl 4](vector-field-examples/curl4.png)
No curl on this one either.


### Curl of a gradient field is zero
Suppose a vector field $\mathbf{F}$ is equal to the gradient of a scalar function $\phi$, in other words, $\mathbf{F} = \nabla \phi$ for some $\phi$.

Then 
$$
F_1 = \frac{\partial \phi}{\partial x_1}
$$
$$
F_2 = \frac{\partial \phi}{\partial x_2}
$$
$$
\operatorname{curl} \mathbf{F} = \frac{\partial F_2}{\partial x_1} - \frac{\partial F_1}{\partial x_2} 
$$
$$
= \frac{\partial}{\partial x_1} \frac{\partial \phi}{\partial x_2} - \frac{\partial}{\partial x_2} \frac{\partial \phi}{\partial x_1}
$$ 
$$
= 0
$$
since the order of partial derivatives doesn't matter.

### Curl generalization to higher dimensions
- The curl of a 2D vector field is a scalar quantity.
- In $n$ dimensions, there is a general idea of curl.
- Rotation occurs in a 2D plane. In $n$ dimensions, there are $\binom{n}{2}$ coordinate planes against which to rotate. So we can think of the curl as $\binom{n}{2}$ unique numbers.

What are these $\binom{n}{2}$ numbers? Consider the antisymmetric part of the Jacobian matrix of $\mathbf{F}$:
$$
(J - J^T)_{ij} = \frac{\partial F_i}{\partial x_j} - \frac{\partial F_j}{\partial x_i} 
$$
We can think of the curl as this anti-symmetric matrix. The  $\binom{n}{2}$ unique numbers are the part of the matrix where $i > j$. It is not called the curl, but it is like the curl. 

When $\mathbf{F} = \nabla \phi$, the Jacobian of $\mathbf{F}$ is symmetric (it is equal to the Hessian of $\phi$, which is symmetric). Then all these antisymmetric entries are zero, and we can think of the vector field $\mathbf{F}$ as curl-free.

## Comparison to Div
While $\operatorname{div}$ always uses only the derivatives on the diagonal of $\mathbf{F}$'s Jacobian, $\operatorname{curl}$ always uses only the off-diagonal cross derivatives.

# Conservative Vector Fields
## Definition
A vector field is conservative if there exists a function $\phi$ that, for any points $\mathbf{a}$, $\mathbf{b}$, and any curve between those points $C$, the line integral:
$$
\int_C \mathbf{F}(\mathbf{x}) \cdot \mathbf{dx} = \phi(\mathbf{b}) - \phi(\mathbf{a})
$$
- if $\mathbf{F}$ is a force field, this line integral is the work done by the vector field if we travel along $C$.
- $\phi$ is called the **potential**.

Also, by the fundamental theorem of calculus,

$$
\nabla \phi = \mathbf{F}
$$

## Equivalent Definitions
- $\mathbf{F}$ is conservative if and only if it is the gradient of some scalar function $\phi$.
- $\mathbf{F}$ is conservative if and only if the line integral over any closed loop is zero.

## Theorems
If $\mathbf{F}$ has zero curl everywhere, and the region has **no holes**, then the vector field is conservative.

If there are holes, zero curl does not mean conservative. For instance, curl example 3 has curl 0 everywhere except the origin, yet going in a closed loop around the origin accumulates work.

Curl is related to conservative vector fields, since the curl at a location is really a line integral over a tiny loop centered around that location, divided by its area.


# Flux/Continuity Equation
## Flux
Suppose we have a scalar-valued density function $\rho(\mathbf{x}, t)$, indicating the amount of mass (or quantity of particles) are at a given location and time.

Also suppose we have a velocity field $\mathbf{v}(\mathbf{x},t)$, which indicates how each unit of mass or particle moves.

Multiplying the density with the velocity (number of particles times how each particle moves) gives us the **flux**, a vector field telling us, at any given point, which direction mass is moving in, and how much.

$$
\mathbf{J} = \rho \mathbf{v}
$$

## Continuity Equation
Since the divergence of a vector field tells us the net outflow at a particular location (and time), the divergence of the flux tells us the net outflow of mass at a given position and time:

$$
\frac{\partial \rho}{\partial t} = - \operatorname{div} \rho \mathbf{v}
$$

Last Reviewed: 12/26/26
