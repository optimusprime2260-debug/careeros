# 🚀 Career-Agent.OS: The Autonomous Career Platform

An AI-powered Operating System to automate your job search, optimize your resume, and prep you for interviews.

## 🌟 Features
* **Module 1: Job Hunter** - Autonomous agents scrape the web for live roles.
* **Module 2: Resume Architect** - AI optimizes your PDF resume for specific JDs.
* **Module 3: Interview Coach** - Generates deep technical & behavioral questions based on your gaps.
* **Module 4: Cold Emailer** - Writes persuasive outreach emails to recruiters.
* **Module 5: Video Coach** - Analyzes video answers for soft skills & confidence.

## 🛠️ Tech Stack
* **Frontend:** React, Tailwind CSS, Lucide React, Framer Motion
* **Backend:** FastAPI, Python
* **AI Agents:** CrewAI, LangChain, Groq (Llama 3), Google Gemini
* **Tools:** Tavily Search, MoviePy (Video Processing)

## ⚡ How to Run Locally

### 1. Backend
```bash
cd backend
pip install -r requirements.txt
# Create a .env file with GROQ_API_KEY and TAVILY_API_KEY
python app/main.py
