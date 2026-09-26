# 🎯 04. ATS Scoring Engine & Semantic Job Matching

This page covers the deterministic ATS scoring algorithm and semantic vector job matching.

---

## 04. Hybrid Deterministic & Semantic ATS Scoring Engine
<div align="center">
<img src="./images/diagram-04-ats-hybrid-scorer.svg" alt="ATS Scoring Engine" width="100%" />
</div>

### Scoring Weights:
* **30% Role Keyword Density**: Exact and synonymous matches against target job title and responsibilities.
* **20% Hard Technical Skills**: Coverage of core programming languages, frameworks, databases, and cloud tools.
* **20% Quantified STAR Metrics**: Numbers, percentages, dollar values, and latency improvements.
* **15% Section Hierarchy**: Standard section titles (Experience, Education, Skills) recognized by parsing software.
* **15% Format Compliance**: Single-column layout safety, standard bullet characters, readable typography.

---

## 07. Semantic Job Description Analyzer & Gap Matcher
<div align="center">
<img src="./images/diagram-07-job-description-matcher.svg" alt="Job Description Matcher" width="100%" />
</div>

### Gap Resolution Flow:
1. Paste job posting text or URL into the Tailoring Hub.
2. The engine parses requirements into must-have, good-to-have, and behavioral expectations.
3. Computes cosine similarity between resume vector and job vector.
4. Flags specific missing keywords and generates contextual bullets to bridge the gap.
