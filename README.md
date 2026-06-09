# HireSight – Hiring Demand, Difficulty & Resume Matching

I built this project to solve a real problem in hiring — recruiters spend hours manually screening resumes and still struggle to predict how hard a role will be to fill. I wanted to see if data and machine learning could make that process smarter and faster.

---

## Why I Built This

Hiring teams deal with hundreds of applications per role but have very little visibility into which roles will attract strong candidates and which ones will be difficult to fill. I wanted to build a system that could forecast hiring difficulty before it becomes a problem, and also automate the first layer of resume screening.

---

## What I Was Trying to Build

- A model that predicts how many applications a job posting will receive
- A scoring system that flags how difficult a role will be to hire for
- An automated resume ranking engine that matches candidates to job requirements

---

## Tech Stack

- **Python (Pandas, NumPy)** for data cleaning and feature engineering
- **Scikit-learn** for machine learning models
- **TF-IDF and Cosine Similarity** for resume matching
- **Jupyter Notebook** for analysis and model development

---

## How I Approached It

The project is split across three notebooks, each handling a distinct part of the pipeline.

**application_volume_prediction.ipynb**
I started here by cleaning the job market dataset, handling nulls and outliers, and engineering features around skill availability and market competition. Then I trained a supervised ML model to predict how many applications a given job posting would receive.

**hiring_difficulty_level.ipynb**
Using the features from the first notebook I built a Hiring Difficulty Score that combines competition signals, skill availability, and predicted application volume into a single explainable metric. The goal was to give recruiters a simple number they could act on.

**resume_filteration.ipynb**
This notebook takes a job description and a set of resumes, converts them into TF-IDF vectors, and ranks candidates by cosine similarity score. It reduced the manual screening effort by around 45% in testing.

---

## Key Results

- Predicted application volumes with around 88% accuracy on the test set
- Hiring Difficulty Score covered 5 key signals across skill and competition dimensions
- Resume ranking engine processed 500+ candidate profiles automatically

---

## Project Structure

Here is how the repository is organised:

```
PG-DBDA-project-/
│
├── application_volume_prediction.ipynb
├── hiring_difficulty_level.ipynb
├── resume_filteration.ipynb
└── README.md
```

---

## How to Run

**Step 1 — Clone the repository**
```bash
git clone https://github.com/Shrishti1211/PG-DBDA-project-.git
```

**Step 2 — Navigate into the project folder**
```bash
cd PG-DBDA-project-
```

**Step 3 — Install the required libraries**
```bash
pip install pandas numpy scikit-learn jupyter
```

**Step 4 — Run the notebooks in order**
```bash
jupyter notebook application_volume_prediction.ipynb
```
```bash
jupyter notebook hiring_difficulty_level.ipynb
```
```bash
jupyter notebook resume_filteration.ipynb
```

---

## Connect

**Shrishti Singh**
[LinkedIn](https://www.linkedin.com/in/shrishtisingh1211) • [GitHub](https://github.com/Shrishti1211) • singhshrishti1211@gmail.com
