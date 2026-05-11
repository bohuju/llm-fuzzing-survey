# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build

```bash
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

Run `pdflatex` three times (with `bibtex main` after the first) to resolve all cross-references and citations. The final output is `main.pdf`.

## Project overview

This is an IEEE conference paper (IEEEtran `compsoc` format) — a systematic review of LLM-driven vulnerability detection agents for fuzz testing. Single-file document with bibliography.

- [main.tex](main.tex): All content, using `\bibliography{reference}` for citations
- [reference.bib](reference.bib): 21 BibTeX entries (ref1–ref21), cited via `\cite{refN}` shorthand
- `main.aux`, `main.bbl`, `main.blg`, `main.log`: Generated build artifacts — do not edit

## Editing conventions

- References are cited as `\cite{ref1}`, `\cite{ref2}`, etc. (numeric key pattern). When adding or removing references, renumber to keep a contiguous set in [reference.bib](reference.bib).
- The paper uses `\IEEEauthorblockN` / `\IEEEauthorblockA` for author metadata.
- Section labels follow the pattern `sec:methodology`, `sec:evaluation`, `sec:future`, `sec:conclusion`.
- The overview table uses `table*` (wide, spanning both columns) with `\resizebox{\textwidth}{!}{...}`.
