# The Nobel Prize in Physics

A Comprehensive History of Discovery, 1901–2025

---

## Overview

This project compiles a scholarly reference work documenting every Nobel Prize in Physics awarded from 1901 through 2025. The text covers 125 prize years, including seven years when no prize was awarded (1916, 1931, 1934, 1940, 1941, 1942, and 2025) due to world conflicts or other circumstances.

Each chapter examines the laureates' discoveries within their historical and scientific context, describing the experimental and theoretical methods employed, and assessing the lasting impact on both physics and related disciplines. The work is designed as an educational resource for students and researchers seeking to understand the development of modern physics through its most significant prize-recognized achievements.

---

## Contents

The volume comprises 147 chapters organized chronologically:

- **Laureate chapters** (140): One per prize year and laureate group, covering discoveries from X-ray detection (1901) to the present day
- **No-prize chapters** (7): Historical notes on years without awards
- **Appendices**: Statistical analyses, complete laureate listings, country and institution breakdowns, a timeline of major physics discoveries, and a glossary of technical terms

The bibliography contains over 30 primary and secondary sources drawn from Nobel lecture archives, peer-reviewed journals, and established historical accounts.

---

## Chapter Structure

Each chapter follows a standardized academic format:

| Section | Content |
|---|---|
| Nobel Citation | The official citation from the Royal Swedish Academy of Sciences |
| Historical Context | The scientific landscape and unresolved problems at the time of the discovery |
| Key Discovery | A description of the new phenomenon, principle, or theory |
| Methodology | The experimental or theoretical techniques employed |
| Impact Today | The lasting influence on subsequent research and technology |

Specialized commands provide consistent formatting for scientific notation: `siunitx` for physical units, `mhchem` for chemical formulae, and `braket` for quantum mechanical expressions.

---

## Technical Framework

The book is typeset in LaTeX using the `book` class on A4 paper. Key packages:

| Package | Purpose |
|---|---|
| `siunitx` | Scientific units and numerical formatting |
| `mhchem` | Chemical equation typesetting |
| `braket` | Quantum bra-ket notation |
| `biblatex` + `biber` | Bibliography management |
| `makeidx` | Index generation |
| `hyperref` | Cross-references and clickable links |
| `titlesec` | Custom section/chapter formatting |
| `marginnote` | Marginal annotations for years and laureate information |

Color scheme follows the traditional Nobel palette: `nobelblue` (RGB 0, 51, 102) for primary text, `nobelgold` (RGB 204, 153, 0) for accents, and `darkgreen` (RGB 0, 100, 0) for secondary emphasis.

---

## Build Procedure

### Prerequisites

- TeX Live (2020 or later) or MiKTeX (latest)
- `biber` for bibliography processing
- `makeindex` for index generation

### Compilation

```bash
pdflatex nobel_physics.tex
biber nobel_physics
pdflatex nobel_physics.tex
pdflatex nobel_physics.tex
makeindex nobel_physics.idx
```

A full compilation typically requires four passes to resolve all cross-references, bibliography entries, and index terms.

### Incremental Development

For chapter-level editing, limit compilation to specific inputs:

```latex
\includeonly{chapters/1901.roentgen,chapters/1903.becquerel_curie_curie}
```

Place this command before `\begin{document}` in `nobel_physics.tex`.

### Verification Build

A minimal test file (`test.tex`) allows rapid verification of preamble and package configurations without compiling the full volume.

---

## File Organization

```
nobel_physics.tex          Master document
preamble.tex               Package declarations and custom commands
chapters/                  Individual chapter files
    YYYY.author_surnames.tex   Naming: year and laureate identifiers
    YYYY.no_prize.tex          Years without an award
appendix/                  Supplementary material
    statistics.tex           Prize distribution by decade and field
    laureates_list.tex       Complete chronological listing
    countries.tex            Laureates by nation and institution
    timeline.tex             Chronology of major physics milestones
    glossary.tex             Technical terminology
nobel_physics.bib          Bibliography database
test.tex                   Preamble verification build
```

Chapter files are named according to the convention `YYYY.author_surnames.tex`, with multiple laureates joined by underscores (e.g., `1903.becquerel_curie_curie.tex`).

---

## Research Methodology

Chapters are constructed from primary and secondary sources:

1. **Nobel Foundation Archives** — official citations, lecture transcripts, and biographical data from nobelprize.org
2. **Peer-Reviewed Literature** — historical analyses and contemporary publications
3. **Standard References** — established physics textbooks and historical surveys

Each factual claim is cross-referenced through `\cite{}` commands linked to `nobel_physics.bib`. The appendix sections provide quantitative context on award patterns, geographic distribution, and the relationship between Nobel-recognized work and the broader trajectory of physics research.

---

## Intended Use

This volume serves as:

- A reference text for undergraduate and graduate physics courses
- A historical resource for the development of 20th and 21st-century physics
- A structured overview of the experimental and theoretical milestones recognized by the Nobel Committee

---

## Output

Compilation produces:

- `nobel_physics.pdf` — the complete volume
- `test.pdf` — a minimal build for configuration verification
