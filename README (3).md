# Applicant Behavior & Funnel Analysis — Internee.pk

## 📌 Objective
Analyze how applicants interact with Internee.pk's Task Portal to understand where users drop off during the application/submission process, and identify the biggest bottleneck holding back conversions — using SQL-based funnel analysis.

---

## 🧩 Approach

Direct access to Internee.pk's live analytics backend wasn't available, so this project uses a public **user conversion funnel dataset** (sourced from Kaggle) and reframes its stages to match Internee.pk's actual applicant journey. The underlying behavioral pattern — browse → engage → commit → complete — is the same one that applies to any platform where users move through a multi-step funnel.

| Original Dataset Stage | Mapped to Internee.pk Stage | Meaning |
|---|---|---|
| Home Page | **Landing Page** | User visits the site |
| Search Page | **Task Portal View** | User opens the Task Portal and sees available tasks |
| Payment Page | **Start Submission** | User clicks "Start Submission" on a task |
| Payment Confirmation | **Submit Work** | User completes and submits the task |

---

## 🛠 Tools Used
- **Python (Pandas)** — data cleaning and relabeling
- **SQLite / SQL** — funnel construction and drop-off calculations
- **Google Colab** — analysis environment
- **Matplotlib** — funnel visualization

---

## 📊 Funnel Results

| Stage | Users Remaining | Users Lost vs. Previous Stage | % Lost vs. Previous Stage |
|---|---|---|---|
| Landing Page | 90,400 | — | — |
| Task Portal View | 45,200 | 45,200 | 50.0% |
| Start Submission | 6,030 | 39,170 | 86.66% |
| Submit Work | 452 | 5,578 | 92.5% |

**How to read this:** each percentage is calculated against the *previous* stage's number — not against the original 90,400. For example, the 92.5% drop at the last stage means that of the 6,030 people who started a submission, 92.5% of them never finished it (5,578 people). It does **not** mean 92.5% of all 90,400 original visitors failed to submit.

---

## 🔍 Identifying the Real Bottleneck

A high drop-off **percentage** doesn't always mean the biggest **bottleneck**. The bottleneck is the stage that loses the most people in absolute numbers — because that's where fixing the problem has the largest possible impact.

| Stage | % Lost | Actual People Lost |
|---|---|---|
| Landing Page → Task Portal View | 50.0% | 45,200 |
| **Task Portal View → Start Submission** | **86.66%** | **39,170** |
| Start Submission → Submit Work | 92.5% | 5,578 |

While the last stage has the highest *percentage* drop-off (92.5%), it only affects a small pool of 6,030 users. The **Task Portal View → Start Submission** stage loses far more people overall (39,170) — making it the true bottleneck both in scale and potential impact.

### ✅ Conclusion
> **The biggest bottleneck is Task Portal View → Start Submission.** The majority of applicants who view a task never even attempt it. Fixing this stage has the highest potential to improve overall completion, since it affects the largest pool of users.

---

## 💡 Recommendations

1. **Simplify task instructions/guidelines** shown before "Start Submission" — long or dense instructions likely discourage applicants from attempting the task at all (see the "Task Instructions" panel structure in Internee.pk's UI as an example of where friction may occur).
2. **Add a quick-start option** — a short checklist or summary view before the full guidelines, so applicants aren't intimidated by a wall of text.
3. **Improve Landing → Task Portal engagement** (50% drop) with clearer navigation, prompts, or highlighting available tasks earlier in the user journey.
4. **Add a save-draft/progress indicator** during submission to reduce the smaller, but still meaningful, drop-off after a user has started (92.5%).

---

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

---

## 👩‍💻 Author
**Areeba Imtiaz** — Data Analyst | BI Enthusiast
[Fiverr: areebaimtiaz787](https://fiverr.com/areebaimtiaz787)
