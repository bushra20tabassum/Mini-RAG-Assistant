# Mini RAG API — VS Code setup (Windows)

## 1. Requirements
- Python 3.10 or newer (Python 3.11 is a good choice)
- Visual Studio Code
- A Gemini API key from https://aistudio.google.com/app/apikey

## 2. Open the project
Open this `rag-api-activity` folder in VS Code. Open Terminal > New Terminal.

## 3. Create and activate the virtual environment
```powershell
cd backend
py -m venv .venv
.venv\Scripts\activate
```
If `py` is unavailable, use `python` instead. If PowerShell blocks activation, switch the VS Code terminal profile to Command Prompt and run `.venv\Scripts\activate.bat`.

## 4. Install dependencies
```powershell
python -m pip install --upgrade pip
pip install -r requirements-dev.txt
```

## 5. Configure Gemini
In the `backend` folder, copy `.env.example` to a new file named `.env`.
Set the following values in `backend/.env`:
```env
GEMINI_API_KEY=PASTE_YOUR_REAL_GEMINI_KEY_HERE
EMBED_MODEL=gemini-embedding-001
CHAT_MODEL=gemini-flash-latest
ALLOWED_ORIGINS=*
```
Do not include quotes around the key. Never upload `.env` to GitHub or share it in screenshots. The `.gitignore` file excludes it.

## 6. Run automated tests
From the `backend` folder:
```powershell
pytest -v
```
The provided tests use fake embedding and generation functions, so they do not consume Gemini API calls. Expected result: 8 passed.

## 7. Start the backend
```powershell
uvicorn main:app --reload
```
Open these addresses:
- http://127.0.0.1:8000/health
- http://127.0.0.1:8000/docs

The health response should show `status: ok`, `api_key_set: true`, and a non-zero chunk count. If `api_key_set` is false, check that `.env` is in `backend/` beside `main.py`, then restart Uvicorn.

## 8. Open the frontend
Keep the backend terminal running. Open `frontend/index.html` in a browser. Its local API address is already set to `http://127.0.0.1:8000`.

## 9. Important notes
- The starter accepts `.txt`, `.md`, and text-based `.pdf` files through `/upload`.
- Documents added through the API are held in memory and are lost after a restart. Files placed in `backend/data/` are loaded at startup.
- Never commit `.env`. Only commit `.env.example`.
- If Gemini returns a model-not-found or model-access error, verify currently available model IDs in Google AI Studio and update `CHAT_MODEL` or `EMBED_MODEL` in `.env` accordingly.
