# Predicting Smoking Status from Routine Health Check-up Data

**UAS Take-Home Project — Enterprise Analytics (ISYS6933003)**

| | |
|---|---|
| Name | Anantara Razqa Farisdiawan |
| NIM | 2802477175 |
| Class | [CLASS] |

## Case summary

A national health insurance provider runs free annual health check-ups and a smoking cessation counselling programme with a limited budget. Smoking status is self-reported and often under-reported, so the Health Promotion Division does not know which members to invite, and random invitations waste most of the budget on non-smokers. This project cleans 55,692 public check-up records (44,552 after removing duplicates), describes how smoking differs across gender, age and health indicators, trains a model that predicts smoking from check-up results (Random Forest, ROC-AUC 0.842 versus 0.837 for a Logistic Regression baseline), and simulates how many top-risk members to invite. Under the stated assumptions, inviting the top 40% of members by predicted risk reaches 72% of all smokers and gives an expected net benefit of about Rp 324 million per 10,000 members, compared with a loss of about Rp 266 million for random invitations.

## Dataset

- **Name:** Body Signal of Smoking (kukuroo3, 2022)
- **Source URL:** https://www.kaggle.com/datasets/kukuroo3/body-signal-of-smoking
- **License:** CC0: Public Domain
- **File:** `data/raw/smoking.csv` (55,692 rows × 27 columns, 6.3 MB)

## Key questions

| Type | Key question |
|---|---|
| Descriptive | How does smoking prevalence differ by gender and age group, and which check-up indicators differ most between smokers and non-smokers? |
| Predictive | Can routine check-up results predict whether a member smokes, how accurately (ROC-AUC, F1), and which indicators drive the prediction? |
| Prescriptive | Given a fixed counselling budget, which members should be invited and how many, and what net benefit can the programme expect compared with random invitations? |

## Dashboard

- **Public link (GitHub Pages):** https://razbob67.github.io/uas-2802477175-smoking-prediction/dashboard/dashboard.html
- **File in this repository:** [`dashboard/dashboard.html`](dashboard/dashboard.html). Download it and open it in any browser; no login or internet connection is needed.
- Screenshots: [`dashboard/screenshots/`](dashboard/screenshots/)

## Repository structure

```
uas-2802477175-smoking-prediction/
├── README.md
├── report/        Report_2802477175_Anantara_Razqa_Farisdiawan.pdf, figures/
├── notebook/      2802477175_analysis.ipynb, dashboard_template.html
├── dashboard/     dashboard.html, screenshots/
├── data/          raw/smoking.csv, processed/ (clean data, test predictions)
├── pipeline/      data_pipeline.png
├── presentation/  UAS_Presentation_2802477175.pptx (8 slides)
└── requirements.txt
```

## How to run the notebook

1. Install Python 3.11 or newer.
2. Install the libraries: `pip install -r requirements.txt`
3. Start Jupyter from the repository folder: `jupyter notebook`
4. Open `notebook/2802477175_analysis.ipynb` and choose **Kernel → Restart & Run All**.

The notebook uses relative paths (`../data/raw/smoking.csv`) and a fixed random seed (`SEED = 42`). A full run takes about 5 minutes on a laptop. It regenerates the processed data, the report figures, the pipeline diagram and `dashboard/dashboard.html`.

## Use of AI tools

I used Claude (Anthropic) extensively in this project, as allowed by the course rules with disclosure. Claude wrote and ran most of the notebook code, built the HTML dashboard, drafted the report and the slides, checked the report numbers against the notebook output, and prepared this repository. I chose the topic (smoking) and the business case, picked the dataset, directed the dashboard redesigns, and I am responsible for explaining every step. All data is real public data from Kaggle; no synthetic or AI-generated data is used, and every result comes from the notebook. The full division of work and example prompts are in Appendix A of the report.
