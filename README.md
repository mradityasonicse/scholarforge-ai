<div align="center">
  <img src="docs/architecture.svg" width="100%" alt="ScholarForge AI Architecture" />
  <h1>ScholarForge AI</h1>
  <p><strong>Automated engineering report studio generating structured technical documentation, UML/DFD diagrams, custom <code>.docx</code> templates, and PDFs from repositories.</strong></p>

  <p>
    <a href="https://project-report-generator-theta.vercel.app"><img src="https://img.shields.io/badge/Live_Studio-Vercel-0ea5e9?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Studio" /></a>
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License: MIT" /></a>
    <img src="https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
    <a href="https://github.com/mradityasonicse/scholarforge-ai/stargazers"><img src="https://img.shields.io/github/stars/mradityasonicse/scholarforge-ai?style=for-the-badge&color=2563eb" alt="GitHub Stars" /></a>
  </p>
</div>

---

## Live Web Studio

<div align="center">
  <a href="https://project-report-generator-theta.vercel.app">
    <img src="docs/live-studio.png" width="100%" alt="ScholarForge AI Live Web Studio" />
  </a>
</div>

---

## Key Capabilities

1. **Custom `.docx` Template Injection:** Upload an official university/organization Word template (`sample_format.docx`). Replaces placeholders (`{{PROJECT_TITLE}}`, `{{STUDENT_NAMES}}`, `{{GUIDE_NAME}}`) while preserving cover pages, borders, and margins.
2. **Auto-Generated Mermaid Architecture & UML/DFD Diagrams:** Synthesizes High-Level System Architecture, DFD Level 1, UML Sequence, Database ER, and Process Flowcharts directly from repository structure and code.
3. **SQLite Draft Persistence & Live Prompt Revisions:** Debounced local/SQLite drafts (`data/scholarforge.db`) with natural-language section refinement.
4. **Dual Export Engine:** Exports formatted university `.docx` files and print-ready PDFs.
5. **Production Cloud & Docker Deployment:** Multi-stage `Dockerfile`, `docker-compose.yml`, Vercel (`vercel.json`), Render (`render.yaml`), and Railway (`Procfile`) configs with `/health` check.

---

## Architecture Flow

```mermaid
flowchart LR
    Repo["GitHub Repo / Code + .docx Template"] --> Analyzer["Code &amp; Stack Analyzer"]
    Analyzer --> Diagrams["UML / DFD / ER Diagram Synthesizer"]
    Diagrams --> Builder["DOCX Template Injector &amp; PDF Builder"]
    Builder --> Out["Formatted .docx + Print PDF"]
```

---

## Quick Start

### Option 1: Live Browser Studio
Open **[https://project-report-generator-theta.vercel.app](https://project-report-generator-theta.vercel.app)**

### Option 2: Local Python Launch
```bash
git clone https://github.com/mradityasonicse/scholarforge-ai.git
cd scholarforge-ai
pip install -r requirements.txt
python run.py
```

### Option 3: Docker
```bash
docker compose up -d
```

---

## License

MIT © [Aditya Soni](https://github.com/mradityasonicse)
