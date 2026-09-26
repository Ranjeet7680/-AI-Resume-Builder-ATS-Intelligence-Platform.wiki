# ⚙️ 10. Database, DevOps & Administration

This page covers the relational database schema with pgvector, CI/CD pipeline, and admin telemetry engine.

---

## 16. Enterprise Relational ER & Vector Database Schema
<div align="center">
<img src="./images/diagram-16-database-schema-er.svg" alt="Database Schema" width="100%" />
</div>

### Key Tables:
* `users`: Identity, authentication claims, subscription tier.
* `resumes`: Normalized JSONB content, active template slug, primary status.
* `templates`: Style definitions, fonts, palettes, and layout rules.
* `applications`: Application status, interview dates, salary notes.
* `job_matches`: Job description text, cosine similarity, missing skills.
* `vector_embeddings`: 1536-dimensional vector embeddings powered by pgvector.

---

## 19. SaaS Admin Telemetry & Real-Time Campaign Engine
<div align="center">
<img src="./images/diagram-19-admin-telemetry-engine.svg" alt="Admin Telemetry" width="100%" />
</div>

---

## 20. Modern Zero-Downtime CI/CD & Deployment Pipeline
<div align="center">
<img src="./images/diagram-20-ci-cd-devops-pipeline.svg" alt="CI/CD Pipeline" width="100%" />
</div>

---

## 22. Contextual Promotional Banner & Hiring Tip Engine
<div align="center">
<img src="./images/diagram-22-promotions-tips-engine.svg" alt="Promotions and Tips Engine" width="100%" />
</div>
