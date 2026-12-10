# Quantitative & Engineering Study Guidelines

An open-source, multi-field collection of self-contained study guides, formula references, visual diagnostic handbooks, algebra playbooks, and practice drills across **Data Science & Machine Learning** and **Systems Dynamics & Control**.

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
└── systems-dynamics-and-control/
    ├── README.md
    ├── 01_Master_Study_Guide_and_Mock_Exam.pdf
    ├── 02_Exam_Question_Playbook_and_Algebra_Tricks.pdf
    ├── 03_Formula_Reference_and_MCSQ_Survival_Guide.pdf
    └── figures/
        ├── fig1_block_diagrams.png
        ├── fig2_second_order_damping.png
        ├── fig3_splane_pole_responses.png
        ├── fig4_root_locus_cases.png
        ├── fig5_adding_pole_vs_zero.png
        ├── fig6_pid_zn_tuning.png
        ├── fig7_state_feedback_observer.png
        └── fig8_third_pole_and_zero.png
```

---

## Study Fields Directory

| Study Field | Folder | Core Scope |
|---|---|---|
| **Data Science & Machine Learning** | [data-science-and-machine-learning/](./data-science-and-machine-learning/README.md) | Statistical learning foundations, linear regression & diagnostics, classification, resampling, regularization, nonlinear modeling, trees & ensembles, SVMs, PCA/PCR, and deep learning. |
| **Systems Dynamics & Control** | [systems-dynamics-and-control/](./systems-dynamics-and-control/README.md) | Laplace transforms, transfer functions, multi-input block diagrams, 2nd-order transient specs, steady-state error, Routh–Hurwitz stability, root locus, PID & Ziegler–Nichols tuning, and state-space feedback/observer design. |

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
