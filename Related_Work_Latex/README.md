# Parallel Training Set Preparation for LLM Pre-Training (LaTeX / Overleaf Project)

## Uploading to Overleaf
1. Go to **Overleaf** $\rightarrow$ **New Project** $\rightarrow$ **Upload Project**.
2. Select `maksim_llm_pretraining_overleaf.zip`.
3. Overleaf will automatically detect `main.tex` as the main document and compile it with **pdfLaTeX**.

## Project Structure
- `main.tex` — Two-column A4 IEEE/FINKI document wrapper (title, author block, formatting, bibliography setup).
- `sections/related_work.tex` — Modular **Related Work** section (including `Table 1` and the `Scope and Positioning` paragraph).
- `references.bib` — BibTeX database containing all 23 pre-training and parallel systems citations (`[1]`–`[23]`).

## Expanding into the Full Paper
Currently, `main.tex` sets `\setcounter{section}{1}` right before `\input{sections/related_work}` so that **Related Work** renders as **II. Related Work**. Once you add `\section{Introduction}` above it in `main.tex`, simply delete `\setcounter{section}{1}`.
