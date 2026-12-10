# Data Science & Machine Learning Guidelines

An open-source, self-contained reference covering core statistical and machine learning concepts, mathematical formulations, visual diagnostics, and conceptual practice exercises.

[← Back to Multi-Field Study Guidelines](../README.md)

## Repository Contents

| File | Description |
|---|---|
| [01_Core_Concepts.md](./01_Core_Concepts.md) | Comprehensive conceptual overview from statistical learning foundations to deep learning, including bias–variance tradeoffs, model diagnostics, regularization, splines, trees/ensembles, SVMs, PCA/PCR, and neural networks. |
| [02_Formula_Reference.md](./02_Formula_Reference.md) | Compact mathematical reference pairing every essential equation with a concise one-line explanation. |
| [03_Visual_Guide.md](./03_Visual_Guide.md) | Visual diagnostic and plot recognition guide covering 21 key curves, geometric intuitions, residual patterns, decision boundaries, and architecture diagrams. |
| [04_Practice_Questions.md](./04_Practice_Questions.md) | Self-assessment exercises (True/False, Multiple Choice, Sketching Prompts, Worked Calculations, and Extended Applied Traps) with a complete answer key and explanations. |
| [05_Applied_Exercises_and_Case_Studies.md](./05_Applied_Exercises_and_Case_Studies.md) | Applied derivations and modeling patterns covering data regimes, interaction crossovers, inverse logistic boundaries, bootstrap OOB probabilities, nested subset rules, budget $s$ vs. penalty $\lambda$, bagging aggregation, piecewise basis sketching, and practical scaling/imbalance pitfalls. |
| [06_A4_Cheatsheet_Printable.html](./06_A4_Cheatsheet_Printable.html) ([PDF](./06_A4_Cheatsheet_Printable.pdf)) | Ready-to-print condensed 2-page (1 double-sided A4 landscape, 3-column) formula, logic-trick, and mini-diagram cheat sheet. |
| [07_QA_Study_Deck.md](./07_QA_Study_Deck.md) ([PDF](./07_QA_Study_Deck.pdf)) | Scroll-free interleaved Q&A study deck (with printable PDF including a front quick-reference Conceptual Traps guide + all 72 questions paired directly with their solutions). |
| [08_Concept_Decoder.md](./08_Concept_Decoder.md) ([PDF](./08_Concept_Decoder.pdf)) | Atomic concept-by-concept decoder: one-sentence plain-English explanation + core formula + targeted intuition strictly for tricky/non-obvious equations. |
| [09_MCSQ_HighProb_and_Edge_Set.md](./09_MCSQ_HighProb_and_Edge_Set.md) ([PDF](./09_MCSQ_HighProb_and_Edge_Set.pdf)) | 50 fresh interleaved MC & short-answer drills split into Tier 1 (30 Highest-Probability Core questions) and Tier 2 (20 Low-Probability Edge & Separator questions). |
| [10_Pocket_Commute_Reader.md](./10_Pocket_Commute_Reader.md) ([Phone PDF](./10_Pocket_Commute_Reader.pdf) / [Mobile HTML](./10_Pocket_Commute_Reader.html)) | Mobile-first section-by-section pocket reader (10 bite-sized sections: Big Idea, Key Concepts, Watch-Out Traps, and 10-Second Self-Checks) sized for phone screens with zero pinch-to-zoom. |

## Core Areas Covered

1. **Statistical Learning Foundations** — Supervised vs. unsupervised learning, regression vs. classification, prediction vs. inference, parametric vs. non-parametric methods, and the bias–variance tradeoff.
2. **Linear Regression & Diagnostics** — OLS estimation, hypothesis testing ($t$-test, $F$-test), $R^2$ vs. Adjusted $R^2$, categorical encoding, interaction terms, and residual/collinearity diagnostics.
3. **Classification** — Logistic regression, Bayes classifier, LDA, QDA, Naïve Bayes, KNN, confusion matrix metrics, threshold tradeoffs, and ROC/AUC.
4. **Resampling Methods** — Validation set approach, Leave-One-Out Cross-Validation (LOOCV), $k$-fold cross-validation, and the Bootstrap.
5. **Model Selection & Regularization** — Subset selection, stepwise selection, $C_p$/AIC/BIC, Ridge ($L_2$), LASSO ($L_1$), Group Lasso, Elastic Net, and Fused Lasso.
6. **Nonlinear Modeling** — Polynomial regression, step functions, basis expansions, cubic & natural splines, smoothing splines, local regression, and GAMs.
7. **Tree-Based Methods & Ensembles** — Regression & classification trees, Gini index, cross-entropy, cost-complexity pruning, Bagging, Random Forests, and Boosting (including AdaBoost).
8. **Support Vector Machines** — Maximal margin classifiers, soft-margin support vector classifiers, slack variables, and kernel methods (linear, polynomial, RBF).
9. **Dimensionality Reduction** — Principal Components Analysis (PCA), Proportion of Variance Explained (PVE), scree plots, and Principal Components Regression (PCR).
10. **Deep Learning** — Single-layer & multilayer perceptrons, activation functions, parameter counting, regularization & dropout, CNNs, RNNs/LSTMs, and model selection guidelines.
