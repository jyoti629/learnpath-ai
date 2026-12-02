<div align="center">

# 🚀 LearnPath AI

**Your Intelligent, Personalized Learning Roadmap & AI Study Companion**

[![Next.js](https://img.shields.io/badge/Frontend-Next.js%20%7C%20TypeScript-000000?style=for-the-badge&logo=next.js&logoColor=white)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Python](https://img.shields.io/badge/Backend-Python%20REST%20API-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![SQLAlchemy](https://img.shields.io/badge/ORM-SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)](https://www.sqlalchemy.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

[Features](#-key-features) • [Architecture](#-system-architecture) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [API Reference](#-api-reference)

</div>

---

## 🌟 Overview

**LearnPath AI** bridges the gap between static online course catalogs and truly adaptive education. By combining learner profiling, intelligent course ranking, explainable AI recommendations, and a contextual study assistant, it transforms scattered learning resources into a structured, goal-oriented curriculum.

---

## ✨ Key Features

| Feature | Description | Core Modules |
| :--- | :--- | :--- |
| 🗺️ **Dynamic Learning Roadmaps** | Generates step-by-step, personalized learning paths tailored to your current skill level and target goals. | `path_builder.py`, `profiler.py` |
| 🎯 **Explainable AI Recommendations** | Ranks courses from the catalog and generates clear, human-readable explanations for *why* each course fits your profile. | `recommender.py`, `explainer.py`, `courses.py` |
| 💬 **Interactive AI Study Assistant** | Built-in conversational tutor offering real-time guidance, concept explanations, and study support. | `chat.py`, `ai_assist.py`, `llm_client.py` |
| 📊 **Visual Progress Analytics** | Tracks skill mastery and completion metrics with interactive progress rings and dynamic skill bars. | `ProgressRing.tsx`, `SkillBars.tsx`, `dashboard.py` |
| 👤 **Adaptive Learner Profiles** | Maintains persistent user skill profiles, interests, and learning milestones across sessions. | `ProfileContext.tsx`, `profile.py` |

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    subgraph Frontend ["🖥️ Frontend (Next.js + TypeScript)"]
        UI["Pages: Home | Roadmap | Dashboard"]
        Comp["UI Components: CourseCard, SkillBars, ProgressRing, ChatBubble"]
        State["ProfileContext & Typed API Client"]
        UI --> Comp
        UI <--> State
    end

    subgraph Backend ["⚙️ Backend (Python REST API)"]
        Routers["API Routers (/profile, /path, /recommendations, /dashboard, /chat)"]
        Services["Business Logic & SQLAlchemy ORM"]
        subgraph AIEngine ["🧠 Modular AI Engine"]
            Profiler["Profiler"]
            Recommender["Recommender & Explainer"]
            PathBuilder["Path Builder"]
            LLM["LLM Client"]
        end
        Routers <--> Services
        Services <--> AIEngine
    end

    State <-->|REST / JSON| Routers
