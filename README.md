<div align="center">

# Anshuman Singh

**Computer Science / Data Student at Assam University, Silchar**

Self-Hosted Full-Stack Engineering · Data Analysis & Statistics · Security-Minded Systems

[![GitHub](https://img.shields.io/badge/GitHub-@asingh1905-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/asingh1905)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-asingh1905-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/asingh1905/)
[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)](https://redis.io/)

</div>

---

> **Concept:** I build and self-host real web apps, data dashboards, and small Python utilities end-to-end — from database schema and security hardening to Linux deployment, reverse proxies, automated tests, and honest documentation with zero exaggerated claims.

## Featured Projects at a Glance

| Project | Concept | Live | Stack |
| :--- | :--- | :---: | :--- |
| **[Clique](https://github.com/asingh1905/clique-app)** | Self-hosted student social network (hangouts, real-time chat, anonymous confessions, moderation) | **[Live](https://cliqueonline.duckdns.org)** | `Next.js` `FastAPI` `PostgreSQL 16` `Redis 7` `WebSockets` |
| **[ArtCraft on BrownWorld](https://github.com/asingh1905/brownworld-artcraft)** | Self-hosted launcher for official open-source ArtCraft web apps with visitor-owned Google Drive storage | **[Live](https://brownworld-artcraft.duckdns.org/)** | `JavaScript` `Node.js` `Google Drive API` `Nginx` |
| **[The Brown SMP Website](https://github.com/asingh1905/brown-smp-website)** | Community hub for a Java + Bedrock Minecraft server — live players board, whitelist flow, rules & REST API | **[Live](https://brownsmp.duckdns.org/)** | `JavaScript` `Node.js` `SSR` `REST API` |
| **[Wind Energy Feasibility Dashboard](https://github.com/asingh1905/Wind-Energy-Feasibility-Dashboard-)** | Wind-resource screening & SARIMA forecasting over 521,057 daily NASA POWER rows (127 Indian locations) | **[Live](https://windenergy.streamlit.app/)** | `Python` `pandas` `Plotly` `Streamlit` `statsmodels` |
| **[Local Password Vault](https://github.com/asingh1905/Password_Manager)** | Offline encrypted desktop password manager rebuilt from a plaintext CSV prototype | — | `Python` `Tkinter` `PBKDF2` `Fernet` `pytest` |
| **[AUS Wi-Fi AutoLogin](https://github.com/asingh1905/aus-wifi-autologin)** | Captive-portal auto-login utility for Assam University Silchar campus Wi-Fi | — | `Python` `Selenium` `Unit tests` |

---

## Deep Dives

### 1. [Clique](https://github.com/asingh1905/clique-app) · [Live App](https://cliqueonline.duckdns.org)
> **Concept:** A full-stack campus social network where students create real-world hangouts, chat in real time, post anonymous confessions, and manage privacy controls — self-hosted entirely on Linux (no PaaS lock-in).

- **Backend & Data:** FastAPI + SQLAlchemy Async + PostgreSQL 16 (normalized constraints, secondary indexes, `SELECT ... FOR UPDATE` row locks on hangout capacity) + Redis 7 Pub/Sub for WebSocket scaling and rate limiting.
- **Security & Honesty:** Verified Google OAuth `id_token` + CSRF `state` cookie, `onboarding_token` flow (no premature DB rows), `HttpOnly` rotating refresh tokens with family reuse detection, `token_version` revocation, **TLS + server-side AES-256-GCM at rest** (explicitly not claiming zero-knowledge E2EE), hardened file uploads, and k-anonymity on confessions.
- **Verification:** Verified live over HTTPS/WSS with **38 passing automated end-to-end checks** (including an 8-way parallel race test, IDOR checks, ciphertext verification, WebSocket ping/pong, and granular moderator RBAC).

### 2. [ArtCraft on BrownWorld](https://github.com/asingh1905/brownworld-artcraft) · [Live App](https://brownworld-artcraft.duckdns.org/)
> **Concept:** A minimal self-hosted launcher that serves untouched official open-source ArtCraft creative web apps and bridges open/save directly to each visitor's own Google Drive — no personal cloud or user document database.

- Automatically tracks and downloads official upstream GitHub release artifacts, serves responsive desktop/mobile workspaces, and documents every Google permission clearly on its privacy page.

### 3. [The Brown SMP Website](https://github.com/asingh1905/brown-smp-website) · [Live Site](https://brownsmp.duckdns.org/)
> **Concept:** A zero-runtime-dependency Node.js community hub for a survival Minecraft server — live player stats, leaderboard, whitelist application flow, rules, guides, and REST endpoints.

- The public repository is a sanitized demo running on fictional sample data with shared tested logic (`14` passing tests); private backend, databases, and server administration tooling stay private.

### 4. [Wind Energy Feasibility Dashboard](https://github.com/asingh1905/Wind-Energy-Feasibility-Dashboard-) · [Live App](https://windenergy.streamlit.app/)
> **Concept:** An interactive screening and forecasting dashboard for exploring wind resources across 127 Indian locations using NASA POWER daily data (2014–2025).

- Built on **521,057 daily observations**: cleaned and validated data, corrected turbine power-curve and energy calculations, and fitted SARIMA forecasts with a 12-month holdout evaluation (`MAE`, `RMSE`, `MAPE`, `AIC`/`BIC`, confidence intervals). Clearly scoped as a screening/learning tool, not a bankable assessment.

### 5. [Local Password Vault](https://github.com/asingh1905/Password_Manager)
> **Concept:** An offline Python/Tkinter desktop vault that keeps personal entries encrypted on disk using a master password instead of plaintext files.

- Uses `PBKDF2-HMAC-SHA256` key derivation, `Fernet` encryption, `secrets`-based password generation (4–128 chars), honest entropy estimates, 30-second clipboard auto-clear, and unit tests. Clearly labeled as an unaudited learning project.

### 6. [AUS Wi-Fi AutoLogin](https://github.com/asingh1905/aus-wifi-autologin)
> **Concept:** Lightweight Selenium automation for signing in to Assam University Silchar's campus Wi-Fi portal only when needed.

- Refactored duplicate scripts into a tested shared core with env-based credentials (never logging passwords), SSID/reachability checks, retries, Brave/Chrome & Firefox launchers, and 16 unit tests using mocked HTTP/WebDriver objects.

---

## Technical Toolkit

- **Backend & Data:** `Python` · `FastAPI` · `SQLAlchemy (async)` · `PostgreSQL 16` · `Redis 7` · `Node.js` · `pandas` · `NumPy` · `statsmodels` · `scikit-learn (learning)`
- **Frontend & Visualization:** `TypeScript` · `Next.js (App Router)` · `React` · `Tailwind CSS` · `Streamlit` · `Plotly`
- **Infrastructure & Security:** `Linux` · `systemd` · `Nginx` · `Let's Encrypt TLS` · `Docker Compose` · `Google OAuth 2.0` · `AES-256-GCM / Fernet` · `Git / GitHub`
- **Testing & Automation:** `pytest` · `httpx` · `WebSockets` · `Selenium` · `headless browser verification`

## How I Work

- **Honest engineering over hype:** I label learning projects honestly, document limitations clearly, and never fake metrics or security claims (e.g., server-side encryption at rest vs. zero-knowledge E2EE).
- **Security by default:** No committed secrets, strict RBAC/IDOR checks, validated uploads, least-privilege services, and sanitized public demos separated from private infra.
- **Verify in production:** Every live app runs behind Nginx + TLS with automated health checks, backups, and real end-to-end testing.

## Connect

- **GitHub:** [@asingh1905](https://github.com/asingh1905)
- **LinkedIn:** [linkedin.com/in/asingh1905](https://www.linkedin.com/in/asingh1905/)
