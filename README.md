# 🤖 Smart CV Screening System

## 📌 Overview
The **Smart CV Screening System** is an AI-powered recruitment tool that automatically matches candidate resumes with job descriptions.  
It uses Natural Language Processing (NLP) and Sentence-BERT (SBERT) embeddings to extract skills, qualifications, and experience from resumes and compute similarity with job postings.  
This helps HR teams **shortlist the most suitable candidates efficiently**.

---

## 🧠 Key Features
- 🧾 Resume text extraction from PDF or DOCX files  
- 🧩 Skill extraction using a dynamic skills database  
- 🧮 Semantic similarity computation with **SBERT embeddings**  
- ⚖️ Weighted scoring based on:
  - Embedding similarity
  - Skill match ratio
  - Qualification level
  - Experience  
- 🧑‍💼 HR Dashboard for viewing ranked candidates  
- 📤 Option to **download shortlisted results** as CSV  
- 💾 All resumes and job descriptions are stored in the database

---

## 🧰 Tech Stack

| Component | Technology |
|------------|-------------|
| **Frontend** | HTML, CSS, Bootstrap |
| **Backend** | Python, Flask |
| **Database** | PostgreSQL / SQLite |
| **AI Model** | Sentence-BERT (`all-MiniLM-L6-v2`) |
| **Libraries** | `flask`, `sqlalchemy`, `pdfplumber`, `sentence-transformers`, `beautifulsoup4`, `pandas`, `numpy` |

---

<pre>
  Smart_cv_screening/
│
├── app/
│ ├── init.py  # Flask app factory and configuration setup
│ ├── routes.py # All Flask routes (Candidate & HR modules)
│ ├── models.py # SQLAlchemy models for Candidate and Job tables
│ ├── utils.py # Core NLP, embedding, and scoring functions
│ ├── crawler.py # Job scraping (Naukri / fallback data)
│ ├── templates/ # Frontend HTML templates
│ │ ├── index.html
│ │ ├── candidate_login.html
│ │ ├── jobs.html
│ │ ├── upload.html
│ │ ├── shortlist.html
│ │ └── login.html
│ └── static/ # CSS, JS, and images
│
├── data/
│ ├── job_title_des.csv # Sample job descriptions dataset
│ ├── skills_with_aliases_100.csv # Skill mapping file for extraction
│ └── uploads/ # Uploaded candidate resumes
│
├── config.py # App configuration (DB URI, paths, embedding model)
├── requirements.txt # Python dependencies
├── run.py # Entry point to start Flask app
├── README.md # Project documentation (this file)
└── venv/ # Python virtual environment (optional, ignored in git)
</pre>

## 🧠 Future Scope 

In future, this system can integrate image analytics to extract text from image-based resumes using OCR . It can also verify candidate profile photos during online examinations for identity validation. Combining text and image embeddings will enable a more accurate and multimodal CV screening and candidate verification process.
