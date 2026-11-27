# BearingGuard AI – Intelligent Bearing Health Monitoring System

An AI-powered industrial monitoring application designed to analyze bearing vibration data, identify abnormal behavior, and monitor machine health.

#### Live Demo: https://bearingguardai.vercel.app/

## Overview

BearingGuard AI helps identify potential bearing failures by analyzing vibration signals and extracting important features. It uses anomaly detection techniques and an AI-powered chat assistant to provide insights into bearing health.

The system uses the NASA IMS Bearing Dataset for vibration analysis.

## Key Features

- **Vibration Analysis:** Analyzes bearing vibration data.
- **Anomaly Detection:** Identifies unusual patterns and possible bearing faults.
- **Feature Extraction:** Uses RMS, Kurtosis and BPFO energy.
- **Health Monitoring Dashboard:** Displays bearing condition and trends.
- **AI Chat Assistant:** Allows users to ask questions about bearing health.
- **Database Integration:** Stores readings using Supabase.
- **Backend API:** Provides monitoring and analysis through FastAPI.

## Technologies Used

| Component | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Styling | Tailwind CSS |
| Charts | Recharts |
| Backend | Python, FastAPI |
| Database | Supabase |
| AI Integration | Groq API |
| Dataset | NASA IMS Bearing Dataset |

## System Architecture

1. Vibration data is collected from the bearing dataset.
2. Python scripts extract important vibration features.
3. Anomaly detection identifies abnormal behavior.
4. Processed readings are stored in Supabase.
5. FastAPI provides data and monitoring endpoints.
6. The React dashboard displays the results.
7. The AI assistant answers questions using backend tools.

## Project Structure

```text
BearingGuardAI/
│
├── backend/
│   ├── explore_data.py
│   ├── detect_anomalies.py
│   ├── push_to_supabase.py
│   ├── main.py
│   ├── agent.py
│   └── db_tools.py
│
├── frontend/
│
├── package.json
├── package-lock.json
├── render.yaml
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/KhushiCharde/BearingGuardAI.git
cd BearingGuardAI
```

### 2. Backend Setup

```bash
cd backend
python -m venv venv
```

Activate the environment on Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the environment variables in `backend/.env`:

```env
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_supabase_service_key
GROQ_API_KEY=your_groq_api_key
```

Run the backend:

```bash
python main.py
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

## Applications

- Predictive maintenance in industries.
- Industrial equipment health monitoring.
- Early identification of bearing faults.
- Reducing unexpected machine downtime.

## Future Improvements

- Real-time vibration sensor integration.
- Improved fault classification.
- Predictive remaining useful life estimation.
- Advanced monitoring and visualization.
- Automated maintenance alerts.

## Acknowledgement

The initial project implementation was based on the BearingGuardAI project by Medha-0805, with permission from the original author. This repository is maintained and further developed by KhushiCharde.

Original project: https://github.com/Medha-0805/Bearingguardai_

Further modifications and contributions will be documented as development progresses.

---

**Developer:** Khushi Charde

**GitHub:** https://github.com/KhushiCharde
