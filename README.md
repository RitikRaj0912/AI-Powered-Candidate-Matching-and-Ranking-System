# AI Candidate Ranking System

An AI-powered candidate ranking system developed for **The Data & AI Challenge**. The system ranks candidates by understanding their overall suitability for a job instead of relying only on keyword matching.

The solution combines semantic embeddings, vector search, hybrid scoring, and Cross-Encoder re-ranking to identify the most relevant candidates for a given job description.

---

## Problem Statement

Traditional resume filtering systems depend heavily on keyword matching, which often misses highly qualified candidates.

This project addresses that limitation by using semantic understanding of candidate profiles and job descriptions to generate an intelligent ranked shortlist.

---

## Features

* Semantic understanding of job descriptions
* Candidate representation generation
* Dense vector embeddings
* FAISS similarity search
* Cross-Encoder re-ranking
* Hybrid candidate scoring
* Automatic reasoning generation for shortlisted candidates
* Submission file generation in the required hackathon format

---

## Project Pipeline

Job Description

↓

Generate Job Embedding

↓

Candidate Embeddings

↓

FAISS Retrieval (Top Candidates)

↓

Hybrid Scoring

↓

Cross-Encoder Re-ranking

↓

Top 100 Ranked Candidates

↓

Submission File

---

## Project Structure

AI-Candidate-Ranking-System/

* Candidate_Ranking.ipynb
* README.md
* requirements.txt
* .gitignore

data/

* job_description.docx
* top100_final_reranked.parquet
* candidate_representations.parquet
* candidate_final_scored.parquet
* top1000_candidates.parquet

models/

(Download from Kaggle)

https://www.kaggle.com/datasets/ritesh6107/models

* candidate_career_embeddings.npy
* candidate_profile_embeddings.npy
* candidate_skills_embeddings.npy
* candidate_career.faiss
* candidate_profile.faiss
* candidate_skills.faiss
* jd_embedding.npy



outputs/

* Team_Submission.csv
* Team_Submission.xlsx

scripts/

* validate_submission.py

---

## Technologies Used

* Python
* Pandas
* NumPy
* FAISS
* Sentence Transformers
* Hugging Face Transformers
* Cross Encoder
* PyTorch
* Jupyter Notebook

---

## Dataset

The required dataset files are included in the data/ folder.

The precomputed embedding files and FAISS indexes are not included in this repository because they exceed GitHub's file size limit.

Download the model artifacts from Kaggle:

https://www.kaggle.com/datasets/ritesh6107/models

After downloading, extract all files into the models/ folder before running the notebook.

data/
job_description.docx
candidate_representations.parquet
candidate_final_scored.parquet
top100_final_reranked.parquet
top1000_candidates.parquet
models/
candidate_career_embeddings.npy
candidate_profile_embeddings.npy
candidate_skills_embeddings.npy
candidate_career.faiss
candidate_profile.faiss
candidate_skills.faiss
jd_embedding.npy

### data/

* job_description.docx
* top100_final_reranked.parquet
* candidate_representations.parquet
* candidate_final_scored.parquet

### models/

* candidate_career_embeddings.npy
* candidate_profile_embeddings.npy
* candidate_skills_embeddings.npy
* candidate_career.faiss
* candidate_profile.faiss
* candidate_skills.faiss
* jd_embedding.npy

---

## Installation

Clone the repository

git clone https://github.com/Ritesh123r/AI-Candidate-Ranking-System.git

Move into the project directory

cd AI-Candidate-Ranking-System

Install the required packages

pip install -r requirements.txt

---

## Running the Project

1. Clone the repository.

```
git clone https://github.com/Ritesh123r/AI-Candidate-Ranking-System.git
```

2. Move to the project directory.

```
cd AI-Candidate-Ranking-System
```

3. Install the required packages.

```
pip install -r requirements.txt
```

4. Download the model artifacts from Kaggle:

https://www.kaggle.com/datasets/ritesh6107/models

5. Extract all downloaded files into the `models/` directory.

The folder should contain:

* candidate_career_embeddings.npy
* candidate_profile_embeddings.npy
* candidate_skills_embeddings.npy
* candidate_career.faiss
* candidate_profile.faiss
* candidate_skills.faiss
* jd_embedding.npy

6. Verify that the `data/` folder contains:

* job_description.docx
* candidate_representations.parquet
* candidate_final_scored.parquet
* top100_final_reranked.parquet
* top1000_candidates.parquet

7. Open `Candidate_Ranking.ipynb`.

8. Run all notebook cells.

9. The final submission files will be generated inside:

outputs/
├── Team_Submission.csv
└── Team_Submission.xlsx
```

---

## Validation

Validate the generated submission using:

python scripts/validate_submission.py outputs/Team_Submission.csv

---

## Output

The system generates:

* Ranked Top-100 candidates
* Final submission CSV
* Team_Submission.xlsx
* Candidate reasoning for each recommendation

---

## Future Improvements

* End-to-end automated pipeline
* Real-time recruiter dashboard
* LLM-based explanation generation
* Multi-job ranking support
* Resume parsing automation

---

## Author

**Ritesh Yadav**

B.Tech Computer Science Engineering

AI | Machine Learning | Data Science
