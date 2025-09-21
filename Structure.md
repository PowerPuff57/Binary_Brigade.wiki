AI-Resume-Relevance-Check/
│── backend/                # FastAPI backend
│   ├── app.py              # Main API server
│   ├── resume_parser.py    # Extracts text from resumes
│   ├── jd_parser.py        # Extracts text from job descriptions
│   ├── relevance_model.py  # AI/NLP model for similarity
│   ├── utils.py            # Helper functions
│── frontend/               # HTML, CSS, JS
│── models/                 # Pretrained models or embeddings
│── data/                   # Sample resumes & job descriptions
│── requirements.txt        # Python dependencies
│── README.md               # Project documentation

⚙️ Tech Stack

Backend: FastAPI / Flask

Frontend: HTML, CSS, JavaScript

Libraries:

numpy, scikit-learn → for ML

langchain → for embeddings / LLM integration

PyPDF2, pdfplumber, docx2txt → for resume parsing

flask_cors, werkzeug → for API & file handling