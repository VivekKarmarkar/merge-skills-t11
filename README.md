# merge-skills-t11

End-to-end test bed for the `/user-bibliography` skill — a composite pipeline that turns a tree of curated research-paper PDFs into a verified, cross-checked, LaTeX-rendered bibliography.

## Overview

This repository is a self-contained run of the Stack 3 vision pipeline:

```
goodpapers/  ─►  vision-extract titles  ─►  OpenAlex enrich  ─►  DOI cross-check  ─►  user_bibliography.{tex,pdf}
```

Seven PDFs (math, robotic-application, and philosophical AI papers) were dropped into `goodpapers/`. A background supervisor agent walked the tree, vision-read each first page to recover the canonical title, resolved metadata via OpenAlex, browser-verified each DOI through Playwright, and rendered the final references list as a clickable-link LaTeX document.

All 7 entries cleared cross-check (`BROWSER_VERIFIED`), including one that required falling back to the arXiv-ID-based DOI synthesis path (`10.48550/arxiv.<id>`) because OpenAlex had no DOI registered.

## What's in here

- **`goodpapers/`** — Input corpus, 3 subdirectories × 7 PDFs total:
  - `application/` — robotic tissue palpation, Sparsh tactile sensing
  - `math/` — Nakamura–Uhlmann elasticity inverse problem, Mishra neural inverse operators
  - `philosophical/` — Krenn et al. on AI scientific understanding, Schwartz on AI interpretability, Tao–Klowden on math methods in the AI age
- **`user_bibliography.tex`** / **`user_bibliography.pdf`** — Final deliverables. Modern numbered references section with `hyperref` blue clickable DOIs. No abstracts, no metadata bloat.
- **Pipeline intermediates** (kept for inspection, not for downstream consumption):
  - `identified_papers_user_tree_vision_candidates.md` — Stage 1 vision-extracted (title, path) pairs
  - `identified_and_verified_papers_user_tree_vision.md` — Stage 2 OpenAlex-verified
  - `identified_and_verified_and_validated_papers_user_tree_vision.md` — Stage 3 validated
  - `identified_papers_user.md` — Cap-stone enriched bibliography with cross-check verdicts

## Pipeline architecture

The `/user-bibliography` skill is an orchestrator that dispatches **one background supervisor agent** which runs the full chain autonomously:

1. **Vision-stack identify** (TREE variant): enumerate PDFs → per-PDF vision-extract title → write candidates → OpenAlex verify → validate → cap-stone enrichment
2. **Cross-check guardrail** (`/cross-check-papers-user`): for each entry, find DOI if missing (CrossRef → S2 → Scholar → DuckDuckGo cascade), browser-open via Playwright, sub-agent vision-compares rendered page title against PDF title
3. **LaTeX render**: clean references-section format, `hyperref` blue DOIs, suspicious entries flagged as TeX-source comments only (invisible in PDF)
4. **Compile**: two `pdflatex` passes (the second resolves `hyperref` aux references)

Composite skill — does **not** re-implement any pipeline stage; calls existing helper scripts from upstream skills.

## Reproducing

The artifacts in this repo were produced by:

```bash
# From the Claude Code session in the project root:
/user-bibliography @goodpapers/
```

The skill auto-detects flat folder vs. tree (this corpus is a tree with three subject subdirs) and routes to the appropriate variant.

## The bibliography

| # | Authors | Title | Venue / Year |
|---|---------|-------|--------------|
| 1 | Beber, Lamon, Saveriano, Fontanelli, Palopoli | Autonomous Robotic Tissue Palpation and Abnormalities Characterisation via Ergodic Exploration | Open MIND, 2026 |
| 2 | Higuera et al. (Meta AI / Mukadam group) | Sparsh: Self-supervised touch representations for vision-based tactile sensing | arXiv, 2024 |
| 3 | Nakamura, Uhlmann | Global uniqueness for an inverse boundary problem arising in elasticity | Inventiones mathematicae, 1994 |
| 4 | Molinaro, Yang, Engquist, Mishra | Neural Inverse Operators for Solving PDE Inverse Problems | arXiv, 2023 |
| 5 | Krenn et al. | On scientific understanding with artificial intelligence | Nature Reviews Physics, 2022 |
| 6 | Schwartz | Should artificial intelligence be interpretable to humans? | Nature Reviews Physics, 2022 |
| 7 | Klowden, Tao | Mathematical Methods and Human Thought in the Age of AI | arXiv, 2026 |

See `user_bibliography.pdf` for the rendered version with clickable DOIs.

## Notes

- The `_vision_tree_*` intermediate files and `.playwright-mcp/` browser traces are excluded by `.gitignore` — they're regenerated on every run.
- LaTeX build artifacts (`*.aux`, `*.log`, `*.out`) are also gitignored; only the `.tex` source and final `.pdf` are tracked.
- This is a **t11** (test 11) workspace — one of a series of harness runs validating the Stack 3 vision pipeline. Not a library or installable package.
