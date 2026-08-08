<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=timeGradient&height=250&section=header&text=DevPulse%20MVP&fontSize=60&animation=fadeIn" alt="DevPulse Header" width="100%">
</div>

<p align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" alt="divider" width="100%">
</p>

## 📖 Project Status

- **Version**: 1.0.0
- **Production Ready**: MVP Completed
- **Architecture**: Lightweight React + Node.js
- **Key Feature**: AI-Inspired Insight Engine
- **Artifacts**: Developer Health Scores & Actionable Narratives

---

## 📖 Project Overview

DevPulse is a focused full-stack MVP designed to help developers and engineering managers move beyond raw productivity metrics. While traditional dashboards present numbers (e.g., "Lead Time: 4.2 days"), DevPulse translates those numbers into clear understanding and actionable next steps through its **Insight Engine**.

By layering narrative insights over raw engineering data, DevPulse transforms metrics into a coaching tool rather than a grading system.

---

## 🎯 Problem Statement

Developers and managers already have access to metrics like lead time, cycle time, deployment frequency, bug rate, and PR throughput. The problem is that metrics alone do not explain **what is happening** or **what the user should do next**.

A dashboard showing a high bug rate is not helpful unless it also tells the user: *Is this a test gap? A deployment config issue? What should I change next sprint?* DevPulse solves this by turning each metric into a narrative that includes the signal, the likely root cause, and one concrete action.

---

## 🏗 Architecture & Insight Engine

<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=24&pause=1000&color=36BCF7&center=true&vCenter=true&width=600&lines=Frontend%3A+React+%2B+Vite;Backend%3A+Node.js+%2B+Express;Insight+Engine%3A+Rules-Based+Narratives" alt="Tech Stack Typist" />
</div>

The architecture is deliberately kept lightweight and explainable to prioritize product thinking over heavy infrastructure.

1. **Frontend (React + Vite)**: Renders the Individual Contributor (IC) and Manager views.
2. **Backend (Node.js + Express)**: Serves API endpoints and computes metrics on-the-fly.
3. **Data Layer (JSON)**: Static dataset mimicking a normalized schema (Dim_Developers, Fact_Jira_Issues, etc.) for O(1) portability without a database.
4. **Insight Engine**: Evaluates metrics against supporting data (e.g., review wait times, hotfix counts) to classify patterns like *Healthy Flow* or *Quality Watch*.

---

## 💻 Tech Stack

- **Frontend**: React.js, Vite, Vanilla CSS (CSS Variables for theming)
- **Backend**: Node.js, Express.js
- **Data**: Static JSON / In-Memory processing
- **Icons**: Lucide React
- **Persistence**: `localStorage` (for session states)

---

## 🚀 Quick Start

### Prerequisites
- Node.js (v18+ recommended)
- npm

### Local Deployment
Run the backend and frontend simultaneously in separate terminals:

```bash
# Terminal 1: Start the Backend
cd backend
npm install
npm run dev
# Running on http://localhost:3001

# Terminal 2: Start the Frontend
cd frontend
npm install
npm run dev
# Running on http://localhost:5173
```

---

## 📊 Core Metrics Tracked

| Metric | Simple Definition | Weight in Health Score |
|--------|-------------------|------------------------|
| **Bug Rate** | Escaped production bugs / issues completed | 30% |
| **Lead Time** | Avg time from PR opened to prod deploy | 25% |
| **Cycle Time** | Avg time from In Progress to Done | 25% |
| **Deploy Freq.** | Count of successful prod deployments | 10% |
| **PR Throughput**| Count of merged pull requests | 10% |

---

## 📂 Folder Structure

```text
dev-productivity-mvp/
├── ASSIGNMENT.md              # Source assignment requirements
├── README.md                  # This file
├── backend/                   # Node/Express API
│   ├── data/                  # Mock JSON data mimicking data warehouse
│   ├── routes/                # API endpoints
│   ├── utils/                 # Metrics calculators & Insight Engine
│   └── server.js              # Express entry point
└── frontend/                  # React/Vite Application
    ├── public/                # Static assets
    └── src/
        ├── components/        # Reusable UI (MetricCard, InsightPanel)
        ├── App.jsx            # Main Layout & Router
        └── index.css          # Design tokens & global styles
```

---

## 🔮 Future Improvements

- **Database Integration**: Swap static JSON for PostgreSQL to support live integrations with Jira and GitHub.
- **Relative Benchmarking**: Allow developers to compare their individual metrics against the broader team average anonymously.
- **Developer Journal**: Add a commenting feature so developers can annotate their monthly metrics with qualitative context.

<p align="center">
  <img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" alt="divider" width="100%">
</p>
