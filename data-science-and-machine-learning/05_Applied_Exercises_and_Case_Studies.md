# Applied Exercises, Analytical Derivations & Modeling Patterns

A curated open-source collection of high-value conceptual derivations, analytical exercises, and practical modeling workflows that bridge statistical learning theory with hands-on implementation.

---

## 1. Choosing Flexible vs. Inflexible Methods Across Four Data Regimes

| Data Regime | Better Choice | Why |
|---|---|---|
| **Extremely large $n$, small $p$** | **Flexible** | Abundant observations keep variance low while allowing the model to capture subtle patterns without imposing rigid bias. |
| **Extremely large $p$, small $n$** | **Inflexible** | High dimensionality with limited data causes flexible models to severely overfit; restrictive models control variance. |
| **Highly nonlinear true $f(\mathbf{X})$** | **Flexible** | Restrictive (e.g., linear) models suffer severe approximation bias; flexible models can adapt to curvature. |
| **Extremely high noise variance $\sigma^2 = \text{Var}(\varepsilon)$** | **Inflexible** | Flexible methods chase random noise (severe overfitting); simpler models remain stable against irreducible noise. |

---

## 2. Linear Interaction Analysis: Crossover Points & Coefficient Magnitude Pitfall

Consider a linear model with quantitative predictors $X_1, X_2$, binary group indicator $X_3 \in \{0, 1\}$, and interaction terms:
$$\hat{Y} = \hat{\beta}_0 + \hat{\beta}_1 X_1 + \hat{\beta}_2 X_2 + \hat{\beta}_3 X_3 + \hat{\beta}_4 X_1 X_2 + \hat{\beta}_5 X_1 X_3$$

### Finding the Group Crossover Point
Holding $X_1$ and $X_2$ fixed, the predicted difference between Group 1 ($X_3 = 1$) and Group 0 ($X_3 = 0$) is:
$$\hat{Y}_{X_3=1} - \hat{Y}_{X_3=0} = \hat{\beta}_3 + \hat{\beta}_5 X_1$$
- If $\hat{\beta}_3 > 0$ and $\hat{\beta}_5 < 0$, the two groups cross at:
  $$X_1^* = -\frac{\hat{\beta}_3}{\hat{\beta}_5}$$
- Below $X_1^*$, Group 1 has a higher predicted response; above $X_1^*$, Group 0 surpasses Group 1.

### Conceptual Pitfall: Small Coefficient Magnitude $\neq$ Statistical Insignificance
- **Question:** If an interaction coefficient (such as $\hat{\beta}_4 = 0.01$) is numerically very small, does that prove there is little evidence of an interaction effect?
- **Answer:** **No (False).** Coefficient magnitude depends directly on the measurement scale of $X_1$ and $X_2$ (e.g., if $X_1 X_2$ is in the hundreds or thousands, $0.01 \cdot X_1 X_2$ is substantial). Statistical significance must always be evaluated via the **$t$-statistic and p-value**, never raw coefficient size.

---

## 3. Inverse Logistic Regression: Solving for the 50% Decision Threshold

Given a fitted binary logistic model:
$$P(Y = 1 \mid X_1, X_2) = \frac{e^{\hat{\beta}_0 + \hat{\beta}_1 X_1 + \hat{\beta}_2 X_2}}{1 + e^{\hat{\beta}_0 + \hat{\beta}_1 X_1 + \hat{\beta}_2 X_2}}$$
To find the input value $X_1$ required to achieve a **50% probability** ($P(Y=1) = 0.5$) at a given $X_2$:
1. Use the identity $P(Y = 1) = 0.5 \iff \text{odds} = 1 \iff \text{log-odds} = 0$:
   $$\hat{\beta}_0 + \hat{\beta}_1 X_1 + \hat{\beta}_2 X_2 = 0$$
2. Solve directly for $X_1$:
   $$X_1 = \frac{-\hat{\beta}_0 - \hat{\beta}_2 X_2}{\hat{\beta}_1}$$
*(More generally, for any target probability $p^*$, set the linear predictor equal to $\log\left(\frac{p^*}{1 - p^*}\right)$.)*

---

## 4. LDA vs. QDA: Training Error, Test Error, and Sample Size Scaling

| Scenario | Training Set Winner | Test Set Winner | Key Reasoning |
|---|---|---|---|
| **True Bayes boundary is linear** | **QDA** (typically slightly better) | **LDA** | QDA's extra flexibility fits training noise slightly closer, but LDA aligns with the true boundary and avoids overfitting. |
| **True Bayes boundary is nonlinear** | **QDA** | **QDA** (given adequate $n$) | LDA suffers high bias from forcing a straight boundary; QDA captures quadratic curvature. |
| **Sample size $n$ grows large** | — | **QDA improves relative to LDA** | Estimating class-specific covariance matrices $\Sigma_k$ becomes much less noisy as $n \to \infty$, reducing QDA's variance penalty. |

> **Common Pitfall:** Even though QDA is theoretically flexible enough to represent a linear boundary as a special case, **LDA still beats QDA on test data when the true boundary is linear** on finite samples because QDA estimates far more covariance parameters (higher variance / overfitting).

---

## 5. Bootstrap Inclusion & Out-of-Bag (OOB) Probabilities

When drawing a bootstrap sample of size $n$ **with replacement** from $n$ observations:
1. Probability the 1st draw is **not** observation $j$: $1 - \frac{1}{n}$.
2. Probability the 2nd draw is **not** observation $j$: $1 - \frac{1}{n}$ (draws are independent because sampling is with replacement).
3. Probability observation $j$ is **omitted completely** from all $n$ draws (**Out-of-Bag probability**):
   $$P(j \notin \text{bootstrap sample}) = \left(1 - \frac{1}{n}\right)^n \xrightarrow{n \to \infty} e^{-1} \approx 0.368$$
4. Probability observation $j$ appears **at least once** in the bootstrap sample:
   $$P(j \in \text{bootstrap sample}) = 1 - \left(1 - \frac{1}{n}\right)^n \xrightarrow{n \to \infty} 1 - e^{-1} \approx 0.632$$

*Takeaway:* Roughly **63.2%** of unique observations appear in each bootstrap resample, leaving about **36.8%** as out-of-bag (OOB) validation points.

---

## 6. LOOCV Determinism & Nested Subset Selection Properties

### Why Changing the Random Seed Does Not Affect LOOCV
- Because LOOCV sets $k = n$ and holds out each individual observation exactly once, there is **no randomness** in the train/validation partitioning. Re-running LOOCV under a different random seed yields the **exact same** CV error. (By contrast, validation set splits and $k$-fold CV with $k < n$ depend on random fold assignments.)

### Best Subset vs. Forward vs. Backward Stepwise Selection
Comparing the $k$-predictor models produced by all three methods on a single dataset:
- **Smallest Training RSS:** Always **Best Subset Selection**, because it exhaustively searches all $\binom{p}{k}$ combinations of size $k$.
- **Smallest Test MSE:** **Cannot be determined** from training fit alone; depends on out-of-sample generalization.
- **Nested Subset Rules (Does the $k$-variable model stay inside the $(k+1)$-variable model?):**
  - Forward ($k$) $\subseteq$ Forward ($k+1$): **True** (adds one predictor greedily without removing prior ones).
  - Backward ($k$) $\subseteq$ Backward ($k+1$): **True** (removes one predictor greedily from the $(k+1)$-variable set).
  - Backward ($k$) $\subseteq$ Forward ($k+1$): **False** (greedy paths can diverge).
  - Forward ($k$) $\subseteq$ Backward ($k+1$): **False** (greedy paths can diverge).
  - Best Subset ($k$) $\subseteq$ Best Subset ($k+1$): **False** (an optimal $(k+1)$-variable combination can replace predictors from the optimal $k$-variable model).

---

## 7. Regularization Mechanics: Constraint Budget $s$ vs. Penalty Weight $\lambda$

Both Ridge and LASSO are **less flexible** than OLS and improve test accuracy whenever the **increase in squared bias is smaller than the decrease in variance**.

Watch the **opposite directions** of the constrained form (budget $s$) versus the penalized form (penalty $\lambda$):

| Quantity | As Budget $s$ Increases from $0$ ($\sum \|\beta_j\| \le s$ or $\sum \beta_j^2 \le s$) | As Penalty $\lambda$ Increases from $0$ ($\text{RSS} + \lambda \cdot \text{penalty}$) |
|---|---|---|
| **Model Flexibility** | Increases (null $\to$ OLS) | Decreases (OLS $\to$ null) |
| **Training RSS** | Steadily **decreases** | Steadily **increases** |
| **Test MSE** | **U-shaped** (decreases, then increases) | **U-shaped** (decreases, then increases) |
| **Variance** | Steadily **increases** | Steadily **decreases** |
| **Squared Bias** | Steadily **decreases** | Steadily **increases** |
| **Irreducible Error $\text{Var}(\varepsilon)$** | Remains **constant** | Remains **constant** |

---

## 8. Bagging Aggregation: Majority Vote vs. Average Probability

For binary classification ensembles producing $B$ bootstrapped probability estimates $\hat{p}_1, \dots, \hat{p}_B$ for Class 1 at point $X$:
- **Majority Vote:** Count how many trees predict $\hat{p}_b > 0.5$, and select the majority class.
- **Average Probability:** Compute $\bar{p} = \frac{1}{B}\sum_{b=1}^B \hat{p}_b$, and predict Class 1 if $\bar{p} > 0.5$.

**Key Insight:** The two rules can **disagree**! For example, if 6 trees give weak positives ($0.55$–$0.65$) while 4 trees give strong negatives ($0.05$–$0.15$), **majority vote** chooses Class 1 ($6 > 4$), whereas **average probability** ($\bar{p} < 0.5$) chooses Class 0 because it retains confidence magnitude.

---

## 9. Piecewise Truncated-Power Basis Sketching & Smoothness Analysis

Suppose a regression model uses basis functions:
$$b_1(X) = X, \qquad b_2(X) = (X - c)^2 I(X \ge c)$$
yielding $\hat{Y}(X) = \hat{\beta}_0 + \hat{\beta}_1 X + \hat{\beta}_2 (X - c)^2 I(X \ge c)$.

**How to analyze & sketch any truncated-power basis curve:**
1. **Left of the knot ($X < c$):** Indicator is $0 \implies$ purely linear: $\hat{Y}(X) = \hat{\beta}_0 + \hat{\beta}_1 X$ (constant slope $\hat{\beta}_1$).
2. **Right of the knot ($X \ge c$):** Indicator is $1 \implies$ quadratic: expand $\hat{\beta}_0 + \hat{\beta}_1 X + \hat{\beta}_2 (X - c)^2 = aX^2 + bX + d$.
   - Concavity: opens downward if $\hat{\beta}_2 < 0$, upward if $\hat{\beta}_2 > 0$.
   - Vertex: $X_{\text{vertex}} = -\frac{b}{2a}$.
3. **Smoothness at the knot $X = c$:**
   - Value: $\hat{Y}(c^-) = \hat{Y}(c^+)$ (**continuous**).
   - 1st derivative: $\hat{Y}'(c^-) = \hat{\beta}_1$ and $\hat{Y}'(c^+) = \hat{\beta}_1 + 2\hat{\beta}_2(c - c) = \hat{\beta}_1$ (**continuous 1st derivative**!).
   - 2nd derivative: $\hat{Y}''(c^-) = 0$ vs. $\hat{Y}''(c^+) = 2\hat{\beta}_2 \neq 0$ (**discontinuous 2nd derivative**).

---

## 10. Explicit Matrix Formulation of a Multilayer Neural Network

For a 2-hidden-layer network with $p$ inputs, $L_1$ units in Hidden Layer 1, $L_2$ units in Hidden Layer 2, $1$ output, and ReLU activation:
$$f(\mathbf{X}) = \mathbf{W}^{(3)} \cdot \text{ReLU}\!\left(\mathbf{W}^{(2)} \cdot \text{ReLU}\!\left(\mathbf{W}^{(1)}\mathbf{X} + \mathbf{b}^{(1)}\right) + \mathbf{b}^{(2)}\right) + b^{(3)}$$
- $\mathbf{W}^{(1)} \in \mathbb{R}^{L_1 \times p}$, $\mathbf{b}^{(1)} \in \mathbb{R}^{L_1}$ $\implies (p + 1)L_1$ parameters
- $\mathbf{W}^{(2)} \in \mathbb{R}^{L_2 \times L_1}$, $\mathbf{b}^{(2)} \in \mathbb{R}^{L_2}$ $\implies (L_1 + 1)L_2$ parameters
- $\mathbf{W}^{(3)} \in \mathbb{R}^{1 \times L_2}$, $b^{(3)} \in \mathbb{R}$ $\implies (L_2 + 1)$ parameters
- **Total parameters:** $(p + 1)L_1 + (L_1 + 1)L_2 + (L_2 + 1)$.

---

## 11. Practical Modeling & Evaluation Pitfalls

1. **Preventing Data Leakage When Scaling:** Always fit `StandardScaler` on the **training set only**, then apply `.transform()` to the test set (best done inside a `Pipeline` during cross-validation). Essential for Ridge, LASSO, SVM, PCA/PCR, KNN, and Neural Networks.
2. **Majority-Class Collapse on Imbalanced Datasets:** When one class makes up ~97% of the data, a degenerate classifier (such as an under-tuned neural network or overly regularized SVM) can predict **all observations as the majority class**, scoring 97% accuracy while achieving **0% Sensitivity (Recall)** on the minority class. Always inspect the **confusion matrix, precision, recall, and F1-score**.
3. **Random Forest Feature Subset ($m$) Curve:** Setting $m = 1$ severely restricts split choices and hurts accuracy; increasing $m$ drops test error quickly until it flattens around moderate values ($m \approx \sqrt{p}$ or $p/3$); setting $m = p$ recovers Bagging, which can have slightly higher error due to correlated trees.
4. **Software vs. Theoretical SVM $C$ Convention:**
   - **Slack-budget formulation** ($\sum \epsilon_i \le C$): small $C$ = narrow margin (high variance); large $C$ = wide margin (high bias).
   - **Penalized hinge-loss software APIs** (e.g., `scikit-learn`'s `SVC(C=...)`): $C$ multiplies the misclassification penalty, so **tiny `C` (e.g., `0.01`)** produces an ultra-wide margin / severe underfitting (often predicting only the majority class), while **large `C`** produces a narrow margin / low bias. Always verify which parameterization is in use!
