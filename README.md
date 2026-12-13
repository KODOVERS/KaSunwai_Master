# KaSunwai_Master

**KaSunwai** is a smart, unified campus grievance redressal and administrative automation ecosystem built for **North-Eastern Hill University (NEHU)**. It connects students, campus authorities, and maintenance staff through a distributed multi-service architecture featuring automated student ID verification, semantic duplicate clustering, jurisdictional routing, and 7-day SLA escalation.

---

## Repository Structure (Submodules)

| Submodule | Role | Tech Stack |
| :--- | :--- | :--- |
| **`nehu-reporting`** | Student-facing mobile reporter app | React Native (Expo), TypeScript, Zustand, TanStack Query |
| **`KaSunwai_Frontend`** | Administrative web portal & DSW dashboard | Next.js 14 (App Router), TypeScript, Tailwind CSS, Clerk |
| **`KaSunwai_Backend`** | Central REST API gateway, SLA worker & database | Go (Gin), PostgreSQL 16, `pgvector`, Firebase Cloud Messaging (FCM) |
| **`KaSunwai_OCR`** | Autonomous student ID card verification service | Python, FastAPI, PaddleOCR (`PP-OCRv6`), OpenCV, NVIDIA L4 GPU (Cloud Run) |

---

## System Architecture

```text
Student Mobile App (nehu-reporting) ──▶ KaSunwai_OCR (FastAPI + PP-OCRv6)
        │                                      │
        ▼                                      ▼
KaSunwai_Backend (Go / Gin REST API + 30-min SLA Worker) ◀── Admin Portal (KaSunwai_Frontend)
        │
        ├──▶ PostgreSQL 16 + pgvector (Issues, Users, 768-dim Embeddings)
        └──▶ Firebase Cloud Messaging (Real-time Push Alerts)
```

---

## Key Features

- **Autonomous Student ID Verification (`KaSunwai_OCR`):** Sub-second (**~425 ms**) GPU-accelerated `PP-OCRv6` + barcode extraction with watermark stripping and fuzzy department matching.
- **Semantic Duplicate Clustering (`KaSunwai_Backend`):** Generates dense 768-dimensional embeddings (`BAAI/bge-base-en-v1.5`) and clusters duplicate campus complaints in **14 ms** using `pgvector` cosine similarity.
- **Automated 7-Day SLA Escalation:** A background worker runs every **30 minutes** to automatically escalate unresolved tickets to the Dean of Students' Welfare (DSW) after 7 days.
- **Location-Scoped Admin RBAC (`KaSunwai_Frontend`):** Role-based access control isolating grievances by campus jurisdiction (Hostel Wardens, Academic HoDs, Central Librarian, Sports Officer, DSW, and Vice-Chancellor Office).
- **Dual-Channel Mobile Reporting (`nehu-reporting`):** Students can file grievances via a structured GPS-assisted form or an AI-assisted chatbot, and track progress across a 7-state timeline with live FCM notifications.

---

## Getting Started

### 1. Clone with Submodules
```bash
git clone --recurse-submodules https://github.com/SoumojitBhuin/KaSunwai_Master.git
cd KaSunwai_Master
```

If you already cloned the repository without `--recurse-submodules`:
```bash
git submodule update --init --recursive
```

### 2. Update All Submodules
```bash
git submodule update --remote --merge
```

### 3. Service Setup
Refer to each submodule's directory for environment variables (`.env`) and local run instructions:
- **Backend:** `KaSunwai_Backend/` (`go run ./cmd/server`)
- **OCR Service:** `KaSunwai_OCR/` (`uvicorn main:app --host 0.0.0.0 --port 8080`)
- **Admin Portal:** `KaSunwai_Frontend/` (`npm install && npm run dev`)
- **Mobile App:** `nehu-reporting/` (`npm install && npx expo start`)
