# CareerForge – AI-Powered Career Intelligence Platform

**CareerForge** is an AI-powered career intelligence platform designed to help software developers evaluate job opportunities, understand their skill gaps, and make informed career decisions.

The platform analyzes a candidate's resume against job descriptions using semantic similarity and Generative AI to identify matching skills, missing skills, and personalized improvement recommendations.

Rather than relying entirely on keyword matching, CareerForge combines text embeddings, cosine similarity, and LLM-based skill analysis to provide a more meaningful resume-to-job comparison.

## Key Features

### 1. User Authentication
- User registration and login.
- Secure password hashing using bcrypt.
- JWT-based authentication.
- Protected API endpoints.
- User-specific data access.

### 2. Resume Management
- Upload resumes in PDF format.
- Extract text from uploaded resumes.
- Store extracted resume content in PostgreSQL.
- View and manage previously uploaded resumes.
- Delete saved resumes.

### 3. Job Description Management
- Add job descriptions with company and role information.
- Store multiple job opportunities.
- View, update, and delete saved job descriptions.
- Maintain user-specific job records.

### 4. AI-Powered Resume Analysis
Compare an uploaded resume against a selected job description to generate:

- **Semantic Similarity Score:** Measures contextual similarity between the resume and job description.
- **Required Skills:** Identifies technical skills expected by the job.
- **Matched Skills:** Identifies skills demonstrated in the resume.
- **Missing Skills:** Highlights skills that are not sufficiently demonstrated.
- **Skill Gap Explanation:** Explains the candidate's major skill gaps.
- **Improvement Recommendations:** Provides actionable suggestions to address missing skills.

### 5. Asynchronous Task Processing
- Background processing using Celery.
- Redis as the message broker and result backend.
- Resume analysis runs independently of the main API request.
- Task retry handling for temporary AI service failures.
- Analysis status tracking (Processing, Completed, Failed).

### 6. Career Dashboard
- Overview of saved resumes and job descriptions.
- Completed analysis statistics.
- Latest resume comparison.
- Quick access to career analysis activities.

### 7. Analysis History
- View previous resume comparisons.
- Retrieve individual analysis results.
- Revisit semantic scores, skill gaps, and recommendations.

---

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite, JavaScript, CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Database Migrations | Alembic |
| Authentication | JWT, Passlib, bcrypt |
| AI / LLM | Google Gemini API |
| Embeddings | Gemini Embedding API |
| Similarity Algorithm | Cosine Similarity |
| Background Processing | Celery |
| Message Broker | Redis |
| PDF Processing | PyPDF |
| API Communication | Axios |
| Containerization | Docker |

---

## System Architecture

CareerForge follows a modular backend architecture that separates API handling, business logic, database operations, and background processing.

```text
                    USER
                      |
                      v
              REACT FRONTEND
                 (Vite)
                      |
                 Axios API
                      |
                      v
              FASTAPI BACKEND
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Authentication Resumes     Jobs
          |           |           |
          +-----------+-----------+
                      |
                      v
                PostgreSQL
                      |
                      v
              Resume Matching API
                      |
                      v
                Redis Queue
                      |
                      v
                CELERY WORKER
                      |
             +--------+--------+
             |                 |
             v                 v
       Gemini Embeddings   Gemini LLM
             |                 |
             v                 v
       Cosine Similarity   Skill Analysis
             |                 |
             +--------+--------+
                      |
                      v
              Analysis Results
                      |
                      v
                 PostgreSQL
                      |
                      v
              REACT DASHBOARD
```

## AI Analysis Workflow

The resume matching process consists of the following stages:

**Step 1 – Resume Upload**

The user uploads a PDF resume. PyPDF extracts its textual content, which is stored in PostgreSQL.

**Step 2 – Job Description Selection**

The user creates or selects a saved job description containing the role, company, and requirements.

**Step 3 – Background Task Creation**

The FastAPI backend creates an analysis record with a `processing` status and dispatches the analysis task to Celery through Redis.

**Step 4 – Embedding Generation**

The Celery worker retrieves the resume and job description and generates their vector embeddings using Google's Gemini Embedding API.

**Step 5 – Semantic Similarity Calculation**

Cosine similarity is calculated between the two embedding vectors to obtain a semantic similarity score.

**Step 6 – LLM-Based Skill Analysis**

The Gemini API analyzes the resume and job description to identify:
- Required technical skills.
- Matched skills.
- Missing skills.
- Skill-gap explanations.
- Improvement recommendations.

The response is structured using a Pydantic schema.

**Step 7 – Result Persistence**

The semantic score and AI-generated analysis are saved in PostgreSQL. The analysis status is updated to `completed`.

**Step 8 – Result Presentation**

The frontend retrieves the completed analysis and displays the similarity score, skill comparisons, explanations, and recommendations.

---

## Project Structure

```text
CareerForge/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth.py
│   │   │   ├── resumes.py
│   │   │   ├── jobs.py
│   │   │   ├── matching.py
│   │   │   ├── analyses.py
│   │   │   └── dependencies.py
│   │   │
│   │   ├── core/
│   │   │   ├── security.py
│   │   │   └── celery_app.py
│   │   │
│   │   ├── database/
│   │   │   ├── base.py
│   │   │   └── connection.py
│   │   │
│   │   ├── models/
│   │   │   ├── user.py
│   │   │   ├── resume.py
│   │   │   ├── job.py
│   │   │   └── analysis.py
│   │   │
│   │   ├── schemas/
│   │   │   ├── auth.py
│   │   │   ├── resume.py
│   │   │   ├── job.py
│   │   │   └── analysis.py
│   │   │
│   │   ├── services/
│   │   │   ├── ai_matching.py
│   │   │   ├── embeddings.py
│   │   │   ├── similarity.py
│   │   │   └── career_analysis.py
│   │   │
│   │   ├── main.py
│   │   └── tasks.py
│   │
│   ├── migrations/
│   ├── alembic.ini
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

## Getting Started

### Prerequisites

Make sure the following are installed:

- Python 3.10+
- Node.js and npm
- PostgreSQL
- Redis
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/SRohithkanna/CareerForge.git

cd CareerForge
```

### 2. Backend Setup

Navigate to the backend directory:

```bash
cd backend
```

Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```powershell
venv\Scripts\activate
```

Install the project dependencies:

```bash
pip install -r requirements.txt
```

### 3. Environment Configuration

Create a `.env` file inside the backend directory.

```env
DATABASE_URL=postgresql://username:password@localhost:5432/careerforge

SECRET_KEY=your_secret_key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-3.7-flash
```

Replace the database credentials and API key with your own values.

### 4. Database Migration

Run the database migrations:

```bash
alembic upgrade head
```

### 5. Start the FastAPI Server

```bash
uvicorn app.main:app --reload
```

Backend API:

```text
http://localhost:8000
```

Interactive API documentation:

```text
http://localhost:8000/docs
```

### 6. Start Redis

Make sure your Redis server is running on:

```text
localhost:6379
```

### 7. Start the Celery Worker

Open another terminal, navigate to the backend directory, and activate the virtual environment.

For Windows:

```bash
celery -A app.core.celery_app.celery_app worker --loglevel=info --pool=solo
```

For Linux/macOS:

```bash
celery -A app.core.celery_app.celery_app worker --loglevel=info
```

### 8. Frontend Setup

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Frontend application:

```text
http://localhost:5173
```

---

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/login` | Authenticate a user |
| GET | `/api/auth/me` | Retrieve current user |
| POST | `/api/resumes/upload` | Upload a PDF resume |
| GET | `/api/resumes/` | Retrieve saved resumes |
| DELETE | `/api/resumes/{id}` | Delete a resume |
| POST | `/api/jobs/` | Create a job description |
| GET | `/api/jobs/` | Retrieve saved jobs |
| PUT | `/api/jobs/{id}` | Update a job |
| DELETE | `/api/jobs/{id}` | Delete a job |
| POST | `/api/matching/{resume_id}/{job_id}` | Start resume analysis |
| GET | `/api/analyses/` | Retrieve analysis history |
| GET | `/api/analyses/{id}` | Retrieve an individual analysis |

Protected endpoints require a valid JWT access token.

---

## Future Enhancements

- Advanced resume parsing and section-wise analysis.
- Support for multiple resume formats.
- ATS-oriented resume evaluation.
- Job recommendation system based on candidate profiles.
- Resume improvement suggestions and optimization.
- Interview preparation based on identified skill gaps.
- More scalable background processing and deployment.
- Enhanced AI analysis with additional career insights.

---

## Project Status

**Currently under active development.**

CareerForge is being developed incrementally, with a focus on improving AI-powered career analysis, backend architecture, and scalability.

---

**Built with Python, FastAPI, React, PostgreSQL, Redis, Celery, and Google Gemini.**
