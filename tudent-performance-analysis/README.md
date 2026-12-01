# 📊 Student Performance Data Analysis

A beginner Python project analysing student academic performance
across four subjects using **Pandas, Matplotlib and Seaborn**.

>  **Note:** All data is **simulated** for educational purposes.

##  Project Objectives
- Compare average marks across subjects.
- Identify students above and below the class average.
- Investigate the relationship between study hours, attendance and marks.
- Practise the full data-analysis workflow:
  import → clean → analyse → visualise → conclude.

## Tools & Libraries
- Python 3
- Google Colab
- Pandas, NumPy, Matplotlib, Seaborn

##  Key Findings
- **Top subject:** History (71.7 avg), with Math (71.1), Science (70.9) and English (70.7) all within 1 mark — subject differences are minimal.
- **Class average:**  71.2 marks; **15 of 30** students scored above it.
- **Study hours:** strong positive correlation with average marks (r ≈ 0.89) — very strong.
- **Attendance:** higher attendance bands show clearly higher average marks (r ≈ 0.42) — students attending 90–100% averaged ~76 marks vs ~66 for those below 70%..

##  Visualisations

| Chart | Purpose |
|-------|---------|
| Bar chart | Average mark per subject |
| Bar chart | Students vs class average |
| Scatter + regression | Study hours vs average mark |
| Scatter + regression | Attendance vs average mark |
| Bar chart | Average mark per attendance band |
| Heatmap | Correlation matrix |

![Subject Averages](images/subject_averages.png)
![Study Hours](images/study_hours.png)

## Files
- `Student_Performance_Analysis.ipynb` — main notebook
- `student_performance.csv` — simulated input data
- `student_performance_analysed.csv` — output with computed fields

##  Limitations
Simulated data, small sample (n = 30), linear correlation only,
no causal inference.

## ▶️ How to Run
1. Open `Student_Performance_Analysis.ipynb` in Google Colab.
2. Run all cells (`Runtime → Run all`).
