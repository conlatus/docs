# Conlatus

> **AI-powered screening interviews, without the wasted hours.**

---

## 📑 Abstract

Screening eats up recruiter time, and the reality is that most screens never convert into hires. **Conlatus** introduces AI screening *before* the human interview.

* **Configure once:** Interview at scale.
* **Immersive experience:** Camera + mic conversational AI interview.
* **Actionable insights:** Structured reports yielding a hire/no-hire recommendation with detailed reasoning.
* **The Bottom Line:** Humans only meet pre-qualified candidates.

---

## ⚠️ The Problem

Recruiters aren't short on candidates; they're short on time. A staggering **78% of screening time** is spent on candidates who never advance.

| Metric | Industry Average | Impact |
| --- | --- | --- |
| **23h** | Time spent screening per open role | Massive resource drain before the real interviews even begin. |
| **3 / 100** | Applicants reaching an interview | 97% of top-of-funnel work yields no return. |
| **44d** | Time-to-hire | Slow processes lose top talent to competitors. |
| **180** | Applications needed per hire | High volume creates an unmanageable noise-to-signal ratio. |

*Source: SHRM 2025 Talent Acquisition Benchmarking Report · US employer hiring benchmarks, 2024*

---

## 💡 Our Solution

Conlatus acts as the intelligent AI layer sitting between "applied" and "interview."

1. **Role-Specific AI Interview:** Built once, deployed and reused at scale.
2. **Live Conversational Interface:** Camera and mic enabled, running seamlessly in-browser.
3. **Auto-Scored Structured Reports:** Instant delivery of candidate evaluation complete with logical reasoning.
4. **Signal Over Noise:** Recruiters skip the unqualified applicants and focus entirely on top-tier talent.

---

## 🎯 Target Audience

* **Startups & SMEs**
* *The Pain Point:* Lean recruiting teams managing high-volume early-career and entry-level hiring.


* **Staffing Agencies**
* *The Pain Point:* Screening candidates at scale across multiple clients and roles simultaneously.


* **Campus Placement Drives**
* *The Pain Point:* Needing consistent, standardized evaluation across massive batches of candidates.



**In short: Anyone drowning in applicants and starving for time.**

---

## ⚙️ How It Works

*From generation to evaluation in one seamless flow.*

1. **Setup:** HR configures the role and grading rubric within the admin panel.
2. **Distribution:** A unique, secure interview link is generated for each candidate.
3. **Execution:** The AI leads a live, conversational interview inside a secured browser session.
4. **Delivery:** An auto-scored, comprehensive report is delivered straight to the HR dashboard.

---

## 🏗️ Tech Stack & Architecture

### System Flow

**Candidate** ➔ **Client** *(Safe Exam Browser)* ➔ **Integrity Shield** ➔ **App Layer** *(Conlatus Engine)* ➔ **AI Brain** ➔ **Output** *(HR Dashboard)*

### Core Technologies

| Component | Technology / Framework | Function |
| --- | --- | --- |
| **Frontend** | Next.js + React DOM | Provides the responsive, intuitive candidate and admin UI. |
| **Backend** | Python (FastAPI) | Handles high-speed API requests, business logic, and routing. |
| **AI Interviewer** | Groq API · Llama 70B | Powers the low-latency, conversational AI reasoning engine. |
| **Integrity Layer** | Safe Exam Browser (SEB) | Wrapped session with session-token paired browser + companion checks. Ensures no overlays, no shortcuts, and no faked competence. |

---

## 🚀 Development Phases

*Where we are, and where we're headed.*

* **Phase 01 · NOW:** Research & Planning
* **Phase 02:** Core MVP Development
* **Phase 03:** Integrity Layer (SEB + Companion App Integration)
* **Phase 04:** Cheat & Behavior Detection Systems
* **Phase 05:** Advanced Reporting Engine
* **Phase 06:** Live Testing & Pilot Programs

---

## 📈 Scale

*Transitioning from a standalone tool to an enterprise platform.*

* **Multi-tenant SaaS:** One platform supporting many organizations, each with fully isolated roles, rubrics, and reports.
* **New Industries:** Expanding beyond tech to support sales, customer support, and operational roles with tailored grading rubrics.
* **ATS Integrations:** Reports will plug directly into existing hiring workflows and Applicant Tracking Systems.
* **Tiered Pricing:** Flexible per-seat or per-interview plans designed for both boutique agencies and large enterprises.

---

## 🔮 Future & Closing

**Upcoming Features:**

* **Multi-Round AI Interviews:** Progression from technical screening ➔ behavioral assessment ➔ culture-fit evaluation.
* **Multilingual Support:** Breaking down geographical and language barriers in the screening process.
* **HR Analytics Dashboard:** Tracking hiring trends, drop-off rates, and candidate quality over time.
* **Deeper Integrations:** Native hooks into enterprise ATS and LMS platforms.

> *"Conlatus doesn't replace recruiters — it gives them their time back."*

**Thank You.**
