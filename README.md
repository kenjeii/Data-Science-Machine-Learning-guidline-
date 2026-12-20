# Quantitative & Engineering Study Guidelines

An open-source, multi-field collection of self-contained study guides, formula references, visual diagnostic handbooks, algebra playbooks, and practice drills across **Data Science & Machine Learning**, **Systems Dynamics & Control**, **Advanced Statistics**, and **Financial Engineering & Analytics**.

---

## Repository Hierarchy

```text
.
├── README.md
├── data-science-and-machine-learning/
│   ├── README.md
│   ├── 01_Core_Concepts.md
│   ├── 02_Formula_Reference.md
│   ├── 03_Visual_Guide.md
│   ├── 04_Practice_Questions.md
│   ├── 05_Applied_Exercises_and_Case_Studies.md
│   ├── 06_A4_Cheatsheet_Printable.html / .pdf
│   ├── 07_QA_Study_Deck.md / .pdf
│   ├── 08_Concept_Decoder.md / .pdf
│   ├── 09_MCSQ_HighProb_and_Edge_Set.md / .pdf
│   └── 10_Pocket_Commute_Reader.md / .html / .pdf
├── financial-engineering-and-analytics/
│   ├── README.md
│   ├── 01_A4_Double_Sided_Cheatsheet.html / .pdf
│   ├── 02_Detailed_Revision_Notes.md / .pdf
│   ├── 03_Mock_Exam.md / .pdf
│   ├── 04_Mock_Exam_Solutions.md / .pdf
│   ├── 05_Cheatsheet_Study_Companion.md / .pdf
│   └── 06_20_Must_Know_Concept_MCQs.md / .pdf
├── systems-dynamics-and-control/
│   ├── README.md
│   ├── 01_Master_Study_Guide_and_Mock_Exam.pdf
│   ├── 02_Exam_Question_Playbook_and_Algebra_Tricks.pdf
│   ├── 03_Formula_Reference_and_MCSQ_Survival_Guide.pdf
│   └── figures/
│       ├── fig1_block_diagrams.png
│       ├── fig2_second_order_damping.png
│       ├── fig3_splane_pole_responses.png
│       ├── fig4_root_locus_cases.png
│       ├── fig5_adding_pole_vs_zero.png
│       ├── fig6_pid_zn_tuning.png
│       ├── fig7_state_feedback_observer.png
│       └── fig8_third_pole_and_zero.png
└── advanced-statistics/
    ├── README.md
    ├── 01_Comprehensive_Study_Notes.pdf
    ├── 02_Compound_Mock_Exam_and_Solutions.pdf
    ├── 03_Challenging_Compound_Problems.pdf
    ├── 04_Complete_Worked_Question_Bank_By_Topic.pdf
    ├── 05_Last_Minute_Recite_List_and_Must_Test_Tricks.pdf
    ├── 06_Skills_Tricks_and_Indirect_Steps_Mastery_Guide.pdf
    ├── 07_Complete_Exam_Study_Pack.pdf
    └── 08_Bookwork_and_Abstract_Concepts_Guide.md
```

---

## Study Fields Directory

| Study Field | Folder | Core Scope |
|---|---|---|
| **Data Science & Machine Learning** | [data-science-and-machine-learning/](./data-science-and-machine-learning/README.md) | Statistical learning foundations, linear regression & diagnostics, classification, resampling, regularization, nonlinear modeling, trees & ensembles, SVMs, PCA/PCR, and deep learning. |
| **Systems Dynamics & Control** | [systems-dynamics-and-control/](./systems-dynamics-and-control/README.md) | Laplace transforms, transfer functions, multi-input block diagrams, 2nd-order transient specs, steady-state error, Routh–Hurwitz stability, root locus, PID & Ziegler–Nichols tuning, and state-space feedback/observer design. |
| **Advanced Statistics** | [advanced-statistics/](./advanced-statistics/README.md) | Probability & transformations, MGFs, order statistics, convergence & asymptotics (CLT, Slutsky, Delta Method), MLE, Fisher information & CRLB, sufficiency, Type I/II errors & power, sample size, and Likelihood Ratio Tests. |
| **Financial Engineering & Analytics** | [financial-engineering-and-analytics/](./financial-engineering-and-analytics/README.md) | Fixed income valuation, duration & convexity, market risk & VaR, BIS standardized capital, credit risk & RAROC, risk-neutral PD & forward pricing, financial institutions & ALM, and money market benchmarks. |

---

## Quick Access by Study Field

### 1. Data Science & Machine Learning ([Full Field Guide](./data-science-and-machine-learning/README.md))

| File | Description |
|---|---|
| [01_Core_Concepts.md](./data-science-and-machine-learning/01_Core_Concepts.md) | Comprehensive conceptual overview from statistical learning foundations to deep learning. |
| [02_Formula_Reference.md](./data-science-and-machine-learning/02_Formula_Reference.md) | Compact mathematical reference pairing every essential equation with a concise explanation. |
| [03_Visual_Guide.md](./data-science-and-machine-learning/03_Visual_Guide.md) | Visual diagnostic and plot recognition guide covering 21 key curves, residual patterns, and boundaries. |
| [04_Practice_Questions.md](./data-science-and-machine-learning/04_Practice_Questions.md) | Self-assessment exercises (True/False, MC, Sketching, Worked Calculations) with full solutions. |
| [05_Applied_Exercises_and_Case_Studies.md](./data-science-and-machine-learning/05_Applied_Exercises_and_Case_Studies.md) | Applied derivations and modeling patterns covering data regimes, OOB probabilities, and regularization tradeoffs. |
| [06_A4_Cheatsheet_Printable.html](./data-science-and-machine-learning/06_A4_Cheatsheet_Printable.html) ([PDF](./data-science-and-machine-learning/06_A4_Cheatsheet_Printable.pdf)) | Ready-to-print condensed 2-page A4 landscape formula, logic-trick, and mini-diagram cheat sheet. |
| [07_QA_Study_Deck.md](./data-science-and-machine-learning/07_QA_Study_Deck.md) ([PDF](./data-science-and-machine-learning/07_QA_Study_Deck.pdf)) | Scroll-free interleaved Q&A study deck covering conceptual traps and 72 paired Q&As. |
| [08_Concept_Decoder.md](./data-science-and-machine-learning/08_Concept_Decoder.md) ([PDF](./data-science-and-machine-learning/08_Concept_Decoder.pdf)) | Atomic concept-by-concept decoder for tricky or non-obvious equations. |
| [09_MCSQ_HighProb_and_Edge_Set.md](./data-science-and-machine-learning/09_MCSQ_HighProb_and_Edge_Set.md) ([PDF](./data-science-and-machine-learning/09_MCSQ_HighProb_and_Edge_Set.pdf)) | 50 fresh interleaved MC & short-answer drills split into Tier 1 (High-Probability Core) and Tier 2 (Edge & Separator). |
| [10_Pocket_Commute_Reader.md](./data-science-and-machine-learning/10_Pocket_Commute_Reader.md) ([Phone PDF](./data-science-and-machine-learning/10_Pocket_Commute_Reader.pdf) / [Mobile HTML](./data-science-and-machine-learning/10_Pocket_Commute_Reader.html)) | Mobile-first section-by-section pocket reader sized for phone screens. |

---

### 2. Systems Dynamics & Control ([Full Field Guide](./systems-dynamics-and-control/README.md))

| File | Description |
|---|---|
| [01_Master_Study_Guide_and_Mock_Exam.pdf](./systems-dynamics-and-control/01_Master_Study_Guide_and_Mock_Exam.pdf) | Comprehensive 50-page study guide with reconstructed formulas, step-by-step worked examples, conceptual & MCSQ playbooks, 8 annotated diagnostic graphs, and a full-length Mock Exam (30 MCSQs + 8 calculation problems) with solutions. |
| [02_Exam_Question_Playbook_and_Algebra_Tricks.pdf](./systems-dynamics-and-control/02_Exam_Question_Playbook_and_Algebra_Tricks.pdf) | Exam-oriented 21-page calculation playbook across 10 question archetypes with zero-skipped-step algebra, pole/zero rules, $2\times 2$ & $3\times 3$ determinant/rank checks, and quick answer verification tricks. |
| [03_Formula_Reference_and_MCSQ_Survival_Guide.pdf](./systems-dynamics-and-control/03_Formula_Reference_and_MCSQ_Survival_Guide.pdf) | Fast 13-page reference pairing general textbook forms side-by-side with convenient exam forms (Part A), plus 8 high-probability MCSQ concept buckets (Part B). |
| [figures/](./systems-dynamics-and-control/figures) | 8 high-DPI annotated control system diagrams (block diagrams, 2nd-order damping, $s$-plane poles, root locus, PID/Ziegler–Nichols, state feedback & observer). |

---

### 3. Advanced Statistics ([Full Field Guide](./advanced-statistics/README.md))

| File | Description |
|---|---|
| [01_Comprehensive_Study_Notes.pdf](./advanced-statistics/01_Comprehensive_Study_Notes.pdf) | Formula-first 12-page study notes covering probability, convergence, point estimation, Fisher info/CRLB, sufficiency, hypothesis testing, and LRTs. |
| [02_Compound_Mock_Exam_and_Solutions.pdf](./advanced-statistics/02_Compound_Mock_Exam_and_Solutions.pdf) | Full-length 6-page compound-set mock exam (5 multi-part problems) with formula-first solutions. |
| [03_Challenging_Compound_Problems.pdf](./advanced-statistics/03_Challenging_Compound_Problems.pdf) | 5-page distinction-level compound problem set with complete step-by-step solutions. |
| [04_Complete_Worked_Question_Bank_By_Topic.pdf](./advanced-statistics/04_Complete_Worked_Question_Bank_By_Topic.pdf) | Zero-skip 40-page topic-by-topic worked question bank with Distribution Primer and 6 calculus/algebra survival tricks. |
| [05_Last_Minute_Recite_List_and_Must_Test_Tricks.pdf](./advanced-statistics/05_Last_Minute_Recite_List_and_Must_Test_Tricks.pdf) | High-density 5-page rapid-review sheet with master distributions table, 5 bridges, 8 math tricks, convergence tree, estimator verdicts, and 10-row LRT matrix. |
| [06_Skills_Tricks_and_Indirect_Steps_Mastery_Guide.pdf](./advanced-statistics/06_Skills_Tricks_and_Indirect_Steps_Mastery_Guide.pdf) | Expanded 30-page mastery guide unpacking every indirect inferring step, 7 end-to-end PDF-to-LRT distribution pipelines, and 26 calculus & algebra rules. |
| [07_Complete_Exam_Study_Pack.pdf](./advanced-statistics/07_Complete_Exam_Study_Pack.pdf) | Consolidated 24-page formula-first pack combining study notes, mock exam, and challenging problems. |
| [08_Bookwork_and_Abstract_Concepts_Guide.md](./advanced-statistics/08_Bookwork_and_Abstract_Concepts_Guide.md) | Complete Markdown bookwork checklist (definitions, axioms, theorems, proofs) plus 7 deep mental models for solving unseen high-order problems. |

---

### 4. Financial Engineering & Analytics ([Full Field Guide](./financial-engineering-and-analytics/README.md))

| File | Description |
|---|---|
| [01_A4_Double_Sided_Cheatsheet.html](./financial-engineering-and-analytics/01_A4_Double_Sided_Cheatsheet.html) ([PDF](./financial-engineering-and-analytics/01_A4_Double_Sided_Cheatsheet.pdf)) | Ready-to-print 2-page A4 double-sided cheatsheet grouped into 3 priority zones (`P1.0`–`P3.4`) with scientific calculator shortcuts. |
| [02_Detailed_Revision_Notes.md](./financial-engineering-and-analytics/02_Detailed_Revision_Notes.md) ([PDF](./financial-engineering-and-analytics/02_Detailed_Revision_Notes.pdf)) | Comprehensive 11-page revision notes with HW1/HW2 worked solutions, reconstructed lecture formulas, plain-English meanings, and MCQ glossary. |
| [03_Mock_Exam.md](./financial-engineering-and-analytics/03_Mock_Exam.md) ([PDF](./financial-engineering-and-analytics/03_Mock_Exam.pdf)) | Full 6-page mock exam with 20 MCQs and 6 multi-part long calculation questions. |
| [04_Mock_Exam_Solutions.md](./financial-engineering-and-analytics/04_Mock_Exam_Solutions.md) ([PDF](./financial-engineering-and-analytics/04_Mock_Exam_Solutions.pdf)) | Step-by-step 9-page mock exam solutions with explicit symbol definitions, general formulas, and 4 s.f. verified answers. |
| [05_Cheatsheet_Study_Companion.md](./financial-engineering-and-analytics/05_Cheatsheet_Study_Companion.md) ([PDF](./financial-engineering-and-analytics/05_Cheatsheet_Study_Companion.pdf)) | 14-page 1-to-1 cheatsheet box decoder, 28 conceptual "why" Q&As, one-sentence term definitions, and 14 deep-thinking variations. |
| [06_20_Must_Know_Concept_MCQs.md](./financial-engineering-and-analytics/06_20_Must_Know_Concept_MCQs.md) ([PDF](./financial-engineering-and-analytics/06_20_Must_Know_Concept_MCQs.pdf)) | 9-page pre-exam sprint with 20 fresh conceptual MCQs (`M1`–`M20`), plain-English Concept Bridge, and audio-friendly (TTS-ready) verbal term guide. |
