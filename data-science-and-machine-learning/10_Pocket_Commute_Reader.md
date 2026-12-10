# Machine Learning Pocket Commute Reader

> **Built for phone & on-the-go review:** 10 bite-sized sections (~2 minutes each). Every section follows the same rhythm: **The Big Idea → Key Concepts → Watch-Out Traps → 10-Second Self-Check**.

---

## Section 1: Foundations & Bias–Variance

### The Big Idea
Every dataset comes from a hidden true pattern plus random noise: $Y = f(\mathbf{X}) + \varepsilon$. Your job is to estimate $\hat{f}$ so it generalizes well to **brand-new unseen data** (lowest Test MSE)—not just memorize the training sample.

### Key Concepts
- **Supervised vs. Unsupervised:** Supervised has labels $Y$ (**Regression** = continuous $Y$; **Classification** = categorical $Y$). Unsupervised has only $\mathbf{X}$ (clustering, PCA). Pick methods mainly by **$Y$ type**.
- **Prediction vs. Inference:** Prediction = black-box accuracy ($\hat{Y}$). Inference = understanding *how* each $X_j$ drives $Y$ (needs simple, readable models).
- **Parametric vs. Non-Parametric:** Parametric assumes a fixed equation (needs less data, risks bias). Non-parametric assumes no fixed shape (flexible, needs huge $n$).
- **Bias–Variance Tradeoff:**
  $$\text{Test MSE} = \text{Bias}^2 + \text{Variance} + \text{Var}(\varepsilon)$$
  More flexible $\implies$ **Bias $\downarrow$, Variance $\uparrow$**. Training MSE always drops; Test MSE is **U-shaped** above the irreducible floor $\text{Var}(\varepsilon)$.
- **4 Data Regimes:**
  - Huge $n$, small $p$ $\to$ **Flexible**
  - Huge $p$, small $n$ $\to$ **Inflexible**
  - Highly nonlinear $f$ $\to$ **Flexible**
  - Huge noise $\sigma^2$ $\to$ **Inflexible**

### Watch-Out Traps
- **Lowest Training MSE $\neq$ Lowest Test MSE** (that's usually overfitting!).
- Expected Test MSE can **never** drop below irreducible noise $\text{Var}(\varepsilon)$.

### 10-Second Self-Check
1. *Why might a simple linear model beat a complex neural net?*
   > **Check:** Less variance—less likely to overfit noise when $n$ is small or noise $\sigma^2$ is high.
2. *True/False: Increasing flexibility lowers both bias and variance.*
   > **Check:** **False**—bias goes down, variance goes **up**.

---

## Section 2: Linear Regression & Diagnostics

### The Big Idea
Linear regression fits a straight line or hyperplane minimizing squared vertical errors ($\text{RSS}$). Once fitted, you test significance ($t$-test, $F$-test), measure fit ($R^2$, $R_a^2$, RSE), and run **5 diagnostics** to make sure assumptions aren't broken.

### Key Concepts
- **Model & OLS:** $Y = \beta_0 + \sum_{j=1}^p \beta_j X_j + \varepsilon$, minimizing $\text{RSS} = \sum(y_i - \hat{y}_i)^2$. Slope $\beta_j$ = change in $Y$ per $+1$ in $X_j$, **holding all other predictors constant**.
- **Testing:** Individual **$t$-test** ($t = \hat{\beta}_j/\text{SE}$) tests $H_0: \beta_j = 0$. Overall **$F$-test** tests whether *at least one* $\beta_j \neq 0$.
- **Fit Quality:** $\text{RSE} = \sqrt{\text{RSS}/(n-p-1)}$ (noise size in units of $Y$). $R^2 = 1 - \text{RSS}/\text{TSS}$ (share of variance explained). Adjusted $R_a^2 = 1 - \frac{\text{RSS}/(n-p-1)}{\text{TSS}/(n-1)}$ penalizes extra variables.
- **Intervals:** **Prediction interval** (single new $Y$) is **always wider** than **Confidence interval** (average $E(Y|X)$) because it adds $\varepsilon$.
- **Dummies & Interactions:** $k$ categories $\implies k - 1$ dummies (omitted = baseline $\beta_0$; coding `0/1` vs `-1/+1` leaves $\hat{y}_i$ and $R^2$ identical). Interaction $X_1 X_2$ changes slopes (non-parallel lines); group crossover at $X_1^* = -\hat{\beta}_{\text{group}}/\hat{\beta}_{\text{inter}}$.
- **The 5 Diagnostics:**
  1. **Non-linearity:** Curve in $e_i$ vs. $\hat{y}_i$ $\to$ transform **$X$** ($X^2, \log X$).
  2. **Heteroscedasticity:** Funnel in $e_i$ vs. $\hat{y}_i$ $\to$ transform **$Y$** ($\log Y, \sqrt{Y}$) or WLS.
  3. **Outliers (bad $y$):** Studentized $|r_i| > 3$ $\to$ fix/drop only if recording error.
  4. **High Leverage (bad $x$):** $h_i \gg \frac{p+1}{n}$ $\to$ can distort slope even with a small residual!
  5. **Collinearity:** $\text{VIF}_j = \frac{1}{1 - R^2_{X_j|X_{-j}}} > 5$ $\to$ inflates SE, hides $t$-test significance $\to$ drop/combine.

### Watch-Out Traps
- Adding noise variables **never lowers $R^2$**, but **can lower Adjusted $R_a^2$**.
- A tiny slope (e.g. $0.01$) is **NOT** automatically insignificant—depends on $X$ scale; always check **p-value**!
- **Regularization is NOT a diagnostic.**

### 10-Second Self-Check
1. *Residual plot looks like a widening megaphone. Transform $X$ or $Y$?*
   > **Check:** Transform **$Y$** ($\log Y$ or $\sqrt{Y}$) or use WLS (that's heteroscedasticity).
2. *Simple LR says $X_3$ is significant; Multiple LR says it isn't. Why?*
   > **Check:** Confounding—$X_3$ was correlated with another active predictor and stole proxy credit.

---

## Section 3: Classification & ROC / AUC

### The Big Idea
When $Y$ is categorical, linear regression fails because outputs leave $[0,1]$. Instead, use **Logistic Regression**, generative **Bayes/LDA/QDA/Naïve Bayes**, or non-parametric **KNN**—and evaluate with confusion matrices, thresholds, and ROC/AUC.

### Key Concepts
- **Logistic Regression:** Models **log-odds** linearly: $\log\frac{P}{1-P} = \eta = \beta_0 + \sum \beta_j X_j$, so $P(Y=1) = \frac{e^\eta}{1+e^\eta}$. Fit by **MLE**, tested by **$z$-test**. Multi-class via **Multinomial Logistic**.
  - *50% boundary shortcut:* $P = 0.5 \iff \text{odds} = 1 \iff \eta = 0$.
- **Bayes Classifier:** Theoretical gold standard assigning max $P(Y=k|x) \propto \pi_k f_k(x)$ (true $f_k$ unknown).
- **LDA:** Assumes Normal $X$ per class + **shared covariance $\Sigma$** $\implies$ **linear** boundary ($x_0 = \frac{\mu_1+\mu_2}{2}$ for 1D equal priors). Works for $K \ge 2$; more stable than Logistic under perfect separation.
- **QDA:** Assumes Normal $X$ + **class-specific $\Sigma_k$** $\implies$ **quadratic** boundary. Wins when $\Sigma_k$ differ and $n$ is large; overfits when $n$ is small or true boundary is linear.
- **Naïve Bayes:** Assumes **conditional independence** within each class ($f_k(x) = \prod f_{kj}(x_j)$). Great low-variance model when $n$ is small relative to $p$; equals LDA if normal + diagonal shared $\Sigma$.
- **KNN:** Majority vote of $K$ nearest training points (non-parametric). Flexibility $\propto 1/K$ ($K=1$ overfits jagged islands; large $K$ smooths).
- **Metrics & ROC/AUC:** $\text{Sens (TPR)} = TP/P$, $\text{Spec} = TN/N = 1 - \text{FPR}$. ROC plots **Sens vs. $1 - \text{Spec}$** across all thresholds; diagonal = random ($\text{AUC}=0.5$), top-left $(0,1)$ = ideal ($\text{AUC}=1$).

### Watch-Out Traps
- **True boundary is linear:** QDA may edge out LDA on *training*, but **LDA wins on test**! As $n \to \infty$, QDA improves relative to LDA.
- Lowering threshold ($0.5 \to 0.2$) raises **Sensitivity**, lowers **Specificity**, and leaves **AUC unchanged**.
- **Imbalance trap:** Predicting all negative on 97/3 data scores 97% accuracy with **0% Recall**!
- **AUC = 0.18** is NOT useless—flip predictions to get **AUC = 0.82**!

### 10-Second Self-Check
1. *Does Logistic Regression handle $> 2$ classes?*
   > **Check:** **Yes** (Multinomial Logistic Regression).
2. *In KNN, what happens as $K$ increases from 1 to 50?*
   > **Check:** Flexibility drops, bias rises, variance drops (smoother boundary).

---

## Section 4: Resampling (CV & Bootstrap)

### The Big Idea
When you don't have a separate test set (or analytic SE formula), **resampling** reuses your training data—**Cross-Validation** estimates test error / picks flexibility, while the **Bootstrap** estimates standard errors.

### Key Concepts
- **Validation Set:** Single random split. Fast and simple, but high split variance and overestimates test error (trained on less data).
- **LOOCV ($k = n$):** Holds out 1 point at a time ($n$ fits). Low bias ($n - 1$ train), **deterministic** (seed-invariant), computationally heavy.
  - *1-fit shortcut:* $\text{CV}_{(n)} = \frac{1}{n}\sum\left(\frac{y_i - \hat{y}_i}{1 - h_i}\right)^2$ — **OLS linear/poly ONLY!**
- **$k$-Fold CV ($k = 5$ or $10$):** Best empirical balance of speed, bias, and variance. Very reliable for **model selection** (finding the minimum flexibility point). Classification replaces MSE with misclassification error.
- **Bootstrap:** Draws $B$ resamples of size $n$ **WITH replacement** to compute $\text{SE}_B(\hat{\alpha})$ for any estimator.
  - **OOB & Inclusion:** $P(j \notin \text{boot}) = (1 - 1/n)^n \to e^{-1} \approx \mathbf{36.8\%}$; included $\approx \mathbf{63.2\%}$.

### Watch-Out Traps
- **LOOCV Variance Paradox:** Zero *seed* variance, yet **higher sampling variance** across populations than 10-fold CV because the $n$ training folds share $n - 2$ points (highly correlated models).
- LOOCV shortcut **does NOT work** for logistic regression, LDA, or trees!

### 10-Second Self-Check
1. *Change the random seed in LOOCV—do the errors change?*
   > **Check:** **No**, identical results ($k = n$ has zero random splitting).
2. *In Bootstrap, do we sample with or without replacement?*
   > **Check:** **WITH replacement** (~63.2% unique points per sample).

---

## Section 5: Model Selection & Regularization

### The Big Idea
OLS breaks when $n < p$ and overfits when $n \approx p$. Improve it via **Subset Selection** (pick a subset of features) or **Shrinkage** (pull coefficients toward zero to slash variance).

### Key Concepts
- **Subset Selection:**
  - **Best Subset:** Checks all $2^p$ models. Guaranteed lowest **training RSS** for each size $k$, infeasible for $p > 40$.
  - **Forward / Backward Stepwise:** Checks $1 + \frac{p(p+1)}{2}$ models. **Backward requires $n > p$**; **Forward works when $n < p$**.
- **Indirect Criteria (Linear, $d$ predictors):** Smaller is better for $C_p = \frac{1}{n}(\text{RSS}+2d\hat{\sigma}^2)$, $\text{AIC} \propto C_p$, and $\text{BIC} = \frac{1}{n}(\text{RSS}+\log(n)d\hat{\sigma}^2)$. BIC penalizes harder ($\log n > 2$ for $n > 7$) $\implies$ picks **smaller models**.
- **Ridge ($L_2$):** Minimizes $\text{RSS} + \lambda\sum\beta_j^2$ (circle constraint $\sum\beta_j^2 \le s$). Shrinks smoothly toward 0, **never exact 0**. Wins when **many dense features** matter.
- **LASSO ($L_1$):** Minimizes $\text{RSS} + \lambda\sum|\beta_j|$ (diamond constraint $\sum|\beta_j| \le s$). Sharp axis corners force **exact zeros** (**feature selection!**). Wins under **sparsity**.
- **Orthonormal ($\mathbf{X}=\mathbf{I}_p$):** $\hat{\beta}^{\text{OLS}} = y_j$; $\hat{\beta}^{\text{ridge}} = \frac{y_j}{1+\lambda}$; $\hat{\beta}^{\text{lasso}} = \text{sign}(y_j)(|y_j| - \lambda/2)_+$.
- **Extensions:** **Group Lasso** (keep/drop entire dummy groups together), **Elastic Net** ($L_1 + L_2$), **Fused Lasso** (adjacent coefficients equal).

### Watch-Out Traps
- **Nested Subset T/F:** Forward($k$) $\subseteq$ Forward($k+1$) (**True**); Backward($k$) $\subseteq$ Backward($k+1$) (**True**); **Best Subset($k$) $\subseteq$ Best Subset($k+1$) (FALSE!)**.
- **Budget $s$ vs. Penalty $\lambda$ move OPPOSITE:**
  - **$s \uparrow$:** Flex $\uparrow$ $\implies$ Train RSS $\downarrow$, Bias$^2$ $\downarrow$, Var $\uparrow$, Test MSE **U-shape**.
  - **$\lambda \uparrow$:** Flex $\downarrow$ $\implies$ Train RSS $\uparrow$, Bias$^2$ $\uparrow$, Var $\downarrow$, Test MSE **U-shape**.
- **Standardize $X$ first** (unlike OLS, Ridge/LASSO depend on units) and **NEVER penalize intercept $\beta_0$**!

### 10-Second Self-Check
1. *How does LASSO improve test prediction over OLS?*
   > **Check:** By **reducing variance** more than it increases bias ($\Delta\text{Bias}^2 < |\Delta\text{Var}|$).
2. *Which shrinks without setting exact zeros: Ridge or LASSO?*
   > **Check:** **Ridge** (smooth circle has no corners on axes).

---

## Section 6: Nonlinear Modeling (Splines, Local Reg, GAM)

### The Big Idea
When straight lines underfit, bend the curve cleanly without wild polynomial explosions using **piecewise splines**, **smoothing penalties**, **sliding local fits**, or **additive GAMs**.

### Key Concepts
- **Polynomials & Step Functions:** Polynomials use $X, X^2, \dots, X^d$ ($d \le 4$; high degrees oscillate wildly at edges). Step functions fit flat horizontal bins.
- **Cubic Spline ($K$ interior knots):** Piecewise cubics with continuous $f, f', f''$ at every knot. Basis: $x, x^2, x^3, (x-\xi_k)_+^3$. **$\text{DoF} = 4(K+1) - 3K = K + 4$**.
- **Natural Cubic Spline:** Forces **linearity outside outer boundary knots** ($4$ extra constraints) $\implies$ far lower tail variance than ordinary splines or high-degree polynomials.
- **Smoothing Spline:** Minimizes $\sum(y_i - g(x_i))^2 + \lambda\int(g''(t))^2 dt$. Solution = shrunken natural cubic spline with knots at all unique $x_i$. Effective DoF runs from $n$ ($\lambda=0$) down to $2$ ($\lambda\to\infty$).
- **Local Linear Regression:** Fits distance-weighted lines on the $s$ nearest points. Smaller span $s$ = wigglier/higher variance. Suffers from **curse of dimensionality** when $p > 3$–$4$.
- **GAM:** $Y = \beta_0 + f_1(X_1) + \dots + f_p(X_p) + \varepsilon$. Nonlinear + interpretable per variable, but **no interactions** unless bivariate $f_{jk}(X_j, X_k)$ added.

### Watch-Out Traps
- **Smoothing Spline $\lambda$ Extremes:** $\lambda = 0$ **interpolates** every point; $\lambda \to \infty$ becomes **simple linear regression** ($g''=0$).
- **Truncated-Power Knot $(X-c)_+^2$:** Both $\hat{Y}$ and $\hat{Y}'$ are **continuous** at $X=c$; only $\hat{Y}''$ jumps!

### 10-Second Self-Check
1. *Cubic spline with 4 interior knots: how many DoF?*
   > **Check:** $K + 4 = 4 + 4 = \mathbf{8}$.
2. *What happens to a smoothing spline when $\lambda = 0$?*
   > **Check:** It **interpolates** all training points (severe overfitting).

---

## Section 7: Tree-Based Methods & Ensembles

### The Big Idea
Single decision trees split feature space into readable rectangles—easy to explain, but unstable (high variance). **Pruning** trims a single tree, while **Ensembles** (Bagging, Random Forests, Boosting) combine many trees into powerhouse predictors.

### Key Concepts
- **Single Trees:** Recursive binary splitting creates axis-aligned boxes. Regression predicts region **mean** (minimizes RSS). Classification predicts **majority class**. Natively handles categoricals (**no dummy vars needed**).
- **Classification Impurity:** Misclassification error $E = 1 - \max \hat{p}_{mk}$ is too insensitive for *growing* (good for *pruning*). Use **Gini** ($G = \sum\hat{p}(1-\hat{p})$) or **Cross-Entropy** ($D = -\sum\hat{p}\log_2\hat{p}$)—smooth, concave, reward pure nodes.
- **Cost-Complexity Pruning:** Minimize $\text{RSS} + \alpha|T|$, choosing $\alpha$ via CV.
- **Bagging:** $B$ bootstrap datasets $\to$ **unpruned deep trees** $\to$ average ($\text{Var} = \sigma^2/n$). Plateaus as $B$ grows (does **not** overfit). Variable importance via total RSS/Gini drop.
- **Random Forests:** Bagging + random $m < p$ features per split (classif: $m \approx \sqrt{p}$; $m = p \equiv$ Bagging). **Decorrelates trees** so one strong feature doesn't dominate every split!
- **Boosting:** **NO bootstrap!** Sequential **shallow** trees ($d$ splits; $d=1$ = additive stumps), slow shrinkage $\lambda$ ($0.01, 0.001$). Fits leftover residuals (regression) or upweights mistakes via $w_{m+1,i} \propto w_{m,i}e^{-y_i\alpha_m h_m(x_i)}$ (**AdaBoost**).

### Watch-Out Traps
- **Boosting CAN overfit if $B$ is too large** (tune $B$ via CV); Bagging & RF do **not**.
- **Majority Vote vs. Average Probability** in bagged classification can predict **OPPOSITE classes**!
- In AdaBoost, a random weak learner ($e_m = 0.5$) gets **$\alpha_m = 0$** (zero vote).

### 10-Second Self-Check
1. *Why do Random Forests beat Bagging?*
   > **Check:** Sampling $m < p$ features per split **decorrelates** the trees, reducing variance more when averaged.
2. *Which tree ensemble does NOT use bootstrap sampling?*
   > **Check:** **Boosting** (grows trees sequentially on original data).

---

## Section 8: Support Vector Machines (SVM)

### The Big Idea
Find the widest clean buffer ("margin") between classes. Relax it with slack variables to handle overlaps (**Support Vector Classifier**), then swap dot products for **kernels** to bend around nonlinear shapes (**SVM**).

### Key Concepts
- **Hyperplane:** $f(\mathbf{x}) = \beta_0 + \mathbf{x}^T\boldsymbol{\beta} = 0$. Signed distance $= f(\mathbf{x})/\|\boldsymbol{\beta}\|$. Predict $\text{sign}(f(\mathbf{x}^*))$.
- **Maximal Margin Classifier:** Linearly separable only; maximizes margin $M$ using only the closest boundary points (**support vectors**).
- **Soft-Margin SVC:** $\max M$ s.t. $y_i f(\mathbf{x}_i) \ge M(1 - \epsilon_i)$, $\epsilon_i \ge 0$, $\sum\epsilon_i \le C$.
  - $\epsilon_i = 0$: safe outside margin (**NOT a support vector**).
  - $0 < \epsilon_i \le 1$: violates margin, still right class (**SV**).
  - $\epsilon_i > 1$: wrong side of hyperplane = **misclassified (SV)**.
- **Kernel Trick (SVM):** $f(x) = \beta_0 + \sum_{i\in\mathcal{S}} \alpha_i K(x, x_i)$—computes similarities directly in high/$\infty$-D space without explicit coordinates.
  - **Linear** ($\mathbf{x}_i^T\mathbf{x}_{i'}$, tune $C$): straight line (= SVC).
  - **Polynomial** ($(1+\mathbf{x}_i^T\mathbf{x}_{i'})^d$, tune $C, d$): curved boundary.
  - **Radial / RBF** ($\exp(-\gamma\|\mathbf{x}_i-\mathbf{x}_{i'}\|^2)$, tune $C, \gamma$): closed nonlinear loops (implicit $\infty$-D; huge $\gamma$ overfits!).

### Watch-Out Traps
- **Support Vector Invariance:** Moving a non-SV ($\epsilon_i = 0$) does **ZERO** to the boundary!
- **CRITICAL $C$ Convention:** Under budget $\sum\epsilon_i \le C$: **Small $C$** = narrow margin, fewer SVs, **low bias / high variance**; **Large $C$** = wide margin, MORE SVs, **high bias / low variance**. *(Note: `sklearn` `SVC(C=...)` uses the inverse loss penalty!)*

### 10-Second Self-Check
1. *Point has $\epsilon_i = 1.5$. Is it misclassified? Is it a support vector?*
   > **Check:** **Yes and Yes** ($\epsilon_i > 1$ crossed the hyperplane).
2. *In the budget form $\sum\epsilon_i \le C$, what happens to the margin as $C$ gets larger?*
   > **Check:** Margin gets **wider**, more support vectors, higher bias / lower variance.

---

## Section 9: PCA & Principal Components Regression

### The Big Idea
**PCA** is an *unsupervised* way to compress $p$ features into a few uncorrelated, maximum-variance directions. **PCR** then feeds the first $M$ PCs into ordinary linear regression.

### Key Concepts
- **Principal Components:** $Z_m = \sum_{j=1}^p \phi_{jm} X_j$ maximizing $\text{Var}(Z_m)$ subject to unit-norm loadings $\sum\phi_{jm}^2 = 1$ and orthogonality to prior PCs.
- **Loadings vs. Scores:** Loadings ($\phi$) = direction weights; Scores ($z$) = projected coordinates of each point. Both are **unique up to a $\pm$ sign flip**.
- **Pre-Processing:** Always **center** columns; **standardize (SD = 1)** whenever variables have different units.
- **PVE & Scree Plot:** Max distinct PCs $= \min(n - 1, p)$. PVEs sum to $1.0$; choose component count at the **Scree plot elbow**.
- **PCR:** OLS of $Y$ on $Z_1, \dots, Z_M$ ($M$ chosen via CV). Works well when high-variance $\mathbf{X}$ directions also explain $Y$. When $M = p$ ($n > p$), PCR equals **exact OLS**.

### Watch-Out Traps
- **PCR is NOT feature selection!** Every PC combines *all* $p$ original variables.
- **PCA is UNSUPERVISED**—it never looks at $Y$, so top PCs aren't guaranteed to predict $Y$.

### 10-Second Self-Check
1. *Dataset has $n = 30, p = 100$. Maximum possible PCs?*
   > **Check:** $\min(n - 1, p) = \min(29, 100) = \mathbf{29}$.
2. *Does PCR eliminate irrelevant original features?*
   > **Check:** **No**—every PC still loads on all $p$ raw predictors.

---

## Section 10: Deep Learning (MLP, CNN, RNN)

### The Big Idea
Stack layers of weighted sums + **nonlinear activations** (Sigmoid, ReLU) to learn ultra-flexible hierarchical patterns. Regularize heavily—and remember simpler models still win on small tabular datasets.

### Key Concepts
- **Hidden Units & Activations:** $A_k = g(w_{k0} + \sum w_{kj} X_j)$. Sigmoid $= \frac{e^z}{1+e^z}$; ReLU $= \max(0, z)$. Without nonlinear $g$, any multi-layer net collapses into plain linear regression!
- **Parameter Counting:** Add **$+1$ bias** to every feeding layer:
  - 1 hidden layer ($p \to K \to 1$): $(p + 1)K + (K + 1) = pK + 2K + 1$.
  - General MLP: $\sum_{l=1}^{H+1} (L_{l-1} + 1) \cdot L_l$.
- **Training & Regularization:** Nonconvex loss (local minima) $\to$ iterative gradient descent + **early stopping**. Control overfitting with **$L_1/L_2$ weight decay** and **Dropout** (randomly disables units during *training only*; off at test time).
- **CNN (Images):** **Convolve-then-pool** hierarchy (local spatial filters $\to$ downsampling).
- **RNN / LSTM (Sequences):** Text, speech, time series with lag $L$; LSTM gates preserve long-term memory.
- **When to Use DL:** Extremely large $n$ + interpretability not required. On small tabular data, Lasso or trees frequently beat deep nets.

### Watch-Out Traps
- Forgetting the **$+1$ bias** per layer in MLP parameter counts!
- **Dropout is OFF at test time** (`model.eval()`), active only during training.
- Always fit scalers on **training data only** to prevent data leakage.

### 10-Second Self-Check
1. *MLP with $p = 4$ inputs, $L_1 = 3$ hidden, $L_2 = 2$ hidden, $1$ output. Total parameters?*
   > **Check:** $(4+1)(3) + (3+1)(2) + (2+1)(1) = 15 + 8 + 3 = \mathbf{26}$.
2. *Which architecture for X-ray images vs. stock volume time series?*
   > **Check:** **CNN** for images; **RNN / LSTM** for time series.
