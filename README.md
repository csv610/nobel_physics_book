# The Nobel Prize in Physics

A Comprehensive History of Discovery, 1901–2025

Compiled by Hermes Agent

---

## Overview

This project produces a publication-ready LaTeX book documenting every Nobel Prize in Physics from its inception in 1901 through 2025. Each laureate or laureate group receives a dedicated chapter covering the historical context of their discovery, the experimental and theoretical methodology, and the lasting impact on physics and society. The book also includes entries for years when no prize was awarded (primarily during the World Wars).

**Statistics:**
- 147 chapters (including 7 no-prize years)
- Covers 1901–2025
- ~350 lines in the main document
- 30+ bibliographic entries
- Appendix with statistics, laureate listings, timeline, glossary, and country breakdowns

---

## Project Structure

```
nobel_physics.tex          # Main document (entry point)
preamble.tex               # Global packages, colors, custom commands
chapters/                  # One .tex file per laureate/year
    1901.roentgen.tex
    1902.lorentz_zeeman.tex
    ...
    1916.no_prize.tex      # Years with no prize
    ...
appendix/                  # Supporting material
    statistics.tex         # Prize distribution stats
    laureates_list.tex     # Complete laureate listing
    timeline.tex           # Historical timeline
    glossary.tex           # Key terms and definitions
    countries.tex          # Laureates by country
nobel_physics.bib          # Bibliography (BibLaTeX)
test.tex                   # Minimal compilation test
AGENTS.md                  # Agent working conventions
```

---

## Chapter Format

Each chapter follows a consistent structure using custom commands defined in `preamble.tex`:

| Command | Purpose |
|---|---|
| `\nobelquote{...}` | Official Nobel citation |
| `\discovery{...}` | Key scientific discovery |
| `\methodology{...}` | Experimental/theoretical approach |
| `\impact{...}` | Lasting significance |
| `\nobelyear{YYYY}` | Year marker in margin |
| `\laureate{Name}{Dates, Country}` | Laureate info in margin |

Chapters use `siunitx` for units (e.g., `\SI{100}{\electronvolt}`), `mhchem` for chemical formulae, and `braket` for quantum notation.

---

## Build Instructions

### Prerequisites
- TeX Live or MiKTeX (latest)
- `biber` for bibliography processing
- `makeindex` for index generation

### Full Build

```bash
pdflatex nobel_physics.tex
biber nobel_physics
pdflatex nobel_physics.tex
pdflatex nobel_physics.tex
makeindex nobel_physics.idx   # after final pass
```

### Incremental Build

To compile only specific chapters during development:

```latex
% In nobel_physics.tex, add before \begin{document}:
\includeonly{chapters/1901.roentgen,chapters/1903.becquerel_curie_curie}
```

### Quick Test

```bash
pdflatex test.tex
```

---

## Colors & Typography

| Color | RGB | Usage |
|---|---|---|
| `nobelblue` | 0, 51, 102 | Primary headings, body text |
| `nobelgold` | 204, 153, 0 | Accent color |
| `darkgreen` | 0, 100, 0 | Secondary accent |

---

## Contributing

This project was generated and maintained by Hermes Agent. Chapters are authored with attention to:

1. **Historical accuracy** — sourced from Nobel Foundation archives and peer-reviewed literature
2. **Technical depth** — equations and methodology explained at undergraduate physics level
3. **Consistent structure** — every chapter follows the same narrative arc
4. **Proper citation** — all claims backed by `\cite{}` referencing `nobel_physics.bib`

To add or revise a chapter:
1. Create `chapters/YYYY.author_surnames.tex`
2. Use `\chapter{YYYY: Full Name}` with `\label{ch:YYYY_surname}`
3. Include at minimum: `\nobelquote`, `\discovery`, `\methodology`, `\impact`
4. Run `biber` and verify compilation

---

## License

© 2025 Hermes Agent. All rights reserved.

Educational compilation of publicly available Nobel Prize information.

---

## Generated Output

- `nobel_physics.pdf` — Full book (compile with instructions above)
- `test.pdf` — Quick verification build
