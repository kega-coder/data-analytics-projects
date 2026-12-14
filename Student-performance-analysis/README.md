# Student Performance Data Analysis

A beginner Python project analysing the academic performance of 30 students across four subjects using Pandas, Matplotlib and Seaborn.

> **Note:** All data is simulated for educational purposes.

## Objectives

- Compare average marks across subjects.
- Identify students above and below the class average.
- Investigate how study hours and attendance relate to marks.
- Practise the workflow: load → check → analyse → visualise → conclude.

## Key Findings

- **Subjects:** History is highest (73.6), followed by Math (72.2), Science (72.1) and English (71.6).
- **Class average:** 72.4, with 14 of 30 students above it.
- **Attendance:** moderate positive correlation with average mark (r = 0.57).
- **Study hours:** weaker positive correlation (r = 0.36).
- **Attendance bands:** students at 90–100% averaged 82.3, compared with 62.2 below 70%. The increase is not steady: 70–79% averaged 77.4 and 80–89% averaged 74.8.

## Visualisations

![Average mark by subject](images/subject_averages.png)
![Students compared with the class average](images/students_vs_average.png)
![Study hours vs average mark](images/study_hours.png)
![Attendance vs average mark](images/attendance.png)
![Average mark by attendance band](images/attendance_bands.png)
![Correlation heatmap](images/correlation_heatmap.png)

Subject marks correlate strongly with `Average_Mark` partly because the average is calculated from them.

## Files

- `Student_Performance_Analysis.ipynb`: main notebook
- `student_performance.csv`: simulated input data
- `student_performance_analysed.csv`: output with calculated columns
- `images/`: exported charts

## Limitations

Simulated data, a small sample (n = 30) and linear correlation only. Correlation does not show cause.

## How to Run

1. Open `Student_Performance_Analysis.ipynb` in Google Colab.
2. Select **Runtime → Run all**.
3. Upload `student_performance.csv` when asked.

## What I Learned

- Checking written findings against the actual output.
- Setting category boundaries correctly with `pd.cut`.
