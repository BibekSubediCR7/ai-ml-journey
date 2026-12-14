# Calculus and Optimization

Training a model means finding the parameters that make its error as small as possible. **Optimization** is that search, and **calculus** tells us which direction to search in.

## How the maths topics connect

```
Statistics → Probability → Linear Algebra → Calculus → Optimization → ML / DL
```

- **Linear algebra** describes the model.
- **Calculus** measures how the error changes when the model's parameters change.
- **Optimization** uses that to improve the parameters step by step.

## Derivatives: the rate of change

The derivative $f'(x)$ is the slope of $f$ at $x$. It says how fast $f$ changes as $x$ changes.

| Rule | Formula |
|------|---------|
| Power | $\frac{d}{dx} x^n = n x^{n-1}$ |
| Constant | $\frac{d}{dx} c = 0$ |
| Sum | $(f + g)' = f' + g'$ |
| Product | $(fg)' = f'g + fg'$ |
| Chain | $\frac{d}{dx} f(g(x)) = f'(g(x))\, g'(x)$ |

The **chain rule** is what makes backpropagation in neural networks possible.

## Partial derivatives and the gradient

A model has many parameters, so we differentiate with respect to one at a time and hold the others fixed. These are **partial derivatives**.

Collected together, they form the **gradient**:

$$\nabla L = \left[ \frac{\partial L}{\partial w_1}, \frac{\partial L}{\partial w_2}, \dots \right]$$

The gradient points in the direction where the loss **increases fastest**.

## Gradient descent

To minimise the loss, step *against* the gradient:

$$w \leftarrow w - \eta \, \nabla L(w)$$

The **learning rate** $\eta$ controls the step size:
- **Too small:** training is very slow.
- **Too large:** steps overshoot the minimum and may never converge.

## Minima and convexity

- A **minimum** is where the gradient is zero: the slope is flat.
- **Convex** functions, like the squared-error loss of linear regression, have one **global minimum**, so gradient descent will find it.
- **Non-convex** functions, like neural network losses, have many **local minima** and saddle points. Finding a good solution is harder.

## Interview questions

1. Why do we move in the direction of the *negative* gradient?
2. What happens if the learning rate is too high? Too low?
3. Why is the chain rule essential for training neural networks?
4. What is the difference between a convex and a non-convex loss, and why does it matter?
5. Linear regression has a closed-form solution. Why use gradient descent at all?

## Files

| # | File | Open |
|---|------|------|
| 01 | Optimization (lecture notes) | [PDF](01_Optimization_Notes.pdf) |
| 02 | Differentiation (lecture notes) | [PDF](02_Differentiation_Notes.pdf) |
