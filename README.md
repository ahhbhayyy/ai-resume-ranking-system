# 🤖 AI-Powered Resume Filtering & Ranking System

> **An intelligent, explainable, and field-agnostic hiring pipeline that automatically parses, evaluates, ranks, and learns from candidate resumes.**

AI-Powered Resume Filtering and Ranking is an end-to-end recruitment platform designed to automate the initial stages of candidate screening.

The system accepts resume PDFs, extracts candidate information using NLP, compares candidates against job descriptions using **semantic similarity and rule-based scoring**, produces an explainable ranking, and continuously improves through **recruiter feedback and model retraining**.

Unlike traditional keyword-based resume screening systems, this platform is designed to work across **multiple academic and professional domains**, including Engineering, Commerce, Law, Medicine, Arts, Management, and more.

---

## ✨ Key Features

### 🌐 1. Multi-Branch & Field-Agnostic Resume Support

The resume and skill extraction pipeline is no longer restricted to IT-related roles.

The system supports candidates and jobs across major professional domains:

* Engineering
* Computer Science & IT
* Commerce & Finance
* Business & Management
* Law
* Medicine & Healthcare
* Arts & Humanities
* Education
* Science
* Marketing & Sales
* And other extensible domains

The NLP pipeline is designed to extract relevant skills, education, experience, and requirements without relying on an IT-only skill dictionary.

---

### 🧠 2. Semantic Meaning-Based Matching

The system uses **SBERT-based semantic similarity** to compare resumes with job descriptions.

Instead of relying only on exact keyword matches:

```text
Resume:
"Developed predictive models using Python and statistical learning."

Job Description:
"Looking for a candidate experienced in machine learning and Python."
```

The system can recognize that these descriptions are semantically related even when the wording is different.

This improves matching for:

* Different writing styles
* Synonyms
* Related terminology
* Domain-specific language
* Non-IT job descriptions
* Resumes with varied formatting and wording

---

### ♻️ 3. Job Description Deduplication

When a recruiter creates a new job, the backend generates a hash from the job description.

Before creating a new record, the system checks whether the same description already exists for that company.

If a duplicate is found:

```text
New Job Description
        ↓
Generate Hash
        ↓
Check Existing Jobs
        ↓
 ┌───────────────┐
 │ Duplicate?    │
 └───────┬───────┘
         │
    Yes  │  No
     ↓   │   ↓
Reuse    │ Create
Existing │ New Job
Job      │
```

This helps:

* Prevent duplicate job records
* Reduce unnecessary storage
* Keep recruiter dashboards clean
* Avoid redundant processing

---

### 📄 4. Intelligent Resume PDF Parsing

The resume processing pipeline supports normal text-based PDFs as well as scanned documents.

Processing flow:

```text
Resume PDF
    ↓
PDF Text Extraction
    ↓
Is Text Available?
   ↙        ↘
 Yes        No
 ↓           ↓
Clean Text  OCR
 ↓           ↓
 └─────┬─────┘
       ↓
 Structured Resume Data
```

For scanned resumes, the system uses **OCR fallback processing** to extract text.

---

### 📊 5. Explainable Candidate Scoring

Candidates are not ranked using a single black-box number.

The scoring pipeline combines multiple components, including:

* Semantic Match Score
* Experience Score
* Education Score
* ML-based Score when a trained model is available
* Fallback blended score for reliability

The resulting score metadata is returned to the frontend so recruiters can understand **why a candidate received a particular ranking**.

---

### 🔄 6. Feedback-Driven Model Retraining

Recruiter decisions are captured as labeled feedback.

For example:

```text
Recruiter Decision
       ↓
Selected / Rejected
       ↓
Feedback Stored
       ↓
Check Training Threshold
       ↓
Enough Data?
   ↙          ↘
 No           Yes
 ↓             ↓
Continue      Retrain Model
Monitoring        ↓
                  ↓
          Improved Scoring
```

As more recruiter decisions are collected, the system can retrain the scoring model and improve future candidate ranking.

---

## 🎯 Business Problem

Traditional resume screening is:

* Time-consuming
* Inconsistent
* Difficult to scale
* Highly dependent on manual keyword matching
* Difficult to standardize across recruiters

This platform automates the initial screening process while keeping recruiters in control of the final decision.

### Core Business Outcomes

| Problem                 | Solution                      |
| ----------------------- | ----------------------------- |
| Large number of resumes | Automated filtering           |
| Keyword-only matching   | Semantic similarity           |
| Manual ranking          | Automated candidate ranking   |
| Inconsistent screening  | Standardized scoring          |
| Lack of transparency    | Explainable score components  |
| Repeated job postings   | Job description deduplication |
| Static scoring          | Feedback-driven retraining    |

---

# 🏗️ System Architecture

The platform is divided into five major layers:

```text
                    ┌─────────────────────┐
                    │      Frontend       │
                    │   React Web App     │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │       Backend       │
                    │   API + Workflows   │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
      ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
      │ Resume Parser│ │  NLP Engine  │ │ AI Scoring   │
      │ PDF + OCR    │ │ Requirements │ │ Ranking + ML │
      └──────────────┘ └──────────────┘ └──────────────┘
              │                │                │
              └────────────────┼────────────────┘
                               ▼
                    ┌─────────────────────┐
                    │      MongoDB        │
                    │ Jobs / Applications │
                    │ Feedback / Company  │
                    └─────────────────────┘
```

---

# 🔄 End-to-End Workflow

## 1. Recruiter Workflow

```text
Recruiter
   ↓
Register / Login
   ↓
Create Job
   ↓
Enter Job Description
   ↓
Backend Generates JD Hash
   ↓
Check for Duplicate
   ↓
Create / Reuse Job
   ↓
Job Available to Candidates
```

The frontend communicates with the backend through REST APIs for authentication, job management, and application processing.

---

## 2. Candidate Application Workflow

```text
Candidate Opens Job
        ↓
Enters Candidate Details
        ↓
Uploads Resume PDF
        ↓
Frontend → Backend
        ↓
Payload + File Validation
        ↓
Resume Saved to Storage
        ↓
Application Created
        ↓
Status = Processing
        ↓
Background Processing Started
        ↓
Immediate API Response
```

Heavy resume processing runs asynchronously so the candidate does not have to wait for the entire AI pipeline to complete before receiving a response.

---

## 3. AI Processing Pipeline

```text
Resume PDF
     ↓
Resume Parser
     ↓
Text Extraction
     ↓
OCR Fallback if Required
     ↓
Text Cleaning
     ↓
NLP Engine
     ↓
Resume Feature Extraction
     +
Job Requirement Extraction
     ↓
Semantic Matching
     ↓
Experience / Education Scoring
     ↓
ML Model Scoring (if available)
     ↓
Final Score
     ↓
Candidate Ranking
     ↓
Selection Threshold
     ↓
Selected / Rejected
```

If the candidate reaches the configured selection threshold and SMTP is configured, the system can automatically send a selection email.

---

# 🧠 AI & NLP Pipeline

The intelligence layer consists of three major components.

## Resume Feature Extraction

The NLP engine extracts structured information such as:

* Skills
* Education
* Experience
* Job-relevant terminology
* Other candidate attributes required by the scoring pipeline

## Job Requirement Extraction

Job descriptions are analyzed to identify:

* Required skills
* Relevant qualifications
* Experience expectations
* Job-related semantic information

## Semantic Matching

The system uses SBERT embeddings to represent resume and job-description text in a semantic vector space.

Conceptually:

```text
Resume Text ──────► SBERT ──────► Resume Embedding
                                      │
                                      │ Similarity
                                      ▼
Job Description ─► SBERT ──────► Job Embedding
```

The resulting similarity contributes to the candidate's overall ranking.

---

# 📈 Scoring System

The current scoring architecture combines multiple signals:

```text
                ┌────────────────────┐
                │ Semantic Match      │
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │ Experience Score    │
                └─────────┬──────────┘
                          │
                ┌─────────▼──────────┐
                │ Education Score    │
                └─────────┬──────────┘
                          │
                          ▼
                ┌────────────────────┐
                │ Final Score / ML   │
                │ Scoring Pipeline   │
                └─────────┬──────────┘
                          ▼
                ┌────────────────────┐
                │ Candidate Ranking  │
                └────────────────────┘
```

When a trained model is available, the system can incorporate the ML score.

When sufficient training data is unavailable, a fallback blended scoring mechanism ensures the system remains operational.

### Explainability

The scoring output includes component-level metadata rather than returning only a final score.

This allows the frontend to present recruiters with a transparent view of candidate evaluation.

---

# 🔁 Recruiter Feedback & Continuous Learning

Recruiter decisions are treated as labeled feedback.

Example:

```text
Candidate A → Selected
Candidate B → Rejected
Candidate C → Selected
Candidate D → Rejected
```

These decisions are stored as feedback records.

When the configured data requirements are satisfied, the model trainer can use this feedback to retrain the scoring model.

The system therefore follows a continuous improvement cycle:

```text
Applications
     ↓
AI Ranking
     ↓
Recruiter Decisions
     ↓
Feedback Dataset
     ↓
Model Retraining
     ↓
Improved Ranking
     ↓
Future Applications
```

The system also verifies that the feedback dataset satisfies the configured requirements, including sufficient feedback volume and appropriate label diversity.

---

# 🧩 Project Structure

```text
AI-Resume-Filtering/
│
├── Backend/
│   ├── app/
│   │   ├── routes/
│   │   │   └── application_routes.py
│   │   ├── services/
│   │   │   ├── pipeline_service.py
│   │   │   └── email_service.py
│   │   └── config.py
│   ├── .env
│   └── .env.example
│
├── Resume_Parser/
│   ├── resume_parser.py
│   ├── ocr_parser.py
│   ├── text_cleaner.py
│   ├── batch_parser.py
│   └── README.md
│
├── Nlp_Engine/
│   ├── Nlp_service.py
│   ├── job_description_parser.py
│   ├── skill_extractor.py
│   ├── experience_calculator.py
│   ├── output_formatter.py
│   └── README.md
│
├── Ai_Scoring/
│   ├── Ai_Scoring/
│   │   ├── scorer.py
│   │   ├── semantic_matcher.py
│   │   └── model_trainer.py
│   └── README.md
│
├── Frontend/
│   └── react-project/
│       ├── src/
│       │   ├── pages/
│       │   │   ├── ApplyJob.jsx
│       │   │   └── dashboard/
│       │   │       └── Resumes.jsx
│       │   └── api/
│       │       └── index.js
│       ├── .env
│       └── .env.example
│
├── requirements.txt
├── start-dev.ps1
└── README.md
```

---

# 🔑 Important Modules

## Backend

### `application_routes.py`

Responsible for:

* Resume application endpoint
* Application status polling
* Recruiter feedback
* Application workflow coordination

### `pipeline_service.py`

Acts as the bridge between:

```text
Resume Parser
      ↓
NLP Engine
      ↓
AI Scoring
```

### `email_service.py`

Handles:

* SMTP configuration
* Selection emails
* Retry behavior
* Email delivery errors

---

## Resume Parser

### `resume_parser.py`

Main resume parsing orchestration.

### `ocr_parser.py`

Fallback parser for scanned/image-based resumes.

### `text_cleaner.py`

Normalizes and cleans extracted resume text.

### `batch_parser.py`

Supports processing multiple resumes in a batch workflow.

---

## NLP Engine

### `Nlp_service.py`

Main NLP orchestration layer.

### `job_description_parser.py`

Extracts structured requirements from job descriptions.

### `skill_extractor.py`

Identifies relevant candidate skills across different professional domains.

### `experience_calculator.py`

Estimates and structures candidate experience.

### `output_formatter.py`

Produces a stable structured output schema for downstream scoring.

---

## AI Scoring

### `scorer.py`

Controls the scoring pipeline and assembles final scoring output.

### `semantic_matcher.py`

Performs semantic similarity between job descriptions and resumes.

### `model_trainer.py`

Uses recruiter feedback to train and improve the scoring model.

---

## Frontend

### `ApplyJob.jsx`

Candidate-facing application page for submitting:

* Candidate information
* Resume PDF
* Job application

### `Resumes.jsx`

Recruiter-facing application review interface for:

* Viewing candidates
* Reviewing scores
* Comparing rankings
* Providing selection/rejection feedback

### `api/index.js`

Centralized frontend API integration layer.

---

# 💾 Data Persistence

The application uses MongoDB for structured application data.

### Main Collections

| Collection   | Purpose                                 |
| ------------ | --------------------------------------- |
| Companies    | Recruiter/company information           |
| Jobs         | Job postings and descriptions           |
| Applications | Candidate applications and AI scores    |
| Feedback     | Recruiter decisions used for retraining |

### File Storage

The system stores:

* Uploaded resume PDFs
* Temporary text-processing artifacts

---

# 🛠️ Technology Stack

### Frontend

* React
* JavaScript
* REST API integration

### Backend

* Python
* REST APIs
* Background processing
* SMTP integration

### AI / NLP

* NLP-based feature extraction
* SBERT semantic embeddings
* Rule-based scoring
* Machine-learning model retraining

### Document Processing

* PDF text extraction
* OCR fallback using Tesseract
* Text cleaning and normalization

### Database

* MongoDB

---

# ⚙️ Installation & Setup

## Prerequisites

Make sure the following are installed:

* **Python 3.10+**
* **Node.js 18+**
* **MongoDB**
* **Tesseract OCR**

MongoDB can run either locally or through a remote deployment.

---

## 1. Install Backend Dependencies

From the project root:

```bash
pip install -r requirements.txt
```

---

## 2. Install Frontend Dependencies

```bash
cd Frontend/react-project
npm install
```

---

## 3. Configure Environment Variables

Create the required environment files:

```text
Backend/.env
Backend/.env.example

Frontend/react-project/.env
Frontend/react-project/.env.example
```

Do not commit real credentials or secrets to source control.

---

## 4. Start the Application

From the project root:

```powershell
./start-dev.ps1
```

The startup script handles local development service initialization.

---

# 🔐 Security & Quality Practices

The project follows several security and reliability practices:

* Secrets are stored in environment variables.
* `.env.example` files are provided for configuration reference.
* Incoming API payloads are validated.
* Resume uploads are validated before processing.
* Explainability metadata is preserved throughout the scoring pipeline.
* SMTP credentials are not hardcoded.
* Processing failures should be logged for troubleshooting.

### Important

Never commit:

```text
.env
API keys
Database credentials
SMTP passwords
Private certificates
Production secrets
```

---

# 🐛 Troubleshooting

## Applications remain in `processing`

Check:

1. Backend logs
2. Resume file permissions
3. PDF parsing output
4. OCR availability
5. NLP output generation
6. AI scoring errors
7. MongoDB connectivity

---

## Selection email is not sent

Verify:

* SMTP configuration
* `SMTP_HOST` contains the mail server hostname
* SMTP credentials are correct
* Candidate reached the configured selection threshold
* SMTP service is reachable

> `SMTP_HOST` should contain the mail server host, not an email address.

---

## Model does not retrain

Check:

* Feedback volume
* Retraining threshold configuration
* Minimum sample requirements
* Presence of both positive and negative labels
* Model training logs
* Database feedback records

---

# 📚 Module Documentation

Detailed documentation is available inside each major module:

```text
Backend/README.md
Resume_Parser/README.md
Nlp_Engine/README.md
Ai_Scoring/README.md
Frontend/README.md
```

Each module README contains:

* Architecture details
* File-level responsibilities
* Processing flow
* Configuration information
* Troubleshooting
* Development notes
* Interview preparation material

---

# 🚀 Recent Upgrades

### Version Highlights

**Multi-domain support**

The system has been redesigned from an IT-focused resume screening engine into a field-agnostic hiring platform.

**Semantic matching**

SBERT-based semantic similarity has been integrated to improve matching beyond exact keyword overlap.

**Job deduplication**

Job descriptions are hashed and checked before insertion to prevent duplicate job records.

**Architecture cleanup**

Obsolete IT-specific logic has been removed and modules have been redesigned for extensibility.

**Documentation improvements**

Module-level documentation and the main project README have been updated to reflect the current architecture.

---

# 🔮 Future Improvements

Potential extensions include:

* Advanced recruiter analytics
* Candidate-job recommendation systems
* Multi-language resume support
* More sophisticated fairness and bias monitoring
* Explainable AI dashboards
* Skill-gap analysis
* Candidate similarity search
* Interview recommendation scoring
* Advanced ranking models
* Cloud-based asynchronous processing
* Vector database integration
* Role-specific scoring configuration

---

# 🎯 Project Impact

This project demonstrates the integration of:

* Full-stack web development
* Natural Language Processing
* Semantic AI
* Machine Learning
* Resume document processing
* OCR
* MongoDB
* Background processing
* REST APIs
* Automated email workflows
* Feedback-driven model improvement

The result is an **end-to-end intelligent recruitment pipeline** capable of transforming raw resume uploads into ranked and explainable candidate recommendations.

---

# 📌 Summary

The platform follows a complete hiring workflow:

```text
Recruiter Creates Job
        ↓
Candidate Applies
        ↓
Resume PDF Uploaded
        ↓
PDF / OCR Parsing
        ↓
NLP Feature Extraction
        ↓
Job Requirement Extraction
        ↓
Semantic Matching
        ↓
AI + Rule-Based Scoring
        ↓
Candidate Ranking
        ↓
Recruiter Decision
        ↓
Feedback Collection
        ↓
Model Retraining
        ↓
Improved Future Ranking
```

**The core goal is simple:**

> Transform resume screening from a slow, keyword-heavy manual process into a scalable, semantic, explainable, and continuously improving AI-assisted hiring workflow.
