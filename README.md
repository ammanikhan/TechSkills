# The Evolution of Tech Skills

## Overview
This project explores how technical skills in the job market have changed over time, especially with the rise of AI. We analyze job postings to identify trends in programming languages, tools, and technologies that employers are looking for.

We use data visualizations, statistical analysis, and machine learning to explore technical skill demand, job seniority, and work arrangements.

## Dataset
We use job postings from Hacker News monthly "Who is Hiring?" threads, covering January 2023 to November 2026.

- Original dataset: 15,252 posts
- Cleaned dataset: 15,197 posts
- Skill analysis dataset: 9,124 posts
- Technical skills tracked: 26

The data was cleaned to remove duplicates and extract technical skills, seniority levels, and work arrangements.

## Project Goals
- Identify the most in-demand technical skills.
- Track how skill demand changes over time.
- Explore changes in AI-related skill demand.
- Compare technical skills across experience levels.
- Analyze remote, hybrid, and onsite work trends.
- Examine the relationship between posting length and skill count.
- Predict job seniority using machine learning.

## Analysis
Our project includes:

- Exploratory data analysis and visualizations
- Spearman correlation analysis
- Two-proportion z-test
- Chi-square test of independence
- Logistic Regression
- Random Forest
- Model performance evaluation

## Technologies
Python, Pandas, Jupyter Notebook, Matplotlib, Seaborn, SciPy, and Scikit-learn.

## Repository Structure
```text
TechSkills/
├── data/          # Raw and cleaned datasets
├── notebooks/     # Analysis and visualizations
├── src/           # Data collection and cleaning scripts
├── requirements.txt
└── README.md
```

## Notebooks
- `01_data_collection.ipynb`: Data collection, cleaning, feature extraction, dataset visualizations, and Spearman correlation.
- `02_visualizations.ipynb`: Technical skill trends, programming language trends, and AI skill analysis.
- `03_visualizations.ipynb`: Job seniority, work arrangements, and statistical analysis.
- `04_machine_learning.ipynb`: Seniority prediction, classification models, and model evaluation.
- `progress_report.ipynb`: Preliminary analysis and project progress.

## Limitations
- Hacker News may not represent the entire technology job market.
- The 2026 dataset does not include December.
- Skill extraction is limited to 26 selected technologies.
- Keyword matching may not identify every relevant skill.
- Class imbalance affects machine learning performance.

## Team
CS 418 | Fall 2026 | University of Illinois Chicago