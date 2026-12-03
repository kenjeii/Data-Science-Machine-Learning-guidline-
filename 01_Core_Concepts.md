# Fundamentals of Machine Learning — Core Concepts

An open-source conceptual and mathematical guide to foundational statistical and machine learning methods.

---

## Table of Contents

1. [Statistical & Machine Learning Foundations](#1-statistical--machine-learning-foundations)
2. [Linear Regression & Model Diagnostics](#2-linear-regression--model-diagnostics)
3. [Classification](#3-classification)
4. [Resampling Methods](#4-resampling-methods)
5. [Linear Model Selection and Regularization](#5-linear-model-selection-and-regularization)
6. [Nonlinear Modeling (Moving Beyond Linearity)](#6-nonlinear-modeling-moving-beyond-linearity)
7. [Tree-Based Methods & Ensembles](#7-tree-based-methods--ensembles)
8. [Support Vector Machines (SVM)](#8-support-vector-machines-svm)
9. [Dimensionality Reduction (PCA & PCR)](#9-dimensionality-reduction-pca--pcr)
10. [Deep Learning](#10-deep-learning)
11. [Summary Reference Tables](#11-summary-reference-tables)

---

## 1. Statistical & Machine Learning Foundations

### Statistical Learning vs. Machine Learning
- **Statistics:** Traditionally emphasizes parametric assumptions, inference, and smaller datasets.
- **Machine Learning:** Traditionally emphasizes data-driven learning, predictive accuracy, and large-scale data.
- In practice, both describe broadly the same discipline; **statistical learning** frames machine learning through a statistical lens.

### Core Formulation & Terminology
The relationship between an output $Y$ and $p$ inputs $\mathbf{X} = (X_1, X_2, \dots, X_p)$ is modeled as:
$$Y = f(\mathbf{X}) + \varepsilon$$
- $f$: fixed, unknown systematic function mapping $\mathbf{X}$ to $Y$.
- $\varepsilon$: random noise independent of $\mathbf{X}$ with $E(\varepsilon) = 0$. The difficulty of estimating $f$ increases with the noise standard deviation $\text{sd}(\varepsilon)$.

| Discipline | Terminology for $Y$ | Terminology for $\mathbf{X}$ |
|---|---|---|
| **Statistics** | Dependent variable / Response | Independent variables / Predictors |
| **Machine Learning** | Output (variable) / Target | Inputs |
| **Pattern Recognition** | Output / Label | Features |

### Supervised vs. Unsupervised Learning
- **Supervised Learning:** Both predictors $\mathbf{X}$ and response $Y$ are observed; the objective is to model how $Y$ relates to $\mathbf{X}$.
  - **Regression:** $Y$ is **quantitative / continuous** (e.g., property valuation, revenue forecasting, throughput).
  - **Classification:** $Y$ is **qualitative / categorical** (e.g., fraud detection, spam filtering, diagnostic categories).
- **Unsupervised Learning:** Only $\mathbf{X}$ is observed (no target $Y$ to supervise training). The goal is to uncover latent structure or groupings (e.g., clustering for customer segmentation, dimensionality reduction via PCA).
- **Method Selection Rule:** Choose a modeling family primarily based on whether the **response $Y$** is quantitative or qualitative. Predictor types (numerical vs. categorical) are less restrictive as long as categorical inputs are properly encoded (e.g., dummy variables). Several architectures (e.g., decision trees, neural networks) support both tasks.

### Prediction vs. Inference
| Objective | Core Goal | View of $\hat{f}$ | Typical Model Preference |
|---|---|---|---|
| **Prediction** | Produce accurate estimates $\hat{Y} = \hat{f}(\mathbf{X})$ on unseen inputs | Often treated as a **black box** | Flexible/nonlinear models when they reduce test error |
| **Inference** | Understand how $Y$ changes with $\mathbf{X}$ (key drivers, sign, magnitude, shape) | Exact functional form matters | Restrictive, interpretable models (e.g., linear models) |

### Parametric vs. Non-Parametric Methods
- **Parametric Methods** (two-step model-based):
  1. Assume a specific functional shape for $f$ (e.g., linear: $f(\mathbf{X}) = \beta_0 + \beta_1 X_1 + \dots + \beta_p X_p$).
  2. Estimate the finite set of parameters $\beta_0, \dots, \beta_p$ from training data.
  - *Pros:* Simplifies estimation; requires fewer observations; high interpretability.
  - *Cons:* Risk of model misspecification (high bias) if the assumed shape diverges from the true $f$.
- **Non-Parametric Methods** (e.g., thin-plate splines, KNN):
  - Avoid explicit functional-form assumptions; seek an estimate of $f$ close to the data without excessive roughness.
  - *Pros:* Capable of fitting diverse, complex shapes without imposing rigid structural bias.
  - *Cons:* Requires a **large sample size** ($n$) for accurate estimation; prone to overfitting noise.

### Restrictive vs. Flexible Methods
Why prefer a **restrictive** (simpler) method over a highly **flexible** one?
1. **Interpretability:** Easier to analyze relationships when inference is the goal.
2. **Generalization:** Highly flexible methods can **overfit** by tracking random training noise, leading to worse predictions on new data.
- **No Free Lunch Principle:** No single algorithm outperforms all others across every dataset.

### Training MSE, Test MSE, and the Bias–Variance Tradeoff
- **Training MSE:**
  $$\text{MSE}_{\text{train}} = \frac{1}{n} \sum_{i=1}^n \left(y_i - \hat{f}(x_i)\right)^2$$
- **Test MSE** (evaluated on unseen observations $\{(x_{0i}, y_{0i})\}_{i=1}^m$):
  $$\text{MSE}_{\text{test}} = \frac{1}{m} \sum_{i=1}^m \left(y_{0i} - \hat{f}(x_{0i})\right)^2$$
- **Selection Principle:** Minimize **Test MSE**; the lowest training MSE does **not** guarantee the lowest test MSE.
- **Error Curves vs. Flexibility:**
  - **Training MSE** declines monotonically as flexibility increases.
  - **Test MSE** follows a **U-shape**: it initially drops as bias decreases, then rises as variance dominates (overfitting).
- **Bias–Variance Decomposition:**
  $$\text{Test MSE} = \text{Bias}^2 + \text{Variance} + \text{Var}(\varepsilon)$$
  - **Bias:** Systematic error from approximating a complex underlying relationship with a simpler model.
  - **Variance:** Sensitivity of $\hat{f}$ to fluctuations in the training sample (how much $\hat{f}$ shifts across different training datasets).
  - **$\text{Var}(\varepsilon)$:** Irreducible noise variance (theoretical floor on expected test MSE).
  - **Tradeoff:** Higher flexibility generally yields **lower bias** and **higher variance**.

---

## 2. Linear Regression & Model Diagnostics

### Simple Linear Regression
$$Y = \beta_0 + \beta_1 X + \varepsilon$$
- $\beta_0$: intercept (expected value of $Y$ when $X = 0$).
- $\beta_1$: slope (expected change in $Y$ per 1-unit increase in $X$).
- **Ordinary Least Squares (OLS):** Estimates $\hat{\beta}_0, \hat{\beta}_1$ by minimizing the **Residual Sum of Squares (RSS)**:
  $$\text{RSS} = \sum_{i=1}^n e_i^2 = \sum_{i=1}^n (y_i - \hat{y}_i)^2, \qquad \hat{y}_i = \hat{\beta}_0 + \hat{\beta}_1 x_i$$
- **Standard Error:** $\text{SE}(\hat{\beta}_0)$ and $\text{SE}(\hat{\beta}_1)$ quantify the average deviation of estimates from true parameters ($\hat{\beta}_j \sim N(\beta_j, \text{SE}(\hat{\beta}_j)^2)$). Smaller SE relative to the estimate implies greater precision.
- **Hypothesis Testing:** Testing $H_0: \beta_1 = 0$ vs. $H_1: \beta_1 \neq 0$:
  $$t = \frac{\hat{\beta}_1 - 0}{\text{SE}(\hat{\beta}_1)} \sim t(n - 2) \text{ under } H_0$$
  A small p-value provides evidence against $H_0$, indicating an association between $X$ and $Y$.

### Assessing Model Fit
- **Residual Standard Error (RSE):** Estimate of $\sigma = \text{sd}(\varepsilon)$; measures lack of fit in the units of $Y$:
  $$\text{RSE} = \sqrt{\frac{1}{n-2}\text{RSS}} \quad (\text{Simple}), \qquad \text{RSE} = \sqrt{\frac{1}{n-p-1}\text{RSS}} \quad (\text{Multiple})$$
  *(Since $\text{MSE}_{\text{train}} = \text{RSS}/n$, $\text{RSE} \approx \sqrt{\text{MSE}_{\text{train}}}$ for large $n$.)*
- **$R^2$ Statistic:** Proportion of total variability in $Y$ explained by the model ($0 \le R^2 \le 1$, unitless):
  $$R^2 = 1 - \frac{\text{RSS}}{\text{TSS}}, \qquad \text{TSS} = \sum_{i=1}^n (y_i - \bar{y})^2$$
- **Confidence vs. Prediction Intervals ($\hat{\theta} \pm C \times \text{SE}(\hat{\theta})$):**
  - **Confidence interval:** Captures uncertainty in the *mean response* $E(Y \mid X) = \beta_0 + \beta_1 x$ (reducible error only).
  - **Prediction interval:** Captures uncertainty in an *individual future observation* $Y = \beta_0 + \beta_1 x + \varepsilon$ (reducible + irreducible error $\varepsilon$). **A prediction interval is always wider than a confidence interval.**

### Multiple Linear Regression
$$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \dots + \beta_p X_p + \varepsilon$$
- $\beta_j$: expected change in $Y$ for a 1-unit increase in $X_j$, **holding all other predictors fixed**.
- **Multiple vs. Separate Simple Regressions:** Separate simple regressions ignore correlations among predictors. If predictor $X_3$ is correlated with an influential predictor $X_2$, a simple regression on $X_3$ alone may appear significant solely by proxy, whereas multiple regression reveals $X_3$ has no independent effect once $X_2$ is controlled for.
- **Overall $F$-Test:** Tests $H_0: \beta_1 = \beta_2 = \dots = \beta_p = 0$ vs. $H_1$: at least one $\beta_j \neq 0$:
  $$F = \frac{(\text{TSS} - \text{RSS}) / p}{\text{RSS} / (n - p - 1)}$$
  - The **overall $F$-test p-value** checks whether *any* predictor relates to $Y$; **individual $t$-test p-values** assess each predictor's partial contribution given all others.
- **$R^2$ vs. Adjusted $R^2$:**
  - $R^2$ **never decreases** when predictors are added (even pure noise).
  - **Adjusted $R^2$** adjusts for degrees of freedom and can **decrease** if an added predictor contributes little explanatory power:
    $$R_a^2 = 1 - \frac{\text{RSS}/(n - p - 1)}{\text{TSS}/(n - 1)} = 1 - \frac{\text{RSS}}{\text{TSS}} \cdot \frac{n - 1}{n - p - 1}$$

### Extensions
- **Qualitative Predictors (Categorical Factors):**
  - **2 levels:** Encode via 1 indicator/dummy variable (e.g., $0/1$ baseline coding, or $-1/+1$ symmetric coding).
  - **$k > 2$ levels:** Encode via **$k - 1$ dummy variables**; the omitted category serves as the baseline represented by $\beta_0$.
- **Interaction Terms:** Capture synergy when the marginal effect of $X_1$ depends on $X_2$:
  $$Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \beta_3 X_1 X_2 + \varepsilon$$
  - *Quantitative $\times$ Qualitative:* Without interaction, group regression lines are **parallel** (same slope, different intercepts). With interaction, lines are **non-parallel** (different slopes and intercepts).
- **Nonlinear Transformations:** Including polynomial or transformed terms (e.g., $X^2, X^3, \log X$) captures curvature while keeping the model linear in the parameters $\beta_j$.

### Model Assumptions & Diagnostics
**Error assumptions:** Zero mean $E(\varepsilon_i) = 0$, constant variance $\text{Var}(\varepsilon_i) = \sigma^2$, normality $\varepsilon_i \sim N(0, \sigma^2)$.

| Diagnostic Issue | Definition | Detection Method | Typical Remedy |
|---|---|---|---|
| **1. Non-linearity** | True relationship between $\mathbf{X}$ and $Y$ is curved | Non-random pattern / curve in residual plot ($e_i$ vs. $\hat{y}_i$) | Apply nonlinear transformations to predictors ($X^2, \log X, \sqrt{X}$) |
| **2. Heteroscedasticity** | Non-constant error variance $\text{Var}(\varepsilon_i)$ | Funnel / megaphone shape in residual plot ($e_i$ vs. $\hat{y}_i$) | Transform response ($\log Y, \sqrt{Y}$) or use Weighted Least Squares (WLS) |
| **3. Outliers** | Unusual response $y_i$ for a given $x_i$ | Studentized residual plot: $|r_i| > 3$ | Correct or remove only if due to recording/measurement error; retain valid observations |
| **4. High-Leverage Points** | Unusual predictor value $x_i$ | Leverage plot: $h_i \gg \frac{p+1}{n}$ (average leverage) | Inspect data validity or restrict domain of $X$ |
| **5. Collinearity** | Predictors are strongly correlated; inflates $\text{SE}(\hat{\beta}_j)$ and shrinks $t = \hat{\beta}_j / \text{SE}$ | Variance Inflation Factor: $\text{VIF}(\hat{\beta}_j) = \frac{1}{1 - R^2_{X_j \mid X_{-j}}}$ ($\text{VIF} = 1$: none; $\text{VIF} > 5$: serious) | Drop redundant predictors or combine correlated features |

---

## 3. Classification

Classification predicts a **qualitative (categorical)** response $Y$.

### Logistic Regression
Applying linear regression directly to binary $Y \in \{0, 1\}$ can yield predictions outside $[0, 1]$, which cannot be interpreted as probabilities.
- **Logistic Function:** Maps any real linear combination into $(0, 1)$:
  $$P(Y = 1 \mid \mathbf{X}) = \frac{e^{\beta_0 + \beta_1 X_1 + \dots + \beta_p X_p}}{1 + e^{\beta_0 + \beta_1 X_1 + \dots + \beta_p X_p}}$$
- **Log-Odds (Logit) Representation:**
  $$\log\left(\frac{P(Y = 1 \mid \mathbf{X})}{1 - P(Y = 1 \mid \mathbf{X})}\right) = \beta_0 + \beta_1 X_1 + \dots + \beta_p X_p$$
- **Interpreting $\beta_1$:** Represents the change in **log-odds** per 1-unit increase in $X$ (not a constant change in probability). The sign still indicates direction: $\beta_1 > 0$ means $P(Y=1)$ increases with $X$; $\beta_1 < 0$ means it decreases; $\beta_1 = 0$ indicates no relationship.
- **Estimation:** **Maximum Likelihood Estimation (MLE)** maximizes:
  $$\ell(\beta) = \prod_{i: y_i = 1} P(y_i = 1) \prod_{i': y_{i'} = 0} P(y_{i'} = 0)$$
- **Significance Testing:** Uses **$z$-statistics** (rather than $t$-statistics).
- **Confounding:** Just like linear regression, a predictor's sign can flip between single-variable and multivariable logistic regression when correlated with a strong confounder (Simpson's-type confounding).
- **Multi-Class Extension ($K > 2$):** **Multinomial Logistic Regression** (either designating one class as baseline or treating all classes symmetrically via softmax).

### Bayes Classifier (Theoretical Gold Standard)
Given $K$ classes with prior probabilities $\pi_k = P(Y = k)$ and class-conditional densities $f_k(x) = P(X = x \mid Y = k)$, Bayes' Theorem gives:
$$P(Y = k \mid X = x) = \frac{\pi_k f_k(x)}{\sum_{l=1}^K \pi_l f_l(x)}$$
- Assigns $x$ to the class $k$ with the highest posterior probability $P(Y = k \mid X = x)$.
- Achieves the lowest theoretically possible test error rate (**Bayes error rate**), though $f_k(x)$ is unknown in real-world data.

### Linear Discriminant Analysis (LDA), QDA, and Naïve Bayes
- **LDA Assumptions:**
  1. Within each class $k$, predictors follow a (multivariate) normal distribution: $X \mid (Y = k) \sim N(\mu_k, \sigma^2)$ (or $N(\boldsymbol{\mu}_k, \boldsymbol{\Sigma})$).
  2. All classes share a **common variance / covariance matrix**: $\sigma_1^2 = \dots = \sigma_K^2 = \sigma^2$.
- **LDA Discriminant Function ($p = 1$):** Assign $x$ to the class maximizing $\delta_k(x)$:
  $$\delta_k(x) = x \cdot \frac{\mu_k}{\sigma^2} - \frac{\mu_k^2}{2\sigma^2} + \log(\pi_k)$$
  - Linear in $x \implies$ **linear decision boundary** (for binary equal-prior case $\pi_1 = \pi_2 = 0.5$: $x_0 = \frac{\mu_1 + \mu_2}{2}$).
  - Sample estimates: $\hat{\pi}_k = \frac{n_k}{n}$, $\hat{\mu}_k = \frac{1}{n_k}\sum_{i:y_i=k} x_i$, $\hat{\sigma}^2 = \frac{1}{n - K}\sum_{k=1}^K \sum_{i:y_i=k}(x_i - \hat{\mu}_k)^2$.
- **Quadratic Discriminant Analysis (QDA):**
  - Assumes class-conditional normality like LDA, but estimates a **separate variance/covariance matrix $\Sigma_k$ per class**.
  - Yields **quadratic decision boundaries** (more flexible than LDA; LDA is a special case of QDA).
  - *LDA vs. QDA:* **QDA** excels when class covariances differ substantially and $n$ is large; **LDA** excels when covariances are similar or $n$ is modest (lower variance).
- **Naïve Bayes:**
  - Drops the normality requirement and instead assumes **predictors are conditionally independent within each class**:
    $$f_k(x) = f_{k1}(x_1) \times f_{k2}(x_2) \times \dots \times f_{kp}(x_p)$$
  - Introduces bias when predictors are correlated, but markedly reduces variance—performing strongly when $n$ is small relative to $p$. QDA outperforms Naïve Bayes when feature interactions matter.

### K-Nearest Neighbors (KNN)
- Completely **non-parametric** (no assumption on boundary geometry).
- **Procedure:** For a test point $x_0$, locate the $K$ closest training observations, compute class proportions among those $K$ neighbors, and assign the majority class.
- **Flexibility:** Proportional to **$1/K$**.
  - Small $K$ (e.g., $K=1$): highly flexible, jagged boundary, low bias, high variance.
  - Large $K$: smooth, near-linear boundary, higher bias, lower variance.
- *Limitations:* Needs large $n$ relative to $p$; provides no parameter table for inference.

### Comparing Classifiers
- **Logistic Regression vs. LDA:** Both generate **linear boundaries**. LDA outperforms logistic regression when class-conditional normality holds and $n$ is small; logistic regression is more robust when normality fails.
- **Nonlinear Boundaries:** KNN shines when the true boundary is highly nonlinear and $n$ is large ($p$ small); QDA is preferable over KNN when $n$ is modest or $p$ is moderate.

### Classification Performance Assessment
- **Confusion Matrix Metrics** ($P = TP + FN$, $N = TN + FP$):
  $$\text{Accuracy} = \frac{TN + TP}{N + P}, \qquad \text{Error Rate} = 1 - \text{Accuracy} = \frac{FN + FP}{N + P}$$
  $$\text{Sensitivity (TPR)} = \frac{TP}{P}, \qquad \text{Specificity} = \frac{TN}{N} = 1 - \text{FPR}, \qquad \text{FPR} = \frac{FP}{N}$$
- **Decision Threshold:** Probabilistic classifiers typically default to threshold $0.5$. Lowering the threshold increases **Sensitivity** (fewer missed positives) while lowering **Specificity** (more false positives). Optimal thresholds depend on domain-specific misclassification costs.
- **ROC Curve & AUC:**
  - Plots **Sensitivity (TPR)** on the y-axis against **$1 - \text{Specificity}$ (FPR)** on the x-axis across all thresholds.
  - **Ideal point:** Top-left corner $(0, 1)$.
  - **Diagonal line:** Random guessing ("no information" classifier, $\text{AUC} = 0.5$).
  - **AUC (Area Under Curve):** Threshold-independent summary of overall classifier discrimination; higher AUC (closer to 1) indicates stronger performance.

---

## 4. Resampling Methods

Resampling repeatedly draws subsets from available training data and refits models for:
1. **Model Assessment:** Estimating generalization (test) error without a separate held-out test set.
2. **Model Selection:** Choosing the optimal flexibility level or tuning parameter.

### Cross-Validation (CV)
| Method | Procedure | Advantages | Drawbacks |
|---|---|---|---|
| **Validation Set Approach** | Single random split into training and validation sets | Conceptually simple, fast | High variance across random splits; overestimates test error (trained on less data) |
| **LOOCV** ($k = n$) | Hold out 1 observation, train on $n - 1$, repeat $n$ times: $\text{CV}_{(n)} = \frac{1}{n}\sum_{i=1}^n \text{MSE}_i$ | Low bias (trains on $n-1$ points); deterministic across runs | Computationally expensive ($n$ model fits) |
| **$k$-Fold CV** | Partition into $k$ folds; hold out 1 fold, train on $k-1$ folds, repeat $k$ times: $\text{CV}_{(k)} = \frac{1}{k}\sum_{i=1}^k \text{MSE}_i$ | Fast, stable, strong bias–variance balance | Minor randomness from fold assignment |

- **LOOCV Shortcut (OLS Linear/Polynomial Regression ONLY):**
  $$\text{CV}_{(n)} = \frac{1}{n} \sum_{i=1}^n \left(\frac{y_i - \hat{y}_i}{1 - h_i}\right)^2$$
  Requires only a single fit, where $h_i$ is leverage. **Does NOT generalize** to other models (e.g., logistic regression, LDA, trees).
- **Standard $K$ Choices:** **$K = 5$ or $K = 10$** empirically avoid both high bias and high variance.
- **CV for Classification:** Replaces MSE with misclassification error $\text{Err}_i = I(y_i \neq \hat{y}_i)$.
- **Assessment vs. Selection Accuracy:** Even when CV estimates slightly shift above or below the exact true test MSE curve, the **location of the minimum** typically aligns closely with the true optimal flexibility.

### The Bootstrap
- **Purpose:** Quantifies the **uncertainty (standard error)** of an estimator or learning procedure, especially when analytic SE formulas do not exist.
- **Mechanism:** Repeatedly draws $B$ samples of size $n$ **with replacement** from the original dataset, refits the estimator on each sample, and takes the sample standard deviation of the $B$ estimates.
- **Strength:** Universally applicable across complex models and data types without analytical derivations.

---

## 5. Linear Model Selection and Regularization

### Motivation for Improving OLS
1. **Prediction Accuracy:** OLS exhibits low bias and variance when $n \gg p$ and the true relationship is linear. When **$n \approx p$**, OLS variance inflates (overfitting). When **$n < p$**, OLS fails completely (no unique solution; infinite variance).
2. **Interpretability:** Eliminating irrelevant predictors (setting coefficients to exact zero) clarifies key drivers.

### Subset Selection
| Method | Models Evaluated | Supports $n < p$? | Guaranteed Global Optimum? |
|---|---|---|---|
| **Best Subset Selection** | $2^p$ (intractable for $p > 40$) | No (for subsets $> n$) | **Yes** |
| **Forward Stepwise Selection** | $1 + \frac{p(p+1)}{2}$ | **Yes** (only viable subset method when $p > n$) | No |
| **Backward Stepwise Selection** | $1 + \frac{p(p+1)}{2}$ | **No** (requires $n > p$ to fit full model) | No |
| **Hybrid Stepwise** | Sequentially adds predictors, then drops any no longer helping | Yes | No |

- **Selecting the Final Model Size:** Never use training $\text{RSS}$ or $R^2$ directly, as they always select all $p$ variables. Instead use:
  1. **Indirect test error criteria** (penalize training RSS by predictor count $d$; mainly for linear models):
     - **$C_p = \frac{1}{n}(\text{RSS} + 2d\hat{\sigma}^2)$** — *smaller is better* (equivalent to AIC for Gaussian linear models).
     - **$\text{AIC} = \frac{1}{n\hat{\sigma}^2}(\text{RSS} + 2d\hat{\sigma}^2)$** — *smaller is better*.
     - **$\text{BIC} = \frac{1}{n}(\text{RSS} + \log(n)d\hat{\sigma}^2)$** — *smaller is better*; imposes a **heavier penalty** for $n > 7$ ($\log n > 2$), yielding **smaller models** than AIC/$C_p$.
     - **Adjusted $R^2 = 1 - \frac{\text{RSS}/(n-d-1)}{\text{TSS}/(n-1)}$** — *larger is better*.
  2. **Direct test error estimation:** Validation set or **Cross-Validation** (fewer distributional assumptions; works for any model class).

### Shrinkage Methods (Regularization)
Fits all $p$ predictors while penalizing coefficient magnitude toward zero (center $\mathbf{X}$ first; penalty does **not** apply to intercept $\beta_0$). Shrinkage trades a modest bias increase for a substantial variance reduction and operates smoothly even when **$n < p$**. Tuning parameter $\lambda \ge 0$ is selected via **Cross-Validation** ($\lambda = 0 \implies$ OLS; $\lambda \to \infty \implies \hat{\beta}_j \to 0$).

- **Ridge Regression ($L_2$ Penalty):**
  $$\min_{\beta} \left\{ \text{RSS} + \lambda \sum_{j=1}^p \beta_j^2 \right\} \iff \min_{\beta} \text{RSS} \quad \text{s.t. } \sum_{j=1}^p \beta_j^2 \le s$$
  - Smooth spherical constraint $\implies$ shrinks coefficients toward zero, **never forcing exact zeros** (retains all $p$ features).
- **LASSO ($L_1$ Penalty):**
  $$\min_{\beta} \left\{ \text{RSS} + \lambda \sum_{j=1}^p |\beta_j| \right\} \iff \min_{\beta} \text{RSS} \quad \text{s.t. } \sum_{j=1}^p |\beta_j| \le s$$
  - Diamond/polytope constraint has corners on coordinate axes $\implies$ drives some coefficients to **exact zero** (performs **variable selection** + shrinkage).
- **Ridge vs. LASSO Performance:**
  - **Ridge** excels when the response depends on *many* predictors with roughly similar effect sizes.
  - **LASSO** excels under *sparsity*, where only a small subset of predictors truly matters.
- **Orthonormal Special Case ($n = p, \mathbf{X} = \mathbf{I}_p$):**
  $$\hat{\beta}_j^{\text{OLS}} = y_j, \qquad \hat{\beta}_j^{\text{ridge}} = \frac{y_j}{1 + \lambda}, \qquad \hat{\beta}_j^{\text{lasso}} = \text{sign}(y_j)\left(|y_j| - \frac{\lambda}{2}\right)_+$$
- **Regularization Extensions:**
  - **Group Lasso:** $\min_\beta \frac{1}{2}\|\mathbf{y} - \mathbf{X}\beta\|_2^2 + \lambda \sum_{j=1}^J \|\vec{\beta}_j\|_2$ (selects or drops entire variable groups jointly).
  - **Elastic Net:** $\min_\beta \frac{1}{2}\|\mathbf{y} - \mathbf{X}\beta\|_2^2 + \lambda_1 \|\beta\|_1 + \lambda_2 \|\beta\|_2^2$ (blends $L_1$ sparsity with $L_2$ grouping/shrinkage).
  - **Fused Lasso:** $\min_\beta \frac{1}{2}\|\mathbf{y} - \mathbf{X}\beta\|_2^2 + \lambda \sum_{j=2}^p |\beta_j - \beta_{j-1}|$ (encourages smoothness / equality among adjacent coefficients).

---

## 6. Nonlinear Modeling (Moving Beyond Linearity)

### Polynomial Regression & Step Functions
- **Polynomial Regression:** $y_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2 + \dots + \beta_d x_i^d + \epsilon_i$ (typically $d \in \{2, 3, 4\}$; center $x_i$ to reduce collinearity among powers). Extends directly to **Polynomial Logistic Regression**.
- **Step Functions:** Discretize continuous $X$ into $K + 1$ bins using cutpoints $c_1, \dots, c_K$ and indicators $C_k(X) = I(c_k \le X < c_{k+1})$:
  $$y_i = \beta_0 + \beta_1 C_1(X_i) + \dots + \beta_K C_K(X_i) + \epsilon_i$$
  Yields a piecewise constant approximation.

### Basis Functions & Regression Splines
- **General Basis Expansion:** $y_i = \beta_0 + \beta_1 b_1(x_i) + \dots + \beta_K b_K(x_i) + \epsilon_i$ (unifies polynomials, step functions, and splines).
- **Piecewise Polynomials:** Fit separate low-degree polynomials over regions divided by **knots**. Without continuity constraints, curves jump discontinuously at knots.
- **Cubic Spline ($K$ interior knots $\xi_1, \dots, \xi_K$):**
  - Piecewise cubic polynomial constrained to have **continuous value, 1st derivative, and 2nd derivative** at every knot.
  - Truncated power basis: $x, x^2, x^3$, and $h(x, \xi_k) = (x - \xi_k)_+^3 = \max((x - \xi_k)^3, 0)$ for $k = 1, \dots, K$.
  - **Degrees of Freedom:** $4(K + 1) - 3K = K + 4$.
- **Natural Cubic Spline:** Adds **boundary linearity constraints** beyond the extreme knots, reducing boundary variance and avoiding wild edge oscillations.
- **Knot Placement:** Frequently placed at uniform quantiles (e.g., quartiles). The number of knots controls complexity and is chosen via **Cross-Validation**.
- **Advantage over High-Degree Polynomials:** Splines increase flexibility by adding knots at a fixed low degree (3), preventing erratic tail behavior and concentrating flexibility in rapidly varying regions.

### Smoothing Splines
Minimizes squared error plus a curvature (roughness) penalty:
$$\min_g \left\{ \sum_{i=1}^n (y_i - g(x_i))^2 + \lambda \int \left(g''(t)\right)^2 dt \right\}$$
- **Characterization:** The unique solution $\hat{g}(x)$ is a **shrunken natural cubic spline** with knots at every unique observation $x_1, \dots, x_n$.
- **Effect of $\lambda \ge 0$ (tuned via CV):**
  - $\lambda = 0$: No smoothness penalty $\implies$ **interpolates** all training points (overfits).
  - $\lambda \to \infty$: Zero curvature enforced $\implies$ degenerates to **simple linear regression**.

### Local Regression
Fits a weighted linear model at target $x_0$ using only the $s$ nearest training points:
$$\min_{\beta_0, \beta_1} \sum_{i=1}^n K_{i0}(y_i - \beta_0 - \beta_1 x_i)^2$$
where weights $K_{i0} = K(x_i, x_0)$ decay with distance from $x_0$ and vanish outside the $s$ nearest neighbors.
- **Span $s$** (tuned via CV): Smaller $s$ produces a more local, wiggly fit; large $s$ approaches a global linear fit.

### Generalized Additive Models (GAMs)
Combines separate nonlinear functions additively across multiple predictors:
$$y_i = \beta_0 + f_1(x_{i1}) + f_2(x_{i2}) + \dots + f_p(x_{ip}) + \epsilon_i$$
- *Pros:* Automatically models nonlinear effects per variable while retaining interpretability (effect of $X_j$ examined holding other predictors fixed).
- *Cons:* Strictly additive structure omits **interactions** unless explicit interaction surfaces $f_{jk}(X_j, X_k)$ are added.

---

## 7. Tree-Based Methods & Ensembles

### Regression Trees
- **Concept:** Recursively partitions predictor space into $J$ non-overlapping rectangular regions $R_1, \dots, R_J$ (terminal nodes / leaves).
- **Region Prediction:** Mean $\hat{y}_{R_j}$ of training responses in region $R_j$.
- **Recursive Binary Splitting (Top-Down Greedy):** At each step, pick predictor $X_j$ and cutpoint $s$ forming $R_1 = \{X \mid X_j < s\}$ and $R_2 = \{X \mid X_j \ge s\}$ to minimize:
  $$\text{RSS}(j, s) = \sum_{i: x_i \in R_1} (y_i - \hat{y}_{R_1})^2 + \sum_{i: x_i \in R_2} (y_i - \hat{y}_{R_2})^2$$
  Continue until a stopping threshold (e.g., minimum node size) is reached.

### Classification Trees
- **Region Prediction:** Majority class among training observations in region $R_m$.
- **Splitting Criteria** ($\hat{p}_{mk}$ = proportion of class $k$ in region $m$):
  1. **Classification Error Rate:** $E = 1 - \max_k \hat{p}_{mk}$ — **insufficiently sensitive** to node purity for growing trees.
  2. **Gini Index** (2-class: $2p(1-p)$):
     $$G = \sum_{k=1}^K \hat{p}_{mk}(1 - \hat{p}_{mk})$$
  3. **Cross-Entropy** (2-class: $-[p\log_2 p + (1-p)\log_2(1-p)]$):
     $$D = -\sum_{k=1}^K \hat{p}_{mk} \log_2 \hat{p}_{mk}$$
  - Both Gini and Cross-Entropy vanish at completely pure nodes, are differentiable, and react sensitively to improvements in node purity.

### Pros & Cons of Single Decision Trees
- **Pros:** Highly intuitive and visual; mirrors human decision logic; natively handles qualitative predictors without dummy variables; excels on complex nonlinear/rectangular boundaries.
- **Cons:** Lower predictive accuracy than ensemble methods; **high variance / non-robust** (small training perturbations can radically alter the tree).

### Tree Pruning (Cost-Complexity / Weakest Link Pruning)
Grow a large tree $T_0$, then prune back to balance bias and variance by finding subtree $T \subset T_0$ minimizing:
$$\sum_{m=1}^{|T|} \sum_{i: x_i \in R_m} (y_i - \hat{y}_{R_m})^2 + \alpha |T|$$
where $|T|$ is the number of terminal nodes and $\alpha \ge 0$ is selected via **Cross-Validation**.

### Ensemble Methods
| Method | Resampling | Tree Structure | Variance/Bias Strategy | Overfits as $B \to \infty$? |
|---|---|---|---|---|
| **Bagging** | $B$ bootstrap samples (with replacement) | Independent, **unpruned** deep trees | Averages predictions (regression) or majority vote / averaged probabilities (classification) to cut variance ($\text{Var}(\bar{Z}) = \sigma^2/n$) | No |
| **Random Forests** | $B$ bootstrap samples | Independent, unpruned trees | Randomly restricts each split to $m < p$ features (typically $m \approx \sqrt{p}$ for classification) to **decorrelate trees** ($m = p$ reduces to Bagging) | No |
| **Boosting** | **No bootstrap**; original data updated sequentially | Sequential, **shallow** weak trees | Slow learning: each tree fits **residuals** (regression) or reweighted misclassified examples (AdaBoost) | **Yes** (tune $B$ via CV) |

- **Variable Importance:** Because ensembles lose single-tree readability, predictor importance is summarized by total decrease in **RSS** (regression) or **Gini index** (classification) attributable to splits on each feature.
- **Boosting Hyperparameters:**
  1. $B$: Number of trees (can overfit if too large $\implies$ select via CV).
  2. $\lambda$: Shrinkage / learning rate (e.g., $0.01$ or $0.001$; smaller $\lambda$ requires larger $B$).
  3. $d$: Number of splits per tree (interaction depth; $d = 1$ = decision stumps / additive model).
- **AdaBoost (Binary Classification, $y_i \in \{-1, +1\}$):**
  1. Initialize sample weights $w_{1,i} = 1/n$.
  2. For $m = 1, \dots, M$:
     - Fit weak learner $h_m(\mathbf{x}) \in \{-1, +1\}$ using weights $w_{m,i}$.
     - Weighted error: $e_m = \sum_{i=1}^n w_{m,i} I(y_i \neq h_m(\mathbf{x}_i))$.
     - Learner weight: $\alpha_m = \frac{1}{2}\log\left(\frac{1 - e_m}{e_m}\right)$.
     - Update weights: $w_{m+1,i} = \frac{w_{m,i} \exp(-y_i \alpha_m h_m(\mathbf{x}_i))}{Z_m}$ (increases emphasis on misclassified points).
  3. Final prediction: $G(\mathbf{x}) = \text{sign}\left(\frac{\sum_m \alpha_m h_m(\mathbf{x})}{\sum_m \alpha_m}\right)$.

---

## 8. Support Vector Machines (SVM)

A nested hierarchy of margin-based classifiers:
$$\text{Maximal Margin Classifier} \subset \text{Support Vector Classifier} \subset \text{Support Vector Machine}$$

### Hyperplane Geometry
- A hyperplane in $\mathbb{R}^p$ is a $(p-1)$-dimensional affine subspace:
  $$L = \{\mathbf{x}: f(\mathbf{x}) = \beta_0 + \mathbf{x}^T\boldsymbol{\beta} = 0\}$$
- Unit normal: $\boldsymbol{\beta}^* = \boldsymbol{\beta}/\|\boldsymbol{\beta}\|$. Signed perpendicular distance: $\frac{1}{\|\boldsymbol{\beta}\|} f(\mathbf{x})$.
- **Prediction ($y \in \{-1, +1\}$):** Assign $+1$ if $f(\mathbf{x}^*) > 0$, else $-1$. Larger $|f(\mathbf{x}^*)|$ signifies higher confidence.

### Maximal Margin Classifier (Linearly Separable Only)
- **Margin ($M$):** Smallest perpendicular distance from any training point to the hyperplane.
- **Optimization:** Maximize $M$ subject to $\|\boldsymbol{\beta}\|_2 = 1$ and $y_i(\beta_0 + \mathbf{x}_i^T \boldsymbol{\beta}) \ge M$.
- **Support Vectors:** Training observations lying directly on the margin boundary. Only support vectors govern the hyperplane; moving non-support vectors has no effect.
- **Limitations:** Undefined when classes overlap; highly sensitive to individual data points.

### Support Vector Classifier (Soft Margin — Linear Boundary)
Relaxes strict separation via slack variables $\epsilon_i$ to handle non-separable classes and improve robustness:
$$\max_{\beta_0, \boldsymbol{\beta}, \epsilon_1, \dots, \epsilon_n, M} M \quad \text{s.t. } \|\boldsymbol{\beta}\|_2 = 1,\; y_i(\beta_0 + \mathbf{x}_i^T \boldsymbol{\beta}) \ge M(1 - \epsilon_i),\; \epsilon_i \ge 0,\; \sum_{i=1}^n \epsilon_i \le C$$
- **Slack Variables $\epsilon_i$:**
  - $\epsilon_i = 0$: Strictly on the correct side of the margin (not a support vector).
  - $0 < \epsilon_i \le 1$: Inside/violating the margin, but still on the correct side of the hyperplane.
  - $\epsilon_i > 1$: On the wrong side of the hyperplane (**misclassified**).
- **Support Vectors:** Points lying **on the margin** OR on the **wrong side of the margin** (including misclassified observations).
- **Violation Budget $C$ (selected via CV):**
  - **Small $C$:** Narrow margin, few violations tolerated $\implies$ **low bias, high variance**.
  - **Large $C$:** Wide margin, many violations tolerated $\implies$ **high bias, low variance**.
  *(Note: Some software libraries parameterize an inverse penalty constant on the loss term rather than a slack budget; always check whether $C$ bounds $\sum \epsilon_i \le C$ or multiplies the hinge loss.)*

### Support Vector Machine (Nonlinear Boundaries via Kernels)
- **Cover's Theorem:** Mapping nonlinearly into a higher-dimensional feature space increases the likelihood of linear separability.
- **Kernel Representation:** Optimal boundaries rely strictly on inner products with support vectors $\mathcal{S}$ ($\alpha_i \neq 0$ only for $i \in \mathcal{S}$):
  $$f(x) = \beta_0 + \sum_{i \in \mathcal{S}} \alpha_i K(x, x_i)$$
- **Kernel Trick Advantage:** Computes pairwise similarities $K(x_i, x_{i'})$ for $\binom{n}{2}$ pairs without explicitly constructing high-dimensional or infinite-dimensional feature vectors.
- **Standard Kernels:**
  | Kernel | Formula $K(x_i, x_{i'})$ | Tuning Parameters |
  |---|---|---|
  | **Linear** (= Support Vector Classifier) | $\sum_{j=1}^p x_{ij} x_{i'j}$ | $C$ |
  | **Polynomial** | $\left(1 + \sum_{j=1}^p x_{ij} x_{i'j}\right)^d$ | $C$, degree $d$ |
  | **Radial (RBF)** | $\exp\left(-\gamma \sum_{j=1}^p (x_{ij} - x_{i'j})^2\right)$ | $C$, $\gamma$ |

---

## 9. Dimensionality Reduction (PCA & PCR)

### Principal Components Analysis (PCA)
- **Unsupervised** method (uses only predictors $\mathbf{X}$) for **dimensionality reduction** ($\mathbf{X}_{n\times p} \to \mathbf{Z}_{n \times q}$) and **low-dimensional visualization**.
- **Definition:** The first Principal Component (PC) is the normalized linear combination of the $p$ features capturing maximum variance:
  $$Z_1 = \phi_{11} X_1 + \phi_{21} X_2 + \dots + \phi_{p1} X_p \quad \text{maximizing } \text{Var}(Z_1) \text{ s.t. } \sum_{j=1}^p \phi_{j1}^2 = 1$$
  - **Loadings ($\phi_{jm}$):** Direction weights in feature space.
  - **Scores ($z_{im}$):** Projected coordinates of each observation along the PC.
  - Subsequent PCs maximize remaining variance while remaining **orthogonal (uncorrelated)** to all preceding PCs.
- **Key Properties & Best Practices:**
  - Always **center** columns to mean 0 before PCA; **standardize** to SD $= 1$ when variables have differing measurement scales.
  - Loading and score vectors are **unique up to a sign flip** ($\pm$ preserves direction and variance).
  - Maximum number of distinct PCs is $\min(n - 1, p)$, ordered by decreasing variance.
  - **Proportion of Variance Explained (PVE):** Share of total variance captured by each PC; PVEs across all PCs sum to $1$.
  - **Selecting # of PCs:** Inspect a **Scree Plot** (PVE vs. PC index) and pick the smallest number of components capturing substantial variance ("elbow").

### Principal Components Regression (PCR)
- **Workflow:** Compute the first $M$ PCs ($Z_1, \dots, Z_M$), then fit OLS linear regression of $Y$ on $Z_1, \dots, Z_M$. Select $M$ via **Cross-Validation**.
- **Core Assumption:** The directions of greatest variation in $\mathbf{X}$ are also the directions most strongly associated with $Y$.
- **Critical Distinction:** **PCR is NOT a feature selection method.** Because every PC combines all $p$ original variables, the fitted model still depends on every original feature.
- **When PCR Excels:** When the leading PCs simultaneously capture most predictor variance and the true signal governing $Y$.

---

## 10. Deep Learning

### Single-Layer Neural Network
- **Hidden Layer ($K$ units):** Applies a nonlinear activation $g(z)$ to linear combinations of inputs:
  $$A_k = g\left(w_{k0} + \sum_{j=1}^p w_{kj} X_j\right), \quad k = 1, \dots, K$$
  - **Sigmoid:** $g(z) = \frac{e^z}{1 + e^z}$
  - **ReLU (Rectified Linear Unit):** $g(z) = \max(0, z)$
- **Output Layer:** Linear combination of hidden activations:
  $$f(X) = \beta_0 + \sum_{k=1}^K \beta_k A_k$$
- **Parameter Count (Single Hidden Layer, 1 Output):**
  $$\text{Total Parameters} = (p + 1)K + (K + 1) = pK + 2K + 1$$
  *Example:* $p = 4, K = 5 \implies 4(5) + 2(5) + 1 = 31$ parameters.
- **Optimization Challenges & Regularization:**
  - **Nonconvex loss** (local vs. global minima) $\implies$ trained iteratively via **gradient descent** (slow learning) combined with **early stopping** when validation performance degrades.
  - **High parameter count (overfitting)** $\implies$ controlled via **$L_1$/$L_2$ weight regularization** and **Dropout** (randomly deactivating a fraction of units in a layer during training).

### Specialized Architectures
1. **Multilayer Perceptron (MLP):** Stacks multiple fully connected hidden layers ($L_1, L_2, \dots, L_H$) before the output layer.
   - General parameter count across layers $L_0 = p, L_1, \dots, L_H, L_{\text{out}}$:
     $$\sum_{l=1}^{H+1} (L_{l-1} + 1) \cdot L_l$$
2. **Convolutional Neural Network (CNN):** Tailored for **image data**, building hierarchical representations (edges/colors $\to$ parts $\to$ objects).
   - **Convolution layers:** Learn spatial filters scanning for local patterns anywhere in the image.
   - **Pooling layers:** Downsample feature maps to retain prominent local responses.
   - Typically organized in a repeating **convolve-then-pool** sequence.
3. **Recurrent Neural Network (RNN):** Tailored for **sequential data** (text documents, speech audio, handwriting, weather or financial time series).
   - Processes ordered sequences $X = \{X_1, \dots, X_L\}$ (e.g., $L$ tokens or time lags) while maintaining hidden state across steps.
   - **LSTM (Long Short-Term Memory):** Gated RNN variant improving retention of both short-term and long-term sequential dependencies.

### When to Use Deep Learning
- Simpler models (linear regression, regularized regression, trees) remain strong baselines and frequently outperform deep networks on small-to-moderate tabular datasets.
- Always compare simple and complex approaches using out-of-sample validation.
- Deep learning is most compelling when **training data volume ($n$) is very large** (especially unstructured images, text, audio) and **model interpretability is not a primary requirement**.

---

## 11. Summary Reference Tables

### Hyperparameters & Flexibility Direction
| Method | Tuning Parameter | Increases Flexibility (Lower Bias, Higher Variance) | Decreases Flexibility (Higher Bias, Lower Variance) |
|---|---|---|---|
| **KNN** | $K$ (# neighbors) | Smaller $K$ ($K = 1$ most flexible) | Larger $K$ |
| **Ridge / LASSO** | $\lambda$ (penalty) | Smaller $\lambda$ ($\lambda = 0$ = OLS) | Larger $\lambda$ ($\lambda \to \infty \implies \hat{\beta} \to 0$) |
| **Regression Splines** | $K$ (# knots) | More knots | Fewer knots |
| **Smoothing Splines** | $\lambda$ (roughness) | Smaller $\lambda$ ($\lambda = 0$ interpolates) | Larger $\lambda$ ($\lambda \to \infty$ = linear) |
| **Local Regression** | $s$ (span) | Smaller $s$ | Larger $s$ |
| **Decision Trees (Pruning)** | $\alpha$ (cost-complexity) | Smaller $\alpha$ (larger tree) | Larger $\alpha$ (smaller tree) |
| **Boosting** | $B, \lambda, d$ | Larger $B$, larger $d$ | Smaller $B$, smaller $\lambda$, smaller $d$ |
| **SVM / SVC (Budget Form)** | $C$ (slack budget $\sum \epsilon_i \le C$) | **Smaller $C$** (narrow margin) | **Larger $C$** (wide margin) |
| **PCR** | $M$ (# PCs) | Larger $M$ ($M = p$ = OLS) | Smaller $M$ |

### Common Conceptual Pitfalls
1. **Training vs. Test Error:** Training error decreases monotonically with flexibility, whereas Test error is U-shaped. Always select models via **Test Error / Cross-Validation**.
2. **$R^2$ vs. Adjusted $R^2$:** $R^2$ never drops when adding features; Adjusted $R^2$ can drop if useless predictors are included.
3. **Ridge vs. LASSO vs. PCR:** Only **LASSO** yields exact zeros (feature selection). **Ridge** and **PCR** retain dependence on all $p$ original variables.
4. **Backward vs. Forward Stepwise:** Backward selection requires $n > p$; Forward selection works even when $n < p$.
5. **LOOCV Shortcut:** Valid exclusively for OLS linear/polynomial regression—not logistic regression, LDA, or tree models.
6. **Bagging/RF vs. Boosting:** Bagging and Random Forests use bootstrap sampling and do **not** overfit simply by increasing $B$; Boosting uses sequential fitting without bootstrap and **can** overfit if $B$ is too large.
7. **SVM Slack-Budget $C$:** Under $\sum \epsilon_i \le C$, **smaller $C$ = narrow margin = lower bias / higher variance**; **larger $C$ = wide margin = higher bias / lower variance**.
8. **Logistic Regression vs. LDA:** Both support binary *and* multi-class classification and generate linear decision boundaries.
