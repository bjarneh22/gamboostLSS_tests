# gamboostLSS_tests
This is a repo for my application to the GSoC R-Project "Integrating Distributional Copula Regression into the gamboostLSS Package"

## Easy Test

| Parameter | Optimal `mstop` | Selected covariates |
|-----------|----------------|---------------------|
| **μ** | 1000 | `tmpd_c` |
| **σ** | 1000 | All predictors |

**Insights**: - Mean and variance are influenced by different predictors
          - Extension of the search space recommended to lower the risk further

## Hard Test
Using n=500, p=20 (X1-X7 informative and X8-X20 uninformative), Gaussian copula and covariate dependence $\rho=tanh(1 + 1.5*X7)$

| Parameter | Optimal `mstop` | Selected covariates (true in **bold**) |
|-----------|----------------|--------------------------------------|
| **μ₁** | 101 | **X1, X2**, X3, X6, X9 |
| **σ₁** | 100 | **X5**, X9, X13, X17, X20 |

#### Model 2 (Y₂)
| Parameter | Optimal `mstop` | Selected covariates (true in **bold**) |
|-----------|----------------|--------------------------------------|
| **μ₂** | 175 | **X3, X4**, X7, X13, X14 |
| **σ₂** | 100 | **X6**, X4, X5, X7, X8, X9, X13, X14, X18, X19 |

**Insights**: - True predictors were identified 
              - Over-Selection of noise variables still
              - Marginal Model Complexity varies ($mstop_{\mu,1}=101, mstop_{\mu,2}=175$)