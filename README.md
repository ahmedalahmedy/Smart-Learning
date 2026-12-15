# Smart-Learning

An early warning system for student success. Smart-Learning uses machine learning to flag students at risk of failing or withdrawing from a course, so instructors and advisors can step in before it is too late. Every flag comes with a clear explanation.

**Live dashboard:** https://eidm30328-tech.github.io/smart_learning

## The Problem

Students drop out or fail, and supervisors find out too late to help. Smart-Learning predicts this risk early, using real learning behaviour from the virtual learning environment (VLE).

## Key Features

- **Early warning model:** flags at-risk students by day 168 of the course.
- **Predict:** pass probability and risk class for a single student, with feature bars showing what drove the prediction.
- **Student profiles:** search any student by ID to see their activity, risk gauges, and a PDF report explaining why they are at risk.
- **Model tab:** tune the decision threshold and inspect errors live on the test set.
- **Overview:** KPIs and outcomes across modules and presentations, with filters.
- **AI chatbot (RAG):** answers questions in Arabic or English about the data, the dashboard, models, and student reports. It declines to guess when no relevant source is found.

## Data

The project uses the [Open University Learning Analytics Dataset (OULAD)](https://analyse.kmi.open.ac.uk/open_dataset).

| Table | Rows |
|---|---|
| studentRegistration | 32,593 |
| studentInfo | 32,593 |
| studentVle | 10,655,280 |
| studentAssessment | 173,912 |
| courses | 22 |
| vle | 6,364 |
| assessments | 206 |

**Target:** `at_risk` = 1 if the final result is *Fail* or *Withdrawn*; 0 if *Pass* or *Distinction*.

**Note:** `id_student` is not a unique key. Tables are joined on `code_module + code_presentation + id_student`.

## Methodology

1. **Merge and clean** the tables, and keep students still enrolled at day 168 (23,559 records).
2. **Engineer features** up to day 168 only, to avoid data leakage:
   - `total_clicks` and `active_days`
   - `pre_course_clicks`
   - `assessments_submitted` and `avg_score`
   - demographic attributes
3. **Train** LightGBM, CatBoost, and a weighted Logistic Regression.
4. **Validate** with a grouped split by student, so no student appears in more than one set (train 14,103 / validation 4,729 / test 4,727).
5. **Ensemble** the top three models with soft voting.
6. **Set the threshold** (0.3677) on validation data, then run one final evaluation on the test set.

## Results (Day 168, Soft Voting)

| Metric | Score |
|---|---|
| Accuracy | 86.61% |
| Precision | 78.71% |
| Recall | 82.43% |
| F1-score | 80.53% |
| ROC-AUC | 93.54% |
| PR-AUC | 90.68% |

On the test set (4,727 students), the model correctly identified 1,309 at-risk students and missed 279.

Day 28 and Day 168 are two separate experiments with different cutoffs and test sets, so the comparison should not be read as a single cause.

## Tech Stack

- Python, Pandas, NumPy
- Scikit-learn, LightGBM, CatBoost
- Dash and Plotly (dashboard)
- RAG-based chatbot
- Google Colab (model development)
- GitHub Pages (hosting)

## Getting Started

No installation is needed to use the dashboard. Open the [live dashboard](https://eidm30328-tech.github.io/smart_learning) in a browser.

To explore the model, open the Colab notebook linked in the project presentation.

## Team

- **Ahmed Gomaa Alahmedy Ahmed:** idea, vision, presentation design, data cleaning
- **Moataz Emad Eldien Hussein:** data exploration, cleaning, preprocessing, demo video
- **Mohrael Hany Zaghlol Kamel:** model development, evaluation, risk prediction
- **Mostafa Eid Kamil Abdallah:** dashboard, visualization, chatbot development
- **Safaa Salaheldin Saad Hassan:** chatbot development, demo video production

## Future Work

- Automatic early alerts
- Priority list for follow-up
- Retention reports
- Earlier prediction cutoffs
