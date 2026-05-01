# Linear Regression using Gradient Descent

## Overview
This project demonstrates Linear Regression implemented using Gradient Descent. It also compares the results with the closed-form solution (Ordinary Least Squares) from `sklearn`.

The main objective is to understand how Gradient Descent iteratively converges to the best-fit line without using matrix inversion.

---

## Closed-form Solution
The closed-form solution for Linear Regression is given as:

$$
\theta = (X^T X)^{-1} X^T y
$$

This method directly computes the optimal parameters in a single step. However, it involves matrix inversion, which becomes computationally expensive as the number of features increases due to high time complexity and heavy linear algebra operations.

---

## Gradient Descent
Gradient Descent is an iterative optimization algorithm used to overcome this limitation.

It works by:
- Initializing parameters with starting values  
- Computing gradients using partial derivatives  
- Updating parameters step by step  
- Gradually minimizing the loss function  

This approach avoids matrix inversion and is more efficient for large-scale datasets.

---

## Dataset
A synthetic regression dataset was generated using `sklearn.datasets.make_regression`:

- Number of samples: 4  
- Number of features: 1  
- Noise: 80  
- Random state: 13  

The dataset was used to visualize how Gradient Descent updates parameters over iterations.

---

## Implementation
Gradient Descent was implemented manually for Linear Regression.

Intercept update rule:

```
b = b - learning_rate * slope   
```
Where slope is calculated as:
```
slope = -2 * np.sum(y - (m*x + b))
```
The parameters were updated iteratively to observe convergence towards the optimal solution.

---

## Tools & Libraries
- Python
- NumPy
- Matplotlib
- Scikit-learn
---
## Results
The closed-form solution (OLS) gives the exact best-fit line in one step.
Gradient Descent starts with an initial guess and gradually converges to the same solution.
Each iteration reduces the error and improves the fit.
Conclusion

This project demonstrates why Gradient Descent is widely used in machine learning. Unlike the closed-form solution, it avoids matrix inversion and scales efficiently for large datasets, making it more suitable for real-world applications.

