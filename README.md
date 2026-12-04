# Classifying High-Stress Days from Smartphone Sensing: A CRISP-DM Analysis of StudentLife

**DBMS71008 Data Analytics, CA2 CRISP-DM Analytics Project** 

**Daniel Courtney (T00232682), BSc Computing with Software Development, MTU Kerry** 

**Lecturer: Andrew Shields** 

## Research question

> To what extent can passively sensed smartphone usage, sleep and physical activity distinguish days on which StudentLife participants report elevated stress from days on which they do not?

- **Task:** binary classification. The unit of analysis is one student on one day (a *student-day*).
- **Target:** `high_stress` is 1 when a student's mean stress severity for the day is 4 or more on a 1–5 scale.
- **Features:** `unlocked_hours`, `sleep_hours` (longest overnight phone lock), `sleep_missing` and `active_share` (the share of activity readings classified as walking or running).
- **Intended users:** university student support and wellbeing staff, planning outreach.
- **Objective:** outperform a majority-class baseline and an always-high-stress baseline on unseen students, with recall prioritised.

<br>

## Main findings

- 1,106 student-days from 40 students, split by student into 24 training, 8 validation and 8 test students.
- Logistic regression, a random forest and a multilayer perceptron performed about the same on validation. Logistic regression was chosen as the final model for its stability, joint-highest recall and interpretability.
- **On the test set**, logistic regression at a 0.20 threshold achieved recall 0.786, precision 0.254 and F1 0.384. That is **below the always-high-stress baseline (F1 0.424)**, so the objective was not met.
- The model mainly flags *unusual students* rather than *unusual days*, because it has no baseline for what is normal for each person.
- The features cover the whole day, so results describe **same-day classification, not early warning**.
- **Recommendation:** use the patterns (shorter sleep and lower activity on high-stress days, with a mid-term peak) for cohort-level outreach, not individual alerts.

<br>

## Dataset

| | |
|---|---|
| **Source** | Dartmouth StudentLife study (Wang et al., 2014), via the public Kaggle copy [dartweichen/student-life](https://www.kaggle.com/datasets/dartweichen/student-life) |
| **Original publisher** | [StudentLife study, Dartmouth College](https://studentlife.cs.dartmouth.edu/dataset) |
| **Population** | 48 students from one computer science class, Dartmouth College, Hanover, New Hampshire, USA |
| **Period** | 10-week spring term, 27 March – 31 May 2013 (US Eastern Time) |
| **Streams used** | Stress EMA (target), phone lock (unlocked time and sleep proxy), activity inference (physical activity), Sleep EMA (proxy validation only) |
| **Licence** | No explicit licence is stated. The study team asks users to cite Wang et al. (2014). |

**The raw data is not included in this repository** because of its size and licensing. The `data/` folder is in `.gitignore`. The notebook downloads the dataset automatically (see below).

The **data dictionary** is in section 2.2.4 of the notebook.

<br>

## Repository structure

```
├── README.md
├── requirements.txt
├── notebooks/
│   └── T00232682_Courtney_CA2_Notebook.ipynb   # Main CRISP-DM notebook (Phases 1–6, reflection, AI statement, AI log)
├── paper/
│   └── T00232682_Courtney_CA2_Paper.pdf        # 4-page research paper
├── figures/                                     # Figures used in the paper
├── references/                                  # Reference list
└── data/                                        # Not committed (gitignored)
```

<br>

## Setup and how to run

**Requirements:** Python 3.14.6. The package versions are pinned in `requirements.txt`.

1. **Clone the repository**
   ```bash
   git clone https://github.com/dan-1379/Data-Analytics-Project.git
   cd Data-Analytics-Project
   ```
2. **Create a virtual environment and install the dependencies**
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. **Open the notebook**
   ```bash
   jupyter notebook notebooks/T00232682_Courtney_CA2_Notebook.ipynb
   ```
   It also opens in VS Code with the Jupyter extension.
4. **Run all cells.** Use *Kernel → Restart & Run All*. The first cell downloads the dataset with `kagglehub` into its local cache, so no manual download or file paths are needed. If Kaggle asks for authentication, add a Kaggle API token as described in the [kagglehub documentation](https://pypi.org/project/kagglehub/).

The notebook runs top to bottom after a restart, with no absolute paths.

<br>

## Reproducibility

- The student-level split uses `GroupShuffleSplit(random_state=42)`. The random forest and MLP also use seed 42, and their stability is checked across seeds 0–4.
- Imputation and scaling are fitted on the training students only.
- The test set is used once, for the final model.
- Software versions are printed in the notebook and pinned in `requirements.txt`.

<br>

## Project status

**Complete.** Submitted on 4 December 2026. The repository's commit history shows how the project developed, including changes made in response to feedback.

<br>

## AI use

Generative AI (Claude, Anthropic) was used during this project under AIAS Level 3. The full Responsible AI Collaboration Statement is in section 7.2 of the notebook, and every interaction is recorded in the AI Use Log (Appendix A of the notebook).