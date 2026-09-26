# 🏗️ 01. System Architecture & Lifecycle

This page covers the high-level architecture, candidate lifecycle, and multi-agent AI routing.

---

## 01. Master System Architecture
<div align="center">
<img src="./images/diagram-01-system-overview.svg" alt="Master Architecture" width="100%" />
</div>

### Architectural Tiers:
1. **Client Tier**: Next.js 14 App Router, React 18, Tailwind CSS, Web Speech API.
2. **Edge Tier**: Vercel Edge Network with edge caching, SSL/TLS termination, and security headers.
3. **Application Backend**: Asynchronous FastAPI running Python 3.11+, Pydantic V2 schema validation, and JWT session handling.
4. **AI Intelligence Core**: Google Gemini 1.5 Pro / Flash models for prompt-engineered career logic and semantic embeddings.
5. **Data & Storage**: PostgreSQL 16 with pgvector extension for high-dimensional semantic search and Redis cache.
6. **Export & Integrations**: WeasyPrint vector engine, OpenXML DOCX packager, and LinkedIn OAuth 2.0.

---

## 21. Complete Candidate Journey Lifecycle (Zero to Hired)
<div align="center">
<img src="./images/diagram-21-user-journey-lifecycle.svg" alt="Candidate Journey Lifecycle" width="100%" />
</div>

### Journey Stages:
* **Discovery**: Welcome splash screen (`/welcome`) and interactive product landing (`/`).
* **Identity**: LinkedIn OIDC authentication or Sandbox Demo login.
* **Onboarding**: Goal alignment (Target role, seniority, desired compensation, target tech stack).
* **Crafting**: Live editing across 24+ templates with real-time preview and Google XYZ rewriter.
* **Diagnostics**: ATS score verification, keyword density audit, and formatting checks.
* **Tailoring**: 1-click semantic alignment to specific job descriptions.
* **Interview Preparation**: Real-time voice coaching and mock interview simulator.
* **Placement**: Application tracking across Kanban stages from Wishlist to Offer.

---

## 18. Gemini 1.5 Pro / Flash Multi-Agent AI Orchestration
<div align="center">
<img src="./images/diagram-18-ai-orchestration-gemini.svg" alt="AI Orchestration" width="100%" />
</div>

### Routing Strategy:
* **Gemini 1.5 Flash (Tier 1)**: Sub-second latency tasks (Grammar correction, keyword extraction, instant tip evaluation).
* **Gemini 1.5 Pro (Tier 2)**: Deep multi-step reasoning (Full resume rewrite, mock interview challenger, salary coaching).
* **Pydantic V2 Guardrails**: Strict schema enforcement preventing invalid JSON output.
