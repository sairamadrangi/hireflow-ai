# HireFlow AI – Recruitment Automation Workflow

An AI-powered recruitment automation system that streamlines candidate evaluation, resume scoring, voice screening and HR tracking.

## 🚀 Project Overview

HireFlow AI automates the initial stages of recruitment using n8n, Google Gemini AI and OmniDimension AI Calling Agent.

The system collects candidate applications, analyzes resumes, filters candidates based on AI-generated scores, conducts automated voice screening and stores evaluation results in Google Sheets for HR review.

## ⚙️ Workflow Architecture

1. **Candidate Application:** Candidates submit their details and resumes through Google Forms.
2. **Application Tracking:** Responses are automatically added to Google Sheets, triggering the n8n workflow.
3. **Resume Processing:** n8n downloads the resume from Google Drive and extracts PDF text.
4. **AI Resume Evaluation:** Gemini AI analyzes the resume and generates a candidate score.
5. **Candidate Filtering:**
   - Score ≥ 70: Proceed to AI voice screening.
   - Score < 70: Send an automated rejection email and update the candidate status.
6. **AI Voice Screening:** OmniDimension AI Calling Agent calls eligible candidates and asks predefined screening questions.
7. **Call Result Processing:** HTTP requests retrieve completed call results and candidate responses.
8. **AI Interview Analysis:** Gemini AI evaluates screening responses and generates feedback and recommendations.
9. **HR Dashboard:** Candidate information and evaluation results are stored in Google Sheets.
10. **HR Decision Tracking:** HR reviews candidates and manages their recruitment statuses.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| n8n | Workflow automation |
| Google Gemini AI | Resume and interview analysis |
| OmniDimension | AI voice calling agent |
| Google Forms | Candidate application |
| Google Sheets | Candidate database and HR tracking |
| Google Drive | Resume storage |
| Gmail | Automated rejection emails |
| JavaScript | Data processing |
| HTTP APIs | Service integration |

## 📊 HR Candidate Status Tracking

The HR team can manage candidate statuses:

- Approved
- Rejected
- Pending
- Shortlisted
- On Hold
- In Progress
- Recommended
- Not Recommended

Final hiring decisions are made by HR.

## 📁 Repository Structure

```text
hireflow-ai/
├── workflow/
│   └── hireflow-workflow.json
├── screenshots/
├── docs/
│   └── architecture.md
├── README.md
├── .gitignore
└── LICENSE
```

## 🔐 Security & Privacy

- Never upload API keys, credentials or access tokens.
- Do not publish real candidate resumes or personal information.
- Use anonymized sample data for demonstrations.
- Configure credentials securely in n8n.

## 🎯 Project Objective

To demonstrate how AI agents and workflow automation can improve recruitment efficiency, reduce repetitive HR tasks and support data-driven candidate evaluation.

## 👨‍💻 Author

Adrangi Sai Ram

Built with n8n, Gemini AI, OmniDimension and Google Workspace.

---

⭐ If you find this project interesting, consider giving the repository a star!
