# DSC 4107 / SDSc 4107 — Financial Engineering and Analytics
## Comprehensive Final Examination Mock Paper

**Time Allowed:** 2 Hours *(Note: Section B includes 6 comprehensive long questions to cover 100% of examinable calculation topics. For strict 2-hour exam timing, complete Section A + any 4 questions from Section B; then finish the remaining 2 questions for complete coverage.)*  
**Permitted Materials:** One A4 double-sided cheatsheet + CityU-approved scientific calculator.  
**Important Instructions:**
1. Round all final numerical answers to **four significant figures** unless otherwise specified. Do **not** round intermediate results.
2. For all calculation questions, **write down the complete mathematical formula setup and key intermediate calculation steps** before reporting the final answer.

---

## SECTION A: MULTIPLE-CHOICE QUESTIONS (20 Questions × 2 Marks = 40 Marks)
*Choose the single best answer for each question.*

**Q1.** Which of the following institutions is responsible for **issuing** government bonds?  
A. US Securities and Exchange Commission (SEC)  
B. Federal Reserve Bank of New York  
C. UK HM Treasury  
D. Hong Kong Exchanges and Clearing Limited (HKEX)  

**Q2.** Which of the following correctly classifies financial market participants?  
A. Hedge funds and insurance companies belong to the Sell Side.  
B. Investment banks and market-making dealers belong to the Sell Side; mutual funds and pension funds belong to the Buy Side.  
C. The Hong Kong Monetary Authority (HKMA) and US SEC belong to the Buy Side.  
D. Commercial banks can act only as brokers and never as asset transformers.  

**Q3.** A financial institution borrows $\$100\text{M}$ via a 2-year fixed-rate loan at $6.0\%$ p.a. and invests the proceeds in a 1-year par bond yielding $7.0\%$ p.a. (annual compounding). Which risk does this FI primarily face, and what Year-2 bond reinvestment rate $c$ would cause the FI to incur a cumulative **2-year net loss**?  
A. Refinancing risk; $c > 8.0\%$  
B. Refinancing risk; $c < 5.0\%$  
C. Reinvestment risk; $c < 5.0\%$  
D. Reinvestment risk; $c < 6.0\%$  

**Q4.** Which statement about risks faced by financial institutions is **FALSE**?  
A. Through portfolio diversification, systematic credit risk can be completely eliminated.  
B. An off-balance-sheet item (such as a futures contract) only appears on the balance sheet when a contingent event or delivery occurs.  
C. To hedge both FX risk and foreign interest rate risk effectively, an FI must match both the amount and the duration of foreign assets and liabilities.  
D. If two risks are positively correlated, summing their individual risk effects underestimates their combined risk.  

**Q5.** Which statement regarding US Treasury and US Agency securities is **TRUE**?  
A. Treasury bills (T-bills) pay semi-annual fixed coupons and mature between 2 and 10 years.  
B. US Agency callable bonds typically trade at a lower yield than comparable Agency bullet bonds.  
C. The 10-year US Treasury yield is widely regarded as the primary interest rate benchmark, and US Treasuries are underwritten at auction by Primary Dealers.  
D. Floating-rate notes (FRNs) issued by the US Treasury are indexed to 3-month ICE LIBOR.  

**Q6.** Which of the following statements accurately compares **ICE LIBOR**, the **Effective Federal Funds Rate**, and **GCF-Repo**?  
A. LIBOR is secured and transaction-based, whereas GCF-Repo is unsecured and polled.  
B. Effective Fed Funds is unsecured and transaction-based (endorsed by the Fed as the risk-free rate), whereas GCF-Repo is secured by collateral (Treasuries, Agency Notes, or Agency MBS).  
C. In a standard USD fixed-for-floating LIBOR swap, both the fixed leg and the floating leg accrue on an `act/360` quarterly basis.  
D. A 1 basis point move in a CME Eurodollar (3-month LIBOR) futures contract ($\$1\text{M}$ notional) corresponds to a $\$100$ mark-to-market change.  

**Q7.** An investment pays a nominal interest rate of $12\%$ per annum. What are the Effective Annual Rates (EAR) under (i) monthly compounding and (ii) continuous compounding, respectively?  
A. $12.36\%$ and $12.55\%$  
B. $12.68\%$ and $12.75\%$  
C. $12.55\%$ and $12.68\%$  
D. $12.00\%$ and $12.75\%$  

**Q8.** What are the two principal weaknesses of measuring corporate bond credit/liquidity risk using the simple **nominal yield spread** ($\text{YTM}_{\text{corp}} - \text{YTM}_{\text{Treasury}}$)?  
A. It assumes continuous compounding and ignores accrued interest.  
B. It fails to account for the term structure of interest rates / intermediate cash-flow differences, and ignores any embedded optionality in the corporate bond.  
C. It can only be computed for zero-coupon bonds and is always negative for callable bonds.  
D. It double-counts recovery rates and requires Monte Carlo simulation.  

**Q9.** Which of the following statements about Duration and Convexity for an **option-free** coupon bond is **TRUE**?  
A. The Macaulay duration of a 5-year zero-coupon bond is strictly less than 5 years.  
B. Using Modified Duration alone always **overestimates** the bond's new price for any large interest rate change (up or down).  
C. Positive convexity is beneficial to bondholders both when yields rise (smaller price drop) and when yields fall (larger price gain) relative to the linear duration tangent.  
D. Modified Duration is strictly greater than Macaulay Duration whenever YTM $> 0$.  

**Q10.** Consider the following $n = 8$ sorted observations of a random variable $X$:  
$$\{-50,\; -30,\; -20,\; -10,\; 0,\; 15,\; 25,\; 40\}$$
What is the 25th percentile ($\xi_{0.25}$) under **Definition S1**, **Definition S2**, and **Definition S3**, respectively?  
A. S1: $-30$, S2: $-27.5$, S3: $-22.5$  
B. S1: $-30$, S2: $-22.5$, S3: $-27.5$  
C. S1: $-20$, S2: $-27.5$, S3: $-22.5$  
D. S1: $-30$, S2: $-25.0$, S3: $-20.0$  

**Q11.** Suppose $X_1$ takes values $-1, 0, 1$ with equal probability $1/3$, and $X_2 = X_1^2$. Which of the following is **TRUE**?  
A. $X_1$ and $X_2$ are positively correlated and independent.  
B. $\text{Cov}(X_1, X_2) = 0$, so $X_1$ and $X_2$ must be independent.  
C. $\text{Cov}(X_1, X_2) = 0$ (uncorrelated), yet $X_1$ and $X_2$ are **not** independent.  
D. $\text{Cov}(X_1, X_2) = 1/3$.  

**Q12.** Under what exact assumptions does the VaR Square-Root-of-Time Rule ($\text{VaR}_{N\text{-day}} = \text{DEAR} \times \sqrt{N}$) hold?  
A. Daily portfolio losses are independent, identically distributed (i.i.d.) normal random variables with **zero mean**.  
B. Daily portfolio losses follow any skewed distribution with positive autocorrelation.  
C. Daily portfolio losses are i.i.d. normal with any constant positive mean $\mu > 0$.  
D. Only when VaR is computed via Historical Simulation.  

**Q13.** Which of the following correctly matches each VaR methodology with its primary weakness?  
A. RiskMetrics: computationally slow; Historical Simulation: assumes symmetric normal distribution; Monte Carlo: window effect.  
B. RiskMetrics: assumes linear portfolio & symmetric normal losses (ignores right-skewed crisis tails); Historical Simulation: backward-looking & window effect; Monte Carlo: computationally slow for complex portfolios.  
C. RiskMetrics: cannot incorporate correlations; Historical Simulation: cannot handle options; Monte Carlo: requires at most 500 scenarios.  
D. All three methods produce identical VaR numbers for an option-heavy portfolio.  

**Q14.** Under the **BIS Standardized Approach**, a bank holds an FX book with Aggregate Long positions of $\$150\text{M}$ and Aggregate Short positions of $\$220\text{M}$, and an Equity book with Long stocks of $\$60\text{M}$ and Short stocks of $\$40\text{M}$. What are the required capital charges for FX and Equities, respectively?  
A. FX: $\$12.00\text{M}$; Equities: $\$4.00\text{M}$  
B. FX: $\$17.60\text{M}$; Equities: $\$5.60\text{M}$  
C. FX: $\$17.60\text{M}$; Equities: $\$8.00\text{M}$  
D. FX: $\$29.60\text{M}$; Equities: $\$5.60\text{M}$  

**Q15.** In the **BIS Standardized Approach** for Fixed Income market risk, what does a **vertical disallowance** capture, and how is the **general market risk weight** computed?  
A. Imperfect correlation across different maturity time zones; $\text{Weight} = \text{Macaulay Duration} \times \text{YTM}$.  
B. Imperfect hedging between long and short positions in the **same maturity bucket** (different issuers/instruments); $\text{Weight} = MD \times E(\Delta R)$.  
C. Default risk of Treasury bonds; $\text{Weight} = 8\%$.  
D. Foreign exchange translation risk; $\text{Weight} = 4\%$.  

**Q16.** For a single-name commercial loan with contractual rate $BR + m$, origination fee $of$, compensating balance $b$, and central bank reserve requirement $RR$, which statement is **TRUE**?  
A. Eliminating the compensating balance $b$ increases the FI's default-risk-free gross return $k$.  
B. Eliminating the reserve requirement $RR$ increases the FI's default-risk-free gross return $k$.  
C. Raising the credit margin $m$ always increases both $k$ and the borrower's survival probability $q$ simultaneously.  
D. Spread risk refers only to the borrower failing to repay principal at maturity.  

**Q17.** A corporate borrower has financial ratios $X_1 = 0.10$, $X_2 = 0.15$, $X_3 = 0.10$, $X_4 = 0.80$, $X_5 = 1.20$. Using Altman's Z-score ($Z = 1.2X_1 + 1.4X_2 + 3.3X_3 + 0.6X_4 + 1.0X_5$), what is the borrower's Z-score and risk classification?  
A. $Z = 1.72$; High default risk  
B. $Z = 2.34$; Indeterminate (grey zone) default risk  
C. $Z = 3.12$; Low default risk  
D. $Z = 2.34$; Low default risk  

**Q18.** In the Logit credit model $P_c = \frac{1}{1 + e^{DS + c}}$, what happens as the borrower's discriminant score $DS \to +\infty$, and how is the constant $c$ estimated?  
A. $P_c \to 1$; estimated by Ordinary Least Squares (OLS).  
B. $P_c \to 0$; estimated by Maximum Likelihood Estimation (MLE).  
C. $P_c \to 0.5$; set equal to $-3$ for all banks.  
D. $P_c \to +\infty$; estimated from Treasury spot rates.  

**Q19.** In the **RAROC** model taught in Lecture 4, a large international bank wants to maintain an **AA credit rating** (corresponding to a 1-year default probability of $0.02\%$). What confidence level $\alpha$ should it use to determine its Economic Capital?  
A. $95.00\%$  
B. $99.00\%$  
C. $99.90\%$  
D. $99.98\%$  

**Q20.** Compared to historical (real-world $\mathbb{P}$-measure) default probabilities, default probabilities extracted from corporate bond yield curves (risk-neutral $\mathbb{Q}$-measure) are generally:  
A. Lower, because corporate bond investors ignore systematic risk.  
B. Equal, by no-arbitrage pricing.  
C. Higher, because bond credit spreads also include a credit risk premium (risk aversion / systematic default clustering) and liquidity premium, causing credit VaR/EL to be **overestimated** if $\mathbb{Q}$-PDs are used for risk measurement.  
D. Higher, causing Expected Loss to be **underestimated**.  

---

## SECTION B: LONG CALCULATION & ANALYSIS QUESTIONS (6 Questions — Full Topic Mastery)

*Remember: Write complete formulas and key intermediate calculation steps. Keep full intermediate precision; round final answers to 4 significant figures unless stated otherwise.*

---

### Long Question 1: Bond Valuation Across Compounding & Cash-Flow Structures (10 Marks)
Consider a 4-year corporate bond with a Face Value of $\$1,000$. The current market requires a Yield to Maturity (YTM) of $6\%$ per annum for bonds with comparable risk.

- **(a)** Assume the bond pays a fixed **8% annual coupon**. Calculate its current market price. *(1.5 marks)*
- **(b)** If the bond is instead a 4-year **Zero-Coupon bond** (at $6\%$ YTM), calculate its current price. *(1.5 marks)*
- **(c)** Returning to the 8% coupon bond in (a), suppose coupons are now paid **semi-annually** ($m = 2$). Calculate its theoretical price and state whether it is higher or lower than your answer in (a), briefly explaining why. *(2 marks)*
- **(d)** Assume the $6\%$ yield is quoted with **Continuous Compounding** ($r = 6\%$), using the annual 8% coupon cash flows from (a). Calculate the theoretical bond price. *(1.5 marks)*
- **(e)** Assume the bond has a **Step-up Coupon** structure: $4\%$ in Year 1, $6\%$ in Year 2, $8\%$ in Year 3, and $10\%$ in Year 4 (principal repaid at Year 4). Under discrete compounding ($\text{YTM} = 6\%$), calculate the current price. *(1.5 marks)*
- **(f)** Another 4-year corporate bond with Face Value $\$1,000$ and a $5\%$ annual coupon currently trades at $\$925$. Calculate its YTM. *(2 marks)*

---

### Long Question 2: Duration, Convexity, Large Yield Shocks & Refinancing Risk (12 Marks)
Consider a 2-year Treasury bond with Face Value $\$100$ and a Coupon Rate of $8\%$ paid **semi-annually**. The current Market YTM is $6\%$.

- **(a)** Construct a complete cash flow table showing Period $k$, Time $t_k$ (years), Cash Flow ($CF_k$), Discount Factor ($DF_k$), Present Value ($PV_k$), and $t_k \times PV_k$ for all 4 semi-annual periods, and find the current bond price $P_0$. *(2.5 marks)*
- **(b)** Calculate the bond's **Macaulay Duration** (round to 4 decimal places) and **Modified Duration**, and briefly interpret the economic meaning of Modified Duration. *(2.5 marks)*
- **(c)** Compute the **Approximate Modified Duration** using a yield shift of $\Delta y = \pm 10\text{ bps}$ ($y_+ = 6.1\%$, $y_- = 5.9\%$), and compare it with your exact answer in (b). *(1.5 marks)*
- **(d)** Calculate both the **Exact Convexity** and the **Approximate Convexity** (using $\Delta y = \pm 100\text{ bps}$, i.e., $7\%$ and $5\%$). *(2.5 marks)*
- **(e)** Suppose the market yield suddenly jumps by $+250\text{ bps}$ ($\Delta y = +0.025$). Estimate the percentage price change using (i) Duration Only and (ii) Duration + Convexity. Using the shape of the Price–Yield curve, explain why convexity is beneficial to bondholders. *(1.5 marks)*
- **(f)** *(Interest Rate Mismatch)* Independently, a commercial bank purchases a 2-year $\$50\text{M}$ par bond paying $7.0\%$ fixed annually, financed by rolling over 1-year $\$50\text{M}$ loans. The Year-1 loan rate is $5.5\%$. Identify the type of interest rate risk and determine the Year-2 loan rate $r_2$ above which the bank incurs a **cumulative 2-year net loss**. *(1.5 marks)*

---

### Long Question 3: Portfolio & Equity VaR, Risk Decomposition & Stress Testing (14 Marks)
You are the Chief Risk Officer of a manufacturing firm with the following balance sheet:
- **Liability ($L$):** Fixed short-term bank loan of $\$5,000,000$ (no interest rate risk).
- **Assets:** Two equity investments with zero daily expected return ($\mu_X = \mu_Y = 0$), jointly normally distributed:
  - **Stock X:** $30,000$ shares at $\$100/\text{share}$, daily volatility $\sigma_X = 1.8\%$.
  - **Stock Y:** $50,000$ shares at $\$80/\text{share}$, daily volatility $\sigma_Y = 2.4\%$.
- **Correlation:** $\rho_{XY} = 0.35$.  
*(Use exact $z_{0.99} = 2.3263$.)*

- **(a)** Calculate Total Assets ($V_{\text{Asset}}$), Total Equity ($V_{\text{Equity}}$), portfolio weights ($w_X, w_Y$), and the daily volatility ($\sigma_p$) of the asset portfolio. *(2.5 marks)*
- **(b)** Calculate the **99% 10-day Equity VaR**. If the lender triggers a margin call whenever 99% 10-day VaR exceeds $25\%$ of current Equity, does the firm trigger a margin call? *(2 marks)*
- **(c)** Calculate the 99% 10-day **Marginal VaR** (state clearly in per-dollar and/or fractional-weight form) and **Component VaR** for both Stock X and Stock Y. Verify that $CVaR_X + CVaR_Y = VaR_p$. *(3.5 marks)*
- **(d)** The CFO plans to reduce risk by selling $\$250,000$ worth of one stock. Which stock should be sold, and approximately how much 99% 10-day VaR will be eliminated? *(1.5 marks)*
- **(e)** **Stress Test:** During a systemic shock, $\rho_{XY}$ spikes to $0.85$ and $\sigma_Y$ surges to $4.5\%$ ($\sigma_X$ remains $1.8\%$). Recalculate the 99% 10-day VaR and compute the **probability of technical insolvency** ($\text{Equity} < 0$) within 10 days. *(3 marks)*
- **(f)** Briefly give **two reasons** why standard historical/normal VaR may fail to reflect true survival risk during a crisis. *(1.5 marks)*

---

### Long Question 4: Historical Simulation, Monte Carlo & BIS Regulatory Capital (10 Marks)
- **(a)** *(Empirical Percentiles & Historical Simulation)* A portfolio's 10 most recent 1-day P&L outcomes (in $\$1,000\text{s}$, already sorted from worst loss to largest gain) are:
  $$\{-420,\; -310,\; -250,\; -180,\; -90,\; 40,\; 110,\; 200,\; 310,\; 450\}$$
  Compute the **90% DEAR** (corresponding to the $p = 0.10$ percentile of P&L) under **Definition S1**, **Definition S2**, and **Definition S3**. *(3.5 marks)*
- **(b)** *(Monte Carlo Correlated Normal Generation)* Suppose two asset daily returns follow a bivariate normal distribution with $\mu_1 = \mu_2 = 0$, $\sigma_1 = 2.0\%$, $\sigma_2 = 3.0\%$, and correlation $\rho = 0.60$. Given two independent standard normal draws $z_1 = -1.20$ and $z_2 = 0.50$, generate one correlated return sample $(x_1, x_2)$. *(2.5 marks)*
- **(c)** *(BIS Standardized Approach)* A bank's trading book holds:
  - **FX Positions (converted to USD):** Long EUR $\$120\text{M}$, Long JPY $\$80\text{M}$, Short GBP $\$160\text{M}$, Short CHF $\$90\text{M}$.
  - **Equity Positions:** Long Stock A $\$50\text{M}$, Short Stock B $\$30\text{M}$, Long Stock C $\$40\text{M}$, Short Stock D $\$25\text{M}$.
  Calculate the BIS standardized market risk capital requirement for (i) FX and (ii) Equities (clearly showing unsystematic and systematic components). *(4 marks)*

---

### Long Question 5: Single-Name Credit Risk — Loan Return, Altman Z-Score, Logit & RAROC (12 Marks)
**Part I: Loan Return & Credit Scoring**
- **(a)** A bank makes a 1-year commercial loan of $\$2,000,000$ at contractual rate $BR + m = 11.0\%$, origination fee $of = 0.25\%$, compensating balance $b = 8.0\%$, and reserve requirement $RR = 10.0\%$. Calculate the effective cash outlay $D^*$ and default-risk-free gross return $k$ (using the standard Saunders formula). If the borrower's 1-year survival probability is $q = 97\%$ and recovery rate on $D^*$ in default is $R = 40\%$, calculate the expected return $E(r)$. *(3 marks)*
- **(b)** A corporate applicant has financial ratios $X_1 = 0.15$, $X_2 = 0.20$, $X_3 = 0.05$, $X_4 = 0.50$, $X_5 = 1.40$. Calculate Altman's Z-score, classify its default risk zone, and compute its probability of default $P_c$ using the Logit model with $c = -2.5$. *(2.5 marks)*

**Part II: RAROC Admission & Sensitivity Analysis**  
A bank evaluates a 5-year structured term loan with: $EAD = \$40,000,000$, Duration $= 3.5\text{ years}$, Lending Rate $= 7.70\%$, one-time Year-1 Servicing Fee $= 0.50\%$, $\text{FTP} = 5.80\%$, Direct $\text{OPEX} = 0.25\%$, $PD = 1.50\%$, $LGD = 50\%$, $\Delta R = 2.20\%$ (99.9% stress), Corporate Tax Rate $= 25\%$, and after-tax RAROC Hurdle Rate $= 16.0\%$. Use $\text{Capital at Risk} = EAD \times \text{Duration} \times \Delta R$.

- **(c)** Calculate Expected Loss ($EL$), Year-1 After-tax Net Income, Capital at Risk ($\text{CaR}$), and After-tax RAROC. Should the loan be approved? *(2.5 marks)*
- **(d)** To reach the exact $16.0\%$ after-tax RAROC hurdle (holding all other variables fixed in each scenario separately), compute:
  1. The **maximum LGD** (if a parent guarantee reduces LGD while Duration stays $3.5\text{ yrs}$);
  2. The **maximum Duration** (if faster amortization shortens Duration while LGD stays $50\%$);
  3. The **minimum Year-1 pre-tax warrant income** (in USD, taxed at $25\%$, with LGD $= 50\%$ and Duration $= 3.5\text{ yrs}$). *(4 marks)*

---

### Long Question 6: Risk-Neutral PD Extraction, Transition Matrix, Forward Rates & Multi-State Pricing (12 Marks)
You are evaluating a **BB-rated** corporate bond with Face Value $\$100$, remaining maturity $3\text{ years}$, annual coupon rate $7.5\%$, and expected Recovery Rate $R = 35\%$. Annual compounding applies throughout.

**Table 1: Current ($T = 0$) Spot Zero-Coupon Yields**

| Rating Category | 1-Year ($S_1$) | 2-Year ($S_2$) | 3-Year ($S_3$) |
| :--- | :---: | :---: | :---: |
| Treasury (Risk-Free) | $2.50\%$ | $3.00\%$ | $3.50\%$ |
| BBB | $3.80\%$ | $4.60\%$ | $5.40\%$ |
| BB | $5.50\%$ | $6.60\%$ | $7.50\%$ |
| B | $8.00\%$ | $9.40\%$ | $10.60\%$ |

**Table 2: Partial 1-Year Rating Transition Row for BB (%)**

| Initial \ Year-End | BBB | BB | B | Default (D) |
| :--- | :---: | :---: | :---: | :---: |
| **BB** | $6.50\%$ | $[ \; ? \; ]$ | $9.20\%$ | $[ \; ? \; ]$ |

- **(a)** Using the Treasury and BB spot curves and $R = 35\%$, extract the risk-neutral cumulative default probabilities $cp(1)$ and $cp(2)$ for the BB bond, and compute the Year-2 marginal default probability $p(1, 2)$. *(3 marks)*
- **(b)** Insert $p(0,1) = cp(1)$ (rounded to **2 decimal places**) into the Default (D) column of Table 2, and deduce $\Pr(\text{BB} \to \text{BB})$. *(1.5 marks)*
- **(c)** Using $(1 + S_1)(1 + f_{1,t})^{t-1} = (1 + S_t)^t$, compute the 1-year forward rate ($f_{1,2}$) and 2-year forward rate ($f_{1,3}$) at $T = 1$ for ratings **BBB**, **BB**, and **B**. *(3 marks)*
- **(d)** Determine the Year-1 ex-coupon market price of the bond (with 2 years of cash flows remaining) under each possible Year-1 state: **BBB**, **BB**, **B**, and **Default (D)**. *(2.5 marks)*
- **(e)** Compute the expected Year-1 ex-coupon value of the bond using the completed transition row in (b). Finally, briefly critique the theoretical flaw of mixing a $\mathbb{Q}$-measure PD into a $\mathbb{P}$-measure transition matrix, and state whether credit risk is overestimated or underestimated as a result. *(2 marks)*

---
*End of Mock Examination Paper — Full verified solutions are in `04_Mock_Exam_Solutions.md`.*
