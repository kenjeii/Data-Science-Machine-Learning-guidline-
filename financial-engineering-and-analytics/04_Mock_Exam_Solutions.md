# DSC 4107 / SDSc 4107 — Mock Examination Full Verified Solutions
### *(Study-Ready Format: Explicit Formulas, Symbol Definitions & Step-by-Step Scientific Calculator Workings)*

*(All numerical steps verified in Python with full intermediate precision; final answers rounded to 4 significant figures unless specified otherwise.)*

---

## SECTION A: MCQ ANSWER KEY & BRIEF EXPLANATIONS

| Q | Ans | Explanation |
| :-: | :-: | :--- |
| **1** | **C** | Government bonds are issued by the national Treasury (e.g., UK HM Treasury, US Dept. of Treasury), not central banks (Fed), securities regulators (SEC), or stock exchanges (HKEX). |
| **2** | **B** | Sell side = brokers, dealers, investment banks; Buy side = mutual funds, pension funds, insurers, hedge funds, corporations, endowments; Middle side = central banks & regulators. |
| **3** | **C** | $\text{Liab Mat (2 yr)} > \text{Asset Mat (1 yr)} \implies$ **Reinvestment risk**. Yr 1 profit $= (7\% - 6\%)\times 100\text{M} = +\$1\text{M}$. Yr 2 profit $= (c - 6\%)\times 100\text{M}$. Total 2-yr profit $= (c - 5\%)\times 100\text{M} < 0 \iff c < 5.0\%$. |
| **4** | **A** | **FALSE.** Diversification removes firm-specific credit risk (and part of contagion risk), but **systematic credit risk cannot be diversified away**. |
| **5** | **C** | 10-yr UST is THE benchmark, underwritten by 22 Primary Dealers. (A is T-notes; B is wrong—callables have higher yield than bullets; D is wrong—FRNs index to 13-week T-bill auction high rate.) |
| **6** | **B** | Effective FF = unsecured, transaction-based, Fed-backed risk-free; GCF-Repo = secured, transaction-based. (In LIBOR swaps, fixed is semi-annual `30/360`; CME Eurodollar is $\$25/\text{bp}$.) |
| **7** | **B** | Monthly: $(1 + 0.12/12)^{12} - 1 = 12.6825\% \approx 12.68\%$. Continuous: $e^{0.12} - 1 = 12.7497\% \approx 12.75\%$. |
| **8** | **B** | Nominal yield spread ignores (1) term structure / intermediate CF differences, and (2) embedded optionality (which OAS addresses). |
| **9** | **C** | Price–Yield curve is convex to origin, lying strictly above the duration tangent line, so $+\frac{1}{2}C(\Delta y)^2 > 0$ always helps option-free bondholders. (Zero-coupon $D=N$; $MD = D/(1+y/m) < D$.) |
| **10** | **A** | $n=8, p=0.25$: S1: $np=2 \implies x_2 = -30$. S2: $r=0.25(9)=2.25 \implies -30 + 0.25(-20-(-30)) = -27.5$. S3: $l=0.25(7)+1=2.75 \implies -30 + 0.75(10) = -22.5$. |
| **11** | **C** | $E(X_1)=0$, $E(X_1 X_2)=E(X_1^3)=0 \implies \text{Cov}=0$ (uncorrelated), yet $X_2 = X_1^2$ is deterministically dependent on $X_1$. |
| **12** | **A** | Square-root-of-time holds iff daily losses are i.i.d. normal with **zero mean** ($\mu=0$). |
| **13** | **B** | Exact match from Lecture 3 slides 50, 56, 60. |
| **14** | **B** | FX: $8\% \times \max(150, 220) = 8\% \times 220 = \$17.60\text{M}$. Equities: $\text{Gross} = 60+40=100$, $|\text{Net}| = |60-40|=20 \implies 4\%(100)+8\%(20) = 4.0 + 1.6 = \$5.60\text{M}$. |
| **15** | **B** | Vertical disallowance = imperfect offset of long/short in the **same time band**; General market risk weight $= MD \times E(\Delta R)$. |
| **16** | **B** | $k = \frac{of + BR + m}{1 - b(1-RR)}$. Setting $RR = 0$ shrinks denominator from $1-b(1-RR)$ to $1-b$, **increasing $k$**. |
| **17** | **B** | $Z = 1.2(0.10) + 1.4(0.15) + 3.3(0.10) + 0.6(0.80) + 1.0(1.20) = 0.12 + 0.21 + 0.33 + 0.48 + 1.20 = 2.34$. Since $1.81 \le 2.34 \le 2.99$, **Indeterminate (grey zone)**. |
| **18** | **B** | As $DS \to +\infty$, $e^{DS+c} \to +\infty \implies P_c \to 0$; parameter $c$ is estimated by **MLE**. |
| **19** | **D** | $\alpha = 1 - 0.02\% = 99.98\%$ (Lecture 4 Slide 46). |
| **20** | **C** | Corporate spreads include credit risk premium + liquidity premium $\implies PD^{\mathbb{Q}} \gg PD^{\mathbb{P}}$, causing Credit VaR and EL to be **overestimated**. |

---

## SECTION B: LONG QUESTION SOLUTIONS

---

### Solution to Long Question 1: Bond Valuation (10 Marks)

**Key Symbols & General Fixed-Income Formulas Used in Q1:**
- $F = \$1,000$: Face Value (Par Value) repaid at maturity.
- $N = 4\text{ years}$: Maturity in years.
- $y = 6\% = 0.06$: Annualized market Yield to Maturity (YTM).
- $c$: Annualized coupon rate; $m$: Number of coupon payments per year.
- $n = m \times N$: Total number of payment periods; $r_p = y / m$: Discount rate per period; $C_{\text{per}} = \frac{c \times F}{m}$: Coupon paid each period.
- **General Bond Price Formula (sum of discounted cash flows):**
  $$P = \sum_{k=1}^{n} \frac{C_{\text{per}}}{(1 + r_p)^k} + \frac{F}{(1 + r_p)^n}$$
- **What is $\text{PVAF}(r_p, n)$?** It stands for **Present Value of Annuity Factor** — the algebraic sum of a geometric series that lets you sum all $n$ equal coupon discount factors in one step on a normal scientific calculator:
  $$\text{PVAF}(r_p, n) = \sum_{k=1}^{n} \frac{1}{(1 + r_p)^k} = \frac{1 - (1 + r_p)^{-n}}{r_p}$$
  Using this shortcut, the general fixed-coupon bond price becomes:
  $$P = C_{\text{per}} \times \underbrace{\frac{1 - (1 + r_p)^{-n}}{r_p}}_{\text{PVAF}(r_p,\, n)} + F \times \underbrace{(1 + r_p)^{-n}}_{\text{Principal DF}}$$

---

#### (a) 8% Annual Coupon Bond
- **Parameters:** $F = \$1,000$, $N = 4$, $m = 1 \implies n = 4$, $r_p = y = 0.06$, $c = 8\% \implies C_{\text{per}} = 0.08 \times 1000 = \$80$.
- **Formula:**
  $$P = \sum_{t=1}^{4} \frac{C}{(1+y)^t} + \frac{F}{(1+y)^4} = C \times \frac{1 - (1+y)^{-N}}{y} + F(1+y)^{-N}$$
- **Step-by-Step Calculation:**
  1. Discount factor for Year 4: $(1.06)^{-4} = \frac{1}{1.262477} = 0.792094$
  2. Present Value of Annuity Factor: $\text{PVAF}(0.06, 4) = \frac{1 - 0.792094}{0.06} = \frac{0.207906}{0.06} = 3.465106$
  3. Substitute into bond price formula:
     $$P = 80(3.465106) + 1000(0.792094) = 277.208449 + 792.093663 = \$1,069.3021$$
     *(Term-by-term check: $\frac{80}{1.06} + \frac{80}{1.06^2} + \frac{80}{1.06^3} + \frac{1080}{1.06^4} = 75.4717 + 71.1997 + 67.1695 + 855.4612 = \$1,069.3021$.)*
- **Final Answer (4 s.f.):** **$\$1,069$** *(Premium bond because $c = 8\% > y = 6\%$.)*

#### (b) 4-Year Zero-Coupon Bond
- **Parameters:** $F = \$1,000$, $c = 0\%$ ($C = 0$), $N = 4$, $y = 0.06$.
- **Formula:**
  $$P = \frac{F}{(1 + y)^N}$$
- **Calculation:**
  $$P = \frac{1000}{(1.06)^4} = \frac{1000}{1.262477} = \$792.0937$$
- **Final Answer (4 s.f.):** **$\$792.1$**

#### (c) 8% Semi-Annual Coupon Bond
- **Parameters:** $m = 2$ payments/yr $\implies$ total periods $n = N \times m = 4 \times 2 = 8$; semi-annual coupon $C_{\text{semi}} = \frac{0.08 \times 1000}{2} = \$40$; semi-annual discount rate $r_p = \frac{y}{m} = \frac{0.06}{2} = 0.03$ ($3\%$).
- **Formula:**
  $$P = C_{\text{semi}} \times \frac{1 - (1 + r_p)^{-n}}{r_p} + F(1 + r_p)^{-n}$$
- **Step-by-Step Calculation:**
  1. 8-period discount factor: $(1.03)^{-8} = \frac{1}{1.266770} = 0.789409$
  2. Present Value of Annuity Factor: $\text{PVAF}(0.03, 8) = \frac{1 - 0.789409}{0.03} = \frac{0.210591}{0.03} = 7.019692$
  3. Bond Price:
     $$P = 40(7.019692) + 1000(0.789409) = 280.787688 + 789.409234 = \$1,070.1969$$
- **Final Answer (4 s.f.):** **$\$1,070$**
- **Comparison:** **Higher** than part (a) ($\$1,070.20 > \$1,069.30$) because this is a **premium bond** ($c = 8\% > y = 6\%$); receiving the excess coupon ($c - y > 0$) earlier via semi-annual payments adds more present value than the higher effective annual discount rate removes from the principal.

#### (d) Continuous Compounding ($r = 6\%$, Annual 8% Coupon)
- **Parameters:** Continuously compounded rate $r = 0.06$; cash flows $CF_1 = CF_2 = CF_3 = \$80$, $CF_4 = \$1,080$ at times $t = 1, 2, 3, 4$.
- **Formula (continuous discount factor is $e^{-rt}$):**
  $$P = \sum_{t=1}^{N} CF_t \cdot e^{-rt} = 80 e^{-0.06(1)} + 80 e^{-0.06(2)} + 80 e^{-0.06(3)} + 1080 e^{-0.06(4)}$$
- **Step-by-Step Calculation:**
  - $e^{-0.06} = 0.941765 \implies 80 \times 0.941765 = 75.3412$
  - $e^{-0.12} = 0.886920 \implies 80 \times 0.886920 = 70.9536$
  - $e^{-0.18} = 0.835270 \implies 80 \times 0.835270 = 66.8216$
  - $e^{-0.24} = 0.786628 \implies 1080 \times 0.786628 = 849.5581$
  - $P = 75.3412 + 70.9536 + 66.8216 + 849.5581 = \$1,062.6745$
- **Final Answer (4 s.f.):** **$\$1,063$**

#### (e) Step-Up Coupon Bond (Discrete $y = 6\%$)
- **Cash Flows:** $CF_1 = 4\%(1000) = \$40$, $CF_2 = 6\%(1000) = \$60$, $CF_3 = 8\%(1000) = \$80$, $CF_4 = 10\%(1000) + 1000 = \$1,100$.
- **Formula (general unequal cash flows):**
  $$P = \sum_{t=1}^{4} \frac{CF_t}{(1 + y)^t} = \frac{CF_1}{1+y} + \frac{CF_2}{(1+y)^2} + \frac{CF_3}{(1+y)^3} + \frac{CF_4}{(1+y)^4}$$
- **Calculation:**
  $$P = \frac{40}{1.06} + \frac{60}{1.06^2} + \frac{80}{1.06^3} + \frac{1100}{1.06^4} = 37.7358 + 53.3998 + 67.1695 + 871.3030 = \$1,029.6082$$
- **Final Answer (4 s.f.):** **$\$1,030$**

#### (f) Solving for YTM Manually ($F = \$1,000$, $c = 5\% \implies C = \$50$, $N = 4$, $P_{\text{mkt}} = \$925$)
- **Implicit Pricing Equation to Solve for $y$:**
  $$P_{\text{mkt}} = \sum_{t=1}^{4} \frac{C}{(1+y)^t} + \frac{F}{(1+y)^4} \implies 925 = 50 \times \frac{1 - (1+y)^{-4}}{y} + 1000(1+y)^{-4}$$
- **Step 1 — Starting Guess Formula:**
  $$y_0 \approx \frac{C + \frac{F - P_{\text{mkt}}}{N}}{\frac{F + P_{\text{mkt}}}{2}} = \frac{50 + \frac{1000 - 925}{4}}{\frac{1000 + 925}{2}} = \frac{50 + 18.75}{962.5} = \frac{68.75}{962.5} = 0.07143 \ (7.143\%)$$
- **Step 2 — Bracket the Market Price ($\$925$) with Two Trial Rates ($y_1 = 7.20\%$ and $y_2 = 7.30\%$):**
  - At $y_1 = 7.20\%$: $(1.072)^{-4} = 0.757249$, $\text{PVAF} = \frac{1 - 0.757249}{0.072} = 3.371543$
    $$P(7.20\%) = 50(3.371543) + 1000(0.757249) = 168.5772 + 757.2490 = \$925.8166 > \$925$$
  - At $y_2 = 7.30\%$: $(1.073)^{-4} = 0.754428$, $\text{PVAF} = \frac{1 - 0.754428}{0.073} = 3.363997$
    $$P(7.30\%) = 50(3.363997) + 1000(0.754428) = 168.1999 + 754.4280 = \$922.6189 < \$925$$
- **Step 3 — Linear Interpolation Formula:**
  $$y \approx y_1 + \frac{P(y_1) - P_{\text{mkt}}}{P(y_1) - P(y_2)} \times (y_2 - y_1)$$
  $$y \approx 7.20\% + \frac{925.8166 - 925}{925.8166 - 922.6189} \times (7.30\% - 7.20\%) = 7.20\% + \frac{0.8166}{3.1977} \times 0.10\% = 7.2255\%$$
  *(Exact numerical root $= 7.22549\%$.)*
- **Final Answer (4 s.f.):** **$7.225\%$**

---

### Solution to Long Question 2: Duration, Convexity & Refinancing Risk (12 Marks)

**Problem Parameters & Symbol Definitions:**
- Face Value $F = \$100$, Maturity $N = 2\text{ years}$, Annual Coupon Rate $c = 8\%$ paid **semi-annually** ($m = 2$).
- Total periods $n = N \times m = 4$; semi-annual coupon $C_{\text{semi}} = \frac{0.08 \times 100}{2} = \$4$ at $k = 1, 2, 3$ and $CF_4 = \$4 + \$100 = \$104$.
- Time in years for period $k$: $t_k = k / m = k / 2$ ($0.5, 1.0, 1.5, 2.0\text{ yrs}$).
- Annual YTM $y = 6\% = 0.06 \implies$ semi-annual discount rate $r_p = y / m = 0.06 / 2 = 0.03$ ($3\%$).

---

#### (a) Cash Flow Table & Current Bond Price ($P_0$)
- **Formulas for Each Column:**
  - Discount Factor: $DF_k = \frac{1}{(1 + y/m)^k} = (1.03)^{-k}$
  - Present Value of Cash Flow $k$: $PV_k = CF_k \times DF_k$
  - Current Bond Price: $P_0 = \sum_{k=1}^{4} PV_k$

| $k$ | $t_k = k/2$ (yrs) | $CF_k$ (\$) | $DF_k = (1.03)^{-k}$ | $PV_k = CF_k \times DF_k$ (\$) | $t_k \times PV_k$ |
| :-: | :-: | :-: | :-: | :-: | :-: |
| 1 | 0.5 | 4 | 0.970874 | 3.883495 | 1.941748 |
| 2 | 1.0 | 4 | 0.942596 | 3.770384 | 3.770384 |
| 3 | 1.5 | 4 | 0.915142 | 3.660567 | 5.490850 |
| 4 | 2.0 | 104 | 0.888487 | 92.402653 | 184.805306 |
| **Total** | — | — | — | **$P_0 = 103.717098$** | **$196.008288$** |

- **PVAF Check for $P_0$:** $P_0 = 4 \times \frac{1 - 1.03^{-4}}{0.03} + 100(1.03)^{-4} = 4(3.717098) + 88.848705 = \$103.7171 \approx \mathbf{\$103.7}$.

#### (b) Exact Macaulay Duration ($D$) & Modified Duration ($D_{\text{mod}}$)
- **Macaulay Duration Formula** (PV-weighted average time to receive cash flows, in years):
  $$D = \frac{1}{P_0} \sum_{k=1}^{n} t_k \cdot PV_k$$
  - Substitution: $D = \frac{196.008288}{103.717098} = 1.889836 \approx \mathbf{1.8898\text{ years}}$ (4 d.p.).
- **Modified Duration Formula** (first-order linear percentage price sensitivity to yield changes):
  $$D_{\text{mod}} = \frac{D}{1 + y/m}$$
  - Substitution: $D_{\text{mod}} = \frac{1.889836}{1 + 0.06/2} = \frac{1.889836}{1.03} = 1.834792 \approx \mathbf{1.835}$.
- **Economic Meaning:** For every **$1\%$ ($100\text{ bps}$) increase** in market YTM, the bond's price will **decrease by approximately $1.835\%$** (and for every $1\%$ decrease in YTM, the price will rise by approximately $1.835\%$).

#### (c) Approximate Modified Duration ($\Delta y = \pm 10\text{ bps} = 0.001$)
- **Symbol Definitions:**
  - $\Delta y = 0.001$: Small parallel yield shift ($10\text{ bps} = 0.10\%$).
  - $P_+$: Bond price when yield **rises** to $y_+ = y + \Delta y = 6.1\%$ (semi-annual rate $r_+ = 0.061/2 = 0.0305$).
  - $P_-$: Bond price when yield **falls** to $y_- = y - \Delta y = 5.9\%$ (semi-annual rate $r_- = 0.059/2 = 0.0295$).
- **Formula (Centered Finite Difference):**
  $$\text{Approx. ModDur} = \frac{P_- - P_+}{2 \times P_0 \times \Delta y}$$
- **Step 1 — Compute $P_+$ and $P_-$ using $P = 4 \cdot \frac{1 - (1+r)^{-4}}{r} + 100(1+r)^{-4}$:**
  - $P_+(6.1\%)$: $(1.0305)^{-4} = 0.886764$, $\text{PVAF} = \frac{1 - 0.886764}{0.0305} = 3.712658 \implies P_+ = 4(3.712658) + 88.676392 = \$103.527025$.
  - $P_-(5.9\%)$: $(1.0295)^{-4} = 0.890214$, $\text{PVAF} = \frac{1 - 0.890214}{0.0295} = 3.721547 \implies P_- = 4(3.721547) + 89.021436 = \$103.907624$.
- **Step 2 — Substitute into Approx. ModDur Formula:**
  $$\text{Approx. ModDur} = \frac{103.907624 - 103.527025}{2 \times 103.717098 \times 0.001} = \frac{0.380599}{0.207434} = 1.834794 \approx \mathbf{1.835}$$
- **Comparison:** Matches exact $D_{\text{mod}} = 1.834792$ to 5 significant figures because $\Delta y = 10\text{ bps}$ is very small.

#### (d) Exact Convexity ($C$) & Approximate Convexity ($\Delta y = \pm 100\text{ bps} = 0.01$)
- **Part 1 — Exact Convexity Formula** (second-order curvature measure, in $\text{years}^2$):
  $$C = \frac{1}{P_0 \cdot m^2 \cdot (1 + y/m)^2} \sum_{k=1}^{n} PV_k \cdot (k^2 + k)$$
  - Numerator Sum (using $PV_k$ from table in part (a)):
    $$\sum_{k=1}^{4} PV_k(k^2+k) = 3.883495(1^2+1) + 3.770384(2^2+2) + 3.660567(3^2+3) + 92.402653(4^2+4)$$
    $$= 3.883495(2) + 3.770384(6) + 3.660567(12) + 92.402653(20) = 7.7670 + 22.6223 + 43.9268 + 1848.0531 = 1922.3691$$
  - Denominator: $P_0 \cdot m^2 \cdot (1+y/m)^2 = 103.717098 \times 2^2 \times (1.03)^2 = 103.717098 \times 4.2436 = 440.1338$
  - Exact Convexity:
    $$C = \frac{1922.3691}{440.1338} = 4.367692 \approx \mathbf{4.368}$$
- **Part 2 — Approximate Convexity Formula** (with $\Delta y = 100\text{ bps} = 0.01$, so $y_+ = 7\%$ and $y_- = 5\%$):
  $$\text{Approx. } C = \frac{P_- + P_+ - 2 P_0}{P_0 \cdot (\Delta y)^2}$$
  - $P_+(7\%)$ ($r_+ = 0.035$): $(1.035)^{-4} = 0.871442$, $\text{PVAF} = \frac{1-0.871442}{0.035} = 3.673079 \implies P_+ = 4(3.673079) + 87.144223 = \$101.836540$.
  - $P_-(5\%)$ ($r_- = 0.025$): $(1.025)^{-4} = 0.905951$, $\text{PVAF} = \frac{1-0.905951}{0.025} = 3.761974 \implies P_- = 4(3.761974) + 90.595064 = \$105.642961$.
  - Substitute into Approx. Convexity formula:
    $$\text{Approx. } C = \frac{105.642961 + 101.836540 - 2(103.717098)}{103.717098 \times (0.01)^2} = \frac{0.045305}{0.0103717} = 4.368046 \approx \mathbf{4.368}$$

#### (e) Price Change Under Large Yield Jump ($\Delta y = +250\text{ bps} = +0.025$)
- **What are $\Delta P$ and $\frac{\Delta P}{P}$?**
  - $\Delta P = P_{\text{new}} - P_0$ is the **dollar change** in the bond's price when yield shifts by $\Delta y$.
  - $\frac{\Delta P}{P} = \frac{P_{\text{new}} - P_0}{P_0}$ is the **percentage (relative) change** in the bond's price.
- **1. Duration-Only Model (1st-order Taylor approximation):**
  - **Formula:** $\displaystyle \frac{\Delta P}{P} \approx -D_{\text{mod}} \times \Delta y$
  - **Substitution:** $\displaystyle \frac{\Delta P}{P} \approx -1.834792 \times 0.025 = -0.0458698 = \mathbf{-4.587\%}$
  *(In dollars: $\Delta P \approx -4.587\% \times \$103.7171 = -\$4.757$.)*
- **2. Duration + Convexity Model (2nd-order Taylor approximation):**
  - **Formula:** $\displaystyle \frac{\Delta P}{P} \approx -D_{\text{mod}} \times \Delta y + \frac{1}{2} \times C \times (\Delta y)^2$
  - **Substitution:**
    $$\frac{\Delta P}{P} \approx -1.834792(0.025) + \frac{1}{2}(4.367692)(0.025)^2 = -0.0458698 + 0.0013649 = -0.0445049 = \mathbf{-4.450\%}$$
    *(In dollars: $\Delta P \approx -4.450\% \times \$103.7171 = -\$4.616$. Actual repricing at $y = 8.5\%$ gives $\frac{\Delta P}{P} = -4.454\%$.)*
- **Graphical Explanation:** The true Price–Yield curve is **convex to the origin** and lies **strictly above** the linear duration tangent line everywhere except at $y_0$. Therefore, the convexity correction $+\frac{1}{2}C(\Delta y)^2$ is **always positive**: when yields rise, the bond loses **less** than Duration alone predicts; when yields fall, it gains **more**. Hence positive convexity is always beneficial to option-free bondholders.

#### (f) Interest Rate Mismatch Analysis
- **Risk Type:** Since $\text{Asset Maturity (2 yrs)} > \text{Liability Maturity (1 yr)}$, the bank faces **Refinancing Risk** (cost of rolling over short-term debt in Year 2 could rise above the fixed bond return).
- **Profit Formulas:**
  - Year-1 Net Profit: $\Pi_1 = (r_{\text{asset}} - r_{\text{loan},1}) \times \text{Principal} = (7.0\% - 5.5\%) \times \$50\text{M} = +\$0.75\text{M}$.
  - Year-2 Net Profit: $\Pi_2 = (7.0\% - r_2) \times \$50\text{M}$.
  - Cumulative 2-Year Profit: $\Pi_{\text{total}} = \Pi_1 + \Pi_2 = \big[(7.0\% - 5.5\%) + (7.0\% - r_2)\big] \times \$50\text{M} = (8.5\% - r_2) \times \$50\text{M}$.
- **Loss Condition:** $\Pi_{\text{total}} < 0 \iff 8.5\% - r_2 < 0 \iff \mathbf{r_2 > 8.50\%}$.

---

### Solution to Long Question 3: Equity VaR, Risk Decomposition & Stress Testing (14 Marks)

**Symbol Definitions:** Fixed debt $L = \$5{,}000{,}000$; Stock X ($30{,}000 \times \$100$, $\sigma_X = 0.018$); Stock Y ($50{,}000 \times \$80$, $\sigma_Y = 0.024$); correlation $\rho_{XY} = 0.35$; $\mu_X = \mu_Y = 0$; $z_{0.99} = 2.326348$; horizon $T = 10$ days.

#### (a) Total Assets, Equity, Weights & Portfolio Volatility ($\sigma_p$)
- **Balance Sheet Formulas:** $V_{\text{Asset}} = V_X + V_Y$, $V_{\text{Equity}} = V_{\text{Asset}} - L$, $w_i = V_i / V_{\text{Asset}}$.
  - $V_X = 30{,}000 \times \$100 = \$3{,}000{,}000$; $V_Y = 50{,}000 \times \$80 = \$4{,}000{,}000$.
  - $V_{\text{Asset}} = \mathbf{\$7{,}000{,}000}$; $V_{\text{Equity}} = \$7{,}000{,}000 - \$5{,}000{,}000 = \mathbf{\$2{,}000{,}000}$.
  - Weights: $w_X = \frac{3}{7} = 0.428571$, $w_Y = \frac{4}{7} = 0.571429$.
- **2-Asset Portfolio Volatility Formula:**
  $$\sigma_p = \sqrt{w_X^2 \sigma_X^2 + w_Y^2 \sigma_Y^2 + 2 w_X w_Y \rho_{XY} \sigma_X \sigma_Y}$$
  - $\sigma_p^2 = (3/7)^2(0.018)^2 + (4/7)^2(0.024)^2 + 2(3/7)(4/7)(0.35)(0.018)(0.024) = 0.000059510 + 0.000188082 + 0.000074057 = 0.000321649$
  - $\sigma_p = \sqrt{0.000321649} = 0.0179346 = \mathbf{1.793\%}$.

#### (b) 99% 10-Day Equity VaR & Margin Call Check
- **Formula (Square-Root-of-Time Rule, $\text{VaR}_{\text{Equity}} = \text{VaR}_{\text{Asset}}$ since $L$ is fixed):**
  $$\text{VaR}_{10\text{d}, 99\%} = V_{\text{Asset}} \times z_{0.99} \times \sigma_p \times \sqrt{10}$$
  - Calculation: $\text{VaR} = 7{,}000{,}000 \times 2.326348 \times 0.0179346 \times 3.162278 = \$923{,}557.18 \approx \mathbf{\$923{,}600}$.
- **Margin Call Trigger:** $25\% \times V_{\text{Equity}} = 0.25 \times \$2{,}000{,}000 = \$500{,}000$. Since $\$923{,}600 > \$500{,}000$ ($46.18\%$ of Equity), **YES, a margin call is triggered**.

#### (c) Marginal VaR & Component VaR
- **Step 1 — Asset-to-Portfolio Covariances:**
  - Formula: $\text{Cov}(r_X, r_p) = w_X \sigma_X^2 + w_Y \rho_{XY} \sigma_X \sigma_Y$ (and symmetrically for $Y$).
  - $\text{Cov}(r_X, r_p) = (3/7)(0.018)^2 + (4/7)(0.35)(0.018)(0.024) = 0.000225257$
  - $\text{Cov}(r_Y, r_p) = (4/7)(0.024)^2 + (3/7)(0.35)(0.018)(0.024) = 0.000393943$
- **Step 2 — Marginal VaR (both conventions shown clearly):**
  - **Per-Dollar Marginal VaR** (dollar VaR per $\$1$ invested): $\displaystyle \Delta VaR_i^{(\$)} = \frac{VaR_p}{V_{\text{Asset}} \cdot \sigma_p^2} \text{Cov}(r_i, r_p)$
    - $\Delta VaR_X^{(\$)} = \frac{923557.18}{7{,}000{,}000 \times 0.000321649}(0.000225257) = 0.092398 \approx \mathbf{0.09240}$ ($\$0.09240$ VaR per $\$1$ of X)
    - $\Delta VaR_Y^{(\$)} = \frac{923557.18}{7{,}000{,}000 \times 0.000321649}(0.000393943) = 0.161591 \approx \mathbf{0.1616}$ ($\$0.1616$ VaR per $\$1$ of Y)
  - **Fractional-Weight Marginal VaR:** $\displaystyle \Delta VaR_i^{(w)} = \frac{VaR_p}{\sigma_p^2}\text{Cov}(r_i, r_p) = V_{\text{Asset}} \cdot \Delta VaR_i^{(\$)}$
    - $\Delta VaR_X^{(w)} = \mathbf{\$646{,}800}$ (exact $\$646{,}785$); $\Delta VaR_Y^{(w)} = \mathbf{\$1{,}131{,}000}$ (exact $\$1{,}131{,}136$).
- **Step 3 — Component VaR & Additivity Check:**
  - Formula: $CVaR_i = V_i \cdot \Delta VaR_i^{(\$)} = w_i \cdot \Delta VaR_i^{(w)}$.
  - $CVaR_X = \$3{,}000{,}000 \times 0.0923979 = \$277{,}193.73 \approx \mathbf{\$277{,}200}$ ($30.01\%$)
  - $CVaR_Y = \$4{,}000{,}000 \times 0.1615909 = \$646{,}363.45 \approx \mathbf{\$646{,}400}$ ($69.99\%$)
  - **Verification:** $CVaR_X + CVaR_Y = \$277{,}193.73 + \$646{,}363.45 = \$923{,}557.18 = VaR_p$. $\checkmark$

#### (d) Trade Optimization (Selling \$250,000)
- **Rule:** Sell the stock with the **highest per-dollar Marginal VaR** ($\Delta VaR_Y^{(\$)} = 0.1616 > \Delta VaR_X^{(\$)} = 0.09240$) $\implies$ **Sell Stock Y**.
- **Formula:** $\Delta VaR \approx -\Delta W \times \Delta VaR_Y^{(\$)} = -\$250{,}000 \times 0.1615909 = -\$40{,}397.72 \approx \mathbf{-\$40{,}400}$ (vs only $-\$23{,}100$ for Stock X).

#### (e) Stress Test ($\rho_{XY} = 0.85, \sigma_Y = 4.5\%, \sigma_X = 1.8\%$)
- **Stressed Daily Volatility:**
  $$\sigma_{p,\text{stress}}^2 = (3/7)^2(0.018)^2 + (4/7)^2(0.045)^2 + 2(3/7)(4/7)(0.85)(0.018)(0.045) = 0.001057959 \implies \sigma_{p,\text{stress}} = 0.0325263 \ (3.253\%)$$
- **Stressed 99% 10-Day VaR:**
  $$\text{VaR}_{\text{stress}} = 7{,}000{,}000 \times 2.326348 \times 0.0325263 \times \sqrt{10} = \$1{,}674{,}970 \approx \mathbf{\$1{,}675{,}000}$$
- **Technical Insolvency Probability ($\text{Equity} < 0 \iff \text{Asset Loss} > V_{\text{Equity}} = \$2{,}000{,}000$):**
  - Insolvency return threshold: $R_{\text{thresh}} = -\frac{V_{\text{Equity}}}{V_{\text{Asset}}} = -\frac{2{,}000{,}000}{7{,}000{,}000} = -0.285714$.
  - 10-day stressed std dev: $\sigma_{10\text{d,stress}} = \sigma_{p,\text{stress}}\sqrt{10} = 0.0325263 \times 3.162278 = 0.102857$.
  - Formula: $\displaystyle z_{\text{insolv}} = \frac{R_{\text{thresh}} - 0}{\sigma_{10\text{d,stress}}} = \frac{-0.285714}{0.102857} = -2.777778$.
  - Probability (standard normal CDF): $\Pr(\text{Insolvency}) = \Phi(-2.7778) = 0.0027366 = \mathbf{0.2737\%}$.

#### (f) Two Reasons Historical/Normal VaR Fails Survival Risk
1. **Tail blindness & non-normality:** VaR says nothing about loss severity beyond the quantile (unlike Expected Shortfall) and assumes symmetric light-tailed normal returns, whereas crisis losses are **fat-tailed and right-skewed**.
2. **Regime breakdown:** Backward-looking calm-period volatilities and correlations fail in systemic crises when correlations spike toward $1$, volatility surges, and fire-sale liquidity losses occur.

---

### Solution to Long Question 4: Historical Sim, Monte Carlo & BIS Capital (10 Marks)

#### (a) 90% DEAR via Empirical Percentiles S1, S2, S3
- **Setup:** $n = 10$ sorted P&L outcomes ($x_1 = -420, x_2 = -310, \dots$ in $\$1,000\text{s}$). For $90\%$ confidence, loss tail probability is $p = 1 - 0.90 = 0.10$, and $\text{DEAR} = -\xi_{0.10}$.
- **Definition S1:** Formula $\xi_p = x_{np}$ (when $np$ is an integer).
  - $np = 10(0.10) = 1 \implies \xi_{0.10} = x_1 = -420 \implies \text{DEAR}_{\text{S1}} = \mathbf{\$420{,}000}$.
- **Definition S2:** Formula $r = p(n+1) = k + d \implies \xi_p = x_k + d(x_{k+1} - x_k)$.
  - $r = 0.10(11) = 1.1 \implies k = 1, d = 0.1 \implies \xi_{0.10} = -420 + 0.1(-310 - (-420)) = -409 \implies \text{DEAR}_{\text{S2}} = \mathbf{\$409{,}000}$.
- **Definition S3:** Formula $l = p(n-1) + 1 = k + d \implies \xi_p = x_k + d(x_{k+1} - x_k)$.
  - $l = 0.10(9) + 1 = 1.9 \implies k = 1, d = 0.9 \implies \xi_{0.10} = -420 + 0.9(-310 - (-420)) = -321 \implies \text{DEAR}_{\text{S3}} = \mathbf{\$321{,}000}$.

#### (b) Monte Carlo 2-Asset Correlated Normal Generation (Cholesky Formula)
- **Formulas** (given independent $z_1, z_2 \sim \mathcal{N}(0,1)$):
  $$x_1 = \mu_1 + \sigma_1 z_1, \qquad x_2 = \mu_2 + \sigma_2\!\left(\rho z_1 + \sqrt{1 - \rho^2}\, z_2\right)$$
- **Substitution** ($\mu_1=\mu_2=0, \sigma_1=0.02, \sigma_2=0.03, \rho=0.60, z_1=-1.20, z_2=0.50$):
  - $x_1 = 0 + 0.02(-1.20) = -0.0240 = \mathbf{-2.400\%}$.
  - $\sqrt{1 - \rho^2} = \sqrt{1 - 0.36} = \sqrt{0.64} = 0.80$.
  - $x_2 = 0 + 0.03\big[0.60(-1.20) + 0.80(0.50)\big] = 0.03(-0.72 + 0.40) = 0.03(-0.32) = -0.0096 = \mathbf{-0.9600\%}$.

#### (c) BIS Standardized Market Risk Capital
1. **FX Capital Charge:**
   - **Formula:** $\text{Cap}_{\text{FX}} = 8\% \times \max\!\left(\left|\sum \text{Long FX}\right|,\; \left|\sum \text{Short FX}\right|\right)$
   - Aggregate Long $= 120 + 80 = \$200\text{M}$; Aggregate Short $= 160 + 90 = \$250\text{M}$.
   - $\text{Cap}_{\text{FX}} = 8\% \times \max(\$200\text{M}, \$250\text{M}) = 8\% \times \$250\text{M} = \mathbf{\$20.00\text{M}}$.
2. **Equity Capital Charge:**
   - **Formula:** $\text{Cap}_{\text{Eq}} = 4\% \times \text{Gross Position} + 8\% \times |\text{Net Position}|$, where $\text{Gross} = \sum|L_i| + \sum|S_i|$ (unsystematic) and $\text{Net} = \sum L_i - \sum S_i$ (systematic).
   - Gross $= 50 + 30 + 40 + 25 = \$145\text{M} \implies \text{Unsystematic charge} = 4\% \times \$145\text{M} = \$5.80\text{M}$.
   - $|\text{Net}| = |(50 + 40) - (30 + 25)| = |90 - 55| = \$35\text{M} \implies \text{Systematic charge} = 8\% \times \$35\text{M} = \$2.80\text{M}$.
   - Total Equity Capital $= \$5.80\text{M} + \$2.80\text{M} = \mathbf{\$8.600\text{M}}$.

---

### Solution to Long Question 5: Loan Return, Altman Z/Logit & RAROC (12 Marks)

#### (a) Commercial Loan Return ($D = \$2\text{M}, BR+m = 11\%, of = 0.25\%, b = 8\%, RR = 10\%, q = 97\%, R = 40\%$)
- **Effective Cash Outlay Formula:** $D^* = D\big[1 - b(1 - RR)\big]$
  - $D^* = 2{,}000{,}000\big[1 - 0.08(1 - 0.10)\big] = 2{,}000{,}000(0.928) = \mathbf{\$1{,}856{,}000}$.
- **Default-Risk-Free Gross Return Formula (Saunders Eq. 3.4):** $\displaystyle k = \frac{of + (BR + m)}{1 - b(1 - RR)}$
  - $k = \frac{0.0025 + 0.11}{0.928} = 0.121228 = \mathbf{12.12\%}$.
- **Expected Return Formula:** $E(r) = q(1 + k) + (1 - q)R - 1$
  - $E(r) = 0.97(1.121228) + 0.03(0.40) - 1 = 1.087592 + 0.012 - 1 = 0.099592 = \mathbf{9.959\%}$.

#### (b) Altman's Z-Score & Logit Model
- **Altman Z-Score Formula:** $Z = 1.2 X_1 + 1.4 X_2 + 3.3 X_3 + 0.6 X_4 + 1.0 X_5$
  - $Z = 1.2(0.15) + 1.4(0.20) + 3.3(0.05) + 0.6(0.50) + 1.0(1.40) = 0.18 + 0.28 + 0.165 + 0.30 + 1.40 = \mathbf{2.325}$.
  - Classification: Since $1.81 \le 2.325 \le 2.99$, borrower is in the **Indeterminate (Grey) Zone**.
- **Logit PD Formula:** $\displaystyle P_c = \frac{1}{1 + e^{DS + c}}$ (with $DS = Z = 2.325, c = -2.5$)
  - $P_c = \frac{1}{1 + e^{2.325 - 2.5}} = \frac{1}{1 + e^{-0.175}} = \frac{1}{1 + 0.839457} = 0.543639 = \mathbf{54.36\%}$.

#### (c) RAROC Admission ($EAD = \$40\text{M}, \text{Dur} = 3.5, r = 7.70\%, \text{Fee} = 0.50\%, \text{FTP} = 5.80\%, \text{OPEX} = 0.25\%, PD = 1.50\%, LGD = 50\%, \Delta R = 2.20\%, T = 25\%, h = 16\%$)
- **Expected Loss:** $EL = PD \times LGD \times EAD = 0.015 \times 0.50 \times 40{,}000{,}000 = \mathbf{\$300{,}000}$.
- **Gross Spread/Fee/OPEX Income:** $(r_{\text{lend}} - \text{FTP} + \text{Fee} - \text{OPEX}) \times EAD = (7.70\% - 5.80\% + 0.50\% - 0.25\%) \times \$40\text{M} = 2.15\% \times \$40\text{M} = \$860{,}000$.
- **After-Tax Net Income:** $\text{NI}_{\text{after-tax}} = (\text{Gross Income} - EL)(1 - T) = (\$860{,}000 - \$300{,}000)(1 - 0.25) = \$560{,}000(0.75) = \mathbf{\$420{,}000}$.
- **Capital at Risk:** $\text{CaR} = EAD \times \text{Duration} \times \Delta R = 40{,}000{,}000 \times 3.5 \times 0.022 = \mathbf{\$3{,}080{,}000}$.
- **After-Tax RAROC:** $\displaystyle \text{RAROC} = \frac{\text{NI}_{\text{after-tax}}}{\text{CaR}} = \frac{\$420{,}000}{\$3{,}080{,}000} = 0.136364 = \mathbf{13.64\%} < 16.0\% \implies$ **REJECT**.

#### (d) Reaching the Exact 16.0% RAROC Hurdle ($h = 0.16$)
- First find required incomes at fixed $\text{CaR} = \$3{,}080{,}000$:
  - $\text{NI}_{\text{req}} = h \times \text{CaR} = 0.16 \times \$3{,}080{,}000 = \$492{,}800$
  - $\text{PreTax}_{\text{req}} = \frac{\text{NI}_{\text{req}}}{1 - T} = \frac{\$492{,}800}{0.75} = \$657{,}066.67$
1. **Max LGD:**
   - Formula: $EL_{\max} = \text{Gross Income} - \text{PreTax}_{\text{req}}$ and $LGD_{\max} = \frac{EL_{\max}}{PD \times EAD}$.
   - $EL_{\max} = \$860{,}000 - \$657{,}066.67 = \$202{,}933.33 \implies LGD_{\max} = \frac{202{,}933.33}{0.015 \times 40{,}000{,}000} = 0.338222 = \mathbf{33.82\%}$.
2. **Max Duration:**
   - Formula: $\text{CaR}_{\max} = \frac{\text{NI}_{\text{after-tax}}}{h}$ and $\text{Dur}_{\max} = \frac{\text{CaR}_{\max}}{EAD \times \Delta R}$.
   - $\text{CaR}_{\max} = \frac{\$420{,}000}{0.16} = \$2{,}625{,}000 \implies \text{Dur}_{\max} = \frac{2{,}625{,}000}{40{,}000{,}000 \times 0.022} = 2.982955 = \mathbf{2.983\text{ years}}$.
3. **Min Pre-Tax Warrant Income:**
   - Formula: $\Delta \text{Inc}_{\text{pre-tax}} = \text{PreTax}_{\text{req}} - \text{PreTax}_{\text{curr}} = \frac{\text{NI}_{\text{req}} - \text{NI}_{\text{after-tax}}}{1 - T}$.
   - $\Delta \text{Inc}_{\text{pre-tax}} = \$657{,}066.67 - \$560{,}000 = \$97{,}066.67 \approx \mathbf{\$97{,}070}$.

---

### Solution to Long Question 6: Risk-Neutral PD, Transition Matrix & Forward Pricing (12 Marks)

**Given:** 3-yr BB bond, $F = \$100$, annual coupon $C = \$7.50$, Recovery Rate $R = 35\% = 0.35$.

#### (a) Risk-Neutral Cumulative & Marginal Default Probabilities
- **Cumulative PD Formula (No-Arbitrage with Recovery $R$):**
  $$cp(N) = \frac{1 - \left(\frac{1 + S_{rf, N}}{1 + S_{BB, N}}\right)^N}{1 - R}$$
  - Year 1 ($N = 1$): $cp(1) = \frac{1 - \frac{1.025}{1.055}}{1 - 0.35} = \frac{1 - 0.9715640}{0.65} = \frac{0.0284360}{0.65} = 0.0437477 = \mathbf{4.375\%}$.
  - Year 2 ($N = 2$): $cp(2) = \frac{1 - \left(\frac{1.030}{1.066}\right)^2}{1 - 0.35} = \frac{1 - 0.9335983}{0.65} = \frac{0.0664017}{0.65} = 0.1021565 = \mathbf{10.22\%}$.
- **Year-2 Marginal PD Formula (from $1 - cp(2) = [1 - cp(1)][1 - p(1,2)]$):**
  $$p(1, 2) = \frac{cp(2) - cp(1)}{1 - cp(1)} = \frac{0.1021565 - 0.0437477}{1 - 0.0437477} = \frac{0.0584088}{0.9562523} = 0.0610809 = \mathbf{6.108\%}$$

#### (b) Transition Row Completion
- $\Pr(\text{BB} \to D) = cp(1) = 4.3748\% \rightarrow \mathbf{4.37\%}$ (rounded to 2 d.p.).
- Row sums to $100\%$: $\Pr(\text{BB} \to \text{BB}) = 100\% - (6.50\% + 9.20\% + 4.37\%) = \mathbf{79.93\%}$.

#### (c) & (d) Forward Rates at $T=1$ and Multi-State Year-1 Ex-Coupon Bond Prices
- **Forward Rate Formulas** (from $(1+S_1)(1+f_{1,t})^{t-1} = (1+S_t)^t$):
  $$f_{1,2} = \frac{(1 + S_2)^2}{1 + S_1} - 1, \qquad f_{1,3} = \sqrt{\frac{(1 + S_3)^3}{1 + S_1}} - 1$$
- **Year-1 Ex-Coupon Bond Price Formula** (2 remaining cash flows: $\$7.50$ at $T=2$, $\$107.50$ at $T=3$):
  $$P_{T=1} = \frac{7.50}{1 + f_{1,2}} + \frac{107.50}{(1 + f_{1,3})^2} \quad (\text{and in Default: } P_D = R \times F)$$

| Year-1 State | $f_{1,2}$ | $f_{1,3}$ | Year-1 Ex-Coupon Price $P_{T=1}$ (exact) | Final (4 s.f.) |
| :---: | :---: | :---: | :---: | :---: |
| **BBB** | $\frac{1.046^2}{1.038}-1 = \mathbf{5.406\%}$ | $\sqrt{\frac{1.054^3}{1.038}}-1 = \mathbf{6.209\%}$ | $\frac{7.5}{1.054062}+\frac{107.5}{1.062092^2} = \$102.4134$ | **$\$102.4$** |
| **BB** | $\frac{1.066^2}{1.055}-1 = \mathbf{7.711\%}$ | $\sqrt{\frac{1.075^3}{1.055}}-1 = \mathbf{8.514\%}$ | $\frac{7.5}{1.077115}+\frac{107.5}{1.085142^2} = \$98.2556$ | **$\$98.26$** |
| **B** | $\frac{1.094^2}{1.080}-1 = \mathbf{10.82\%}$ | $\sqrt{\frac{1.106^3}{1.080}}-1 = \mathbf{11.92\%}$ | $\frac{7.5}{1.108181}+\frac{107.5}{1.119234^2} = \$92.5836$ | **$\$92.58$** |
| **Default (D)** | — | — | $R \times F = 35\% \times \$100 = \$35.00$ | **$\$35.00$** |

#### (e) Expected Year-1 Bond Value & $\mathbb{P}$ vs $\mathbb{Q}$ Critique
- **Expected Value Formula:** $E[P_{T=1}] = \sum_{s} \Pr(\text{BB} \to s) \cdot P_{T=1}(s)$
  $$E[P_{T=1}] = 0.0650(102.4134) + 0.7993(98.2556) + 0.0920(92.5836) + 0.0437(35.00)$$
  $$= 6.6569 + 78.5357 + 8.5177 + 1.5295 = \$95.2398 \approx \mathbf{\$95.24}$$
- **Critique:** Substituting a **risk-neutral ($\mathbb{Q}$-measure)** default probability extracted from bond spreads into a **real-world ($\mathbb{P}$-measure)** historical transition matrix violates probability-measure consistency. $\mathbb{Q}$-measure PDs embed investors' risk aversion (systematic credit risk premium) and liquidity premiums on top of actual default risk, so $PD^{\mathbb{Q}} \gg PD^{\mathbb{P}}$. Using this hybrid matrix for risk management causes Expected Loss and Credit VaR to be **overestimated**.
