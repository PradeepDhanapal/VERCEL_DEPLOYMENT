# VERCEL_DEPLOYMENT

A full stack cloud-deployed project using FastAPI/Flask, React/Vite, and Snowflake.

---

# Tech Stack

## Frontend
- React
- Vite
- HTML
- CSS
- JavaScript

## Backend
- Python
- FastAPI / Flask

## Database
- Snowflake

## Deployment
- Vercel (Frontend)
- Render (Backend)

---

# Features

- Cloud Deployment
- REST API Integration
- Snowflake Database Connectivity
- Responsive UI
- API Monitoring
- Health Check Endpoints
- Environment Variable Support

---

# Project Structure

```bash
project/
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── .env
│
└── README.md
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/PradeepDhanapal/VERCEL_DEPLOYMENT.git
```

---

# Backend Setup

```bash
cd backend
pip install -r requirements.txt
```

Run Backend:

```bash
uvicorn app:app --reload
```

---

# Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

---

# Environment Variables

Create `.env` file inside backend folder:

```env
SNOWFLAKE_USER=
SNOWFLAKE_PASSWORD=
SNOWFLAKE_ACCOUNT=
SNOWFLAKE_DATABASE=
SNOWFLAKE_SCHEMA=
SNOWFLAKE_WAREHOUSE=
```

---

# Deployment

## Frontend
Deploy using Vercel.

## Backend
Deploy using Render.

---

# Health Endpoint

```python
@app.get("/health")
def health():
    return {"status": "running"}
```

---

# Author

PradeepDhanapal
