# JEE Score Analysis — EDA Case Study (Coaching Institute Performance)

An exploratory data analysis of **1,200 JEE aspirants' exam results** — 900 JEE Main and 300 JEE Advanced candidates — across 6 regional centres and 3 academic batches (2022-23 to 2024-25), diagnosing where students lose marks and which centres need academic intervention.

## Business Objective

Coaching institutes live and die by qualification rates. This analysis breaks down performance by exam type, subject, region, gender, and batch to answer the questions academic heads actually ask: *Which subjects need reinforcement? Which centres are underperforming? Are outcomes improving year over year?*

## Dataset

| Property | Detail |
|---|---|
| Records | 1,200 students × 12 columns |
| Exam split | JEE Main: 900 (max 300 marks) · JEE Advanced: 300 (max 360 marks) |
| Coverage | 6 regions (Mumbai, Pune, Nashik, Nagpur, Aurangabad, Nanded) · 3 batches |
| Metrics | Subject scores (Physics/Chemistry/Maths), total, percentile, rank, qualification status |
| Data quality | No missing values, no duplicates |

## Headline Findings

**Qualification rates**
- Overall: **38.8%** qualified — JEE Main at **37.8%**, JEE Advanced at **41.7%**
- Batch trend improved from 36.9% (2022-23) to 40.2% (2023-24), settling at 38.6% (2024-25)

**Subject performance is remarkably balanced**
- JEE Main means sit within 0.3 marks of each other: Maths 61.6, Physics 61.5, Chemistry 61.3 (out of 100)
- All three subjects correlate ~0.95 with total score — no single subject is dragging students down; gains must come from across-the-board problem-solving depth, not one remedial subject
- JEE Advanced means (out of 120): Chemistry 55.7, Maths 55.2, Physics 54.8 — proportionally lower, reflecting the harder paper

**Regional gaps are real but modest**
- **Nashik leads on average score (189.0/300 ≈ 63.0%)**; **Mumbai leads on qualification rate (42.8%)**
- **Nanded trails on both** (181.6 average, 35.0% qualified) — a 7.8-point qualification gap versus Mumbai that marks it as the priority centre for mentoring support

**Equity check**
- Gender outcomes are nearly identical: 39.2% (male) vs 38.0% (female) qualification — no systemic gap
- Total score and percentile correlate at 0.97, confirming internal score consistency

## Analysis Approach

1. **Data Profiling** — structure, types, completeness across 12 fields
2. **Exam-Aware Analysis** — JEE Main and Advanced analysed separately (different maximum marks)
3. **Univariate Analysis** — score, percentile, and rank distributions
4. **Segment Analysis** — performance sliced by subject, region, gender, batch, and exam type
5. **Correlation Analysis** — subject contributions to total score, score–percentile consistency

## Recommendations

1. Strengthen **problem-solving depth across all three subjects** — the balanced profile means single-subject remedial classes won't move qualification rates
2. **Deploy targeted mentoring at Nanded** to close the 7.8-point qualification gap with Mumbai
3. For Advanced aspirants, focus on **higher-order MCQs and integer-type questions** where the harder paper costs the most marks
4. **Monthly mock tests with batch-wise percentile tracking** to sustain the 2023-24 improvement

## Tech Stack

`Python` · `pandas` · `NumPy` · `seaborn` / `matplotlib`

## Repository Structure

```
├── JEE_Score_Analysis_EDA.ipynb   # Full analysis notebook
├── jee_scores_dataset.csv         # Dataset (1,200 students)
└── README.md
```

## How to Run

```bash
pip install pandas numpy seaborn matplotlib
jupyter notebook JEE_Score_Analysis_EDA.ipynb
```

---

*Author: Kailas Wadje — MSc Data Science & AI, University of Liverpool. Inspired by operations experience at Allen Career Institute, Nanded.*
