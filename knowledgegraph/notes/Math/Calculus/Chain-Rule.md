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

Formally, there exists some $\epsilon > 0$, such that $h \in (-\epsilon, \epsilon) \setminus \{ 0 \} \Rightarrow g(t+h) - g(t) \neq 0$.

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

#### Proof - The General Case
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

In the examples above, we evaluate derivatives at time $t$ and position $x(t)$.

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
\lim_{h\rightarrow 0} \frac{\frac{df}{dx_1}v_1 + \cdots + \frac{df}{dx_d}v_d}{h} -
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




## Intuition behind the Law of Total Derivative.

### Explanation 1: Linearize, then move one unit.

Let us look at this equation:
$$
f(x(t), y(t))
$$
The derivative of $f$ at $t$ is supposed to approximate the change in $f$ given a unit change in $t$.

One intuitive way to compute the derivative of $f$ at $t$:

1. Linearize all functions in the equation, replace with affine approximations $f_{\text{aff}}, x_{\text{aff}}, y_{\text{aff}}$.

2. These affine approximations are centered around around $t$'s representation in different input domains.

    a. We linearize $x(t)$ and $y(t)$ around $t$
    
    b. We linearize $f$ around $(x(t), y(t))$.

2. Move one unit in $t$

3. See how much that affects $f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))$.

$f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))$ is a composition of affine functions, and thus affine. Therefore, the change in $f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))$ divided by the change in $t$ is constant. Moving $t$ by one unit and observing the change on the output side computes this constant ratio.

This ratio is also the derivative of $f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))$ with respect to $t$, which is defined as the change in the output divided by the change in $t$ as $t$ gets small.

Thus, this will give us the derivative of $f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))$.

Then we argue that locally $x(t)$, $y(t)$, and $f$ are all affine, because any function with a derivative is locally affine, so computing the derivative of $f_{\text{aff}}(x_{\text{aff}}(t), y_{\text{aff}}(t))$ is the same as computing the derivative of $f(x(t), y(t))$.

ABOVE HERE IS GOLDEN

### Explanation 2: Linearize, then move one unit.


Looking closer:
1. When we linearize $x(t)$ and $y(t)$ and move one unit in $t$, it causes a change $(dx, dy)$ to the input of $f_{\text{aff}}$

2. How does this affect $f$? We can think of measuring two displacements:

    $$
    f\left(x(t) + dx, y(t) + dy\right) - f\left(x(t), y(t)\right) 
    $$
    $$
    = d_1 + d_2
    $$
    Where
    $$
    d_1 = f\left(x(t) + dx, y(t) + dy\right) - f\left(x(t) + dx, y(t)\right)
    $$
    $$
    d_2 = f\left(x(t) + dx, y(t)\right) - f\left(x(t), y(t)\right)
    $$
    
In other words, we can think of the change in $f$ as the sum of two displacements: First, we move $x$ by $dx$, then we move $y$ by $dy$. We start at $f(x(t), y(t))$ and up at $f(x(t) + dx, y(t) + dx)$. We stop by $f\left(x(t) + dx, y(t)\right)$ along the way.


3. However, since $f$ is affine (picture a plane), the slope of $f$ is the same everywhere: a change in $dx$ has the same effect on $f$ regardless of where $x$ and $y$ are, and same with $dy$. 


### Rough Proof
Let us imagine perturbing $t$ by a small amount $h$.
$$
f(x(t + h), y(t + h))
$$
And let us see what happens to the output. We will eventually take the limit as $h \rightarrow 0$. This allows us to make some approximations, like functions being locally affine.

First, on $x(t)$ and $y(t)$ side. If $h$ is small, we can make the approximations:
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
Now 
$$
= f\left(x(t), y(t) +  \frac{dy}{dt} h \right) +  \frac{df}{dx}\frac{dx}{dt} h
$$
$$
= f\left(x(t), y(t) \right) +  \frac{df}{dx}\frac{dx}{dt} h + \frac{df}{dy}  \frac{dy}{dt} h
$$
We have increased the input $t$ by $h$, and the output has increased by $ \frac{df}{dx}\frac{dx}{dt} h + \frac{df}{dy}  \frac{dy}{dt} h$. We can therefore say that the derivative is $\frac{df}{dx}\frac{dx}{dt} + \frac{df}{dy}  \frac{dy}{dt}$.


## Connection to Neural Networks
If we imagine computing $f$ as a computation graph, and imagine computing the derivative of $f$ with respect to $t$ through backpropogation, we must sum the contributions from both paths from $f$ to $t$. In other words, if we broadcast something (e.g. $t$) in the forward pass, we must sum in the backward pass.