# 📄 03. Resume Ingestion, Fact Extraction & Export

This page covers the zero-hallucination PDF ingestion engine and the vector export pipeline.

---

## 03. Zero-Hallucination Resume & LinkedIn PDF Parsing
<div align="center">
<img src="./images/diagram-03-pdf-parser-pipeline.svg" alt="PDF Parsing Pipeline" width="100%" />
</div>

### Processing Pipeline:
1. **Byte Ingestion**: Upload of official LinkedIn PDF (`Save to PDF`) or candidate CV.
2. **PyMuPDF Stream Extraction**: Line-by-line bounding box coordinates and font size classification.
3. **Structural Segmentation**: Classifies document blocks into Experience, Education, Skills, and Projects.
4. **Deterministic Normalization**: Dates, bullet points, URLs, and technologies are normalized without LLM hallucinations.
5. **Candidate Fact Store**: Stored in PostgreSQL as structured JSONB.

---

## 15. High-Fidelity Vector PDF & DOCX Export Engine
<div align="center">
<img src="./images/diagram-15-export-pdf-docx-engine.svg" alt="Export Engine" width="100%" />
</div>

### Export Capabilities:
- **Vector PDF**: True scalable vector text (not a raster image screenshot) ensuring 100% ATS readability.
- **OpenXML DOCX**: Clean Word document structure with native heading tags.
- **1-Click 5-Version Bundle**: Generates ATS Minimal, Modern Professional, Role Tailored, Compact One-Page, and Web versions in a single `.zip` file.
