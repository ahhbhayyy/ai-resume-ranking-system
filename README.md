AI-Powered Resume Filtering and Ranking
🚀 Recent Upgrades & Features
1. Multi-Branch/Field Resume Support: The skill extraction engine and database now support all major fields (Engineering, Commerce, Law, Medicine, Arts, etc.), not just IT. This enables universal applicability for any job domain.

2. Semantic (Meaning-Based) Matching: The system uses advanced semantic similarity (SBERT) to match resumes and job descriptions based on meaning, not just keywords. This improves ranking quality for diverse writing styles and fields.

3. Job Description Deduplication: When a new job is created, the backend computes a hash of the job description text and checks for duplicates. If a job with the same description already exists for the company, it reuses the existing job instead of storing a duplicate. This saves storage and prevents redundant postings.

4. Code Cleanup: Obsolete IT-only logic has been removed. All modules are now field-agnostic and extensible.

5. Documentation: README and module docs have been updated to reflect these changes. See below for details.

This project is a complete hiring pipeline that converts resume uploads into ranked, explainable candidate recommendations.

It combines:

Resume PDF parsing.
NLP feature extraction.
Semantic and rule-based scoring.
Feedback-driven model retraining.
Recruiter and candidate web workflows.
1. Business problem solved
Manual resume screening is slow and inconsistent. This platform automates shortlist generation while preserving explainability.

Core outcomes:

Faster filtering.
More relevant ranking.
Transparent score breakdown.
Continuous learning from recruiter decisions.
2. Complete architecture overview
Main modules:

Frontend/ Role: recruiter and candidate UI.
Backend/ Role: API gateway, storage orchestration, async pipeline trigger, feedback APIs.
Resume_Parser/ Role: PDF to text conversion with OCR fallback.
Nlp_Engine/ Role: text to structured candidate features.
Ai_Scoring/ Role: score calculation, ranking logic, model retraining.
Supporting pieces:

start-dev.ps1 Role: local startup helper and environment bootstrap.
requirements.txt Role: central Python dependency install point.
3. End-to-end click-to-response flow
Recruiter setup flow
Recruiter registers/logs in from frontend.
Frontend calls backend auth endpoints.
Backend validates and stores company records.
Recruiter creates job with title and description.
Backend stores job document and exposes it via job APIs.
Candidate apply flow
Candidate opens a job and submits details plus resume PDF.
Frontend sends multipart request to apply endpoint.
Backend validates payload and file.
Backend saves resume file to storage.
Backend inserts initial application record with status processing.
Backend starts background thread for heavy processing.
Backend immediately returns success with processing status.
AI processing flow
Pipeline reads saved resume PDF.
Resume Parser extracts and cleans text.
Pipeline converts job description to text input.
NLP Engine extracts job requirements and resume features.
AI Scoring computes semantic and component scores.
If trained model exists, ML score is used.
Backend updates application with final fields:
Total score.
Component scores.
Rank metadata.
Status selected/rejected by threshold.
If selected and SMTP is configured, email is sent.
Recruiter decision feedback flow
Recruiter marks selected/rejected manually.
Frontend posts feedback payload.
Backend stores labeled feedback row.
Backend checks retraining threshold and minimum sample requirements.
AI model retrains when conditions are met.
Future scoring uses improved model behavior.
4. Detailed module map with key files
Backend key files:

Backend/app/routes/application_routes.py Handles apply endpoint, status polling, and feedback path.
Backend/app/services/pipeline_service.py Bridges parser, NLP, and scoring.
Backend/app/services/email_service.py SMTP email delivery with retries.
Backend/app/config.py Environment-driven configuration.
Resume Parser key files:

Resume_Parser/resume_parser.py Main parse orchestration.
Resume_Parser/ocr_parser.py OCR fallback for scanned PDFs.
Resume_Parser/text_cleaner.py Output text cleanup.
Resume_Parser/batch_parser.py Batch parse flow.
NLP Engine key files:

Nlp_Engine/Nlp_service.py Main NLP orchestrator.
Nlp_Engine/job_description_parser.py JD requirement extraction.
Nlp_Engine/skill_extractor.py Skill detection.
Nlp_Engine/experience_calculator.py Experience estimates.
Nlp_Engine/output_formatter.py Stable output schema.
AI Scoring key files:

Ai_Scoring/Ai_Scoring/scorer.py Scoring control and final output assembly.
Ai_Scoring/Ai_Scoring/semantic_matcher.py Semantic similarity.
Ai_Scoring/Ai_Scoring/model_trainer.py Feedback-based retraining.
Frontend key files:

Frontend/react-project/src/pages/ApplyJob.jsx Candidate apply page.
Frontend/react-project/src/pages/dashboard/Resumes.jsx Recruiter application review page.
Frontend/react-project/src/api/index.js Central API integration.
5. Scoring logic summary
Current scoring combines:

Semantic match score.
Experience score.
Education score.
Fallback blended score exists for reliability when no trained model is available.

Explainability fields are returned to backend and frontend for transparency.

6. Data persistence summary
Mongo collections include:

Company records.
Job records.
Application records with full score metadata.
Feedback records used for retraining.
Stored files include:

Uploaded resumes.
Temporary text artifacts for pipeline processing.
7. Environment and setup details
Prerequisites:

Python 3.10+
Node.js 18+
MongoDB running locally or remotely.
Tesseract OCR installed for scanned PDFs.
Primary setup:

Install Python dependencies from project root: pip install -r requirements.txt
Install frontend dependencies: cd Frontend/react-project npm install
Start services from project root: ./start-dev.ps1
Environment files:

Backend/.env
Backend/.env.example
Frontend/react-project/.env
Frontend/react-project/.env.example
8. Operational troubleshooting
If applications remain in processing:

Check backend logs for parser/NLP/scoring errors.
Verify file storage permissions.
Verify NLP output generation.
If selection email is not sent:

Verify SMTP settings in backend env.
Verify SMTP_HOST is mail server host, not email address.
Verify candidate status reached selected threshold.
If model never retrains:

Verify feedback volume.
Verify both positive and negative labels exist.
Verify retraining thresholds in env config.
9. Security and quality notes
Keep real secrets out of tracked files.
Use .env.example templates for portability.
Validate all incoming payloads.
Preserve explainability in score outputs.
10. Detailed module docs
Backend/README.md
Resume_Parser/README.md
Nlp_Engine/README.md
Ai_Scoring/README.md
Frontend/README.md
Each module README contains file-level detail, processing flow, troubleshooting, and interview preparation.
