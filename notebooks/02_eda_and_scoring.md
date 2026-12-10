## Early-Indicator Rules-Based Triage System

> [!NOTE]
> **Leakage & Fairness Guardrail:** This triage model scores learners on a **0 to 10 point scale** using strictly five pre-midterm indicators (`G1`, `failures`, `studytime`, `absences`, and `schoolsup`). Second-term grades (`G2`), final grades (`G3`), and all demographic/lifestyle attributes are excluded from the decision rules to prevent target leakage and demographic profiling.

---

### 1. Data Isolation & Input Preparation

Isolate `student_id` and the five permitted early indicators from the cleaned dataset, median-imputing (`2`) any invalid or missing `absences` values and casting them to integers before scoring.

```python
import pandas as pd
import numpy as np

# Load cleaned dataset and sanitize absences (median = 2)
df = pd.read_excel("CAPSTONE WORKBOOK.xlsx", sheet_name="cleaned_data")
valid_median = int(df.loc[df["absences"].between(0, 100), "absences"].median())
df["absences"] = (
    df["absences"]
    .where(df["absences"].between(0, 100), np.nan)
    .fillna(valid_median)
    .astype(int))

# Restrict features strictly to early indicators (no G2, G3, or demographics)
triage_df = df[["student_id", "G1", "failures", "studytime", "absences", "schoolsup"]].copy()
```

---

### 2. Facilitator Point-Scoring Rules

Facilitators calculate an explainable risk score by evaluating each learner across five threshold rules (`n = 649`):

| Rule | Indicator | Condition / Threshold | Points | Cohort Flagged |
| :--- | :--- | :--- | :---: | :---: |
| **Rule 1** | First-Term Grade (`G1`) | `G1 < 10` (Failing) / `10 <= G1 <= 11` (Borderline) / `G1 >= 12` | **+3** / **+1** / **0** | **157** (24.2%) / **186** (28.7%) |
| **Rule 2** | Prior Failures (`failures`) | `failures >= 2` / `failures == 1` / `failures == 0` | **+3** / **+2** / **0** | **30** (4.6%) / **70** (10.8%) |
| **Rule 3** | Weekly Study Time (`studytime`) | `studytime == 1` (`< 2 hrs/wk`) / `studytime >= 2` | **+1** / **0** | **212** (32.7%) |
| **Rule 4** | Absences (`absences`) | `absences >= 10` / `6 <= absences <= 9` / `absences < 6` | **+2** / **+1** / **0** | **67** (10.3%) / **98** (15.1%) |
| **Rule 5** | School Support (`schoolsup`) | `schoolsup == "yes"` / `schoolsup == "no"` | **+1** / **0** | **68** (10.5%) |

#### Rule 1: First-Term Academic Performance (`G1`)
* **`G1 < 10` (Failing Grade):** **+3 points** — flags **157 students** (24.2%)
* **`10 <= G1 <= 11` (Borderline):** **+1 point** — flags **186 students** (28.7%)
* **`G1 >= 12` (On Track):** **0 points** — **306 students** (47.1%)

```python
triage_df["pts_G1"] = np.select(
    [triage_df["G1"] < 10, triage_df["G1"].between(10, 11)],
    [3, 1],
    default=0
)
```

#### Rule 2: Historical Academic Failures (`failures`)
* **`failures >= 2`:** **+3 points** — flags **30 students** (4.6%)
* **`failures == 1`:** **+2 points** — flags **70 students** (10.8%)
* **`failures == 0`:** **0 points** — **549 students** (84.6%)

```python
triage_df["pts_failures"] = np.select(
    [triage_df["failures"] >= 2, triage_df["failures"] == 1],
    [3, 2],
    default=0
)
```

#### Rule 3: Weekly Study Volume (`studytime`)
* **`studytime == 1` (`< 2` hours/week):** **+1 point** — flags **212 students** (32.7%)
* **`studytime >= 2` (`>= 2` hours/week):** **0 points** — **437 students** (67.3%)

```python
triage_df["pts_studytime"] = np.where(triage_df["studytime"] == 1, 1, 0)
```

#### Rule 4: Absence / Attendance Warning (`absences`)
* **`absences >= 10`:** **+2 points** — flags **67 students** (10.3%)
* **`6 <= absences <= 9`:** **+1 point** — flags **98 students** (15.1%)
* **`absences < 6`:** **0 points** — **484 students** (74.6%)

```python
triage_df["pts_absences"] = np.select(
    [triage_df["absences"] >= 10, triage_df["absences"].between(6, 9)],
    [2, 1],
    default=0
)
```

#### Rule 5: Institutional Support Requirement (`schoolsup`)
* **`schoolsup == "yes"` (Enrolled in extra school support):** **+1 point** — flags **68 students** (10.5%)
* **`schoolsup == "no"`:** **0 points** — **581 students** (89.5%)

```python
triage_df["pts_schoolsup"] = np.where(triage_df["schoolsup"] == "yes", 1, 0)
```

---

### 3. Score Aggregation & Tie-Breaking Protocol

#### Step 1: Score Summation
Sum the points across all five rules to produce each learner's total `risk_score` (`0` to `10`).

```python
rule_cols = ["pts_G1", "pts_failures", "pts_studytime", "pts_absences", "pts_schoolsup"]
triage_df["risk_score"] = triage_df[rule_cols].sum(axis=1)
```

#### Step 2: Tier Allocation
Assign each learner to an intervention tier based on their total `risk_score`:

| Priority Tier | Score Threshold | Cohort Count | Share of Cohort |
| :--- | :---: | :---: | :---: |
| **Tier 1: Critical Risk** | `risk_score >= 4` | **155** | 23.9% |
| **Tier 2: High Risk** | `2 <= risk_score <= 3` | **170** | 26.2% |
| **Tier 3: Moderate Risk** | `risk_score == 1` | **152** | 23.4% |
| **Tier 4: Low Risk / On Track** | `risk_score == 0` | **172** | 26.5% |

```python
triage_df["tier"] = np.select(
    [
        triage_df["risk_score"] >= 4,
        triage_df["risk_score"].between(2, 3),
        triage_df["risk_score"] == 1
    ],
    [
        "Tier 1: Critical Risk",
        "Tier 2: High Risk",
        "Tier 3: Moderate Risk"
    ],
    default="Tier 4: Low Risk / On Track"
)
```

#### Step 3: Deterministic Tie-Breaking & Prioritization Queue
When facilitators must rank learners who share the exact same `risk_score`, break ties sequentially without code using three rules:
1. **Lowest `G1` score first** (largest academic deficit below the passing mark of `10`).
2. **Highest `failures` count first** (greatest historical course-repeat burden).
3. **Highest `absences` count first** (most severe classroom disengagement).

```python
prioritized_queue = triage_df.sort_values(
    by=["risk_score", "G1", "failures", "absences"],
    ascending=[False, True, False, False]
).reset_index(drop=True)

# Display top 10 highest-priority learners for immediate facilitator outreach
cols = ["student_id", "G1", "failures", "studytime", "absences", "schoolsup", "risk_score", "tier"]
print(prioritized_queue[cols].head(10))
```
