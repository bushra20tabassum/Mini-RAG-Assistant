# Mini RAG Assistant

An AI-powered Retrieval-Augmented Generation (RAG) application that answers user questions using information retrieved from uploaded documents.

## Project Overview

Mini RAG Assistant combines document retrieval with Google's Gemini API to generate context-aware answers based on a backend knowledge base.

## Features

- FastAPI backend for API communication.
- Gemini-powered answer generation.
- Document retrieval using a RAG pipeline.
- Display of retrieved document sources.
- Add new text documents to the knowledge base.
- Interactive HTML, CSS and JavaScript frontend.
- Backend health monitoring and knowledge-base statistics.

## Technology Stack

- **Backend:** Python, FastAPI
- **AI Model:** Google Gemini API
- **Frontend:** HTML, CSS, JavaScript
- **API Testing:** Swagger UI, Postman
- **Version Control:** Git and GitHub

## Project Structure

```text
rag-api-activity/
├── backend/
│   ├── main.py
│   ├── requirements.txt
│   └── .env
├── frontend/
│   └── index.html
├── screenshots/
├── .gitignore
└── README.md
```

## Local Installation and Setup

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd rag-api-activity
```

### 2. Create and activate a virtual environment

```bash
cd backend
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file inside the backend folder and add your Gemini API key using the variable names in `.env.example`.

### 5. Run the backend

```bash
python -m uvicorn main:app --reload
```

Backend API:

`http://127.0.0.1:8000`

Swagger documentation:

`http://127.0.0.1:8000/docs`

### 6. Run the frontend

Open another terminal:

```bash
cd frontend
python -m http.server 5500
```

Open:

`http://127.0.0.1:5500/index.html`

## Screenshots

Project screenshots and testing evidence are available in the `screenshots` folder.

## Security

API keys and environment files are excluded from version control. Users must configure their own Gemini API key locally.

## Author

Add your name and course or bootcamp details here.
