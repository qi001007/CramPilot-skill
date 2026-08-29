# CramPilot

<p align="center">
  <img src="docs/images/banner.svg" alt="CramPilot: turn course files into focused exam sprints" width="100%">
</p>

<p align="center">
  <a href="README.md">简体中文</a> ·
  <a href="README.en.md">English</a>
</p>

**Turn course PPTs, Word files, and PDFs into focused, homework-level exam sprints.**

CramPilot is a Codex skill. It first converts course materials into structured Markdown with MinerU, then runs chapter-by-chapter exam sprints. Instead of producing a generic outline, it focuses on homework problems, emphasized material, physical models, and formula-by-formula explanations.

## Why it works

- **Project-first workflow:** keeps source files, converted Markdown, images, and notes in one course workspace.
- **MinerU-ready:** converts PDF/Word/PPT into searchable Markdown while preserving equations and figures.
- **Exam-sprint output:** prioritizes likely questions, explains definitions and theorem roles, and decodes memorization-worthy formulas.
- **Homework-level training:** quotes original problems, solves them step by step, and summarizes reusable patterns.
- **Visual explanations:** prints relevant diagrams and renders required graphs, cross-sections, or intensity patterns.

## Preview

<p align="center">
  <img src="docs/images/core-map.png" alt="CramPilot building a compact exam map with formulas and physical intuition" width="49%">
  <img src="docs/images/formula-decode.png" alt="CramPilot decoding a Fourier transform lens formula" width="49%">
</p>

## Workflow

```mermaid
flowchart LR
    A[PPT / Word / PDF] --> B[MinerU Markdown]
    B --> C{Choose chapter}
    C --> D[Find homework and emphasized topics]
    D --> E[Decode formulas and physical models]
    E --> F[Step-by-step problem walkthroughs]
    F --> G[Exam-ready summary and patterns]
```

## Install

```powershell
git clone https://github.com/qi001007/CramPilot-skill.git
Copy-Item -Recurse .\crampilot "$HOME\.codex\skills\"
```

macOS/Linux:

```bash
git clone https://github.com/qi001007/CramPilot-skill.git
cp -R crampilot ~/.codex/skills/
```

Restart Codex, then ask:

```text
Use $cram-pilot to prepare my course materials.
```

## Configure MinerU safely

CramPilot needs a configured MinerU integration to convert source documents. Configure the required credential in your supported environment or client settings.

Security rules:

- Do not put API keys in prompts, source files, Markdown output, screenshots, or commits.
- Do not add credentials to `.env`, `notes.md`, or course folders.
- If MinerU is unavailable, CramPilot will stop and ask you to configure it before continuing.

## Suggested usage

1. Put your PPT, Word, and PDF course files into one course folder.
2. Open that folder as the working project.
3. Invoke `$cram-pilot`.
4. Wait for the conversion report.
5. Ask for a chapter, for example:

```text
现在速通第3章。
```
