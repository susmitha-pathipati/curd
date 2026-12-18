# Simple CRUD App (MySQL + FastAPI + React)

A clean, basic CRUD application built with:
- **Database**: MySQL (`data_quality_db.items`, compatible with MySQL Workbench)
- **Backend**: Python + FastAPI + SQLAlchemy (`backend/`)
- **Frontend**: React + Vite (`frontend/`)

## 1. Database (MySQL Workbench)

Database settings are read from `backend/.env` (`DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`).
The backend automatically creates the `items` table on startup, or you can open and run `backend/schema.sql` in **MySQL Workbench** to inspect/create it manually.

## 2. Run the Python Backend

```powershell
cd D:\project\crud\backend
.\venv\Scripts\python.exe -m uvicorn app:app --reload
```

- API base URL: `http://127.0.0.1:8000`
- Interactive Swagger docs: `http://127.0.0.1:8000/docs`

## 3. Run the React Frontend

In a second terminal:

```powershell
cd D:\project\crud\frontend
npm.cmd run dev
```

- Web UI URL: `http://localhost:5173`
