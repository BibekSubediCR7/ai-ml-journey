# Linear Regression

Linear regression predicts a number by fitting a straight line (or, with several features, a flat plane or hyperplane) through the data.

## The idea

**Simple linear regression** uses one feature:

$$\hat{y} = mx + b$$

**Multiple linear regression** uses many features:

$$\hat{y} = \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \dots + \beta_n x_n$$

"Fitting" means choosing the coefficients that make the **sum of squared errors** $\sum (y_i - \hat{y}_i)^2$ as small as possible. This is called Ordinary Least Squares (OLS).

## How the coefficients are found

**Simple (closed form):**

$$m = \frac{\sum (x_i - \bar{x})(y_i - \bar{y})}{\sum (x_i - \bar{x})^2}, \qquad b = \bar{y} - m\bar{x}$$

**Multiple (normal equation):** add a column of 1s to $X$ for the intercept, then

$$\beta = (X^T X)^{-1} X^T y$$

Both are implemented from scratch in the notebooks below.

## Assumptions

1. **Linearity:** the relationship between features and target is roughly linear.
2. **Independent errors:** one prediction's error doesn't depend on another's.
3. **Constant error variance (homoscedasticity):** errors are spread evenly across predictions.
4. **Normally distributed errors:** this matters mainly for confidence intervals.
5. **No strong multicollinearity:** features aren't near-copies of each other.

## Evaluating a regression model

| Metric | Formula | What it tells you |
|--------|---------|-------------------|
| **MAE** | $\frac{1}{n}\sum \lvert y - \hat{y} \rvert$ | Average error, in the target's units. Robust to outliers. |
| **MSE** | $\frac{1}{n}\sum (y - \hat{y})^2$ | Punishes large errors heavily. Units are squared. |
| **RMSE** | $\sqrt{MSE}$ | Like MSE, but back in the target's units. |
| **R²** | $1 - \frac{SS_{res}}{SS_{tot}}$ | Share of the target's variance the model explains (1 is perfect). |
| **Adjusted R²** | $1 - \frac{(1 - R^2)(n - 1)}{n - k - 1}$ | R² with a penalty for each extra feature $k$. |

**Why adjusted R² matters:** plain R² never goes down when you add a feature, even a useless one. Adjusted R² only goes up if the new feature actually helps.

## What the notebooks show

**Placement data** (CGPA → salary package, 200 students):
- Simple linear regression gives roughly **m = 0.558** and **b = −0.896**. The from-scratch version produces the same line as scikit-learn.
- On the test set: **MAE 0.288, RMSE 0.348, R² 0.781**.
- Adding a **random noise feature** leaves R² essentially unchanged (0.781), but **adjusted R² drops** (0.775 → 0.769). This is the penalty working.
- Adding a **genuinely related feature** raises both R² (0.800) and adjusted R² (0.789).

**Diabetes data** (10 features, 442 patients):
- The from-scratch normal-equation model reaches **R² 0.4399**. This matches scikit-learn's `LinearRegression` to many decimal places, and the coefficients match too.

## When to use it

**Good for:**
- a fast, explainable baseline
- relationships that are roughly linear
- cases where you need to explain *how much* each feature matters

**Not good for:**
- strongly non-linear relationships
- data with many outliers, because squared error is sensitive to them
- highly correlated features, unless you add regularisation (Ridge or Lasso)

## Interview questions

1. What does OLS minimise, and why squared errors rather than absolute errors?
2. Why can R² increase when you add a useless feature, and how does adjusted R² fix this?
3. When would you choose MAE over RMSE?
4. What problem does multicollinearity cause, and how would you detect it?
5. What makes the normal equation impractical for very large datasets, and what is used instead?

## Files

| # | File | Open |
|---|------|------|
| 01 | Simple Linear Regression (lecture notes) | [PDF](01_Simple_Linear_Regression_Notes.pdf) |
| 02 | Simple Linear Regression with scikit-learn | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BibekSubediCR7/ai-ml-journey/blob/main/Machine%20Learning/02_Linear_Regression/02_Simple_Linear_Regression_Sklearn.ipynb) |
| 03 | Simple Linear Regression from scratch | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BibekSubediCR7/ai-ml-journey/blob/main/Machine%20Learning/02_Linear_Regression/03_Simple_Linear_Regression_From_Scratch.ipynb) |
| 04 | Regression metrics: MAE, MSE, RMSE, R², adjusted R² | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BibekSubediCR7/ai-ml-journey/blob/main/Machine%20Learning/02_Linear_Regression/04_Regression_Metrics.ipynb) |
| 05 | Multiple Linear Regression with a 3D plot | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BibekSubediCR7/ai-ml-journey/blob/main/Machine%20Learning/02_Linear_Regression/05_Multiple_Linear_Regression.ipynb) |
| 06 | Multiple Linear Regression from scratch (normal equation) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/BibekSubediCR7/ai-ml-journey/blob/main/Machine%20Learning/02_Linear_Regression/06_Multiple_Linear_Regression_From_Scratch.ipynb) |

Dataset: [`placement.csv`](placement.csv) (CGPA and salary package for 200 students).
