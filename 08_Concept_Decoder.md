# Machine Learning Concept Decoder

> **How to use this guide:** Every concept is broken down atomically so closely related ideas never blur together:
> 1. **In One Sentence** — Plain-English intuition of what it is.
> 2. **Formula** — The exact equation (when applicable).
> 3. **Why the Formula Works** — Included *only* when a formula has a non-obvious or tricky mathematical piece (obvious symbols are skipped).

---

## 1. Foundations & Generalization

### Systematic Function & Noise
- **In One Sentence:** Every real dataset is assumed to come from an unknown true pattern $f(\mathbf{X})$ blurred by unavoidable random noise $\varepsilon$ that averages to zero.
- **Formula:** $Y = f(\mathbf{X}) + \varepsilon, \quad E(\varepsilon) = 0$

### Supervised vs. Unsupervised Learning
- **In One Sentence:** Supervised learning has answer labels $Y$ to learn an input-to-output mapping (regression if $Y$ is continuous, classification if $Y$ is categorical), whereas unsupervised learning has only $\mathbf{X}$ and looks for hidden groupings or structure.

### Prediction vs. Inference
- **In One Sentence:** Prediction treats $\hat{f}$ as a black box whose only job is accurate $\hat{Y}$ on new data, whereas inference demands knowing the exact form of $\hat{f}$ to understand how each predictor affects $Y$.

### Parametric vs. Non-Parametric Methods
- **In One Sentence:** Parametric methods assume a fixed equation shape (e.g., a straight line) and estimate a few parameters, whereas non-parametric methods assume no fixed shape and let a large dataset bend the curve freely.

### Overfitting
- **In One Sentence:** Overfitting happens when a flexible model memorizes the random noise $\varepsilon$ in the training sample, achieving low training error but high error on unseen test data.

### Training MSE vs. Test MSE
- **In One Sentence:** Training MSE measures how tightly the model fits data it already saw, whereas Test MSE measures how accurately it predicts brand-new unseen observations—which is what actually matters.
- **Formula:** $\text{MSE}_{\text{train}} = \frac{1}{n}\sum_{i=1}^{n}(y_i - \hat{f}(x_i))^2, \qquad \text{MSE}_{\text{test}} = \frac{1}{m}\sum_{i=1}^{m}(y_{0i} - \hat{f}(x_{0i}))^2$

### Bias–Variance Tradeoff
- **In One Sentence:** Making a model more flexible lowers its systematic approximation error (bias) but increases its sensitivity to the specific training sample (variance), creating a U-shaped test error curve.
- **Formula:** $\text{Test MSE} = \text{Bias}^2 + \text{Variance} + \text{Var}(\varepsilon)$
- **Why the Formula Works:** Because all three terms are non-negative, expected test error can never drop below the irreducible noise floor $\text{Var}(\varepsilon)$; the optimal model sits where the drop in $\text{Bias}^2$ balances the rise in $\text{Variance}$.

---

## 2. Linear Regression & Model Diagnostics

### Ordinary Least Squares (OLS) & RSS
- **In One Sentence:** OLS chooses the straight line (or hyperplane) that minimizes the total squared vertical gaps between actual data points and predicted values.
- **Formula:** $\hat{y}_i = \hat{\beta}_0 + \sum_{j=1}^{p}\hat{\beta}_j x_{ij}, \qquad \text{RSS} = \sum_{i=1}^{n}(y_i - \hat{y}_i)^2$

### Standard Error & $t$-Test for a Single Coefficient
- **In One Sentence:** The $t$-statistic checks whether a predictor's estimated slope $\hat{\beta}_j$ is large enough relative to its estimation uncertainty $\text{SE}(\hat{\beta}_j)$ to rule out a true effect of zero ($H_0: \beta_j = 0$).
- **Formula:** $t = \frac{\hat{\beta}_j - 0}{\text{SE}(\hat{\beta}_j)} \sim t(n - p - 1)$
- **Why the Formula Works:** Dividing by $\text{SE}(\hat{\beta}_j)$ makes the test scale-free—a tiny raw slope like $0.01$ can still be highly significant if its standard error is even tinier (e.g., $0.001 \implies t = 10$).

### Overall $F$-Test
- **In One Sentence:** The $F$-test checks all predictors together in one shot to decide whether *at least one* predictor has a non-zero relationship with $Y$.
- **Formula:** $F = \frac{(\text{TSS} - \text{RSS}) / p}{\text{RSS} / (n - p - 1)}$
- **Why the Formula Works:** The numerator $(\text{TSS} - \text{RSS})/p$ is the variance *explained per predictor*, while the denominator $\text{RSS}/(n-p-1)$ is the leftover *unexplained noise per degree of freedom*; a large ratio means the predictors explain far more than chance.

### Residual Standard Error (RSE)
- **In One Sentence:** RSE estimates the typical size of the irreducible noise $\sigma = \text{sd}(\varepsilon)$ in the original units of $Y$, showing how far predictions still miss on average even if the linear model is true.
- **Formula:** $\text{RSE} = \sqrt{\frac{\text{RSS}}{n - p - 1}}$

### $R^2$ vs. Adjusted $R^2$ ($R_a^2$)
- **In One Sentence:** $R^2$ measures the fraction of $Y$'s total variance explained by the model, while Adjusted $R^2$ penalizes adding extra predictors so useless noise variables can actually make the score drop.
- **Formula:** $R^2 = 1 - \frac{\text{RSS}}{\text{TSS}}, \qquad R_a^2 = 1 - \frac{\text{RSS}/(n - p - 1)}{\text{TSS}/(n - 1)}$
- **Why the Formula Works:** Adding any predictor always shrinks $\text{RSS}$, so $R^2$ can never fall; in $R_a^2$, dividing $\text{RSS}$ by $(n - p - 1)$ shrinks the denominator when $p$ increases, which *increases* $\frac{\text{RSS}}{n-p-1}$ (lowering $R_a^2$) unless the new predictor cuts $\text{RSS}$ substantially.

### Confidence Interval vs. Prediction Interval
- **In One Sentence:** A confidence interval bounds the *average* response $E(Y \mid X)$ (reducible error only), whereas a prediction interval bounds a *single future* observation $Y = f(X) + \varepsilon$ and is always wider because it adds irreducible noise $\varepsilon$.
- **Formula:** $\hat{\theta} \pm C \times \text{SE}(\hat{\theta})$

### Dummy Variables (Qualitative Predictors)
- **In One Sentence:** A categorical variable with $k$ levels is converted into $k - 1$ binary $0/1$ indicators, with the omitted category absorbed into the intercept $\beta_0$ as the baseline.

### Interaction Terms & Crossover Point
- **In One Sentence:** An interaction term $X_1 X_2$ allows the slope (effect) of $X_1$ on $Y$ to change depending on the value of $X_2$, turning parallel group lines into non-parallel lines with different slopes.
- **Formula:** $\hat{Y} = \hat{\beta}_0 + \hat{\beta}_1 X_1 + \hat{\beta}_2 G + \hat{\beta}_3 X_1 G \implies \text{Crossover: } X_1^* = -\frac{\hat{\beta}_2}{\hat{\beta}_3}$
- **Why the Formula Works:** Subtracting the two group equations leaves $\hat{Y}_{G=1} - \hat{Y}_{G=0} = \hat{\beta}_2 + \hat{\beta}_3 X_1$; setting that gap to $0$ gives the exact $X_1^*$ where one group overtakes the other.

### Non-Linearity vs. Heteroscedasticity (Residual Plot Diagnostics)
- **In One Sentence:** A curved U-shape in residuals ($e_i$ vs. $\hat{y}_i$) signals non-linearity (fixed by transforming **$X$**), whereas a widening funnel shape signals non-constant error variance / heteroscedasticity (fixed by transforming **$Y$** or using weighted least squares).

### Outliers vs. High-Leverage Points
- **In One Sentence:** An outlier has an unusual vertical response $y_i$ (flagged by studentized residual $|r_i| > 3$), whereas a high-leverage point has an unusual horizontal input $x_i$ that can strongly pull the fitted line.
- **Formula:** $\bar{h} = \frac{p + 1}{n} \quad (\text{high leverage if } h_i \gg \bar{h})$

### Collinearity & Variance Inflation Factor (VIF)
- **In One Sentence:** Collinearity occurs when predictors are closely correlated with one another, making it hard to separate their individual effects and inflating $\text{SE}(\hat{\beta}_j)$ so truly important predictors may look insignificant.
- **Formula:** $\text{VIF}(\hat{\beta}_j) = \frac{1}{1 - R^2_{X_j \mid X_{-j}}} \quad (\text{VIF} = 1\text{: none};\; \text{VIF} > 5\text{: serious})$
- **Why the Formula Works:** $R^2_{X_j \mid X_{-j}}$ measures how well predictor $X_j$ can be predicted from the *other* predictors; as that $R^2$ approaches $1$, the denominator $1 - R^2$ approaches $0$, causing VIF (and $\text{Var}(\hat{\beta}_j)$) to blow up.

---

## 3. Classification

### Logistic Regression (Log-Odds & MLE)
- **In One Sentence:** Logistic regression models a binary probability strictly inside $(0, 1)$ by making the *log-odds* (rather than raw probability) a linear function of the predictors, fitted via Maximum Likelihood Estimation (MLE).
- **Formula:** $P(Y=1 \mid \mathbf{X}) = \frac{e^{\eta}}{1 + e^{\eta}}, \qquad \log\!\left(\frac{P(Y=1)}{1 - P(Y=1)}\right) = \eta = \beta_0 + \sum_{j=1}^{p}\beta_j X_j$
- **Why the Formula Works:** Raw linear outputs span $(-\infty, +\infty)$, which breaks probability rules; the S-shaped logistic transform squeezes any $\eta \in (-\infty, \infty)$ into $(0, 1)$. Setting $P = 0.5$ makes odds $= 1$ and $\log(1) = 0$, immediately giving the decision boundary $\eta = 0$.

### Bayes Classifier
- **In One Sentence:** The theoretically optimal ("gold standard") classifier that assigns each point $x$ to the class with the highest true posterior probability $P(Y = k \mid X = x)$, unattainable in practice because real class densities $f_k(x)$ are unknown.
- **Formula:** $P(Y = k \mid X = x) = \frac{\pi_k f_k(x)}{\sum_{l=1}^{K} \pi_l f_l(x)}$
- **Why the Formula Works:** $\pi_k$ is how common class $k$ is overall (prior), and $f_k(x)$ is how likely observing $x$ is inside class $k$; multiplying them balances class prevalence against feature match.

### Linear Discriminant Analysis (LDA)
- **In One Sentence:** LDA approximates the Bayes classifier by assuming features within every class follow a Normal distribution with a **shared variance/covariance matrix**, producing a linear decision boundary.
- **Formula:** $\delta_k(x) = x\frac{\mu_k}{\sigma^2} - \frac{\mu_k^2}{2\sigma^2} + \log(\pi_k) \qquad (\text{Binary, equal priors: } x_0 = \frac{\mu_1 + \mu_2}{2})$
- **Why the Formula Works:** When plugging Gaussian densities into Bayes' theorem and taking $\log$, the quadratic term $-\frac{x^2}{2\sigma^2}$ is identical for every class (because $\sigma^2$ is shared) and cancels out—leaving $\delta_k(x)$ purely **linear** in $x$.

### Quadratic Discriminant Analysis (QDA)
- **In One Sentence:** QDA relaxes LDA by allowing each class to have its **own variance/covariance matrix** $\Sigma_k$, producing curved quadratic boundaries that beat LDA when class spreads differ and $n$ is large, but risk overfitting when $n$ is small or the true boundary is linear.
- **Why It Works:** Because $\Sigma_k$ differs per class, the quadratic $x^T \Sigma_k^{-1} x$ term no longer cancels across classes, making the discriminant quadratic—at the cost of estimating far more covariance parameters.

### Naïve Bayes Classifier
- **In One Sentence:** Naïve Bayes drops normality and instead assumes all predictors are **conditionally independent within each class**, trading a bit of bias for a big drop in variance when $p$ is large relative to $n$.
- **Formula:** $f_k(x) = f_{k1}(x_1) \times f_{k2}(x_2) \times \dots \times f_{kp}(x_p)$
- **Why the Formula Works:** Multiplying 1D marginal densities avoids estimating complex joint correlations among $p$ predictors, making estimation vastly simpler when data is scarce.

### K-Nearest Neighbors (KNN)
- **In One Sentence:** A completely non-parametric classifier that assigns a test point to the majority class among its $K$ closest training neighbors, with flexibility controlled by $1/K$.

### Confusion Matrix, Sensitivity, Specificity & Thresholds
- **In One Sentence:** Sensitivity (TPR) measures what fraction of actual positives you catch, Specificity measures what fraction of actual negatives you clear, and lowering the probability threshold boosts Sensitivity at the cost of lower Specificity.
- **Formula:** $\text{Acc} = \frac{TP+TN}{P+N}, \quad \text{Sens} = \frac{TP}{P}, \quad \text{Spec} = \frac{TN}{N} = 1 - \text{FPR}$

### ROC Curve & AUC
- **In One Sentence:** The ROC curve plots Sensitivity vs. False Positive Rate ($1 - \text{Specificity}$) across *every* possible threshold, and its Area Under the Curve (AUC) gives a single threshold-independent score ($0.5$ = random guessing, $1.0$ = perfect).

---

## 4. Resampling Methods

### Validation Set Approach
- **In One Sentence:** Splits data randomly once into a training set and a holdout validation set—simple and fast, but noisy (high split variance) and tends to overestimate test error because the model trains on fewer observations.

### Leave-One-Out Cross-Validation (LOOCV)
- **In One Sentence:** Holds out one observation at a time, trains on the remaining $n - 1$ points, and repeats $n$ times—producing low bias and zero randomness (seed-invariant), at high computational cost.
- **Formula:** $\text{CV}_{(n)} = \frac{1}{n}\sum_{i=1}^{n} \text{MSE}_i \qquad \text{OLS-only shortcut: } \text{CV}_{(n)} = \frac{1}{n}\sum_{i=1}^{n}\left(\frac{y_i - \hat{y}_i}{1 - h_i}\right)^2$
- **Why the Formula Works:** Dividing the ordinary residual $(y_i - \hat{y}_i)$ by $(1 - h_i)$ inflates errors on high-leverage points (where $h_i$ is large), mathematically matching the exact leave-one-out error of OLS without refitting $n$ times—but this algebra breaks for non-OLS models.

### $k$-Fold Cross-Validation
- **In One Sentence:** Splits data into $k$ folds (typically $k = 5$ or $10$), validates on each fold in turn while training on the other $k - 1$ folds, and averages the $k$ errors for the best balance of speed, bias, and variance.
- **Formula:** $\text{CV}_{(k)} = \frac{1}{k}\sum_{i=1}^{k} \text{MSE}_i \quad (\text{Classification: replace } \text{MSE}_i \text{ with error rate } \text{Err}_i)$

### The Bootstrap & Out-of-Bag (OOB) Probability
- **In One Sentence:** Repeatedly draws samples of size $n$ **with replacement** from the original dataset to simulate fresh populations and estimate the standard error of any complex estimator without analytic formulas.
- **Formula:** $P(j \notin \text{boot}) = \left(1 - \frac{1}{n}\right)^n \xrightarrow{n\to\infty} e^{-1} \approx 0.368, \qquad P(j \in \text{boot}) = 1 - \left(1 - \frac{1}{n}\right)^n \approx 0.632$
- **Why the Formula Works:** Each independent draw misses observation $j$ with probability $1 - 1/n$; missing it $n$ times in a row gives $(1 - 1/n)^n$, which converges to $e^{-1} \approx 36.8\%$—leaving ~63.2% of unique points inside each resample.

---

## 5. Model Selection & Regularization

### Best Subset vs. Stepwise Selection
- **In One Sentence:** Best subset checks all $2^p$ feature combinations (guaranteed lowest training RSS for each size $k$, but not nested), whereas forward/backward stepwise greedily add or drop one variable at a time in $1 + \frac{p(p+1)}{2}$ fits (nested within themselves; only forward works when $n < p$).
- **Formula:** $\#\text{Best Subset} = 2^p, \qquad \#\text{Stepwise} = 1 + \frac{p(p+1)}{2}$

### $C_p$, AIC, and BIC
- **In One Sentence:** Indirect test-error criteria that add a complexity penalty to training RSS so you can compare models of different sizes $d$ (smaller is better; BIC penalizes extra predictors more heavily than AIC/$C_p$).
- **Formula:** $C_p = \frac{1}{n}(\text{RSS} + 2d\hat{\sigma}^2), \quad \text{AIC} = \frac{1}{n\hat{\sigma}^2}(\text{RSS} + 2d\hat{\sigma}^2), \quad \text{BIC} = \frac{1}{n}(\text{RSS} + \log(n)d\hat{\sigma}^2)$
- **Why the Formula Works:** Training RSS underestimates test error by roughly $2d\hat{\sigma}^2$ on average; adding that penalty corrects overfitting optimism, and replacing $2$ with $\log(n)$ (which exceeds $2$ for $n > 7$) forces BIC to favor smaller, sparser models.

### Ridge Regression ($L_2$ Shrinkage)
- **In One Sentence:** Adds a squared-coefficient penalty that shrinks all slopes smoothly toward zero—cutting variance dramatically (and working even when $n < p$) without ever setting coefficients to exact zero.
- **Formula:** $\min_{\beta}\left\{\text{RSS} + \lambda\sum_{j=1}^{p}\beta_j^2\right\} \iff \min_{\beta}\text{RSS}\;\text{ s.t. }\sum_{j=1}^{p}\beta_j^2 \le s, \qquad \hat{\beta}_j^{\text{ridge}} = \frac{y_j}{1+\lambda} \text{ (if }\mathbf{X}=\mathbf{I}_p\text{)}$
- **Why the Formula Works:** Squaring $\beta_j$ penalizes large weights heavily while having tiny slope near zero, so coefficients shrink proportionally ($\frac{1}{1+\lambda}$) and approach zero asymptotically; geometrically, the smooth $L_2$ circle has no corners on the axes to trap a coefficient at exact zero.

### LASSO ($L_1$ Shrinkage & Variable Selection)
- **In One Sentence:** Adds an absolute-value penalty that both shrinks coefficients and forces weak predictors to **exact zero**, performing automatic feature selection for sparser, more interpretable models.
- **Formula:** $\min_{\beta}\left\{\text{RSS} + \lambda\sum_{j=1}^{p}|\beta_j|\right\} \iff \min_{\beta}\text{RSS}\;\text{ s.t. }\sum_{j=1}^{p}|\beta_j| \le s, \qquad \hat{\beta}_j^{\text{lasso}} = \text{sign}(y_j)\left(|y_j| - \frac{\lambda}{2}\right)_+ \text{ (if }\mathbf{X}=\mathbf{I}_p\text{)}$
- **Why the Formula Works:** The $(\cdot)_+$ operator clips any coefficient smaller than $\lambda/2$ cleanly to exact $0$ (soft-thresholding); geometrically, the $L_1$ diamond has sharp vertices lying directly on the coordinate axes where RSS ellipses frequently touch first.

### Group Lasso, Elastic Net & Fused Lasso
- **In One Sentence:** Extensions of LASSO that drop/keep entire predefined groups together (Group Lasso), blend $L_1$ sparsity with $L_2$ shrinkage (Elastic Net), or push adjacent ordered coefficients to be equal (Fused Lasso).
- **Formula:**
  - Group: $+\lambda\sum_{j=1}^{J}\|\vec{\beta}_j\|_2$ &nbsp;|&nbsp; Elastic Net: $+\lambda_1\|\beta\|_1 + \lambda_2\|\beta\|_2^2$ &nbsp;|&nbsp; Fused: $+\lambda\sum_{j=2}^{p}|\beta_j - \beta_{j-1}|$

---

## 6. Nonlinear Modeling

### Polynomial Regression & Step Functions
- **In One Sentence:** Polynomial regression bends a global curve using powers $X, X^2, \dots, X^d$ (usually $d \le 4$), whereas step functions chop $X$ into bins and fit a flat constant level inside each interval.
- **Formula:** $y_i = \beta_0 + \sum_{k=1}^{d}\beta_k x_i^k + \epsilon_i \qquad \text{vs.} \qquad y_i = \beta_0 + \sum_{k=1}^{K}\beta_k I(c_k \le x_i < c_{k+1}) + \epsilon_i$

### Regression Cubic Splines & Truncated Power Basis
- **In One Sentence:** Fits separate cubic polynomials across regions divided by $K$ knots while forcing the curve and its first two derivatives to connect seamlessly at every knot, achieving local flexibility without high-degree oscillations.
- **Formula:** $h(x, \xi_k) = (x - \xi_k)_+^3 = \max\left((x - \xi_k)^3, 0\right), \qquad \text{DoF} = 4(K + 1) - 3K = K + 4$
- **Why the Formula Works:** $K$ knots create $K + 1$ segments, each with $4$ cubic parameters, minus $3$ smoothness constraints ($f, f', f''$ continuous) at each of the $K$ knots: $4(K+1) - 3K = K + 4$. Using $(x-\xi_k)_+^3$ automatically turns on a cubic bend strictly for $x \ge \xi_k$ while preserving continuity of $f, f', f''$ at $x = \xi_k$.

### Natural Cubic Spline
- **In One Sentence:** A cubic spline with an extra rule forcing the curve to be strictly linear beyond the outermost knots, eliminating wild boundary variance and erratic tail swings.

### Smoothing Spline
- **In One Sentence:** Finds a smooth function $g$ directly by minimizing squared error plus a roughness penalty on curvature, automatically yielding a shrunken natural cubic spline controlled by a single tuning parameter $\lambda$.
- **Formula:** $\min_{g}\left\{\sum_{i=1}^{n}(y_i - g(x_i))^2 + \lambda\int \left(g''(t)\right)^2 dt\right\}$
- **Why the Formula Works:** The second derivative $g''(t)$ measures how sharply the curve bends; $\lambda = 0$ ignores bending so $g$ interpolates every noisy point, while $\lambda \to \infty$ forces $g''(t) = 0$ everywhere—turning $g$ into a straight OLS line.

### Local Linear Regression
- **In One Sentence:** Estimates the curve at any target point $x_0$ by fitting a distance-weighted straight line using only the $s$ closest neighboring points (smaller span $s$ = wigglier curve).
- **Formula:** $\min_{\beta_0, \beta_1} \sum_{i=1}^{n} K_{i0}(y_i - \beta_0 - \beta_1 x_i)^2$
- **Why the Formula Works:** The kernel weight $K_{i0}$ is highest right next to $x_0$ and drops to $0$ outside the $s$ nearest points, localizing the linear fit to a sliding neighborhood.

### Generalized Additive Models (GAMs)
- **In One Sentence:** Extends nonlinear modeling to multiple predictors by adding a separate smooth function $f_j(X_j)$ for each predictor—keeping each variable interpretable at the cost of omitting interactions by default.
- **Formula:** $y_i = \beta_0 + f_1(x_{i1}) + f_2(x_{i2}) + \dots + f_p(x_{ip}) + \epsilon_i$

---

## 7. Tree-Based Methods & Ensembles

### Regression & Classification Trees (Recursive Binary Splitting)
- **In One Sentence:** Repeatedly cuts the feature space with axis-aligned splits into rectangular boxes, predicting the region mean (regression) or majority class (classification) inside each leaf.
- **Formula:** $\text{RSS}(j, s) = \sum_{x_i \in R_1}(y_i - \hat{y}_{R_1})^2 + \sum_{x_i \in R_2}(y_i - \hat{y}_{R_2})^2$

### Classification Splitting Impurity (Error Rate vs. Gini vs. Cross-Entropy)
- **In One Sentence:** Gini index and Cross-Entropy measure how mixed ("impure") a node is and are preferred over raw misclassification error when growing trees because they are smooth and reward splits that create pure child nodes.
- **Formula:** $E = 1 - \max_k \hat{p}_{mk}, \qquad G = \sum_{k=1}^{K}\hat{p}_{mk}(1 - \hat{p}_{mk}), \qquad D = -\sum_{k=1}^{K}\hat{p}_{mk}\log_2 \hat{p}_{mk}$
- **Why the Formula Works:** All three equal $0$ when a node is 100% pure ($\hat{p}_{mk} \in \{0, 1\}$), but $E$ is piecewise linear (a flat-sided tent) so two splits can tie even when one creates a completely pure child; Gini and Cross-Entropy are strictly concave, giving extra credit to purity.

### Cost-Complexity (Weakest Link) Pruning
- **In One Sentence:** Grows an overfit deep tree first, then trims back branches by penalizing the number of leaves $|T|$ with tuning parameter $\alpha$ (selected via CV) to reduce variance.
- **Formula:** $\min_{T \subset T_0}\left\{\sum_{m=1}^{|T|}\sum_{x_i \in R_m}(y_i - \hat{y}_{R_m})^2 + \alpha |T|\right\}$
- **Why the Formula Works:** Every extra leaf $|T|$ must reduce RSS by at least $\alpha$ to survive; increasing $\alpha$ produces progressively smaller, simpler subtrees.

### Bagging (Bootstrap Aggregating)
- **In One Sentence:** Trains $B$ unpruned deep trees on $B$ bootstrap resamples and averages their predictions (or majority-votes / averages class probabilities) to slash variance without increasing bias.
- **Formula:** $\text{Var}(\bar{Z}) = \frac{\sigma^2}{n}$
- **Why the Formula Works:** Averaging many noisy, low-bias trees cancels out their individual variance—so increasing $B$ stabilizes error onto a flat plateau rather than overfitting.

### Random Forests
- **In One Sentence:** Improves on Bagging by forcing each tree split to choose from only a random subset of $m < p$ features (typically $m \approx \sqrt{p}$ for classification), decorrelating the trees for an even bigger variance drop.
- **Why It Works:** Without restricting $m$, one dominant predictor gets picked at the top of almost every bagged tree, making trees correlated; averaging correlated variables reduces variance far less than averaging decorrelated ones.

### Boosting & AdaBoost
- **In One Sentence:** Unlike Bagging/RF, Boosting uses no bootstrap—it grows tiny shallow trees sequentially on the original data, each slowly correcting the leftover residuals (regression) or upweighted mistakes (AdaBoost) of earlier trees.
- **Formula:**
  - Regression: $\hat{f}(x) \leftarrow \hat{f}(x) + \lambda\hat{f}^b(x), \quad r_i \leftarrow r_i - \lambda\hat{f}^b(x_i)$
  - AdaBoost: $\alpha_m = \frac{1}{2}\log\!\left(\frac{1 - e_m}{e_m}\right), \quad w_{m+1,i} = \frac{w_{m,i}\exp(-y_i\alpha_m h_m(x_i))}{Z_m}$
- **Why the Formula Works:** In AdaBoost, when a point is misclassified ($y_i h_m(x_i) = -1$), the exponent $-y_i\alpha_m h_m(x_i)$ becomes **positive**, exponentially boosting that point's weight $w_{m+1,i}$ so the next weak learner focuses harder on it. Stronger learners (smaller $e_m$) earn larger voting weight $\alpha_m$.

---

## 8. Support Vector Machines (SVM)

### Maximal Margin Classifier
- **In One Sentence:** For linearly separable classes, finds the separating hyperplane that maximizes the empty "slab" width (margin $M$) to the closest training points (the support vectors).
- **Formula:** $\max_{\beta_0, \boldsymbol{\beta}, M} M \quad \text{s.t. } \|\boldsymbol{\beta}\|_2 = 1,\; y_i(\beta_0 + \mathbf{x}_i^T\boldsymbol{\beta}) \ge M$
- **Why the Formula Works:** Normalizing $\|\boldsymbol{\beta}\|_2 = 1$ makes $y_i(\beta_0 + \mathbf{x}_i^T\boldsymbol{\beta})$ equal to the exact *signed perpendicular distance* from point $i$ to the boundary (positive if correctly classified), so requiring it to be $\ge M$ forces every point at least distance $M$ away on the right side.

### Support Vector Classifier (Soft Margin & Slack Variables $\epsilon_i$)
- **In One Sentence:** Relaxes perfect separation by giving points a slack budget $C$ to violate the margin or even be misclassified, trading slight bias for robustness and handling overlapping classes.
- **Formula:** $\max M \;\text{ s.t. } \|\boldsymbol{\beta}\|_2 = 1,\; y_i f(\mathbf{x}_i) \ge M(1 - \epsilon_i),\; \epsilon_i \ge 0,\; \sum_{i=1}^{n}\epsilon_i \le C$
- **Why the Formula Works:** $\epsilon_i$ measures violation in units of margin width: $\epsilon_i = 0$ is safely outside the margin (not a support vector), $0 < \epsilon_i \le 1$ is inside the margin on the right side, and $\epsilon_i > 1$ flips $1 - \epsilon_i$ negative (crossed the boundary = misclassified). A larger budget $C$ allows more violations $\implies$ wider margin (higher bias, lower variance).

### Support Vector Machine (SVM) & The Kernel Trick
- **In One Sentence:** Extends the Support Vector Classifier to nonlinear decision boundaries by replacing dot products with a similarity kernel $K(x_i, x_{i'})$, implicitly mapping data into high- or infinite-dimensional space without computing those coordinates.
- **Formula:** $f(x) = \beta_0 + \sum_{i \in \mathcal{S}} \alpha_i K(x, x_i)$
  - Linear: $\mathbf{x}_i^T\mathbf{x}_{i'}$ &nbsp;|&nbsp; Poly: $(1 + \mathbf{x}_i^T\mathbf{x}_{i'})^d$ &nbsp;|&nbsp; Radial (RBF): $\exp\!\left(-\gamma\|\mathbf{x}_i - \mathbf{x}_{i'}\|^2\right)$
- **Why the Formula Works:** The sum runs only over support vectors $\mathcal{S}$ ($\alpha_i \neq 0$), so moving non-support vectors changes nothing. In the Radial kernel, when $x$ is far from support vector $x_i$, $\|\mathbf{x} - \mathbf{x}_i\|^2$ is large and $\exp(-\gamma\cdot\text{large}) \approx 0$—giving purely local similarity that wraps smooth closed loops around clusters.

---

## 9. Dimensionality Reduction (PCA & PCR)

### Principal Components Analysis (PCA)
- **In One Sentence:** An unsupervised technique that rotates $p$ centered (and scaled) predictors into orthogonal linear combinations ordered from highest to lowest variance so you can compress or visualize high-dimensional data.
- **Formula:** $Z_m = \sum_{j=1}^{p}\phi_{jm} X_j \quad \text{maximizing } \text{Var}(Z_m) \text{ s.t. } \sum_{j=1}^{p}\phi_{jm}^2 = 1,\; Z_m \perp Z_{l<m}$
- **Why the Formula Works:** Without the unit-length constraint $\sum \phi_{jm}^2 = 1$, you could make $\text{Var}(Z_m)$ infinitely huge just by multiplying all loadings by $1{,}000$; normalizing restricts PCA to choosing pure *directions* (unique up to a $\pm$ sign flip).

### Proportion of Variance Explained (PVE) & Scree Plot
- **In One Sentence:** PVE is the fraction of the dataset's total variance captured by each principal component (all PVEs sum to $1$), plotted against component number in a Scree plot to pick the "elbow" cutoff.
- **Formula:** $\text{PVE}_m = \frac{\sum_{i=1}^{n} z_{im}^2}{\sum_{j=1}^{p}\sum_{i=1}^{n} x_{ij}^2}, \qquad \#\text{PCs}_{\max} = \min(n - 1, p)$

### Principal Components Regression (PCR)
- **In One Sentence:** Fits ordinary linear regression of $Y$ onto the first $M$ principal components (chosen via CV) rather than all $p$ raw predictors—reducing variance when high-variance $\mathbf{X}$ directions drive $Y$, though it is **not** feature selection because every PC still uses all $p$ original variables.
- **Formula:** $y_i = \theta_0 + \sum_{m=1}^{M}\theta_m z_{im} + \varepsilon_i$

---

## 10. Deep Learning

### Neural Network Hidden Layer & Nonlinear Activation
- **In One Sentence:** Each hidden neuron computes a weighted sum of inputs and passes it through a nonlinear activation function (Sigmoid or ReLU) so stacked layers can learn complex nonlinear functions instead of collapsing into one linear equation.
- **Formula:** $A_k = g\!\left(w_{k0} + \sum_{j=1}^{p} w_{kj} X_j\right), \quad \text{Sigmoid: } \frac{e^z}{1+e^z}, \quad \text{ReLU: } \max(0, z)$

### Multilayer Perceptron (MLP) Parameter Count
- **In One Sentence:** Every connection between adjacent layers adds one weight and every neuron in the receiving layer adds one bias term, quickly scaling up the total parameter count.
- **Formula:** $\text{Total Params} = \sum_{l=1}^{H+1} (L_{l-1} + 1) \cdot L_l \qquad (\text{1-hidden } p\to K\to 1\text{: } pK + 2K + 1)$
- **Why the Formula Works:** The "$+1$" inside $(L_{l-1} + 1)$ accounts for the bias/intercept feeding into each of the $L_l$ units in the next layer—forgetting that $+1$ is the single most common counting mistake.

### Early Stopping, Weight Decay & Dropout
- **In One Sentence:** Regularization tools that stop huge nonconvex neural networks from overfitting—early stopping halts gradient descent when validation error turns up, weight decay applies $L_1$/$L_2$ penalties to weights, and dropout randomly disables a fraction of hidden units during training so neurons cannot co-adapt.

### Convolutional Neural Network (CNN)
- **In One Sentence:** A specialized network for **images** that alternates *convolution layers* (sliding small learned filters to detect local patterns like edges and shapes anywhere) with *pooling layers* (downsampling to keep the strongest detections).

### Recurrent Neural Network (RNN) & LSTM
- **In One Sentence:** A specialized network for **sequential data** (text, speech, time series with lag $L$) that passes a hidden memory state from step to step, with LSTMs adding gating mechanisms to retain long-range dependencies.
