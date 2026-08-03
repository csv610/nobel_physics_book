# AGENTS.md - Nobel Physics Book Project

## Project Overview
LaTeX book: "The Nobel Prize in Physics: A Comprehensive History of Discovery"
- Covers Nobel Prizes in Physics from 1901 to 2025
- Compiled by Hermes Agent

## Key Files
- `nobel_physics.tex` - Main document (entry point)
- `preamble.tex` - Global preamble, packages, colors, custom commands
- `chapters/` - Individual chapter files (one per laureate/year)
- `appendix/` - Supporting material (stats, glossary, timeline)
- `nobel_physics.bib` - Bibliography database
- `test.tex` - Minimal test file for quick compilation checks

## Build & Compilation
```bash
# Full build (requires multiple passes)
pdflatex nobel_physics.tex
biber nobel_physics
pdflatex nobel_physics.tex
pdflatex nobel_physics.tex

# Quick test
pdflatex test.tex
```

## Chapter Naming Convention
`YYYY.lastnames.tex` (e.g., `1901.roentgen.tex`, `2024.hopfield_hinton.tex`)
- Multiple laureates: surnames joined with underscore
- No prize years: `YYYY.no_prize.tex`

## Custom Commands
```latex
\nobelquote{...}      # Nobel citation quote
\discovery{...}       # Key Discovery section
\methodology{...}     # Methodology section
\impact{...}          # Impact Today section
\nobelyear{YYYY}      # Year in margin
\laureate{Name}{Dates, Country}  # Laureate info in margin
```

## Colors
- `nobelblue` (RGB 0,51,102) - Primary headings, body text
- `nobelgold` (RGB 204,153,0) - Accent color
- `darkgreen` (RGB 0,100,0) - Accent color

## Packages & Notation
- `siunitx` - Units: `\SI{100}{\electronvolt}`, `\SIrange{0.01}{10}{\nano\meter}`
- `mhchem` - Chemistry: `\ce{H2O}`
- `braket` - Quantum notation: `\bra{psi}`, `\ket{psi}`, `\braket{psi}{phi}`
- `biblatex` - Citations: `\cite{key}`, `\textcite{key}`, `\parencite{key}`

## File Structure Notes
- `chapters/preamble.tex` exists but is NOT used by main document (for standalone chapter compilation only)
- Appendix files have `.bak` backups
- Build artifacts: `.aux`, `.bcf`, `.log`, `.out`, `.run.xml`, `.toc`, `.idx`, `.ilg`, `.ind`

## Common Pitfalls
- Always run `biber` between pdflatex passes for bibliography
- Index requires `makeindex` after final pdflatex pass
- Chapter files use `\input{}` not `\include{}`
- No `\begin{document}` in chapter files (they're fragments)
