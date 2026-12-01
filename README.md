# 📄 ResumeAgent – AI-Powered Multi-Agent Resume Optimizer

<p align="center">
  **An Intelligent Resume Tailoring & Job Matching System**
</p>

<p align="center">
  Analyse your resume. Identify skill gaps. Build an ATS-friendly resume.
</p>

---

## 📌 Project Overview

ResumeAgent is an AI-powered multi-agent system designed to help job seekers optimize their resumes for specific job opportunities.

The application analyses an uploaded resume against a target job description (JD), evaluates skill compatibility, identifies missing qualifications and generates an improved, ATS-friendly resume.

It uses a four-agent architecture orchestrated through LangGraph, where each AI agent performs a specialized task and passes its output to the next agent.

The final output is a tailored resume that can be downloaded in DOCX format.

## 🎯 Problem Statement

Job seekers often submit the same resume for multiple job applications, even though different companies require different skills, qualifications and experience.

Manually identifying job requirements, matching keywords, evaluating skill gaps and rewriting resumes for every application can be time-consuming.

ResumeAgent addresses this challenge by automating resume analysis and customization through a coordinated multi-agent AI workflow.

## ✨ Key Features

### 1. 📄 Resume Upload & Text Extraction
- Upload resumes in PDF or DOCX format.
- Extract resume content automatically.
- Process extracted information for AI-based evaluation.

### 2. 🔍 Job Description Analysis
- Paste a job description directly.
- Fetch job descriptions from supported URLs.
- Extract job title and company information.
- Identify required and preferred skills.
- Extract responsibilities, qualifications and important keywords.

### 3. ⭐ Resume Evaluation & ATS-Oriented Scoring
- Evaluate resume relevance against the target job.
- Generate an overall score out of 10.
- Analyse skills match and experience relevance.
- Evaluate keyword alignment.
- Assess project relevance and presentation clarity.
- Identify strengths and weaknesses.

### 4. 💡 Skill Gap Analysis
- Identify missing technical skills.
- Highlight critical gaps based on job requirements.
- Classify gaps by importance.
- Recommend practical ways to address identified gaps.

### 5. 🚀 AI Project Recommendations
- Suggest projects aligned with the target job.
- Recommend relevant technology stacks.
- Explain how each project addresses a skill gap.
- Provide illustrative impact metrics.

### 6. ✍️ AI Resume Generation
- Rewrite the resume according to the target job description.
- Naturally incorporate relevant job keywords.
- Prioritize relevant experience and skills.
- Improve bullet points using action-oriented language.
- Maintain ATS-friendly formatting.
- Optionally include suggested projects.

### 7. 📥 Downloadable Resume
- Preview the generated resume.
- Export the final resume as a DOCX document.
- Use the generated document for further editing.

## 🤖 Multi-Agent Architecture

ResumeAgent consists of four specialized AI agents connected through a LangGraph workflow.

| Agent | Responsibility |
|---|---|
| Agent 1 – JD Parser | Extracts structured information from the job description. |
| Agent 2 – Resume Evaluator | Evaluates the resume against job requirements and generates a score. |
| Agent 3 – Gap Analyst | Identifies missing skills and recommends improvements and projects. |
| Agent 4 – Resume Writer | Generates the final job-specific, ATS-friendly resume. |

### Agent Workflow

```text
       Resume Upload + Job Description
                    |
                    v
             AGENT 1
              JD Parser
                    |
                    v
             AGENT 2
          Resume Evaluator
                    |
                    v
             AGENT 3
            Gap Analyst
                    |
                    v
             AGENT 4
            Resume Writer
                    |
                    v
          Final Tailored Resume
                    |
                    v
             DOCX Download
```

Each agent receives the relevant information from the previous stage, performs its task and updates the shared pipeline state.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core application development |
| Streamlit | Interactive web interface |
| LangChain | LLM integration and prompt chains |
| LangGraph | Multi-agent workflow orchestration |
| Groq | LLM inference provider |
| Llama 3.3 70B Versatile | Default language model |
| PDFPlumber | PDF text extraction |
| Python-docx | DOCX processing and generation |
| BeautifulSoup | HTML content extraction |
| HTTPX | HTTP requests for job description scraping |
| Firecrawl | Optional job description scraping |
| python-dotenv | Environment variable management |

## 🏗️ Project Structure

```text
ResumeAgent/
│
├── Resume-workshop-main/
│   │
│   ├── app.py
│   ├── app1.py
│   ├── llm_config.py
│   ├── requirements.txt
│   │
│   ├── agents/
│   │   ├── jd_parser.py
│   │   ├── resume_evaluator.py
│   │   ├── gap_analyst.py
│   │   └── resume_writer.py
│   │
│   ├── graph/
│   │   └── pipeline.py
│   │
│   ├── utils/
│   │   ├── pdf_extractor.py
│   │   ├── jd_scraper.py
│   │   └── resume_generator.py
│   │
│   └── tests/
│       └── Test scripts
│
└── resume-agent-execution-plan-v2.html
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/anu-2024/ResumeAgent.git
```

### 2. Navigate to the Project Directory

```bash
cd ResumeAgent/Resume-workshop-main
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure API Key

The default LLM provider is Groq.

Create a `.env` file in the `Resume-workshop-main` directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Obtain your API key from:

https://console.groq.com/

Never upload your actual API key or `.env` file to GitHub.

### 6. Run the Application

```bash
streamlit run app.py
```

The application will be available at:

```text
http://localhost:8501
```

## 🔄 Application Workflow

1. Upload your existing resume in PDF or DOCX format.
2. Enter the target job role.
3. Provide the job description through a URL or pasted text.
4. Start the AI analysis pipeline.
5. Review the extracted job requirements.
6. Explore the resume evaluation scorecard.
7. Review missing skills and project recommendations.
8. Generate the tailored resume.
9. Preview and download the final DOCX document.

## 🎯 Project Objectives

- Automate resume analysis and customization.
- Improve alignment between candidate profiles and job requirements.
- Identify skill gaps before applying for a position.
- Demonstrate multi-agent AI orchestration.
- Generate structured, ATS-friendly resume content.
- Reduce manual effort involved in tailoring resumes.

## 🔮 Future Enhancements

- Real-time ATS keyword matching.
- Resume comparison across multiple job descriptions.
- PDF export with professional templates.
- Interactive resume editing.
- Integration with LinkedIn job postings.
- Resume version management for different applications.
- Job recommendation based on candidate skills.
- More advanced evaluation using deterministic scoring and validation.
- Candidate profile dashboard with application tracking.

## 👩‍💻 Developer

**Anu A**

MCA Student | AI/ML Developer | Software Developer

- GitHub: https://github.com/anu-2024
- Project: https://github.com/anu-2024/ResumeAgent

---

<p align="center">
  **Making job applications smarter with Multi-Agent AI.**
</p>
