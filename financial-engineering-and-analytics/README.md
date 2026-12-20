# Financial Engineering & Analytics Guidelines

An open-source, self-contained study reference covering fixed income valuation, duration & convexity, market risk & Value-at-Risk (VaR), BIS standardized capital rules, credit risk & RAROC modeling, financial institutions & ALM, and money market benchmarks (aligned with CityU DSC 4107 / SDSc 4107).

[← Back to Multi-Field Study Guidelines](../README.md)

## Repository Contents

| File | Description |
|---|---|
| [01_A4_Double_Sided_Cheatsheet.html](./01_A4_Double_Sided_Cheatsheet.html) ([PDF](./01_A4_Double_Sided_Cheatsheet.pdf)) | Ready-to-print 2-page A4 double-sided cheatsheet organized into 3 color-coded priority zones (`P1.0`–`P1.7`, `P2.1`–`P2.6`, `P3.1`–`P3.4`) with normal scientific calculator shortcuts (PVAF, manual YTM linear interpolation). |
| [02_Detailed_Revision_Notes.md](./02_Detailed_Revision_Notes.md) ([PDF](./02_Detailed_Revision_Notes.pdf)) | Comprehensive 11-page revision guide covering Homework 1 & 2 worked solutions (scientific calculator steps), reconstructed lecture formulas across Modules 1–4, plain-English explanations, and a rapid-fire MCQ glossary. |
| [03_Mock_Exam.md](./03_Mock_Exam.md) ([PDF](./03_Mock_Exam.pdf)) | Full 6-page final mock examination with 20 conceptual & calculation MCQs (Section A) and 6 multi-part long calculation questions (Section B) covering all core exam topics. |
| [04_Mock_Exam_Solutions.md](./04_Mock_Exam_Solutions.md) ([PDF](./04_Mock_Exam_Solutions.pdf)) | Step-by-step 9-page mock exam solutions explicitly defining every symbol (`PVAF`, `ΔP`, `ΔP/P`, etc.), stating general formulas before substitution, and rounding final answers to 4 significant figures. |
| [05_Cheatsheet_Study_Companion.md](./05_Cheatsheet_Study_Companion.md) ([PDF](./05_Cheatsheet_Study_Companion.pdf)) | 14-page 1-to-1 box-by-box decoder matching `01_A4_Double_Sided_Cheatsheet.pdf` (`P1.0`–`P3.4`), plus 28 conceptual "why the formula works" Q&As, one-sentence term definitions, and 14 deep-thinking cross-topic variations (`T1`–`T14`). |
| [06_20_Must_Know_Concept_MCQs.md](./06_20_Must_Know_Concept_MCQs.md) ([PDF](./06_20_Must_Know_Concept_MCQs.pdf)) | 9-page pre-exam sprint with 20 fresh non-overlapping conceptual MCQs (`M1`–`M20`), a plain-English Concept Bridge linking each question logically, and an audio-friendly (TTS-ready) verbal term guide covering HW1, HW2, Lectures, and Mock terms. |

## Core Areas Covered

1. **Fixed Income Valuation, Duration & Convexity** — Discrete vs. continuous compounding, Effective Annual Rate (EAR), zero-coupon/coupon/step-up bonds, manual YTM linear interpolation, Macaulay & Modified Duration, Exact & Approximate Convexity (finite differences), large yield-shock approximations, nominal yield spreads vs. OAS, and supplementary calculus derivations.
2. **Market Risk, Value-at-Risk & BIS Capital** — Leveraged balance-sheet Equity VaR ($\text{VaR}_{\text{Equity}} = \text{VaR}_{\text{Asset}}$), portfolio volatility, Marginal & Component VaR risk decomposition, crisis stress testing & technical insolvency probability, empirical percentiles (`S1`–`S3`), uncorrelated vs. independent, RiskMetrics vs. Historical Simulation (window effect) vs. Monte Carlo (Cholesky & Inverse Transform), and BIS Standardized Approach capital charges (FX, Equities, Fixed Income specific/general risk & vertical/horizontal disallowances).
3. **Credit Risk, RAROC & Default Probability Models** — Default vs. spread risk, Expected Loss (`EL = PD × LGD × EAD`), Economic Capital / Capital at Risk (`CaR`), RAROC forward & target-inversion assessments (max LGD, max duration, min pre-tax warrant income), commercial loan return with compensating balance (`b`) & reserve requirement (`RR`), qualitative Expert Systems, Altman’s Z-Score, Logit PD, Mortality Rate (`MMR`), risk-neutral (`Q`) vs. real-world (`P`) PD extraction, transition matrix completion, forward rates, and multi-state ex-coupon pricing.
4. **Financial Institutions, ALM & Money Market Benchmarks** — Sell-side/buy-side/middle-side taxonomy, broker/delegated monitor vs. asset transformer, denomination & time intermediation, net regulatory burden, banking vs. trading book, refinancing vs. reinvestment risk, risk interaction & FX hedging, US Treasury & GSE Agency securities (bullets vs. callables), ICE LIBOR / Eurodollar futures / swaps / OIS / LIBOR–OIS / GCF-Repo conventions, and Fed monetary policy governance (FOMC vs. Board of Governors).
