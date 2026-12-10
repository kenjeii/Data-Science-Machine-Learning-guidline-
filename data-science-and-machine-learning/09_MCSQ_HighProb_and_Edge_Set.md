# Machine Learning MCSQ Drill Set: High-Probability Core & Edge Separator Questions

> **50 brand-new interleaved Multiple-Choice & Short-Answer Questions (MCSQ)**—zero overlap with `04_Practice_Questions.md` / `07_QA_Study_Deck.md`—split strategically into:
> - **Tier 1 (Q1–Q30): Highest-Probability Core Questions** — Essential concepts, formulas, and standard reasoning tested most frequently.
> - **Tier 2 (Q31–Q50): Low-Probability Edge & Separator Questions** — Subtle theoretical traps and corner cases that distinguish deep conceptual mastery.

---

## Tier 1: High-Probability Core MCSQs (Q1–Q30)

### Foundations & Linear Regression

**Q1. [MCQ]** You train three regression models on the same dataset: Model A (Train MSE = 2.1, Test MSE = 14.8), Model B (Train MSE = 5.4, Test MSE = 7.2), and Model C (Train MSE = 11.0, Test MSE = 11.9). Which model is most likely **overfitting**, and which should you deploy for prediction?
- A. Model C is overfitting; deploy Model A.
- B. Model A is overfitting; deploy Model B.
- C. Model B is overfitting; deploy Model C.
- D. All three models are underfitting; deploy Model A.
> **Answer: B.** Model A has ultra-low training MSE paired with high test MSE (classic overfitting). Always deploy the model with the lowest **Test MSE** (Model B = 7.2).

**Q2. [MCQ]** If the irreducible noise variance is $\text{Var}(\varepsilon) = 4.0$, what is the theoretical **lowest possible** expected Test MSE any learning method can achieve on this problem?
- A. $0.0$ | B. $2.0$ | C. $4.0$ | D. $16.0$
> **Answer: C ($4.0$).** Since $\text{Test MSE} = \text{Bias}^2 + \text{Variance} + \text{Var}(\varepsilon)$ and both $\text{Bias}^2 \ge 0$ and $\text{Variance} \ge 0$, expected Test MSE is bounded below by $\text{Var}(\varepsilon) = 4.0$.

**Q3. [MCQ]** A real-estate analyst wants to estimate *how many extra dollars each additional bathroom adds to a house's selling price*, holding square footage and neighborhood constant. Which modeling priority and model type fit best?
- A. Prediction; deep neural network.
- B. Inference; multiple linear regression.
- C. Unsupervised clustering; $K$-means.
- D. Prediction; $K$-nearest neighbors with $K = 1$.
> **Answer: B.** Quantifying the exact marginal effect of a specific predictor is an **inference** goal, where an interpretable linear model is preferred.

**Q4. [SQ — Calculation]** In a simple linear regression ($n = 22$), $\hat{\beta}_1 = 3.6$ and $\text{SE}(\hat{\beta}_1) = 0.9$. Compute the $t$-statistic for testing $H_0: \beta_1 = 0$ and state its degrees of freedom.
> **Answer:** $t = \frac{3.6 - 0}{0.9} = \mathbf{4.0}$, with degrees of freedom $n - 2 = \mathbf{20}$. (Since $|t| = 4.0$ is large, reject $H_0$.)

**Q5. [MCQ]** In a multiple linear regression output with $p = 8$ predictors, the overall $F$-test has $p\text{-value} = 0.0001$, while individual $t$-test p-values are small for $X_1, X_2$ and large ($> 0.40$) for $X_3, \dots, X_8$. What does the overall $F$-test tell you?
- A. Every single predictor $X_1, \dots, X_8$ is significantly related to $Y$.
- B. At least one predictor among $X_1, \dots, X_8$ is associated with $Y$.
- C. None of the predictors are associated with $Y$.
- D. The model suffers from heteroscedasticity.
> **Answer: B.** The overall $F$-test tests $H_0: \beta_1 = \dots = \beta_p = 0$ against $H_1$: *at least one* $\beta_j \neq 0$.

**Q6. [MCQ]** A residual plot ($e_i$ vs. $\hat{y}_i$) displays a strong **U-shaped curve** (positive residuals at low and high $\hat{y}_i$, negative residuals in the middle). Which assumption is violated, and what is the primary fix?
- A. Constant variance; take $\log(Y)$.
- B. Linearity; include nonlinear transformations of predictors (e.g., $X^2, \log X, \sqrt{X}$).
- C. Normality; remove all points with $h_i > (p+1)/n$.
- D. Independence; drop the intercept $\beta_0$.
> **Answer: B.** A curved pattern in $e_i$ vs. $\hat{y}_i$ indicates **non-linearity** $\implies$ transform **$X$** (contrast with funnel shape $\implies$ heteroscedasticity $\implies$ transform **$Y$**).

**Q7. [SQ — Calculation]** A multiple regression has $n = 100$ observations and $p = 4$ predictors. What is the **average leverage** $\bar{h}$? If observation #17 has $h_{17} = 0.35$, how should you classify it?
> **Answer:** $\bar{h} = \frac{p + 1}{n} = \frac{5}{100} = \mathbf{0.05}$. Since $0.35 \gg 0.05$ ($7\times$ the average), observation #17 is a **high-leverage point** (unusual predictor values $x_{17}$).

**Q8. [MCQ]** In a fitted model $\hat{Y} = 10 + 4X_1 + 6X_2 + 2X_1 X_2$, what is the effect on $\hat{Y}$ of increasing $X_1$ by $1$ unit when $X_2 = 5$?
- A. $4$ | B. $6$ | C. $14$ | D. $24$
> **Answer: C ($14$).** Group terms multiplying $X_1$: $\hat{Y} = 10 + (4 + 2X_2)X_1 + 6X_2$. At $X_2 = 5$, the marginal slope of $X_1$ is $4 + 2(5) = \mathbf{14}$.

---

### Classification & ROC/AUC

**Q9. [MCQ]** Why is Ordinary Least Squares (OLS) linear regression generally unsuitable for modeling a binary outcome $Y \in \{0, 1\}$?
- A. OLS cannot compute residuals for binary values.
- B. Fitted values $\hat{\beta}_0 + \hat{\beta}_1 X$ can fall below $0$ or above $1$, which cannot be interpreted as probabilities.
- C. OLS requires qualitative predictors to be normally distributed.
- D. OLS cannot include more than one predictor for binary $Y$.
> **Answer: B.** Linear predictions are unbounded on $(-\infty, +\infty)$, whereas probabilities must lie strictly in $[0, 1]$.

**Q10. [SQ — Calculation]** A logistic regression yields linear predictor $\eta = \hat{\beta}_0 + \hat{\beta}_1 x = 0$. Without a calculator, what are the exact **odds** and exact **predicted probability** $P(Y = 1 \mid x)$?
> **Answer:** $\text{Odds} = e^{0} = \mathbf{1}$; $P(Y = 1 \mid x) = \frac{1}{1 + 1} = \mathbf{0.5}$ ($50\%$).

**Q11. [MCQ]** Which estimation method and significance test are used in **Logistic Regression**?
- A. Ordinary Least Squares and $t$-test.
- B. Maximum Likelihood Estimation (MLE) and $z$-test.
- C. Cost-complexity pruning and $F$-test.
- D. Recursive binary splitting and Gini index.
> **Answer: B.** Logistic regression maximizes the likelihood $\ell(\beta)$ and evaluates individual coefficients with **$z$-statistics**.

**Q12. [MCQ]** A binary classification dataset has $n = 80$, $p = 2$, and features within each class follow bivariate Normal distributions with **nearly identical covariance matrices** ($\Sigma_1 \approx \Sigma_2$). Which classifier is theoretically best suited?
- A. KNN with $K = 1$
- B. QDA
- C. LDA
- D. Decision tree with depth 15
> **Answer: C (LDA).** LDA's exact assumptions (class-conditional normality + shared $\Sigma$) are satisfied, and its lower variance beats QDA and KNN when $n$ is small.

**Q13. [MCQ]** A disease screening test must miss as few genuinely sick patients as possible (even if a few healthy people get flagged for a cheap follow-up check). Which metric should you prioritize, and how should you adjust the classification probability threshold from $0.5$?
- A. Prioritize Specificity; raise threshold to $0.8$.
- B. Prioritize Sensitivity (Recall); lower threshold to e.g. $0.2$.
- C. Prioritize overall Accuracy; keep threshold at $0.5$.
- D. Prioritize False Positive Rate; raise threshold to $0.9$.
> **Answer: B.** Catching sick patients = maximizing **Sensitivity ($TP / P$)**, achieved by **lowering** the probability threshold.

**Q14. [SQ — Calculation]** Classifier A has $\text{AUC} = 0.89$ on the test set and $0.91$ on the training set. Classifier B has $\text{AUC} = 0.81$ on the test set and $0.99$ on the training set. Which classifier is superior, and what is happening to Classifier B?
> **Answer:** **Classifier A** is superior (higher **test AUC** $0.89 > 0.81$). Classifier B is **overfitting** (huge gap between 0.99 training AUC and 0.81 test AUC).

---

### Resampling, Model Selection & Regularization

**Q15. [MCQ]** Which cross-validation error curve shows the **largest vertical variability** when the entire procedure is repeated 10 times with 10 different random seeds?
- A. LOOCV
- B. 10-fold CV
- C. 5-fold CV
- D. The Validation Set Approach (single 50/50 random split)
> **Answer: D.** Single random splits depend heavily on which observations land in train vs. validation; 10-fold CV is much more stable, and LOOCV has zero variability across seeds.

**Q16. [MCQ]** When is the **Bootstrap** primarily needed?
- A. To compute exact closed-form $t$-statistics in simple linear regression.
- B. To quantify the standard error / uncertainty of complex estimators whose SE cannot be derived analytically.
- C. To reduce the number of predictors from $p$ to $M < p$.
- D. To guarantee zero training error.
> **Answer: B.** OLS already has exact SE formulas; the Bootstrap shines whenever an estimator lacks an easy analytic variance formula.

**Q17. [MCQ]** A bioinformatics dataset has $n = 60$ patients and $p = 500$ gene expression features ($n < p$). Which of the following linear methods **CANNOT** be applied directly?
- A. Forward stepwise selection (up to $k < 60$ variables)
- B. Ridge regression
- C. LASSO
- D. Backward stepwise selection
> **Answer: D.** Backward stepwise must first fit the full $p = 500$ OLS model, which is impossible when $n < p$.

**Q18. [MCQ]** You evaluate models of size $d = 1, 2, \dots, 12$ on $n = 200$ observations. Why should you **never** pick the final model size using training $\text{RSS}$ or training $R^2$?
- A. Training RSS and $R^2$ are undefined for $d > 1$.
- B. Training RSS always decreases and training $R^2$ always increases as $d$ grows, so they will always pick the full 12-variable model regardless of overfitting.
- C. Training $R^2$ always picks the 1-variable model.
- D. Training RSS increases monotonically with $d$.
> **Answer: B.** Use penalized criteria ($C_p$, AIC, BIC, Adjusted $R^2$) or Cross-Validation instead.

**Q19. [SQ — Calculation]** On a dataset with $n = 100$ and $\hat{\sigma}^2 = 4$, Model 1 has $d = 3$ predictors with $\text{RSS} = 420$, and Model 2 has $d = 5$ predictors with $\text{RSS} = 408$. Compute $C_p = \frac{1}{n}(\text{RSS} + 2d\hat{\sigma}^2)$ for both models. Which model is preferred?
> **Answer:**
> - Model 1: $C_p = \frac{1}{100}(420 + 2(3)(4)) = \frac{444}{100} = \mathbf{4.44}$
> - Model 2: $C_p = \frac{1}{100}(408 + 2(5)(4)) = \frac{448}{100} = \mathbf{4.48}$
> - **Prefer Model 1** (smaller $C_p$ indicates lower estimated test MSE).

**Q20. [MCQ]** In Ridge regression and LASSO, what happens as the tuning parameter $\lambda$ increases from $0$ toward $\infty$?
- A. Coefficient estimates move from $0$ toward OLS estimates.
- B. Coefficient estimates shrink from OLS estimates toward $0$; bias increases while variance decreases.
- C. Both bias and variance drop to zero.
- D. The intercept $\beta_0$ is shrunk to exact zero first.
> **Answer: B.** At $\lambda = 0$, both equal OLS; as $\lambda \to \infty$, slopes $\hat{\beta}_1, \dots, \hat{\beta}_p \to 0$ (note: $\beta_0$ is never penalized!).

---

### Nonlinear Modeling, Trees & Ensembles

**Q21. [MCQ]** Which of the following models fits a **piecewise constant** (flat staircase) function across intervals of $X$?
- A. Cubic regression spline
- B. Natural cubic spline
- C. Step function regression
- D. Smoothing spline with $\lambda = 10$
> **Answer: C.** Step functions use indicator variables $I(c_k \le X < c_{k+1})$ to assign one constant level per bin.

**Q22. [SQ — Calculation]** How many degrees of freedom does an ordinary **cubic regression spline** with $K = 5$ interior knots have? What basis functions represent it in truncated power form?
> **Answer:** $\text{DoF} = K + 4 = 5 + 4 = \mathbf{9}$. Basis functions: $1, x, x^2, x^3$, and $(x - \xi_1)_+^3, \dots, (x - \xi_5)_+^3$.

**Q23. [MCQ]** Why is a **single unpruned decision tree** generally less accurate than Random Forests or Boosting on test data?
- A. Single trees cannot capture nonlinear relationships.
- B. Single trees suffer from very **high variance** (non-robustness): small changes in training data can produce a completely different tree.
- C. Single trees cannot accept numerical predictors.
- D. Single trees always underfit training data.
> **Answer: B.** High variance is the main weakness of single decision trees—directly solved by pruning and ensembles.

**Q24. [SQ — Calculation]** A classification tree node contains $12$ Class-0 observations and $4$ Class-1 observations ($p = 4/16 = 0.25$). Compute the node's (a) **Classification Error Rate** $E$ and (b) **Gini Index** $G = 2p(1 - p)$.
> **Answer:** (a) $E = 1 - \max(0.75, 0.25) = \mathbf{0.25}$; (b) $G = 2(0.25)(0.75) = \mathbf{0.375}$.

**Q25. [MCQ]** In a **Random Forest** with $p = 16$ predictors, what value of $m$ (features sampled per split) corresponds identically to **Bagging**, and what value is standard for **classification**?
- A. Bagging: $m = 1$; Classification RF: $m = 16$.
- B. Bagging: $m = 16$; Classification RF: $m = \sqrt{16} = 4$.
- C. Bagging: $m = 4$; Classification RF: $m = 16$.
- D. Bagging: $m = 8$; Classification RF: $m = 1$.
> **Answer: B.** Setting $m = p$ considers every predictor at every split (= Bagging); standard classification RF uses $m \approx \sqrt{p} = 4$.

**Q26. [MCQ]** In regression **Boosting**, what are the three tuning parameters?
- A. Number of folds $k$, bandwidth $h$, and kernel degree $d$.
- B. Number of trees $B$, shrinkage (learning rate) $\lambda$, and number of splits per tree $d$.
- C. Number of clusters $K$, margin budget $C$, and span $s$.
- D. Number of PCs $M$, penalty $\lambda$, and dropout rate $p$.
> **Answer: B.** Tune $B$ (via CV to avoid overfitting), shrinkage $\lambda$ (e.g., $0.01$ or $0.001$), and interaction depth $d$.

---

### SVM, PCA/PCR & Deep Learning

**Q27. [MCQ]** In a Support Vector Classifier (soft margin), observation $i$ has slack variable $\epsilon_i = 1.4$. Where does observation $i$ lie?
- A. Strictly on the correct side of the margin (not a support vector).
- B. Directly on the margin boundary.
- C. Inside the margin, but still on the correct side of the hyperplane.
- D. On the **wrong side of the hyperplane** (misclassified, and is a support vector).
> **Answer: D.** $\epsilon_i = 0$ = safe; $0 < \epsilon_i \le 1$ = margin violation (correct class); $\epsilon_i > 1$ = crossed hyperplane (**misclassified**).

**Q28. [MCQ]** Which pairs of tuning parameters belong to an **SVM with a Polynomial kernel** vs. an **SVM with a Radial (RBF) kernel**?
- A. Polynomial: $(C, d)$; Radial: $(C, \gamma)$.
- B. Polynomial: $(C, \gamma)$; Radial: $(C, d)$.
- C. Polynomial: $(\lambda, K)$; Radial: $(M, s)$.
- D. Both have only one tuning parameter $C$.
> **Answer: A.** Linear tunes $C$; Polynomial tunes $C$ and degree $d$; Radial tunes $C$ and width parameter $\gamma$.

**Q29. [MCQ]** Which statement about **Principal Components Analysis (PCA)** is **TRUE**?
- A. PCA uses the response $Y$ to find directions maximizing correlation with $Y$.
- B. Successive principal components are mutually orthogonal (uncorrelated) and ordered by decreasing variance captured.
- C. Flipping the sign of a loading vector $\phi_1 \to -\phi_1$ changes the variance explained by PC1.
- D. The sum of PVEs across all principal components can exceed $1.0$.
> **Answer: B.** PCA is unsupervised (ignores $Y$), sign flips leave variance/direction unchanged, and PVEs sum to exactly $1.0$.

**Q30. [SQ — Calculation]** A single-hidden-layer neural network takes $p = 10$ inputs, passes through $K = 4$ hidden units, and predicts $1$ continuous output. How many total parameters (weights + biases) are estimated?
> **Answer:** $(p + 1)K + (K + 1) = (10 + 1)(4) + (4 + 1) = 44 + 5 = \mathbf{49}$ parameters.

---

## Tier 2: Low-Probability Edge & Separator MCSQs (Q31–Q50)

*These 20 subtle edge questions test deep conceptual mastery and frequently serve as the hardest separator items.*

**Q31. [MCQ — Dummy Coding Invariance]** You recode a binary predictor `group` from $0/1$ coding to $-1/+1$ coding and refit OLS linear regression. Which quantities **change**, and which stay **identical**?
- A. Both fitted predictions $\hat{y}_i$ and $R^2$ change dramatically.
- B. The estimated coefficients $\hat{\beta}_0, \hat{\beta}_1$ change in value/interpretation, while **all predictions $\hat{y}_i$, RSS, and $R^2$ remain completely identical**.
- C. Nothing changes—even $\hat{\beta}_0$ and $\hat{\beta}_1$ stay identical.
- D. Adjusted $R^2$ drops to zero.
> **Answer: B.** Different coding schemes only reparameterize the same linear subspace: $\hat{\beta}_0, \hat{\beta}_1$ change interpretation (baseline vs. overall mean), but $\hat{y}_i$, RSS, and $R^2$ are **100% invariant**.

**Q32. [MCQ — Scale Invariance of OLS vs. Ridge/LASSO]** Suppose you convert predictor $X_1$ from **meters** to **kilometers** ($X_1^{\text{new}} = X_1 / 1000$). How do fitted predictions $\hat{y}_i$ behave in **OLS** versus **Ridge / LASSO** (without standardizing)?
- A. Both OLS and Ridge/LASSO predictions remain unchanged.
- B. **OLS** predictions stay identical ($\hat{\beta}_1$ simply multiplies by $1000$), whereas **Ridge / LASSO** predictions **change** because the penalty directly penalizes the magnitude of $\hat{\beta}_1$.
- C. OLS predictions change, while Ridge predictions stay identical.
- D. Neither method is affected by predictor units.
> **Answer: B.** Classic edge trap! OLS is scale-equivariant ($\hat{\beta}_1 X_1$ is invariant), whereas Ridge ($\lambda\beta_1^2$) and LASSO ($\lambda|\beta_1|$) depend directly on coefficient scale—which is why **standardizing predictors is mandatory** before shrinkage!

**Q33. [MCQ — High Leverage with Small Residual]** True or False & Why: *A high-leverage point can always be detected by looking for a large studentized residual ($|r_i| > 3$).*
- A. True—every high-leverage point has a huge residual.
- B. **False**—a high-leverage point with extreme $x_i$ can pull the OLS line right toward itself, leaving it with a **deceptively small residual** while severely distorting the slope.
- C. True—leverage $h_i$ and residual $e_i$ are identical formulas.
- D. False—high-leverage points only occur in logistic regression.
> **Answer: B.** Always inspect the **leverage plot** ($h_i$) separately from the residual plot!

**Q34. [MCQ — Perfect Separation in Logistic Regression vs. LDA]** When two classes are **perfectly linearly separated** in feature space, what happens to standard (unregularized) **Logistic Regression** versus **LDA**?
- A. Logistic regression finds a unique maximal-margin boundary, while LDA fails.
- B. Logistic regression MLE estimates become **unstable / diverge to $\pm\infty$**, whereas **LDA** remains completely well-defined and stable.
- C. Both methods diverge to $\infty$.
- D. Logistic regression automatically switches to KNN.
> **Answer: B.** A key textbook reason LDA exists alongside Logistic Regression: well-separated classes break unpenalized logistic MLE, while LDA simply computes finite class means and pooled variance.

**Q35. [MCQ — When LDA and Naïve Bayes Coincide]** Under what exact condition does **LDA** become a special case of **Gaussian Naïve Bayes**?
- A. When all class priors are equal.
- B. When predictors within each class are **independent** (diagonal shared covariance matrix $\boldsymbol{\Sigma}$) and normally distributed with equal variance across classes.
- C. When $p = 100$ and $n = 10$.
- D. Never—they are always mathematically distinct.
> **Answer: B.** LDA assumes multivariate normal with shared $\boldsymbol{\Sigma}$; if $\boldsymbol{\Sigma}$ is diagonal (zero correlations = independent features), the joint normal factors into the product of 1D normal marginals—identical to Gaussian Naïve Bayes with shared variance!

**Q36. [SQ — Edge Trick: AUC Below 0.5]** A binary classifier produces a test **AUC of $0.18$** (well below $0.5$). Does this classifier contain useful predictive signal, and how can you instantly turn it into a strong classifier?
> **Answer:** **Yes!** An AUC of $0.18$ means the model is systematically predicting the **opposite** class (strongly informative, just inverted). Simply flipping its probabilities ($p_{\text{new}} = 1 - p$) immediately yields $\text{AUC} = 1 - 0.18 = \mathbf{0.82}$! (Only $\text{AUC} = 0.50$ has zero information.)

**Q37. [MCQ — The LOOCV vs. $k$-Fold Variance Paradox]** Even though LOOCV is deterministic (zero split randomness across seeds), why can **LOOCV have HIGHER variance** as an estimator of true test MSE than **10-fold CV**?
- A. Because LOOCV trains on too few observations ($n - 1$).
- B. Because the $n$ LOOCV training sets overlap by $n - 2$ observations, making the $n$ fitted models **highly positively correlated**—and the mean of highly correlated quantities has higher variance than the mean of less correlated $10$-fold models.
- C. Because LOOCV drops half the dataset randomly.
- D. Because LOOCV uses $L_1$ regularization internally.
> **Answer: B.** One of the deepest statistical learning subtleties! Distinguish *split-seed randomness* (0 for LOOCV) from *sampling variance across new datasets from the population* (higher for LOOCV than $k = 5, 10$ due to overlap correlation).

**Q38. [MCQ — Why Intercept $\beta_0$ Is Never Penalized]** Why do Ridge regression and LASSO exclude the intercept $\beta_0$ from the shrinkage penalty?
- A. Because $\beta_0$ is always equal to $0$ in every dataset.
- B. Penalizing $\beta_0$ would shrink the baseline mean response $\bar{y}$ toward $0$, making predictions depend on arbitrary shifts in the origin of $Y$ (e.g., measuring temperature in °C vs. Kelvin).
- C. Because $\beta_0$ cannot be squared.
- D. Because penalizing $\beta_0$ makes the problem nonconvex.
> **Answer: B.** Shifting $Y \to Y + 100$ should simply shift $\hat{Y} \to \hat{Y} + 100$; penalizing $\beta_0$ violates shift-equivariance.

**Q39. [MCQ — Correlated Predictors: LASSO vs. Elastic Net vs. Group Lasso]** Suppose predictors include a 5-level categorical variable encoded as 4 dummy variables, and you want **all 4 dummies to enter or drop out together** as one variable. Which extension of LASSO is specifically built for this?
- A. Ridge regression
- B. Fused Lasso
- C. Group Lasso ($\min \frac{1}{2}\|\mathbf{y} - \mathbf{X}\beta\|_2^2 + \lambda\sum_{j=1}^J \|\vec{\beta}_j\|_2$)
- D. Standard LASSO
> **Answer: C (Group Lasso).** Standard LASSO may keep 1 dummy and zero out the other 3; Group Lasso applies an $L_2$ norm to each predefined group vector $\vec{\beta}_j$ to include or exclude the entire group jointly.

**Q40. [MCQ — Smoothing Spline Effective Degrees of Freedom]** For a smoothing spline $\min_g \sum_{i=1}^n (y_i - g(x_i))^2 + \lambda \int (g''(t))^2 dt$ fitted to $n$ unique $x_i$ values, what is the exact range of its **effective degrees of freedom** $\text{df}_\lambda$ as $\lambda$ varies from $0$ to $\infty$?
- A. From $0$ to $1$.
- B. From $n$ (at $\lambda = 0$, interpolation) down to **$2$** (at $\lambda \to \infty$, simple linear regression with intercept + slope).
- C. From $4$ to $K + 4$.
- D. Always fixed at $n - 1$.
> **Answer: B.** $\lambda = 0$ uses all $n$ degrees of freedom to hit every point; $\lambda \to \infty$ leaves only a straight line $\beta_0 + \beta_1 x$ ($\text{df} = 2$).

**Q41. [MCQ — Natural Cubic Spline Boundary Constraints]** Why does a **Natural Cubic Spline** have **4 fewer degrees of freedom** than an unconstrained cubic spline with the same set of knots (including the 2 outer boundary knots)?
- A. It removes the intercept and linear term.
- B. Forcing the cubic polynomial to be **linear** outside the left and right boundary knots imposes $2$ constraints on each side ($g'' = 0$ and $g''' = 0$, $2 \times 2 = 4$ constraints).
- C. It drops 4 interior knots automatically.
- D. It forces all derivatives to be discontinuous.
> **Answer: B.** Linear outside a boundary knot kills both the $x^2$ and $x^3$ terms (2 constraints on the left tail + 2 on the right tail = 4 fewer parameters).

**Q42. [MCQ — Local Regression in High Dimensions]** Why does **Local Linear Regression** break down when there are many predictors (e.g., $p = 15$)?
- A. Weighted least squares cannot run with $p > 2$.
- B. **Curse of dimensionality:** In high-dimensional space, very few training points lie close to any target $x_0$, causing neighborhoods to become huge or sparse and variance to explode.
- C. Span $s$ must always equal $0$ when $p > 3$.
- D. Local regression only works for categorical targets.
> **Answer: B.** Just like KNN, local methods suffer severely when $p$ exceeds ~3 or 4 because "local" neighbors are actually far away in high dimensions.

**Q43. [MCQ — Classification Tree Growing vs. Pruning Metric]** While **Gini index** and **Cross-Entropy** are preferred for *growing* a classification tree, which criterion is commonly preferred when **pruning** the tree if the final goal is minimizing test misclassification error?
- A. Residual Sum of Squares (RSS)
- B. **Classification error rate ($E$)**
- C. Variance Inflation Factor (VIF)
- D. $R^2$
> **Answer: B.** Node purity (Gini/Entropy) guides better greedy splits while growing; once candidate subtrees exist, pruning directly by classification error aligns with final prediction accuracy.

**Q44. [MCQ — Boosting Interaction Depth $d = 1$]** In gradient Boosting for regression, setting the number of splits per tree to **$d = 1$** (decision stumps) produces what kind of overall model structure?
- A. A full-interaction model capturing $p$-way interactions.
- B. A strictly **additive model** (no interactions between predictors, because each tree splits on only 1 variable).
- C. Identical to a single unpruned regression tree.
- D. Identical to Bagging.
> **Answer: B.** Each stump involves at most $1$ variable, so summing stumps produces $\sum_j f_j(X_j)$—an additive model! More generally, depth $d$ allows at most $d$-way interactions.

**Q45. [SQ — Edge Case in AdaBoost]** In binary AdaBoost, suppose weak classifier $m$ has weighted misclassification error $e_m = 0.50$ (no better than random coin-flipping). Compute its voting weight $\alpha_m = \frac{1}{2}\log\!\left(\frac{1 - e_m}{e_m}\right)$ and explain what happens to sample weights $w_{m+1,i}$.
> **Answer:** $\alpha_m = \frac{1}{2}\log\!\left(\frac{0.5}{0.5}\right) = \frac{1}{2}\log(1) = \mathbf{0}$. A random-guessing weak learner gets **zero vote** in the final ensemble, and sample weights remain completely **unchanged** ($e^0 = 1$).

**Q46. [MCQ — SVM Number of Support Vectors vs. Budget $C$]** Under the soft-margin Support Vector Classifier constraint $\sum_{i=1}^n \epsilon_i \le C$, how does the **number of support vectors** typically change as $C$ **increases**?
- A. Decreases, because the margin gets narrower.
- B. **Increases**, because a larger budget $C$ widens the margin slab so more observations lie on or violate the margin.
- C. Stays strictly constant at $2$.
- D. Drops to zero.
> **Answer: B.** Wider margin $\implies$ more points fall on/inside the slab $\implies$ **more support vectors** $\implies$ boundary averages over more points (lower variance, higher bias).

**Q47. [MCQ — Radial (RBF) Kernel Parameter $\gamma$]** In an SVM with Radial kernel $K(x_i, x_{i'}) = \exp\!\left(-\gamma\sum_{j=1}^p (x_{ij} - x_{i'j})^2\right)$, what happens if $\gamma$ is chosen **extremely large**?
- A. The decision boundary becomes nearly linear (high bias, low variance).
- B. Similarity decays immediately away from each training point, producing ultra-local jagged islands around support vectors (**low bias, high variance / severe overfitting**).
- C. The radial kernel reduces to a degree-2 polynomial kernel.
- D. All kernel values equal $1$.
> **Answer: B.** Large $\gamma$ = narrow Gaussian bump around each support vector $\implies$ memorizes local training clusters (overfits).

**Q48. [SQ — Edge Case: PCA Max PCs & PCR at $M = p$]**
(a) A dataset has $n = 25$ observations and $p = 60$ predictors. What is the **maximum number of principal components** PCA can extract?
(b) On a different dataset with $n = 200$ and $p = 10$, if you run **PCR** with $M = 10$ components, how do its predictions compare to **OLS** on the original 10 predictors?
> **Answer:**
> - (a) $\min(n - 1, p) = \min(24, 60) = \mathbf{24}$ principal components.
> - (b) When $M = p$ (with $n > p$), the $p$ PCs span the exact same column space as the original $p$ predictors, so **PCR produces the exact same predictions as OLS** (zero dimension reduction).

**Q49. [MCQ — Linear Activation Collapse in Deep Networks]** Suppose you build a 5-hidden-layer neural network with 200 units per layer, but accidentally use a **linear** activation function $g(z) = z$ in every hidden layer. What class of functions can this deep network represent?
- A. Any smooth nonlinear function.
- B. Only a **simple linear function** of the inputs (equivalent to ordinary linear regression—all hidden layers collapse!).
- C. Piecewise cubic splines.
- D. Step functions.
> **Answer: B.** A linear combination of linear combinations is still strictly linear! Nonlinear activations (ReLU, Sigmoid) are essential for deep networks to learn nonlinearities.

**Q50. [MCQ — Dropout Behavior at Training vs. Test Time]** How is **Dropout** (with drop probability $p_{\text{drop}}$) applied during **training** versus **testing/inference**?
- A. Randomly drops units during both training and testing.
- B. Randomly removes a fraction of units only during **training** (preventing co-adaptation); during **testing**, all units are kept active (with appropriately scaled activations/weights).
- C. Only active during testing to speed up predictions.
- D. Permanently deletes weights with $|\hat{w}| < 0.01$ before training begins.
> **Answer: B.** Turning dropout off at test time (e.g., `model.eval()`) ensures deterministic predictions that act like averaging over an ensemble of thinned sub-networks.
