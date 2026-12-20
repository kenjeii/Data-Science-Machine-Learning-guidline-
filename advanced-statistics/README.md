# Advanced Statistics Guidelines

An open-source, self-contained study reference covering mathematical probability, transformations, moment generating functions, convergence & asymptotics, point estimation, Fisher information & the Cramér–Rao Lower Bound, sufficiency, hypothesis testing, power & sample size, and Likelihood Ratio Tests.

[← Back to Multi-Field Study Guidelines](../README.md)

## Repository Contents

| File | Description |
|---|---|
| [01_Comprehensive_Study_Notes.pdf](./01_Comprehensive_Study_Notes.pdf) | Formula-first 12-page study notes covering core theory, distribution properties, estimation theorems, convergence results, and LRT derivations with every formula stated explicitly at each step. |
| [02_Compound_Mock_Exam_and_Solutions.pdf](./02_Compound_Mock_Exam_and_Solutions.pdf) | Full-length 6-page compound-set mock exam (5 multi-part problems chaining distribution identification, MLE, convergence, and hypothesis testing) with formula-first solutions. |
| [03_Challenging_Compound_Problems.pdf](./03_Challenging_Compound_Problems.pdf) | 5-page distinction-level problem set featuring 5 advanced compound problems and complete step-by-step solutions targeting edge cases and subtle traps. |
| [04_Complete_Worked_Question_Bank_By_Topic.pdf](./04_Complete_Worked_Question_Bank_By_Topic.pdf) | Zero-skip 40-page topic-by-topic worked question bank beginning with a Distribution Primer and 6 calculus/algebra survival tricks, followed by fully expanded solutions across every major problem archetype. |
| [05_Last_Minute_Recite_List_and_Must_Test_Tricks.pdf](./05_Last_Minute_Recite_List_and_Must_Test_Tricks.pdf) | High-density 5-page rapid-review sheet containing the master distributions table, 5 distribution bridges, 8 recurring math tricks, convergence decision tree, estimator verdicts, 10-row LRT matrix, and Top 10 anchor prototypes. |
| [06_Skills_Tricks_and_Indirect_Steps_Mastery_Guide.pdf](./06_Skills_Tricks_and_Indirect_Steps_Mastery_Guide.pdf) | Expanded 30-page mastery guide unpacking every indirect inferring step (Sections 1–6), 7 end-to-end PDF-to-LRT distribution pipelines (Section 7), and a 26-rule calculus & algebra survival toolbox (Section 8). |
| [07_Complete_Exam_Study_Pack.pdf](./07_Complete_Exam_Study_Pack.pdf) | Consolidated 24-page formula-first study pack combining comprehensive notes, compound mock exam, and challenging problems into a single printable PDF. |
| [08_Bookwork_and_Abstract_Concepts_Guide.md](./08_Bookwork_and_Abstract_Concepts_Guide.md) | Complete Markdown bookwork checklist (all definitions, axioms, theorems, and short proofs) paired with 7 deep mental models for solving unseen high-order problems from first principles. |

## Core Areas Covered

1. **Probability Foundations & Transformations** — $\sigma$-algebras, De Morgan's laws, conditional probability & Bayes' theorem, independence, existence of expectation (Cauchy trap), one-to-one Jacobian transformations, many-to-one CDF splits, MGFs & uniqueness, and Gamma additivity.
2. **Sampling Distributions & Transform Bridges** — Order statistics ($Y_{\min}, Y_{\max}$), rate vs. scale parameterizations for Exponential & Gamma, exact $\chi^2(2n)$ and $F(2n, 2m)$ bridges, $-\ln X_i$ power-law transforms, and the Normal sampling trio ($\bar{X} \perp S^2$, $\chi^2$, $t$).
3. **Convergence & Asymptotics** — Convergence in probability ($\xrightarrow{P}$) vs. convergence in distribution ($\xrightarrow{D}$), Chebyshev/MSE criterion, WLLN, Continuous Mapping Theorem, MGF continuity & Taylor limits, CLT with continuity correction, Slutsky's theorem, Delta Method, and canonical counterexamples.
4. **Point Estimation & MLE** — Method of Moments, smooth interior MLEs, restricted parameter spaces ($\Theta = [0, c]$), non-smooth/implicit likelihoods (Laplace, Logistic), indicator-collapse boundary MLEs ($U(0, \theta)$, $2y/\theta^2$), unbiasedness, and consistency.
5. **Fisher Information, CRLB, Efficiency & Sufficiency** — Regular estimation conditions, Fisher information $I(\theta)$ and $I_n(\theta)$, Cramér–Rao Lower Bound and Cauchy–Schwarz proof, finite-sample vs. asymptotic efficiency, relative efficiency, non-regular CRLB failures, conditional sufficiency, and the Factorization Theorem.
6. **Hypothesis Testing, Power & Sample Size** — Simple vs. composite hypotheses, critical regions, Type I ($\alpha$) and Type II ($\beta$) errors, power functions, fixed-$n$ trade-offs, exceedance-count Binomial bridges, and sample-size planning formulas.
7. **Likelihood Ratio Tests (LRT)** — Definition and properties of $\Lambda = L(\hat{\omega})/L(\hat{\Omega}) \in (0, 1]$, nuisance-parameter cancellation ($e^{-N/2}$ and common $\lambda_0$), monotone vs. unimodal vs. boundary rejection regions, and exact $Z$, $t$, $\chi^2$, $F$, and $Y_{\max}$ LRTs.
