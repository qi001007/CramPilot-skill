# CramPilot

<p align="center">
  <img src="docs/images/banner.svg" alt="CramPilot: turn course files into focused exam sprints" width="100%">
</p>

<p align="center">
  <a href="#why-it-works"><img alt="Exam focused" src="https://img.shields.io/badge/focus-exam_sprint-2563eb"></a>
  <a href="#configure-mineru-safely"><img alt="MinerU ready" src="https://img.shields.io/badge/MinerU-ready-059669"></a>
  <a href="#install"><img alt="Codex skill" src="https://img.shields.io/badge/Codex-skill-8b5cf6"></a>
  <img alt="Language" src="https://img.shields.io/badge/output-中文/English-f59e0b">
</p>

**Turn course PPTs, Word files, and PDFs into focused, homework-level exam sprints.**

CramPilot 是一个 Codex skill：先把课程资料用 MinerU 转成结构化 Markdown，再按章节进行考前速通。它不生成泛泛的复习提纲，而是围绕作业题、老师强调的内容和可画图的物理模型，把公式逐项讲透。

## Why it works

- **Project-first workflow:** keeps source files, converted Markdown, and images in one course workspace.
- **MinerU-ready:** converts PDF/Word/PPT into searchable Markdown while preserving equations and figures.
- **Exam-sprint output:** prioritizes likely questions, explains definitions and theorem roles, and decodes every memorization-worthy formula.
- **Homework-level training:** quotes original problems, solves them step by step, and summarizes reusable patterns.
- **Visual explanations:** prints relevant diagrams and renders required graphs, cross-sections, or intensity patterns.

## Preview

<p align="center">
  <img src="docs/images/core-map.png" alt="CramPilot building a compact exam map with formulas and physical intuition" width="49%">
  <img src="docs/images/formula-decode.png" alt="CramPilot decoding a Fourier transform lens formula" width="49%">
</p>

<p align="center">
  <sub>A chapter map and formula walkthrough generated from converted course material.</sub>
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

Clone this repository and copy the skill folder into your Codex skills directory:

```powershell
git clone https://github.com/qi001007/CramPilot-skill.git
Copy-Item -Recurse .\crampilot "$HOME\.codex\skills\"
```

On macOS/Linux:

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

## GitHub repository metadata

- **Repository:** [qi001007/CramPilot-skill](https://github.com/qi001007/CramPilot-skill)
- **Description:** An AI skill that turns course PPTs, PDFs, and Word docs into focused, homework-level exam sprints.
- **Topics:** `codex-skill`, `ai-agent`, `exam-preparation`, `study-tools`, `mineru`, `pdf-to-markdown`, `document-conversion`, `students`
