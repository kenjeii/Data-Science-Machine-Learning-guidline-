# Machine Learning Q&A Study Deck (Question + Immediate Solution)

> Designed for rapid, scroll-free review: every question is paired directly with its answer, step-by-step calculation, and key conceptual trap right underneath.

---

## Part A: True / False — Core Concepts & Common Traps (Q1–Q15)

**Q1.** A simpler (more restrictive) learning method can achieve lower test MSE than a more flexible method on the same dataset.
> **Answer: True.** Highly flexible models can overfit random training noise (high variance), so a simpler model often generalizes better on unseen test data.

**Q2.** Increasing model flexibility always decreases training MSE and always decreases test MSE.
> **Answer: False.** Training MSE decreases monotonically with flexibility, but Test MSE is **U-shaped**—it drops initially as bias falls, then rises once variance (overfitting) dominates.

**Q3.** Logistic regression can only be used for binary classification, whereas LDA can only be used for multi-class classification ($K \ge 3$).
> **Answer: False.** Logistic regression extends to $K > 2$ classes via **multinomial logistic regression**, and LDA works for both binary ($K = 2$) and multi-class problems.

**Q4.** In multiple linear regression, adding a completely irrelevant noise predictor will never decrease $R^2$, and it will never decrease Adjusted $R^2$.
> **Answer: False.** **Trap:** $R^2$ never decreases when adding predictors, but **Adjusted $R^2$ ($R_a^2$) CAN decrease** because it penalizes extra degrees of freedom ($n - p - 1$).

**Q5.** A 95% prediction interval for an individual new response $Y$ is always wider than a 95% confidence interval for the average response $E(Y \mid X)$ at the same $X$.
> **Answer: True.** Prediction intervals account for both parameter estimation uncertainty **and** the irreducible random error $\varepsilon$ around the mean.

**Q6.** The one-fit shortcut formula for LOOCV, $\text{CV}_{(n)} = \frac{1}{n}\sum_{i=1}^n \left(\frac{y_i - \hat{y}_i}{1 - h_i}\right)^2$, applies to all supervised learning models including logistic regression and LDA.
> **Answer: False.** **Trap:** This closed-form shortcut holds **only** for OLS linear and polynomial regression—not logistic regression, LDA, trees, or SVMs.

**Q7.** In the bootstrap, each resampled dataset of size $n$ is drawn from the original dataset **without** replacement.
> **Answer: False.** Bootstrap samples are drawn **WITH replacement** (drawing $n$ points without replacement would just reproduce the exact same dataset every time).

**Q8.** Backward stepwise selection can be applied even when the number of predictors $p$ exceeds the number of observations $n$ ($p > n$).
> **Answer: False.** **Trap:** Backward stepwise starts by fitting the full OLS model, which requires **$n > p$**. Only **Forward** stepwise selection works when $p > n$.

**Q9.** Ridge regression shrinks coefficient estimates toward zero and sets irrelevant coefficients to exactly zero, thereby performing variable selection.
> **Answer: False.** **Trap:** That describes **LASSO ($L_1$)**, not Ridge ($L_2$). Ridge shrinks coefficients toward zero without forcing exact zeros.

**Q10.** A smoothing spline with tuning parameter $\lambda = 0$ degenerates into a simple straight-line linear regression fit.
> **Answer: False.** **Trap:** $\lambda = 0$ removes the roughness penalty, so $\hat{g}$ **interpolates** every training point (high variance). Simple linear regression occurs as **$\lambda \to \infty$**.

**Q11.** Decision trees require creating dummy variables in order to use qualitative (categorical) predictors.
> **Answer: False.** One major advantage of decision trees is that they split categorical predictors natively without dummy coding.

**Q12.** Increasing the number of trees $B$ to a very large value can cause Boosting to overfit, whereas Bagging and Random Forests do not overfit simply by increasing $B$.
> **Answer: True.** Boosting fits trees sequentially to residuals (so huge $B$ can overfit noise); Bagging and Random Forests average independent trees, so test error simply plateaus as $B$ grows.

**Q13.** In a Support Vector Classifier (soft margin), moving a training observation that lies strictly on the correct side of the margin ($\epsilon_i = 0$) does not change the fitted decision boundary.
> **Answer: True.** Only **support vectors** (points on the margin or violating it) determine the hyperplane; non-support vectors have $\alpha_i = 0$.

**Q14.** Principal Components Regression (PCR) is a feature selection method because it discards unimportant original predictors when retaining only the first $M < p$ principal components.
> **Answer: False.** **Trap:** Every principal component is a linear combination of **all $p$** original predictors, so PCR is **NOT** feature selection.

**Q15.** On small datasets with modest $n$ and $p$, simpler regularized methods such as Lasso can outperform deep neural networks in test prediction accuracy.
> **Answer: True.** Deep learning shines when training sample size $n$ is very large; on small tabular datasets, simpler regularized models often achieve lower test error.

---

## Part B: Multiple Choice — Conceptual Reasoning (Q16–Q45)

### Foundations & Bias–Variance

**Q16.** Which statement best distinguishes **prediction** from **inference**?
- A. Prediction requires linear models, while inference requires neural networks.
- B. In prediction, $\hat{f}$ can often be treated as a black box; in inference, knowing the exact form of $\hat{f}$ is essential to understand how $\mathbf{X}$ relates to $Y$.
- C. Prediction applies only to unsupervised learning, while inference applies to supervised learning.
- D. Inference minimizes test MSE, while prediction minimizes training MSE.
> **Answer: B.** Prediction cares only about accurate $\hat{Y}$ (black-box models allowed); inference cares about *how* each $X_j$ drives $Y$ (interpretability required).

**Q17.** In $\text{Test MSE} = \text{Bias}^2 + \text{Variance} + \text{Var}(\varepsilon)$, what typically occurs as a learning method becomes **more flexible**?
- A. Both bias and variance decrease.
- B. Bias increases and variance decreases.
- C. Bias decreases and variance increases.
- D. Irreducible error $\text{Var}(\varepsilon)$ decreases.
> **Answer: C.** Higher flexibility reduces approximation **bias** while increasing sample-to-sample **variance**; $\text{Var}(\varepsilon)$ is fixed/irreducible.

**Q18.** Which of the following is an **unsupervised** learning task?
- A. Detecting fraudulent financial transactions using historical labeled fraud records.
- B. Predicting apartment prices from floor area and neighborhood features.
- C. Grouping users into behavioral segments using only usage and demographic features (no target label).
- D. Classifying incoming messages as spam or legitimate.
> **Answer: C.** Unsupervised learning has only inputs $\mathbf{X}$ and no observed response label $Y$ (e.g., clustering, PCA).

### Linear Regression & Diagnostics

**Q19.** In a marketing dataset, simple linear regression of `revenue` on `print_spend` yields a highly significant positive slope ($p < 0.001$), whereas multiple linear regression on `video_spend`, `audio_spend`, and `print_spend` yields an insignificant slope for `print_spend` ($p = 0.84$). Why?
- A. `print_spend` has a nonlinear relationship with `revenue`.
- B. `print_spend` is positively correlated with another effective channel (e.g., `audio_spend`), so in simple regression it receives proxy credit for that channel's effect.
- C. Multiple linear regression always inflates p-values for every predictor.
- D. `revenue` must be treated as a categorical variable.
> **Answer: B.** Classic confounding / proxy credit in simple vs. multiple regression when predictors are correlated.

**Q20.** A qualitative predictor `Region` has 4 categories (North, South, East, West). How many dummy variables should be created in a linear regression model with an intercept?
- A. 1 | B. 3 | C. 4 | D. 5
> **Answer: B (3).** For $k$ categories alongside an intercept, always create **$k - 1$** dummy variables; the omitted category serves as the baseline ($\beta_0$).

**Q21.** Which of the following is **NOT** a problem addressed in linear regression model diagnostics?
- A. Collinearity | B. Heteroscedasticity | C. Outliers | D. Regularization
> **Answer: D.** The five diagnostic issues are non-linearity, heteroscedasticity, outliers, high-leverage points, and collinearity. Regularization is a shrinkage technique.

**Q22.** A residual plot ($e_i$ vs. $\hat{y}_i$) exhibits a pronounced **funnel (megaphone) shape** where spread widens as $\hat{y}_i$ increases. What issue is present and what is a standard remedy?
- A. Non-linearity; add $X^2$ and $X^3$ terms.
- B. Heteroscedasticity; apply a concave transformation to the response (e.g., $\log Y$ or $\sqrt{Y}$) or use weighted least squares.
- C. Collinearity; drop the predictor with the largest VIF.
- D. High leverage; remove all observations with $|r_i| > 3$.
> **Answer: B.** Funnel shape = non-constant variance (**heteroscedasticity**) $\implies$ transform **$Y$** (whereas a curve = non-linearity $\implies$ transform **$X$**).

**Q23.** A predictor $X_3$ has $\text{VIF}(\hat{\beta}_3) = 12.5$. What is the primary statistical consequence?
- A. The fitted $R^2$ becomes negative.
- B. $\text{SE}(\hat{\beta}_3)$ is inflated, reducing the $t$-statistic and potentially masking true predictor significance.
- C. The OLS intercept $\hat{\beta}_0$ becomes undefined.
- D. All residuals become strictly positive.
> **Answer: B.** $\text{VIF} > 5$ indicates serious collinearity, which inflates $\text{SE}(\hat{\beta}_j)$ and shrinks $t = \hat{\beta}_j / \text{SE}(\hat{\beta}_j)$.

### Classification

**Q24.** In logistic regression $\log\!\left(\frac{P(Y=1)}{1-P(Y=1)}\right) = \beta_0 + \beta_1 X$, if $\hat{\beta}_1 = 0.05 > 0$, which interpretation is **correct**?
- A. Increasing $X$ by 1 unit increases $P(Y=1)$ by exactly $0.05$.
- B. Increasing $X$ by 1 unit increases the **log-odds** of $Y=1$ by $0.05$, and $P(Y=1)$ increases monotonically with $X$.
- C. Increasing $X$ by 1 unit multiplies $P(Y=1)$ by $0.05$.
- D. There is no relationship between $X$ and $P(Y=1)$.
> **Answer: B.** $\beta_1$ is linear in **log-odds** (not raw probability); positive $\beta_1$ means $P(Y=1)$ rises monotonically (S-curve) with $X$.

**Q25.** When does **QDA** tend to outperform **LDA**?
- A. When all classes share identical covariance matrices and $n$ is very small.
- B. When classes have substantially different variance/covariance matrices and $n$ is large enough to estimate them accurately.
- C. When the true decision boundary is strictly linear.
- D. When all predictors are strictly binary.
> **Answer: B.** QDA fits class-specific $\Sigma_k$ (quadratic boundary), beating LDA when $\Sigma_k$ truly differ and $n$ is large enough to avoid high variance.

**Q26.** What core assumption simplifies density estimation in the **Naïve Bayes** classifier?
- A. All predictors follow a shared normal distribution across all classes.
- B. Within each class, the predictors are conditionally independent: $f_k(x) = \prod_{j=1}^p f_{kj}(x_j)$.
- C. The decision boundary is always a straight line.
- D. All classes have equal prior probabilities $\pi_k = 1/K$.
> **Answer: B.** Conditional independence within each class eliminates estimating feature correlations (cuts variance when $n$ is small relative to $p$).

**Q27.** For a KNN classifier, as $K$ increases from $K = 1$ to $K = 50$:
- A. Flexibility increases, bias decreases, and variance increases.
- B. Flexibility decreases, bias increases, and variance decreases.
- C. Both training error and test error strictly decrease to zero.
- D. The decision boundary becomes more jagged and nonlinear.
> **Answer: B.** Flexibility is proportional to **$1/K$**; larger $K$ smooths the boundary (higher bias, lower variance).

**Q28.** On an imbalanced binary classification problem, lowering the probability threshold from $0.5$ to $0.2$ will generally:
- A. Decrease Sensitivity and increase Specificity.
- B. Increase Sensitivity (catch more true positives) and decrease Specificity (more false positives).
- C. Increase both Sensitivity and Specificity simultaneously.
- D. Change the AUC of the ROC curve.
> **Answer: B.** Lowering threshold predicts more positives $\implies$ higher Sensitivity, lower Specificity. **Trap:** AUC is threshold-invariant!

**Q29.** On a ROC curve (Sensitivity vs. $1 - \text{Specificity}$), a classifier lying directly on the 45-degree diagonal line has:
- A. Perfect classification performance ($\text{AUC} = 1.0$).
- B. Performance equivalent to random guessing ($\text{AUC} = 0.5$).
- C. Zero false positive rate at all thresholds.
- D. Higher sensitivity than any other classifier.
> **Answer: B.** The 45° diagonal corresponds to random coin-flipping ($\text{AUC} = 0.5$); ideal is top-left corner $(0, 1)$ with $\text{AUC} = 1.0$.

### Resampling

**Q30.** Compared to the Validation Set Approach, what are the two main advantages of **LOOCV**?
- A. Much faster computation and smaller training set size.
- B. Less bias in estimating test error (trains on $n-1$ observations) and deterministic results across repeated runs.
- C. Guaranteed lower training MSE and exact variable selection.
- D. Works only on classification problems and avoids calculating residuals.
> **Answer: B.** LOOCV trains on almost the full dataset ($n-1$, low bias) and has zero split randomness.

**Q31.** Why are **$K = 5$ and $K = 10$** widely used in $K$-fold Cross-Validation?
- A. They always produce zero variance and zero bias.
- B. They empirically yield test error estimates with neither excessively high bias nor very high variance, at far lower computational cost than LOOCV.
- C. They allow use of the one-fit shortcut formula for every model family.
- D. They require no splitting of the dataset.
> **Answer: B.** Empirical sweet spot balancing bias, variance, and runtime.

### Model Selection & Regularization

**Q32.** LASSO improves the predictive accuracy of a linear regression model primarily by:
- A. Reducing variance (in exchange for a small increase in bias).
- B. Reducing bias to zero.
- C. Reducing both bias and variance simultaneously.
- D. Driving training RSS lower than OLS.
> **Answer: A.** Shrinkage adds a little bias to achieve a substantial **variance reduction** (beats OLS whenever $\Delta\text{Bias}^2 < |\Delta\text{Var}|$).

**Q33.** Compared with AIC and $C_p$, **BIC** typically selects:
- A. Larger models, because it omits a complexity penalty.
- B. Smaller models, because $\log(n) > 2$ (for $n > 7$) penalizes extra predictors more heavily.
- C. The exact same model as training $R^2$ (all $p$ predictors).
- D. Models with the largest training RSS.
> **Answer: B.** Compare $\text{BIC} = \frac{1}{n}(\text{RSS} + \log(n)d\hat{\sigma}^2)$ vs. $C_p = \frac{1}{n}(\text{RSS} + 2d\hat{\sigma}^2)$; heavier penalty $\implies$ sparser model.

**Q34.** When is **Ridge Regression** generally expected to outperform **LASSO** in prediction accuracy?
- A. When only 2 out of 50 predictors truly influence the response.
- B. When the response depends on many predictors with roughly comparable effect sizes.
- C. When an interpretable sparse model with exact zeros is required.
- D. When $\lambda = 0$.
> **Answer: B.** Ridge excels under dense effects; LASSO excels under sparsity. (At $\lambda = 0$, both equal OLS.)

### Nonlinear Modeling

**Q35.** Why is a **Natural Cubic Spline** often preferred over an ordinary Cubic Spline or high-degree polynomial?
- A. It removes continuity requirements at interior knots.
- B. It enforces linearity outside the extreme boundary knots, producing lower variance and more stable boundary behavior.
- C. It replaces the curve with a step function at the boundaries.
- D. It automatically models all pairwise interactions among predictors.
> **Answer: B.** Boundary linearity tames wild tail oscillations and narrows boundary confidence bands.

**Q36.** In a **Smoothing Spline**, $\min_g \sum_{i=1}^n (y_i - g(x_i))^2 + \lambda \int (g''(t))^2 dt$, what happens as $\lambda \to \infty$?
- A. $\hat{g}(x)$ interpolates every training observation exactly.
- B. $\hat{g}(x)$ becomes a piecewise constant step function.
- C. $\hat{g}(x)$ degenerates to the simple linear regression line (zero curvature, $g''(t) = 0$).
- D. Variance approaches infinity.
> **Answer: C.** Infinite penalty forces $g''(t) = 0$ everywhere $\implies$ straight OLS line. ($\lambda = 0$ interpolates!)

**Q37.** In **Local Linear Regression**, how does decreasing the span $s$ affect the fitted curve?
- A. More global and smoother (higher bias, lower variance).
- B. More local and wiggly (lower bias, higher variance).
- C. Identical to ordinary global linear regression.
- D. Span $s$ has no effect on flexibility.
> **Answer: B.** Smaller $s$ uses fewer nearby neighbors $\implies$ higher flexibility / wigglier curve.

**Q38.** What is a primary limitation of a standard **Generalized Additive Model (GAM)**, $Y = \beta_0 + f_1(X_1) + \dots + f_p(X_p) + \varepsilon$?
- A. It cannot fit nonlinear shapes for individual predictors.
- B. Its additive structure omits interaction effects between predictors unless explicit interaction terms like $f_{jk}(X_j, X_k)$ are introduced.
- C. It cannot be interpreted for individual predictors.
- D. It requires all predictors to be categorical.
> **Answer: B.** Additive sum rules out interactions by default.

### Tree-Based Methods & Ensembles

**Q39.** Why are **Gini index** and **Cross-Entropy** preferred over **classification error rate** when *growing* a classification tree?
- A. Classification error rate is more sensitive to node purity than Gini and Cross-Entropy.
- B. Gini index and Cross-Entropy are differentiable and more sensitive to changes in node class probabilities (node purity).
- C. Classification error rate only works for regression trees.
- D. Gini index eliminates the need for tree pruning.
> **Answer: B.** Strictly concave smooth curves reward pure child nodes even when misclassification error ties.

**Q40.** How does a **Random Forest** improve upon **Bagging**?
- A. By fitting trees sequentially to the residuals of earlier trees.
- B. By pruning every tree to a single split ($d = 1$).
- C. By sampling a random subset of $m < p$ candidate predictors at each split, decorrelating the trees and increasing variance reduction.
- D. By sampling training observations without replacement.
> **Answer: C.** Restricting split candidates to $m < p$ prevents one dominant feature from making every bagged tree look nearly identical.

**Q41.** Which statement accurately distinguishes **Boosting** from **Bagging** and **Random Forests**?
- A. Boosting grows deep, unpruned trees independently on bootstrap samples.
- B. Boosting does not use bootstrap sampling; it grows shallow trees sequentially, each learning slowly from the residuals/errors of previous trees.
- C. Boosting has no tuning parameters.
- D. Boosting reduces bias by setting $m = p$ at every split.
> **Answer: B.** Sequential slow learning without bootstrap; tuned via $B, \lambda, d$.

### Support Vector Machines, PCA/PCR & Deep Learning

**Q42.** Under the soft-margin Support Vector Classifier constraint $\sum_{i=1}^n \epsilon_i \le C$, what is the effect of choosing a **very small** value of $C$?
- A. Wide margin, many violations allowed, high bias, low variance.
- B. Narrow margin, few violations allowed, low bias, high variance.
- C. The model automatically switches to a radial kernel.
- D. Every training point becomes a support vector with $\epsilon_i > 1$.
> **Answer: B.** **Trap:** Under slack budget $\sum \epsilon_i \le C$, small $C$ = tiny violation budget = narrow margin = low bias / high variance. *(Note: `sklearn`'s `SVC(C=...)` uses the inverse loss-penalty convention.)*

**Q43.** What is the main computational advantage of the **Kernel Trick** in SVMs?
- A. It removes the need for cross-validation to tune $C$.
- B. It computes inner products in an enlarged (even infinite-dimensional, for RBF) feature space via $K(x_i, x_{i'})$ without explicitly transforming coordinates into that space.
- C. It turns classification into linear regression.
- D. It guarantees zero test error on any dataset.
> **Answer: B.** Evaluates only $\binom{n}{2}$ pairwise kernel values $K(x_i, x_{i'})$ directly.

**Q44.** Before applying **PCA** to predictors measured in very different units (e.g., income in dollars, age in years, number of accounts), you should:
- A. Leave variables unscaled so the largest numerical unit dominates PC1.
- B. Center each variable to mean 0 and scale each variable to standard deviation 1.
- C. Drop the target $Y$ only after computing PCs.
- D. Replace all negative values with zero.
> **Answer: B.** Scaling to SD $= 1$ prevents arbitrary measurement units from dominating variance directions.

**Q45.** Which neural network architecture extracts local spatial patterns in **images** via a convolve-then-pool hierarchy, and which handles **sequential** data such as text or time series?
- A. RNN for images; CNN for sequential data.
- B. CNN for images; RNN (e.g., LSTM) for sequential data.
- C. Single-layer MLP for images; PCA for sequential data.
- D. Logistic regression for images; CNN for time series.
> **Answer: B.** CNNs for spatial image hierarchies; RNNs/LSTMs for ordered sequences.

---

## Part C: Sketching Exercises + Immediate Key (Q46–Q51)

**Q46. Bias–Variance & MSE vs. Flexibility:** Sketch Training MSE, Test MSE, Squared Bias, Variance, and $\text{Var}(\varepsilon)$ against Model Flexibility.
> **Solution Key:** X-axis = Flexibility; Y-axis = Error. Draw: (1) Horizontal dashed $\text{Var}(\varepsilon)$; (2) Monotonically decreasing Training MSE (can drop below $\text{Var}(\varepsilon)$); (3) U-shaped Test MSE staying above $\text{Var}(\varepsilon)$; (4) Decreasing Squared Bias; (5) Increasing Variance. Mark optimal flexibility at the bottom of the Test MSE U-curve.

**Q47. Linear Regression with Interaction:** Sketch fitted lines predicting spending ($Y$) from income ($X_1$) and membership tier ($X_2 \in \{0, 1\}$): (a) no interaction, (b) with interaction.
> **Solution Key:** (a) Two **parallel** lines with the same slope $\hat{\beta}_1$ and different intercepts ($\hat{\beta}_0$ vs. $\hat{\beta}_0 + \hat{\beta}_2$). (b) Two **non-parallel** lines differing in both slope ($\hat{\beta}_1$ vs. $\hat{\beta}_1 + \hat{\beta}_3$) and intercept.

**Q48. Ridge vs. LASSO Geometry ($p = 2$):** Sketch RSS contour ellipses around $\hat{\beta}_{\text{OLS}}$ with Ridge ($\beta_1^2 + \beta_2^2 \le s$) and LASSO ($|\beta_1| + |\beta_2| \le s$).
> **Solution Key:** Concentric ellipses centered at $\hat{\beta}_{\text{OLS}}$. **Ridge:** Circle centered at $(0,0)$ meeting an ellipse off-axis ($\hat{\beta}_1, \hat{\beta}_2 \neq 0$). **LASSO:** Diamond centered at $(0,0)$ whose sharp corner on a coordinate axis touches an ellipse first, forcing $\hat{\beta}_1 = 0$ or $\hat{\beta}_2 = 0$.

**Q49. Regression Tree $\leftrightarrow$ 2D Partition:** Root split $X_1 < 4$ (Left leaf = `5.0`; Right splits at $X_2 < 6 \implies$ Left leaf = `8.5`, Right leaf = `12.0`). Sketch on $X_1, X_2 \in [0, 10]$.
> **Solution Key:** Draw one full-height vertical line at $X_1 = 4$ (label entire left rectangle `5.0`). In the right half ($X_1 \ge 4$), draw a horizontal line at $X_2 = 6$ (label bottom-right `8.5`, top-right `12.0`).

**Q50. SVM Radial vs. Linear Boundary:** Class A forms a tight central cluster surrounded by a ring of Class B points. Contrast Radial (RBF) vs. Linear kernel boundaries.
> **Solution Key:** **Radial (RBF)** draws a smooth **closed loop** around the inner Class A cluster separating it from the outer ring. **Linear** can only draw a single straight line and fails badly.

**Q51. ROC Curves:** Sketch (a) random guessing, (b) a strong classifier with high AUC, and (c) mark the ideal point.
> **Solution Key:** Y-axis = Sensitivity (TPR) $\in [0, 1]$; X-axis = $1 - \text{Specificity}$ (FPR) $\in [0, 1]$. (a) 45° diagonal from $(0,0)$ to $(1,1)$ ($\text{AUC} = 0.5$); (b) Concave curve bowing tightly toward $(0,1)$; (c) Mark ideal point at top-left corner $(0, 1)$.

---

## Part D: Worked Calculations + Immediate Solutions (Q52–Q61)

**Q52.** A multiple linear regression with $p = 3$ predictors and $n = 24$ observations gives $\text{TSS} = 400$ and $\text{RSS} = 80$. Compute (a) $R^2$, (b) Adjusted $R^2$, and (c) overall $F$-statistic.
> **Solution:**
> - (a) $R^2 = 1 - \frac{80}{400} = \mathbf{0.80}$
> - (b) $R_a^2 = 1 - \frac{80 / (24 - 3 - 1)}{400 / (24 - 1)} = 1 - \frac{4}{17.391} \approx \mathbf{0.770}$
> - (c) $F = \frac{(400 - 80)/3}{80 / 20} = \frac{106.67}{4} = \mathbf{26.67}$

**Q53.** Given $\widehat{\text{spending}} = 420.00 + 85.50 \times \text{tier}$ ($\text{tier} = 1$ Premium, $0$ Standard), interpret the intercept, Premium mean, and slope.
> **Solution:** Standard average = **$\$420.00$**; Premium average = $\$420.00 + \$85.50 = \mathbf{\$505.50}$; **$85.50$** is the estimated average extra spending of Premium over Standard members.

**Q54.** A logistic regression has $\hat{\beta}_0 = -6.0$ and $\hat{\beta}_1 = 0.04$. Compute $P(Y = 1 \mid X = 160)$.
> **Solution:** Linear predictor $\eta = -6.0 + 0.04(160) = 0.40 \implies P(Y=1) = \frac{e^{0.40}}{1 + e^{0.40}} = \frac{1.4918}{2.4918} \approx \mathbf{0.599}$ ($59.9\%$).

**Q55.** In 1D binary LDA with equal priors ($\pi_1 = \pi_2 = 0.5$), $\hat{\mu}_1 = 2.0$, $\hat{\mu}_2 = 6.0$, $\hat{\sigma}^2 = 4.0$: find (a) decision boundary $x_0$, and (b) predicted class for $x^* = 4.8$.
> **Solution:** (a) $x_0 = \frac{2.0 + 6.0}{2} = \mathbf{4.0}$. (b) Since $4.8 > 4.0$ (closer to $\hat{\mu}_2 = 6.0$), predict **Class 2**.

**Q56.** Confusion matrix: $TN = 170, FN = 10, FP = 5, TP = 15$ ($N = 175, P = 25$, total $= 200$). Compute Accuracy, Error Rate, Sensitivity, Specificity, and FPR.
> **Solution:**
> - Accuracy $= \frac{170+15}{200} = \mathbf{92.5\%}$ | Error Rate $= \mathbf{7.5\%}$
> - Sensitivity $= \frac{15}{25} = \mathbf{60.0\%}$ | Specificity $= \frac{170}{175} \approx \mathbf{97.14\%}$ | FPR $= \frac{5}{175} \approx \mathbf{2.86\%}$

**Q57.** For $p = 10$ predictors, how many models are evaluated by (a) Best Subset Selection and (b) Forward Stepwise Selection?
> **Solution:** (a) Best Subset $= 2^{10} = \mathbf{1{,}024}$ models. (b) Forward Stepwise $= 1 + \frac{10(11)}{2} = \mathbf{56}$ models.

**Q58.** Suppose $n = p = 2$, $\mathbf{X} = \mathbf{I}_2$, $\mathbf{y} = (4, -1)^T$, and $\lambda = 3$. Compute $\hat{\beta}^{\text{OLS}}$, $\hat{\beta}^{\text{ridge}}$, and $\hat{\beta}^{\text{lasso}}$.
> **Solution:**
> - $\hat{\beta}^{\text{OLS}} = \mathbf{(4,\; -1)^T}$
> - $\hat{\beta}^{\text{ridge}} = \frac{y_j}{1 + 3} = \mathbf{(1.0,\; -0.25)^T}$
> - $\hat{\beta}^{\text{lasso}} = \text{sign}(y_j)(|y_j| - 1.5)_+ = \mathbf{(2.5,\; 0)^T}$ *(zeroes out $\beta_2$!)*

**Q59.** A cubic regression spline has $K = 3$ interior knots. What is its Degrees of Freedom and why?
> **Solution:** $\text{DoF} = K + 4 = \mathbf{7}$. Three knots create $4$ cubic segments ($4 \times 4 = 16$ params) minus $3$ continuity constraints (value, 1st, 2nd derivative) at each of $3$ knots ($3 \times 3 = 9$): $16 - 9 = 7$.

**Q60.** Parent node has 200 Class-0 and 200 Class-1. Compare **Split A**: Left (150 C0, 50 C1), Right (50 C0, 150 C1) vs. **Split B**: Left (100 C0, 200 C1), Right (100 C0, 0 C1) using Misclassification Error and Gini Index.
> **Solution:**
> - **Split A:** $E_A = \frac{1}{2}(\frac{1}{4}) + \frac{1}{2}(\frac{1}{4}) = \mathbf{0.25}$; $G_A = 2(\frac{3}{4})(\frac{1}{4}) = \mathbf{0.375}$.
> - **Split B:** $E_B = \frac{3}{4}(\frac{1}{3}) + \frac{1}{4}(0) = \mathbf{0.25}$; $G_B = \frac{3}{4}\!\left[2(\frac{1}{3})(\frac{2}{3})\right] + \frac{1}{4}(0) = \mathbf{0.333}$.
> - **Takeaway:** Misclassification error ties both splits ($0.25$), whereas **Gini favors Split B** ($0.333 < 0.375$) because Split B isolates a completely **pure** node.

**Q61.** Count total parameters (weights + biases) for: (a) 1-hidden-layer NN ($p = 6, K = 8$, 1 output); (b) 2-hidden-layer NN ($p = 100, L_1 = 50, L_2 = 20$, 5 outputs).
> **Solution:**
> - (a) $(6 + 1)(8) + (8 + 1)(1) = 56 + 9 = \mathbf{65}$
> - (b) $(100 + 1)(50) + (50 + 1)(20) + (20 + 1)(5) = 5{,}050 + 1{,}020 + 105 = \mathbf{6{,}175}$

---

## Part E: High-Yield Logic & Applied Traps (Q62–Q72)

**Q62.** Flexible vs. Inflexible better for: (a) Huge $n$, small $p$; (b) Huge $p$, small $n$; (c) Highly nonlinear $f$; (d) Huge noise $\sigma^2 = \text{Var}(\varepsilon)$?
> **Solution:** (a) **Flexible** (ample data controls variance); (b) **Inflexible** (prevents overfitting); (c) **Flexible** (reduces approximation bias); (d) **Inflexible** (avoids fitting random noise).

**Q63.** Given $\hat{Y} = 40 + 15 X_1 + 0.05 X_2 + 24 X_3 + 0.02 X_1 X_2 - 8 X_1 X_3$ ($X_3 \in \{0, 1\}$): (a) When does Group 0 earn more than Group 1? (b) Predict for $X_1 = 4, X_2 = 100, X_3 = 1$. (c) True/False: Tiny $\hat{\beta}_4 = 0.02$ proves weak interaction evidence.
> **Solution:**
> - (a) $\hat{Y}_{X_3=1} - \hat{Y}_{X_3=0} = 24 - 8X_1 = 0 \implies X_1^* = \mathbf{3.0}$. Group 0 earns more whenever **$X_1 > 3.0$**.
> - (b) $\hat{Y} = 40 + 60 + 5 + 24 + 8 - 32 = \mathbf{105}$.
> - (c) **False!** Magnitude depends on $X$ scale; always check the **p-value / $t$-statistic**.

**Q64.** Logistic model $\log\frac{P}{1-P} = -8.0 + 0.10 X_1 + 1.5 X_2$: (a) Find $P(Y=1)$ for $X_1 = 30, X_2 = 3.0$. (b) What $X_1$ gives exactly $P(Y=1) = 0.5$ at $X_2 = 3.0$?
> **Solution:**
> - (a) $\eta = -8.0 + 3.0 + 4.5 = -0.5 \implies P = \frac{e^{-0.5}}{1+e^{-0.5}} \approx \mathbf{0.3775}$.
> - (b) $P = 0.5 \iff \eta = 0$: $-8.0 + 0.10 X_1 + 4.5 = 0 \implies X_1 = \mathbf{35}$.

**Q65.** LDA vs. QDA: (a) If Bayes boundary is **linear**, who wins on train vs. test? (b) As $n \to \infty$, how does QDA perform relative to LDA? (c) T/F: QDA beats LDA on test even for linear boundaries because it's flexible enough to fit a line.
> **Solution:** (a) **Train:** QDA; **Test:** LDA. (b) QDA **improves** relative to LDA (more data shrinks QDA's covariance estimation variance). (c) **False** (extra variance hurts finite-sample test error).

**Q66.** Bootstrap sample of size $n$ drawn with replacement: (a) Why is $P(j \notin \text{boot}) = (1 - 1/n)^n$? (b) Compute $P(j \in \text{boot})$ for $n = 4$. (c) Give limits as $n \to \infty$.
> **Solution:** (a) Each independent draw skips obs $j$ with prob $1 - 1/n$; skipping all $n$ times has prob $(1 - 1/n)^n$. (b) $1 - (3/4)^4 = 175/256 \approx \mathbf{0.6836}$. (c) OOB $\to e^{-1} \approx \mathbf{0.368}$; Inclusion $\to 1 - e^{-1} \approx \mathbf{0.632}$.

**Q67.** Will changing the random seed change LOOCV errors?
> **Solution:** **No—identical results.** With $k = n$, every point is held out deterministically once; there is zero split randomness.

**Q68.** Comparing Best Subset, Forward, and Backward stepwise of size $k$: (a) Smallest train RSS? (b) Smallest test MSE? (c) Nested T/F: $\text{Fwd}(k)\subseteq\text{Fwd}(k+1)$, $\text{Bwd}(k)\subseteq\text{Bwd}(k+1)$, $\text{Bwd}(k)\subseteq\text{Fwd}(k+1)$, $\text{Best}(k)\subseteq\text{Best}(k+1)$.
> **Solution:** (a) **Best Subset** (checks all $\binom{p}{k}$ models). (b) **Cannot be determined** without test data. (c) **True, True, False, False** *(Best subset can swap out earlier predictors!)*.

**Q69.** Behavior of Train RSS, Test MSE, Variance, Squared Bias when: (a) LASSO budget $s \uparrow$ from $0$; (b) Ridge penalty $\lambda \uparrow$ from $0$.
> **Solution:**
> - (a) **$s \uparrow$ (flex $\uparrow$):** Train RSS $\downarrow$, Test MSE **U-shape**, Variance $\uparrow$, Bias$^2$ $\downarrow$.
> - (b) **$\lambda \uparrow$ (flex $\downarrow$):** Train RSS $\uparrow$, Test MSE **U-shape**, Variance $\downarrow$, Bias$^2$ $\uparrow$.

**Q70.** Ten bagged trees output $P(\text{Class A} \mid X)$: $0.05, 0.10, 0.15, 0.20, 0.54, 0.56, 0.58, 0.60, 0.62, 0.65$. Predict via (a) majority vote and (b) average probability.
> **Solution:** (a) **Majority vote:** 6 trees $> 0.5$ vs. 4 trees $< 0.5 \implies$ **Class A**. (b) **Average prob:** Mean $= 4.05 / 10 = \mathbf{0.405} < 0.5 \implies$ **Class B**. *(The two rules can disagree!)*

**Q71.** Analyze $\hat{Y}(X) = 2 + X - (X - 2)^2 I(X \ge 2)$ on $[-2, 4]$: piecewise equations, intercepts, vertex, and continuity of $\hat{Y}, \hat{Y}', \hat{Y}''$ at $X = 2$.
> **Solution:**
> - $X < 2$: line $2 + X$ ($X$-int $(-2, 0)$, $Y$-int $(0, 2)$, value at knot $= 4$).
> - $X \ge 2$: parabola $-X^2 + 5X - 2$ (opens downward, vertex at $X = 2.5, \hat{Y} = 4.25$).
> - At $X = 2$: **$\hat{Y}$ continuous** ($4 = 4$), **$\hat{Y}'$ continuous** ($1 = -2(2)+5$), **$\hat{Y}''$ jumps** ($0 \neq -2$).

**Q72.** (a) Write explicit matrix form & parameter count for a 2-hidden-layer ReLU NN ($p = 5, L_1 = 3, L_2 = 4$, 1 output). (b) A model predicts all 3,000 points as Class 0 (2,910 true C0, 90 true C1): compute Accuracy & C1 Recall.
> **Solution:**
> - (a) $f(\mathbf{X}) = \mathbf{W}^{(3)}\text{ReLU}(\mathbf{W}^{(2)}\text{ReLU}(\mathbf{W}^{(1)}\mathbf{X}+\mathbf{b}^{(1)})+\mathbf{b}^{(2)})+b^{(3)}$; Params $= (5+1)(3)+(3+1)(4)+(4+1)(1) = 18+16+5 = \mathbf{39}$.
> - (b) Accuracy $= 2910/3000 = \mathbf{97.0\%}$, C1 Recall $= 0/90 = \mathbf{0\%}$ (classic majority-class collapse trap).
