#  Skill-to-Role Matching Engine
### AI Recommendation Logic — Tech Stack Recommender


---

## What This Is

A **content-based filtering recommendation engine** that takes your tech skills as input and tells you which job roles you are most aligned with — ranked by mathematical similarity, not guesswork.

You type in skills like `Python`, `Docker`, `SQL`. The engine compares your profile against 20 tech job roles and returns your **Top 3 best-fit career paths** with a match percentage.

```
    Skills: Python, Machine_Learning, SQL, TensorFlow, Statistics

  #1  Data Scientist                      87.34%  █████████████████
  #2  Machine Learning Engineer           79.21%  ███████████████
  #3  Data Analyst                        61.08%  ████████████
```

---

## How It Works

The engine runs a strict **4-step pipeline** on every query:

```
  INPUT          PROCESS            OUTPUT
  (Your Skills)  (Similarity Math)  (Top-N Roles)

  ┌──────────┐   ┌──────────────┐   ┌──────────────┐
  │ ≥3 skill │──▶│  TF-IDF +    │──▶│ Top 3 ranked │
  │  inputs  │   │   Cosine     │   │  job roles   │
  └──────────┘   │  Similarity  │   └──────────────┘
                 └──────────────┘
```

1. **Ingestion** — You enter at least 3 skills (enforces minimum data density)
2. **Vectorisation** — Skills are converted to TF-IDF weighted numerical vectors
3. **Scoring** — Cosine similarity is computed between your vector and every job role
4. **Filtering** — Results are sorted and the Top 3 are returned

### Why Cosine Similarity?
Standard distance metrics (like Euclidean) are fooled by vector size — a role with 20 skills always looks "far" from a profile with 5, even if the interests are identical. Cosine similarity measures the **angle** between vectors, not the distance, making it invariant to magnitude. It's the industry standard for text-based recommendation.

### Why TF-IDF over plain 1s and 0s?
Binary matching treats `Python` (appears in 12 roles) and `Kubernetes` (appears in 3 roles) as equally important. TF-IDF weights rare, specific skills higher and penalises generic ones — so your niche skills drive the recommendation more than common ones.

---

## Project Structure

```
skill-to-role-matching-engine/
│
├── tech_stack_recommender.ipynb     ← Main notebook (theory + full code)
├── techstack-recommender-documentation.pdf  ← Full technical documentation
├── raw_skills.csv                   ← Job roles dataset (generated at runtime)
├── eda_plot.png                     ← Skills distribution chart
├── euclidean_vs_cosine.png          ← Visual proof of why cosine beats euclidean
└── similarity_heatmap.png           ← Full similarity matrix across all profiles
```

---

## Quickstart

### Run in Google Colab (recommended)
1. Upload `tech_stack_recommender.ipynb` to [colab.research.google.com](https://colab.research.google.com)
2. Click **Runtime → Run All**
3. When prompted, enter your skills one by one (minimum 3), type `done` when finished
4. View your Top 3 recommended career paths

### Run Locally
```bash
# Clone the repo
git clone https://github.com/mwangi-kennedy/skill-to-role-matching-engine.git
cd skill-to-role-matching-engine

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Open the notebook
jupyter notebook tech_stack_recommender.ipynb
```

---

## Dependencies

| Library | Purpose |
|---|---|
| `pandas` | Dataset construction and results table |
| `numpy` | Array operations and index sorting |
| `scikit-learn` | TF-IDF vectorisation and cosine similarity |
| `matplotlib` | Vector plots and EDA charts |
| `seaborn` | Similarity score heatmap |

All standard — no GPU, no special hardware required.

---

## Dataset

The engine comes with a built-in catalogue of **20 tech job roles**, each described by ~10 associated skills:

| Role | Sample Skills |
|---|---|
| Data Scientist | Python, SQL, Machine_Learning, TensorFlow, Statistics |
| DevOps Engineer | Docker, Kubernetes, CI_CD, AWS, Terraform |
| Frontend Developer | JavaScript, React, HTML, CSS, TypeScript |
| Cybersecurity Analyst | Linux, Ethical_Hacking, Firewalls, SIEM |
| NLP Engineer | Python, BERT, Transformers, SpaCy, Text_Processing |
| ... | *(16 more roles)* |

The dataset is generated as `raw_skills.csv` at runtime and can be extended with your own roles.

---

## Sample Test Results

| Profile | #1 Match | #2 Match | #3 Match |
|---|---|---|---|
| Python, ML, SQL, TensorFlow | Data Scientist ~87% | ML Engineer ~79% | Data Analyst ~61% |
| Docker, Kubernetes, AWS, CI_CD | DevOps Engineer ~91% | Cloud Architect ~82% | SRE ~71% |
| JavaScript, React, HTML, CSS | Frontend Dev ~95% | Full Stack Dev ~72% | Mobile Dev ~31% |

---

## Key Concepts Covered

- **Content-Based Filtering** vs Collaborative Filtering
- **IPO Architecture** (Input → Process → Output)
- **Vector Mapping** — converting skills to numerical arrays
- **TF-IDF Weighting** — rewarding specific skills, penalising generic ones
- **Cosine Similarity** — measuring orientation, not magnitude
- **Euclidean Distance** — and why it fails for text recommendation
- **The Cold Start Problem** — and how onboarding surveys bypass it
- **The 4-Step Ranking Pipeline** — Ingestion, Scoring, Sorting, Filtering

---

## Documentation

For the full theoretical breakdown — including all formulas, architecture diagrams, comparison tables, and step-by-step implementation notes — see:

 **`techstack-recommender-documentation.pdf`**

---

## About

Built as **Project 3** of the DecodeLabs AI Industrial Training Programme (Batch 2026).  
This project marks the shift from passive data classification to **active prediction** — the core skill of a professional AI engineer.

> *"Before you build complex neural collaborative filtering models, you must master the fundamental art of matching user profiles with item attributes using pure similarity logic."*  


---
