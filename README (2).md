# Applicant Behavior & Funnel Analysis – Internee.pk

## 📌 Objective
Analyze how applicants interact with Internee.pk's task portal to identify where users drop off in the application flow, using SQL-based funnel analysis on real-world web analytics data.

## 🧩 Approach
Since direct access to Internee.pk's analytics backend wasn't available, this project uses a public **user conversion funnel dataset** (sourced from Kaggle) and maps its stages onto Internee.pk's actual applicant journey:

| Original Stage | Mapped to Internee.pk Stage |
|---|---|
| Home Page | Landing Page |
| Search Page | Task Portal View |
| Payment Page | Start Submission |
| Payment Confirmation | Submit Work |

This mapping preserves the underlying behavioral pattern (browse → engage → commit → complete) while reframing it in the context of an internship task-submission flow.

## 🛠 Tools Used
- Python (Pandas) – data cleaning & relabeling
- SQLite / SQL – funnel and drop-off rate queries
- Google Colab – analysis environment

## 📊 Funnel Results

| Stage | Users | Drop-off from Previous Stage |
|---|---|---|
| Landing Page | 90,400 | — |
| Task Portal View | 45,200 | 50.0% |
| Start Submission | 6,030 | 86.66% |
| Submit Work | 452 | 92.5% |

## 🔍 Key Insight
The largest bottleneck occurs between **Task Portal View → Start Submission (86.66% drop-off)**. Out of every 100 applicants who view a task, only ~13 begin a submission — and of those, fewer than 8% complete it.

## ✅ Recommendations
1. **Simplify task guidelines** shown before "Start Submission" — long, dense instructions likely discourage applicants from starting.
2. **Add a progress/draft-save feature** during submission to reduce abandonment after starting.
3. **Improve Landing → Task Portal engagement** (50% drop) with clearer navigation or motivational prompts to explore available tasks.

## 📂 Repo Structure
```
internee-funnel-analysis/
├── data/
│   ├── Landing_Page.csv
│   ├── Task_Portal_View.csv
│   ├── Start_Submission.csv
│   ├── Submit_Work.csv
│   └── user_table.csv
├── notebooks/
│   └── funnel_analysis.ipynb
└── README.md
```

## 👩‍💻 Author
Areeba Imtiaz — Data Analyst | BI Enthusiast
[Fiverr: areebaimtiaz787](https://fiverr.com/areebaimtiaz787)
