# AI-Powered Resume Screening & Candidate Ranking System
 
A web application that helps recruiters screen resumes and rank candidates by how closely their skills match a job description. It uses the Google Gemini API to extract skills from job descriptions and resumes, then scores and ranks candidates. AI is a decision-support tool only: final hiring decisions stay with humans.
 
<!-- Add a screenshot of the ranking page here, e.g. ![Ranking page](docs/ranking.png) -->
 
---
 
## Problem Statement
 
Recruiters often receive hundreds of resumes for a single opening. Reviewing each one manually is:
 
- Time-consuming
- Inconsistent from one reviewer to the next
- Inefficient for bulk hiring
 
This project reduces that repetitive work by extracting skills automatically and ranking candidates by relevance to the job.
 
---
 
## Solution Overview
 
The system allows a recruiter to:
 
1. Enter job details (title, description, experience, location)
2. Upload multiple resumes (PDF / DOCX)
3. Extract skills from the job description and each resume
4. Match candidate skills against the job requirements
5. Rank candidates by match score
6. Review the results and make the final decision
 
---
 
## Key Features
 
- Skill extraction from job descriptions and resumes using the Gemini API
- Job-to-resume skill matching and relevance scoring
- Candidate ranking by match percentage
- Bulk upload of multiple resumes (PDF / DOCX)
- Clean, user-friendly interface
- Human-in-the-loop decision making
 
---
 
## How the AI Part Works
 
- **Model:** Google Gemini (`<FILL: model name used in your code>`)
- **Skill extraction:** the prompt asks the model to return `<FILL: output format, e.g. a JSON list of skills>` for the job description and for each resume.
- **Matching and scoring:** `<FILL: how the score is calculated, e.g. share of required skills found in the resume>`.
- **Ranking:** candidates are sorted by `<FILL: score field>`, highest first.
- **Limitations:** model output can vary between runs, and the results have not yet been checked against a labeled dataset. A recruiter must review every result.
 
---
 
## Tech Stack
 
| Layer      | Technology                       |
|------------|----------------------------------|
| Frontend   | React, TypeScript, Tailwind CSS  |
| State      | Zustand                          |
| Backend    | Node.js, Express                 |
| AI         | Google Gemini API                |
| API format | REST (JSON)                      |
 
**Google tools used**
 
- **Google Gemini API**: AI-based skill extraction and semantic analysis of job descriptions and resumes.
- **Google AI Studio**: creating and managing the Gemini API key and testing prompts.
 
---
 
## System Architecture
 
```
Frontend (React + TypeScript)  ->  Backend (Node.js + Express)  ->  Gemini API
          ^                                  |
          +----------- ranked results -------+
```
 
**Process flow**
 
1. Recruiter enters job details
2. Job description is stored
3. Recruiter uploads candidate resumes
4. Resume text is extracted
5. AI extracts skills from the job and from each resume
6. Skills are matched and scored
7. Candidates are ranked
8. Results are displayed for decision-making
 
---
 
## Getting Started (Local Setup)
 
### Prerequisites
 
- Node.js v18 or later
- npm or bun
- Git
- A Google Gemini API key (create one in Google AI Studio)
 
### 1. Clone the repository
 
```bash
git clone https://github.com/Adhityae-506/Resume-Screening-AI.git
cd Resume-Screening-AI
```
 
### 2. Install frontend dependencies
 
```bash
npm install
```
 
### 3. Set up the backend
 
```bash
cd backend
npm install
```
 
Create a `.env` file inside `backend/`:
 
```bash
GEMINI_API_KEY=your_api_key_here
PORT=5000
```
 
Never commit your `.env` file or API key.
 
### 4. Start the backend server
 
```bash
node server.js
```
 
The backend runs at `http://localhost:5000`.
 
### 5. Start the frontend
 
In a new terminal, from the project root:
 
```bash
npm run dev
```
 
The frontend runs at `http://localhost:<FILL: port printed in your terminal>`.
 
---
 
## Limitations and Future Work
 
- Skill matching depends on the language model's output, which can vary between runs.
- The scoring has not yet been evaluated against a labeled set of resumes.
- Planned: a small evaluation set (sample resumes with expected rankings) to measure how often the ranking agrees with a human reviewer.
 
---
 
## Responsible Use
 
AI-assisted screening can reflect bias in the underlying model or in the data it reads. This tool is meant to support, not replace, a recruiter's judgment, and every ranking should be reviewed by a person before it is acted on.
 
---
 
## License
 
This project was developed for educational and hackathon purposes.
 
