<div align="center">

# 🚀 Mahdi Hassan Noor Asif

### Software Engineer • Agentic AI & ML Researcher • 7 Research Publications • CTF Finalist

B.Sc. in Computer Science & Engineering, **American International University-Bangladesh (AIUB), Class of 2026**

<a href="https://mahdiasif.me/">
  <img src="https://img.shields.io/badge/Portfolio-mahdiasif.me-1F3123?style=for-the-badge&logo=googlechrome&logoColor=F0DFC1" alt="Portfolio" />
</a>
<a href="mailto:contact.mahdiasif@gmail.com">
  <img src="https://img.shields.io/badge/Email-Get_in_Touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
</a>
<a href="https://www.linkedin.com/in/mahdihassannoorasif/">
  <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
</a>
<a href="https://www.facebook.com/mahdihassan.noor/">
  <img src="https://img.shields.io/badge/Facebook-Follow-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook" />
</a>

</div>

---

## 💫 About Me

I'm a **Software Engineer and Applied AI Researcher** (B.Sc. in CSE from AIUB, 2026) specializing in **Agentic RAG state machines, multimodal intelligence, and secure full-stack architectures**. Alongside building production web applications, I conduct cybersecurity and applied machine learning research, with **7 peer-reviewed publications** across IEEE conferences, Springer proceedings, and journals.

- 🎓 **Education:** B.Sc. in Computer Science and Engineering, **American International University-Bangladesh (AIUB)** — graduated **2026**.
- 💻 **Role:** Part-time **Software Developer at NEDAAS Lab**, developing and maintaining the official lab website.
- 🧠 **AI & ML:** LangGraph, LangChain, Hybrid RAG (`SQL + LanceDB/pgvector`), Corrective RAG (CRAG), Self-RAG, QLoRA, OpenRouter, PyTorch, Whisper, FAISS, BM25, FlashRank Reranker.
- 🛠️ **Engineering:** TypeScript, Python, Next.js 15, React 19, Tailwind CSS v4, TanStack Query, FastAPI, Node.js, Bun, Express 5, Celery, PostgreSQL (RLS, pgvector), LanceDB, MongoDB, Redis (Upstash), Prisma, SQLAlchemy, Docker.
- 🔐 **Security:** Zero Trust Architecture, OWASP Top 10:2025 & LLM Top 10:2026, AES-256-GCM KMS, Argon2id, TOTP MFA, AST SQL sanitization, RBAC, JWT, Zod, CSP/CSRF, FHIR R4.
- 🚩 **CTF:** **4th place** in the AIUB Inter-University CTF 2026 preliminary round with **Team ChatGPT**, qualifying for the **Top-30 Grand Final**.
- 🎮 **Outside of work:** Agentic system design, CTFs, deep learning papers, and story-driven games.

---

## 💼 Professional Experience

**Software Engineer Intern — nextED Advisors**  
*June 2026 – September 2026*
- Worked under senior developers on backend tasks for the **NextED Customer Service Management System** and contributed ~20% of frontend implementation.
- Integrated an **AI chatbot system** into both the customer service system and the main homepage.
- Built type-safe REST APIs with **Node.js, Express.js, TypeScript, PostgreSQL, Prisma ORM, JWT, and Zod**, plus payment integrations, testing, and production deployment support.

**Software Developer (Part-time) — NEDAAS Lab**  
*November 2025 – Present*
- Developed and maintained the official **NEDAAS Lab website** across separated **React** frontend and **Node.js / Express.js** backend repositories.
- Built REST APIs with **MongoDB** data storage and **JWT-based authentication**, handling API integrations, deployment, debugging, and ongoing technical maintenance.

---

## 🚀 Featured Engineering Projects

| Project | What I Built | Tech Stack | Links |
| :--- | :--- | :--- | :--- |
| **📦 ZUVVO** | Enterprise multi-tenant AI warehouse & supply chain management SaaS deployed across Vercel and Render. Features PostgreSQL `FORCE ROW LEVEL SECURITY` isolation, per-tenant `AES-256-GCM` encrypted file storage (Cloudflare R2), industry-adaptive workspaces (RMG/Construction/Supermarket/Logistics), bilingual (`EN`/`বাংলা`) dashboard & PDF memo converter, mixed Bangla/English Excel AI mapping with safe rollback, 1024-dim `pgvector` Hybrid RAG assistant (SQL + Vector + TSVECTOR via OpenRouter/DeepSeek), Corporate Mode maker-checker approvals, and zero-data `/superadmin` 30-min support consent. | `Next.js 15` `TypeScript` `Tailwind CSS v4` `Three.js` `GSAP` `FastAPI` `Python` `PostgreSQL (RLS + pgvector)` `Redis` `Cloudflare R2` `OpenRouter` `Docker` | [🌐 Live](https://zevoo-amber.vercel.app) · [API](https://zuvvo-warehouse-supplychain.onrender.com/health) · [💻 Repository](https://github.com/MahdiHassanGo/ZUVVO-Warehouse-SupplyChain-) |
| **🏠 RentWise AI** | Full-stack rental property decision platform & Hybrid RAG advisor deployed on Vercel. Features an 8-node LangGraph Hybrid RAG pipeline pairing deterministic PostgreSQL hard-constraint filtering with LanceDB ranking (cutting constraint violations from **76.25% to 0%**, Recall@5: 1.0000, nDCG@5: 0.9563), field-level BDT/citation verifier with bounded repair, and OWASP Top 10:2025/LLM:2026 controls (`__Host-` cookies, CSRF, Argon2id, TOTP MFA, nonce CSP). Verified with Vitest (39/39) & Playwright/Axe WCAG 2.2 AA. | `Next.js 15` `TypeScript` `Express 5` `Bun` `Prisma` `PostgreSQL` `LanceDB` `Redis` `LangGraph` `Argon2id` `Vitest` `Playwright` | [🌐 Live](https://rentwiseai-frontend.vercel.app) · [API](https://rentwiseai-backend.vercel.app/api/v1/health/ready) · [💻 Repository](https://github.com/MahdiHassanGo/RentWise-AI) |
| **🚗 GariMarket AI** | Full-stack Bangladesh car search, cheapest-deal comparison, and grounded AI advisory platform deployed on Vercel. Features an 8-node LangGraph Hybrid RAG pipeline (LanceDB + live Tavily BD portal search across `bikroy.com`, `garirbazar.com`, `cars45.com.bd`, `bhalogari.com` with URL liveness filtering), Upper Price Comparison panel (cheapest match + 3–4 close-price alternative models), Facebook post text importer, field-level price/phone verifier, and per-request nonce CSP + CSRF security. | `Next.js 15` `TypeScript` `Tailwind CSS v4` `Express 5` `Bun` `LangGraph` `LanceDB` `Tavily` `OpenRouter` `Prisma` | [🌐 Live](https://garimarket-frontend.vercel.app) · [API](https://garimarket-backend.vercel.app/api/v1/health) · [💻 Repository](https://github.com/MahdiHassanGo/GariMarketAI) |
| **🏥 Synapse Clinical** | Multi-Model Agentic CRAG healthcare platform with dual LangGraph state machines (14-node Clinician graph & 10-node Patient graph), Corrective RAG (CRAG) chunk grading, Self-RAG citation critique, AST SQL guardrails, deterministic pharmacovigilance engine, and bilingual (EN/BN) patient triage. | `Python` `FastAPI` `LangGraph` `Next.js 15` `TypeScript` `FAISS` `BM25` `FlashRank` `Docker` | [💻 Repository](https://github.com/MahdiHassanGo/Synapse-Clinical-An-Agentic-CRAG) |
| **🎬 ClipForge** | Autonomous video clipping studio converting long VODs and streams into 9:16 vertical highlights. Features multimodal moment detection (Whisper, vocal burst contrast, gameplay motion, face-cam framing), live Twitch/YouTube chat velocity tracking (MPS & keyword density), and dual HLS manifest muxing. | `Next.js 15` `TypeScript` `Node.js` `Express.js` `PostgreSQL` `Prisma` `Whisper` `FFmpeg` | [🌐 Live](https://clipforge-app-production.up.railway.app) · [💻 Repository](https://github.com/MahdiHassanGo/ClipForge) |
| **🩺 Bangladesh Specialized Hospital AI** | Full-stack healthcare management portal with semantic doctor discovery powered by LangChain & PostgreSQL `pgvector`, Redis multi-turn session memory, 20-min appointment scheduling, tokenized bKash payment gateway, and automated digital PDF prescriptions. | `Next.js` `TypeScript` `Express.js` `PostgreSQL (pgvector)` `Prisma` `Redis` `LangChain` `bKash` | [🌐 Live](https://healthcare-frontend-production-3ce69b5c.up.railway.app) · [API](https://healthcare-backend-production-9c03f7c4.up.railway.app) · [💻 Repo](https://github.com/MahdiHassanGo/AI-Powered-Hospital-Management-System-) |
| **🎓 University Management System** | Full-stack academic management platform supporting students, faculty, and administrators with role-based dashboards, course enrollment, attendance, examinations, GPA/CGPA automation, and bKash tuition payment integration. | `Next.js` `TypeScript` `Node.js` `Express.js` `PostgreSQL` `Prisma` `RBAC` `Zod` | [🌐 Live](https://university-management-system-fronte-ten.vercel.app/) · [Frontend](https://github.com/MahdiHassanGo/University-management-System-Frontend-) · [Backend](https://github.com/MahdiHassanGo/University-Management-System) |
| **🧬 NEDAAS Lab Website** | Backend for the official research laboratory website, including secure REST APIs, JWT authentication, MongoDB document storage, and frontend integration. | `Node.js` `Express.js` `MongoDB` `JWT` `React.js` `Tailwind CSS` | [🌐 Live](https://www.nedaas.org) · [Frontend](https://github.com/MahdiHassanGo/NEDAAS-React) · [Backend](https://github.com/MahdiHassanGo/NEDAAS-backend) |


---

## 📚 Research Publications

**7 peer-reviewed publications (2025–2026)** across cybersecurity, machine learning, explainable AI, computer vision, and intelligent transportation:

1. **[A Prototype-Based Zero Trust Architecture for Secure Access Control in Enterprise Networks](https://doi.org/10.1007/978-3-032-14775-2_3)** (2026)  
   **First author** · *Springer, Lecture Notes in Networks and Systems, Vol. 1788 (ICDAI 2025)*, pp. 29–39.  
   Developed a modular Python Zero Trust prototype incorporating MFA, device compliance validation, RBAC, centralized policy enforcement, and audit logging.

2. **[Explainable Hour-Ahead Traffic-Volume Forecasting with Condition-Stratified Evaluation: An Interstate I-94 Case Study](https://doi.org/10.3389/ffutr.2026.1942649)** (2026)  
   *Frontiers in Future Transportation* · Explainable traffic forecasting, condition-stratified evaluation, and prediction intervals.

3. **[Interpretable Prediction of Urban Environmental Quality from Composite QoL Metrics Across World Cities](https://doi.org/10.1109/QPAIN69676.2026.11546444)** (2026)  
   *IEEE QPAIN* · Interpretable machine learning for environmental-quality prediction using quality-of-life indicators.

4. **[COT-Net: Ordinal Smartphone Addiction Severity Prediction Under Population Shift](https://doi.org/10.1109/QPAIN69676.2026.11545724)** (2026)  
   *IEEE QPAIN* · Ordinal severity classification under changes in population distribution.

5. **[DenseNet121-Enabled Automated Pavement Distress Detection](https://doi.org/10.1016/j.trpro.2026.04.060)** (2026)  
   *Transportation Research Procedia* · Comparison of CNN architectures for pavement-distress classification.

6. **[Geospatial Hotspot Analysis and Ensemble Learning for Accident Severity Prediction](https://doi.org/10.1109/ICCIT68739.2025.11491654)** (2025)  
   *IEEE ICCIT* · Geospatial hotspot analysis and ensemble learning for road-accident severity prediction.

7. **[Biometric Voting Solution Using Face Recognition and Embedded Systems](https://doi.org/10.9734/jerr/2025/v27i71580)** (2025)  
   *Journal of Engineering Research and Reports* · Face-recognition-based voter authentication on embedded hardware.

---

## 💻 Tech Stack

### 🗣️ Languages

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-323330?style=for-the-badge&logo=javascript&logoColor=F7DF1E)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

### 🧠 Agentic AI, ML & Vector Search

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

`Corrective RAG (CRAG)` · `Self-RAG` · `QLoRA` · `OpenRouter` · `LanceDB` · `FAISS` · `BM25` · `FlashRank Reranker` · `pgvector` · `BGE-M3` · `Whisper` · `FFmpeg`

### 🎨 Frontend

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)

### ⚙️ Backend, Databases & Security

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-404D59?style=for-the-badge&logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)

`Zero Trust` · `PostgreSQL RLS` · `OWASP Top 10:2025 / LLM:2026` · `AES-256-GCM` · `Argon2id` · `TOTP MFA` · `AST SQL Sanitization` · `SQLAlchemy` · `Celery` · `RBAC` · `Zod` · `Cloudflare R2` · `SSE` · `WebSockets` · `FHIR R4` · `bKash Tokenized Gateway`

### 🛠️ Developer Tools & DevOps

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)

---

## 🏆 Highlights & Activities

- 🏅 **4th place**, AIUB Inter-University CTF 2026 preliminary round (**Team ChatGPT**); qualified for the **Top-30 Grand Final**.
- 🛡️ Completed all **24 challenges** in TryHackMe's **Advent of Cyber 2025**.
- 🎤 Presented research at **IEEE ICCIT 2025** and **IEEE QPAIN 2026**; received a presentation certificate at **IEEE SPICSCON 2026**.
- 📄 Received two Certificates of Recognition at the **11th International Integrative Research Conference (BARD)** and attended the **KFUPM Smart Mobility Conference** and **British Council GenAI Ethics Workshop**.
- 📜 **Cisco IT Essentials** — Cisco Networking Academy (2022).

---

## 📊 GitHub Statistics

<div align="center">

  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=MahdiHassanGo&theme=radical" alt="GitHub profile activity summary" width="100%" />

  <img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=MahdiHassanGo&theme=radical" alt="GitHub statistics" width="49%" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=MahdiHassanGo&theme=radical" alt="Most-used repository languages" width="49%" />

</div>

---

## ✍️ Random Dev Quote

<div align="center">
  <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=radical" alt="Random developer quote" width="100%" />
</div>
