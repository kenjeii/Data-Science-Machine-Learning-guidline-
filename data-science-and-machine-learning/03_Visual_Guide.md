# Machine Learning Visual & Plot Recognition Guide

A visual field guide to **21 essential plots, curves, geometric diagrams, and architecture schematics** in statistical and machine learning. Each entry details the **axes**, **visual signature**, **conceptual meaning**, and **common pitfalls**.

---

## 1. Foundations & Bias–Variance Tradeoff

### 1. Training MSE vs. Test MSE vs. Flexibility
```text
MSE ^
    | \                     .--- Test MSE (U-shaped)
    |  \                   /
    |   \                 /
    |    \    ___________/
    |     \  /
    |------\/----------------------- Var(eps) (irreducible error floor)
    |       \
    |        \_____ Training MSE (monotonically decreasing)
    +----------------------------------> Flexibility (Model Complexity)
```
- **Axes:** X = Model flexibility / complexity; Y = Mean Squared Error (MSE).
- **Visual Signature:** Training MSE drops steadily toward 0; Test MSE forms a **U-shape** sitting above the horizontal dashed floor $\text{Var}(\varepsilon)$.
- **Three Regime Variants:**
  1. *Nonlinear true $f$, high noise:* Moderate flexibility hits the minimum; linear underfits and ultra-flexible models overfit.
  2. *Nearly linear true $f$, high noise:* Linear models sit near the minimum; Test MSE rises almost immediately with extra flexibility.
  3. *Strongly nonlinear true $f$, low noise:* Linear models suffer large bias; Test MSE drops sharply as flexibility rises before slowly turning up.
- **Common Pitfalls:**
  - Lowest training MSE does **not** imply lowest test MSE.
  - Expected test MSE cannot drop below irreducible noise $\text{Var}(\varepsilon)$.

### 2. Bias–Variance Decomposition Curves
```text
Error ^
      | \                         /  Test MSE (U-shape)
      |  \  Squared Bias         /  /
      |   \                     /  / Variance
      |    \                   /  /
      |     \____             /__/
      |----------\___________/--------- Var(eps)
      +----------------------------------> Flexibility
```
- **Visual Signature:** Squared Bias drops steeply then levels off; Variance remains low initially then climbs sharply; summing them with $\text{Var}(\varepsilon)$ yields the U-shaped Test MSE.
- **Common Pitfall:** Increasing flexibility lowers **bias** while raising **variance**—not both down together.

### 3. Flexibility vs. Interpretability Map
- **Axes:** X = Flexibility (low $\to$ high); Y = Interpretability (high $\to$ low).
- **Typical Progression (top-left to bottom-right):** Subset Selection / Lasso $\to$ Least Squares $\to$ GAMs / Single Trees $\to$ Bagging / Boosting / Random Forests $\to$ SVM / Deep Learning.
- **Common Pitfall:** Models in the upper-left are suited for **inference**; models in the lower-right prioritize **prediction**.

---

## 2. Linear Regression & Model Diagnostics

### 4. Interaction vs. No-Interaction Regression Lines (Quantitative $\times$ Qualitative)
```text
No Interaction (Parallel)          With Interaction (Different Slopes)
Y ^        / Group A               Y ^      / Group A
  |      /  / Group B                |    /   ___--- Group B
  |    /  /                          |  / ___---
  |  /  /                            |/__---
  +----------------> X               +----------------> X
```
- **Visual Signature:**
  - **Parallel lines:** Identical slope, different intercepts $\implies$ additive model (no interaction term).
  - **Non-parallel / intersecting lines:** Different slopes $\implies$ interaction term $X_1 \times X_2$ is active.

### 5. Residual Plots ($e_i$ vs. $\hat{y}_i$) — Non-Linearity & Heteroscedasticity
```text
(a) Ideal (Healthy)      (b) Non-Linearity (Curve)   (c) Heteroscedasticity (Funnel)
e ^                      e ^  . .             . .    e ^                 .  .
  | .  .   .  .   .        |     .           .         |            .  .   .
0 +------------------    0 +-------.-------.-----    0 +--.---.--.-----------
  |  .   .   .  .          |         . . .             |            .  .   .
  +-------------> y_hat    +-------------> y_hat       +-------------> y_hat
```
- **Visual Signatures & Remedies:**
  - **(a) Random band around 0:** Linear model assumptions are satisfied.
  - **(b) U-shape / curved trend:** **Non-linearity** $\implies$ transform predictors ($X^2, \log X, \sqrt{X}$).
  - **(c) Funnel / megaphone spread:** **Heteroscedasticity** (non-constant variance) $\implies$ transform response ($\log Y, \sqrt{Y}$) or use weighted least squares.
- **Common Pitfall:** Non-linearity is addressed by transforming **$X$**; heteroscedasticity is addressed by transforming **$Y$**.

### 6. Studentized Residual Plot (Outliers) & Leverage Plot
- **Outliers:** Studentized residuals $r_i$ vs. $\hat{y}_i$. Points outside $[-3, +3]$ indicate **outliers** (unusual $y_i$).
- **High-Leverage Points:** Leverage $h_i$ (or residuals vs. leverage). Isolated points far to the right with $h_i \gg \frac{p+1}{n}$ indicate **high leverage** (unusual $x_i$).
- **Common Pitfall:** Outliers have unusual **$y$**; high-leverage points have unusual **$x$** and can pull the regression line strongly even with modest residuals.

---

## 3. Classification

### 7. LDA vs. QDA vs. Bayes Decision Boundaries
- **Equal class covariances ($\Sigma_1 = \Sigma_2$):** True Bayes boundary is a **straight line**; LDA closely matches it, while QDA's curved boundary introduces unnecessary variance.
- **Unequal class covariances ($\Sigma_1 \neq \Sigma_2$):** True Bayes boundary is **curved (quadratic)**; QDA tracks it closely while LDA's straight line misclassifies substantial regions.
- **Common Pitfall:** Both Logistic Regression and LDA produce **linear** boundaries; QDA produces **quadratic** boundaries.

### 8. KNN Decision Boundaries & Error Rate vs. $1/K$
- **Boundary Plot:**
  - **$K = 1$ (high flexibility):** Jagged, fragmented islands around individual training points (0% training error, high test error).
  - **Large $K$ (low flexibility):** Smooth, nearly linear boundary (higher bias, lower variance).
- **Error Curve (Check the X-Axis!):**
  - If **X-axis = $1/K$** (flexibility increases left $\to$ right): Training error decreases monotonically; Test error is **U-shaped**.
  - If **X-axis = $K$** (flexibility decreases left $\to$ right): Training error *increases* with $K$; overfitting sits on the **left** (small $K$) and underfitting on the **right** (large $K$).

### 9. Classification Threshold vs. Error Rates
- **Axes:** X = Probability threshold ($0 \to 1$); Y = Error rate.
- **Three Curves:**
  - **Overall error rate (solid):** Shallow curve often near minimum around $0.5$.
  - **Missed positives ($1 - \text{Sensitivity}$, dashed):** Starts at $0$ and rises steeply as threshold increases.
  - **False positive rate ($1 - \text{Specificity}$, dotted):** Starts at $1$ and falls quickly as threshold increases.
- **Common Pitfall:** Lowering the threshold **increases Sensitivity** (fewer missed positives) at the cost of **lower Specificity** (more false positives).

### 10. ROC Curve & AUC
```text
Sensitivity (TPR) ^
                1 +  .-------*  Stronger classifier (higher AUC, closer to top-left)
                  | /      .'
                  |/     .'  Random guessing (diagonal, AUC = 0.5)
                  |    .'
                  |  .'
                0 +----------------> 1 - Specificity (FPR)
                  0               1
```
- **Axes:** Y = Sensitivity (TPR); X = $1 - \text{Specificity}$ (FPR).
- **Visual Signature:** Curves bowing closer to the **top-left corner** $(0, 1)$ have higher **AUC** and stronger overall discrimination across all thresholds. The 45° diagonal corresponds to random guessing ($\text{AUC} = 0.5$).
- **Common Pitfall:** Always evaluate **test ROC**, not training ROC; flexible classifiers can look near-perfect on training ROC while underperforming on unseen data.

---

## 4. Resampling Methods

### 11. Validation Set vs. 10-Fold CV vs. LOOCV Variability Plots
- **Validation Set (repeated random splits):** Widely scattered curves at different vertical MSE heights (high split variance).
- **10-Fold CV (repeated runs):** Tightly bundled, consistent curves.
- **LOOCV:** Single deterministic curve (identical on every repeat).
- **CV vs. True Test Error Plot:** Even if CV slightly shifts vertically above or below the true test error curve, its **minimum** reliably tracks the true optimal flexibility level.

---

## 5. Model Selection & Regularization

### 12. Subset Selection Metrics vs. Number of Predictors
- **Training RSS:** Strictly decreases with # predictors.
- **Training $R^2$:** Strictly increases with # predictors.
- **$C_p$ / AIC and BIC:** U-shaped — choose the **minimum**. BIC's minimum occurs at **fewer predictors** than AIC/$C_p$ because $\log(n) > 2$ (for $n > 7$) penalizes model size more strongly.
- **Adjusted $R^2$:** Inverted U-shape — choose the **maximum**.

### 13. Ridge vs. LASSO Geometric Constraint Regions
```text
     LASSO (|b1| + |b2| <= s)               Ridge (b1^2 + b2^2 <= s)
            b2 ^                                   b2 ^
               |     (((b_hat)))                      |     (((b_hat)))
              /|\  ((  OLS  ))                      .-+-. ((  OLS  ))
             / | \                                 /  |  \
       -----+--+--+-----> b1                 -----+---+----+-----> b1
             \ | /                                 \  |  /
              \|/                                   '-+-'
   Ellipse hits CORNER on axis -> b1 = 0!    Ellipse hits smooth arc -> b1, b2 != 0
```
- **Visual Signature:** Concentric ellipses denote constant RSS contours centered at $\hat{\beta}_{\text{OLS}}$. The regularized estimate is the **first contact point** between an expanding ellipse and the constraint region.
- **Geometric Insight:** The $L_1$ diamond has sharp **corners on the coordinate axes**, producing exact zeros (feature selection). The $L_2$ circle has no corners, shrinking estimates without zeroing them.

### 14. Ridge vs. LASSO Coefficient Shrinkage Paths (vs. $\lambda$)
- **Axes:** X = $\lambda$ (or $\log \lambda$); Y = Standardized coefficient estimates $\hat{\beta}_j$.
- **Ridge:** Smooth curves asymptotically converging toward 0 without hitting exact 0.
- **LASSO:** Piecewise trajectories hitting **exact 0** sequentially as $\lambda$ increases.

---

## 6. Nonlinear Modeling

### 15. Step Function, Piecewise Polynomial, Cubic Spline, and Natural Spline Curves
- **Step Function:** Horizontal stair-steps with abrupt vertical jumps at cutpoints.
- **Unconstrained Piecewise Cubic:** Visible **vertical discontinuity (jump)** at a knot.
- **Continuous Piecewise Cubic:** Connected at the knot, but displays a sharp **kink**.
- **Cubic Spline:** Completely smooth across knots (continuous value, 1st, and 2nd derivatives).
- **Natural Cubic Spline vs. High-Degree Polynomial:** High-degree polynomials oscillate wildly near extreme $X$ boundaries; natural cubic splines remain straight (linear) and stable at boundaries with narrower confidence bands.

---

## 7. Tree-Based Methods & Ensembles

### 16. Decision Tree Diagram $\leftrightarrow$ 2D Partition Map
```text
        [ X1 < t1 ]                     X2 ^
         /       \                         |  R2  |
   [ X2 < t2 ]    R3                    t2 +------+  R3
     /     \                               |  R1  |
    R1      R2                             +------+--------> X1
                                                  t1
```
- **Visual Signature:** Decision trees always partition feature space using **axis-aligned horizontal and vertical cuts** into rectangles.
- **Linear vs. Tree Boundary Comparison:** Diagonal linear boundaries require a jagged staircase approximation from a tree, whereas rectangular box boundaries are captured cleanly by a tree and missed by a linear boundary.

### 17. Classification Impurity Curves ($p \in [0, 1]$)
```text
Impurity ^
     1.0 |        .---.  Cross-Entropy (base-2 peaks at 1.0)
         |      .'     '.
     0.5 |     /   .-.   \  Gini = 2p(1-p) & Misclassification (tent, peaks at 0.5)
         |    /  .'   '.  \
       0 +---+-------------+---> p
         0        0.5      1
```
- **Visual Signature:** All three equal $0$ at pure nodes ($p = 0, 1$) and peak at $p = 0.5$. Misclassification error forms a sharp **tent/triangle** (linear slopes, non-differentiable peak), while Gini and Cross-Entropy are **smooth concave arches** (more sensitive to purity shifts).

### 18. Pruning Curve & Ensemble Error vs. Number of Trees ($B$)
- **Pruning Plot (Error vs. Tree Size):** Training error declines strictly; CV/Test error is U-shaped (choose minimum).
- **Bagging vs. Random Forests (Test Error vs. $B$):** Error drops steeply then **plateaus flat** as $B$ grows (does **not** overfit with large $B$). Random Forests ($m \approx \sqrt{p}$) generally plateau below Bagging ($m = p$).
- **Boosting (Test Error vs. $B$):** Decreases initially, then can **creep back up** if $B$ is too large (overfitting).

---

## 8. Support Vector Machines (SVM)

### 19. SVM Margin, Slack Violations, Effect of $C$, & Kernel Boundaries
- **Maximal Margin Classifier:** Solid separating line centered inside two parallel dashed margin boundaries; points touching the dashed lines are **support vectors**.
- **Soft Margin (Support Vector Classifier):**
  - Strictly outside the slab on the correct side: $\epsilon_i = 0$ (not support vectors).
  - On the dashed line or inside the slab on the correct side: $0 \le \epsilon_i \le 1$ (support vectors, correctly classified).
  - Across the solid line on the wrong side: $\epsilon_i > 1$ (support vectors, misclassified).
- **Effect of Slack Budget $C$ ($\sum \epsilon_i \le C$):**
  - **Larger $C$** $\implies$ **wider** dashed margin slab with more margin violations (higher bias, lower variance).
  - **Smaller $C$** $\implies$ **narrower** dashed margin slab with fewer violations (lower bias, higher variance).
- **Kernel Boundaries:**
  - **Linear kernel:** Straight line.
  - **Polynomial kernel:** Smooth curved open boundary.
  - **Radial (RBF) kernel:** Closed nonlinear loops / islands wrapping around non-linear clusters.

---

## 9. PCA & Principal Components Regression

### 20. PCA Biplot & Scree Plot
- **PCA Biplot:** X-axis = PC1 scores, Y-axis = PC2 scores. Points show projected observations; **loading arrows** show each feature's contribution to PC1 and PC2 (horizontal arrows dominate PC1; vertical arrows dominate PC2).
- **Scree Plot:**
  - *PVE vs. PC index:* Drops sharply then levels off; pick the component count at the **"elbow"**.
  - *Cumulative PVE vs. PC index:* Rises monotonically from $\text{PVE}_1$ to $1.0$.

---

## 10. Deep Learning

### 21. Neural Network Architecture Diagrams
- **MLP (Single/Multilayer Perceptron):** Vertical layers of nodes (Input $X_1 \dots X_p \to$ Hidden $A_k \to$ Output $Y$) with full layer-to-layer connections. Include $+1$ bias per feeding layer when counting parameters.
- **CNN:** Image grid $\to$ **Convolution** (sliding local filters) $\to$ **Pooling** (spatial downsampling) $\to$ repeated blocks $\to$ output class probabilities.
- **RNN:** Sequential inputs $X_1, X_2, \dots, X_L$ feeding into linked hidden states $A_1 \to A_2 \to \dots \to A_L \to$ output $Y$.
