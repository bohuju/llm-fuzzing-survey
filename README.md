# LLM-Driven Vulnerability Detection Agents: Methods and Challenges

An IEEE conference paper (IEEEtran compsoc format) — a systematic review of LLM-driven automated vulnerability discovery agents for fuzz testing.

## Build

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Or with latexmk:

```bash
latexmk -pdf main.tex
```

## Structure

- `main.tex` — Paper content (IEEEtran compsoc)
- `reference.bib` — BibTeX references
- `.vscode/` — VS Code + LaTeX Workshop build configuration
