# Hi there, I'm Scarred-Zero 👋

### 📐 About Me
Analytical Hybrid Software Engineer specializing in **IT/OT convergence**, transactional backend systems, and industrial automation. Accomplished in building real-time telemetry pipelines, idempotent financial services, responsive web dashboards, and IoT architectures using **Python**, **FastAPI**, **PostgreSQL**, **Next.js**, and **embedded C**. Proven track record of architecting reliable distributed systems while ensuring deterministic control over field hardware and mission-critical data flows.

---

### 🚀 Featured Projects

#### 💱 Real-Time FX & Cross-Border Quote Engine
*Backend Engineer*
-   **Precision & Rate Locking:** Built a modular **FastAPI** backend for real-time FX quoting, 60-second TTL rate locks, and exact `Decimal` (`ROUND_HALF_UP`) spread/fee calculations across `NGN`, `USD`, `GBP`, and `EUR`, returning `410 Gone` on expired quotes and `409 Conflict` on re-used quotes.
-   **Idempotency & Testing:** Enforced single-execution guarantees under `Idempotency-Key` replay with separated quote/transfer ORM models, **Pydantic v2** schemas, **Docker**, and async `pytest` coverage.

#### 💳 Double-Entry Ledger & Payment Webhook Service
*Backend Engineer*
-   **Concurrency & Money Safety:** Engineered a financial ledger and webhook ingestion service with **FastAPI**, **Async SQLAlchemy 2.0**, **PostgreSQL**, and **Redis**, combining Redis `NX` distributed locks, sorted `SELECT ... FOR UPDATE` row locking, and `Idempotency-Key` response caching (`422` on payload mismatch).
-   **Auditability & Webhooks:** Structured atomic debit/credit ledger entries, transaction records, and webhook persistence models with cryptographic signature verification.

#### 💧 H2Ops — Greentech Water Treatment Monitoring System
*Full-Stack IoT Developer*
-   **Infrastructure:** Deployed a multi-tenant industrial IoT platform within a unified Docker Compose microservices architecture, achieving sub-200ms edge-to-client telemetry streaming latency using **FastAPI**, an **MQTT** broker, and a **Next.js** frontend.
-   **Data Pipeline:** Enabled reliable remote monitoring and closed-loop PID chemical dosing visualization by structuring a **PostgreSQL** time-series database to handle high-frequency sensor ingestion via **WebSockets**.

#### 🔌 Modbus RTU to MQTT Industrial Gateway
*Embedded C Developer*
-   **Protocol Bridging:** Architected a POSIX-threaded gateway in **C** (`C99`/`C11`) designed to bridge physical field environments with cloud infrastructure by interfacing RS-485 Modbus RTU sensors with modern MQTT IoT platforms.
-   **Latency Optimization:** Implemented efficient packet parsing that cut operational data latency by 40% compared to a naive polling baseline while unlocking remote monitoring for legacy hardware nodes.

#### 📊 SCADA Data Acquisition & Logging System
*Python Developer*
-   **Industrial Ingestion:** Logged over 5,000 real-time data points per minute with zero data loss by designing containerized **Python** middleware that polls Allen-Bradley PLCs over **EtherNet/IP** using `Pycomm3`.
-   **Storage Optimization:** Engineered **PostgreSQL** bulk-insert pipelines and connection pooling to minimize system overhead, automating operational reporting for rapid bottleneck detection.

#### 🌡️ PID Temperature Controller Loop
*Embedded Software Engineer*
-   **Control & Stability:** Developed a discrete-time, closed-loop PID temperature control algorithm with integral anti-windup in **C** for a simulated thermal chamber, achieving a verified steady-state error under $\pm 0.5^{\circ}\text{C}$ across step-response validation.

#### 🏠 Neek-Estate_Ltd — Real Estate Platform
*Full-Stack Developer*
-   **Full-Stack Architecture:** Built a property management web platform handling 500+ active listings with sub-second database query resolution using **Python(FastApi)** and **Next.js**.

#### 🚚 FastParlco Logistics & Telemetry Dashboard
*Frontend Developer*
-   **State & Rendering:** Engineered a responsive, multi-page admin dashboard utilizing **React**, **Vite**, **Zustand**, and **Tailwind CSS**.
-   **Performance:** Rendered up to 1,000 concurrent active tracking nodes with zero UI blocking, ensuring secure, real-time asset tracking.

---

### 📊 GitHub Analytics
<p align="left">
  <img src="https://github-readme-stats.vercel.app/api?username=Scarred-Zero&show_icons=true&theme=dark" alt="Scarred-Zero's GitHub Stats" height="180" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Scarred-Zero&layout=compact&theme=dark" alt="Scarred-Zero's Top Languages" height="180" />
</p>

---

### 🛠️ Tech Stack & Capabilities

#### 💻 Core Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat&logo=dart&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)

#### 🌐 Web & Backend Frameworks
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![React 19](https://img.shields.io/badge/React%2019-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js 16](https://img.shields.io/badge/Next.js%2016-000000?style=flat&logo=nextdotjs&logoColor=white)
![NodeJS](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=flat&logo=express&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat&logo=django&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![TailwindCSS v4](https://img.shields.io/badge/TailwindCSS%20v4-06B6D4?style=flat&logo=tailwindcss&logoColor=white)
-   **Backend & Validation:** Async SQLAlchemy 2.0 | Pydantic v2 | pytest

#### 🏭 Industrial Automation & IoT
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=mqtt&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=flat&logo=socketdotio&logoColor=white)
-   **Hardware Control:** Ladder Logic | Modbus RTU | EtherNet/IP | RS-485
-   **Systems:** Embedded Architecture | Real-Time Hardware Telemetry | Discrete-time PID Loops

#### 🗄️ Data & Databases
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat&logo=supabase&logoColor=white)
-   **Extensions & ORMs:** TimescaleDB | PostGIS | SQLAlchemy 2.0 Async

#### ⚙️ Infrastructure & Tools
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=flat&logo=jira&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonaws&logoColor=white)
-   **Systems Engineering:** Docker Compose | POSIX Threads | Linux System Administration

#### 🧠 AI Interfacing & Tooling
![ChatGPT](https://img.shields.io/badge/ChatGPT-74AA9C?style=flat&logo=openai&logoColor=white)
![Zapier](https://img.shields.io/badge/Zapier-FF4A00?style=flat&logo=zapier&logoColor=white)
-   **LLMs & Assistive AI:** Claude | Gemini | Codex | Copilot | Vercel AI
-   **Methodology:** Prompt Engineering | AI Workflow Integration | Algorithmic Automation | Custom Scripting

---

### 📬 Connect with Me
Feel free to reach out if you want to collaborate on open-source initiatives, fintech/backend systems, full-stack IT/OT projects, or automation systems!

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/chibuzor-kanu-88719a291/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](mailto:kanuchibuzor47@gmail.com)
[![Portfolio](https://img.shields.io/badge/Portfolio-000000?style=flat&logo=vercel&logoColor=white)](https://xerodev.vercel.app/)

---
*“Automating systems from low-level industrial buses to high-level cloud applications.”*
