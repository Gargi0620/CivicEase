# CivicEase 🇮🇳
### Making Government Schemes Easier to Discover, Understand, and Access.
---

## Overview

Accessing government welfare and business-support schemes can be challenging. Information is often scattered across multiple portals, eligibility conditions are difficult to interpret, and applicants may struggle to identify the documents and steps required to apply.

**CivicEase** aims to simplify this process through a centralized, accessible platform.

Users can explore government schemes, check their eligibility based on personal or business information, understand required documentation, and receive guided assistance through an integrated chatbot.

The platform supports multiple languages to make information more accessible to a wider audience.

## Problem Statement

Citizens and small business owners often face challenges such as:

- Difficulty discovering relevant government schemes.
- Unclear or complicated eligibility criteria.
- Lack of awareness about required documents.
- Fragmented information across government websites.
- Language barriers when accessing official information.
- Uncertainty about application procedures.

CivicEase brings these essential pieces of information together in one place.

## Key Features

### 1. Centralized Scheme Discovery
- Browse government schemes through a centralized catalogue.
- Explore scheme descriptions, benefits, departments, and eligibility information.
- Search and discover schemes without navigating multiple government portals.
- Access information about application procedures and official sources.

### 2. Personalized Eligibility Matching
- Collect relevant personal and business information.
- Evaluate user details against scheme eligibility requirements.
- Identify potentially suitable schemes.
- Provide eligibility results with explanations of matching and unmet conditions.

### 3. Document Guidance
- Present document requirements associated with schemes.
- Help users understand the documentation needed before applying.
- Provide a more structured approach to application preparation.

### 4. Integrated Chatbot
- Provide conversational assistance within the platform.
- Help users navigate scheme-related information.
- Make discovering and understanding available information easier.

### 5. Multilingual Interface
- Support English, Hindi, and Marathi interfaces.
- Make platform navigation more accessible to users from different language backgrounds.

### 6. User Profile & Application Assistance
- Collect and organize relevant user information.
- Support personalized scheme discovery.
- Provide a structured experience for exploring schemes and application requirements.

---

### System Architecture

CivicEase follows a full-stack architecture with a separately deployed frontend and backend.

```text
                    ┌─────────────────────────┐
                    │        USER             │
                    │  Web / Mobile Browser   │
                    └────────────┬────────────┘
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │     NEXT.JS FRONTEND    │
                    │                         │
                    │  React + Tailwind CSS   │
                    │  Multilingual Interface │
                    │  Scheme Discovery       │
                    │  User Profile           │
                    │  Chatbot Interface      │
                    └────────────┬────────────┘
                                 │
                           REST API Calls
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │      FASTAPI BACKEND    │
                    │                         │
                    │  API Endpoints          │
                    │  Eligibility Engine     │
                    │  Scheme Data Processing │
                    │  Business Logic         │
                    └────────────┬────────────┘
                                 │
                                 ▼
                    ┌─────────────────────────┐
                    │   SUPABASE POSTGRESQL   │
                    │                         │
                    │  Government Schemes    │
                    │  Structured Data        │
                    └─────────────────────────┘
```

### Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 15, React, TypeScript |
| Styling | Tailwind CSS |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Database Hosting | Supabase |
| API Communication | REST APIs, JSON |
| Deployment | Vercel, Render |
| Development Tools | Git, GitHub, VS Code |

---

## Eligibility Matching Workflow

CivicEase uses a rule-based eligibility matching approach to compare user-provided information with scheme requirements.

1. **User Input:** The user provides relevant personal or business details.
2. **Data Processing:** The backend receives and processes the submitted information.
3. **Rule Evaluation:** The eligibility engine evaluates the information against the scheme's defined criteria.
4. **Condition Matching:** Individual eligibility conditions are checked.
5. **Result Generation:** The system returns matching results and relevant explanations.
6. **User Guidance:** Users can explore scheme details and understand the next steps.

This approach makes eligibility decisions more structured and explainable than simply displaying a list of schemes.

---

## Backend API

The FastAPI backend exposes REST endpoints for scheme discovery and eligibility evaluation.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend health/root endpoint |
| GET | `/schemes` | Retrieve available schemes |
| GET | `/schemes/{scheme_id}` | Retrieve individual scheme details |
| POST | `/eligibility-check` | Evaluate eligibility using submitted details |
| GET | `/docs` | Interactive API documentation |

Interactive API documentation is available through FastAPI's Swagger UI.

---

## Getting Started

Follow these instructions to run CivicEase locally.

### Prerequisites

- Python 3.10+
- Node.js and npm
- Git
- A configured Supabase PostgreSQL database

### 1. Clone the Repository

```bash
git clone https://github.com/Gargi0620/CivicEase.git
cd CivicEase
```

### 2. Set Up the Backend

```bash
cd Backend

python -m venv .venv
```

Activate the virtual environment.

**Windows:**
```powershell
.venv\Scripts\activate
```

** macOS / Linux:**
```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the backend environment variables with your Supabase PostgreSQL connection details, using the variable names expected by the backend configuration.

Start the FastAPI server:

```bash
python -m uvicorn app.main:app --reload
```

Backend will be available at:

```text
http://127.0.0.1:8000
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

### 3. Set Up the Frontend

Open another terminal:

```bash
cd Frontend
npm install
```

Create a `.env.local` file inside the `Frontend` directory:

```env
NEXT_PUBLIC_API_URL=http://127.0.0.1:8000
```

Start the development server:

```bash
npm run dev
```

Frontend will be available at:

```text
http://localhost:3000
```

### 4. Run the Application

Ensure both the backend and frontend servers are running.

Open `http://localhost:3000` in your browser to explore CivicEase.

---

## ☁️ Deployment

CivicEase is deployed using separate frontend and backend hosting services.

| Component | Platform | Deployment |
|---|---|---|
| Frontend | Vercel | [Open CivicEase](https://civic-ease-eight.vercel.app) |
| Backend | Render | [Backend API](https://civicease-ndq0.onrender.com) |
| Database | Supabase | PostgreSQL |

The frontend communicates with the deployed backend through the `NEXT_PUBLIC_API_URL` environment variable.

---

## 🔐 Configuration & Security

- Environment variables are used for deployment-specific configuration.
- Database connection details should remain private.
- Sensitive credentials must never be committed to the repository.
- The frontend uses a configurable backend URL to support local development and deployment.

Never expose database passwords, API secrets, or private connection strings in public commits.

---

## 🛠️ Challenges & Engineering Considerations

Some of the key engineering areas involved in building CivicEase include:

- **Eligibility Logic:** Translating scheme-specific eligibility conditions into structured, evaluable rules.
- **Data Consistency:** Maintaining structured scheme information that can be accessed by different application modules.
- **Frontend–Backend Integration:** Connecting Next.js pages with FastAPI endpoints and handling API responses.
- **Database Integration:** Moving beyond a static prototype dataset to a centralized PostgreSQL database.
- **Multilingual Accessibility:** Supporting multiple languages across the user interface.
- **Deployment:** Configuring cross-origin communication and environment variables across separately hosted services.

---

## Future Scope

Potential areas for further development include:

- Expanding the scheme database with more verified government schemes.
- Improving eligibility matching for complex scheme-specific conditions.
- Adding more regional languages.
- Enhancing chatbot capabilities with more contextual scheme assistance.
- Adding document upload and automated document verification.
- Introducing application progress tracking and notifications.
- Improving accessibility for users with limited digital literacy.

---

## Contributors

CivicEase was developed collaboratively, with contributions across frontend development, backend engineering, database design, UI/UX, and integration.

The project involved:

- Frontend development and user experience design.
- Backend API development and business logic.
- Database design and scheme data management.
- Multilingual support and system integration.

---

## Project Status

**Actively developed.**

CivicEase has a deployed frontend, a deployed FastAPI backend, and a PostgreSQL-backed scheme catalogue. Further improvements to scheme coverage, eligibility logic, and user assistance are ongoing.

---

## Disclaimer

CivicEase is an informational and guidance platform. Eligibility results are based on the information and rules available within the system and should not be treated as official approval or confirmation of eligibility.

Users should always verify scheme conditions, application requirements, and deadlines through the relevant official government sources before applying.

---
