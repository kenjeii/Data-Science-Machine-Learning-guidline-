# Machine Learning Conceptual Practice Questions

A comprehensive set of self-assessment questions spanning foundational theory, visual diagnostics, geometric sketching, and quantitative calculations, followed by a complete answer key with detailed explanations.

---

## Part A: True / False Questions (15 Questions)

*Determine whether each statement is **True (A)** or **False (B)**.*

1. A simpler (more restrictive) learning method can achieve lower test MSE than a more flexible method on the same dataset.
2. Increasing model flexibility always decreases training MSE and always decreases test MSE.
3. Logistic regression can only be used for binary classification, whereas LDA can only be used for multi-class classification ($K \ge 3$).
4. In multiple linear regression, adding a completely irrelevant noise predictor will never decrease $R^2$, and it will never decrease Adjusted $R^2$.
5. A 95% prediction interval for an individual new response $Y$ is always wider than a 95% confidence interval for the average response $E(Y \mid X)$ at the same $X$.
6. The one-fit shortcut formula for LOOCV, $\text{CV}_{(n)} = \frac{1}{n}\sum_{i=1}^n \left(\frac{y_i - \hat{y}_i}{1 - h_i}\right)^2$, applies to all supervised learning models including logistic regression and LDA.
7. In the bootstrap, each resampled dataset of size $n$ is drawn from the original dataset **without** replacement.
8. Backward stepwise selection can be applied even when the number of predictors $p$ exceeds the number of observations $n$ ($p > n$).
9. Ridge regression shrinks coefficient estimates toward zero and sets irrelevant coefficients to exactly zero, thereby performing variable selection.
10. A smoothing spline with tuning parameter $\lambda = 0$ degenerates into a simple straight-line linear regression fit.
11. Decision trees require creating dummy variables in order to use qualitative (categorical) predictors.
12. Increasing the number of trees $B$ to a very large value can cause Boosting to overfit, whereas Bagging and Random Forests do not overfit simply by increasing $B$.
13. In a Support Vector Classifier (soft margin), moving a training observation that lies strictly on the correct side of the margin ($\epsilon_i = 0$) does not change the fitted decision boundary.
14. Principal Components Regression (PCR) is a feature selection method because it discards unimportant original predictors when retaining only the first $M < p$ principal components.
15. On small datasets with modest $n$ and $p$, simpler regularized methods such as Lasso can outperform deep neural networks in test prediction accuracy.

---

## Part B: Multiple-Choice Questions (30 Questions)

*Select the single best answer (**A, B, C, or D**) for each question.*

### Foundations & Bias–Variance
16. Which statement best distinguishes **prediction** from **inference**?
    - A. Prediction requires linear models, while inference requires neural networks.
    - B. In prediction, $\hat{f}$ can often be treated as a black box; in inference, knowing the exact form of $\hat{f}$ is essential to understand how $\mathbf{X}$ relates to $Y$.
    - C. Prediction applies only to unsupervised learning, while inference applies to supervised learning.
    - D. Inference minimizes test MSE, while prediction minimizes training MSE.

17. In the bias–variance decomposition $\text{Test MSE} = \text{Bias}^2 + \text{Variance} + \text{Var}(\varepsilon)$, what typically occurs as a learning method becomes **more flexible**?
    - A. Both bias and variance decrease.
    - B. Bias increases and variance decreases.
    - C. Bias decreases and variance increases.
    - D. Irreducible error $\text{Var}(\varepsilon)$ decreases.

18. Which of the following is an **unsupervised** learning task?
    - A. Detecting fraudulent financial transactions using historical labeled fraud records.
    - B. Predicting apartment prices from floor area and neighborhood features.
    - C. Grouping users into behavioral segments using only usage and demographic features (no target label).
    - D. Classifying incoming messages as spam or legitimate.

### Linear Regression & Diagnostics
19. In a marketing dataset, simple linear regression of `revenue` on `print_spend` yields a highly significant positive slope ($p < 0.001$), whereas multiple linear regression of `revenue` on `video_spend`, `audio_spend`, and `print_spend` yields an insignificant slope for `print_spend` ($p = 0.84$). The most likely explanation is:
    - A. `print_spend` has a nonlinear relationship with `revenue`.
    - B. `print_spend` is positively correlated with another effective channel (e.g., `audio_spend`), so in simple regression it receives proxy credit for that channel's effect.
    - C. Multiple linear regression always inflates p-values for every predictor.
    - D. `revenue` must be treated as a categorical variable.

20. A qualitative predictor `Region` has 4 categories (North, South, East, West). How many dummy variables should be created to include `Region` in a linear regression model with an intercept?
    - A. 1
    - B. 3
    - C. 4
    - D. 5

21. Which of the following is **NOT** a problem addressed in linear regression model diagnostics?
    - A. Collinearity
    - B. Heteroscedasticity
    - C. Outliers
    - D. Regularization

22. A residual plot ($e_i$ vs. $\hat{y}_i$) exhibits a pronounced **funnel (megaphone) shape** where residual spread widens as $\hat{y}_i$ increases. Which issue is indicated and what is a standard remedy?
    - A. Non-linearity; add $X^2$ and $X^3$ terms.
    - B. Heteroscedasticity; apply a concave transformation to the response (e.g., $\log Y$ or $\sqrt{Y}$) or use weighted least squares.
    - C. Collinearity; drop the predictor with the largest VIF.
    - D. High leverage; remove all observations with $|r_i| > 3$.

23. A predictor $X_3$ has $\text{VIF}(\hat{\beta}_3) = 12.5$. What is the primary statistical consequence of this collinearity?
    - A. The fitted $R^2$ becomes negative.
    - B. $\text{SE}(\hat{\beta}_3)$ is inflated, reducing the $t$-statistic and potentially masking true predictor significance.
    - C. The OLS intercept $\hat{\beta}_0$ becomes undefined.
    - D. All residuals become strictly positive.

### Classification
24. In logistic regression, $\log\left(\frac{P(Y=1)}{1 - P(Y=1)}\right) = \beta_0 + \beta_1 X$, if $\hat{\beta}_1 = 0.05 > 0$, which interpretation is **correct**?
    - A. Increasing $X$ by 1 unit increases $P(Y=1)$ by exactly $0.05$.
    - B. Increasing $X$ by 1 unit increases the **log-odds** of $Y=1$ by $0.05$, and $P(Y=1)$ increases monotonically with $X$.
    - C. Increasing $X$ by 1 unit multiplies $P(Y=1)$ by $0.05$.
    - D. There is no relationship between $X$ and $P(Y=1)$.

25. When does **QDA** tend to outperform **LDA**?
    - A. When all classes share identical covariance matrices and $n$ is very small.
    - B. When classes have substantially different variance/covariance matrices and the training set size $n$ is large enough to estimate them accurately.
    - C. When the true decision boundary is strictly linear.
    - D. When all predictors are strictly binary.

26. What core assumption simplifies density estimation in the **Naïve Bayes** classifier?
    - A. All predictors follow a shared normal distribution across all classes.
    - B. Within each class, the predictors are conditionally independent: $f_k(x) = \prod_{j=1}^p f_{kj}(x_j)$.
    - C. The decision boundary is always a straight line.
    - D. All classes have equal prior probabilities $\pi_k = 1/K$.

27. For a KNN classifier, as $K$ increases from $K = 1$ to $K = 50$:
    - A. Flexibility increases, bias decreases, and variance increases.
    - B. Flexibility decreases, bias increases, and variance decreases.
    - C. Both training error and test error strictly decrease to zero.
    - D. The decision boundary becomes more jagged and nonlinear.

28. On an imbalanced binary classification problem, lowering the classification probability threshold from $0.5$ to $0.2$ will generally:
    - A. Decrease Sensitivity and increase Specificity.
    - B. Increase Sensitivity (catch more true positives) and decrease Specificity (more false positives).
    - C. Increase both Sensitivity and Specificity simultaneously.
    - D. Change the AUC of the ROC curve.

29. On a ROC curve (Sensitivity vs. $1 - \text{Specificity}$), a classifier whose ROC curve lies right on the 45-degree diagonal line has:
    - A. Perfect classification performance ($\text{AUC} = 1.0$).
    - B. Performance equivalent to random guessing ($\text{AUC} = 0.5$).
    - C. Zero false positive rate at all thresholds.
    - D. Higher sensitivity than any other classifier.

### Resampling
30. Compared to the Validation Set Approach, what are the two main advantages of **Leave-One-Out Cross-Validation (LOOCV)**?
    - A. Much faster computation and smaller training set size.
    - B. Less bias in estimating test error (trains on $n-1$ observations) and deterministic results across repeated runs.
    - C. Guaranteed lower training MSE and exact variable selection.
    - D. Works only on classification problems and avoids calculating residuals.

31. Why are **$K = 5$ and $K = 10$** widely used in $K$-fold Cross-Validation?
    - A. They always produce zero variance and zero bias.
    - B. They empirically yield test error estimates with neither excessively high bias nor very high variance, at far lower computational cost than LOOCV.
    - C. They allow use of the one-fit shortcut formula for every model family.
    - D. They require no splitting of the dataset.

### Model Selection & Regularization
32. LASSO improves the predictive accuracy of a linear regression model primarily by:
    - A. Reducing variance (in exchange for a small increase in bias).
    - B. Reducing bias to zero.
    - C. Reducing both bias and variance simultaneously.
    - D. Driving training RSS lower than OLS.

33. Compared with AIC and $C_p$, **BIC** typically selects:
    - A. Larger models (more predictors), because it omits a complexity penalty.
    - B. Smaller models (fewer predictors), because $\log(n) > 2$ (for $n > 7$) penalizes extra predictors more heavily.
    - C. The exact same model as training $R^2$ (all $p$ predictors).
    - D. Models with the largest training RSS.

34. When is **Ridge Regression** generally expected to outperform **LASSO** in prediction accuracy?
    - A. When only 2 out of 50 predictors truly influence the response.
    - B. When the response depends on many predictors with roughly comparable effect sizes.
    - C. When an interpretable sparse model with exact zeros is required.
    - D. When $\lambda = 0$.

### Nonlinear Modeling
35. Why is a **Natural Cubic Spline** often preferred over an ordinary Cubic Spline or a high-degree polynomial?
    - A. It removes continuity requirements at interior knots.
    - B. It enforces linearity outside the extreme boundary knots, producing lower variance and more stable boundary behavior.
    - C. It replaces the curve with a step function at the boundaries.
    - D. It automatically models all pairwise interactions among predictors.

36. In a **Smoothing Spline**, $\min_g \sum_{i=1}^n (y_i - g(x_i))^2 + \lambda \int (g''(t))^2 dt$, what happens as $\lambda \to \infty$?
    - A. $\hat{g}(x)$ interpolates every training observation exactly.
    - B. $\hat{g}(x)$ becomes a piecewise constant step function.
    - C. $\hat{g}(x)$ degenerates to the simple linear regression line (zero curvature, $g''(t) = 0$).
    - D. Variance approaches infinity.

37. In **Local Linear Regression**, how does decreasing the span $s$ affect the fitted curve?
    - A. The fit becomes more global and smoother (higher bias, lower variance).
    - B. The fit becomes more local and wiggly (lower bias, higher variance).
    - C. The fit becomes identical to ordinary global linear regression.
    - D. Span $s$ has no effect on flexibility.

38. What is a primary limitation of a standard **Generalized Additive Model (GAM)**, $Y = \beta_0 + f_1(X_1) + \dots + f_p(X_p) + \varepsilon$?
    - A. It cannot fit nonlinear shapes for individual predictors.
    - B. Its additive structure omits interaction effects between predictors unless explicit interaction terms like $f_{jk}(X_j, X_k)$ are introduced.
    - C. It cannot be interpreted for individual predictors.
    - D. It requires all predictors to be categorical.

### Tree-Based Methods & Ensembles
39. Why are **Gini index** and **Cross-Entropy** preferred over **classification error rate** when *growing* a classification tree?
    - A. Classification error rate is more sensitive to node purity than Gini and Cross-Entropy.
    - B. Gini index and Cross-Entropy are differentiable and more sensitive to changes in node class probabilities (node purity).
    - C. Classification error rate only works for regression trees.
    - D. Gini index eliminates the need for tree pruning.

40. How does a **Random Forest** improve upon **Bagging**?
    - A. By fitting trees sequentially to the residuals of earlier trees.
    - B. By pruning every tree to a single split ($d = 1$).
    - C. By sampling a random subset of $m < p$ candidate predictors at each split, decorrelating the trees and increasing variance reduction.
    - D. By sampling training observations without replacement.

41. Which statement accurately distinguishes **Boosting** from **Bagging** and **Random Forests**?
    - A. Boosting grows deep, unpruned trees independently on bootstrap samples.
    - B. Boosting does not use bootstrap sampling; it grows shallow trees sequentially, each learning slowly from the residuals/errors of previous trees.
    - C. Boosting has no tuning parameters.
    - D. Boosting reduces bias by setting $m = p$ at every split.

### Support Vector Machines (SVM)
42. Under the soft-margin Support Vector Classifier constraint $\sum_{i=1}^n \epsilon_i \le C$, what is the effect of choosing a **very small** value of $C$?
    - A. Wide margin, many violations allowed, high bias, low variance.
    - B. Narrow margin, few violations allowed, low bias, high variance.
    - C. The model automatically switches to a radial kernel.
    - D. Every training point becomes a support vector with $\epsilon_i > 1$.

43. What is the main computational advantage of the **Kernel Trick** in SVMs?
    - A. It removes the need for cross-validation to tune $C$.
    - B. It computes inner products in an enlarged (even infinite-dimensional, for RBF) feature space via $K(x_i, x_{i'})$ without explicitly transforming coordinates into that space.
    - C. It turns classification into linear regression.
    - D. It guarantees zero test error on any dataset.

### Dimensionality Reduction
44. Before applying **PCA** to predictors measured in very different units (e.g., annual income in dollars, age in years, number of accounts), you should:
    - A. Leave variables unscaled so the largest numerical unit dominates PC1.
    - B. Center each variable to mean 0 and scale each variable to standard deviation 1.
    - C. Drop the target $Y$ only after computing PCs.
    - D. Replace all negative values with zero.

### Deep Learning
45. Which neural network architecture is specifically built to extract local spatial patterns in **images** via a convolve-then-pool hierarchy, and which is built for **sequential** data such as text or time series?
    - A. RNN for images; CNN for sequential data.
    - B. CNN for images; RNN (e.g., LSTM) for sequential data.
    - C. Single-layer MLP for images; PCA for sequential data.
    - D. Logistic regression for images; CNN for time series.

---

## Part C: Sketching Prompts (6 Exercises)

46. **Bias–Variance & MSE vs. Flexibility:** Sketch Training MSE, Test MSE, Squared Bias, Variance, and $\text{Var}(\varepsilon)$ on one labeled plot against Model Flexibility, marking the optimal flexibility point.
47. **Linear Regression with Interaction:** Sketch fitted regression lines predicting spending ($Y$) from income ($X_1$) and membership tier ($X_2 \in \{0, 1\}$): (a) without an interaction term, and (b) with an interaction term.
48. **Ridge vs. LASSO Geometry:** For $p = 2$, sketch RSS contour ellipses centered at $\hat{\beta}_{\text{OLS}}$ together with the constraint regions for Ridge ($\beta_1^2 + \beta_2^2 \le s$) and LASSO ($|\beta_1| + |\beta_2| \le s$). Illustrate why LASSO yields exact zeros.
49. **Regression Tree $\leftrightarrow$ 2D Partition:** Given the tree below, sketch the corresponding 2D partition of the predictor space ($X_1 \in [0, 10], X_2 \in [0, 10]$) and label each region with its predicted value:
    - Root split: $X_1 < 4$
      - Left branch ($X_1 < 4$): Leaf = $5.0$
      - Right branch ($X_1 \ge 4$): Split at $X_2 < 6$
        - Left ($X_2 < 6$): Leaf = $8.5$
        - Right ($X_2 \ge 6$): Leaf = $12.0$
50. **SVM Radial Kernel Boundary:** Suppose Class A points cluster tightly near the center of a 2D plane while Class B points surround them in a ring. Sketch the decision boundary produced by an **SVM with a radial (RBF) kernel** and contrast it with a **linear kernel**.
51. **ROC Curves:** On properly labeled axes, sketch (a) a random guessing classifier, (b) a strong classifier with high AUC, and (c) mark the ideal point.

---

## Part D: Short-Answer & Worked Calculations (10 Exercises)

52. **Computing $R^2$, Adjusted $R^2$, and $F$-statistic:**
    A multiple linear regression with $p = 3$ predictors is fit to $n = 24$ observations, giving $\text{TSS} = 400$ and $\text{RSS} = 80$.
    - (a) Compute $R^2$.
    - (b) Compute Adjusted $R^2$ ($R_a^2$).
    - (c) Compute the overall $F$-statistic.

53. **Dummy Variable Interpretation:**
    A fitted regression predicting monthly spending ($Y$, in dollars) from subscriber tier ($x = 1$ for Premium, $0$ for Standard) is:
    $$\widehat{\text{spending}} = 420.00 + 85.50 \times \text{tier}$$
    What is the estimated average spending for Standard members, for Premium members, and what does $85.50$ represent?

54. **Logistic Regression Probability:**
    A logistic regression predicting event occurrence ($Y = 1$) from score $X$ yields $\hat{\beta}_0 = -6.0$ and $\hat{\beta}_1 = 0.04$. Compute the predicted probability $P(Y = 1 \mid X = 160)$.

55. **1D LDA Decision Boundary:**
    In a binary classification task with $p = 1$ and equal class priors ($\pi_1 = \pi_2 = 0.5$), the estimated class means are $\hat{\mu}_1 = 2.0$ and $\hat{\mu}_2 = 6.0$, with shared variance $\hat{\sigma}^2 = 4.0$.
    - (a) Find the LDA decision boundary $x_0$.
    - (b) Which class is predicted for $x^* = 4.8$?

56. **Confusion Matrix Metrics:**
    A classifier produces the following test confusion matrix:

    | | True Negative ($-$) | True Positive ($+$) |
    |---|---|---|
    | **Predicted Negative ($-$)** | $TN = 170$ | $FN = 10$ |
    | **Predicted Positive ($+$)** | $FP = 5$ | $TP = 15$ |

    Compute: (a) Accuracy, (b) Error rate, (c) Sensitivity, (d) Specificity, and (e) False Positive Rate.

57. **Model Counts in Subset vs. Stepwise Selection:**
    Given $p = 10$ predictors, how many models are evaluated by:
    - (a) Best Subset Selection?
    - (b) Forward Stepwise Selection?

58. **Orthonormal Ridge vs. LASSO:**
    Suppose $n = p = 2$, $\mathbf{X} = \mathbf{I}_2$, and $\mathbf{y} = (4, -1)^T$ (no intercept). For $\lambda = 3$, compute:
    - (a) $\hat{\beta}^{\text{OLS}}$
    - (b) $\hat{\beta}^{\text{ridge}}$
    - (c) $\hat{\beta}^{\text{lasso}}$

59. **Cubic Spline Degrees of Freedom:**
    A cubic regression spline has $K = 3$ interior knots.
    - (a) How many degrees of freedom does it have?
    - (b) Briefly explain how this count arises from piecewise cubics and continuity constraints.

60. **Classification Tree Split (Gini vs. Misclassification Error):**
    A parent node contains 200 Class-0 and 200 Class-1 observations. Two candidate splits are evaluated:
    - **Split A:** Left node (150 Class-0, 50 Class-1), Right node (50 Class-0, 150 Class-1).
    - **Split B:** Left node (100 Class-0, 200 Class-1), Right node (100 Class-0, 0 Class-1).
    Compute the weighted **Misclassification Error** and weighted **Gini Index** for both splits. Which split does Gini favor, and why?

61. **Neural Network Parameter Counting:**
    - (a) A single-hidden-layer neural network has $p = 6$ inputs, $K = 8$ hidden units, and $1$ output unit. How many total parameters (weights + biases) must be estimated?
    - (b) A 2-hidden-layer network has $p = 100$ inputs, $L_1 = 50$ units, $L_2 = 20$ units, and $5$ output units. How many total parameters does it have?

---

## Part E: Extended Applied Problems & High-Yield Traps (11 Exercises)

62. **Flexible vs. Inflexible Methods Across Four Data Regimes:**
    For each setting, state whether a **flexible** or **inflexible** statistical learning method is generally expected to perform better, and justify briefly:
    - (a) Sample size $n$ is extremely large, and number of predictors $p$ is small.
    - (b) Number of predictors $p$ is extremely large, and sample size $n$ is small.
    - (c) The true relationship between predictors and response is highly nonlinear.
    - (d) The error variance $\sigma^2 = \text{Var}(\varepsilon)$ is extremely high.

63. **Interaction Crossover & Coefficient Magnitude Trap:**
    A fitted linear model predicts annual compensation ($Y$, in thousands) using experience score $X_1$, test index $X_2$, group indicator $X_3 \in \{0, 1\}$, and interactions:
    $$\hat{Y} = 40 + 15 X_1 + 0.05 X_2 + 24 X_3 + 0.02 X_1 X_2 - 8 X_1 X_3$$
    - (a) Holding $X_1$ and $X_2$ fixed, for which values of $X_1$ does Group 0 ($X_3 = 0$) earn more than Group 1 ($X_3 = 1$)?
    - (b) Predict $\hat{Y}$ for a Group 1 individual with $X_1 = 4.0$ and $X_2 = 100$.
    - (c) **True or False:** Because the interaction coefficient $\hat{\beta}_4 = 0.02$ is numerically very small, there is very little evidence of an interaction between $X_1$ and $X_2$. Explain.

64. **Inverse Logistic Regression (50% Probability Boundary):**
    A logistic regression predicts task success ($Y = 1$) from preparation hours $X_1$ and baseline score $X_2$:
    $$\log\left(\frac{P(Y = 1)}{1 - P(Y = 1)}\right) = -8.0 + 0.10 X_1 + 1.5 X_2$$
    - (a) Compute $P(Y = 1)$ for $X_1 = 30$ and $X_2 = 3.0$.
    - (b) How many preparation hours $X_1$ are needed for a person with $X_2 = 3.0$ to have exactly a **50%** chance of success?

65. **LDA vs. QDA — Training vs. Test & Sample Size Scaling:**
    - (a) If the true Bayes decision boundary is **linear**, which method (LDA or QDA) is expected to perform better on the **training set**? Which on the **test set**?
    - (b) As sample size $n$ increases, does QDA's test accuracy relative to LDA tend to improve, decline, or stay unchanged? Why?
    - (c) **True or False:** Even if the true Bayes boundary is linear, QDA will usually beat LDA on test error because QDA is flexible enough to represent a linear boundary.

66. **Bootstrap Inclusion & Out-of-Bag (OOB) Probability:**
    A bootstrap sample of size $n$ is drawn with replacement from $n$ original observations.
    - (a) Show why the probability that observation $j$ is **not** in the bootstrap sample is $(1 - 1/n)^n$.
    - (b) For $n = 4$, compute the exact probability that observation $j$ **is** included in the bootstrap sample at least once.
    - (c) What are the limiting OOB and inclusion probabilities as $n \to \infty$?

67. **LOOCV Random Seed Invariance:**
    Suppose you run LOOCV for polynomial regression models of degrees 1–4 using `seed = 1`, then repeat LOOCV with `seed = 999`. Will the LOOCV errors change? Explain why or why not.

68. **Subset Selection — Training RSS, Test MSE, & Nested-Subset Properties:**
    Best subset, forward stepwise, and backward stepwise selection are all run on the same dataset ($p$ predictors).
    - (a) Which of the three $k$-predictor models is guaranteed to have the smallest **training RSS**?
    - (b) Which is guaranteed to have the smallest **test MSE**?
    - (c) Mark **True or False** for each statement:
      1. Predictors in Forward($k$) are always a subset of Forward($k+1$).
      2. Predictors in Backward($k$) are always a subset of Backward($k+1$).
      3. Predictors in Backward($k$) are always a subset of Forward($k+1$).
      4. Predictors in Best Subset($k$) are always a subset of Best Subset($k+1$).

69. **Regularization Directions — Constraint Budget $s$ vs. Penalty $\lambda$:**
    State how **(i) Training RSS, (ii) Test MSE, (iii) Variance, and (iv) Squared Bias** behave in each case:
    - (a) LASSO constraint form ($\min \text{RSS}$ s.t. $\sum |\beta_j| \le s$) as **$s$ increases from $0$**.
    - (b) Ridge penalty form ($\min \text{RSS} + \lambda \sum \beta_j^2$) as **$\lambda$ increases from $0$**.

70. **Bagging Classification — Majority Vote vs. Average Probability:**
    Ten bootstrapped classification trees output the following estimates of $P(\text{Class A} \mid X)$:
    $$0.05,\; 0.10,\; 0.15,\; 0.20,\; 0.54,\; 0.56,\; 0.58,\; 0.60,\; 0.62,\; 0.65$$
    - (a) What is the predicted class under **majority vote**?
    - (b) What is the predicted class under **average probability**?

71. **Piecewise Truncated-Power Basis Curve Analysis:**
    Consider the fitted curve $\hat{Y}(X) = 2 + X - (X - 2)^2 I(X \ge 2)$ over $X \in [-2, 4]$.
    - (a) Write explicit formulas for $\hat{Y}(X)$ when $X < 2$ and when $X \ge 2$.
    - (b) Find the $X$-intercept, $Y$-intercept, value at $X = 2$, and vertex of the parabolic segment.
    - (c) Is $\hat{Y}(X)$ continuous at $X = 2$? Is its first derivative $\hat{Y}'(X)$ continuous at $X = 2$? What about its second derivative $\hat{Y}''(X)$?

72. **Multilayer ReLU Network Expression & Imbalanced Accuracy Trap:**
    - (a) Write the explicit matrix expression for $f(\mathbf{X})$ and compute the total number of parameters for a 2-hidden-layer ReLU neural network with $p = 5$ inputs, $L_1 = 3$ first-hidden units, $L_2 = 4$ second-hidden units, and $1$ output unit.
    - (b) On a test set with 2,910 Class-0 points and 90 Class-1 points, a neural network predicts Class 0 for every single observation. Compute its overall **Accuracy** and its Class-1 **Sensitivity (Recall)**, and explain why accuracy alone is misleading.

---
---

# Complete Answer Key & Explanations

## Part A: True / False Answers

| # | Ans | Explanation |
|---|---|---|
| 1 | **A (True)** | Highly flexible models can overfit training noise (high variance), so a simpler model often generalizes better on unseen data. |
| 2 | **B (False)** | Training MSE decreases monotonically, but Test MSE is **U-shaped** (rises once variance/overfitting dominates). |
| 3 | **B (False)** | Multinomial logistic regression handles multi-class classification; LDA works for both binary and multi-class tasks. |
| 4 | **B (False)** | $R^2$ never decreases, but **Adjusted $R^2$ can decrease** when an uninformative predictor is added. |
| 5 | **A (True)** | Prediction intervals incorporate both parameter estimation uncertainty AND irreducible error $\varepsilon$. |
| 6 | **B (False)** | That closed-form shortcut holds **only** for OLS linear/polynomial regression—not logistic regression, LDA, or trees. |
| 7 | **B (False)** | Bootstrap draws samples of size $n$ **WITH replacement** (without replacement would just reproduce the exact same dataset). |
| 8 | **B (False)** | Backward stepwise begins with the full model, requiring **$n > p$**. Only **Forward** selection works when $p > n$. |
| 9 | **B (False)** | That describes **LASSO**, not Ridge. Ridge shrinks coefficients toward 0 without forcing exact zeros. |
| 10 | **B (False)** | $\lambda = 0$ turns off the smoothness penalty, causing interpolation of training points. Linear regression occurs as $\lambda \to \infty$. |
| 11 | **B (False)** | Decision trees split categorical features directly without requiring dummy variables. |
| 12 | **A (True)** | Boosting builds trees sequentially on residuals and can overfit with excessive $B$; Bagging/RF average independent trees and stabilize with large $B$. |
| 13 | **A (True)** | Only **support vectors** (on or violating the margin) determine the fitted hyperplane. |
| 14 | **B (False)** | Each PC is a linear combination of *all* $p$ original predictors, so PCR is **not** a feature selection method. |
| 15 | **A (True)** | Deep learning requires large sample sizes to shine; on small tabular datasets, simpler regularized models frequently win. |

---

## Part B: Multiple-Choice Answers

| # | Ans | Concise Explanation |
|---|---|---|
| 16 | **B** | Prediction may treat $\hat{f}$ as a black box; inference requires understanding $\hat{f}$'s exact structure. |
| 17 | **C** | Higher flexibility $\implies$ lower bias and higher variance; $\text{Var}(\varepsilon)$ is irreducible. |
| 18 | **C** | No target label $Y$ is observed in unsupervised clustering/segmentation. |
| 19 | **B** | Correlation among predictors causes omitted-variable / proxy confounding in simple regression. |
| 20 | **B** | Always **$k - 1 = 4 - 1 = 3$** dummy variables for $k$ categories alongside an intercept. |
| 21 | **D** | Regularization is a shrinkage modeling technique, not a regression diagnostic problem. |
| 22 | **B** | Funnel shape signals heteroscedasticity; remediate by transforming $Y$ ($\log Y, \sqrt{Y}$) or using WLS. |
| 23 | **B** | $\text{VIF} > 5$ indicates serious collinearity, inflating $\text{SE}(\hat{\beta}_j)$ and shrinking $t = \hat{\beta}_j/\text{SE}$. |
| 24 | **B** | $\beta_1$ is the linear change in **log-odds**; $\beta_1 > 0$ implies $P(Y=1)$ increases monotonically (nonlinearly) with $X$. |
| 25 | **B** | QDA estimates separate class covariances $\Sigma_k$, outperforming LDA when variances differ and $n$ is large enough. |
| 26 | **B** | Naïve Bayes assumes conditional independence of features within each class. |
| 27 | **B** | Flexibility scales with $1/K$; larger $K$ yields a smoother boundary with higher bias and lower variance. |
| 28 | **B** | Lowering threshold classifies more cases as positive $\implies$ higher Sensitivity, lower Specificity. AUC is threshold-independent. |
| 29 | **B** | The 45° diagonal represents random guessing ($\text{AUC} = 0.5$). |
| 30 | **B** | LOOCV trains on $n-1$ points (lower bias) and is completely deterministic across runs. |
| 31 | **B** | $K = 5$ or $10$ achieves an empirical balance between bias, variance, and computation speed. |
| 32 | **A** | Shrinkage trades a slight increase in bias for a substantial **reduction in variance**. |
| 33 | **B** | BIC's $\log(n)$ complexity penalty exceeds AIC/$C_p$'s factor of $2$ whenever $n > 7$, favoring smaller models. |
| 34 | **B** | Ridge performs better under dense effects (many small/equal coefficients); LASSO performs better under sparsity. |
| 35 | **B** | Linearity constraints at the outer boundaries curb tail variance and oscillations. |
| 36 | **C** | Infinite penalty on $\int (g''(t))^2 dt$ forces $g''(t) = 0$ everywhere $\implies$ straight-line OLS fit. |
| 37 | **B** | Smaller span $s$ averages fewer nearby points $\implies$ more local, wiggly, flexible estimate. |
| 38 | **B** | Strictly additive functions $\sum f_j(X_j)$ exclude interactions unless bivariate terms are added. |
| 39 | **B** | Gini and Cross-Entropy are smooth/differentiable and sensitive to node purity gains. |
| 40 | **C** | Random feature subsets ($m < p$) per split decorrelate trees, enhancing variance reduction when averaged. |
| 41 | **B** | Boosting fits shallow trees sequentially without bootstrap sampling, learning slowly from prior residuals/errors. |
| 42 | **B** | Under $\sum \epsilon_i \le C$, small $C$ restricts violations $\implies$ narrow margin, low bias, high variance. |
| 43 | **B** | Kernels evaluate similarities for $\binom{n}{2}$ pairs without explicit coordinates in high/infinite-dimensional space. |
| 44 | **B** | Standardizing to mean 0, SD 1 prevents arbitrary scale differences from dominating variance directions. |
| 45 | **B** | CNNs capture spatial hierarchies in images; RNNs/LSTMs model sequential dependencies. |

---

## Part C: Sketching Reference Key

- **Q46 (MSE & Bias–Variance):** X-axis = Flexibility; Y-axis = Error. Include: (1) Horizontal dashed $\text{Var}(\varepsilon)$; (2) Monotonically declining Training MSE (can drop below $\text{Var}(\varepsilon)$); (3) U-shaped Test MSE remaining above $\text{Var}(\varepsilon)$; (4) Declining Squared Bias; (5) Rising Variance. Mark optimal flexibility at the minimum of the Test MSE U-curve.
- **Q47 (Interaction):** (a) Two **parallel** straight lines sharing slope $\hat{\beta}_1$ with distinct intercepts ($\hat{\beta}_0$ vs. $\hat{\beta}_0 + \hat{\beta}_2$). (b) Two **non-parallel** lines differing in both slope ($\hat{\beta}_1$ vs. $\hat{\beta}_1 + \hat{\beta}_3$) and intercept.
- **Q48 (Ridge vs. LASSO):** Concentric ellipses centered at $\hat{\beta}_{\text{OLS}}$ in the $(\beta_1, \beta_2)$ plane. Ridge: circle centered at $(0,0)$ meeting an ellipse off-axis. LASSO: diamond centered at $(0,0)$ whose sharp axis corner touches the ellipse first, yielding $\hat{\beta}_1 = 0$ or $\hat{\beta}_2 = 0$.
- **Q49 (2D Tree Partition):** Vertical full-height cut at $X_1 = 4$. Left rectangle ($X_1 < 4$) labeled `5.0`. Right half ($X_1 \ge 4$) cut horizontally at $X_2 = 6$: bottom-right labeled `8.5`, top-right labeled `12.0`.
- **Q50 (SVM Radial vs. Linear):** Radial kernel draws a **smooth closed loop** enclosing the central Class A cluster inside the Class B ring. A linear kernel can only draw a single straight line, failing to separate the ring from the center.
- **Q51 (ROC):** Y-axis = Sensitivity (TPR) $\in [0, 1]$; X-axis = $1 - \text{Specificity}$ (FPR) $\in [0, 1]$. (a) 45° diagonal from $(0,0)$ to $(1,1)$; (b) Concave curve arching tightly toward $(0,1)$; (c) Mark ideal point at top-left $(0, 1)$.

---

## Part D: Worked Solutions

**52. $R^2$, Adjusted $R^2$, and $F$-statistic ($n = 24, p = 3, \text{TSS} = 400, \text{RSS} = 80$):**
- (a) $R^2 = 1 - \frac{80}{400} = 1 - 0.20 = \mathbf{0.80}$
- (b) $R_a^2 = 1 - \frac{80 / (24 - 3 - 1)}{400 / (24 - 1)} = 1 - \frac{80 / 20}{400 / 23} = 1 - \frac{4}{17.391} \approx \mathbf{0.770}$
- (c) $F = \frac{(400 - 80)/3}{80 / 20} = \frac{106.67}{4} = \mathbf{26.67}$

**53. Dummy Variable Interpretation:**
- Standard ($\text{tier} = 0$): **$\$420.00$**
- Premium ($\text{tier} = 1$): $\$420.00 + \$85.50 = \mathbf{\$505.50}$
- $85.50$: Estimated average difference in monthly spending between Premium and Standard members.

**54. Logistic Regression Probability:**
- Linear predictor: $-6.0 + 0.04(160) = -6.0 + 6.4 = 0.40$
- $P(Y = 1 \mid X = 160) = \frac{e^{0.40}}{1 + e^{0.40}} = \frac{1.4918}{2.4918} \approx \mathbf{0.599}$ ($59.9\%$)

**55. 1D LDA Decision Boundary:**
- (a) With equal priors, $x_0 = \frac{\hat{\mu}_1 + \hat{\mu}_2}{2} = \frac{2.0 + 6.0}{2} = \mathbf{4.0}$.
- (b) Since $x^* = 4.8 > 4.0$ (closer to $\hat{\mu}_2 = 6.0$), predict **Class 2**.

**56. Confusion Matrix Metrics ($N = 175, P = 25, N + P = 200$):**
- (a) $\text{Accuracy} = \frac{170 + 15}{200} = \frac{185}{200} = \mathbf{0.925}$ ($92.5\%$)
- (b) $\text{Error Rate} = 1 - 0.925 = \mathbf{0.075}$ ($7.5\%$)
- (c) $\text{Sensitivity} = \frac{15}{15 + 10} = \frac{15}{25} = \mathbf{0.60}$ ($60\%$)
- (d) $\text{Specificity} = \frac{170}{170 + 5} = \frac{170}{175} \approx \mathbf{0.9714}$ ($97.14\%$)
- (e) $\text{FPR} = 1 - \text{Specificity} = \frac{5}{175} \approx \mathbf{0.0286}$ ($2.86\%$)

**57. Subset vs. Stepwise Model Counts ($p = 10$):**
- (a) Best Subset Selection: $2^{10} = \mathbf{1{,}024}$ models.
- (b) Forward Stepwise Selection: $1 + \frac{10(11)}{2} = 1 + 55 = \mathbf{56}$ models.

**58. Orthonormal Ridge vs. LASSO ($\mathbf{y} = (4, -1)^T, \lambda = 3$):**
- (a) $\hat{\beta}^{\text{OLS}} = \mathbf{(4,\; -1)^T}$
- (b) $\hat{\beta}_j^{\text{ridge}} = \frac{y_j}{1 + 3} = \frac{y_j}{4} \implies \hat{\beta}^{\text{ridge}} = \mathbf{(1.0,\; -0.25)^T}$
- (c) $\hat{\beta}_j^{\text{lasso}} = \text{sign}(y_j)(|y_j| - 1.5)_+$:
  - $\hat{\beta}_1^{\text{lasso}} = +(4 - 1.5)_+ = 2.5$
  - $\hat{\beta}_2^{\text{lasso}} = -(1 - 1.5)_+ = 0$
  - $\hat{\beta}^{\text{lasso}} = \mathbf{(2.5,\; 0)^T}$ *(LASSO sets $\beta_2$ to exact zero.)*

**59. Cubic Spline Degrees of Freedom ($K = 3$):**
- (a) $\text{DoF} = K + 4 = 3 + 4 = \mathbf{7}$.
- (b) $K = 3$ knots form $K + 1 = 4$ intervals, each with a 4-parameter cubic polynomial ($4 \times 4 = 16$ parameters), minus $3$ continuity constraints (function value, 1st derivative, 2nd derivative) at each of the $3$ knots ($3 \times 3 = 9$ constraints): $16 - 9 = 7$.

**60. Gini vs. Misclassification Error Split Comparison:**
- **Split A** (Left: 200 obs, $p = 1/4$; Right: 200 obs, $p = 3/4$):
  - Misclassification: $E_1 = 1/4,\; E_2 = 1/4 \implies E_A = \frac{200}{400}(1/4) + \frac{200}{400}(1/4) = \mathbf{0.25}$
  - Gini: $G_1 = 2(3/4)(1/4) = 3/8,\; G_2 = 3/8 \implies G_A = \mathbf{3/8 = 0.375}$
- **Split B** (Left: 300 obs, $p = 2/3$; Right: 100 obs, $p = 0$ — **pure node**):
  - Misclassification: $E_1 = 1/3,\; E_2 = 0 \implies E_B = \frac{300}{400}(1/3) + \frac{100}{400}(0) = \mathbf{0.25}$
  - Gini: $G_1 = 2(1/3)(2/3) = 4/9,\; G_2 = 0 \implies G_B = \frac{300}{400}(4/9) + \frac{100}{400}(0) = \mathbf{1/3 \approx 0.333}$
- **Conclusion:** Misclassification error ties both splits at $0.25$, ignoring that Split B isolates a completely **pure** node. **Gini favors Split B** ($0.333 < 0.375$) because it rewards node purity more sensitively.

**61. Neural Network Parameter Counting:**
- (a) $(p + 1)K + (K + 1) = (6 + 1)(8) + (8 + 1) = 56 + 9 = \mathbf{65}$ parameters.
- (b) $(100 + 1)(50) + (50 + 1)(20) + (20 + 1)(5) = 5{,}050 + 1{,}020 + 105 = \mathbf{6{,}175}$ parameters.

---

## Part E: Extended Applied Solutions

**62. Flexible vs. Inflexible Regimes:**
- (a) **Flexible:** Huge $n$ relative to $p$ controls variance while letting the model capture subtle structure.
- (b) **Inflexible:** Large $p$ with small $n$ causes flexible models to severely overfit; restrictive models curb variance.
- (c) **Flexible:** Linear/restrictive models incur severe bias on highly nonlinear relationships.
- (d) **Inflexible:** Under extreme noise $\sigma^2$, flexible models fit random noise rather than signal.

**63. Interaction Crossover & Magnitude Trap:**
- (a) $\hat{Y}_{X_3=1} - \hat{Y}_{X_3=0} = 24 - 8 X_1 = 0 \implies X_1^* = \mathbf{3.0}$. Group 0 earns more whenever **$X_1 > 3.0$**.
- (b) $\hat{Y} = 40 + 15(4.0) + 0.05(100) + 24(1) + 0.02(4.0)(100) - 8(4.0)(1) = 40 + 60 + 5 + 24 + 8 - 32 = \mathbf{105}$ (thousand).
- (c) **False.** Coefficient magnitude depends on predictor units/scale; statistical evidence must be evaluated via the **p-value / $t$-statistic**, not raw coefficient size.

**64. Inverse Logistic Regression:**
- (a) $z = -8.0 + 0.10(30) + 1.5(3.0) = -8.0 + 3.0 + 4.5 = -0.5 \implies P(Y=1) = \frac{e^{-0.5}}{1 + e^{-0.5}} \approx \mathbf{0.3775}$ ($37.75\%$).
- (b) Set log-odds to $0$: $-8.0 + 0.10 X_1 + 1.5(3.0) = 0 \implies 0.10 X_1 = 3.5 \implies X_1 = \mathbf{35}$ hours.

**65. LDA vs. QDA:**
- (a) **Training set:** QDA (extra flexibility fits training data slightly closer). **Test set:** LDA (matches true linear boundary without QDA's extra variance).
- (b) **Improves.** Larger $n$ allows more accurate estimation of class-specific covariance matrices, shrinking QDA's variance disadvantage.
- (c) **False.** Although QDA includes linear boundaries as a special case, estimating more parameters inflates variance and hurts finite-sample test error when the true boundary is linear.

**66. Bootstrap OOB & Inclusion Probabilities:**
- (a) Each independent draw avoids observation $j$ with probability $1 - 1/n$; avoiding it across all $n$ draws has probability $(1 - 1/n)^n$.
- (b) $n = 4$: $P(\text{included}) = 1 - (1 - 1/4)^4 = 1 - (3/4)^4 = 1 - 81/256 = 175/256 \approx \mathbf{0.6836}$.
- (c) As $n \to \infty$: OOB probability $\to e^{-1} \approx \mathbf{0.368}$; inclusion probability $\to 1 - e^{-1} \approx \mathbf{0.632}$.

**67. LOOCV Seed Invariance:**
- **No, they are identical.** Because LOOCV leaves out each of the $n$ observations deterministically once ($k = n$), there is no random fold assignment for the seed to affect.

**68. Subset Selection Properties:**
- (a) **Best Subset Selection** (exhaustively evaluates all $\binom{p}{k}$ models of size $k$).
- (b) **Cannot be determined** without validation/test data (lowest training RSS does not guarantee lowest test MSE).
- (c) 1. **True**; 2. **True**; 3. **False**; 4. **False** (best subset can swap earlier predictors out when adding a new one).

**69. Regularization Directions ($s$ vs. $\lambda$):**
- (a) Increasing budget **$s$ from $0$** (increasing flexibility):
  - Training RSS: **steadily decreases**; Test MSE: **U-shaped**; Variance: **steadily increases**; Squared Bias: **steadily decreases**.
- (b) Increasing penalty **$\lambda$ from $0$** (decreasing flexibility):
  - Training RSS: **steadily increases**; Test MSE: **U-shaped**; Variance: **steadily decreases**; Squared Bias: **steadily increases**.

**70. Bagging Majority Vote vs. Average Probability:**
- (a) **Majority vote:** 6 estimates $> 0.5$ vs. 4 estimates $< 0.5 \implies$ predict **Class A**.
- (b) **Average probability:** Mean $= \frac{4.05}{10} = \mathbf{0.405} < 0.5 \implies$ predict **Class B**.

**71. Piecewise Truncated-Power Basis Curve:**
- (a) For $X < 2$: $\hat{Y}(X) = 2 + X$. For $X \ge 2$: $\hat{Y}(X) = 2 + X - (X^2 - 4X + 4) = -X^2 + 5X - 2$.
- (b) $X$-intercept (on linear part): $(-2, 0)$; $Y$-intercept: $(0, 2)$; knot value at $X = 2$: $\hat{Y}(2) = \mathbf{4}$; parabola opens downward with vertex at $X = \frac{-5}{2(-1)} = \mathbf{2.5}$, where $\hat{Y}(2.5) = \mathbf{4.25}$.
- (c) **Continuous at $X = 2$:** Yes ($\hat{Y}(2^-) = 4 = \hat{Y}(2^+)$). **1st derivative continuous:** Yes ($\hat{Y}'(2^-) = 1$ and $\hat{Y}'(2^+) = -2(2) + 5 = 1$). **2nd derivative continuous:** No ($\hat{Y}''(2^-) = 0 \neq -2 = \hat{Y}''(2^+)$).

**72. Multilayer ReLU Network & Imbalanced Accuracy Trap:**
- (a) $f(\mathbf{X}) = \mathbf{W}^{(3)} \cdot \text{ReLU}\!\left(\mathbf{W}^{(2)} \cdot \text{ReLU}\!\left(\mathbf{W}^{(1)}\mathbf{X} + \mathbf{b}^{(1)}\right) + \mathbf{b}^{(2)}\right) + b^{(3)}$, where $\mathbf{W}^{(1)} \in \mathbb{R}^{3\times 5}, \mathbf{b}^{(1)} \in \mathbb{R}^3$, $\mathbf{W}^{(2)} \in \mathbb{R}^{4\times 3}, \mathbf{b}^{(2)} \in \mathbb{R}^4$, $\mathbf{W}^{(3)} \in \mathbb{R}^{1\times 4}, b^{(3)} \in \mathbb{R}$.
  Total parameters $= (5+1)(3) + (3+1)(4) + (4+1)(1) = 18 + 16 + 5 = \mathbf{39}$.
- (b) $\text{Accuracy} = \frac{2910}{3000} = \mathbf{97.0\%}$, while Class-1 $\text{Sensitivity} = \frac{0}{90} = \mathbf{0\%}$. High overall accuracy masks complete failure on the minority class whenever classes are heavily imbalanced.
