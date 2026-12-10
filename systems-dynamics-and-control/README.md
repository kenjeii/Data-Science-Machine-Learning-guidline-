# Systems Dynamics & Control Guidelines

An open-source, self-contained study reference covering classical and modern feedback control theory, Laplace & transfer function modeling, stability analysis, root locus, PID tuning, and state-space control design (aligned with *Modern Control Systems* by Dorf & Bishop).

[← Back to Multi-Field Study Guidelines](../README.md)

## Repository Contents

| File | Description |
|---|---|
| [01_Master_Study_Guide_and_Mock_Exam.pdf](./01_Master_Study_Guide_and_Mock_Exam.pdf) | Comprehensive 50-page textbook-style revision guide featuring reconstructed formulas, full step-by-step worked walkthroughs, conceptual & multiple-choice playbooks, 8 annotated diagnostic graphs, and a full-length Mock Exam (30 MCSQs + 8 calculation problems) with complete solutions. |
| [02_Exam_Question_Playbook_and_Algebra_Tricks.pdf](./02_Exam_Question_Playbook_and_Algebra_Tricks.pdf) | Exam-oriented 21-page calculation playbook organized into 10 problem archetypes with zero-skipped-step derivations and mechanical algebra shortcuts (poles & zeros rules, 2×2 & 3×3 determinant vs. rank checks, LCD fraction clearing, and 10-second trace/determinant verification). |
| [03_Formula_Reference_and_MCSQ_Survival_Guide.pdf](./03_Formula_Reference_and_MCSQ_Survival_Guide.pdf) | Fast 13-page reference pairing general textbook formulas side-by-side with convenient exam-ready forms (Part A), followed by 8 high-probability conceptual MCSQ buckets and instant-answer triggers (Part B). |
| [figures/](./figures) | 8 high-DPI annotated control system diagrams for visual study and rapid plot recognition. |

## Core Areas Covered

1. **Control System Architectures & Mathematical Modeling** — Open-loop vs. closed-loop control, feedback sensitivity, linear vs. nonlinear dynamical models (spring–mass–damper, population/logistic growth, compartmental & physiological models), and Laplace transforms of ODEs with zero/non-zero initial conditions.
2. **Transfer Functions & Multi-Input Block Diagrams** — Superposition for reference tracking $R(s)$, external disturbances $T_d(s)$, and sensor measurement noise $N(s)$; nested inner-loop reduction and tracking-vs.-noise trade-offs.
3. **Transient Response & Steady-State Error** — Second-order parameters ($\zeta, \omega_n, \omega_d, T_r, T_p, P.O., T_s$), $s$-plane pole geography, $10\times$ higher-order pole/zero dominance rules, Final Value Theorem validity, System Type ($K_p, K_v, K_a$), and non-unity feedback error analysis.
4. **Stability & Routh–Hurwitz Criterion** — BIBO stability, Routh array sign-change counting, parametric stability bounds, $j\omega$-axis crossings, and degenerate special cases (isolated zero, all-zero row auxiliary polynomial, repeated $j\omega$ roots).
5. **Root Locus Analysis** — Parameter isolation, real-axis segment rules, asymptotes, breakaway/break-in points, and the stabilizing vs. destabilizing effects of adding open-loop zeros vs. poles.
6. **PID Controllers & Tuning** — P, I, PI, D, PD, and PID characteristics, first- vs. second-order plant effects, parametric gain trends (Dorf Table 7.4), manual quarter-amplitude decay tuning, and closed-loop Ziegler–Nichols tuning ($K_U, P_U$).
7. **State-Space Analysis & Modern Control Design** — ODE-to-state-space conversion, state transition matrix $\Phi(t) = e^{At}$, state-to-transfer-function conversion and pole–zero cancellation, controllability ($P_c$) and observability ($P_o$) rank tests, full-state feedback ($K$) and Luenberger observer ($L$) design via Ackermann’s formula, and the Separation Principle.

## Visual Study Figures (`figures/`)

| Figure | Topic Covered |
|---|---|
| [fig1_block_diagrams.png](./figures/fig1_block_diagrams.png) | Open-loop vs. closed-loop signal flow with disturbance $T_d(s)$ and sensor noise $N(s)$ |
| [fig2_second_order_damping.png](./figures/fig2_second_order_damping.png) | Second-order unit-step responses across damping ratio $\zeta$ and transient specifications ($T_r, T_p, P.O., T_s$) |
| [fig3_splane_pole_responses.png](./figures/fig3_splane_pole_responses.png) | $s$-plane pole locations mapped to transient decay and oscillation response shapes |
| [fig4_root_locus_cases.png](./figures/fig4_root_locus_cases.png) | Real-axis two-pole/one-zero root loci vs. circular complex breakaway locus |
| [fig5_adding_pole_vs_zero.png](./figures/fig5_adding_pole_vs_zero.png) | Effect of adding an open-loop LHP zero (stabilizing) vs. adding an open-loop pole (destabilizing) |
| [fig6_pid_zn_tuning.png](./figures/fig6_pid_zn_tuning.png) | P / PI / PD / PID step response comparison and Ziegler–Nichols ($K_U, P_U$) vs. quarter-amplitude decay |
| [fig7_state_feedback_observer.png](./figures/fig7_state_feedback_observer.png) | Full-state variable feedback and Luenberger full-state observer architectures |
| [fig8_third_pole_and_zero.png](./figures/fig8_third_pole_and_zero.png) | Effects of a third closed-loop pole vs. a closed-loop zero and $10\times$ dominance thresholds |
