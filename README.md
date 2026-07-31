# 📐 JEE Score Analysis — An EDA Case Study on Coaching Institute Performance

An exploratory analysis of JEE (Joint Entrance Examination) score data from a coaching institute — uncovering what separates top performers from strugglers and how batches, attendance, and test progression shape final outcomes.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![EDA](https://img.shields.io/badge/Type-EDA%20Case%20Study-success)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualisation-4C72B0)
![Domain](https://img.shields.io/badge/Domain-Education%20Analytics-orange)

---

## 📌 Context & Problem

JEE is one of the world's most competitive engineering entrance exams. Coaching institutes invest heavily in preparing students, yet outcomes vary widely within the same batch. Grounded in real coaching-industry operational experience, this study asks:

- What **score patterns** distinguish high performers across Physics, Chemistry, and Mathematics?
- Do **batch, attendance, and mock-test trajectories** predict final performance?
- Where should the institute **intervene earliest** for at-risk students?

---

## 📊 Dataset

Student-level records covering:

- **Academics** — subject-wise scores (Physics / Chemistry / Maths), mock test series scores, ranks
- **Engagement** — attendance, batch, study hours
- **Demographics** — category, board background, city/centre

---

## 🔬 Analysis Approach

1. **Data cleaning** — score standardisation, missing test entries, outlier checks
2. **Univariate analysis** — subject-wise score distributions and overall performance spread
3. **Subject-wise comparison** — which subject drags aggregate scores down most
4. **Correlation analysis** — mock test scores vs final performance; attendance vs scores
5. **Cohort analysis** — batch-wise and centre-wise performance gaps
6. **Trajectory analysis** — score progression across the mock test series

---

## 💡 Key Insights

- **Mathematics** shows the widest score variance — it separates ranks more than any other subject
- **Mock test trajectory beats any single score** — students improving across the series outperform those with flat high scores
- **Attendance correlates strongly with performance** up to a threshold, after which returns diminish
- Performance gaps **between batches** point to teaching/environment effects, not just student ability

---

## 🎯 Recommendations

- Flag students with declining mock-series trajectories by mid-course, not after finals
- Direct remedial focus toward Mathematics, where intervention moves ranks most
- Study top-batch practices and replicate them across weaker batches

---

## 🛠️ Tech Stack

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## 🚀 How to Run

```bash
git clone https://github.com/Kailaswadje/JEE-Score-Analysis-An-EDA-Case-Study-on-Coaching-Institute-Performance.git
cd JEE-Score-Analysis-An-EDA-Case-Study-on-Coaching-Institute-Performance
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

---

## 👤 Author

**Kailas Wadje** — MSc Data Science & AI, University of Liverpool
*Background: operations & management, Allen Career Institute*
[GitHub](https://github.com/Kailaswadje) · [LinkedIn](https://www.linkedin.com/in/kwadaje/)

⭐ Star the repo if you found it useful!
