<div align="center">

# 🎓 EduNavigator AI (College Navi)
### *Next-Generation AI-Powered Smart University & College Discovery Platform*

[![Next.js 14](https://img.shields.io/badge/Next.js-14.2-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React 18](https://img.shields.io/badge/React-18.3-blue?style=for-the-badge&logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.4-3178C6?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4-38B2AC?style=for-the-badge&logo=tailwind-css)](https://tailwindcss.com/)
[![Express.js](https://img.shields.io/badge/Express.js-4.19-lightgrey?style=for-the-badge&logo=express)](https://expressjs.com/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688?style=for-the-badge&logo=fastapi)](https://fastapi.tiangolo.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-7.0-green?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/)
[![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?style=for-the-badge&logo=docker)](https://www.docker.com/)

**Repo:** [https://github.com/maheshbanda2005-netizen/college-navi.git](https://github.com/maheshbanda2005-netizen/college-navi.git)

---

</div>

## 📌 Overview

**EduNavigator AI (College Navi)** is an enterprise-grade, full-stack educational intelligence platform designed to eliminate the guesswork in higher education admissions. Powered by modern Machine Learning algorithms and a microservices architecture, EduNavigator AI analyzes entrance ranks (EAMCET / JEE), academic scores, financial constraints, and student aspirations to provide real-time college recommendations, admission odds, ROI calculations, and scholarship opportunities.

The platform provides tailored portals for **Students**, **Parents**, **University Administrators**, **Counselors**, and **Platform Admins**, alongside a curated database of premium colleges across Telangana and India (including IIIT Hyderabad, IIT Hyderabad, CBIT, VNR VJIET, GRIET, Vasavi, Osmania University, and more).

---

## 🌟 Key Highlights & AI Features

| # | Feature | Description | Architecture / Engine |
|---|---|---|---|
| 1 | **AI College Score Engine** | 68–95 weighted score based on NIRF, placements, faculty, and research | Multi-factor analytical model |
| 2 | **Rank-Based College Finder** | Real-time college matching mapped against EAMCET and JEE cutoffs | Dynamic rank-to-cutoff indexing |
| 3 | **Admission Probability ML** | Calculates odds categorized into **Safe**, **Moderate**, and **Dream** colleges | Normalized probability model |
| 4 | **Interactive ROI Calculator** | Project expected career earnings, tuition payback time, and break-even points | Financial return modeling |
| 5 | **Placement Intelligence** | Deep dive into median/highest CTC, hiring trends, and top tech recruiters | Longitudinal salary trend analytics |
| 6 | **Side-by-Side Comparison** | Multi-metric institutional comparison across 50+ parameters | Interactive matrix comparator |
| 7 | **Smart Scholarship Finder** | Direct-eligibility matching by marks, category, income, and gender | Rule-based automated filtering |
| 8 | **12-Month Career Roadmap** | Milestone-driven technical learning path for Software Engineering, Data Science, etc. | Dynamic skill-graph generator |
| 9 | **Interactive Campus Heatmap** | Spatial & score visualization of top engineering and science institutions | Multi-dimensional scatter map |
| 10 | **AI Review Sentiment Analyzer** | Classifies authentic student and alumni reviews by sentiment and topics | NLP sentiment engine |
| 11 | **Live Seat & Cutoff Predictor** | Category-wise reservation quotas and 5-year cutoff historical forecasts | Cutoff progression modeling |
| 12 | **Student Adaptive Mock Tests** | Subject-wise practice exams (Mathematics, Physics, Chemistry, Aptitude) | Dynamic adaptive quiz engine |
| 13 | **Integrated Applications Portal** | End-to-end college & scholarship application submission and status tracking | Real-time lifecycle workflow |
| 14 | **24/7 AI Admissions Assistant** | Intelligent chatbot handling eligibility, deadlines, fees, and institution queries | Context-aware AI assistant |
| 15 | **Alumni Career Tracker** | Real-world graduate trajectories, company affiliations, and alumni insights | Verified alumni directory |

---

## 📐 System Architecture

```mermaid
flowchart TD
    subgraph Client["Frontend (Next.js 14 App Router)"]
        UI["Modern UI (Tailwind CSS + Framer Motion)"]
        State["Redux Toolkit & React Query"]
        Charts["Recharts & Data Visualizations"]
    end

    subgraph Gateway["API Gateway / Node Backend (Express.js)"]
        Auth["JWT Auth & Role-Based Access Control"]
        Routes["API Routes (/universities, /applications, /scholarships)"]
        Socket["Socket.IO Real-time Events"]
        MW["Helmet, Rate Limiting & Validation"]
    end

    subgraph AIService["AI Microservice (FastAPI + Python)"]
        MLRec["Scikit-Learn Recommendation Engine"]
        MLProb["Admission Probability Predictor"]
        NLP["Sentiment & Chatbot Processor"]
    end

    subgraph Data["Persistence & Cache"]
        Mongo[("MongoDB (Collections: Users, Colleges, Applications, Reviews)")]
        Redis[("Redis (Session & Fast Query Cache)")]
    end

    Client -->|HTTPS / REST & WebSocket| Gateway
    Gateway -->|Forward AI Requests| AIService
    Gateway -->|Mongoose ODM| Mongo
    Gateway -->|Cache Queries| Redis
    AIService -.->|Direct Data Analysis| Mongo
```

---

## 🗂 Project Structure

```
college-navi/
├── frontend/                     # Next.js 14 Client Application
│   ├── src/
│   │   ├── app/                 # App Router (37 pages + routes)
│   │   │   ├── (auth)/          # Login, Register, Forgot Password, OTP
│   │   │   ├── admission-predictor/  # Probability estimation
│   │   │   ├── ai-comparison/        # Side-by-side college comparator
│   │   │   ├── ai-review-analyzer/   # Sentiment analysis of feedback
│   │   │   ├── alumni-tracker/       # Alumni placement tracking
│   │   │   ├── applications/         # Central application tracker
│   │   │   ├── branch-predictor/     # Department & branch recommendations
│   │   │   ├── campus-suitability/   # Custom suitability evaluator
│   │   │   ├── career-guidance/      # Career path suggestions
│   │   │   ├── career-roadmap/       # 12-month skill development plan
│   │   │   ├── chatbot/              # AI counseling assistant
│   │   │   ├── college-heatmap/      # Visual performance heatmap
│   │   │   ├── compare/              # General college comparisons
│   │   │   ├── dashboard/            # Role-specific dashboards
│   │   │   │   ├── admin/            # Platform oversight & analytics
│   │   │   │   ├── counselor/        # Student guidance & appointments
│   │   │   │   ├── parent/           # Child progress & expense planner
│   │   │   │   ├── student/          # Activity, favorites & applications
│   │   │   │   └── university/       # Seat & admissions management
│   │   │   ├── live-seat-predictor/  # Seat availability estimator
│   │   │   ├── mock-tests/           # Adaptive quizzes & assessments
│   │   │   ├── rank-predictor/       # Entrance rank finder
│   │   │   ├── roi-calculator/       # Financial return & break-even
│   │   │   ├── scholarship-finder/   # Scholarship search & direct apply
│   │   │   ├── scholarships/         # Comprehensive scholarship catalog
│   │   │   └── universities/         # Detailed Telangana colleges database
│   │   ├── components/          # Reusable UI widgets, Navbar, Footer
│   │   ├── data/                # Seeded college profiles, rankings & stats
│   │   ├── store/               # Redux slices & state management
│   │   └── types/               # TypeScript interfaces & contracts
│   ├── package.json
│   └── tsconfig.json
│
├── backend/                      # Node.js + Express + TypeScript API
│   ├── src/
│   │   ├── config/              # Database and environmental setup
│   │   ├── controllers/         # Authentication, college, & application APIs
│   │   ├── middleware/          # JWT auth, RBAC, error handlers
│   │   ├── models/              # Mongoose schemas (User, College, Application, etc.)
│   │   ├── routes/              # Express route definitions
│   │   ├── seeds/               # Comprehensive Telangana college seed script
│   │   └── index.ts             # Server entrypoint
│   ├── package.json
│   └── tsconfig.json
│
├── ai-services/                  # Python FastAPI ML Services
│   ├── src/
│   │   └── main.py              # ML endpoints (recommend, predict, sentiment)
│   ├── requirements.txt         # FastAPI, Uvicorn, Scikit-learn, Numpy
│   └── Dockerfile
│
├── docs/                         # Extended Architecture & Specifications
│   └── PROJECT_INFORMATION.md
├── docker-compose.yml            # Multi-container orchestration (App + DBs)
├── vercel.json                   # Cloud deployment manifest
└── README.md                     # You are here!
```

---

## 👥 Multi-Role Dashboard Access

EduNavigator AI features granular Role-Based Access Control (RBAC):

| Role | Default Email | Default Password | Key Capabilities |
|---|---|---|---|
| **Super Admin** | `admin@edunavigator.com` | `admin123` | System oversight, institution onboarding, global analytics |
| **Student** | `student@example.com` | `student123` | Search, compare, simulate admissions, apply, track status |
| **Counselor** | `counselor@example.com` | `counselor123` | Session scheduling, career guidance, student reports |
| **Parent** | `parent@example.com` | `parent123` | Fee & ROI monitoring, child application updates |
| **University** | `university@example.com` | `university123` | Course listings, seat quotas, candidate application verification |

---

## 🚀 Quick Start Guide

### Option 1: Running with Docker (Recommended)

Make sure you have [Docker](https://www.docker.com/) and Docker Compose installed:

```bash
# Clone the repository
git clone https://github.com/maheshbanda2005-netizen/college-navi.git
cd college-navi

# Start all microservices, MongoDB, Redis, and Elasticsearch
docker-compose up --build -d

# Verify services:
# Frontend     -> http://localhost:3000
# Backend API  -> http://localhost:5000
# AI Service   -> http://localhost:8000/docs
```

---

### Option 2: Manual Local Setup

#### Prerequisites
- **Node.js**: v18.x or v20.x
- **Python**: v3.10+
- **MongoDB**: v6+ (Local instance or MongoDB Atlas URI)

#### 1. Setup Backend
```bash
cd backend
npm install

# Configure environment variables (.env)
# Create a .env file with:
# PORT=5000
# MONGODB_URI=mongodb://localhost:27017/edunavigator
# JWT_SECRET=your_jwt_secret_key

# Seed Telangana colleges dataset
npm run seed:telangana

# Start backend server
npm run dev
# Server running at http://localhost:5000
```

#### 2. Setup AI Microservice
```bash
cd ../ai-services
python -m venv venv

# Windows:
.\venv\Scripts\activate
# Linux/macOS:
# source venv/bin/activate

pip install -r requirements.txt
uvicorn src.main:app --host 0.0.0.0 --port 8000 --reload
# AI API running at http://localhost:8000
```

#### 3. Setup Frontend
```bash
cd ../frontend
npm install

# Start Next.js development server
npm run dev
# Open browser at http://localhost:3000
```

---

## ⚙️ Environment Variables

### Frontend (`frontend/.env.local`)
```env
NEXT_PUBLIC_API_URL=http://localhost:5000/api
NEXT_PUBLIC_AI_API_URL=http://localhost:8000
```

### Backend (`backend/.env`)
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/edunavigator
JWT_SECRET=super_secret_jwt_key_edunavigator
REDIS_URL=redis://localhost:6379
CLIENT_URL=http://localhost:3000
```

---

## 🏫 Featured Colleges in Database

The platform includes verified profiles, admission cutoffs, fee structures, and placement statistics for premier institutions:
- **IIIT Hyderabad** (International Institute of Information Technology)
- **IIT Hyderabad** (Indian Institute of Technology)
- **CBIT Hyderabad** (Chaitanya Bharathi Institute of Technology)
- **VNR VJIET** (Vallurupalli Nageswara Rao Vignana Jyothi Institute of Engineering and Technology)
- **Osmania University College of Engineering (OUCE)**
- **Vasavi College of Engineering**
- **Gokaraju Rangaraju Institute of Engineering & Technology (GRIET)**
- *And 30+ other accredited Telangana universities and autonomous engineering colleges.*

---

## 🛡️ Security & Reliability

- **JWT Authentication**: Secure stateless tokens with expiry & refresh mechanisms.
- **RBAC**: Multi-tenant authorization protecting student, admin, counselor, and university routes.
- **HTTP Hardening**: Configured with `helmet`, `cors`, and `express-rate-limit`.
- **Validation**: Schema-level request validation using `Zod` and `express-validator`.
- **Error Boundaries**: Next.js App Router `error.tsx`, `global-error.tsx`, and `not-found.tsx` for resilient UI fallbacks.

---

## 🤝 Contributing

Contributions are welcome! If you'd like to improve the prediction algorithms, add more university datasets, or enhance the UI:

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for more information.

---

<div align="center">

**Developed with ❤️ by [Mahesh Banda](https://github.com/maheshbanda2005-netizen)**  
*EduNavigator AI — Empowering Students to Navigate Their Higher Education Journey.*

</div>
