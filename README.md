# S4-LAB_24BSE2223-A
---

## 24BSE2223-A: Probability and Random Processes

---


# Course Overview

Welcome to the digital laboratory manual for **24BSE2223-A: Probability and Random Processes**. This manual bridges **first-principles probability theory**, **reproducible Python computation**, and **AI-era statistical reasoning**—moving beyond black-box API calls to diagnostic thinking, simulation-based inference, and machine learning foundations.

## Institutional Vision & Mission

**Vision:** To become a globally recognised dynamic institution fostering excellence in education, research and innovation leading to a sustainable and progressive society, while upholding a value system with trust and empowerment at all levels.

**Mission:**

- Transform adults into professionals capable of augmenting positive change.
- Inculcate confidence and commitment by ensuring holistic development.
- Create an ecosystem that fosters advances in technology, research and innovation.

## Course Outcomes (COs)

After successful completion of the course, students will be able to:

| CO | Description | Mapped Labs |
|:---|:------------|:------------|
| **CO1** | Apply descriptive statistics, robust estimators, and basic probability to analyze and interpret engineering data computationally. | Labs 01–03 |
| **CO2** | Apply discrete probability distributions (Binomial, Poisson) to model, verify, and solve engineering and ML classification problems. | Labs 04–05 |
| **CO3** | Apply continuous probability distributions (Normal, Uniform, Exponential) to model uncertainty, perform inverse transform sampling, and detect anomalies. | Labs 06–08 |
| **CO4** | Apply large-sample inference, Central Limit Theorem simulations, Z-tests, and bootstrap confidence intervals to real-world data. | Lab 09 |
| **CO5** | Apply small-sample inference ($t$-tests, $\chi^2$ goodness-of-fit) to compare systems and validate distributional assumptions. | Lab 10 |
| **CO6** | Simulate and verify stochastic processes—including Wide-Sense Stationary (WSS) signals and Poisson arrival/queuing systems. | Labs 11–12 |

## CO–PO Mapping

| CO | PO1 | PO2 | PO3 | PO4 | PO5 | PO6 | PO7 | PO8 | PO9 | PO10 | PO11 |
|:---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:----:|:----:|
| **CO1** | 3 | 3 | - | 2 | 3 | - | - | 1 | - | - | - |
| **CO2** | 3 | 3 | - | 2 | 3 | - | - | 1 | - | - | - |
| **CO3** | 3 | 3 | - | 2 | 3 | - | - | 1 | - | - | - |
| **CO4** | 3 | 3 | - | 2 | 3 | - | - | 1 | - | - | - |
| **CO5** | 3 | 3 | - | 2 | 3 | - | - | 1 | - | - | - |
| **CO6** | 3 | 3 | - | 2 | 3 | - | - | 1 | - | - | - |

*Correlation levels: 1 – Low, 2 – Medium, 3 – High, `-` – No Correlation.*

## Digital Lab & Academic Integrity Guidelines

1. **Reproducibility First:** Every simulation must use an explicit random generator seed (`rng = np.random.default_rng(42)` or your roll number) so results are verifiable.
2. **Verify Before Interpreting:** Never accept a library output blindly. Check sample-size convergence, distributional assumptions (e.g., variance-to-mean ratio, Q-Q plots), and theoretical overlays.
3. **Roll-Number Parameterization:** Use your unique university roll number to seed assigned application problems as instructed in each lab.
4. **AI-Era Academic Integrity:** Using AI assistants to debug syntax is permitted, provided you can explain every mathematical assumption, diagnostic plot, and inference in your viva voce.
5. **Lab Hygiene:** Save notebooks/scripts regularly, push clean commits to your lab repository, and power down workstations responsibly after sessions.

# Rubrics for Continuous Evaluation

Continuous internal evaluation (**25 Marks**) is structured across three components with non-overlapping proficiency bands.

| No. | Criterion | Exceptional (80%–100%) | Highly Proficient (60%–79%) | Adequate (50%–59%) | Moderate (40%–49%) | Unsatisfactory (< 40%) |
|:---:|:---|:---|:---|:---|:---|:---|
| **1** | **Laboratory Performance (15 Marks)** | Demonstrates mastery of both first-principles theory and Python implementation; actively engages and validates assumptions independently. | Demonstrates strong understanding of theoretical concepts and experimental workflows; active engagement throughout the session. | Demonstrates moderate understanding of core principles and Python implementation with minor guidance needed. | Shows limited grasp of theory and coding workflow; incomplete engagement during the lab session. | Hesitant with both statistical theory and Python execution; incomplete participation. |
| **2** | **Digital Record / Output (5 Marks)** | Accurate numerical results, diagnostic plots, and statistically sound inference grounded in theoretical verification; submitted on time. | Accurate results and proper inference with minor omissions in diagnostic checks; submitted on time. | Results and inference are partially correct; submitted within the stipulated deadline. | Results partially accurate; statistical inference missing or unsupported; submitted on time. | Results and inference incorrect; digital record not submitted within the stipulated time. |
| **3** | **Viva Voce (5 Marks)** | Answers all viva questions accurately, explaining underlying assumptions, edge cases, and AI/engineering relevance. | Answers at least 75% of questions accurately with only minor conceptual gaps. | Answers at least 50% of questions accurately, covering essential concepts. | Answers at least 40% of questions accurately, showing significant conceptual gaps. | Answers fewer than 40% of questions accurately, indicating insufficient theoretical preparation. |
