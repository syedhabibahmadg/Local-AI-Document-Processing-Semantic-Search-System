# Project Setup

This project contains both frontend and backend source code inside ZIP files.

## Extract ZIP Files

Before running the project, extract the following files:

* `fastapi_project.zip` → Backend source code
* `ai-doc-frontend.zip` → Frontend source code

After extraction, the project structure should look similar to:

```bash id="v1t4g7"
project-root/
│
├── backend/
├── frontend/
├── dataset/
├── output.json
├── requirements.txt
└── README.md
```

---

# Backend Setup

The backend is built using FastAPI and handles:

* Document ingestion
* Text extraction
* Document classification
* Structured data extraction
* Semantic search functionality

## Backend Technologies

* Python
* FastAPI
* SentenceTransformers
* FAISS
* Hugging Face Transformers
* PyPDF2 / pdfminer

## Run Backend

Open terminal inside backend folder:

```bash id="6rks4y"
cd backend
```

Install dependencies:

```bash id="zpfq6z"
pip install -r requirements.txt
```

Start FastAPI server:

```bash id="vfahim"
uvicorn main:app --reload
```

Backend will run locally at:

```bash id="e74j7f"
http://127.0.0.1:8000
```

---

# Frontend Setup

The frontend provides a user interface for:

* Uploading documents
* Viewing classification results
* Displaying extracted data
* Performing semantic search queries

## Frontend Technologies

* HTML
* CSS
* JavaScript

## Run Frontend

Open terminal inside frontend folder:

```bash id="4qehm6"
cd frontend
```

If using static frontend:

```bash id="5mmx5k"
open index.html
```

Or simply open `index.html` in browser.

If frontend uses Node.js:

```bash id="ep0s9h"
npm install
npm run dev
```

Frontend communicates with the FastAPI backend locally.

---

# Notes

* Ensure backend server is running before using frontend
* All processing works completely offline
* No paid or hosted AI APIs are used
* Uses only open-source libraries and local models
