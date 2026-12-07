# Project report (LaTeX)

| Path | Content |
|---|---|
| `main.tex` | main document (title, abstract, contents, bibliography) |
| `sections/` | one file per report section |
| `figures/` | lab screenshots (PNG) |
| `references.bib` | bibliography |

**Overleaf:** New Project → Import from GitHub → this repository; Menu → Main document: `report/main.tex`, Compiler: pdfLaTeX. The `latexmkrc` in the repository root makes the build run inside `report/`.

**Local build:** `cd report && latexmk -pdf main.tex`

Before submission fill in the second author, course and supervisor in `main.tex` (`TODO`).
