# Bookwork Reference & Abstract Concept Mental Models

A self-contained reference pairing the **complete bookwork checklist** (definitions, axioms, conditions, theorems, and short proofs) with **7 deep mental models** for reasoning through unseen, higher-order Advanced Statistics problems from first principles.

---

# Part A — Complete Bookwork & Free-Marks Checklist

Memorize these exact definitions, regularity conditions, theorems, and short proofs. Each item directly corresponds to foundational bookwork and setup marks.

## 1. Probability, Random Variables & Transformations

- **$\sigma$-algebra $\mathcal{B}$ (3 axioms):**
  1. The sample space $\mathcal{C} \in \mathcal{B}$;
  2. Complement closure: $A \in \mathcal{B} \implies A^c \in \mathcal{B}$;
  3. Countable union closure: $A_1, A_2, \dots \in \mathcal{B} \implies \bigcup_{i=1}^\infty A_i \in \mathcal{B}$.
- **De Morgan's Laws:** $(A \cap B)^c = A^c \cup B^c$ and $(A \cup B)^c = A^c \cap B^c$.
- **Conditional Probability, Law of Total Probability & Bayes' Theorem:**
  $$P(B \mid A) = \frac{P(A \cap B)}{P(A)}, \qquad P(B) = \sum_{j=1}^k P(B \mid C_j)P(C_j), \qquad P(C_i \mid B) = \frac{P(B \mid C_i)P(C_i)}{\sum_{j=1}^k P(B \mid C_j)P(C_j)}.$$
- **Independence:** Events $A$ and $B$ are independent iff $P(A \cap B) = P(A)P(B)$.
- **Existence of Expectation (Cauchy Trap):** $E(X)$ exists **only if** $\int_{-\infty}^\infty |x| f(x)\,dx < \infty$. For the Cauchy PDF $\frac{1}{\pi(1+x^2)}$, this integral diverges to $\infty$, so $E(X)$ **does not exist** despite symmetry around $0$.
- **Variance & Second Moment:** $\operatorname{Var}(X) = E[(X - \mu)^2] = E(X^2) - [E(X)]^2$; $\operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X)$.
- **1-to-1 Transformation Theorem:** For strictly monotone $Y = g(X)$ with inverse $x = g^{-1}(y)$,
  $$f_Y(y) = f_X(g^{-1}(y))\left|\frac{dx}{dy}\right|.$$
  For many-to-one transformations (such as $Y = X^2$), derive the CDF $F_Y(y) = P(g(X) \le y)$ piecewise and differentiate $f_Y(y) = F_Y'(y)$.
- **Moment Generating Function (MGF) & Uniqueness:** $M_X(t) = E(e^{tX})$ defined on an open interval $(-h, h)$ around $0$.
  - If $M_X(t) = M_Y(t)$ on $(-h, h)$, then $X$ and $Y$ have the **exact same distribution**.
  - Linear scaling: $M_{aX+b}(t) = e^{bt} M_X(at)$.
  - Sums of independent variables: $M_{\sum X_i}(t) = \prod M_{X_i}(t)$.
  - Moments: $E(X^k) = M_X^{(k)}(0)$.
- **Gamma Additivity Theorem:** If $X_1, \dots, X_n$ are independent with $X_i \sim \Gamma(\alpha_i, \beta)$ (sharing a common scale $\beta$, or common rate $\lambda = 1/\beta$), then $\sum_{i=1}^n X_i \sim \Gamma\!\left(\sum_{i=1}^n \alpha_i,\, \beta\right)$.

## 2. Convergence & Asymptotics

- **Convergence in Probability ($X_n \xrightarrow{P} X$):** For **all** $\epsilon > 0$,
  $$\lim_{n\to\infty} P(|X_n - X| \ge \epsilon) = 0 \qquad \Longleftrightarrow \qquad \lim_{n\to\infty} P(|X_n - X| < \epsilon) = 1.$$
- **Chebyshev's Inequality & MSE Criterion:**
  $$P(|W - \mu| \ge \epsilon) \le \frac{\sigma^2}{\epsilon^2}, \qquad P(|X_n - c| \ge \epsilon) \le \frac{\operatorname{Var}(X_n) + [E(X_n) - c]^2}{\epsilon^2}.$$
- **Weak Law of Large Numbers (WLLN):** For i.i.d. $X_i$ with finite mean $\mu$ and finite variance $\sigma^2$, $\bar{X}_n \xrightarrow{P} \mu$.
  - *Proof:* $P(|\bar{X}_n - \mu| \ge \epsilon) \le \dfrac{\operatorname{Var}(\bar{X}_n)}{\epsilon^2} = \dfrac{\sigma^2}{n\epsilon^2} \to 0$.
- **Convergence in Distribution ($X_n \xrightarrow{D} X$):** $\lim_{n\to\infty} F_{X_n}(x) = F_X(x)$ for **every continuity point** $x \in C(F_X)$ of $F_X$. *(Discontinuity points of $F_X$ are excluded.)*
- **Exact Relationship ($\xrightarrow{P}$ vs. $\xrightarrow{D}$):**
  - $X_n \xrightarrow{P} X \implies X_n \xrightarrow{D} X$ **always** ($\xrightarrow{D}$ is strictly weaker).
  - Converse **fails** in general *(counterexample: $X \sim N(0,1)$ and $X_n = (-1)^n X$, so $X_n \xrightarrow{D} X$ but $X_n \not\xrightarrow{P} X$)*.
  - **Exception (degenerate constant $b$):** $X_n \xrightarrow{D} b \iff X_n \xrightarrow{P} b$.
- **MGF Continuity Theorem:** If $M_{X_n}(t) \to M_X(t)$ for all $t \in (-h, h)$, then $X_n \xrightarrow{D} X$.
- **Central Limit Theorem (CLT):** For i.i.d. $X_i$ with mean $\mu$ and finite variance $\sigma^2$,
  $$Y_n = \frac{\sqrt{n}(\bar{X}_n - \mu)}{\sigma} \xrightarrow{D} N(0, 1).$$
  - *MGF Proof Sketch:* Let $m(t) = E[e^{t(X-\mu)}] = 1 + 0\cdot t + \frac{\sigma^2}{2}t^2 + o(t^2)$. Then
    $$M_{Y_n}(t) = \left[m\!\left(\frac{t}{\sigma\sqrt{n}}\right)\right]^n = \left[1 + \frac{t^2}{2n} + o(n^{-1})\right]^n \xrightarrow{n\to\infty} e^{t^2/2} = M_{N(0,1)}(t).$$
- **Continuous Mapping Theorem (CMT):** If $X_n \xrightarrow{P} c$ and $g$ is continuous at $c$, then $g(X_n) \xrightarrow{P} g(c)$ (and analogously for $\xrightarrow{D}$ when $g$ is continuous everywhere).
- **Slutsky's Theorem:** If $Z_n \xrightarrow{D} Z$ and $B_n \xrightarrow{P} b$ (constant), then $B_n Z_n \xrightarrow{D} bZ$ and $Z_n + B_n \xrightarrow{D} Z + b$.
- **Delta Method:** If $\sqrt{n}(X_n - \theta) \xrightarrow{D} N(0, \sigma^2)$ and $g'(\theta) \ne 0$, then
  $$\sqrt{n}\big(g(X_n) - g(\theta)\big) \xrightarrow{D} N\!\left(0,\, \sigma^2[g'(\theta)]^2\right).$$

## 3. Point Estimation, Fisher Information, CRLB, Efficiency & Sufficiency

- **Likelihood Function & MLE:** For a random sample, $L(\theta) = \prod_{i=1}^n f(y_i; \theta)$ (or $\prod_{i=1}^n p(k_i; \theta)$). The Maximum Likelihood Estimator $\hat{\theta} \in \Theta$ maximizes $L(\theta)$ (equivalently $\ell(\theta) = \ln L(\theta)$).
- **Method of Moments Estimator (MME):** Equate sample moments $\frac{1}{n}\sum_{i=1}^n Y_i^k$ to population moments $E(Y^k)$ and solve for $\theta$.
- **Unbiasedness:** An estimator $\hat{\theta}$ is unbiased for $\theta$ if $E_\theta(\hat{\theta}) = \theta$ for **all** $\theta \in \Theta$.
- **Consistency:** $\hat{\theta}_n$ is consistent for $\theta$ iff $\hat{\theta}_n \xrightarrow{P} \theta$, i.e., for all $\epsilon > 0$, $\lim_{n\to\infty} P(|\hat{\theta}_n - \theta| < \epsilon) = 1$.
  - *Consistency $\ne$ Asymptotic Unbiasedness:*
    - $T_n = X_1 + \frac{1}{n}$ is asymptotically unbiased ($E(T_n) \to \mu$) but **not** consistent ($\operatorname{Var}(T_n) = \sigma^2 \not\to 0$).
    - $X_n = 0$ w.p. $1 - \frac{1}{n}$ and $n$ w.p. $\frac{1}{n}$ is consistent ($X_n \xrightarrow{P} 0$) but **not** asymptotically unbiased ($E(X_n) = 1 \not\to 0$).
- **Regular Estimation Condition:** The support (set of $y$ where $f_Y(y; \theta) \ne 0$) does **not** depend on the unknown parameter $\theta$, permitting differentiation under the integral sign.
  - *Common non-regular exceptions:* $U(0, \theta)$ and $f(y; \theta) = \frac{2y}{\theta^2}I_{[0,\theta]}(y)$ — **CRLB does not apply**.
- **Fisher Information:**
  $$I(\theta) = E\!\left[\left(\frac{\partial \ln f_Y(Y; \theta)}{\partial \theta}\right)^2\right] = -E\!\left[\frac{\partial^2 \ln f_Y(Y; \theta)}{\partial \theta^2}\right], \qquad I_n(\theta) = n\,I(\theta).$$
  *(For discrete random variables, replace $f_Y$ by PMF $p_X$.)*
- **Cramér–Rao Lower Bound (CRLB) Inequality:** Under regularity, for any **unbiased** estimator $\hat{\theta}$ of $\theta$,
  $$\operatorname{Var}(\hat{\theta}) \ge \frac{1}{n\,I(\theta)}.$$
  - *Proof ($n=1$; identical with $L(\theta)$ for general $n$):*
    1. Differentiate $\int f\,dy = 1$ under the integral sign $\implies E[\partial_\theta \ln f] = 0$.
    2. Differentiate $\int \hat{\theta} f\,dy = \theta$ under the integral sign $\implies E[\hat{\theta}\,\partial_\theta \ln f] = 1$, hence $E[(\hat{\theta} - \theta)\,\partial_\theta \ln f] = 1$.
    3. Apply **Cauchy–Schwarz**:
       $$1 = \big(E[(\hat{\theta} - \theta)\,\partial_\theta \ln f]\big)^2 \le E[(\hat{\theta} - \theta)^2]\,E[(\partial_\theta \ln f)^2] = \operatorname{Var}(\hat{\theta})\,I(\theta) \implies \operatorname{Var}(\hat{\theta}) \ge \frac{1}{I(\theta)}.$$
- **Efficient Estimator (MVE) & Relative Efficiency:**
  - $\hat{\theta}$ is **efficient (minimum-variance unbiased)** iff **(1)** $E(\hat{\theta}) = \theta$ **and (2)** $\operatorname{Var}(\hat{\theta}) = \dfrac{1}{n\,I(\theta)}$.
  - Between two unbiased estimators $\hat{\theta}_1, \hat{\theta}_2$: $\hat{\theta}_1$ is more efficient if $\operatorname{Var}(\hat{\theta}_1) < \operatorname{Var}(\hat{\theta}_2)$; the relative efficiency is $\operatorname{Var}(\hat{\theta}_1)/\operatorname{Var}(\hat{\theta}_2)$.
- **Sufficient Statistic (Two Equivalent Definitions & Invariance):**
  1. *Conditional definition:* $P(X_1 = k_1, \dots, X_n = k_n \mid T = t) = b(k_1, \dots, k_n)$ does **not** depend on $\theta$.
  2. *Factorization Theorem:* $T$ is sufficient iff the likelihood factors as
     $$L(\theta) = g\big(T(\mathbf{y}),\,\theta\big)\,b(y_1, \dots, y_n)$$
     where $b(y_1, \dots, y_n)$ is **completely free of $\theta$**.
  3. *Invariance:* Any **one-to-one** function of a sufficient statistic is also sufficient (e.g., $\sum X_i \leftrightarrow \bar{X}$).

## 4. Hypothesis Testing, Type I/II Errors, Power, LRT & Normal Sampling

- **Core Definitions:**
  - **Test statistic:** Any function of the observed sample whose value determines whether to reject $H_0$.
  - **Critical region $C$:** Set of test-statistic values for which $H_0$ is rejected.
  - **Critical value:** Boundary point separating the rejection region $C$ from the acceptance region.
  - **Simple vs. composite hypothesis:** A simple hypothesis completely specifies the distribution ($\omega = \{\theta_0\}$); a composite hypothesis leaves at least one parameter free (e.g., $H_1: \mu \ne \mu_0$, or $H_0: \mu = \mu_0$ with $\sigma^2$ unknown).

### The 2×2 Decision Matrix

| Decision \ Reality | **$H_0$ is TRUE** | **$H_1$ is TRUE** |
|---|---|---|
| **Reject $H_0$** | **Type I Error** ($\alpha$) | **Correct Decision = Power** ($1 - \beta$) |
| **Fail to Reject $H_0$** | Correct Decision ($1 - \alpha$) | **Type II Error** ($\beta$) |

- **Error Probabilities & Power:**
  - **Type I Error ($\alpha$, level of significance):** $\alpha = P(\text{Reject } H_0 \mid H_0\text{ true})$.
  - **Type II Error ($\beta$):** $\beta = P(\text{Fail to reject } H_0 \mid H_1\text{ true})$.
  - **Power:** $P(\text{Reject } H_0 \mid H_1\text{ true}) = 1 - \beta$.
  - **Trade-off & improving power:** At a fixed sample size $n$, decreasing $\alpha$ increases $\beta$ (lowers power). To increase power (lower $\beta$) while holding $\alpha$ fixed, **increase the sample size $n$**. *(Power also increases as the true alternative $\mu_1$ moves farther from $\mu_0$.)*
- **Key Sample-Size Formulas:**
  - Normal 1-sided power ($\ge 1 - \beta$ at $\mu_1$, known $\sigma$):
    $$n = \left\lceil \left(\frac{\sigma(z_\alpha + z_\beta)}{\mu_1 - \mu_0}\right)^2 \right\rceil.$$
  - Worst-case proportion precision ($P(|\hat{p} - p| < \epsilon) \ge 1 - \alpha$):
    $$n = \left\lceil \left(\frac{z_{\alpha/2}}{2\epsilon}\right)^2 \right\rceil.$$
- **Likelihood Ratio Test (LRT):** For $H_0: \theta \in \omega$ vs. $H_1: \theta \in \Omega \setminus \omega$ ($\omega \subseteq \Omega$),
  $$\Lambda = \frac{\max_{\theta \in \omega} L(\theta)}{\max_{\theta \in \Omega} L(\theta)} = \frac{L(\hat{\omega})}{L(\hat{\Omega})} \in (0, 1].$$
  - *Why $\Lambda \in (0, 1]$?* Because $\omega \subseteq \Omega$, so maximizing over $\omega$ cannot exceed maximizing over $\Omega$.
  - *Interpretation & critical region:* $\Lambda \approx 1$ means data are compatible with $H_0$ (fail to reject); $\Lambda \approx 0$ means data contradict $H_0$ (**reject $H_0$**). The critical region is $C = \{\lambda : 0 < \lambda \le \lambda^*\}$, calibrated via $\alpha = P(0 < \Lambda \le \lambda^* \mid H_0\text{ true})$.
  - *Why maximize over $\Omega$ instead of $\Omega \setminus \omega$ in the denominator?*
    1. In practice, it has little effect on the test;
    2. In theory, it is far cleaner because the denominator is simply the ordinary unrestricted MLE over $\Omega$.
- **Normal Sampling Theorems:** For $Y_1, \dots, Y_n \stackrel{\text{i.i.d.}}{\sim} N(\mu, \sigma^2)$:
  1. $\bar{Y}$ and $S^2$ are **independent**;
  2. $\dfrac{(n - 1)S^2}{\sigma^2} \sim \chi^2(n - 1)$;
  3. $T_{n-1} = \dfrac{\bar{Y} - \mu}{S/\sqrt{n}} \sim t(n - 1)$.

### Reference Summary: Common LRT Pivots & Rejection Regions

| Model & Null Hypothesis | Simplified LRT $\Lambda$ | Exact Null Pivot | Level-$\alpha$ Rejection Region |
|---|---|---|---|
| $N(\mu,\sigma^2)$, $\sigma$ known: $H_0:\mu=\mu_0$ vs $\ne$ | $\exp(-Z^2/2)$ | $Z = \frac{\bar{X}-\mu_0}{\sigma/\sqrt{n}} \sim N(0,1)$ | $\|Z\| \ge z_{\alpha/2}$ |
| $N(\mu,\sigma^2)$, $\sigma$ unknown: $H_0:\mu=\mu_0$ vs $\ne$ | $(1 + T^2/(n-1))^{-n/2}$ | $T = \frac{\bar{X}-\mu_0}{S/\sqrt{n}} \sim t(n-1)$ | $\|T\| \ge t_{\alpha/2,\,n-1}$ |
| $N(\mu_0,\theta)$, $\mu_0$ known: $H_0:\theta=\theta_0$ vs $\ne$ | $(W/n)^{n/2}e^{(n-W)/2}$ | $W = \frac{\sum(X_i-\mu_0)^2}{\theta_0} \sim \chi^2(n)$ | $W \le \chi^2_{\alpha/2}(n)$ or $\ge \chi^2_{1-\alpha/2}(n)$ |
| $N(\mu,\sigma^2)$, $\mu$ unknown: $H_0:\sigma^2=\sigma_0^2$ vs $\ne$ | $(Q/n)^{n/2}e^{(n-Q)/2}$ | $Q = \frac{(n-1)S^2}{\sigma_0^2} \sim \chi^2(n-1)$ | $Q \le \chi^2_{\alpha/2}(n-1)$ or $\ge \chi^2_{1-\alpha/2}(n-1)$ |
| $\operatorname{Exp}(\lambda)$: $H_0:\lambda=\lambda_0$ vs $\ne$ | $(\lambda_0 S/n)^n e^{n-\lambda_0 S}$ | $2\lambda_0 S \sim \chi^2(2n)$ | $2\lambda_0 S \le \chi^2_{\alpha/2}(2n)$ or $\ge \chi^2_{1-\alpha/2}(2n)$ |
| 2-Sample $\operatorname{Exp}(\lambda_1),\operatorname{Exp}(\lambda_2)$: $\lambda_1=\lambda_2$ | $C_{n,m}\frac{t^n}{(1+t)^{n+m}}$ ($t=\frac{S_x}{S_y}$) | $F = \frac{S_x/n}{S_y/m} \sim F(2n,2m)$ | $F \le F_{\alpha/2}(2n,2m)$ or $\ge F_{1-\alpha/2}(2n,2m)$ |
| $f=\theta x^{\theta-1}$ on $(0,1)$: $H_0:\theta=\theta_0$ vs $\ne$ | $(\theta_0 W/n)^n e^{n-\theta_0 W}$ | $W=-\sum\ln X_i$, $2\theta_0 W \sim \chi^2(2n)$ | $2\theta_0 W \le \chi^2_{\alpha/2}(2n)$ or $\ge \chi^2_{1-\alpha/2}(2n)$ |
| $U(0,\theta)$ / $\frac{2y}{\theta^2}$ on $[0,\theta]$ | $(Y_{\max}/\theta_0)^{kn} I_{[0,\theta_0]}(Y_{\max})$ | $F_{Y_{\max}}(y) = (y/\theta_0)^{kn}$ | $Y_{\max} \le \theta_0 \alpha^{1/(kn)}$ *(or $>\theta_0$ if 2-sided)* |

---

# Part B — 7 Deep Mental Models (Solving Unseen High-Order Questions)

When facing an unfamiliar distribution or an abstract *"prove / disprove / explain why"* question, use these seven mental models to reason from first principles.

## Mental Model 1 — What Fisher Information & CRLB *Really* Are (Curvature + Cauchy–Schwarz)

- **Geometric meaning of $I(\theta) = -E[\partial_\theta^2 \ln f]$:** View the log-likelihood $\ell(\theta)$ as a hill peaking at the true parameter. Its negative second derivative $-\ell''(\theta)$ measures the **sharpness (curvature)** of the peak:
  - **Sharp, narrow peak** $\implies$ moving $\theta$ slightly sharply hurts the likelihood $\implies$ high $I(\theta)$ $\implies$ small minimum variance $\frac{1}{nI(\theta)}$.
  - **Flat, wide hill** $\implies$ many values of $\theta$ look similarly plausible $\implies$ low $I(\theta)$ $\implies$ large variance.
- **Predicting whether CRLB is attainable without grinding algebra:** Since CRLB arises from Cauchy–Schwarz on $(\hat{\theta} - \theta)$ and $\partial_\theta \ln L$, equality holds **iff** the score function factors linearly as:
  $$\frac{\partial \ln L(\theta)}{\partial \theta} = A(\theta)\big(\hat{\theta} - \theta\big)$$
  for some function $A(\theta)$ depending only on $\theta$.
  - *Check $\operatorname{Exp}(\text{scale }\theta)$:* $\ell'(\theta) = \frac{n}{\theta^2}(\bar{Y} - \theta)$ is linear in $(\bar{Y} - \theta)$ $\implies$ $\bar{Y}$ attains CRLB with variance $1/A(\theta) = \theta^2/n$.
  - *Check $\operatorname{Exp}(\text{rate }\lambda)$:* $\ell'(\lambda) = n(\frac{1}{\lambda} - \bar{Y})$ is linear in $\frac{1}{\lambda}$, **not** $\lambda$ $\implies$ **no** finite-sample unbiased estimator of $\lambda$ can attain CRLB.
- **Why non-regular models smash CRLB:** In regular models, each observation adds a constant average curvature, so variance shrinks at rate $O(1/n)$. When the support boundary *is* $\theta$, $Y_{\max}$ acts as a hard wall closing the gap to $\theta$ at rate $O(1/n)$, yielding variance $O(1/n^2)$ — beating every regular bound.

## Mental Model 2 — What Sufficiency *Really* Means (Lossless Data Compression)

- Ask: *"If I discard the raw sample $(X_1, \dots, X_n)$ and keep only $T$, have I lost any information about $\theta$?"*
- Any factor of $L(\theta)$ that never touches $\theta$ (no product, quotient, exponent, or indicator involving $\theta$) cancels out of $P(\mathbf{X} \mid T)$ and out of every likelihood ratio $L(\theta_1)/L(\theta_2)$.
- **When checking an unfamiliar PDF:**
  1. Expand every square, product, and indicator in $\prod f(x_i; \theta)$ (e.g., in $N(\theta, \theta)$, expanding $(x_i - \theta)^2/(2\theta)$ cancels $\theta$ in the cross-term, releasing $\sum x_i$ into $b(\mathbf{x})$ so $T = \sum X_i^2$ alone is sufficient).
  2. Never drop support indicators $I(x_i \le \theta)$ — they bind $x_{(n)}$ to $\theta$.
  3. Any one-to-one function of $T$ preserves identical information (e.g., $\prod X_i \leftrightarrow -\sum \ln X_i$).

## Mental Model 3 — The Convergence Ladder & How to Invent Counterexamples

$$\text{MSE } (\operatorname{Var} \to 0 \text{ and } \operatorname{Bias} \to 0) \implies \text{Convergence in Prob. } (\xrightarrow{P}) \implies \text{Convergence in Dist. } (\xrightarrow{D}).$$

- **Why $\xrightarrow{D}$ is strictly weaker than $\xrightarrow{P}$:** $\xrightarrow{D}$ only compares **marginal distribution shapes (CDFs)** — it ignores whether $X_n$ and $X$ actually lie close together on the same outcome. Flipping $X_n = (-1)^n X$ for $X \sim N(0,1)$ keeps the exact same bell curve while jumping distance $2|X|$ away on every odd step.
- **Why constant limits collapse the gap ($\xrightarrow{D} b \iff \xrightarrow{P} b$):** If a distribution concentrates entirely onto a single point $b$, almost all probability mass must sit inside $(b - \epsilon, b + \epsilon)$, which is literally the definition of $X_n \xrightarrow{P} b$.
- **Why consistency and asymptotic unbiasedness are independent:**
  - *Consistent, not asymptotically unbiased:* Place a huge value ($n$) at tiny probability ($1/n$). The spike vanishes in probability ($\xrightarrow{P} 0$), yet $n \cdot (1/n) = 1$ keeps the mean pinned at $1$.
  - *Asymptotically unbiased, not consistent:* Use an estimator that never shrinks its spread (e.g., $X_1 + 1/n$ or $nY_{\min}$ in Exponential).
- **Picking the right proof method instantly:**
  - Nonlinear function of sample averages ($S^2$, quadratic MLEs) $\implies$ **WLLN + Continuous Mapping**.
  - Order statistics or heavy-tailed Cauchy $\implies$ **Direct CDF**.
  - Disproving consistency $\implies$ negate "$\forall \epsilon$" using **one fixed $\epsilon$** to bound $P(|\hat{\theta}_n - \theta| < \epsilon) \le c < 1$ independently of $n$.

## Mental Model 4 — 3-Second Triage for Any Unseen MLE

Before taking a derivative, ask in order:
1. **Does the support depend on $\theta$?** $\implies$ **Do not differentiate.** Collapse indicators ($\prod I(y_i \le \theta) = I(\theta \ge y_{\max})$) and check monotonicity of $L(\theta)$ on its valid half-line to place the MLE at the boundary wall ($Y_{\max}$ or $Y_{\min}$).
2. **Is $\Theta$ restricted (e.g., $[0, c]$)?** $\implies$ Solve the unconstrained equation first. If the root falls outside $\Theta$, inspect the **sign of $\ell'(\theta)$** across $\Theta$; strict monotonicity pushes $\hat{\theta}$ to the nearest endpoint.
3. **Is $\ell'(\theta) = 0$ implicit (no closed form)?** $\implies$ Prove existence and uniqueness via calculus: $\ell'(\theta)$ continuous, strictly decreasing ($\ell''(\theta) < 0$), positive at $-\infty$ and negative at $+\infty$ $\implies$ Intermediate Value Theorem guarantees one unique root, and global concavity guarantees it is the maximum.

## Mental Model 5 — Geometry of Type I Error, Type II Error & Power

Picture two bell curves on one axis — the **$H_0$ curve** (at $\mu_0$) and the **$H_1$ curve** (at $\mu_1$) — sliced by one vertical decision wall $c$:
- **$\alpha$** = tail area of the **$H_0$ curve** past wall $c$.
- **$\beta$** = area of the **$H_1$ curve** on the acceptance side of wall $c$.
- **Power $= 1 - \beta$** = area of the **$H_1$ curve** past wall $c$.

Moving $c$ right shrinks $\alpha$ but grows $\beta$ (fixed-$n$ trade-off). Increasing $n$ narrows **both** curves ($\sigma/\sqrt{n}$ shrinks), pulling them apart so that $|\mu_1 - \mu_0|$ holds $z_\alpha$ standard errors from $\mu_0$ **plus** $z_\beta$ standard errors from $\mu_1$:
$$|\mu_1 - \mu_0| = (z_\alpha + z_\beta)\frac{\sigma}{\sqrt{n}}.$$

## Mental Model 6 — The Logic Behind Every LRT (Nuisance Cancellation & Curve Shape)

- **Core question:** $\Lambda = L(\hat{\omega})/L(\hat{\Omega})$ asks *"How much worse is the best $H_0$-constrained fit than the best unconstrained fit?"* Small $\Lambda$ means $H_0$ is implausible $\implies$ reject.
- **Why nuisance parameters cancel automatically:**
  - In unknown-$\sigma^2$ Normal tests, plugging $\hat{\sigma}^2 = \text{SSE}/N$ turns the Gaussian exponential into the pure constant $e^{-N/2}$ in both numerator and denominator, leaving $(\text{SSE}_\Omega / \text{SSE}_\omega)^{N/2} = (1 + T^2/\nu)^{-N/2}$.
  - In 2-sample Exponential tests, forming $F = \frac{2\lambda_0 S_x/(2n)}{2\lambda_0 S_y/(2m)} = \frac{S_x/n}{S_y/m} \sim F(2n, 2m)$ cancels the unknown common rate $\lambda_0$.
- **Choosing the rejection direction safely:** Sketch $\Lambda$ as a function of the pivot $W$:
  - **Decreasing** in $|Z|$ or $|T|$ $\implies$ reject when $|Z|$ or $|T|$ is large.
  - **Increasing** in $Y_{\max}$ $\implies$ reject when $Y_{\max}$ is small (plus $Y_{\max} > \theta_0$ whenever $\Lambda = 0$ outside $[0, \theta_0]$).
  - **Unimodal (single hump)** rising from $0$ at $0^+$ to one peak (check $(\ln h)' = 0$) and falling to $0$ at $\infty$ $\implies$ a horizontal cut $\Lambda \le \lambda^*$ slices off **both tails** ($W \le q_{\alpha/2}$ or $W \ge q_{1-\alpha/2}$).

## Mental Model 7 — Transform Bridges (Turning Unfamiliar PDFs into Known Ones)

When given an unfamiliar PDF, hunt for a one-line transform to Exponential, Uniform, or Normal:
- Parameter in the exponent on $(0, 1)$ (e.g., $\theta x^{\theta-1}$ or $(\theta + 1)y^\theta$) $\implies$ $W_i = -\ln X_i \sim \operatorname{Exp}(\theta)$ $\implies 2\theta \sum W_i \sim \chi^2(2n)$.
- Absolute value $|x|$ in the exponent (Laplace $\frac{1}{2\theta}e^{-|x|/\theta}$) $\implies |X_i| \sim \operatorname{Exp}(\text{scale }\theta)$.
- Sum of i.i.d. $\operatorname{Exp}(\lambda)$ $\implies 2\lambda \sum Y_i \sim \chi^2(2n)$; ratio of two independent sums $\implies \frac{S_x/n}{S_y/m} \sim F(2n, 2m)$.
- Any density $f(x) = g'(x)$ on $[0, 1]$ (e.g., $3x^2$) $\implies Y = F(X) \sim U(0, 1)$ (Probability Integral Transform).
