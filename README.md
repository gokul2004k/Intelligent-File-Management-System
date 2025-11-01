/**
Intelligent File Organization System using AI and Data Structures

This project provides a local-first document/file organizer with:
- FastAPI backend (Python), SQLite metadata, filesystem storage with SHA256 dedupe
- OCR via pytesseract
- AI categorization/summarization/tagging (OpenAI wrapper via OPENAI_API_KEY)
- Data structures: Trie (search suggestions), N-ary Tree (directory tree), Hash wrapper
- React + Vite + Tailwind frontend with upload, tree view, search, and AI suggestions
- Dockerfiles for both backend and frontend
- Tests: unit test for Trie and an integration upload script
*/

# Run Instructions

Prerequisites
- Python 3.10+ and Node.js 18+ (or Docker)
- Tesseract OCR installed locally if you want OCR (macOS: brew install tesseract, Debian/Ubuntu: apt-get install tesseract-ocr)
- Optional: Set OPENAI_API_KEY in your environment to enable AI features (otherwise stubs return deterministic placeholder results)

Backend (FastAPI)
1) cd backend
2) python -m venv .venv && source .venv/bin/activate (Windows: .venv\\Scripts\\activate)
3) pip install -r requirements.txt
4) uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

Frontend (Vite + React)
1) cd frontend
2) npm install
3) npm run dev
- By default, the frontend expects backend at http://localhost:8000 (override with VITE_API_BASE)

Testing
- Unit test (Trie): cd backend && pytest -q
- Integration upload: cd backend && python tests/integration_upload.py (starts a sample upload to /api/files/upload)

Docker (Backend)
- cd backend
- docker build -t ai-file-org-backend .
- docker run -it --rm -p 8000:8000 -e OPENAI_API_KEY=$OPENAI_API_KEY ai-file-org-backend

Docker (Frontend)
- cd frontend
- docker build -t ai-file-org-frontend .
- docker run -it --rm -p 4173:4173 -e VITE_API_BASE=http://localhost:8000 ai-file-org-frontend

Core Endpoints
- POST /api/files/upload (multipart/form-data: file)
- GET  /api/files/tree
- GET  /api/files/search?q=term
- POST /api/files/ai/categorize  { text?: string, file_id?: int }
- POST /api/files/ai/summarize   { text?: string, file_id?: int }
- POST /api/files/ai/tags        { text?: string, file_id?: int }
- POST /api/files/ocr            { file_id: int }
- GET  /health

Notes
- OCR requires Tesseract to be installed on the system (or use backend Dockerfile which installs it).
- AI features are optional; without OPENAI_API_KEY, deterministic stubbed responses are returned.
