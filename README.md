# 🎯 Resume-Job Matching ML System

A production-grade, end-to-end machine learning system for matching resumes to job descriptions with AI-powered explanations.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Setup Instructions](#setup-instructions)
- [Usage](#usage)
- [API Endpoints](#api-endpoints)
- [Example Outputs](#example-outputs)
- [Project Structure](#project-structure)
- [Future Improvements](#future-improvements)

## 🎯 Overview

This system provides:

- **Resume Parsing**: Extracts structured information (skills, experience, education, projects) from PDF resumes
- **Job Description Processing**: Handles job requirements and descriptions
- **Hybrid Matching**: Combines rule-based and embedding-based similarity scoring
- **RAG-Powered Explanations**: Uses Retrieval-Augmented Generation to provide grounded, faithful explanations
- **Production-Ready API**: FastAPI backend with clean REST endpoints
- **Modern Frontend**: Clean, intuitive web interface

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Frontend (HTML/JS)                    │
└──────────────────────┬──────────────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────────────┐
│                    FastAPI Backend                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │ Upload       │  │ Match        │  │ Explain      │      │
│  │ Endpoint     │  │ Endpoint     │  │ Endpoint     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└──────────────────────┬──────────────────────────────────────┘
                       │
        ┌──────────────┼──────────────┐
        │              │              │
┌───────▼──────┐ ┌────▼─────┐ ┌─────▼──────┐
│ Data         │ │ NLP      │ │ Matching   │
│ Ingestion    │ │ Processor │ │ Engine     │
│ (PDF Parser) │ │ (NER,    │ │ (Hybrid)   │
│              │ │  Embed)   │ │            │
└───────┬──────┘ └────┬─────┘ └─────┬──────┘
        │             │              │
        └─────────────┼──────────────┘
                      │
        ┌─────────────┼──────────────┐
        │             │              │
┌───────▼──────┐ ┌───▼──────┐ ┌────▼──────┐
│ Feature      │ │ RAG      │ │ Explanation│
│ Engineering  │ │ Vector   │ │ Engine    │
│ (Normalize)  │ │ Store    │ │ (LLM)     │
│              │ │ (FAISS)  │ │            │
└──────────────┘ └──────────┘ └────────────┘
```

### Key Components

1. **Data Ingestion Layer**: PDF parsing using `pdfplumber`
2. **NLP Processing Layer**: spaCy for NER, SentenceTransformers for embeddings
3. **Feature Engineering**: Skill normalization, experience weighting
4. **Matching Engine**: Hybrid approach combining:
   - Rule-based scoring (skills, experience, education)
   - Embedding-based semantic similarity
   - Weighted final score
5. **RAG Layer**: FAISS vector store for job requirement grounding
6. **Explanation Engine**: LLM-powered explanations grounded on retrieved context

## ✨ Features

### Core Capabilities

- ✅ PDF resume parsing with robust extraction
- ✅ Structured data extraction (name, skills, experience, education, projects)
- ✅ Skill normalization (e.g., "ML" → "Machine Learning")
- ✅ Experience gap analysis
- ✅ Education requirement matching
- ✅ Semantic similarity using sentence embeddings
- ✅ Hybrid matching score (rule-based + embedding-based)
- ✅ RAG for job requirement grounding
- ✅ LLM explanations with context retrieval
- ✅ Multiple job support
- ✅ SQLite database for persistence

### RAG Implementation

RAG is used **ONLY** for:
- ✅ Job requirement grounding
- ✅ Hiring criteria retrieval
- ✅ Resume improvement suggestions

RAG is **NOT** used for:
- ❌ Simple similarity calculations
- ❌ Matching scores
- ❌ Resume parsing

## 🛠️ Tech Stack

### Backend
- **Python 3.8+**
- **FastAPI**: REST API framework
- **SQLAlchemy**: Database ORM
- **SQLite**: Local database

### NLP/ML
- **spaCy**: Named Entity Recognition, tokenization
- **SentenceTransformers**: Sentence embeddings
- **scikit-learn**: ML utilities
- **FAISS**: Vector similarity search

### RAG & LLM
- **FAISS**: Vector database
- **LangChain**: RAG pipeline utilities
- **OpenAI API** or **HuggingFace**: LLM for explanations

### Data Processing
- **pdfplumber**: PDF parsing
- **NumPy/Pandas**: Data manipulation

## 🚀 Setup Instructions

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Installation

1. **Clone the repository** (or navigate to the project directory)

```bash
cd ML_End_To_End
```

2. **Create a virtual environment** (recommended)

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install dependencies**

```bash
pip install -r requirements.txt
```

4. **Download spaCy model** (Optional - system works without it)

```bash
python -m spacy download en_core_web_sm
```

**Note**: If you're using Python 3.14, spaCy may not work due to compatibility issues. The system automatically uses fallback methods and will work fine without spaCy.

5. **Set up environment variables** (optional)

Create a `.env` file from `.env.example`:

```bash
cp .env.example .env
```

Edit `.env` and add your API keys (optional for basic functionality):

```env
OPENAI_API_KEY=your_key_here  # Optional
HUGGINGFACE_API_KEY=your_key_here  # Optional
LLM_PROVIDER=openai  # or huggingface
```

**Note**: The system works without API keys but will use fallback explanations instead of LLM-generated ones.

6. **Run the application**

**Option 1: Using the run script (recommended)**
```bash
./run.sh
```

**Option 2: Direct Python**
```bash
python -m app.main
```

**Option 3: Using uvicorn directly**
```bash
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

**Note**: If you see warnings about spaCy or Pydantic, they're just warnings. The system works fine with fallback methods.

7. **Access the application**

- Frontend: http://localhost:8000
- API Docs: http://localhost:8000/docs
- Alternative API: http://localhost:8000/redoc

## 📖 Usage

### Using the Web Interface

1. **Upload a Resume**
   - Click "Select PDF Resume"
   - Choose a PDF file
   - Click "Upload Resume"
   - Wait for processing confirmation

2. **Add a Job Description**
   - Fill in job title (required)
   - Add company name (optional)
   - Enter full job description
   - Add requirements (one per line)
   - Set minimum experience and education requirements
   - Click "Add Job Description"

3. **Match Resume to Job**
   - Select a resume from the dropdown
   - Select a job from the dropdown
   - Click "Match Resume"
   - View match score and breakdown

4. **Get Explanation**
   - After matching, click "Get Explanation"
   - View AI-generated explanation with strengths, weaknesses, and recommendations

### Using the API

#### Upload Resume

```bash
curl -X POST "http://localhost:8000/upload_resume" \
  -F "file=@resume.pdf"
```

Response:
```json
{
  "file_id": "uuid-here",
  "filename": "resume.pdf",
  "message": "Resume uploaded and processed successfully"
}
```

#### Add Job

```bash
curl -X POST "http://localhost:8000/add_job" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Senior ML Engineer",
    "company": "Tech Corp",
    "description": "We are looking for...",
    "requirements": ["Python", "Machine Learning", "3+ years experience"],
    "min_experience": 3.0,
    "education_required": "Bachelor's degree"
  }'
```

#### Match Resume to Job

```bash
curl "http://localhost:8000/match/{resume_id}/{job_id}"
```

#### Get Explanation

```bash
curl "http://localhost:8000/explain/{resume_id}/{job_id}"
```

## 📡 API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/` | GET | Serve frontend or API info |
| `/upload_resume` | POST | Upload and process PDF resume |
| `/add_job` | POST | Add job description |
| `/match/{resume_id}/{job_id}` | GET | Match resume to job |
| `/explain/{resume_id}/{job_id}` | GET | Get AI explanation |
| `/resumes` | GET | List all resumes |
| `/jobs` | GET | List all jobs |
| `/docs` | GET | Swagger API documentation |

## 📊 Example Outputs

### Match Result

```json
{
  "match_score": 0.82,
  "skill_overlap": ["Python", "Machine Learning", "TensorFlow", "SQL"],
  "missing_skills": ["Docker", "AWS"],
  "experience_gap": "0.5 years above requirement",
  "education_match": true,
  "semantic_similarity": 0.78,
  "breakdown": {
    "skill_score": 0.85,
    "experience_score": 0.90,
    "education_score": 1.0,
    "semantic_score": 0.78
  }
}
```

### Explanation

```json
{
  "summary": "The resume matches 82% of the job requirements. Strong alignment in Machine Learning and Python, but lacks cloud deployment experience which is mentioned in the job requirements.",
  "strengths": [
    "Strong background in Machine Learning frameworks (TensorFlow)",
    "Proficient in Python programming",
    "Relevant work experience in ML projects"
  ],
  "weaknesses": [
    "Missing cloud deployment skills (Docker, AWS)",
    "Limited experience with containerization"
  ],
  "recommendations": [
    "Consider adding cloud certification or projects",
    "Highlight any containerization experience if available",
    "Emphasize transferable skills from similar technologies"
  ],
  "match_score": 0.82
}
```

## 📁 Project Structure

```
ML_End_To_End/
├── app/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application
│   ├── models/
│   │   ├── __init__.py
│   │   └── schemas.py          # Pydantic models
│   ├── data/
│   │   ├── __init__.py
│   │   └── ingestion.py        # PDF parsing
│   ├── nlp/
│   │   ├── __init__.py
│   │   └── processor.py        # NLP processing
│   ├── features/
│   │   ├── __init__.py
│   │   └── engineering.py      # Feature engineering
│   ├── matching/
│   │   ├── __init__.py
│   │   └── engine.py           # Matching engine
│   ├── rag/
│   │   ├── __init__.py
│   │   ├── vector_store.py     # FAISS vector store
│   │   └── explainer.py        # RAG explanation engine
│   └── database/
│       ├── __init__.py
│       └── models.py           # SQLAlchemy models
├── frontend/
│   └── index.html              # Web interface
├── data/                       # Generated at runtime
│   ├── uploads/                # Uploaded resumes
│   ├── vector_db/              # FAISS indices
│   └── resume_matcher.db       # SQLite database
├── config.py                   # Configuration
├── requirements.txt            # Dependencies
├── .env.example                # Environment template
├── .gitignore
└── README.md                   # This file
```

## 🔮 Future Improvements

### Short-term
- [ ] Support for DOCX resume format
- [ ] Enhanced resume parsing with better regex patterns
- [ ] Batch matching (match one resume to multiple jobs)
- [ ] Export match results to PDF/CSV
- [ ] User authentication and multi-user support

### Medium-term
- [ ] Fine-tuned embedding models for resume-job domain
- [ ] Advanced skill extraction using transformer models
- [ ] Experience level classification (junior/mid/senior)
- [ ] Salary range prediction based on match score
- [ ] Resume improvement suggestions with specific examples

### Long-term
- [ ] Multi-language support
- [ ] Video resume analysis
- [ ] Integration with job boards (LinkedIn, Indeed)
- [ ] A/B testing for matching algorithms
- [ ] Real-time matching dashboard
- [ ] Advanced analytics and reporting

### Technical Improvements
- [ ] Replace FAISS with production vector DB (Pinecone, Weaviate)
- [ ] Add caching layer (Redis) for faster responses
- [ ] Implement async processing for large batches
- [ ] Add comprehensive unit and integration tests
- [ ] Docker containerization
- [ ] CI/CD pipeline
- [ ] Monitoring and logging (Prometheus, Grafana)

## 🧪 Evaluation Metrics

The system can be evaluated on:

- **Matching Accuracy**: Precision/Recall on labeled resume-job pairs
- **Semantic Relevance**: Cosine similarity between embeddings
- **Explanation Faithfulness**: Alignment with retrieved context
- **Latency**: Response time for matching and explanation
- **User Satisfaction**: Feedback on explanation quality

## 📝 Notes

- The system uses **free/open-source** models by default
- RAG is implemented correctly: only for grounding, not for similarity
- All explanations are grounded on retrieved job requirements
- The codebase is modular and production-ready
- No unnecessary LLM calls or buzzword stuffing

## 🤝 Contributing

This is a production-ready system designed for internship/startup use. Contributions welcome!


# ML-end-to-end-Project-1st
