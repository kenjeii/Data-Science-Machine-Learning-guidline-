# DSC 4107 / SDSc 4107 — Cheatsheet Study Companion
### *Box-by-Box Formula Decoder & Exam Execution Guide (1-to-1 Match to `01_A4_Double_Sided_Cheatsheet.pdf`)*

> **How to Use This Companion (Read This First!)**
> Keep your printed 2-page **`01_A4_Double_Sided_Cheatsheet.pdf`** right beside this guide while studying. Every box number below (`P1.0` through `P3.4`) matches the **exact box** on your exam cheatsheet. For each compressed box, this guide teaches you:
> 1. **Exam Trigger:** What wording in an exam question tells you to jump to this box.
> 2. **Symbol Decode:** What every compressed letter/subscript means in plain English.
> 3. **How to Execute:** Exact step-by-step order on a normal scientific calculator + a tiny plug-in example.
> 4. **Exam Trap:** The #1 mistake students make with that formula.
> 5. **Conceptual Mastery & MCQ Drill (Pages 7–10):** Direct **Testing Question $\to$ Immediate Solution** Q&As explaining *why* every major formula is built the way it is and *what* each term means conceptually.
> 6. **One-Sentence Concept & Term Definitions (Pages 11–12):** Ultra-fast lookup table defining every key symbol and term (`D`, `MD`, `C`, `VaR`, `RAROC`, `EL`, `CaR`, `OAS`, etc.) in **one direct plain-English sentence**.
> 7. **Extra Deep-Thinking & Cross-Topic Variations (Final Pages):** 14 short, clean non-standard questions (inversions, paradoxes, unsolved slide exercises, and cross-module combos — strictly in syllabus) with direct solutions to test genuine mastery beyond HW & Mock patterns.

---

# SIDE 1 DECODER — PRIORITY 1: MUST-USE CORE (`P1.0` – `P1.7`)
*(These 8 boxes sit on Page 1 of your cheatsheet and cover ~70% of exam calculation marks.)*

---

## Box `P1.0` — Exam Rules & Scientific Calculator Shortcuts
- **Exam Trigger:** Whenever you price a multi-period coupon bond (semi-annual/quarterly) OR solve for **YTM** on a normal scientific calculator.
- **Symbol Decode:**
  - $r_p = y/m$: interest rate **per payment period** (e.g., $8\%$ quarterly $\implies r_p = 0.08/4 = 0.02$).
  - $n = m \cdot N$: **total number of coupon periods** (e.g., 3 years quarterly $\implies n = 12$).
  - $C_{\text{per}} = cF/m$: dollar coupon paid **each period** (e.g., $10\%$ on $\$1000$ quarterly $\implies \$25$).
  - $DF_n = (1+r_p)^{-n}$: single-number discount factor for the final maturity date.
  - $\text{PVAF}(r_p, n) = \frac{1 - DF_n}{r_p}$: **Present Value of Annuity Factor** — adds up all $n$ equal coupon discount factors in one formula so you don't type 12 fractions!
- **How to Execute (Fast Bond Price):**
  1. Compute $DF_n = (1 + r_p)^{-n}$ and store it in calculator memory.
  2. Compute $\text{PVAF} = (1 - DF_n) / r_p$.
  3. Multiply: $P = C_{\text{per}} \times \text{PVAF} + F \times DF_n$.
- **How to Execute (Manual YTM Solver — e.g., $F=\$1000, C=\$60, N=3, P_{\text{mkt}}=\$950$):**
  1. Plug into the starting guess: $y_0 \approx \frac{60 + (1000-950)/3}{(1000+950)/2} = 7.86\%$.
  2. Test two rates $0.1\%$ apart around $y_0$ ($7.90\%$ and $8.00\%$) until one gives a price **above** $\$950$ ($P(7.9\%) = \$950.95$) and one gives a price **below** $\$950$ ($P(8.0\%) = \$948.46$).
  3. Plug into linear interpolation: $y \approx 7.90\% + \frac{950.95 - 950}{950.95 - 948.46}(0.10\%) = \mathbf{7.938\%}$.
- **Exam Trap:** Forgetting to write down the algebraic setup, or rounding $DF_n$ to 2 decimal places too early (always keep $\ge 6$ d.p. until the final answer!).

---

## Box `P1.1` — Bond Valuation *(HW1 Q1)*
- **Exam Trigger:** *"Calculate the current/theoretical price of a fixed-coupon / zero-coupon / quarterly / continuous-compounding / step-up bond."*
- **Symbol Decode:** $F$ = face value; $c$ = annual coupon rate; $y$ (or $r$) = annual YTM; $CF_t$ = total cash flow at time $t$ (coupon only for $t < N$; coupon $+$ face value at $t = N$).
- **How to Execute:**
  - **Equal coupons:** Use `P1.0` PVAF shortcut!
  - **Zero-coupon:** Just $P = F / (1+y)^N$.
  - **Continuous compounding:** Replace $\frac{1}{(1+y)^t}$ with $e^{-rt}$ (use your calculator's `e^x` button with a negative exponent: e.g., $e^{-0.08 \times 3} = 0.786628$).
  - **Step-up / unequal coupons:** Cannot use PVAF — discount each year's cash flow separately: $\frac{CF_1}{1+y} + \frac{CF_2}{(1+y)^2} + \dots$
- **Mini Example (Continuous vs Discrete):** Same $\$100$ annual coupons + $\$1000$ par, $r = 8\%$: continuous price ($\$1,043$) is **lower** than discrete price ($\$1,052$) because continuous compounding has a higher effective annual rate ($e^{0.08}-1 = 8.329\% > 8\%$).
- **Exam Trap:** Confusing the **frequency effect**: more frequent payments (quarterly vs annual) make a **premium bond ($c > y$) HIGHER** in price, a **discount bond ($c < y$) LOWER**, and a **par bond ($c = y$) UNCHANGED**.

---

## Box `P1.2` — Duration & Convexity *(HW1 Q2–Q3)*
- **Exam Trigger:** *"Construct a cash flow table"*, *"Macaulay / Modified / Approximate Duration"*, *"Exact / Approximate Convexity"*, *"Estimate % price change if yield jumps by 200 bps"*.
- **Symbol Decode:**
  - $t_k = k/m$: exact time in **years** of payment $k$ (for semi-annual: $0.5, 1.0, 1.5, \dots$).
  - $DF_k = (1 + y/m)^{-k}$, $PV_k = CF_k \cdot DF_k$, and $P_0 = \sum PV_k$ (today's bond price).
  - $D$: Macaulay Duration (in years); $MD$: Modified Duration (linear % price sensitivity).
  - $P_+$: bond price when yield **rises** ($y + \Delta y$); $P_-$: bond price when yield **falls** ($y - \Delta y$).
  - $C$: Convexity (in $\text{years}^2$); $\Delta P = P_{\text{new}} - P_0$ (dollar change); $\frac{\Delta P}{P}$ (percentage price change).
- **How to Execute:**
  1. Build the 6-column table: $k$, $t_k$, $CF_k$, $DF_k$, $PV_k$, and $t_k \cdot PV_k$. Sum the last two columns to get $P_0$ and $\sum t_k PV_k$.
  2. Divide: $D = \frac{\sum t_k PV_k}{P_0}$, then $MD = \frac{D}{1 + y/m}$ *(notice $y/m$, NOT $y$!)*.
  3. For **Approx. MD** ($\Delta y = 10\text{ bps} = 0.001$): reprice the bond at $y + 0.001$ ($P_+$) and $y - 0.001$ ($P_-$) using `P1.0` PVAF, then compute $\frac{P_- - P_+}{2 P_0 \Delta y}$. *(Remember: lower yield $\to$ higher price, so $P_- > P_+$, keeping Approx. MD positive!)*
  4. For **Exact Convexity**: add one more column multiplying each already-computed $PV_k$ by $(k^2 + k)$ (i.e., $2, 6, 12, 20, 30, 42$), sum it, and divide by $P_0 \cdot m^2 \cdot (1 + y/m)^2$.
  5. For **Approx. Convexity** ($\Delta y = 100\text{ bps} = 0.01$): reprice at $y + 0.01$ ($P_+$) and $y - 0.01$ ($P_-$), then compute $\frac{P_- + P_+ - 2P_0}{P_0 (\Delta y)^2}$.
  6. For **Large Yield Shock** (e.g., $\Delta y = +0.02$): Duration-Only $= -MD \cdot \Delta y$; Duration+Convexity $= -MD \cdot \Delta y + \frac{1}{2}C(\Delta y)^2$.
- **Exam Trap:**
  - Dividing by $(1 + y)$ instead of $(1 + y/m)$ for a semi-annual bond!
  - Forgetting $m^2$ in the Exact Convexity denominator ($m=2 \implies m^2 = 4$)!
  - Putting $\Delta y = 2$ instead of $0.02$ for a $+200\text{ bps}$ shock!

---

## Box `P1.3` — Portfolio & Equity VaR *(HW2 Q1-1..4)*
- **Exam Trigger:** *"Balance sheet with fixed bank loan $L$ and 2 stocks A & B"*, *"Calculate daily portfolio volatility $\sigma_p$"*, *"Calculate 99% 10-day Equity VaR"*.
- **Symbol Decode:**
  - $V_A, V_B$: dollar market value of each stock ($\text{shares} \times \text{price}$).
  - $V_{\text{Asset}} = V_A + V_B$; $V_{\text{Equity}} = V_{\text{Asset}} - L$; $w_A = V_A/V_{\text{Asset}}$, $w_B = V_B/V_{\text{Asset}}$ (check $w_A + w_B = 1$).
  - $\sigma_A, \sigma_B$: daily return std devs (in decimals!); $\rho_{AB}$: correlation; $z_X$: normal $z$-score from `P1.5` (99% $\to 2.3263$); $T$: horizon in days (10 days $\to \sqrt{10} = 3.1623$).
- **How to Execute:**
  1. Compute $V_A, V_B, V_{\text{Asset}}, V_{\text{Equity}}$ and weights $w_A, w_B$.
  2. Compute variance $\sigma_p^2 = w_A^2\sigma_A^2 + w_B^2\sigma_B^2 + 2 w_A w_B \rho_{AB} \sigma_A \sigma_B$, then take square root $\to \sigma_p$.
  3. Multiply: $\text{VaR}_{T, X\%} = V_{\text{Asset}} \times z_X \times \sigma_p \times \sqrt{T}$.
  4. Compare $\text{VaR}$ against the covenant threshold (e.g., $20\% \times V_{\text{Equity}}$).
- **Exam Trap:** Multiplying by $V_{\text{Equity}}$ instead of $V_{\text{Asset}}$ in Step 3! Because the debt $L$ is fixed, ALL dollar swings in Assets hit Equity 1-for-1, so **$\text{VaR}_{\text{Equity}} = \text{VaR}_{\text{Asset}}$** (always use $V_{\text{Asset}}$ in the VaR formula!).

---

## Box `P1.4` — Marginal VaR, Component VaR & Stress Testing *(HW2 Q1-5..10)*
- **Exam Trigger:** *"Calculate Marginal VaR and Component VaR"*, *"Which stock should the CEO sell?"*, *"Correlation jumps to 0.90, calculate probability of technical insolvency"*.
- **Symbol Decode:**
  - $\text{Cov}(r_A, r_p)$: covariance between Stock A's daily return and the portfolio's daily return.
  - $\Delta VaR_i^{(\$)}$: **Per-Dollar Marginal VaR** (how many dollars of VaR you add per $\$1$ invested in stock $i$).
  - $\Delta VaR_i^{(w)}$: **Weight-Derivative Marginal VaR** (in dollars; literally $\frac{\partial VaR_p}{\partial w_i} = V_{\text{Asset}} \cdot \Delta VaR_i^{(\$)}$).
  - $CVaR_i$: **Component VaR** (dollar risk contribution of stock $i$).
  - $z_{\text{insolv}}$: how many 10-day standard deviations the firm's equity buffer is below zero.
- **How to Execute:**
  1. Compute $\text{Cov}(r_A, r_p) = w_A\sigma_A^2 + w_B\rho_{AB}\sigma_A\sigma_B$ (and swap $A \leftrightarrow B$ for Stock B).
  2. Compute Per-Dollar Marginal VaR: $\Delta VaR_i^{(\$)} = \frac{VaR_p}{V_{\text{Asset}}\cdot \sigma_p^2}\text{Cov}(r_i, r_p)$. *(If the exam writes the HW2 weight form $\frac{VaR_p}{\sigma_p^2}\text{Cov}(r_i, r_p)$, report both clearly so you get full credit either way!)*
  3. Compute Component VaR: $CVaR_A = V_A \cdot \Delta VaR_A^{(\$)}$ and $CVaR_B = V_B \cdot \Delta VaR_B^{(\$)}$. **Sanity check:** $CVaR_A + CVaR_B$ MUST equal $VaR_p$!
  4. **Trade decision:** Always sell the stock with the **higher $\Delta VaR_i^{(\$)}$**; approximate VaR saved $= \text{Sell Amount} \times \Delta VaR_i^{(\$)}$.
  5. **Stress & Insolvency:** Plug the new crisis $\rho$ and $\sigma$ into `P1.3` to get $\sigma_{p,\text{stress}}$ and $\text{VaR}_{\text{stress}}$. Then compute:
     $$z_{\text{insolv}} = \frac{-V_{\text{Equity}} / V_{\text{Asset}}}{\sigma_{p,\text{stress}} \cdot \sqrt{T}}$$
     Look up $\Phi(z_{\text{insolv}})$ in `P1.5` (or exam normal table) for the probability of insolvency.
- **Exam Trap:** Multiplying the sell amount ($\$150{,}000$) by the *weight-form* Marginal VaR ($\$559{,}800$) instead of the *per-dollar* Marginal VaR ($0.1365$)!

---

## Box `P1.5` — Standard Normal Z-Score Quick Table
- **How to Read It in 2 Seconds:**
  - **Left half (Confidence $\to z_X$):** Used for **VaR**. Example: *"99% VaR"* $\to$ grab $z_{99\%} = \mathbf{2.3263}$; *"95% VaR"* $\to \mathbf{1.6449}$; *"AA rating Economic Capital (99.98%)"* $\to \mathbf{3.5401}$.
  - **Right half ($z \to$ Tail Probability $\Phi(-z)$):** Used for **Insolvency Probability**. Example: if $z_{\text{insolv}} = -3.074$, look at $z = 3.074 \implies \Phi(-3.074) = \mathbf{0.106\%}$. If $z_{\text{insolv}} = -2.78 \implies \mathbf{0.272\%}$.

---

## Box `P1.6` — RAROC Model & Target Inversions *(HW2 Q2 + Lecture 4 Ex 4.5)*
- **Exam Trigger:** *"Evaluate a structured term loan"*, *"After-tax RAROC vs hurdle rate"*, *"Max LGD / Max Duration / Min pre-tax warrant income to reach 15% RAROC"*.
- **Symbol Decode:**
  - $EAD$: loan principal; $PD$: 1-yr default probability; $LGD$: % lost if borrower defaults; $EL = PD \times LGD \times EAD$.
  - $r_{\text{lend}}$: loan interest rate; $\text{FTP}$: bank's funding cost; $\text{Fee}$: Year-1 servicing fee; $\text{OPEX}$: annual operating cost; $T$: corporate tax rate; $h$: target RAROC hurdle.
  - $\Delta R$ (or $\Delta m_\alpha$): stress-test jump in credit spread; $\text{CaR}$ (or $EC$): Capital at Risk / Economic Capital.
- **How to Execute (4-Step Forward Calculation):**
  1. $EL = PD \times LGD \times EAD$.
  2. $\text{Gross Spread Income} = (r_{\text{lend}} - \text{FTP} + \text{Fee} - \text{OPEX}) \times EAD$.
  3. $\text{PreTax} = \text{Gross Spread Income} - EL \implies \text{NI}_{\text{after-tax}} = \text{PreTax} \times (1 - T)$.
  4. $\text{CaR} = EAD \times \text{Duration} \times \Delta R \implies \text{RAROC} = \text{NI}_{\text{after-tax}} / \text{CaR}$. Approve iff $\text{RAROC} \ge h$.
- **How to Execute (3 Backwards Inversions when $\text{RAROC} < h$):**
  - **Find Max LGD:** Multiply $h \times \text{CaR} = \text{NI}_{\text{req}}$ $\to$ divide by $(1-T)$ to get $\text{PreTax}_{\text{req}}$ $\to$ subtract from $\text{Gross Spread Income}$ to get $EL_{\max}$ $\to$ divide by $(PD \times EAD)$ to get $LGD_{\max}$.
  - **Find Max Duration:** Divide current $\text{NI}_{\text{after-tax}} / h = \text{CaR}_{\max}$ $\to$ divide by $(EAD \times \Delta R)$ to get $\text{Dur}_{\max}$.
  - **Find Min Pre-Tax Warrant Income:** Just subtract $\text{PreTax}_{\text{req}} - \text{PreTax}_{\text{curr}}$ (or divide after-tax shortfall by $1 - T$).
- **Exam Trap:** Look at the **orange warning box** in `P1.6`! HW2 Q2 uses $\text{CaR} = EAD \times \text{Dur} \times \Delta R$ (NO $1+R$), while Lecture 4 Ex 4.5 uses $L_\alpha = D \times \frac{\text{Dur}}{1+R} \times \Delta m_\alpha$ (WITH $1+R$). Always follow the formula given or context of the question!

---

## Box `P1.7` — Risk-Neutral PD, Transition Matrix & Forward Pricing *(HW2 Q3)*
- **Exam Trigger:** *"Given Table 1 Spot Zero-Coupon Yields and Table 2 Transition Matrix"*, *"Extract $cp(1), cp(2), p(1,2)$"*, *"Calculate forward rates $f_{1,2}, f_{1,3}$ and Year-1 bond prices"*, *"Critique mixing $\mathbb{P}$ and $\mathbb{Q}$ measures"*.
- **Symbol Decode:**
  - $S_{rf, N}$: $N$-year risk-free Treasury spot yield; $S_{d, N}$: $N$-year risky corporate spot yield; $R$: expected recovery rate in default (e.g., $40\% = 0.40$).
  - $cp(N)$: cumulative PD from $0$ to Year $N$; $p(1,2)$: Year-2 marginal PD (default in Year 2 given survival through Year 1).
  - $f_{1,2}$: 1-year forward rate from $T=1$ to $T=2$; $f_{1,3}$: annualized 2-year forward rate from $T=1$ to $T=3$.
- **How to Execute:**
  1. **Extract $cp(1)$ and $cp(2)$:** Plug Treasury & bond spot rates into $cp(N) = \frac{1 - [(1+S_{rf,N})/(1+S_{d,N})]^N}{1 - R}$.
  2. **Convert to Year-2 Marginal PD:** $p(1,2) = \frac{cp(2) - cp(1)}{1 - cp(1)}$.
  3. **Complete Transition Row:** Put $cp(1)$ (rounded to 2 d.p.) in the Default (D) column; then $\text{Stay Prob} = 100\% - \text{sum of all other numbers in that row}$.
  4. **Compute Forward Rates for EACH rating state** ($A, BBB, BB, B$):
     - $f_{1,2} = \frac{(1+S_2)^2}{1+S_1} - 1$ *(square $1+S_2$, divide by $1+S_1$, subtract 1)*
     - $f_{1,3} = \sqrt{\frac{(1+S_3)^3}{1+S_1}} - 1$ *(cube $1+S_3$, divide by $1+S_1$, **take square root**, subtract 1!)*
  5. **Price Bond at $T=1$ (Ex-Coupon) for EACH state:** Two cash flows remain ($C$ at $T=2$, $C+F$ at $T=3$):
     $$P_{T=1}(s) = \frac{C}{1 + f_{1,2}^{(s)}} + \frac{C + F}{(1 + f_{1,3}^{(s)})^2}$$
     In Default (D), simply $P_D = R \times F$ (e.g., $40\% \times \$100 = \$40$).
  6. **Critique ($\mathbb{P}$ vs $\mathbb{Q}$):** State two facts: (i) $\mathbb{Q}$-PD embeds risk aversion + liquidity premiums so mixing it into a $\mathbb{P}$-matrix breaks measure consistency; (ii) $PD^{\mathbb{Q}} \gg PD^{\mathbb{P}}$, so credit risk (EL / VaR) is **overestimated**.
- **Exam Trap:** Forgetting the **square root** on $f_{1,3}$, or accidentally adding the Year-1 coupon when the question asks for the **ex-coupon** price!

---

# SIDE 2 TOP DECODER — PRIORITY 2: LIKELY FORMULAS (`P2.1` – `P2.6`)
*(Only flip to Side 2 Top when you see a lecture-only calculation not covered in HW1/HW2.)*

---

## Box `P2.1` — Supplementary Bond Calculus & Compounding
- **Exam Trigger:** *"Calculate Effective Annual Rate (EAR)"*, *"Discount using a discount curve"*, *"Relate cash-flow convexity $CX_i$ to modified duration $MD_i$"*.
- **How to Execute:**
  - **EAR:** $12\%$ monthly $\implies (1 + 0.12/12)^{12} - 1 = 12.68\%$; continuous $\implies e^{0.12} - 1 = 12.75\%$.
  - **Supp Eq. 13:** Given individual cash-flow modified duration $MD_i$, multiply by $\frac{t_i + 1/m}{1 + R/m}$ to get $CX_i$.

## Box `P2.2` — Empirical Percentiles (S1–S3), Covariance & 2D Monte Carlo
- **Exam Trigger:** *"Given $n$ sorted observations, find the $p$-th percentile using S1, S2, S3"*, *"Generate a correlated bivariate normal sample $(x_1, x_2)$ from $(z_1, z_2)$"*.
- **How to Execute (Percentiles on sorted $x_1 < \dots < x_n$):**
  - **S1:** Multiply $np$. If integer, pick $x_{np}$; otherwise round up to $x_{\lceil np \rceil}$.
  - **S2:** Compute $r = p(n+1)$; split into integer part $k$ and decimal part $d$; compute $x_k + d(x_{k+1} - x_k)$.
  - **S3:** Compute $l = p(n-1) + 1$; split into $k + d$; compute $x_k + d(x_{k+1} - x_k)$.
  - *Remember:* If asked for **90% DEAR** from P&L numbers (negative = loss), use $p = 1 - 0.90 = 0.10$ and flip the minus sign of $\xi_{0.10}$!
- **How to Execute (Cholesky 2D Normal):**
  1. $x_1 = \mu_1 + \sigma_1 z_1$.
  2. Compute $\sqrt{1 - \rho^2}$ first (e.g., $\rho = 0.6 \implies \sqrt{0.64} = 0.8$).
  3. $x_2 = \mu_2 + \sigma_2(\rho z_1 + \sqrt{1-\rho^2}\, z_2)$.

## Box `P2.3` — Multi-Factor RiskMetrics, Historical Sim & BIS Standardized Capital
- **Exam Trigger:** *"3-asset portfolio (Bond + FX + Stock) DEAR"*, *"Historical simulation tomorrow's scenario"*, *"BIS Standardized Market Risk Capital for FX / Equities / Fixed Income"*.
- **How to Execute (BIS Capital — Easy Full Marks!):**
  - **FX:** Sum all Long FX values, sum all Short FX values, take the **larger** of the two totals, multiply by **$8\%$**.
  - **Equities:** Compute $\text{Gross} = \text{sum of ALL absolute values}$ (both long + short), compute $|\text{Net}| = |\text{Total Long} - \text{Total Short}|$, then compute $4\% \times \text{Gross} + 8\% \times |\text{Net}|$.
  - **Fixed Income:** General Market Risk Weight $= MD \times E(\Delta R)$; Vertical Disallowance $= \text{Disallow}\% \times \min(|\text{Long}|, |\text{Short}|)$ in the same maturity bucket.

## Box `P2.4` — Refinancing vs Reinvestment Risk Break-Even Math
- **Exam Trigger:** *"Bank borrows for 1 yr to buy a 2-yr bond (or vice versa). What Year-2 rate causes a 2-year net loss?"*
- **How to Execute:**
  1. Compare maturities: $\text{Asset Mat} > \text{Liab Mat} \implies$ **Refinancing Risk**; $\text{Liab Mat} > \text{Asset Mat} \implies$ **Reinvestment Risk**.
  2. Calculate Year-1 spread profit: $(r_{\text{asset},1} - r_{\text{liab},1})$.
  3. Add Year-2 spread $(r_{\text{asset},2} - r_{\text{liab},2})$, set total $< 0$, and solve for the unknown Year-2 rate! *(Example: Yr1 $+1\%$ profit + Yr2 $(10\% - r_2) < 0 \implies r_2 > 11\%$.)*

## Box `P2.5` — Loan Return, Altman Z-Score, Logit & Mortality Rate
- **Exam Trigger:** *"Loan with compensating balance $b$, reserve requirement $RR$, origination fee $of$"*, *"Calculate Altman's Z-score and classify"*, *"Calculate Logit PD $P_c$"*.
- **How to Execute:**
  - **Loan Return:** First compute the denominator factor $1 - b(1 - RR)$ (e.g., $b=0.10, RR=0.10 \implies 1 - 0.09 = 0.91$). Then $D^* = D \times 0.91$, $k = \frac{of + BR + m}{0.91}$, and $E(r) = q(1+k) + (1-q)R - 1$.
  - **Altman Z:** Multiply the 5 ratios by $(1.2, 1.4, 3.3, 0.6, 1.0)$ and sum. Check cutoff: $< 1.81$ High risk (Reject), $1.81\text{--}2.99$ Grey, $> 2.99$ Low risk.
  - **Logit PD:** Add $DS + c$, compute $e^{DS+c}$ via `e^x`, add $1$, and take reciprocal: $1 / (1 + e^{DS+c})$.

## Box `P2.6` — 10-Second Sanity Checks
Before circling ANY final answer, run `P2.6`:
- Did a premium bond ($c > y$) come out $> F$? Is $0 < MD < D < N$?
- Did $\text{Duration}+\text{Convexity}$ give a **smaller** drop than Duration-Only when rates jumped up?
- Did $CVaR_A + CVaR_B = VaR_p$? Is $f_{1,2} > S_2$ on an upward-sloping curve?

---

# SIDE 2 BOTTOM DECODER — PRIORITY 3: FAST MCQ ROUTING MAP (`P3.1` – `P3.4`)
*(During MCQs, don't memorize — just match the keyword in the question to the exact box on Side 2 Bottom!)*

| If the MCQ mentions... | Jump immediately to Box | Key Answer / Fact Waiting There |
| :--- | :---: | :--- |
| **LIBOR, Eurodollar $\$25/\text{bp}$, FRA, Swaps, `act/360` vs `30/360`, Fed Funds, OIS, EONIA/SONIA, GCF-Repo, Fed's 3 tools** | **`P3.1`** | LIBOR = unsecured/polled; Eff. FF = unsecured/transacted/Fed-backed; GCF-Repo = **secured**/transacted; LIBOR Swap fixed = semi `30/360`, float = qtr `act/360`. |
| **US Treasuries, T-bills/notes/bonds/TIPS/FRN, 22 Primary Dealers, 10-yr benchmark, GSE Agencies, Bullets vs Callables, Yield Spread weaknesses, OAS** | **`P3.2`** | 10-yr UST = benchmark; Callables > Bullets yield (OAS); Nominal spread ignores term structure & embedded options. |
| **Uncorrelated vs Independent, RiskMetrics / Hist Sim / Monte Carlo / Altman Z / MMR weaknesses, Window effect, Loan $k$ vs $q$ tradeoff, Expert System** | **`P3.3`** | Uncorrelated $\not\Rightarrow$ Independent ($X_2 = X_1^2$); Hist Sim = window effect; RiskMetrics = ignores right-skewed crisis tails; MC = slow. |
| **Sell/Buy/Middle side, Who issues gov bonds (HM Treasury), HSBC = All, Broker vs Asset Transformer, Net Regulatory Burden, Banking vs Trading book, Credit risk types, OBS, FX, Sovereign, Tech/Op, Liquidity, Risk Interaction** | **`P3.4`** | Systematic credit risk = **NOT** diversifiable; FX hedge needs amount **AND** duration; positively correlated risks $\implies$ summing **underestimates** combined risk. |


---

# CONCEPTUAL MASTERY & MCQ DRILL — "WHY THE FORMULA WORKS" (Direct Q&A)
*(Zero fluff, lowest reading cost: **Testing Question $\to$ Immediate Solution**. Focuses on **why** each formula is built the way it is and **what** each term means conceptually — exactly how examiners test whether you understand the course rather than blindly reciting formulas.)*

---

## Block A — Bond Pricing, Yields, Duration, Convexity & Spreads

- **Q1 (Compounding Frequency Effect): Why does switching from annual to quarterly payments raise the price of a premium bond ($c > y$), lower a discount bond ($c < y$), and leave a par bond ($c = y$) unchanged?**
  - **A:** Higher payment frequency strengthens *both* sides simultaneously: you receive coupons earlier (raising value) AND future cash flows are discounted at a higher Effective Annual Rate (lowering value). When $c > y$, the bigger coupon benefit wins $\implies$ price **rises**; when $c < y$, heavier discounting of the large terminal principal wins $\implies$ price **falls**; when $c = y$, the two forces cancel identically ($P = F$).

- **Q2 (Continuous vs. Discrete Compounding): For the exact same coupon cash flows and quoted annual rate $r = 8\%$, why is a bond priced under continuous compounding always cheaper than under discrete annual compounding?**
  - **A:** The cash flows are unchanged, so only discounting gets harsher: continuous compounding produces a higher Effective Annual Rate ($e^{0.08} - 1 = 8.329\% > 8\%$), making every future dollar worth strictly less today.

- **Q3 (Physical Meaning of Macaulay Duration $D$): What does $D = \sum \frac{PV_k}{P_0} t_k$ actually measure, and why is $D = N$ for a zero-coupon bond but strictly $D < N$ for any coupon bond?**
  - **A:** $D$ is the **present-value-weighted average time** until you recover your investment — the "balance point" (center of mass) of the bond's cash flows. A zero-coupon bond pays 100% at maturity $N$, so its balance point is locked at $N$. Adding coupons pulls cash earlier in time, shifting the balance point strictly left of maturity ($D < N$).

- **Q4 (Why Modified Duration Divides by $1 + y/m$): Why isn't Macaulay Duration $D$ already the percentage price sensitivity? Where does the $(1 + y/m)$ denominator in $MD = \frac{D}{1 + y/m}$ come from?**
  - **A:** Direct calculus of discrete discounting: differentiating $(1 + y/m)^{-k}$ with respect to $y$ pulls down $-k/m = -t_k$ and lowers the exponent from $-k$ to $-(k+1)$, leaving one extra factor of $(1 + y/m)^{-1}$ outside the sum. Under **continuous compounding** ($m \to \infty$), $1 + y/m \to 1$, so $MD = D$ identically.

- **Q5 (Why Duration-Only Fails on Big Shocks & Why Positive Convexity Is Always Good): Why does $\frac{\Delta P}{P} \approx -MD \cdot \Delta y$ always underestimate the new bond price for large yield moves, and how does $+\frac{1}{2}C(\Delta y)^2$ fix it?**
  - **A:** The true Price-Yield relationship is **convex (bowed toward the origin)**, whereas Duration-Only is a **straight tangent line** lying strictly *below* the true curve everywhere except today's yield. Thus, for large shocks: (i) when rates **jump**, actual price falls *less* than Duration predicts; (ii) when rates **drop**, actual price rises *more* than Duration predicts. Because $(\Delta y)^2 > 0$ and $C > 0$ for option-free bonds, $+\frac{1}{2}C(\Delta y)^2$ always adds a positive upward correction — pure asymmetric upside for bondholders.

- **Q6 (Why Finite Difference Uses $\Delta y = 10\text{ bps}$ for Approx. MD vs. $100\text{ bps}$ for Approx. Convexity): Why do we use a tiny shock for Duration but a larger shock for Convexity?**
  - **A:** Duration is the *local* first derivative (slope), which is most accurate over a tiny interval ($\pm 10\text{ bps}$) before curvature bends the line. Convexity measures *curvature* (second derivative) via $P_- + P_+ - 2P_0$; if $\Delta y$ is too tiny, $P_- + P_+$ nearly cancels $2P_0$, causing severe rounding noise, so $\pm 100\text{ bps}$ gives a clean curvature signal.

- **Q7 (Nominal Yield Spread vs. Option-Adjusted Spread [OAS]): What two major flaws make simple Yield Spread ($y_{\text{corp}} - y_{\text{UST}}$) misleading, and what does OAS mean conceptually?**
  - **A:** Simple Yield Spread (1) compares two flat YTMs while ignoring the **yield curve shape (term structure)** and differing intermediate coupon cash flows, and (2) ignores **embedded options** (e.g., call/put rights). **OAS** isolates pure credit/liquidity compensation by removing the embedded option's effect so a callable/putable bond can be fairly compared against an option-free (**bullet**) bond.

---

## Block B — Market Risk, Value-at-Risk, Decomposition & Regulation

- **Q8 (What VaR Means vs. What VaR Hides): If 10-day 99% VaR is $\$1\text{M}$, what does that guarantee — and what critical "survival risk" does it completely ignore?**
  - **A:** It states that with 99% confidence, 10-day loss will **not exceed $\$1\text{M}$** (it is simply the 99th percentile of the loss distribution). Critically, VaR says **nothing about loss severity inside the worst 1% tail** — it cannot distinguish between losing $\$1.05\text{M}$ vs. losing $\$20\text{M}$ and going bankrupt.

- **Q9 (Why $\text{VaR}_{\text{Equity}} = \text{VaR}_{\text{Asset}}$ on a Leveraged Balance Sheet): Why do we multiply by Total Assets $V_{\text{Asset}}$ instead of Equity $V_{\text{Equity}}$ when computing Equity VaR?**
  - **A:** By $\text{Equity} = \text{Asset} - \text{Liability}$, when the bank loan $L$ is fixed ($\Delta L = 0$), every single dollar of asset loss flows 1-for-1 into Equity ($\Delta \text{Equity} = \Delta \text{Asset}$). Leverage doesn't change the dollar VaR — it shrinks the equity buffer absorbing that exact dollar VaR, dramatically raising insolvency risk.

- **Q10 (Why Multi-Day VaR Scales by $\sqrt{T}$, Not $T$): Why is $\text{VaR}_T = \text{DEAR} \times \sqrt{T}$ instead of $\text{DEAR} \times T$, and when does this square-root rule break down?**
  - **A:** Under **independent and identically distributed (i.i.d.)** daily losses with **zero mean** ($\mu = 0$), variances add linearly ($\text{Var}(L_T) = T\sigma^2$), so standard deviation scales by $\sqrt{T}$. It breaks down if losses are positively autocorrelated (panic selling across consecutive days) or if mean drift $\mu \neq 0$ (mean scales by $T$ while volatility scales by $\sqrt{T}$).

- **Q11 (Why Marginal VaR Depends on $\text{Cov}(r_i, r_p)$, Not Standalone $\sigma_i$): Why can an asset with lower standalone volatility have a higher Marginal VaR than a riskier asset, and why does $\sum CVaR_i = VaR_p$ always hold?**
  - **A:** Inside a portfolio, an asset's incremental risk depends on how strongly it moves *with the portfolio as a whole* ($\text{Cov}(r_i, r_p)$), capturing both its own variance and its correlation with every other holding. Because VaR is linearly homogeneous in dollar holdings (doubling every position doubles VaR), Euler's theorem guarantees Component VaRs decompose total $VaR_p$ with zero leftover residual.

- **Q12 (Uncorrelated vs. Independent): Why does $\text{Cov}(X_1, X_2) = 0$ NOT prove that $X_1$ and $X_2$ are independent?**
  - **A:** Covariance and correlation detect **only linear** relationships. If $X_1$ takes $\{-1, 0, 1\}$ symmetrically and $X_2 = X_1^2$, then $\text{Cov}(X_1, X_2) = 0$ (uncorrelated), yet knowing $X_1 = 0$ forces $X_2 = 0$ with probability 1 (completely dependent!).

- **Q13 (Core Logic & Blind Spot of Each VaR Method — RiskMetrics vs. Historical Sim vs. Monte Carlo): Why do banks not rely on just one VaR engine?**
  - **A:**
    - **RiskMetrics (Parametric):** Fast closed-form formula, but assumes **linear** portfolio payoffs and **symmetric normal** returns — misses **right-skewed, fat-tailed crisis losses** and crisis correlation jumps ($\rho \to 0.9$).
    - **Historical Simulation:** Makes no normality assumption and handles nonlinear derivatives, but is **backward-looking** (noisy small sample $N \approx 500$) and suffers the **window effect** (reported VaR plunges overnight the moment an old crisis day exits the 500-day window).
    - **Monte Carlo Simulation:** Generates 10,000+ synthetic paths via Cholesky/covariance matrix and handles complex nonlinear portfolios, but is **computationally slow** (must reprice the entire book for every simulated path) and still depends on the assumed distribution.

- **Q14 (Economic Logic of BIS Standardized Market Risk Charges): Why does BIS Equity capital charge BOTH $4\% \times \text{Gross}$ AND $8\% \times |\text{Net}|$, and why do Fixed Income offsets incur disallowances?**
  - **A:** In Equities, **$4\% \times \text{Gross}$** (sum of all $|$longs$|$ + $|$shorts$|$) covers **unsystematic (firm-specific)** risk that does not cancel between different stocks, whereas **$8\% \times |\text{Net}|$** covers **systematic (market-wide)** directional exposure. In Fixed Income, **vertical disallowances** penalize imperfect hedging between different issuers in the *same* maturity band (credit/basis risk), while **horizontal disallowances** penalize imperfect correlation between *different* maturities (yield-curve twist risk).

---

## Block C — Credit Risk, RAROC, Loan Return & Default Probability Extraction

- **Q15 (Expected Loss vs. Economic Capital in RAROC): Why is Expected Loss ($EL$) subtracted from Net Income in the numerator, while Economic Capital ($L_\alpha - EL$) sits in the denominator?**
  - **A:** **Expected Loss** ($EL = PD \times LGD \times EAD$) is the predictable *average* annual credit cost — banks price it into the loan rate and deduct it as a regular expense from **Net Income**. **Economic Capital** is the shareholders' equity cushion reserved exclusively for **unexpected** extreme tail losses (e.g., up to 99.98% confidence for an AA rating target). Thus $\text{RAROC} = \frac{\text{Net Profit after EL}}{\text{Capital for Unexpected Loss}}$ measures whether the loan earns enough return to justify the risk capital it consumes.

- **Q16 (Why Shortening Loan Duration Boosts RAROC Without Raising Interest Rate): In $\text{CaR} = EAD \times \text{Duration} \times \Delta R$, why does switching from annual to quarterly principal amortization improve RAROC?**
  - **A:** Because $\text{CaR}$ uses duration-based price sensitivity ($\Delta P \approx -P \cdot \text{Dur} \cdot \Delta R$) to measure the worst-case market-value loss if credit spreads widen by $\Delta R$. Faster principal amortization shortens **Duration**, directly shrinking the Capital at Risk denominator without reducing loan spread income — lifting RAROC above the hurdle rate.

- **Q17 (Meaning of $1 - b(1 - RR)$ in Gross Loan Return $k$): Why does requiring a compensating balance $b$ raise a bank's gross return $k = \frac{of + BR + m}{1 - b(1-RR)}$, while a central-bank reserve requirement $RR$ pulls $k$ back down?**
  - **A:** $1 - b(1-RR)$ is the **net cash the bank actually disburses per dollar of contractual loan**. Keeping fraction $b$ on deposit reduces the bank's cash outlay (raising return on actual cash lent), *except* the central bank forces the bank to lock up fraction $RR$ of that deposit ($b \cdot RR$) as sterile reserves — increasing net cash tied up and lowering $k$.

- **Q18 (The $k$ vs. $q$ Tradeoff in Expected Loan Return): In $E(r) = q(1+k) + (1-q)R - 1$, why can't a bank push $E(r)$ up forever by hiking the credit margin $m$ and origination fees $of$?**
  - **A:** Because $k$ and survival probability $q$ are **negatively linked**: charging excessively high rates/fees strains the borrower's cash flows (and attracts riskier borrowers), **lowering $q$** and potentially shrinking expected return $E(r)$ overall. That is why banks also use screening and **credit rationing**.

- **Q19 (Risk-Neutral $\mathbb{Q}$ vs. Real-World $\mathbb{P}$ Default Probabilities — #1 Conceptual Exam Question): Why is yield-curve-implied $PD^{\mathbb{Q}}$ systematically much higher than historical $PD^{\mathbb{P}}$, and why is plugging $PD^{\mathbb{Q}}$ into a historical transition matrix theoretically fatal?**
  - **A:** Market credit spreads ($S_d - S_{rf}$) pay investors not only for expected default losses, but also for **risk aversion (systematic credit risk premium — defaults spike during recessions)** plus **liquidity and tax premiums**. Risk-neutral extraction absorbs *all* of those spreads into $PD^{\mathbb{Q}}$, making $PD^{\mathbb{Q}} \gg PD^{\mathbb{P}}$. Mixing pricing probabilities ($\mathbb{Q}$) with real-world rating migration probabilities ($\mathbb{P}$) breaks measure consistency and **systematically overestimates** actual Expected Loss and Credit VaR.

- **Q20 (Why Year-2 Marginal PD Exceeds the Raw Difference $cp(2) - cp(1)$): Why is $p(1,2) = \frac{cp(2) - cp(1)}{1 - cp(1)}$ strictly greater than $cp(2) - cp(1)$?**
  - **A:** Because $p(1,2) = \Pr(1 < \tau \le 2 \mid \tau > 1)$ is **conditional on surviving Year 1**. Dividing by the survival probability $1 - cp(1) < 1$ restricts the sample space exclusively to borrowers still alive at $T = 1$. Equivalently, multi-year survival multiplies conditional survival rates: $1 - cp(2) = [1 - cp(1)][1 - p(1,2)]$.

- **Q21 (No-Arbitrage Intuition of Forward Rates $f_{1,t}$): Why must $(1+S_1)(1+f_{1,t})^{t-1} = (1+S_t)^t$ hold, and why is $f_{1,2} > S_2$ whenever the yield curve slopes upward?**
  - **A:** By no-arbitrage, locking in a $t$-year spot investment today must produce the exact same terminal value as investing for 1 year at $S_1$ and rolling over at the locked-in forward rate $f_{1,t}$ (otherwise free arbitrage exists). Since $S_2$ is the geometric average of $S_1$ and $f_{1,2}$, when $S_2 > S_1$ (upward curve), $f_{1,2}$ must sit strictly **above $S_2$** to pull the average up.

- **Q22 (Why Logit Complements Altman's Z-Score, and Shared Blind Spots of Z-Score & Mortality Rate): What problem does the Logit transformation solve, and what weaknesses do classical credit scoring & MMR models have?**
  - **A:** Altman's Z-score outputs an unbounded index ($Z \in (-\infty, +\infty)$), not a default probability. The **Logit model** $P_c = \frac{1}{1+e^{DS+c}}$ smoothly maps any discriminant score into $(0, 1)$ (higher $DS \implies P_c \to 0$; lower $DS \implies P_c \to 1$). Weaknesses: **Altman Z** only models binary default/no-default (ignoring delayed payments), assumes fixed weights over time, and ignores macro cycles; **Mortality Rate (MMR)** is purely backward-looking and highly sensitive to the historical period selected.

---

## Block D — Financial Institutions, ALM, Risk Taxonomy & Money Market Logic

- **Q23 (Broker vs. Asset Transformer — Why Financial Institutions Exist): How do FIs reduce information costs, liquidity risk, and maturity mismatch differently in their two core roles?**
  - **A:** As a **Broker**, the FI connects buyers/sellers and acts as a **delegated monitor** (lowering information cost without altering the asset). As an **Asset Transformer**, the FI buys illiquid/risky **primary securities** (e.g., corporate loans) and issues attractive, liquid **secondary securities** (e.g., deposits, mutual funds, ETFs) — lowering liquidity/price risk via diversification while transforming maturity and minimum denomination sizes.

- **Q24 (Refinancing Risk vs. Reinvestment Risk — Instant Diagnostic & Why Banks Don't Fully Match): How do you tell the two apart immediately, and why don't banks simply match all asset and liability maturities?**
  - **A:** **Asset Maturity $>$ Liability Maturity $\implies$ Refinancing Risk** (hurt if interest rates **rise** when rolling over short-term debt). **Liability Maturity $>$ Asset Maturity $\implies$ Reinvestment Risk** (hurt if interest rates **fall** when reinvesting maturing assets). Banks deliberately leave maturities mismatched because maturity transformation IS how they earn profits as asset transformers (and precise hedging requires matching **duration**, not just maturity).

- **Q25 (Which Credit Risks Can Be Diversified Away?): Contrast firm-specific, contagion, and systematic credit risk under portfolio diversification.**
  - **A:** Portfolio diversification eliminates **firm-specific credit risk** and *part* of **contagion credit risk** (domino defaults along supply chains), but **cannot diversify away systematic credit risk** (economy-wide recession impacting all borrowers at once).

- **Q26 (Interaction of Risks & Complete Foreign Exchange Hedging): What happens when you simply add two positively correlated risks, and what two dimensions must match to hedge a foreign loan?**
  - **A:** If two risks are **positively correlated** (e.g., rising interest rates also trigger higher borrower defaults), simply summing their standalone impacts **underestimates** total combined risk (if negatively correlated, summing **overestimates** it). To hedge a foreign-currency loan completely, an FI must match **both the foreign currency amount AND the duration** (neutralizing both FX rate and foreign interest rate risk).

- **Q27 (Off-Balance-Sheet Risk & Net Regulatory Burden): Why do FIs actively hold off-balance-sheet (OBS) items like futures or guarantees, and how is regulatory burden defined?**
  - **A:** OBS items represent **contingent** assets/liabilities that do not sit on today's balance sheet until a triggering event occurs, enabling FIs to **avoid regulatory capital costs ("taxes")** while carrying hidden contingent exposure. **Net Regulatory Burden = Private Cost of Regulation $-$ Private Benefit to the FI** (e.g., a 10% single-borrower loan cap costs foregone profits but protects institutional solvency).

- **Q28 (Money Market Benchmarks & Institutions — Core Structural Distinctions): What distinguishes LIBOR, Effective Fed Funds, and GCF-Repo — and which institutional facts are classic MCQ anchors?**
  - **A:** **LIBOR** = *unsecured & polled* (survey quotes); **Effective Fed Funds** = *unsecured & transacted* (actual interbank trades, Fed-backed); **GCF-Repo** = *secured* (collateralized by US Treasuries/Agencies) & *transacted*. Institutional anchors: **10-year US Treasury** is THE global interest rate benchmark; **UK HM Treasury** issues government bonds (not the Fed, SEC, or HKEX); **HSBC** functions as **All** (Commercial bank, Broker, Dealer, and Asset Manager).


---

# ONE-SENTENCE CONCEPT & TERM DEFINITIONS (Rapid-Scan Glossary)
*(Every core symbol, formula name, and exam term across DSC 4107 defined in **one direct plain-English sentence** — zero filler, instant recall for MCQs and explanation sub-questions.)*

## 1. Bonds, Yields, Duration & Convexity
| Term / Symbol | One-Sentence Direct Definition |
| :--- | :--- |
| **Yield to Maturity (`YTM`, $y$)** | The single constant annualized discount rate that makes the present value of all future bond cash flows equal its current market price. |
| **Effective Annual Rate (`EAR`)** | The true 1-year compound growth rate after accounting for intra-year compounding frequency (e.g., monthly or continuous). |
| **PVAF ($\text{PVAF}(r_p, n)$)** | Present Value of Annuity Factor — the total present value today of receiving one dollar at the end of each of the next $n$ periods at rate $r_p$. |
| **Macaulay Duration (`D`)** | The present-value-weighted average time (in years) until a bondholder recovers all cash flows — the economic "center of mass" of the bond. |
| **Modified Duration (`MD`)** | The linear percentage change in a bond's price for a 1% (100 bps) change in yield ($MD = \frac{D}{1 + y/m}$). |
| **Convexity (`C`)** | The curvature (second derivative) of the Price-Yield curve, measuring how fast a bond's duration increases as yields fall (always positive and beneficial for option-free bonds). |
| **DV01** | Dollar Value of an 01 — the approximate dollar change in a bond's price caused by a 1-basis-point ($0.01\%$) shift in yield. |
| **Yield Spread** | The raw difference between a corporate bond's YTM and a comparable-maturity Treasury bond's YTM, compensating for credit and liquidity risk. |
| **Option-Adjusted Spread (`OAS`)** | The constant spread added to a benchmark curve so a bond *with embedded options* (callable/putable) matches its market price after stripping out option value. |

## 2. Market Risk, Value-at-Risk & Regulatory Capital
| Term / Symbol | One-Sentence Direct Definition |
| :--- | :--- |
| **Value-at-Risk (`VaR`)** | The maximum dollar loss a portfolio is expected NOT to exceed over a given horizon $T$ at a specified confidence level $X\%$ (i.e., the $X$-th percentile of the loss distribution). |
| **Daily Earnings at Risk (`DEAR`)** | Simply the 1-day VaR of a portfolio ($T = 1$ day). |
| **Marginal VaR ($\Delta VaR_i$)** | The extra dollars of portfolio VaR added by investing one additional dollar into asset $i$ (guides which asset to sell to cut risk fastest). |
| **Component VaR ($CVaR_i$)** | The exact dollar share of total portfolio VaR contributed by asset $i$, constructed so all Component VaRs sum to 100% of total $VaR_p$. |
| **Technical Insolvency** | The event where asset value falls below fixed liabilities ($\text{Equity} < 0$), wiping out shareholders' equity cushion. |
| **RiskMetrics Model** | J.P. Morgan's parametric VaR framework assuming linear risk-factor sensitivity and normally distributed market factor changes. |
| **Historical Simulation** | A non-parametric VaR method that replays the actual past $N$ days (typically 500) of market percentage changes directly on today's portfolio. |
| **Window Effect** | The abrupt artificial drop in Historical Simulation VaR on the exact day a severe past crisis observation rolls out of the fixed rolling lookback window. |
| **Monte Carlo Simulation** | A simulation VaR method that draws thousands of synthetic correlated factor scenarios (via covariance/Cholesky) and revalues the portfolio in each scenario. |
| **Vertical / Horizontal Disallowance** | Extra BIS standardized capital charges penalizing imperfect hedging between different issuers in the *same* maturity bucket (vertical) or across *different* maturities (horizontal). |

## 3. Credit Risk, RAROC & Default Probability Models
| Term / Symbol | One-Sentence Direct Definition |
| :--- | :--- |
| **Default Risk vs. Spread Risk** | Default risk is the borrower failing to pay promised cash flows; spread risk is a bond's market price falling because the issuer's credit quality/rating deteriorates. |
| **PD, LGD & EAD** | **PD** = probability of default over a horizon; **LGD** = fraction of exposure lost given default ($1 - R$); **EAD** = total dollar exposure at risk when default occurs. |
| **Expected Loss (`EL`)** | The average predictable credit loss ($EL = PD \times LGD \times EAD$), priced into loan spreads and deducted from Net Income. |
| **Economic Capital (`EC` / `CaR`)** | The equity buffer a bank must hold to survive extreme *unexpected* credit losses up to a target confidence level (e.g., 99.98% for an AA rating). |
| **RAROC** | Risk-Adjusted Return on Capital — 1-year net loan income (after EL and tax) divided by Economic Capital / Capital at Risk; loan is approved iff $\text{RAROC} \ge \text{Hurdle Rate}$. |
| **Cumulative PD ($cp(t)$)** | The unconditional probability that a borrower defaults at *any* time on or before year $t$: $\Pr(\tau \le t)$. |
| **Marginal PD ($p(s, t)$)** | The *conditional* probability of defaulting during period $(s, t]$ given the borrower survived strictly past time $s$: $\Pr(s < \tau \le t \mid \tau > s)$. |
| **Forward Rate ($f_{1,t}$)** | The annualized future interest rate locked in today (via no-arbitrage spot rates) for borrowing/lending from Year 1 to Year $t$. |
| **$\mathbb{P}$ vs. $\mathbb{Q}$ Measure** | $\mathbb{P}$ is the *real-world* historical probability measure (for risk measurement); $\mathbb{Q}$ is the *risk-neutral* market-implied measure (for pricing — embeds risk/liquidity premiums, so $PD^{\mathbb{Q}} \gg PD^{\mathbb{P}}$). |
| **Compensating Balance (`b`) & `RR`** | $b$ is the loan fraction the borrower must keep deposited at the bank (raising gross return $k$); $RR$ is the central-bank reserve slice frozen from $b$ (lowering $k$). |
| **Altman's Z-Score / Logit / MMR** | **Z-Score** combines 5 accounting ratios into a default risk index; **Logit** transforms any discriminant score into a $(0,1)$ probability; **MMR** estimates marginal default rates from historical bond cohorts. |

## 4. Financial Institutions, ALM, Risk Taxonomy & Money Markets
| Term / Symbol | One-Sentence Direct Definition |
| :--- | :--- |
| **Broker vs. Asset Transformer** | A **Broker** connects buyers/sellers and monitors borrowers without altering claims; an **Asset Transformer** buys risky primary securities and issues safer, liquid secondary securities (e.g., deposits, ETFs). |
| **Asset-Liability Management (`ALM`)** | Coordinating the maturities, durations, and currencies of a bank's assets and liabilities to control risk while keeping a healthy capital surplus. |
| **Refinancing vs. Reinvestment Risk** | **Refinancing risk** occurs when Asset Maturity $>$ Liability Maturity (hurt if rates rise); **Reinvestment risk** occurs when Liability Maturity $>$ Asset Maturity (hurt if rates fall). |
| **Banking Book vs. Trading Book** | **Banking book** holds illiquid long-term loans/deposits (investment portfolio); **Trading book** holds liquid market-traded securities and derivatives marked-to-market daily. |
| **Firm-Specific / Contagion / Systematic** | **Firm-specific** = single-borrower project risk (diversifiable); **Contagion** = domino defaults across linked firms (partially diversifiable); **Systematic** = macro recession risk (**NOT** diversifiable). |
| **Off-Balance-Sheet (`OBS`) Risk** | Contingent exposures (e.g., futures, loan commitments) absent from today's balance sheet until a triggering event occurs, used to avoid regulatory capital costs. |
| **Liquidity / Insolvency / Sovereign Risk** | **Liquidity** = forced fire-sale from sudden withdrawals; **Insolvency** = insufficient capital to absorb asset drops; **Sovereign** = foreign government interference blocking repayment. |
| **Net Regulatory Burden** | The private cost regulations impose on an FI (e.g., lost loan profits) minus the private benefit regulations provide (e.g., institutional safety and stability). |
| **LIBOR / Eff. Fed Funds / GCF-Repo** | **LIBOR** = unsecured, polled interbank quote; **Eff. Fed Funds** = unsecured, transacted overnight Fed-reserve rate; **GCF-Repo** = **secured** (Treasury/Agency collateral), transacted overnight rate. |


---

# EXTRA DEEP-THINKING & CROSS-TOPIC VARIATIONS (Beyond HW & Mock)
*(Short, zero-fluff questions strictly within the DSC 4107 syllabus — designed to test **deep understanding**, **formula inversions**, **paradoxes**, and **cross-topic combinations** that catch students who only memorized HW/Mock templates.)*

---

## Group 1 — Deep Bond, Duration, Convexity & ALM Combinations

- **T1 (Zero-Coupon Shortcut via Supp Eq. 13):** A 5-year zero-coupon bond is compounded semi-annually ($m=2$) at $y = 6\%$. Without building a 10-row table, find its exact $D$, $MD$, and Convexity $C$.
  - **Solution:** Single cash flow at $t = N = 5 \implies D = \mathbf{5.000\text{ yrs}}$; $MD = \frac{5}{1 + 0.06/2} = \frac{5}{1.03} = \mathbf{4.854\text{ yrs}}$; by Supp Eq. 13, $C = MD \cdot \frac{N + 1/m}{1 + y/m} = \frac{5 \times 5.5}{1.03^2} = \mathbf{25.92\text{ yrs}^2}$. *(Tests if you recognize the single-cash-flow collapse of all three formulas!)*

- **T2 (Equal Duration, Different Convexity — Dominance Test):** Bond A (5-yr zero-coupon) and Bond B (10-yr coupon bond) have the **exact same** $MD = 5.0$, but Bond B has higher cash-flow dispersion ($C_B > C_A$). If yields jump **up** $+150\text{ bps}$ OR fall **down** $-150\text{ bps}$, which bond outperforms in each case?
  - **Solution:** **Bond B outperforms in BOTH directions.** $-MD \cdot \Delta y$ is identical for both, while $+\frac{1}{2}C(\Delta y)^2 > 0$ for any $\Delta y$: higher convexity means Bond B falls *less* when yields rise AND gains *more* when yields fall.

- **T3 (Maturity Match $\neq$ Duration Match — Cross-Topic ALM + Bonds):** A bank funds a 3-year coupon bond ($D_A = 2.75\text{ yrs}$) with a 3-year zero-coupon deposit ($D_L = 3.00\text{ yrs}$) of equal value. Maturities match ($3 = 3$). What happens to bank equity if interest rates **fall** sharply?
  - **Solution:** **Bank equity falls (loss).** Even though maturities match, $D_L > D_A$ means liabilities are more rate-sensitive than assets (effective reinvestment exposure): when yields drop, liability present value rises *more* than asset value. True immunization requires matching **Duration**, not maturity.

---

## Group 2 — Deep VaR, Hedging, Simulation & BIS Variations

- **T4 (Unsolved Slide Exercise — Multi-Day VaR with Non-Zero Mean):** Daily portfolio loss is i.i.d. normal with $L_1 \sim \mathcal{N}(\mu = \$10\text{k},\, \sigma = \$100\text{k})$. Find the 9-day 95% VaR ($z_{95\%} = 1.6449$). Why is multiplying 1-day VaR by $\sqrt{9} = 3$ wrong?
  - **Solution:** $L_9 \sim \mathcal{N}(9\mu,\, 9\sigma^2) \implies \text{VaR}_9 = 9(\$10\text{k}) + 1.6449(\$100\text{k})\sqrt{9} = \mathbf{\$583{,}500}$. Multiplying 1-day VaR ($\$174.49\text{k}$) by $\sqrt{9}$ gives $\$523{,}500$ — **wrong** because $\mu$ scales by $T$ while $\sigma$ scales by $\sqrt{T}$!

- **T5 (Negative Marginal & Component VaR — Hedging Asset):** A portfolio holds $\$2\text{M}$ in Stock A ($\sigma_A = 2\%$) and $\$1\text{M}$ in Hedge B ($\sigma_B = 2\%$) with $\rho_{AB} = -0.80$. Find the sign of $\text{Cov}(r_B, r_p)$ and $\Delta VaR_B^{(\$)}$. To reduce portfolio VaR, should you **buy** or **sell** Hedge B?
  - **Solution:** $w_A = \frac{2}{3}, w_B = \frac{1}{3} \implies \text{Cov}(r_B, r_p) = \frac{1}{3}(0.02)^2 + \frac{2}{3}(-0.80)(0.02)^2 = \mathbf{-8.0 \times 10^{-5} < 0}$, so $\Delta VaR_B^{(\$)} = -0.02081 < 0$ (and $CVaR_B = -\$20{,}810 < 0$, while $CVaR_A + CVaR_B = \$83{,}230 - \$20{,}810 = \$62{,}420 = VaR_p$). Because $\Delta VaR_B < 0$, **buying more** of Hedge B *reduces* total VaR!

- **T6 (Bond DEAR via RiskMetrics — Cross-Topic Duration + VaR):** A bond portfolio worth $\$10\text{M}$ has $MD = 4.5\text{ yrs}$. Daily yield change follows $\Delta y \sim \mathcal{N}(0,\, \sigma_y = 8\text{ bps})$. Compute the 1-day 99% DEAR ($z_{99\%} = 2.3263$).
  - **Solution:** Linear RiskMetrics loss is $L = -\Delta P \approx P \cdot MD \cdot \Delta y \implies \sigma_L = \$10\text{M} \times 4.5 \times 0.0008 = \$36{,}000$. Thus $\text{DEAR}_{99\%} = 2.3263 \times \$36{,}000 = \mathbf{\$83{,}750}$. *(Shows directly how Module 2 $MD$ plugs into Module 3 RiskMetrics!)*

- **T7 (Market-Neutral Equity Book under BIS Standardized Capital):** A bank is **Long $\$50\text{M}$** in Stock X and **Short $\$50\text{M}$** in Stock Y (Net $= \$0$). Is its BIS standardized equity capital charge $\$0$?
  - **Solution:** **No — $\$4.000\text{M}$.** Systematic $= 8\% \times |\text{Net}| = 8\% \times \$0 = \$0$, **but** unsystematic $= 4\% \times \text{Gross} = 4\% \times (|\$50\text{M}| + |-\$50\text{M}|) = \mathbf{\$4.000\text{M}}$ (firm-specific X vs. Y divergence is unhedged!).

- **T8 (Empirical Percentiles S1 vs. S2 vs. S3 — Small-Sample Conservatism):** Given $n=10$ sorted P&Ls with $x_1 = -\$1000$ and $x_2 = -\$800$, which definition (S1, S2, or S3) gives the **largest (most conservative)** 90% DEAR, and why do they converge for large $n$?
  - **Solution:** At $p = 0.10$: **S1** gives $\text{DEAR} = \$1000$ ($x_1$, **most conservative**); **S2** gives $\$980$ ($r = 1.1$); **S3** gives $\$820$ ($l = 1.9$, least conservative). As $n \to \infty$, the $\pm 1$ difference between $np$, $p(n+1)$, and $p(n-1)+1$ vanishes relative to $n$.

---

## Group 3 — Deep Credit Risk, RAROC, Loan Return & Crisis Synthesis

- **T9 (The Recovery-Rate Paradox in Risk-Neutral PD):** Two 1-year bonds have the **exact same** market yields ($S_{rf} = 3\%$, $S_d = 6\%$). Bond 1 has recovery $R_1 = 0\%$ while Bond 2 has $R_2 = 50\%$. Which bond has the **higher** implied default probability $cp(1)$, and why?
  - **Solution:** **Bond 2 ($R = 50\%$) has DOUBLE the implied PD!** From $cp(1) = \frac{1 - 1.03/1.06}{1 - R}$: Bond 1 $\implies \mathbf{2.830\%}$; Bond 2 $\implies \mathbf{5.660\%}$. Intuition: if investors lose only half as much in default ($LGD = 50\%$ vs. $100\%$), default must be **twice as likely** to justify the exact same $3\%$ market spread!

- **T10 (Inverted Credit Curve & Forward Rates):** A distressed B-rated borrower has an **inverted** spot curve: $S_1 = 12\%$, $S_2 = 10\%$. Find $f_{1,2}$ and interpret why it sits below $S_2$.
  - **Solution:** $f_{1,2} = \frac{(1.10)^2}{1.12} - 1 = \mathbf{8.036\%} < S_2 < S_1$. On a downward-sloping curve, the Year-2 forward rate must lie *below* the 2-year average $S_2$ — reflecting acute short-term default stress in Year 1 that eases if the firm survives into Year 2.

- **T11 (Eliminating Reserve Requirement in Loan Return):** A bank charges $10\%$ compensating balance ($b = 0.10$) under $RR = 10\%$. If the central bank eliminates reserves ($RR: 10\% \to 0\%$), what happens to net cash lent $D^*$ and gross return $k$?
  - **Solution:** Net outlay factor $1 - b(1 - RR)$ drops from $0.91$ to $\mathbf{0.90}$, so **$D^*$ falls** (less cash frozen at the central bank) and **gross return $k$ rises** by $\frac{0.91}{0.90} = +1.111\%$ (more return per actual dollar disbursed).

- **T12 (Scale-Invariance of RAROC):** If a bank **doubles** a loan's principal ($EAD \to 2\times EAD$) while keeping all rates/percentages ($r_{\text{lend}}, \text{FTP}, \text{Fee}, \text{OPEX}, PD, LGD, \text{Dur}, \Delta R, T$) constant, what happens to RAROC?
  - **Solution:** **RAROC is 100% unchanged.** Both numerator ($\text{NI}_{\text{after-tax}} \propto EAD$) and denominator ($\text{CaR} \propto EAD$) double together, so $EAD$ cancels cleanly. RAROC is a scale-free return-per-unit-risk metric — only spreads, fees, $PD/LGD$, Duration, $\Delta R$, or taxes move it.

- **T13 (Logit Inflection Point & Stock Crash Impact on Altman Z):** In $P_c = \frac{1}{1 + e^{DS+c}}$, what $DS$ gives $P_c = 50\%$? If a borrower's stock price crashes $50\%$, which Altman Z ratio ($X_1\text{--}X_5$) drops, and which way do $Z$ and $P_c$ move?
  - **Solution:** $P_c = 0.50 \iff e^{DS+c} = 1 \iff \mathbf{DS = -c}$. A stock crash cuts **$X_4$** ($\text{Market Value of Equity}/\text{Book Value of Long-Term Debt}$, weight $0.6$) $\implies Z$ **falls** $\implies$ Logit $P_c$ **rises** (higher default probability).

- **T14 (All-Modules Crisis Synthesis — Sudden $+200\text{ bps}$ Rate Hike):** A bank holds 5-year fixed-rate corporate loans funded by 3-month deposits. The central bank hikes rates by $+200\text{ bps}$. Name the **3 interacting risk channels** that hit solvency simultaneously.
  - **Solution:** (1) **Refinancing & Duration Loss (Mod 1 & 2):** Short-term deposit rollover costs jump while fixed-rate loan values drop ($\Delta P/P \approx -MD\cdot \Delta y$); (2) **Positive Risk Interaction into Credit Risk (Mod 1 & 4):** Higher rates strain borrowers, raising $PD$ and widening credit spreads (combined loss $>$ sum of standalone losses); (3) **Liquidity & Leveraged Insolvency (Mod 1 & 3):** Asset losses hit Equity 1-for-1 ($\Delta\text{Equity} = \Delta\text{Asset}$), risking depositor runs (fire-sales) and $\text{Equity} < 0$.
