# DSC 4107 / SDSc 4107 — Financial Engineering and Analytics
## Comprehensive Revision Notes (Homework-First, Reconstructed Formulas & Plain-English Concept Guide)

> **Exam Overview (CityU Final Examination)**
> - **Format:** 2-hour closed-book exam; **heavy proportion of calculation-based questions** + conceptual MCQs.
> - **Permitted Materials:** ONLY **one A4 double-sided cheatsheet** (handwritten or printed) + **CityU-approved scientific calculator**.
> - **Mandatory Exam Rules (from HW1 & HW2):**
>   1. **Rounding:** Round all **final** numerical results to **4 significant figures** (unless told e.g. 4 d.p. or 2 d.p.). **Never round intermediate steps** — keep ≥6 decimal places or use calculator memory.
>   2. **Show Complete Work:** Always write down the complete mathematical formula setup and key intermediate calculation steps before stating the final answer.

---

# PART I: 100% TESTED CORE — HOMEWORK 1 & HOMEWORK 2 WORKED SOLUTIONS

Everything in HW1 and HW2 is directly examinable. Every question below gives the **exact problem setup, plain-English meaning of each concept, general formula, and normal scientific calculator steps** (no financial calculator required).

---

## Homework 1 — Fixed Income Valuation, Duration & Convexity

### HW1 Question 1: Bond Pricing, Compounding Frequencies, Step-up Coupons & YTM

**Problem Background & Symbol Definitions:**
- Face Value (Par Value): $F = \$1,000$ — the principal repaid at maturity.
- Time to Maturity: $N = 3\text{ years}$.
- Market Yield to Maturity (YTM): $y = 8\% = 0.08$ — the single constant annualized return required by the market (equating PV of all cash flows to today's price).
- Annualized Coupon Rate: $c$; Annual Coupon Payment: $C = c \times F$.
- Payment Frequency per year: $m$; Total periods: $n = m \times N$; Periodic discount rate: $r_p = y / m$.
- **Present Value of Annuity Factor ($\text{PVAF}(r_p, n)$):** The present value of receiving $\$1$ every period for $n$ periods, giving a fast 1-step shortcut to sum all equal coupon payments on a scientific calculator:
  $$\text{PVAF}(r_p, n) = \sum_{k=1}^{n} \frac{1}{(1 + r_p)^k} = \frac{1 - (1 + r_p)^{-n}}{r_p}$$

#### Q1-1: Fixed Annual Coupon Bond ($c = 10\%$, $m = 1$)
- **Question:** Fixed annual coupon rate $c = 10\%$ paid annually ($m = 1$). Calculate current market price $P$.
- **Parameters:** $F = \$1,000$, $c = 10\% \implies C = 0.10 \times \$1,000 = \$100/\text{year}$, $y = 8\% = 0.08$, $N = 3$.
- **Formula:**
  $$P = \sum_{t=1}^{3} \frac{C}{(1+y)^t} + \frac{F}{(1+y)^3} = \frac{100}{1.08} + \frac{100}{1.08^2} + \frac{1100}{1.08^3}$$
- **Step-by-Step Calculation:**
  - Year 1 PV: $\frac{100}{1.08} = 92.592593$ | Year 2 PV: $\frac{100}{1.1664} = 85.733882$ | Year 3 PV: $\frac{1100}{1.259712} = 873.215465$
  - Total Price: $P = 92.592593 + 85.733882 + 873.215465 = \$1,051.541940$
- **Final Answer (4 s.f.):** **$\$1,052$** *(Trades at a **premium** because coupon rate $c = 10\% > \text{YTM } y = 8\%$.)*

#### Q1-2: 3-Year Zero-Coupon Bond ($c = 0\%$)
- **Question:** Pays no coupons ($c = 0\%$, $C = 0$) and repays only $F = \$1,000$ at $N = 3$ years with $y = 8\%$. Find $P$.
- **Formula & Calculation:**
  $$P = \frac{F}{(1+y)^N} = \frac{1000}{(1.08)^3} = \frac{1000}{1.259712} = \$793.832241$$
- **Final Answer (4 s.f.):** **$\$793.8$**

#### Q1-3: Fixed Coupon Paid Quarterly ($c = 10\%$, $m = 4$)
- **Question:** Returning to Q1-1 ($F = \$1,000$, $c = 10\%$, $y = 8\%$, $N = 3$), suppose interest is paid **quarterly** ($m = 4$). Calculate $P$ and compare with Q1-1.
- **Periodic Parameters:** $C_{\text{qtr}} = \frac{0.10 \times 1000}{4} = \$25$; $r_p = \frac{0.08}{4} = 0.02\ (2\%)$; $n = 3 \times 4 = 12$.
- **Formula (PVAF Shortcut):**
  $$P = C_{\text{qtr}} \times \frac{1 - (1+r_p)^{-n}}{r_p} + F(1+r_p)^{-n} = 25 \times \frac{1 - (1.02)^{-12}}{0.02} + 1000(1.02)^{-12}$$
- **Step-by-Step Calculation:**
  1. 12-period discount factor: $(1.02)^{-12} = \frac{1}{1.26824179} = 0.78849318$
  2. Annuity Factor: $\text{PVAF}(0.02, 12) = \frac{1 - 0.78849318}{0.02} = 10.575341$
  3. Total Price: $P = 25(10.575341) + 1000(0.78849318) = 264.383531 + 788.493176 = \$1,052.876706$
- **Final Answer (4 s.f.):** **$\$1,053$** — **Higher** than Q1-1 ($\$1,052.88 > \$1,051.54$).
  - *Verbal Intuition (MCQ Hot Point):* Because this is a **premium bond** ($c > y$), receiving the excess coupon ($c - y > 0$) earlier via quarterly payments adds more present value than the higher effective annual discount rate removes from the principal. *(For a discount bond $c < y$, higher frequency lowers price; for a par bond $c = y$, price stays $\$1,000$.)*

#### Q1-4: Continuous Compounding ($r = 8\%$, Annual Coupon $c = 10\%$)
- **Question:** Using Q1-1 cash flows ($C = \$100$ at $t=1,2,3$; $F = \$1,000$ at $t=3$), discount using **continuous compounding** at $r = 8\% = 0.08$.
- **Formula (continuous discount factor is $e^{-rt}$):**
  $$P = \sum_{t=1}^{3} C\, e^{-rt} + F\, e^{-r \cdot 3} = 100 e^{-0.08} + 100 e^{-0.16} + 1100 e^{-0.24}$$
- **Step-by-Step Calculation:**
  - $100(0.92311635) + 100(0.85214379) + 1100(0.78662786) = 92.311635 + 85.214379 + 865.290647 = \$1,042.816661$
- **Final Answer (4 s.f.):** **$\$1,043$** *(Lower than Q1-1 because continuous $8\%$ has a higher Effective Annual Rate $e^{0.08} - 1 = 8.329\% > 8\%$.)*

#### Q1-5: Step-Up Coupon Bond ($c_1 = 6\%$, $c_2 = 8\%$, $c_3 = 12\%$; Discrete $y = 8\%$)
- **Cash Flows:** $CF_1 = \$60$, $CF_2 = \$80$, $CF_3 = \$120 + \$1,000 = \$1,120$.
- **Formula & Calculation:**
  $$P = \frac{60}{1.08} + \frac{80}{1.08^2} + \frac{1120}{1.08^3} = 55.555556 + 68.587106 + 889.092110 = \$1,013.234771$$
- **Final Answer (4 s.f.):** **$\$1,013$**

#### Q1-6: Solving for Yield to Maturity (YTM) Manually on a Scientific Calculator
- **Question:** 3-year bond, $F = \$1,000$, annual coupon $c = 6\%$ ($C = \$60$), market price $P_{\text{mkt}} = \$950$. Find YTM ($y$).
- **Formula Setup:** $950 = \frac{60}{1+y} + \frac{60}{(1+y)^2} + \frac{1060}{(1+y)^3}$.
- **Step 1 — Starting Guess Formula:**
  $$y_0 \approx \frac{C + (F - P_{\text{mkt}})/N}{(F + P_{\text{mkt}})/2} = \frac{60 + (1000 - 950)/3}{(1000 + 950)/2} = \frac{76.6667}{975} = 7.863\%$$
- **Step 2 — Bracket $\$950$ with Two Trial Rates ($y_1 = 7.90\%$ and $y_2 = 8.00\%$):**
  - $P(7.90\%) = \frac{60}{1.079} + \frac{60}{1.079^2} + \frac{1060}{1.079^3} = \$950.946671 > \$950$
  - $P(8.00\%) = \frac{60}{1.080} + \frac{60}{1.080^2} + \frac{1060}{1.080^3} = \$948.458060 < \$950$
- **Step 3 — Linear Interpolation:**
  $$y \approx y_1 + \frac{P(y_1) - P_{\text{mkt}}}{P(y_1) - P(y_2)}(y_2 - y_1) = 7.90\% + \frac{950.946671 - 950}{950.946671 - 948.458060}(0.10\%) = 7.93804\%$$
- **Final Answer (4 s.f.):** **$7.938\%$** *(Exact $= 7.937997\%$.)*

---

### HW1 Question 2: Macaulay Duration, Modified Duration & Approximate Modified Duration

**Problem Background & Plain-English Definitions:**
- 3-year Treasury bond: $N = 3\text{ yrs}$, $F = \$100$, $c = 6\%$ paid **semi-annually** ($m = 2 \implies n = 6$ periods, $C_{\text{semi}} = \$3$), $y = 5\% \implies r_p = y/m = 2.5\%$.
- **Macaulay Duration ($D$):** Present-value-weighted average time (in years) to recover your bond investment from its cash flows.
- **Modified Duration ($D_{\text{mod}}$):** Approximate percentage drop in bond price when market YTM increases by $1\%$ ($100\text{ bps}$) — the straight-line slope of the Price–Yield curve.

#### Q2-1: Cash Flow Valuation Table & Bond Price ($P_0$)
Formulas: $DF_k = (1 + y/m)^{-k} = (1.025)^{-k}$, $PV(CF_k) = CF_k \times DF_k$, $t_k = k / 2$.

| Period $k$ | Time $t_k$ (yrs) | Cash Flow $CF_k$ (\$) | Discount Factor $DF_k$ | $PV(CF_k)$ (\$) | $t_k \times PV(CF_k)$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 1 | 0.5 | 3 | 0.975610 | 2.926829 | 1.463415 |
| 2 | 1.0 | 3 | 0.951814 | 2.855443 | 2.855443 |
| 3 | 1.5 | 3 | 0.928599 | 2.785798 | 4.178697 |
| 4 | 2.0 | 3 | 0.905951 | 2.717852 | 5.435704 |
| 5 | 2.5 | 3 | 0.883854 | 2.651563 | 6.628907 |
| 6 | 3.0 | 103 | 0.862297 | 88.816577 | 266.449732 |
| **Total** | — | — | — | **$P_0 = 102.754063$** | **$287.011898$** |

- **PVAF Check:** $P_0 = 3 \times \frac{1 - 1.025^{-6}}{0.025} + 100(1.025)^{-6} = 16.524376 + 86.229687 = \$102.7541 \approx \mathbf{\$102.8}$.

#### Q2-2: Macaulay Duration ($D$)
$$D = \frac{1}{P_0}\sum_{k=1}^{6} t_k \cdot PV(CF_k) = \frac{287.011898}{102.754063} = 2.793193 \approx \mathbf{2.7932\text{ years}}\text{ (4 d.p.)}$$

#### Q2-3 & Q2-4: Modified Duration ($D_{\text{mod}}$) & Economic Meaning
$$D_{\text{mod}} = \frac{D}{1 + y/m} = \frac{2.793193}{1 + 0.05/2} = \frac{2.793193}{1.025} = 2.725066 \approx \mathbf{2.725}$$
- **Economic Meaning:** For every **$1\%$ ($100\text{ bps}$) rise** in market YTM, this bond's price will **fall by approximately $2.725\%$** (and vice versa if YTM falls).

#### Q2-5: Approximate Modified Duration ($\Delta y = \pm 10\text{ bps} = 0.001$)
- $P_+(5.1\%, r_+=0.0255)$: $(1.0255)^{-6} = 0.859777$, $\text{PVAF} = 5.498927 \implies P_+ = 3(5.498927) + 85.977737 = \$102.474517$.
- $P_-(4.9\%, r_-=0.0245)$: $(1.0245)^{-6} = 0.864825$, $\text{PVAF} = 5.517348 \implies P_- = 3(5.517348) + 86.482498 = \$103.034541$.
- **Formula & Calculation:**
  $$\text{Approx. ModDur} = \frac{P_- - P_+}{2 \times P_0 \times \Delta y} = \frac{103.034541 - 102.474517}{2 \times 102.754063 \times 0.001} = \frac{0.560024}{0.205508} = 2.725072 \approx \mathbf{2.725}$$
- **Comparison:** Matches exact $D_{\text{mod}}$ ($2.725066$) to 5 s.f. because $\Delta y = 10\text{ bps}$ is tiny and the centered difference cancels out second-order curvature error.

---

### HW1 Question 3: Exact & Approximate Convexity and Large Yield Shocks

**Plain-English Meaning of Convexity ($C$):** Convexity measures the **upward curvature** of the Price–Yield curve, fixing Modified Duration's straight-line error when interest rates move sharply. *(Continuing HW1 Q2: $P_0 = 102.754063$, $D_{\text{mod}} = 2.725066$, $y = 0.05$, $m = 2$.)*

#### Q3-1: Exact Convexity ($C$)
- **Formula:**
  $$C = \frac{1}{P_0 \cdot m^2 \cdot (1 + y/m)^2}\sum_{k=1}^{6} PV(CF_k) \cdot (k^2 + k)$$
- **Numerator Sum:** $2.926829(2) + 2.855443(6) + 2.785798(12) + 2.717852(20) + 2.651563(30) + 88.816577(42) = 3920.616072$.
- **Denominator:** $102.754063 \times 4 \times (1.025)^2 = 431.823953$.
- **Result:** $C = \frac{3920.616072}{431.823953} = 9.079200 \approx \mathbf{9.079}\text{ (years}^2\text{)}$.

#### Q3-2: Approximate Convexity ($\Delta y = \pm 100\text{ bps} = 0.01$)
- $P_+(6.0\%, r_+=0.03) = \$100.000000$ (coupon = YTM = $6\% \implies$ par).
- $P_-(4.0\%, r_-=0.02)$: $(1.02)^{-6} = 0.887971$, $\text{PVAF} = 5.601431 \implies P_- = 3(5.601431) + 88.797138 = \$105.601431$.
- **Formula & Calculation:**
  $$\text{Approx. } C = \frac{P_- + P_+ - 2P_0}{P_0 \cdot (\Delta y)^2} = \frac{105.601431 + 100.000000 - 2(102.754063)}{102.754063 \times (0.01)^2} = 9.080471 \approx \mathbf{9.080}$$

#### Q3-3 & Q3-4: Severe Shock ($\Delta y = +200\text{ bps} = +0.02$) & Graphical Intuition
*(Here $\Delta P = P_{\text{new}} - P_0$ is dollar price change and $\frac{\Delta P}{P}$ is percentage price change.)*
1. **Duration-Only:** $\frac{\Delta P}{P} \approx -D_{\text{mod}}\cdot \Delta y = -2.725066(0.02) = -0.0545013 = \mathbf{-5.450\%}$.
2. **Duration + Convexity:** $\frac{\Delta P}{P} \approx -D_{\text{mod}}\cdot \Delta y + \frac{1}{2}C(\Delta y)^2 = -0.0545013 + \frac{1}{2}(9.079200)(0.02)^2 = -0.0526855 = \mathbf{-5.269\%}$ *(exact repricing at $7\%$ gives $-5.273\%$)*.
- **Why Convexity Always Helps Option-Free Bondholders:** Because the true Price–Yield curve is **convex to the origin**, it lies **strictly above** the straight Duration tangent line everywhere except at $y_0$. Adding $+\frac{1}{2}C(\Delta y)^2 > 0$ means **smaller price losses** when yields rise (here $0.1816\%$ less loss) and **larger price gains** when yields fall.

---

## Homework 2 — Market Risk (VaR), RAROC & Credit Risk Modeling

### HW2 Question 1: Portfolio & Equity VaR, Risk Decomposition & Stress Testing

**Problem Setup & Plain-English Concept Meaning:**
- Fixed Debt $L = \$3{,}000{,}000$; Stock A ($20{,}000 \times \$85 = \$1.7\text{M}$, $\sigma_A = 1.5\%$); Stock B ($40{,}000 \times \$60 = \$2.4\text{M}$, $\sigma_B = 2.0\%$); $\mu_A=\mu_B=0$; $\rho_{AB} = 0.40$; $99\%$ confidence ($z_{0.99} = 2.326348$); $T = 10\text{ days}$.
- **Value-at-Risk (VaR):** The worst dollar loss a portfolio will not exceed over $T$ days at a chosen confidence level (e.g., 99%).
- **Marginal VaR ($\Delta VaR_i$):** How much total portfolio VaR increases if you add $\$1$ (or 1 unit of weight) to asset $i$ — tells you which asset to sell to cut risk fastest.
- **Component VaR ($CVaR_i$):** Each asset's exact dollar share of total portfolio VaR (after diversification), summing exactly to total VaR.

#### Q1-1 to Q1-4: Assets, Equity, $\sigma_p$, 99% 10-Day VaR & Collateral Trigger
- $V_{\text{Asset}} = \$1.7\text{M} + \$2.4\text{M} = \mathbf{\$4{,}100{,}000}$; $V_{\text{Equity}} = \$4.1\text{M} - \$3.0\text{M} = \mathbf{\$1{,}100{,}000}$; $w_A = 0.414634$, $w_B = 0.585366$.
- **Daily Portfolio Volatility:**
  $$\sigma_p = \sqrt{w_A^2\sigma_A^2 + w_B^2\sigma_B^2 + 2w_Aw_B\rho_{AB}\sigma_A\sigma_B} = \sqrt{0.000233994} = 0.0152969 = \mathbf{1.530\%}$$
- **99% 10-Day Equity VaR** ($\text{VaR}_{\text{Equity}} = \text{VaR}_{\text{Asset}}$ since $L$ is fixed):
  $$\text{VaR}_{10\text{d},99\%} = V_{\text{Asset}}\cdot z_{0.99}\cdot \sigma_p\cdot \sqrt{10} = 4{,}100{,}000(2.326348)(0.0152969)(3.162278) = \$461{,}383 \approx \mathbf{\$461{,}400}$$
  *(With rounded $z=2.33$: $\$462{,}100$.)*
- **Collateral Trigger:** $20\% \times \$1.1\text{M} = \$220{,}000$. Since $\$461{,}383 > \$220{,}000$ ($41.94\%$ of Equity), **YES, triggered**.

#### Q1-5 to Q1-7: Marginal VaR, Component VaR & Trade Recommendation
- $\text{Cov}(r_A, r_p) = w_A\sigma_A^2 + w_B\rho_{AB}\sigma_A\sigma_B = 0.000163537$; $\text{Cov}(r_B, r_p) = w_B\sigma_B^2 + w_A\rho_{AB}\sigma_A\sigma_B = 0.000283902$.
- **Two Equivalent Marginal VaR Conventions:**
  1. **Per-\$1 Marginal VaR:** $\Delta VaR_i^{(\$)} = \frac{VaR_p}{V_{\text{Asset}}\sigma_p^2}\text{Cov}(r_i, r_p) \implies \Delta VaR_A^{(\$)} = \mathbf{0.07865}$, $\Delta VaR_B^{(\$)} = \mathbf{0.1365}$.
  2. **Fractional-Weight Marginal VaR (HW2 literal formula):** $\Delta VaR_i^{(w)} = \frac{VaR_p}{\sigma_p^2}\text{Cov}(r_i, r_p) \implies \Delta VaR_A^{(w)} = \mathbf{\$322{,}500}$, $\Delta VaR_B^{(w)} = \mathbf{\$559{,}800}$.
- **Component VaR (Identical under both!):** $CVaR_i = V_i\cdot\Delta VaR_i^{(\$)} = w_i\cdot\Delta VaR_i^{(w)}$.
  - $CVaR_A = \$133{,}701 \approx \mathbf{\$133{,}700}$ ($28.98\%$); $CVaR_B = \$327{,}682 \approx \mathbf{\$327{,}700}$ ($71.02\%$). **Sum $= \$461{,}383 = VaR_p$.** $\checkmark$
- **Trade (Sell $\$150{,}000$):** Sell **Stock B** (higher $\Delta VaR_B^{(\$)} = 0.1365 > 0.07865$), cutting VaR by $\approx \$150{,}000 \times 0.136534 = \mathbf{\$20{,}480}$ (vs $\$11{,}797$ for A).

#### Q1-8 to Q1-10: Stress Test ($\rho_{AB}=0.90, \sigma_A=4\%$) & Survival Risk Critique
- $\sigma_{p,\text{stress}} = \sqrt{0.000761642} = 2.760\% \implies \text{VaR}_{\text{stress}} = 4{,}100{,}000(2.326348)(0.027598)\sqrt{10} = \mathbf{\$832{,}400}$.
- **Technical Insolvency ($\text{Equity} < 0 \iff R_{10\text{d}} < -1.1/4.1 = -26.83\%$):**
  - $\sigma_{10\text{d,stress}} = 2.7598\%\sqrt{10} = 8.727\% \implies z = \frac{-0.268293}{0.087272} = -3.0742 \implies \Pr(\text{Insolv}) = \Phi(-3.0742) = \mathbf{0.1055\%}$.
- **Why Historical VaR Fails True Survival Risk:** (1) Blind to loss severity beyond the VaR threshold (not Expected Shortfall); (2) Real crisis losses are **right-skewed & fat-tailed**; (3) Correlations jump toward $1$ and volatilities surge in crises; (4) Backward-looking & window effect; (5) Ignores fire-sale liquidity losses.

---

### HW2 Question 2: RAROC Admission Assessment & Sensitivity Analysis

**Problem Setup & Plain-English Concept Meaning:**
- $EAD = \$60\text{M}$, $\text{Dur} = 4.0\text{ yrs}$, $r_{\text{lend}} = 7.40\%$, $\text{Fee} = 0.60\%$, $\text{FTP} = 5.50\%$, $\text{OPEX} = 0.20\%$, $PD = 1.10\%$, $LGD = 50\%$, $\Delta R = 2.4\%$ (99.9%), $T = 22\%$, Hurdle $h = 15\%$.
- **Expected Loss ($EL = PD \times LGD \times EAD$):** The *average* annual credit loss already expected and priced into the loan spread.
- **Capital at Risk / Economic Capital:** The equity cushion a bank must hold to absorb *unexpected* extreme losses.
- **RAROC:** One-year net loan profit per dollar of Economic Capital at risk; approve only if $\text{RAROC} \ge$ hurdle rate (e.g., ROE).

> **EXAM TRAP (HW2 vs Lecture 4 Eq. 4.17):** HW2 defines $\text{CaR} = EAD \times \text{Duration} \times \Delta R$ (no $1+R$), whereas Lecture 4 Ex. 4.5 uses $L_\alpha = D \times \frac{\text{Duration}}{1+R} \times \Delta m_\alpha$. Check exam wording carefully!

- **Q2-1 (Current RAROC):**
  - $EL = 0.011 \times 0.50 \times \$60\text{M} = \$330{,}000$; Gross Income $= (7.40\% - 5.50\% + 0.60\% - 0.20\%)\times \$60\text{M} = \$1{,}380{,}000$.
  - Pre-tax Income $= \$1{,}050{,}000$; After-tax Net Income $= \$1{,}050{,}000(1 - 0.22) = \mathbf{\$819{,}000}$.
  - $\text{CaR} = \$60\text{M} \times 4.0 \times 0.024 = \mathbf{\$5{,}760{,}000} \implies \text{RAROC} = \frac{\$819{,}000}{\$5{,}760{,}000} = \mathbf{14.22\%} < 15\% \implies$ **REJECT**.
- **Q2-2 (Max LGD for 15% RAROC):** $\text{NI}_{\text{req}} = 0.15(\$5.76\text{M}) = \$864{,}000 \implies \text{PreTax}_{\text{req}} = \$864{,}000/0.78 = \$1{,}107{,}692 \implies EL_{\max} = \$1{,}380{,}000 - \$1{,}107{,}692 = \$272{,}308 \implies LGD_{\max} = \frac{272{,}308}{0.011 \times 60\text{M}} = \mathbf{41.26\%}$.
- **Q2-3 (Max Duration for 15% RAROC):** $\text{CaR}_{\max} = \$819{,}000 / 0.15 = \$5{,}460{,}000 \implies \text{Dur}_{\max} = \frac{5{,}460{,}000}{60\text{M} \times 0.024} = \mathbf{3.792\text{ years}}$.
- **Q2-4 (Min Pre-Tax Warrant Income):** $\Delta \text{Inc}_{\text{pre-tax}} = \frac{\$864{,}000 - \$819{,}000}{1 - 0.22} = \frac{\$45{,}000}{0.78} = \$57{,}692.31 \approx \mathbf{\$57{,}690}$.

---

### HW2 Question 3: Risk-Neutral PD Extraction, Transition Matrix & Multi-State Pricing

**Problem Setup & Plain-English Concept Meaning:**
- 3-yr BBB bond, $F = \$100$, coupon $C = \$6.50$, Recovery Rate $R = 40\%$, annual compounding. Spot yields: UST $(2.20\%, 2.80\%, 3.40\%)$, A $(3.00\%, 3.80\%, 4.50\%)$, BBB $(3.90\%, 5.10\%, 6.00\%)$, BB $(5.80\%, 7.10\%, 7.90\%)$, B $(8.30\%, 9.80\%, 11.20\%)$.
- **Cumulative PD $cp(t)$ vs. Marginal PD $p(s,t)$:** Cumulative PD is the total probability of defaulting *at any time up to $t$*; Marginal PD is the *conditional* probability of defaulting during $(s,t]$ **given survival past $s$**.
- **Forward Rate ($f_{1,t}$):** The no-arbitrage interest rate implied by today's spot curve for a future period starting at Year 1 and ending at Year $t$, used to discount remaining bond cash flows at Year 1.

- **Q3-1 (Risk-Neutral Cumulative PDs):** From $[1-cp(N)]\cdot 1 + cp(N)\cdot R = \left(\frac{1+S_{rf,N}}{1+S_{BBB,N}}\right)^N$:
  $$cp(N) = \frac{1 - \left(\frac{1+S_{rf,N}}{1+S_{BBB,N}}\right)^N}{1 - R} \implies cp(1) = \frac{1 - \frac{1.022}{1.039}}{0.60} = \mathbf{2.727\%}, \qquad cp(2) = \frac{1 - \left(\frac{1.028}{1.051}\right)^2}{0.60} = \mathbf{7.215\%}$$
- **Q3-2 (Year-2 Marginal PD):** $p(1,2) = \frac{cp(2) - cp(1)}{1 - cp(1)} = \frac{0.072148 - 0.027270}{1 - 0.027270} = \mathbf{4.614\%}$.
- **Q3-3 (Transition Row Completion):** $\Pr(\text{BBB} \to D) = \mathbf{2.73\%}$ (2 d.p.) $\implies \Pr(\text{BBB} \to \text{BBB}) = 100\% - (5.80 + 7.10 + 1.70 + 2.73)\% = \mathbf{82.67\%}$.
- **Q3-4 & Q3-5 (Forward Rates & Year-1 Ex-Coupon Bond Prices):**
  $f_{1,2} = \frac{(1+S_2)^2}{1+S_1}-1$, $f_{1,3} = \sqrt{\frac{(1+S_3)^3}{1+S_1}}-1$, $P_{T=1} = \frac{6.50}{1+f_{1,2}} + \frac{106.50}{(1+f_{1,3})^2}$.

| Year-1 State | $f_{1,2}$ | $f_{1,3}$ | Year-1 Bond Price $P_{T=1}$ (exact) | Final (4 s.f.) |
| :---: | :---: | :---: | :---: | :---: |
| **A** | $4.606\%$ | $5.258\%$ | $\$102.3391$ | **$\$102.3$** |
| **BBB** | $6.314\%$ | $7.066\%$ | $\$99.0208$ | **$\$99.02$** |
| **BB** | $8.416\%$ | $8.966\%$ | $\$95.6910$ | **$\$95.69$** |
| **B** | $11.32\%$ | $12.68\%$ | $\$89.7200$ | **$\$89.72$** |
| **Default (D)** | — | — | $R \times F = 40\% \times \$100 = \$40.00$ | **$\$40.00$** |

- **Q3-6 & Q3-7 ($\mathbb{P}$ vs $\mathbb{Q}$ Measure Critique):**
  - **$\mathbb{P}$ (Real-World / Physical)** reflects true historical default frequencies and must be used for **risk management** (EL, Credit VaR, Economic Capital).
  - **$\mathbb{Q}$ (Risk-Neutral)** is backed out of market bond spreads and embeds **risk aversion (systematic default clustering) + liquidity premiums**, so it is strictly for **no-arbitrage pricing**.
  - Mixing $\mathbb{Q}$-PD into a $\mathbb{P}$-matrix breaks probabilistic consistency, and because $PD^{\mathbb{Q}} \gg PD^{\mathbb{P}}$, credit risk (EL / VaR) is **overestimated**.

---

# PART II: RECONSTRUCTED LECTURE NOTES (CONCEPTS, PLAIN-ENGLISH MEANINGS & RESTORED FORMULAS)

*(Every dropped slide formula is reconstructed, verified against the slide examples, and paired with a clear verbal explanation for MCQ prep.)*

---

## Module 1: Financial Institutions & Risks of FIs

### 1.1 Market Structure & Role of FIs
- **Sell Side** *(service providers)*: Brokers (match buyers & sellers), Dealers (market makers quoting bid/ask), Investment banks (IPOs, M&A advisory, research).
- **Buy Side** *(asset buyers)*: Mutual funds, Pension funds, Insurance companies, Corporations, University endowments, Hedge funds.
- **Middle Side** *(central banks & regulators)*: Fed, HKMA, PBoC, BoE, ECB, BoJ; HK SFC, CSRC, US SEC, UK FSA/FCA.
- *Slide MCQ Trivia:* Government bonds are issued by the **Treasury** (e.g. **UK HM Treasury**), NOT the Fed, SEC, or HKEX. **HSBC** acts as Commercial bank + Broker + Dealer + Asset Manager (**All**).
- **Broker vs. Asset Transformer:** A *Broker* acts strictly as an agent matching investors and corporations; an *Asset Transformer* buys risky/illiquid corporate **primary securities** and issues safer, liquid **secondary securities** (e.g., bank deposits, ETFs) to investors.
- **Frictions Reduced by FIs:** Information cost (delegated monitor & information producer), Liquidity & price risk (diversification), Transaction cost (bulk buying), Maturity mismatch risk.
- **Special Services:** Monetary policy transmission (Fed Funds Rate via Open Market Operations), Credit allocation (GSE mortgages), Intergenerational wealth transfer (life insurance/pensions), Payment clearing, Denomination intermediation (mutual funds).
- **Net Regulatory Burden:** The private cost of regulations imposed on FIs (e.g., lost profitable loans under a 10% single-borrower cap) minus the private benefit (safer banking system):
  $$\text{Net Regulatory Burden} = \text{Private Cost of Regulations} - \text{Private Benefit to FIs}$$
- **Why Manage Risk & ALM:** Societal stability (avoiding Lehman/AIG collapses) + Shareholder value (lower taxes, better market access, lower **bankruptcy costs** like fire-sales & legal fees). **Asset-Liability Management (ALM)** minimizes A&L mismatch risk to maintain a comfortable surplus ($A > L$).

### 1.2 Risks Faced by Financial Institutions
1. **Interest Rate Risk (Maturity / Duration Mismatch):**
   - **Refinancing Risk** ($\text{Asset Mat} > \text{Liab Mat}$): Short-term funding costs may rise above fixed asset yields when rolled over. *(Ex 1.1: 1-yr loan @ 9% funds 2-yr bond @ 10% $\implies$ Yr1 $+\$1\text{M}$, Yr2 $(10\%-r)100\text{M} \implies$ 2-yr loss if $r > 11\%$.)*
   - **Reinvestment Risk** ($\text{Liab Mat} > \text{Asset Mat}$): Maturing short-term assets may reinvest below fixed funding costs. *(Ex 1.2: 2-yr loan @ 9% funds 1-yr bond @ 10% $\implies$ Yr1 $+\$1\text{M}$, Yr2 $(c-9\%)100\text{M} \implies$ 2-yr loss if $c < 8\%$.)*
   - *Tradeoff:* Perfect duration matching eliminates IR risk but conflicts with the FI's core role as an **asset transformer**.
2. **Market (Trading) Risk:** Value swings in trading positions from interest rates, FX, or equities. **Banking Book** = illiquid long-term investments; **Trading Book** = liquid actively traded instruments/derivatives.
3. **Credit Risk:** Promised cash flows not paid in full — **Firm-specific** (borrower project risk, diversifiable), **Contagion** (domino defaults to suppliers/peers, partly diversifiable), **Systematic** (economy-wide recession, **cannot** be diversified away).
4. **Off-Balance-Sheet (OBS) Risk:** Contingent contracts (futures, loan commitments) kept off the balance sheet until a trigger event occurs — often used to reduce regulatory "taxes".
5. **Foreign Exchange (FX) Risk:** Foreign currency depreciation cuts domestic return. Effective hedging requires matching **both amount and duration** of foreign A&L.
6. **Country / Sovereign Risk:** Foreign government restrictions blocking repayments (e.g., Greece 2010).
7. **Technology vs. Operational Risk:** *Tech risk* = tech investments fail to deliver expected cost savings; *Operational risk* = existing systems/back-office malfunction (e.g., HSBC lost data disc).
8. **Liquidity Risk:** Sudden surge in withdrawals forcing **fire-sale** asset liquidation at depressed prices (Lehman).
9. **Insolvency Risk:** Insufficient capital to offset a sudden asset drop (ultimate consequence of other risks).
10. **Interaction of Risks (MCQ Hot Rule):** If two risks are **positively correlated** (e.g., higher interest rates $\uparrow$ credit defaults), summing individual effects **underestimates** combined risk (negatively correlated $\implies$ overestimates).

---

## Module 2: Money & Markets + Supplementary Bond Derivations

### 2.1 Compounding, Discounting, Spreads & Supplementary Calculus
- **Simple:** $FV = P(1+nr)$ | **Compound ($n$/yr, $m$ yrs):** $FV = P(1+r/n)^{nm}$ | **Continuous:** $FV = Pe^{rm}$, $PV = FVe^{-rm}$.
- **Effective Annual Rate (EAR):** The true annual growth rate after intra-year compounding, used to compare different compounding frequencies:
  $$r_{\text{eff}} = \left(1 + \frac{r}{n}\right)^n - 1 \quad (\text{cont: } e^r - 1) \qquad [\text{Ex: } 10\%\text{ monthly} \implies 10.47\%]$$
- **Discount Curve ($\{R_i\}$):** Maturity-specific zero-coupon rates discounting each cash flow individually: $PV = \sum_{i=1}^{n} \frac{CF_i}{(1 + R_i/m)^{m\cdot t_i}}$.
- **Nominal Yield Spread ($\text{YTM}_{\text{corp}} - \text{YTM}_{\text{UST}}$):** Measures credit/liquidity premium, but has **2 major weaknesses**: (1) ignores the **term structure** & differing intermediate cash flows; (2) ignores **embedded optionality**.
- **Option-Adjusted Spread (OAS):** The pure credit/liquidity spread remaining *after* stripping out the value of embedded call/put options.
- **Supplementary Calculus Links (Unit Notional $F = 1$):**
  $$MD(R) = -\frac{1}{P(R)}\frac{dP(R)}{dR} = \frac{D(R)}{1+R/m}, \qquad CX(R) = \frac{1}{P(R)}\frac{d^2P(R)}{dR^2} = \frac{1}{P(R)(1+R/m)^2}\sum_{i=1}^{n} PV(CF_i)\, t_i\!\left(t_i + \frac{1}{m}\right)$$
  $$\text{Cash-flow level link (Supp Eq. 13): } CX_i(R) = MD_i(R)\cdot\frac{t_i + 1/m}{1 + R/m}$$

### 2.2 Cash Securities & Benchmark Interest Rates *(MCQ High-Yield)*
- **US Treasuries ("Cash"):** Issued by US Dept. of Treasury, AAA (S&P/Moody's/Fitch), top global collateral, underwritten by **22 Primary Dealers**. The **10-yr UST yield** is *THE* benchmark.
  - **T-bills:** $<1\text{ yr}$ zero-coupon | **T-notes:** $2\text{--}10\text{ yrs}$ semi-annual | **T-bonds:** $20\text{--}30\text{ yrs}$ semi-annual | **TIPS:** 5, 10, 30 yrs inflation-protected | **FRN:** 2-yr indexed to 13-wk T-bill auction high rate. *On-the-run* = newest/most liquid vs *Off-the-run* = older/less liquid.
- **US Agencies (MTNs):** GSEs (Fannie Mae, Freddie Mac, 12 FHLBanks, Farm Credit). **Bullets** (no early redemption) vs **Callables** (embedded call/put option e.g. `5yNC1y`; higher yield $\to$ OAS).

| Benchmark | Secured? | Polled vs Transacted | Plain-English Meaning & Key Derivatives |
| :--- | :---: | :---: | :--- |
| **ICE LIBOR** | Unsecured | Polled (11–18 banks; 5 ccys × 7 tenors = 35 rates) | Unsecured interbank rate = **risk-free + bank credit risk**. **Eurodollar Futures (CME):** 3M LIBOR, $\$1\text{M}$, `act/360`, **$\$25/\text{bp}$**. **FRA:** OTC 1-period swap (`act/360`). **LIBOR Swap:** Fixed semi-annual `30/360`; Float qtrly `act/360`. **Tenor Basis Swap:** 6M LIBOR trades at positive spread over 3M (higher counterparty exposure). |
| **Effective Fed Funds (FF)** | Unsecured (Fed-backed) | Transaction-based (wtd avg O/N reserves) | **True risk-free rate** endorsed by Fed (banks/GSEs only). **FF Futures (CME):** $\$5\text{M}$, 36 monthly. **OIS:** Fix vs 3M avg daily FF, qtrly `act/360` both legs (Global: EONIA, SONIA, SARON, Mutan). **LIBOR–OIS Spread** = interbank credit stress barometer. |
| **GCF-Repo** | **Secured** (collateral) | Transaction-based (DTCC O/N repo) | **Secured** risk-free rate backed by on-the-run UST, Agency Notes, Agency MBS; broader market access than FF. **GCF-Repo Futures** (NYSE Liffe). |

- **Fed's 3 Monetary Policy Tools:** Open Market Operations (**FOMC**); Discount Rate & Reserve Requirements (**Board of Governors**).

---

## Module 3: Market Risk & Value-at-Risk (VaR)

### 3.1 Statistics, Percentiles & Monte Carlo
- **Empirical Percentiles (S1, S2, S3):** Three rules for estimating the $p$-th quantile from a finite sorted sample $x_1 < \dots < x_n$ when the true distribution is unknown (all converge for large $n$):
  - **S1:** $\xi_p = x_{\lceil np \rceil}$ ($x_{np}$ if $np$ integer) | **S2:** $r = p(n+1) = k+d \implies x_k + d(x_{k+1}-x_k)$ | **S3 (Excel):** $l = p(n-1)+1 = k+d \implies x_k + d(x_{k+1}-x_k)$. *(Ex 3.3: $n=10, p=0.1 \implies -1000, -980, -820$.)*
- **Covariance vs. Correlation:** Covariance measures the *direction* of linear co-movement in raw units ($\text{Cov}(X,Y) = E(XY) - E(X)E(Y)$); Correlation standardizes it to $[-1,1]$ ($\rho = \text{Cov}/(\sigma_X\sigma_Y)$).
  - **MCQ Trap:** Independent $\implies$ Uncorrelated, **but Uncorrelated $\not\Rightarrow$ Independent!** *(Ex 3.5: $X_1\in\{-1,0,1\}$ symmetric, $X_2 = X_1^2 \implies \text{Cov}=0$, yet dependent!)*
  - **Linear Variance:** $\text{Var}(\sum a_i X_i) = \sum a_i^2\text{Var}(X_i) + 2\sum_{i<j} a_i a_j \text{Cov}(X_i, X_j)$. **Unbiased Sample Cov:** divide by $n - 1$.
- **Monte Carlo Generation:**
  - **Inverse Transform Theorem:** Turns a plain uniform draw $U \sim U(0,1)$ into any target distribution via its inverse CDF $X = F^{-1}(U)$.
  - **Cholesky 2D Normal Formula:** Combines independent $z_1, z_2 \sim \mathcal{N}(0,1)$ so simulated returns have exact correlation $\rho$:
    $$x_1 = \mu_1 + \sigma_1 z_1, \qquad x_2 = \mu_2 + \sigma_2\!\left(\rho z_1 + \sqrt{1 - \rho^2}\, z_2\right)$$

### 3.2 VaR Definition & The Three Methodologies
- **VaR & DEAR:** Maximum loss not exceeded over $N$ days at $X\%$ confidence ($\Pr(L_N \le \text{VaR}) = X\%$); **DEAR** = 1-day VaR ($\text{DEAR} = Q\cdot \text{DEAR}_U$).
- **Square-Root-of-Time Rule ($\text{VaR}_N = \text{DEAR}\sqrt{N}$):** Valid **only** for i.i.d. normal daily losses with **zero mean**. *(Non-zero means: $\text{VaR}_N = \sum \mu_i + z_X\sqrt{\sum \sigma_i^2}$.)*
- **Method 1 — RiskMetrics (Parametric):** Linear risk-factor model ($\Delta Q \approx \sum \frac{\partial Q}{\partial y_i}\Delta y_i$) + symmetric normal covariance matrix:
  $$\sigma_L = \sqrt{\sum \sigma_i^2 + 2\sum_{i<j}\rho_{ij}\sigma_i\sigma_j}, \qquad \text{DEAR}_p = z_X \sigma_L = \sqrt{\sum \text{DEAR}_i^2 + 2\sum_{i<j}\rho_{ij}\text{DEAR}_i\text{DEAR}_j}$$
  - *Sensitivities (Ex 3.9):* Bond $-P\cdot MD\cdot \Delta y_1$; FX $N_{\text{FX}}\Delta y_2$; Equity $N_S\Delta y_3$.
  - *Weakness:* Assumes linearity and symmetric normal losses — misses **right-skewed fat crisis tails** and non-linear options.
- **Method 2 — Historical Simulation:** Replays past daily percentage moves onto today's portfolio ($v_{\text{tom},i} = v_N\frac{v_i}{v_{i-1}}$ for $i=1..N$, typically 500 scenarios) with no distribution assumption.
  - *Weaknesses:* Backward-looking; small $N=500 \to$ wide CI; **window effect** (VaR plunges abruptly the day an old crisis falls out of the window).
- **Method 3 — Monte Carlo Simulation:** Synthesizes ~10,000 joint scenarios and fully revalues the portfolio each draw. Handles non-linearity, but **computationally slow**.

### 3.3 BIS Standardized Regulatory Approach (Market Risk Capital)
1. **Fixed Income:** **Specific risk** (issuer credit/liquidity downgrade: UST $=0\%$, junk $=8\%$) $+$ **General market risk** (parallel rate shock: $\text{Weight} = MD \times E(\Delta R)$) $+$ **Vertical disallowance** (same maturity bucket, different issuers: $\text{Disallow}\% \times \min(|L|,|S|)$) $+$ **Horizontal disallowance** (different maturity buckets / imperfect yield-curve correlation, within & between zones) $+$ Net residual.
2. **Foreign Exchange:** $\text{Cap}_{\text{FX}} = 8\% \times \max\!\left(\left|\sum \text{Long FX}\right|,\; \left|\sum \text{Short FX}\right|\right)$ *(Ex 3.11: $8\% \times 300\text{M} = \$24\text{M}$)*.
3. **Equities:** $\text{Cap}_{\text{Eq}} = 4\% \times \underbrace{\left(\sum |L_i| + \sum |S_i|\right)}_{\text{Gross (Unsystematic)}} + 8\% \times \underbrace{\left|\sum L_i - \sum S_i\right|}_{\text{Net (Systematic)}}$.

---

## Module 4: Credit Risk – Single Name

### 4.1 Components & Return on a Loan
- **Default Risk vs. Spread Risk:** *Default risk* = borrower fails to pay contractual obligations; *Spread risk* = bond market value falls from credit rating downgrade without actual default.
- **Compensating Balance ($b$) & Reserve Requirement ($RR$):** Cash the borrower must keep deposited at the bank ($b$) lowers the bank's net cash lent ($D^* = D[1 - b(1-RR)]$) and boosts return $k$; central bank reserve requirement ($RR$) locks up an idle share of that deposit, slightly lowering $k$:
  $$k = \frac{of + (BR + m)}{1 - b(1 - RR)}, \qquad E(r) = q(1 + k) + (1 - q)R - 1$$
  *(Ex 3.1: $BR+m=14\%, of=0.125\%, b=10\%, RR=10\% \implies k = 15.52\%$. Removing $b \downarrow k$; eliminating $RR \uparrow k$.)*
- **Credit Rationing (Tradeoff):** Banks cannot raise $k$ (higher rates/fees) and survival probability $q$ simultaneously — excessive interest pushes borrowers into default. Improve $q$ via **screening & credit rationing**.

### 4.2 Default Risk Models (Qualitative & Quantitative I–V)
- **Qualitative (Expert System):** Subjective judgment using **Borrower-specific** (Reputation, Leverage, Earnings volatility, Collateral) and **Market-specific** (Business cycle, Interest rate level) factors.
- **Model I — Altman's Z-Score (1968):** Weighted score of 5 accounting ratios predicting bankruptcy:
  $$Z = 1.2 X_1 + 1.4 X_2 + 3.3 X_3 + 0.6 X_4 + 1.0 X_5$$
  - $X_1=\text{WC/TA}, X_2=\text{RE/TA}, X_3=\text{EBIT/TA}, X_4=\text{MV Equity/BV LT Debt}, X_5=\text{Sales/TA}$.
  - **Zones:** $Z > 2.99$ (Low risk) | $1.81 \le Z \le 2.99$ (Grey/Indeterminate) | $Z < 1.81$ (High default risk $\to$ Reject). *(Ex 4.2: $Z = 1.64 < 1.81 \implies$ reject.)*
  - *Weaknesses:* Binary (ignores payment delays); non-stationary weights; ignores macro business cycle.
- **Model II — Logit Model:** Maps credit score $DS$ into a smooth probability of default strictly inside $(0,1)$, with constant $c$ fitted by **Maximum Likelihood Estimation (MLE)**:
  $$P_c = \frac{1}{1 + e^{DS + c}} \qquad (DS\to +\infty \implies P_c\to 0;\; DS\to -\infty \implies P_c\to 1)$$
  *(Ex 4.3: $DS = 1.64, c = -3 \implies P_c = 79.58\%$.)*
- **Model III — Mortality Rate Model ($\text{MMR}_i$):** Estimates marginal PDs from historical cohort default records:
  $$\text{MMR}_i = \frac{\text{Total \$ value of bonds of rating } X \text{ defaulting in Year } i}{\text{Total \$ value of bonds of rating } X \text{ surviving at start of Year } i} = p(i-1, i)$$
  - *Weaknesses:* Backward-looking; sensitive to sample period.
- **Model IV — Current Market Information (Risk-Neutral PD, Eq. 4.14):** Infers default probabilities directly from corporate vs. Treasury zero-coupon prices/yields:
  $$cp(N) = 1 - \frac{B_d(0,N)}{B(0,N)} = 1 - \left(\frac{1+y}{1+y_d}\right)^N \ \text{(for } R=0\text{)}, \qquad cp(N) = \frac{1 - \left(\frac{1+y}{1+y_d}\right)^N}{1 - R} \ \text{(for } R>0\text{)}$$
  *(Ex 4.4: $cp(1)=5.005\%, cp(2)=11.51\%, p(1,2)=6.846\%$.)*
- **Model V — RAROC Model (Bankers Trust, 1-year horizon):**
  $$\text{RAROC} = \frac{\text{One-Year Net Loan Income}}{\text{Economic Capital (Capital at Risk)}} \ge \text{Hurdle Rate (ROE)}$$
  - *Lecture Eq. (4.15–4.17):* $\text{NI} = D(r_A - r_D) + F - OC - EL$; $\text{EC} = L_\alpha - EL$ where $L_\alpha = D\cdot\frac{\text{Duration}}{1+R}\cdot\Delta m_\alpha$. Bank targeting **AA rating** (1-yr PD $0.02\%$) uses $\alpha = \mathbf{99.98\%}$. *(Ex 4.5: $L_{99} = 1\text{M}\times\frac{2.7}{1.10}\times 1.1\% = \$27{,}000$; $\text{RAROC} = \$3{,}000/\$27{,}000 = 11.11\%$.)*

---

# PART III: RAPID-FIRE ONE-SENTENCE GLOSSARY (MCQ HOT CHOICES)

| Term | One-Sentence Verbal Meaning (MCQ Cue) |
| :--- | :--- |
| **Asset Transformer** | FI that buys risky corporate *primary* securities and issues safer, liquid *secondary* securities (e.g., deposits, ETFs). |
| **Refinancing vs Reinvestment Risk** | Refinancing ($\text{Asset Mat} > \text{Liab Mat}$): rollover debt costs rise; Reinvestment ($\text{Liab Mat} > \text{Asset Mat}$): reinvestment yields fall. |
| **Risk Interaction Rule** | Positively correlated risks $\implies$ adding them separately **underestimates** combined risk. |
| **OAS (Option-Adjusted Spread)** | Pure credit/liquidity spread left *after* stripping out the value of embedded call/put options. |
| **Macaulay vs Modified Duration** | Macaulay = PV-weighted average time (yrs) to cash flows; Modified = % price drop per $+1\%$ yield shift. |
| **Positive Convexity** | Upward curvature of Price–Yield curve — always helps option-free bondholders (smaller losses when rates rise, bigger gains when rates fall). |
| **LIBOR vs Fed Funds vs GCF-Repo** | LIBOR = unsecured, polled (includes bank credit risk); Eff. FF = unsecured, transacted, Fed-backed risk-free; GCF-Repo = **secured**, transacted. |
| **LIBOR–OIS Spread** | 3M LIBOR minus 3M OIS — direct market barometer of interbank credit stress. |
| **Uncorrelated vs Independent** | Independent $\implies$ uncorrelated, but **uncorrelated $\not\Rightarrow$ independent** (counterexample: $X_2 = X_1^2$). |
| **Window Effect (Hist. Sim)** | Reported VaR drops suddenly the day an old crisis observation rolls out of the 500-day lookback window. |
| **Marginal vs Component VaR** | Marginal VaR = extra risk per extra \$1 (guides which asset to sell); Component VaR = asset's dollar share of total VaR (sums to total VaR). |
| **Vertical vs Horizontal Disallowance** | BIS fixed-income add-ons: Vertical = imperfect offset in **same** maturity bucket; Horizontal = across **different** maturity buckets. |
| **Default vs Spread Risk** | Default = failure to pay; Spread = price drop from credit rating downgrade without default. |
| **Credit Rationing** | Capping/rejecting loans rather than raising rates endlessly (since extreme rates trigger default). |
| **$\mathbb{P}$ vs $\mathbb{Q}$ Measure PD** | $\mathbb{P}$ = historical PD (for risk mgmt); $\mathbb{Q}$ = spread-implied PD with risk & liquidity premiums (for pricing only); $PD^{\mathbb{Q}} \gg PD^{\mathbb{P}}$ **overestimates** risk. |
