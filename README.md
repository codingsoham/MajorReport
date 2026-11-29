# Multi-Source Media Bias Analysis and News Aggregation — Project Report

LaTeX source for the B.Tech. Major Project Report submitted at Jaypee University of Engineering and Technology (JUET), Guna.

## Structure

- `main.tex` — Root LaTeX document (title page, declaration, certificate, front matter, chapter includes, bibliography, and personal details)
- `references.bib` — BibTeX references (`IEEEtranN` style)
- `chapters/` — Chapters 1–6 and Appendices (`appendix.tex`)
- `figures/` — Architecture diagram, evaluation plots, application screenshots, and university assets

## How to Compile

### Overleaf
1. Download/clone this repository (or import directly from GitHub in Overleaf).
2. Set the **Main document** to `main.tex` and compiler to **pdfLaTeX**.
3. Click **Recompile**.

### Local (`pdflatex` + `bibtex`)
```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

> **Note if reusing as a template:** Update the title/student/supervisor fields in `main.tex` and replace `figures/uniform_passport.png` with your own photograph.
