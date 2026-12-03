# Machine Learning Formula Reference

A compact mathematical summary of essential statistical and machine learning equations, each paired with a concise one-line interpretation.

---

## 1. Statistical Learning Foundations

| Formula | Concise Meaning |
|---|---|
| $Y = f(\mathbf{X}) + \varepsilon,\quad E(\varepsilon) = 0$ | True data-generating process: systematic signal $f(\mathbf{X})$ plus zero-mean noise $\varepsilon$. |
| $\hat{Y} = \hat{f}(\mathbf{X})$ | Predicted output using estimated function $\hat{f}$. |
| $\text{MSE}_{\text{train}} = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{f}(x_i))^2$ | Mean squared error across the $n$ training observations. |
| $\text{MSE}_{\text{test}} = \frac{1}{m}\sum_{i=1}^{m}(y_{0i} - \hat{f}(x_{0i}))^2$ | Mean squared error across $m$ unseen test observations (target metric to minimize). |
| $\text{Test MSE} = \text{Bias}^2 + \text{Variance} + \text{Var}(\varepsilon)$ | Bias–variance decomposition; $\text{Var}(\varepsilon)$ is the irreducible error lower bound. |

---

## 2. Linear Regression & Diagnostics

| Formula | Concise Meaning |
|---|---|
| $Y = \beta_0 + \beta_1 X_1 + \dots + \beta_p X_p + \varepsilon$ | Multiple linear regression ($\beta_j$: change in $Y$ per +1 in $X_j$, holding others fixed). |
| $e_i = y_i - \hat{y}_i, \quad \text{RSS} = \sum_{i=1}^{n}(y_i - \hat{y}_i)^2$ | Residual and Residual Sum of Squares minimized by Ordinary Least Squares (OLS). |
| $\text{TSS} = \sum_{i=1}^{n}(y_i - \bar{y})^2$ | Total Sum of Squares measuring total variation in $Y$. |
| $\text{SE}(\hat{\beta}_0)^2 = \sigma^2\left[\frac{1}{n} + \frac{\bar{x}^2}{\sum(x_i - \bar{x})^2}\right],\; \text{SE}(\hat{\beta}_1)^2 = \frac{\sigma^2}{\sum(x_i - \bar{x})^2}$ | Squared standard errors of simple linear regression estimates ($\sigma^2 = \text{Var}(\varepsilon)$). |
| $t = \frac{\hat{\beta}_j - 0}{\text{SE}(\hat{\beta}_j)} \sim t(n - p - 1)$ | $t$-statistic testing $H_0: \beta_j = 0$ (degrees of freedom $n-2$ for simple linear regression). |
| $F = \frac{(\text{TSS} - \text{RSS}) / p}{\text{RSS} / (n - p - 1)}$ | Overall $F$-statistic testing $H_0: \beta_1 = \dots = \beta_p = 0$. |
| $\text{RSE} = \sqrt{\frac{\text{RSS}}{n - p - 1}} \quad \left(\sqrt{\frac{\text{RSS}}{n - 2}} \text{ for } p=1\right)$ | Estimate of noise standard deviation $\sigma$; measures lack of fit in the units of $Y$. |
| $R^2 = 1 - \frac{\text{RSS}}{\text{TSS}}$ | Proportion of variance in $Y$ explained by the model (never decreases as $p$ grows). |
| $R_a^2 = 1 - \frac{\text{RSS}/(n - p - 1)}{\text{TSS}/(n - 1)}$ | Adjusted $R^2$; penalizes extra predictors and can decrease when noise features are added. |
| $\hat{\theta} \pm C \times \text{SE}(\hat{\theta})$ | General interval form (prediction intervals are wider than confidence intervals due to $\varepsilon$). |
| $Y = \beta_0 + \beta_1 X_1 + \beta_2 X_2 + \beta_3 X_1 X_2 + \varepsilon$ | Interaction model: marginal effect of $X_1$ becomes $(\beta_1 + \beta_3 X_2)$. |
| $X_1^* = -\frac{\hat{\beta}_{\text{group}}}{\hat{\beta}_{\text{interaction}}}$ | Group crossover point where two interaction lines intersect ($\hat{Y}_{G=1} = \hat{Y}_{G=0}$). |
| $\bar{h} = \frac{p + 1}{n}$ | Average leverage; observations with $h_i \gg \frac{p+1}{n}$ are high-leverage points. |
| $\|r_i\| > 3$ | Rule of thumb flagging potential outliers via studentized residuals $r_i$. |
| $\text{VIF}(\hat{\beta}_j) = \frac{1}{1 - R^2_{X_j \mid X_{-j}}}$ | Collinearity diagnostic ($=1$: none; $>5$: serious; $R^2$ from regressing $X_j$ on all other $X$'s). |

---

## 3. Classification

| Formula | Concise Meaning |
|---|---|
| $P(Y = 1 \mid \mathbf{X}) = \frac{e^{\beta_0 + \beta_1 X_1 + \dots + \beta_p X_p}}{1 + e^{\beta_0 + \beta_1 X_1 + \dots + \beta_p X_p}}$ | Logistic regression probability strictly bounded within $(0, 1)$. |
| $\log\left(\frac{P(Y = 1)}{1 - P(Y = 1)}\right) = \beta_0 + \beta_1 X_1 + \dots + \beta_p X_p$ | Log-odds (logit) transformation, linear in the predictors $\mathbf{X}$. |
| $P(Y = 1) = 0.5 \iff \beta_0 + \beta_1 X_1 + \dots + \beta_p X_p = 0$ | 50% logistic decision boundary (odds $= 1$, log-odds $= 0$); solve directly for $X_j$. |
| $\ell(\beta) = \prod_{i:y_i=1} P(y_i = 1) \prod_{i':y_{i'}=0} P(y_{i'} = 0)$ | Likelihood function maximized via MLE to fit logistic regression coefficients. |
| $P(Y = k \mid X = x) = \frac{\pi_k f_k(x)}{\sum_{l=1}^{K} \pi_l f_l(x)}$ | Bayes' Theorem / Bayes classifier (gold standard; select class with highest posterior). |
| $f_k(x) = \frac{1}{\sqrt{2\pi}\sigma}\exp\left(-\frac{(x - \mu_k)^2}{2\sigma^2}\right)$ | Class-$k$ Gaussian density in 1D LDA with shared variance $\sigma^2$. |
| $\delta_k(x) = x\frac{\mu_k}{\sigma^2} - \frac{\mu_k^2}{2\sigma^2} + \log(\pi_k)$ | 1D LDA linear discriminant function; classify $x$ to the class maximizing $\delta_k(x)$. |
| $\hat{\pi}_k = \frac{n_k}{n},\quad \hat{\mu}_k = \frac{1}{n_k}\sum_{y_i=k} x_i,\quad \hat{\sigma}^2 = \frac{1}{n-K}\sum_{k=1}^K\sum_{y_i=k}(x_i - \hat{\mu}_k)^2$ | Sample estimates of priors, class means, and pooled variance for LDA. |
| $x_0 = \frac{\mu_1 + \mu_2}{2}$ | Binary 1D LDA decision boundary under equal priors ($\pi_1 = \pi_2 = 0.5$). |
| $f_k(x) = f_{k1}(x_1) \times f_{k2}(x_2) \times \dots \times f_{kp}(x_p)$ | Naïve Bayes conditional independence factorization within each class $k$. |
| $\text{Accuracy} = \frac{TN + TP}{N + P},\quad \text{Error Rate} = 1 - \text{Accuracy} = \frac{FN + FP}{N + P}$ | Fraction of correctly / incorrectly classified observations ($P = TP+FN,\; N = TN+FP$). |
| $\text{Sensitivity (TPR)} = \frac{TP}{P},\quad \text{Specificity} = \frac{TN}{N} = 1 - \text{FPR}$ | True positive rate and true negative rate ($\text{FPR} = \frac{FP}{N}$). |

---

## 4. Resampling Methods

| Formula | Concise Meaning |
|---|---|
| $\text{CV}_{(n)} = \frac{1}{n}\sum_{i=1}^{n} \text{MSE}_i$ | Leave-One-Out Cross-Validation (LOOCV) test MSE estimate over $n$ single-point holdouts. |
| $\text{CV}_{(n)} = \frac{1}{n}\sum_{i=1}^{n}\left(\frac{y_i - \hat{y}_i}{1 - h_i}\right)^2$ | One-fit LOOCV shortcut (**valid ONLY for OLS linear and polynomial regression**). |
| $\text{CV}_{(k)} = \frac{1}{k}\sum_{i=1}^{k} \text{MSE}_i \quad \left(\text{Classification: } \frac{1}{k}\sum_{i=1}^{k} \text{Err}_i\right)$ | $k$-fold CV error averaged over $k$ folds (typically $k = 5$ or $10$). |
| $\alpha = \frac{\sigma_Y^2 - \sigma_{XY}}{\sigma_X^2 + \sigma_Y^2 - 2\sigma_{XY}}$ | Optimal minimum-variance weight for combining two random variables $\alpha X + (1-\alpha)Y$. |
| $\text{SE}_B(\hat{\alpha}) = \sqrt{\frac{1}{B - 1}\sum_{r=1}^{B}\left(\hat{\alpha}^{*r} - \bar{\alpha}^*\right)^2}$ | Bootstrap standard error across $B$ resamples of size $n$ drawn **with replacement**. |
| $P(j \notin \text{boot}) = \left(1 - \frac{1}{n}\right)^n \to e^{-1} \approx 0.368$ | Out-of-bag (OOB) probability that observation $j$ is omitted from a bootstrap sample of size $n$. |
| $P(j \in \text{boot}) = 1 - \left(1 - \frac{1}{n}\right)^n \to 1 - e^{-1} \approx 0.632$ | Inclusion probability that observation $j$ appears at least once in a bootstrap sample. |

---

## 5. Model Selection & Regularization

| Formula | Concise Meaning |
|---|---|
| $\#\text{Best Subset} = 2^p,\quad \#\text{Stepwise} = 1 + \frac{p(p+1)}{2}$ | Total models fitted by best subset vs. forward/backward stepwise selection. |
| $C_p = \frac{1}{n}\left(\text{RSS} + 2d\hat{\sigma}^2\right)$ | Indirect test MSE estimate for a $d$-predictor linear model (smaller is better). |
| $\text{AIC} = \frac{1}{n\hat{\sigma}^2}\left(\text{RSS} + 2d\hat{\sigma}^2\right)$ | Akaike Information Criterion; proportional to $C_p$ for linear models (smaller is better). |
| $\text{BIC} = \frac{1}{n}\left(\text{RSS} + \log(n)d\hat{\sigma}^2\right)$ | Bayesian Information Criterion; stronger penalty for $n > 7$, favors smaller models. |
| $\min_{\beta}\left\{\text{RSS} + \lambda\sum_{j=1}^{p}\beta_j^2\right\} \iff \min_{\beta}\text{RSS}\;\text{ s.t. }\sum_{j=1}^{p}\beta_j^2 \le s$ | **Ridge ($L_2$)**: shrinks $\beta_1,\dots,\beta_p$ toward 0 without exact zeros ($\beta_0$ unpenalized). |
| $\min_{\beta}\left\{\text{RSS} + \lambda\sum_{j=1}^{p}\|\beta_j\|\right\} \iff \min_{\beta}\text{RSS}\;\text{ s.t. }\sum_{j=1}^{p}\|\beta_j\| \le s$ | **LASSO ($L_1$)**: diamond corners induce exact zeros (performs variable selection). |
| $\hat{\beta}_j^{\text{OLS}} = y_j,\quad \hat{\beta}_j^{\text{ridge}} = \frac{y_j}{1+\lambda},\quad \hat{\beta}_j^{\text{lasso}} = \text{sign}(y_j)\left(\|y_j\| - \frac{\lambda}{2}\right)_+$ | Closed-form solutions when $n = p$ and $\mathbf{X} = \mathbf{I}_p$ (ridge scales; lasso soft-thresholds). |
| $\hat{\boldsymbol{\beta}}_{\text{ridge}} = \left(\mathbf{X}^T\mathbf{X} + \lambda \mathbf{I}\right)^{-1}\mathbf{X}^T\mathbf{y}$ | Matrix closed-form ridge solution (invertible even when $n < p$). |
| $\min_{\beta}\frac{1}{2}\|\mathbf{y} - \mathbf{X}\beta\|_2^2 + \lambda\sum_{j=1}^{J}\|\vec{\beta}_j\|_2$ | **Group Lasso**: retains or zeroes out predefined groups of predictors together. |
| $\min_{\beta}\frac{1}{2}\|\mathbf{y} - \mathbf{X}\beta\|_2^2 + \lambda_1\|\beta\|_1 + \lambda_2\|\beta\|_2^2$ | **Elastic Net**: combines $L_1$ sparsity and $L_2$ shrinkage. |
| $\min_{\beta}\frac{1}{2}\|\mathbf{y} - \mathbf{X}\beta\|_2^2 + \lambda\sum_{j=2}^{p}\|\beta_j - \beta_{j-1}\|$ | **Fused Lasso**: penalizes differences between adjacent coefficients. |

---

## 6. Nonlinear Modeling

| Formula | Concise Meaning |
|---|---|
| $y_i = \beta_0 + \beta_1 x_i + \beta_2 x_i^2 + \dots + \beta_d x_i^d + \epsilon_i$ | Polynomial regression of degree $d$ (typically $d \le 4$; center $x_i$ beforehand). |
| $y_i = \beta_0 + \sum_{k=1}^{K}\beta_k C_k(x_i) + \epsilon_i,\quad C_k(X) = I(c_k \le X < c_{k+1})$ | Step function: piecewise constant fit over $K+1$ intervals. |
| $y_i = \beta_0 + \sum_{k=1}^{K}\beta_k b_k(x_i) + \epsilon_i$ | General linear basis function expansion. |
| $h(x, \xi_k) = (x - \xi_k)_+^3 = \max\left((x - \xi_k)^3, 0\right)$ | Truncated power basis function for a cubic spline at knot $\xi_k$ (general degree $q$: $(x - \xi_k)^q I(x \ge \xi_k)$). |
| $\text{DoF}_{\text{cubic spline}} = 4(K + 1) - 3K = K + 4$ | Degrees of freedom of a cubic spline with $K$ knots (3 continuity constraints per knot). |
| $\min_{g}\left\{\sum_{i=1}^{n}(y_i - g(x_i))^2 + \lambda \int (g''(t))^2 dt\right\}$ | **Smoothing spline**: fit vs. roughness ($g''$); $\lambda=0$ interpolates, $\lambda\to\infty$ is linear. |
| $\min_{\beta_0, \beta_1}\sum_{i=1}^{n} K_{i0}(y_i - \beta_0 - \beta_1 x_i)^2$ | **Local linear regression** at $x_0$ weighted by kernel $K_{i0}$ over $s$ nearest points. |
| $y_i = \beta_0 + f_1(x_{i1}) + \dots + f_p(x_{ip}) + \epsilon_i$ | **GAM**: additive sum of nonlinear functions per predictor (excludes interactions unless added). |

---

## 7. Tree-Based Methods & Ensembles

| Formula | Concise Meaning |
|---|---|
| $\text{RSS}(j, s) = \sum_{x_i \in R_1}(y_i - \hat{y}_{R_1})^2 + \sum_{x_i \in R_2}(y_i - \hat{y}_{R_2})^2$ | Recursive binary split objective for regression trees ($\hat{y}_{R_m}$ = region mean). |
| $E = 1 - \max_k \hat{p}_{mk}, \qquad E_{\text{split}} = \frac{n_1}{n}E_1 + \frac{n_2}{n}E_2$ | Classification error rate (too insensitive for growing trees; usable for pruning). |
| $G = \sum_{k=1}^{K}\hat{p}_{mk}(1 - \hat{p}_{mk}) \quad (\text{Binary: } 2p(1 - p))$ | **Gini index**: node impurity measure ($0$ = completely pure node). |
| $D = -\sum_{k=1}^{K}\hat{p}_{mk}\log_2 \hat{p}_{mk} \quad (\text{Binary: } -[p\log_2 p + (1-p)\log_2(1-p)])$ | **Cross-entropy**: differentiable impurity metric closely matching Gini. |
| $\min_{T \subset T_0}\left\{\sum_{m=1}^{\|T\|}\sum_{x_i \in R_m}(y_i - \hat{y}_{R_m})^2 + \alpha\|T\|\right\}$ | **Cost-complexity pruning**: penalizes terminal node count $\|T\|$ via $\alpha \ge 0$. |
| $\text{Var}(\bar{Z}) = \frac{\sigma^2}{n}$ | Variance reduction principle behind averaging $B$ bagged models. |
| $m \approx \sqrt{p}$ | Typical random feature subset size per split in Random Forest classification ($m=p$ is Bagging). |
| $\hat{f}(x) \leftarrow \hat{f}(x) + \lambda \hat{f}^b(x), \quad r_i \leftarrow r_i - \lambda \hat{f}^b(x_i)$ | Regression boosting update: add shrunk tree $\lambda \hat{f}^b$ and update residuals $r_i$. |
| $e_m = \sum_{i=1}^{n} w_{m,i} I(y_i \neq h_m(\mathbf{x}_i)),\quad \alpha_m = \frac{1}{2}\log\frac{1 - e_m}{e_m}$ | **AdaBoost** weighted error and voting weight for weak classifier $h_m \in \{-1, +1\}$. |
| $w_{m+1,i} = \frac{w_{m,i}\exp(-y_i\alpha_m h_m(\mathbf{x}_i))}{Z_m},\quad G(\mathbf{x}) = \text{sign}\left(\frac{\sum_m \alpha_m h_m(\mathbf{x})}{\sum_m \alpha_m}\right)$ | **AdaBoost** sample reweighting (upweights errors) and final weighted majority vote. |

---

## 8. Support Vector Machines (SVM)

| Formula | Concise Meaning |
|---|---|
| $L = \{\mathbf{x}: f(\mathbf{x}) = \beta_0 + \mathbf{x}^T\boldsymbol{\beta} = 0\}$ | Separating hyperplane in $\mathbb{R}^p$ with unit normal $\boldsymbol{\beta}^* = \boldsymbol{\beta}/\|\boldsymbol{\beta}\|$. |
| $d(\mathbf{x}, L) = \frac{1}{\|\boldsymbol{\beta}\|} f(\mathbf{x})$ | Signed perpendicular distance from point $\mathbf{x}$ to hyperplane $L$. |
| $\max_{\beta_0, \boldsymbol{\beta}, M} M \quad \text{s.t. } \|\boldsymbol{\beta}\|_2 = 1,\; y_i(\beta_0 + \mathbf{x}_i^T\boldsymbol{\beta}) \ge M$ | **Maximal Margin Classifier**: widest separating slab for linearly separable classes. |
| $\max M \;\text{ s.t. }\|\boldsymbol{\beta}\|_2 = 1,\; y_i(\beta_0 + \mathbf{x}_i^T\boldsymbol{\beta}) \ge M(1 - \epsilon_i),\; \epsilon_i \ge 0,\; \sum \epsilon_i \le C$ | **Support Vector Classifier (Soft Margin)**: $\epsilon_i=0$ ok, $0<\epsilon_i\le 1$ margin violation, $\epsilon_i>1$ misclassified; $C$ = violation budget. |
| $f(x) = \beta_0 + \sum_{i \in \mathcal{S}} \alpha_i K(x, x_i)$ | **SVM** decision function depending solely on support vectors $\mathcal{S}$ ($\alpha_i \neq 0$) via kernel $K$. |
| $K(x_i, x_{i'}) = \sum_{j=1}^{p} x_{ij}x_{i'j}$ | **Linear kernel** (reduces to Support Vector Classifier; tuning parameter: $C$). |
| $K(x_i, x_{i'}) = \left(1 + \sum_{j=1}^{p} x_{ij}x_{i'j}\right)^d$ | **Polynomial kernel** of degree $d$ (tuning parameters: $C, d$). |
| $K(x_i, x_{i'}) = \exp\left(-\gamma\sum_{j=1}^{p}(x_{ij} - x_{i'j})^2\right)$ | **Radial (RBF) kernel** (implicit $\infty$-D feature space; tuning parameters: $C, \gamma$). |

---

## 9. PCA & Principal Components Regression (PCR)

| Formula | Concise Meaning |
|---|---|
| $Z_m = \phi_{1m} X_1 + \phi_{2m} X_2 + \dots + \phi_{pm} X_p, \quad \sum_{j=1}^{p} \phi_{jm}^2 = 1$ | $m$-th Principal Component maximizing variance subject to unit loadings and orthogonality. |
| $\#\text{PCs}_{\max} = \min(n - 1, p)$ | Maximum number of distinct principal components for centered $n \times p$ data. |
| $\text{PVE}_m = \frac{\sum_{i=1}^{n} z_{im}^2}{\sum_{j=1}^{p}\sum_{i=1}^{n} x_{ij}^2}, \qquad \sum_{m=1}^{\min(n-1,p)} \text{PVE}_m = 1$ | Proportion of Variance Explained by the $m$-th PC (visualized via Scree plot). |
| $y_i = \theta_0 + \sum_{m=1}^{M} \theta_m z_{im} + \varepsilon_i$ | **PCR**: OLS regression on the first $M$ PCs ($M$ chosen via CV; **not** feature selection). |

---

## 10. Deep Learning

| Formula | Concise Meaning |
|---|---|
| $A_k = g\left(w_{k0} + \sum_{j=1}^{p} w_{kj} X_j\right)$ | Hidden unit $k$ activation applying nonlinear $g(\cdot)$ to a linear combination of inputs. |
| $\text{Sigmoid: } g(z) = \frac{e^z}{1 + e^z}, \qquad \text{ReLU: } g(z) = \max(0, z)$ | Standard nonlinear activation functions. |
| $f(X) = \beta_0 + \sum_{k=1}^{K} \beta_k A_k$ | Output layer formed as a linear combination of hidden activations. |
| $\#\text{Params}_{\text{1-hidden}} = (p + 1)K + (K + 1) = pK + 2K + 1$ | Total weights + biases for 1 hidden layer ($K$ units), $p$ inputs, 1 output. |
| $\#\text{Params}_{\text{MLP}} = \sum_{l=1}^{H+1} (L_{l-1} + 1) \cdot L_l$ | General multilayer network parameter count (counting $+1$ bias per feeding layer). |
| $f(\mathbf{X}) = \mathbf{W}^{(3)} g\!\left(\mathbf{W}^{(2)} g\!\left(\mathbf{W}^{(1)}\mathbf{X} + \mathbf{b}^{(1)}\right) + \mathbf{b}^{(2)}\right) + b^{(3)}$ | Explicit matrix expression for a 2-hidden-layer feedforward network with activation $g$. |
