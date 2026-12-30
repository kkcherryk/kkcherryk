<p align="center">
  <img src="assets/banner.svg" alt="K Karthik: AI and Data Science, multi-agent systems, machine learning, data analytics, full-stack" width="100%">
</p>

<p align="center">
  <a href="https://kkarthik-portfolio.web.app"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=flat-square&logo=firebase&logoColor=22D3EE" alt="Portfolio"></a>
  <a href="https://www.linkedin.com/in/k-karthik-a364b5324/"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0iIzIyRDNFRSIgZD0iTTIwLjQ0NyAyMC40NTJoLTMuNTU0di01LjU2OWMwLTEuMzI4LS4wMjctMy4wMzctMS44NTItMy4wMzctMS44NTMgMC0yLjEzNiAxLjQ0NS0yLjEzNiAyLjkzOXY1LjY2N0g5LjM1MVY5aDMuNDE0djEuNTYxaC4wNDZjLjQ3Ny0uOSAxLjYzNy0xLjg1IDMuMzctMS44NSAzLjYwMSAwIDQuMjY3IDIuMzcgNC4yNjcgNS40NTV2Ni4yODZ6TTUuMzM3IDcuNDMzYy0xLjE0NCAwLTIuMDYzLS45MjYtMi4wNjMtMi4wNjUgMC0xLjEzOC45Mi0yLjA2MyAyLjA2My0yLjA2MyAxLjE0IDAgMi4wNjQuOTI1IDIuMDY0IDIuMDYzIDAgMS4xMzktLjkyNSAyLjA2NS0yLjA2NCAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B" alt="LinkedIn"></a>
  <a href="mailto:kommalakaluvakarthik@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=flat-square&logo=gmail&logoColor=22D3EE" alt="Email"></a>
</p>

## About

I'm a final-year **Artificial Intelligence & Data Science** student at **CMR Institute of Technology, Bengaluru**, looking for software engineering, AI/ML and data roles.

I like taking a problem all the way to a working product: cleaning the data, choosing and testing the model, building the API, and designing the interface people actually use. My recent work covers **multi-agent systems**, **applied machine learning**, **data analytics** and **full-stack apps**. I try to be honest about results: held-out evaluation, documented limitations, and tests in CI.

- **Now:** building on my multi-agent food redistribution system and a temporal memory layer for AI agents
- **Interested in:** agentic AI, ML engineering, data analytics and data science, and backend systems
- **Open to:** internships and full-time roles in software engineering, AI/ML and data, from 2027

## Featured projects

### 🍱 [Multi-Agent Food Redistribution System](https://github.com/kkcherryk/multi-agent-redistribution-system)
Gets surplus restaurant food to NGOs before it expires. Software agents negotiate who should collect each donation, and every handover is tracked from kitchen to recipient.
- Five FastAPI services: three role-based portals and a core data service that enforces data ownership
- Logistics and backup agents with **Contract-Net negotiation**, trust scores and a missed-pickup risk model
- A discrete-event **simulator** and a **reinforcement-learning** dispatcher (REINFORCE) trained in it. In the default simulated city, the agents saved about 94% of food versus about 76% for random or nearest-NGO matching *(simulation results, not real-world figures)*
- Repository owner and lead developer in a team of four: I built phases 1 to 10 (architecture, portals, agents, simulator, RL dispatch, hardening). Tested with pytest on SQLite and PostgreSQL in GitHub Actions

`Python` `FastAPI` `SQLAlchemy` `PostgreSQL` `LangGraph` `RAG` `Reinforcement learning` `JavaScript`

### 📄 [Profiloe: explainable resume–job matching](https://github.com/kkcherryk/Campuspe_AIML) · [Live demo](https://profiloe.web.app)
Scores how well a resume fits a job description (0 to 100), and shows the requirement-by-requirement evidence behind the score.
- Evidence ledger that separates "not mentioned" from "doesn't meet the requirement", 34 engineered features, and a calibrated Logistic Regression with exact Shapley explanations
- Evaluated on **unseen job descriptions**: 0.474 macro-F1 versus 0.379 for keyword matching, with the weak spots documented (label noise, cross-dataset drift)
- FastAPI + ONNX Runtime backend in Docker on Render, Firebase-hosted UI, PDF reports and behaviour tests

`Python` `scikit-learn` `Sentence Transformers` `ONNX` `FastAPI` `Docker`

### 🧠 [MultiMemory: conflict-aware memory for AI agents](https://github.com/kkcherryk/MultiMemory)
A temporal memory system that decides whether new information should replace, refine, merge with, or be flagged against what an agent already knows, and explains each decision.
- FastAPI + PostgreSQL/pgvector backend with 12 Alembic migrations, a Next.js dashboard, an **MCP server**, a Python SDK and signed webhooks
- Evaluation harness against naive and date-aware RAG baselines: on a 20-scenario dev set it answered 32/32 questions correctly (naive RAG 21/32)
- Built for the SpectoV National Hackathon (SNH'26), with CI, Docker and a deploy pipeline

`Python` `FastAPI` `PostgreSQL` `pgvector` `Next.js` `TypeScript` `MCP` `Docker`

### 🌙 [Zippto Night Owl: do late-night orders make money?](https://github.com/kkcherryk/zippto-night-owl) · [Live dashboard](https://zippto-night-owl-kk.streamlit.app/dashboard)
An end-to-end analytics case: from raw CSVs to a CFO recommendation for a quick-commerce company.
- SQL pipeline in DuckDB (staging → marts → 12 business questions) with data-quality checks
- Unit economics, an A/B test readout on 42,000 customers (Welch, bootstrap, CUPED, novelty check) and a backtested 4-week forecast
- Nine-page Streamlit dashboard with a scenario simulator and a guarded text-to-SQL assistant

`SQL` `DuckDB` `pandas` `statsmodels` `Streamlit` `Plotly` `A/B testing`

### 🏥 [MedIntel AI: hospital business intelligence](https://github.com/kkcherryk/MedIntel-AI) · [Live app](https://medintel-ai-app.web.app/welcome)
A multi-hospital analytics platform for beds, blood, medicine, revenue and compliance, with forecasts and an AI copilot.
- Prophet blood-demand and ARIMA medicine-demand forecasts, Isolation Forest anomaly detection, and a hospital health score
- FastAPI backend with JWT auth, role-based access for five staff roles and per-hospital data isolation, and a React + Tailwind + Recharts frontend
- Copilot with a rule-based fast path and Groq function-calling over the hospital's own data

`React` `FastAPI` `Prophet` `ARIMA` `scikit-learn` `SQLAlchemy` `Tailwind`

<sub>More: [On-Ground.ai](https://github.com/kkcherryk/On-Ground.ai) (React + TypeScript call-centre workspace) · [Portfolio site](https://github.com/kkcherryk/portfolio) (React, WebGL effects)</sub>

## Tech stack

| Area | Tools |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=22D3EE) ![SQL](https://img.shields.io/badge/SQL-0D1117?style=flat-square&logo=postgresql&logoColor=22D3EE) ![JavaScript](https://img.shields.io/badge/JavaScript-0D1117?style=flat-square&logo=javascript&logoColor=22D3EE) ![TypeScript](https://img.shields.io/badge/TypeScript-0D1117?style=flat-square&logo=typescript&logoColor=22D3EE) ![C++](https://img.shields.io/badge/C++-0D1117?style=flat-square&logo=cplusplus&logoColor=22D3EE) |
| **AI / ML** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-0D1117?style=flat-square&logo=scikitlearn&logoColor=22D3EE) ![PyTorch](https://img.shields.io/badge/PyTorch-0D1117?style=flat-square&logo=pytorch&logoColor=22D3EE) ![Hugging Face](https://img.shields.io/badge/Sentence_Transformers-0D1117?style=flat-square&logo=huggingface&logoColor=22D3EE) ![ONNX](https://img.shields.io/badge/ONNX-0D1117?style=flat-square&logo=onnx&logoColor=22D3EE) ![LangGraph](https://img.shields.io/badge/LangGraph-0D1117?style=flat-square&logo=langchain&logoColor=22D3EE) |
| **Data** | ![pandas](https://img.shields.io/badge/pandas-0D1117?style=flat-square&logo=pandas&logoColor=22D3EE) ![DuckDB](https://img.shields.io/badge/DuckDB-0D1117?style=flat-square&logo=duckdb&logoColor=22D3EE) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-0D1117?style=flat-square&logo=postgresql&logoColor=22D3EE) ![Power BI](https://img.shields.io/badge/Power_BI-0D1117?style=flat-square) ![Jupyter](https://img.shields.io/badge/Jupyter-0D1117?style=flat-square&logo=jupyter&logoColor=22D3EE) |
| **Backend** | ![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=flat-square&logo=fastapi&logoColor=22D3EE) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-0D1117?style=flat-square&logo=sqlalchemy&logoColor=22D3EE) ![Streamlit](https://img.shields.io/badge/Streamlit-0D1117?style=flat-square&logo=streamlit&logoColor=22D3EE) |
| **Frontend** | ![React](https://img.shields.io/badge/React-0D1117?style=flat-square&logo=react&logoColor=22D3EE) ![Next.js](https://img.shields.io/badge/Next.js-0D1117?style=flat-square&logo=nextdotjs&logoColor=22D3EE) ![Vite](https://img.shields.io/badge/Vite-0D1117?style=flat-square&logo=vite&logoColor=22D3EE) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-0D1117?style=flat-square&logo=tailwindcss&logoColor=22D3EE) |
| **DevOps** | ![Docker](https://img.shields.io/badge/Docker-0D1117?style=flat-square&logo=docker&logoColor=22D3EE) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0D1117?style=flat-square&logo=githubactions&logoColor=22D3EE) ![Firebase](https://img.shields.io/badge/Firebase-0D1117?style=flat-square&logo=firebase&logoColor=22D3EE) ![Render](https://img.shields.io/badge/Render-0D1117?style=flat-square&logo=render&logoColor=22D3EE) |

**Methods I've applied in projects:** multi-agent coordination (Contract-Net), reinforcement learning (policy gradient), RAG and LLM function calling, time-series forecasting (Prophet, ARIMA, ETS), anomaly detection, A/B testing and causal checks (CUPED, instrumental variables), model calibration and explainability (Shapley values).

**Data analytics in practice:** SQL pipelines (staging → marts), data-quality checks, unit economics, KPI dashboards in Streamlit and Recharts, and business write-ups for decision makers (see Zippto Night Owl and MedIntel AI).

**Also familiar with:** Java (basic), Excel, Tableau, MongoDB.

## Research experience

**CSIR Fourth Paradigm Institute (4PI)** · Machine Learning Developer (Research), 3 months
- Implemented Vision Transformer (ViT) models with TIMM and used attention maps to explain predictions
- Processed 1,000+ DICOM MRI slices with pydicom for metadata extraction and visualisation
- Analysed the RSNA 2024 Lumbar Spine MRI dataset across 25 clinical labels, including its class imbalance

## How I work

- **Evidence over claims:** every project reports held-out or backtested results and states where it falls short
- **Tested and reproducible:** pytest suites and GitHub Actions CI in most projects, seeded pipelines and one-command setup
- **Shipped, not just notebooks:** live deployments on Firebase, Render and Streamlit Cloud

---

<p align="center">
  <sub>Open to internships and full-time roles in software engineering, AI/ML and data · Bengaluru, India · <a href="mailto:kommalakaluvakarthik@gmail.com">kommalakaluvakarthik@gmail.com</a></sub>
</p>
