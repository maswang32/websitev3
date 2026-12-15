# Univariate Chain Rule

## Definition
Let $f$ and $g$ be functions from $\mathbb{R} \rightarrow \mathbb{R}$.

Then:
$$
\left(f \circ g \right)' (t) = f'\left(g(t)\right)g'(t)
$$
Or, in Liebniz notation, define $x = g(t)$, $y = f(x)$. Then
$$
\frac{dy}{dt} = \frac{dy}{dx} \frac{dx}{dt}
$$

Since $\frac{dy}{dt}$ is a function of $t$, we can write the function evaluated at a point $t$ as:
$$
\frac{dy}{dt} (t) = \frac{dy}{dx}\left(x(t)\right) \frac{dx}{dt}(t)
$$


## Proof
### Special 'Non-zero' Case
Let us consider the case where $g(t+h) - g(t)$ is always nonzero when $h$ is in a neighborhood around $0$. This case allows us to state the proof more cleanly.

Formally, suppose there exists some $\epsilon > 0$, such that $h \in (-\epsilon, \epsilon) \setminus \{ 0 \} \Rightarrow g(t+h) - g(t) \neq 0$.

Then we can write
$$
(f \circ g)'(t) = \lim_{h \rightarrow 0}\frac{f(g(t + h)) - f(g(t))}{h}
$$
$$
= \lim_{h \rightarrow 0}\frac{f(g(t + h)) - f(g(t))}{g(t+h) - g(t)} \cdot \frac{g(t+h) - g(t)}{h} \tag{1}
$$
We can write this as the product of limits as long as both exist, which we will show to be the case.
$$
= \lim_{h \rightarrow 0}\frac{f(g(t + h)) - f(g(t))}{g(t+h) - g(t)} \cdot \lim_{h \rightarrow 0} \frac{g(t+h) - g(t)}{h}
$$
Let $k = g(t + h) - g(t)$. Then we have 
$$
= \lim_{h \rightarrow 0}\frac{f(g(t) + k) - f(g(t))}{k} \cdot \lim_{h \rightarrow 0} \frac{g(t+h) - g(t)}{h}
$$
As $h \rightarrow 0$, $k \rightarrow 0$ by continuity of $g(t + h) - g(t)$. So, we can write:
$$
= \lim_{k \rightarrow 0}\frac{f(g(t) + k) - f(g(t))}{k} \cdot \lim_{h \rightarrow 0} \frac{g(t+h) - g(t)}{h}
$$
By definition of derivative, we have that:
$$
= f'(g(t))g'(t)
$$

### The General Case
We may not always be in the special case. Formally, it is possible that there exists **no** $\epsilon > 0$, such that $h \in (-\epsilon, \epsilon) \setminus \{ 0 \} \Rightarrow g(t+h) - g(t) \neq 0$.

In this case, the left fraction $ \frac{f(g(t + h)) - f(g(t))}{g(t+h) - g(t)} $ in equation (1) is not always defined.

To get around this, we define an auxilary function that takes the place of this left fraction.

#### Auxilary Function $\phi$
Define a function
$$
\phi(k) = 
\begin{cases}
\frac{f(g(t) + k) - f(g(t))}{k} & \text{if } k \neq 0 \\
f'(g(t)) & \text{if } k = 0
\end{cases}
$$


Observe that 
$$
\phi(g(t + h) - g(t)) = 
\begin{cases}
\frac{f(g(t + h)) - f(g(t))}{g(t+h) - g(t)} & \text{if } g(t+h) - g(t) \neq 0 \\
f'(g(t)) & \text{if } g(t+h) - g(t) = 0 \\
\end{cases}
$$

Which is equal to the left fraction when $g(t + h) - g(t) = 0$, and equal to $f'(g(t))$ otherwise.

Also, observe that $\phi(k)$ is continuous at $k=0$: 
1. Assume that $f'(g(t))$ exists.
2. By definition of derivative, $\lim_{k \rightarrow 0} \frac{f(g(t) + k) - f(g(t))}{k} = f'(g(t))$
3. By definition of $\phi$, this implies that $\lim_{k \rightarrow 0} \phi(k) = \phi(0)$, thus making $\phi$ equal to its limit (and thus continuous) at 0.

#### Proof Body - The General Case
Returning to our expression for the derivative:
$$
(f \circ g)'(t) = \lim_{h \rightarrow 0}\frac{f(g(t + h)) - f(g(t))}{h}
$$
Inserting $\phi(g(t+h) - g(t))$ for where the left fraction would be:
$$
= \lim_{h \rightarrow 0} \phi(g(t + h) - g(t)) \cdot \frac{g(t+h) - g(t)}{h}
$$
In the previous step, you can verify that $f(g(t + h)) - f(g(t)) = \phi(g(t + h) - g(t)) \cdot (g(t+h) - g(t))$.

Splitting up into the product of two limits, later showing that both of them exist:
$$
= \lim_{h \rightarrow 0} \phi(g(t + h) - g(t)) \cdot \lim_{h \rightarrow 0} \frac{g(t+h) - g(t)}{h}
$$
For the first limit, as $h \rightarrow 0$:
- $\Rightarrow g(t + h) - g(t) \rightarrow 0$ (continuity of $g$ at $t$)
- $\Rightarrow \phi(g(t + h) - g(t)) \rightarrow \phi(0)$, since a) the input to $\phi$ approaches zero, and b) $\phi$ is continuous at $0$ (shown previously).

Our expression becomes:
$$
= \phi(0) \cdot \lim_{h \rightarrow 0} \frac{g(t+h) - g(t)}{h}
$$
By definition, this equals:
$$
\boxed{
f'(g(t))g'(t)}
$$

## Interpretation
### Experiment 1
Imagine the plot of the function $f(x)$. 

Imagine starting at $x=0$ and moving along the x axis at a speed of 1 meters per second. Let $t$ be the elapsed time (we have $x=t$).

The derivative $f'(x)$ would tell you how many meters per second you are moving in the up direction at any point $x$ (or equivalently at any time $t$).

### Experiment 2
Now imagine the same experiment, but you move rightward at 3 m/s. Then your position is given by

$$
f(3t)
$$

We have from the linearity of derivatives:
$$
f'(3t) = 3f'(t)
$$
The chain rule interpretation is that since you are moving 3 times faster, your rate of change upwards/downwards is amplified 3x.


### Experiment 3
Now imagine your position along the $x$-axis is determined by an arbitrary function $x(t)$. Your rate of change upward or downwards is at any given time is going to be determined by
1. How much the function slopes up or down, at the position you are at, which is $f'(x(t))$
2. How fast you are moving along the function, which is $x'(t)$.

These two multiply together, giving $\left(f\left(x(t)\right)\right)' = f'(x(t))x'(t)$.

You can think of $x'(t)$ as 'boosting' or 'multiplying' the derivative at that point. If you move faster in the $x$ direction, your rate of change in the $y$ direction will be proportionately magnified, compared to experiment 1.

In fact, the linearity of derivatives is a special case of the chain rule where the 'boosting function' x(t) is uniform.

### Same Point, Different Input Domains
The two derivative functions in the chain rule are essentially being evaluated at the same point, just translated between different input domains. 

For instance, in the examples above, we evaluate derivatives at time $t$ and position $x(t)$.

In general, this is true for all chain rules, when we chain long expressions of composed functions together, and when we use the multivariate chain rule.


# Multivariate Chain Rule

## Definition / Total Derivative
The multivariate chain rule combines the multiplicative aspect of the chain rule with another idea called the **Total Derivative**. The setup is that we have a function $f$ with multiple inputs. These inputs depend on a variable $t$:
$$
f(x(t), y(t))
$$
The idea is that we must consider all of the ways $t$ can influence $f$, and sum across them:
$$
\frac{df}{dt} = \frac{df}{dy} \frac{dy}{dt} + \frac{df}{dx} \frac{dx}{dt}
$$
This is the multivariate chain rule.
More generally,
$$
\frac{d}{dt} f(x_1(t), \ldots , x_d(t)) = \frac{df}{dx_1} \frac{dx_1}{dt} + \cdots + \frac{df}{dx_d} \frac{dx_d}{dt}
$$

## Proof
### Part 1 - Getting the Expression
The expression for the derivative is:
$$
\frac{df}{dt} = \lim_{h\rightarrow 0} \frac{f(\mathbf{x}(t + h)) - f(\mathbf{x}(t))}{h}
$$
Where $\mathbf{x}(t) = \left[x_1(t), \ldots, x_d(t) \right]$.

Now let us rewrite this as:
$$
\lim_{h\rightarrow 0} \frac{Df(\mathbf{v}) - \epsilon}{h}
$$
Where
- $\mathbf{v} = \mathbf{x}(t + h) - \mathbf{x}(t)$
- $Df$ is the derivative of $f$ at $\mathbf{x}(t)$, as defined in our notes on derivatives.
- An scalar error term $\epsilon = Df(\mathbf{v}) - \left[f\left(\mathbf{x}(t + h)\right)- f\left(\mathbf{x}(t)\right)\right] $

We can expand this into two terms:
$$
\lim_{h\rightarrow 0} \frac{Df(\mathbf{v})}{h} -
\lim_{h\rightarrow 0} \frac{\epsilon}{h}
$$
$Df(\mathbf{v})$ is a matrix-vector multiplication, and we can write it as such:
$$
\lim_{h\rightarrow 0} \frac{Df_1 v_1 + \cdots + Df_d v_d}{h} -
\lim_{h\rightarrow 0} \frac{\epsilon}{h}
$$
Now from the theorem in our notes on multivariate derivatives, $Df$ is the matrix of partial derivatives. Therefore, we can write:
$$
=\lim_{h\rightarrow 0} \frac{\frac{df}{dx_1}v_1 + \cdots + \frac{df}{dx_d}v_d}{h} -
\lim_{h\rightarrow 0} \frac{\epsilon}{h}
$$
$$
= \lim_{h\rightarrow 0} \frac{df}{dx_1}\frac{v_1}{h} + \cdots + \lim_{h\rightarrow 0}\frac{df}{dx_d}\frac{v_d}{h} -
\lim_{h\rightarrow 0} \frac{\epsilon}{h}
$$
$$
= \lim_{h\rightarrow 0} \frac{df}{dx_1}\frac{x_1(t+h) - x_1(t)}{h} + \cdots + \lim_{h\rightarrow 0}\frac{df}{dx_d}\frac{x_d(t+h) - x_d(t)}{h} -
\lim_{h\rightarrow 0} \frac{\epsilon}{h}
$$

$$
= \frac{df}{dx_1}\lim_{h\rightarrow 0} \frac{x_1(t+h) - x_1(t)}{h} + \cdots + \frac{df}{dx_d}\lim_{h\rightarrow 0}\frac{x_d(t+h) - x_d(t)}{h} -
\lim_{h\rightarrow 0} \frac{\epsilon}{h}
$$
By the single-variable definition of a derivative, this is:
$$
\boxed{
\frac{df}{dt} = \frac{df}{dx_1}\frac{dx_1}{dt} + \cdots + \frac{df}{dx_d}\frac{dx_d}{dt} -
\lim_{h\rightarrow 0} \frac{\epsilon}{h}}
$$
The expression is in the form that we want, except for the error term on the right. To complete the proof, it suffices to show that this error term goes to zero.

### Part 2 - Proving the Error Term goes to Zero

#### a - Motivation
We want to do something like this:
$$
\lim_{h \rightarrow 0} \frac{\epsilon}{\lVert \mathbf{v} \rVert} \frac{\lVert \mathbf{v} \rVert}{h}
$$
And argue that the left term goes to zero by the definition of the multivariate derivative, and that the right term is something finite. However, $\lVert \mathbf{v} \rVert$ may be 0. So, as in the single-variable case, we employ an auxilary function.

#### b - Defining an auxilary function
$$
\phi(h) =
\begin{cases}
\frac{\epsilon}{\lVert \mathbf{x}(t + h) - \mathbf{x}(t) \rVert} & \text{if } \lVert \mathbf{x}(t + h) - \mathbf{x}(t) \rVert \neq 0 \\
0 & \text{if } \lVert {x}(t + h) - \mathbf{x}(t) \rVert = 0
\end{cases}
$$

#### c - Writing the error term using the auxilary function
Now:
$$
\frac{\epsilon}{h} = \phi(h) \frac{\lVert \mathbf{x}(t + h) - \mathbf{x}(t) \rVert}{h} 
$$
**Observe that this equality holds:**
- If $\lVert \mathbf{x}(t + h) - \mathbf{x}(t) \rVert \neq 0$, the fractions cancel.
- If $\lVert \mathbf{x}(t + h) - \mathbf{x}(t) \rVert = 0$:
    - The left-hand side equals zero since $\epsilon = 0$, which we can observe from the definition of $\epsilon$.
    - The right-hand side equals zero since $\phi(h) = 0$ by definition, and the norm is equal to zero.

#### d - Showing the error term goes to zero
Taking the limit of both sides, we have that
$$
\lim_{h \rightarrow 0} \frac{\epsilon}{h} =  \lim_{h \rightarrow 0}\phi(h) \frac{\lVert \mathbf{x}(t + h) - \mathbf{x}(t) \rVert}{h} 
$$

Let us show that the right limit equals zero.

**i) Showing the left term is zero**

Observe that $\lim_{h \rightarrow 0} \phi(h) = 0$:
- In $\phi$'s first case, $\phi(h) \rightarrow 0$ by the definition of multivariable differentiability.
- In $\phi$'s second case, $\phi(h) = 0$ by definition.

**ii) Showing the right term is finite**

$$
\lim_{h \rightarrow 0} \frac{\lVert \mathbf{x}(t + h) - \mathbf{x}(t) \rVert}{h}$$
$$
= \lim_{h \rightarrow 0} \left\lVert \frac{ \mathbf{x}(t + h) - \mathbf{x}(t)}{h} \right\rVert$$
$$
= \lim_{h \rightarrow 0} \sqrt{\sum_{i=1}^d \left(\frac{ \mathbf{x}_i(t + h) - \mathbf{x}_i(t)}{h}\right)^2}
$$
$$
= \sqrt{\sum_{i=1}^d  \left(\lim_{h \rightarrow 0}\frac{ \mathbf{x}_i(t + h) - \mathbf{x}_i(t)}{h}\right)^2}
$$
$$
= \sqrt{\sum_{i=1}^d  \left(\frac{d x_i}{d t}\right)^2}
$$
Which is finite.

Thus, 
$$
\lim_{h \rightarrow 0} \frac{\epsilon}{h} =  \lim_{h \rightarrow 0}\phi(h) \frac{\lVert \mathbf{x}(t + h) - \mathbf{x}(t) \rVert}{h} = 0
$$
and we have shown that the error term goes to zero.

## Intuition behind the Law of Total Derivative

### 1. Using Affine Approximations


#### a - Approach

Consider 

$$
f(x(t), y(t))
$$

One intuitive way to compute the derivative of $f$ at $t$:

1. Linearize all functions in the equation:
    - $f_{\text{aff}}$ is $f$ linearized around $\left(x(t), y(t)\right)$.
    - $x_{\text{aff}}, y_{\text{aff}}$ are the functions $x$ and $y$ linearized around $t$.

2. Move $t$ by one unit.

3. See how much that affects the output.

#### b - Justification
The derivative of $f$ at $t$ is supposed to approximate the change in $f$ divided by the change in $t$ at a given point, when $\Delta t$ is very small (approaching zero).

For an affine function, this ratio is constant no matter how small or large ${\Delta t}$, and can be computed if we apply a unit change to $t$.

Also, $f$ and its affine approximation around the point $t$ will have the same derivative at the point $t$.

Not justified: that the affine approximation of $f$ as a function of $t$ is a composition of $f_{\text{aff}}$, $x_{\text{aff}}$, $y_{\text{aff}}$.



#### c - Execution

Doing this:
$$
f_{\text{aff}}(x_{\text{aff}}(t+1), y_{\text{aff}}(t+1)) - f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))
$$
$$
= f_{\text{aff}}(x_{\text{aff}}(t) + \frac{dx}{dt}, y_{\text{aff}}(t) + \frac{dy}{dt}) - f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))
$$
We see that a unit change in $t$ affects both inputs to $f_{\text{aff}}$.

We can add and subtract a term to turn this difference into two differences:
$$
= \left[f_{\text{aff}}(x_{\text{aff}}(t) + \frac{dx}{dt}, y_{\text{aff}}(t) + \frac{dy}{dt})
- f_{\text{aff}}(x_{\text{aff}}(t) + \frac{dx}{dt}, y_{\text{aff}}(t)) \right]
$$
$$
+ \left[f_{\text{aff}}(x_{\text{aff}}(t) + \frac{dx}{dt}, y_{\text{aff}}(t))
- f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))\right]
$$

Since $f_{\text{aff}}$ is affine, the differences can be evaluated easily.

In the first difference, we shift the y-input to $f_{\text{aff}}$ by $\frac{dy}{dt}$, resulting in a change of $\frac{df}{dy}\frac{dy}{dt}$. Due to the fact that $f_{\text{aff}}$ is affine, the change in $f_{\text{aff}}$ is independent of the value of the x-input, which happens to be $x_{\text{aff}}(t) + \frac{dx}{dt}$ instead of $x_{\text{aff}}(t)$.

In the second difference, we shift the first input to $f_{\text{aff}}$ by $\frac{dx}{dt}$, resulting in a change of $\frac{df}{dx}\frac{dx}{dt}$.

This results in an overall change in $f_{\text{aff}}$ of:
$$
= \frac{df}{dy}\frac{dy}{dt} + \frac{df}{dx}\frac{dx}{dt}
$$
Which is the derivative.

#### d - Connnection to the Difference Property of Affine Functions
As an illustrative step, we can rewrite the first difference: 
$$
\left[f_{\text{aff}}(x_{\text{aff}}(t) + \frac{dx}{dt}, y_{\text{aff}}(t) + \frac{dy}{dt})
- f_{\text{aff}}(x_{\text{aff}}(t) + \frac{dx}{dt}, y_{\text{aff}}(t)) \right] = 
$$
$$
\left[f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t) + \frac{dy}{dt})
- f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t)) \right]
$$
Which is justified by the difference property of affine functions, mentioned in our notes on affine functions.
Thus showing that 
$$
f_{\text{aff}}(x_{\text{aff}}(t) + \frac{dx}{dt}, y_{\text{aff}}(t) + \frac{dy}{dt}) - f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))
$$
$$
= \left[f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t) + \frac{dy}{dt})
- f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t)) \right]
$$
$$
+ \left[f_{\text{aff}}(x_{\text{aff}}(t) + \frac{dx}{dt}, y_{\text{aff}}(t))
- f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))\right]
$$
In other words, that the two changes to the input to $f_{\text{aff}}$ can be summed on the output side instead of the input side, which is the superposition property of affine functions when the two difference vectors are $[\frac{dx}{dt}, 0]$ and $[0, \frac{dy}{dt}]$.




### 2. Using Perturbations
Let us imagine perturbing $t$ by a small amount $h$.
$$
f(x(t + h), y(t + h))
$$
And let us see what happens to the output. $h$ is very small, which allows us to make some approximations, like functions being locally affine.

First, on the $x(t)$ and $y(t)$ side. If $h$ is small, we can make the approximations:
$$
x(t + h) \approx x(t) + \frac{dx}{dt} h
$$
$$
y(t + h) \approx y(t) + \frac{dy}{dt} h
$$
Since locally (and as $h \rightarrow 0$), $x$ and $y$ are approximately affine.

This implies
$$
f\left(x(t + h), y(t + h)\right) \approx
f\left(x(t) + \frac{dx}{dt} h, y(t) +  \frac{dy}{dt} h \right)
$$
$$
\approx f\left(x(t), y(t) +  \frac{dy}{dt} h \right) +  \frac{df}{dx}\big|_{y = y(t) + \frac{dy}{dt} h}\frac{dx}{dt} h
$$
$$
\approx f\left(x(t), y(t) +  \frac{dy}{dt} h \right) +  \frac{df}{dx}\big|_{y = y(t)}\frac{dx}{dt} h
$$
$$
= f\left(x(t), y(t) \right) +  \frac{df}{dx}\frac{dx}{dt} h + \frac{df}{dy}  \frac{dy}{dt} h
$$
We have increased the input $t$ by $h$, and the output has increased by $ \frac{df}{dx}\frac{dx}{dt} h + \frac{df}{dy}  \frac{dy}{dt} h$. We can therefore say that the derivative is $\frac{df}{dx}\frac{dx}{dt} + \frac{df}{dy}  \frac{dy}{dt}$.


## Connection to Neural Networks
If we imagine computing $f$ as a computation graph, and imagine computing the derivative of $f$ with respect to $t$ through backpropogation, we must sum the contributions from both paths from $f$ to $t$. In other words, if we broadcast something (e.g. $t$) in the forward pass, we must sum in the backward pass.

Last Reviewed: 12/14/2026
