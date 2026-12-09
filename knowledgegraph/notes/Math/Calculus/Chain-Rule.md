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
f(x(t), y(t)) \tag{2}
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

ABOVE HERE IS GOLDEN

## Proof
We will prove the case where $f$ has two inputs.

By definition, the derivative of $f$ with respect to $t$ is
$$
\frac{df}{dt} = \lim_{h \rightarrow 0} \frac{f(x(t+h), y(t+h)) - f(x(t), y(t))}{h}
$$
$$
= \lim_{h \rightarrow 0} \left[ \frac{f(x(t+h), y(t+h)) - f(x(t + h), y(t))}{h} + \frac{f(x(t+h), y(t)) - f(x(t), y(t))}{h} \right]
$$
$$
= \lim_{h \rightarrow 0}\frac{f(x(t+h), y(t+h)) - f(x(t + h), y(t))}{h} + \lim_{h \rightarrow 0}\frac{f(x(t+h), y(t)) - f(x(t), y(t))}{h}
$$
$f$ is a function of two inputs. We can define a single variable functions from $\mathbb{R} \rightarrow \mathbb{R}$, resulting from fixing the first input at $x=x(t+h)$:
$$
f_{x=x(t+h)}(y) \triangleq f(x(t+h), y)
$$
Similarly, we can define
$$
f_{y=y(t)}(x) \triangleq f(x, y(t))
$$
The motivation for this is to apply the single-variable chain rule to these functions. We can rewrite $\frac{df}{dt}$ as:
$$
= \lim_{h \rightarrow 0}\frac{f_{x=x(t+h)}(y(t+h)) - f_{x=x(t+h)}(y(t))}{h} + \lim_{h \rightarrow 0}\frac{f_{y=y(t)}(x(t+h)) - f_{y=y(t)}(x(t))}{h}
$$

### Lemma
$$
\lim_{h \rightarrow 0}\frac{f_{x=x(t+h)}(y(t+h)) - f_{x=x(t+h)}(y(t))}{h} = \lim_{h \rightarrow 0}\frac{f_{x=x(t)}(y(t+h)) - f_{x=x(t)}(y(t))}{h} 
$$
Where
$$
f_{x=x(t)}(y) \triangleq f(x(t), y)
$$
We use an epsilon-delta proof. Given $\epsilon$, find $\delta$ such that 
$$|h - 0| < \delta \Rightarrow $$
$$
\left| \frac{f_{x=x(t+h)}(y(t+h)) - f_{x=x(t+h)}(y(t))}{h} - L\right| < \epsilon
$$
$$
\left| \frac{\left[f_{x=x(t+h)}(y(t+h)) - f_{x=x(t)}(y(t+h))\right] - \left[f_{x=x(t+h)}(y(t)) - f_{x=x(t)}(y(t))\right]}{h} + \frac{f_{x=x(t)}(y(t+h)) - f_{x=x(t)}(y(t))}{h} - L\right| < \epsilon
$$





## Intuition behind the Law of Total Derivative.
Let us look at equation (2).

One intuitive way to compute the derivative of $f$ at $t$:

1. Linearize all functions in the equation, make them affine functions around $t$'s representation in different input domains.

    a. We linearize $x(t)$ and $y(t)$ around $t$
    
    b. We linearize $f$ around $(x(t), y(t))$.

2. Move one unit in $t$

3. See how much that affects $f_{\text{aff}}$

Then we make the argument that locally $x(t)$, $y(t)$, and $f$ are all affine, because any function with a derivative is locally affine. Or at least, the derivative of $f$ at $t$ should be the same as the derivative of its affine approximation around $t$.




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




# Orarni
Now, we compute the derivative:
$$
\frac{df}{dt} = \lim_{h \rightarrow 0} \frac{f\left(x(t+h), y(t+h)\right) - f\left(x(t), y(t)\right)}{h}
$$
Substituting Equation (2) in:
$$
= \lim_{h \rightarrow 0} \frac{f\left(x(t), y(t) \right) +  \frac{df}{dx}\frac{dx}{dt} h + \frac{df}{dy}  \frac{dy}{dt} h - f\left(x(t), y(t)\right)}{h}
$$
$$
= \lim_{h \rightarrow 0} \frac{\frac{df}{dx}\frac{dx}{dt} h + \frac{df}{dy}  \frac{dy}{dt} h}{h}
$$
$$
\boxed{
\frac{df}{dx}\frac{dx}{dt} + \frac{df}{dy}  \frac{dy}{dt}}
$$

## Connection to Neural Networks
If we imagine computing $f$ as a computation graph, and imagine computing the derivative of $f$ with respect to $t$ through backpropogation, we must sum the contributions from both paths from $f$ to $t$. In other words, if we broadcast something (e.g. $t$) in the forward pass, we must sum in the backward pass.