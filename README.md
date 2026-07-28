# MedVault

**Secure Medical Intelligence** — an AI-powered health record vault that gives patients one place to store, understand, and share their medical history, and gives doctors instant, permissioned access to it.

🔗 **Live app:** https://medvault-teal.vercel.app/

---

## Overview

MedVault (backend codename `MediAgent`) is a full-stack healthcare platform built around a simple idea: medical records are scattered across clinics, PDFs, and photos of prescriptions, and nobody — including the patient — has the full picture. MedVault centralizes that data, uses OCR and LLM agents to structure it automatically, and layers on OTP-gated doctor access, medication adherence tracking, an AI-generated health score, and an emergency QR profile for first responders.

## Key Features

**For patients**
- 📤 Upload lab reports / prescriptions (image or PDF) — OCR + AI extract structured data automatically
- 💊 Medication tracker with dosage, frequency, and daily adherence logging
- 📈 AI-generated health score and disease progress tracking
- 🩺 Clinical history & timeline, including notes added by doctors
- 🔐 Access control — see and manage which doctors can view your records
- 🆘 Emergency QR code — generates a scannable profile (blood type, emergency contacts, key conditions) for use in emergencies
- 💊 Nearby generic medicine lookup (Jan Aushadhi Kendra integration)
- 📧 Email alerts for missed medications (via Resend/SMTP)

**For doctors**
- 🔎 Search and view patient profiles they've been granted access to
- 🔑 Request access to a patient's record, verified via OTP
- 📝 Add clinical notes and prescriptions to a patient's history
- 📊 AI-generated patient summary/insights
- 🕘 Recent activity feed across prescriptions and notes

**Under the hood**
- A small multi-agent AI system (`record_agent`, `intelligence_agent`, `prescription_agent`, `access_agent`, `doctor_access_agent`, `alert_agent`) handles document parsing, health scoring, prescription creation, and access/alert workflows
- OCR via Tesseract (`pytesseract`) and PDF parsing via `pymupdf`
- LLMs via OpenAI and Groq for structuring documents and generating insights

## Tech Stack

**Frontend** (`/frontend`)
- React 18 + Vite
- Tailwind CSS, Radix UI, Framer Motion
- Firebase (Auth)
- Recharts (charts), QRCode.react (QR generation)
- Axios, React Router, React Hot Toast / Sonner

**Backend** (`/backend`)
- FastAPI (Python)
- Firebase Admin SDK (Auth + Firestore)
- Tesseract OCR + PyMuPDF for document processing
- OpenAI / Groq for LLM-powered agents
- Resend / SMTP for transactional email
- Docker-ready

## Project Structure

```
MedVault/
├── backend/
│   ├── agents/            # AI agent modules (records, prescriptions, access, alerts, intelligence)
│   ├── app/
│   │   ├── routes/        # FastAPI routers: patient.py, doctor.py, debug.py
│   │   ├── services/      # OCR, LLM, mail, PDF, DB services
│   │   ├── models/        # Pydantic schemas
│   │   ├── utils/         # Helpers & mock data
│   │   └── main.py        # App entrypoint
│   ├── requirements.txt
│   └── Dockerfile
└── frontend/
    ├── src/
    │   ├── pages/          # Landing, Login, PatientDashboard, DoctorDashboard, Emergency
    │   ├── components/     # Shared, patient, doctor, and layout components
    │   ├── context/        # Auth context
    │   ├── services/       # API + third-party service wrappers
    │   └── firebase/       # Firebase client config
    ├── package.json
    └── vite.config.js
```

## Getting Started

### Prerequisites
- Node.js 18+
- Python 3.10+
- Tesseract OCR installed locally (for report OCR)
- A Firebase project (Auth + Firestore)
- API keys for OpenAI and/or Groq
- (Optional) A Resend API key or Gmail SMTP app password for email alerts

### 1. Clone the repository
```bash
git clone https://github.com/aryanreddy13/MedVault.git
cd MedVault
```

### 2. Backend setup
```bash
cd backend
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt

cp env.example .env
# Fill in .env with your Firebase, OpenAI/Groq, and email credentials
```

Run the API:
```bash
uvicorn app.main:app --reload --port 8005
```
The API will be available at `http://localhost:8005`, with a health check at `/health`.

### 3. Frontend setup
```bash
cd ../frontend
npm install

cp env.example .env
# Set VITE_API_BASE_URL to your backend URL and fill in your Firebase web config
```

Run the dev server:
```bash
npm run dev
```
The app will be available at `http://localhost:5173`.

## Environment Variables

**Backend (`backend/.env`)**

| Variable | Description |
|---|---|
| `PORT` | Port the API runs on |
| `FRONTEND_URL` | URL of the frontend (for CORS/links) |
| `OPENAI_API_KEY` / `GROQ_API_KEY` | LLM provider keys |
| `FIREBASE_CREDENTIALS_JSON` / `FIREBASE_CREDENTIALS_PATH` | Firebase service account credentials |
| `FIREBASE_STORAGE_BUCKET` | Firebase storage bucket name |
| `SMTP_SERVER` / `SMTP_PORT` / `SMTP_USER` / `SMTP_PASS` | Email credentials (Gmail App Password recommended in production) |
| `MAIL_FROM_EMAIL` / `MAIL_FROM_NAME` | Sender identity for outgoing email |
| `RESEND_API_KEY` | Optional alternative email provider |

**Frontend (`frontend/.env`)**

| Variable | Description |
|---|---|
| `VITE_API_BASE_URL` | Base URL of the backend API |
| `VITE_PUBLIC_APP_URL` | Public URL of the frontend (used in generated QR links) |
| `VITE_FIREBASE_*` | Firebase web app configuration |

## Roadmap Ideas

- Role-based multi-clinic support
- Richer analytics on the intelligence dashboard
- Native mobile app for emergency QR scanning
- Expanded lab-report OCR coverage beyond common formats
