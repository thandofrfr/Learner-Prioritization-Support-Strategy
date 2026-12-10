# [Action-Oriented Project Title: e.g., Reducing Learner Dropout Risk via Early-Warning Scoring]

**[Live Interactive Dashboard Link]** | **[Presentation Deck / Case Study PDF]** | **[Dataset Source]**

![Project Hero Visual](Learner Prioritization & Support Strategy (1).pdf)
*(Tip: Embed a crisp screenshot of your main Power BI/Tableau dashboard, key chart, or final output table right here so recruiters see tangible results immediately.)*

---

## 1. Executive Summary
* **Business Problem:** Academic coordinators lacked a systematic way to identify at-risk students early in the term, leading to reactive rather than proactive support.
* **Solution:** Built an automated Python cleaning pipeline and rule-based prioritization model to segment 1,000+ student records by grade trajectory and structural barriers.
* **Key Impact / Headline Findings:**
  * **[Metric 1]:** Identified **107 persistent low-performing learners (10.7%)** scoring below 10 across consecutive assessments.
  * **[Metric 2]:** Isolated **high commute time + low weekly study time** as the strongest compounding risk factor among declining students.

---

## 2. Tech Stack & Methods
* **Data Cleaning & Transformation:** Python (`pandas`, `numpy`, `openpyxl`) / Excel
* **Analysis & Modeling:** Exploratory Data Analysis (EDA), Cohort/Trajectory Delta Scoring, Rule-Based Segmentation
* **Visualization & Reporting:** Power BI / Tableau / Matplotlib & Seaborn
* **Data Source:** [Name of dataset/API, record count, date range, and table structure]

---

## 3. Data Preparation & Key Engineering Decisions
*(Keep this concise—show hiring managers you understand messy real-world data.)*
* **Schema & Joins:** Merged [2] relational tables on `[student_id]` after resolving duplicate records and mismatched data types.
* **Handling Missing & Edge Cases:** Standardized inconsistent category labels and documented null handling for missing survey responses rather than dropping rows blindly. Filled in missing values (eg. Absences) using median of the whole column. 
* **Feature Engineering:** Created `[performance]` (e.g., `grade_delta = G2 - G1`) to capture momentum rather than relying solely on static snapshots.

---

## 4. Analytical Insights & Recommendations
| Finding | Supporting Evidence | Actionable Recommendation |
| :--- | :--- | :--- |
| **Tier 1 — Critical Risk** | 155 learners (23.9% of our cohort) | Mandatory 1-on-1 counseling, diagnostic assessments, and rapid remedial tutoring. |
| **Tier 2 — High Risk** | 170 learners (26.2%) | Small-group subject workshops and offline study packs. |
| **Tier 3 — Moderate Risk** | 152 learners (23.4%) | Preventative study habit coaching and progress monitoring. |

---

## 5. Limitations & Next Steps
* **Limitations:** Data had too much demographic information; sample limited to one academic year.
* **Next Steps:** Connect to a live SQL database, test logistic regression scoring, or track intervention outcomes.

---

## 6. Repository Structure
```text
├── data/
│   ├── raw/                 # Original immutable data or API extraction scripts
│   └── processed/           # Cleaned outputs ready for BI/reporting
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_eda_and_scoring.ipynb
├── assets/                  # Exported charts and dashboard screenshots
└── README.md
