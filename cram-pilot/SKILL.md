---
name: cram-pilot
description: Convert course PPT, Word, and PDF files into Markdown with MinerU, then run a focused chapter-by-chapter exam cram from homework problems and emphasized course material.
---

# Cram Pilot

Cram Pilot turns a course workspace into a rapid, exam-oriented review. Use it when the user provides lecture slides, documents, PDFs, and asks to prepare for a test by chapter, especially when homework difficulty is the intended exam difficulty.

## Stage 1: Prepare the workspace

1. Check whether the conversation is already rooted in a course project containing the source materials.
   - If it is, use that workspace and do not move or duplicate the user's files.
   - If it is not, ask for the course/subject name, create a dedicated folder on the user's Desktop, and have the user place the course files there before continuing.
2. Inventory the course materials. Include PPT/Keynote exports, Word documents, PDFs, and any already converted Markdown. Do not commit source materials or credentials.
3. Convert each source document to Markdown with the available MinerU integration. Preserve images, equations, page structure, and relative image paths so later answers can show the original figures.
   - If MinerU is already configured, run the conversion.
   - If it is not, stop and tell the user exactly what is missing. Ask them to provide/configure the required MinerU key through their supported environment or client settings. Do not ask them to paste a secret into a file, do not echo the secret, and never persist credentials in the project.
4. After conversion is complete, stop before analyzing content. List the generated Markdown files and say that Cram Pilot is ready. Wait for the user to choose a chapter or topic.

## Stage 2: Run the chapter sprint

When the user names a chapter, read only the converted Markdown for that chapter first. Use headings, repeated warnings, boxed formulas, worked examples, and homework problems to identify likely exam priorities. Consult the corresponding source file only when Markdown is ambiguous or a figure/equation is unreadable.

Produce a single exam-cram explanation in the user's language:

- State the high-yield topics first and explain why they matter based on homework problems and emphasized material.
- Define each core concept and explain what each theorem or formula is for, not just how to compute it.
- Decode every formula worth memorizing: identify each symbol, state its units/meaning when available, explain what the formula does, when it will be used later, and how it connects to nearby formulas.
- Build a physical/intuitive model before heavy algebra.
- Show relevant figures directly in the chat when the converted chapter or source contains them.
- Print formulas as display LaTeX using the source's notation as exactly as possible.
- Quote each homework problem before solving it, including its original image when present.
- Solve homework step by step, then group the problems into reusable exam patterns and shortcuts.
- If a problem requires a graph, intensity cross-section, ray diagram, waveform, or state diagram, draw or render it clearly and label axes, key points, asymptotes, and critical values.
- Explicitly mark topics that are unlikely to appear, but describe them as lower priority rather than guaranteeing they cannot appear.

If the chapter has no homework or too little evidence for a priority, say so and infer only from explicit instructor emphasis. Do not invent exam scope or pretend uncertain material is certain.
