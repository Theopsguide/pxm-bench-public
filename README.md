# PXM-Bench v1.0 (Engine v2.6.1)

**Author:** Luke Thompson (Fractional AI Practice Lead, Ntara)  
**Paper:** *PXM-Bench: A Stateful, Deterministic Benchmark for Enterprise Product Experience Management Agents* (Version 1.0, Engine v2.6.1, December 22, 2026)

## Overview

**PXM-Bench** is a stateful, multi-cutoff, strictly deterministic benchmark for enterprise Product Experience Management (PXM) agents. Modeled structurally on the public/held-out split paradigm of Zapier's AutomationBench, Track 1 comprises **60 hardened workflows** across six enterprise PXM work areas and three separated reporting slices (`19 chained_release_desk`, `7 multimodal_pixel`, `4 tabular_governance`), evaluated by dual Python and Node.js graders (`pxm-grading-v2.5`) with **zero LLM-as-a-judge**.

Following the Zapier-style public vs. proprietary boundary:
- This public repository ships the **canonical v1.0 whitepaper**, **LaTeX/Markdown/BibTeX sources**, **3 vector PDF figures**, the **public deterministic grading specification**, and the **scrubbed 30-task `public_dev` candidate split** (`PXM-001`–`PXM-030`, `rank_eligible: false`).
- The **30 blind-ported, completely disjoint `private_eval` evaluation twins** (`PXM-PRIV-001`–`PXM-PRIV-030`, `rank_eligible: true`, **0 live LLM runs to date**), all `evaluator/` directories (gold answers, `world.json`, `grading.json`), task/seed generators, 60 clean-room solvers, `Q1`–`Q13` gate code, and internal runners remain strictly proprietary in the private core repository.

**No comparative model rankings are reported in this edition.** Official rankings await independent practitioner review, a blinded human baseline, and preregistered three-fresh-seed evaluation (`fresh_seed_pass_pow_3`) on the untouched `private_eval` split.

## Repository Contents

| Path | Description |
| --- | --- |
| `PXM-Bench-v1.0.pdf` | Canonical compiled 13-page whitepaper PDF |
| `PXM-Bench-Whitepaper.md` | Markdown manuscript source |
| `appendix-tasks.md` | Snapshot identities, `Q1`–`Q13` gates, `G1`–`G7` guardrails, and `public_dev` inventory |
| `main.tex`, `appendix-tasks.tex` | LaTeX manuscript and appendix sources |
| `references.bib` | BibTeX bibliography (20 verified references) |
| `figures/` | Three vector PDF figures (`fig1-architecture.pdf`, `fig2-workflow-lifecycle.pdf`, `fig3-qa-and-modalities.pdf`) |
| `SHA256SUMS.txt` | SHA-256 checksums for the PDF, manuscript sources, and vector figures |
| `docs/deterministic-grading-spec.md` | Public contract for `pxm-world-v2`, `pxm-grading-v2.5`, `G1`–`G7`, `Q1`–`Q13`, and Track 2 `exact-json-v2` |
| `public_dev/manifest.json` | Public development split manifest (`rank_eligible: false`) |
| `public_dev/tasks/PXM-001`–`PXM-030/` | Scrubbed candidate task briefs, governance indices, SOPs, JSON schemas, and input payloads (385 files) |
| `public_dev/SHA256SUMS.txt` | SHA-256 checksums for `public_dev/manifest.json` and all 385 candidate task files |
| `LICENSE` | All Rights Reserved copyright terms |

## Verification & LaTeX Compilation

Verify the checksums of the canonical manuscript, figures, and `public_dev` candidate split:

```bash
shasum -a 256 -c SHA256SUMS.txt
(cd public_dev && shasum -a 256 -c SHA256SUMS.txt)
```

Compile the LaTeX source with a standard TeX Live installation:

```bash
pdflatex -halt-on-error main.tex
bibtex main
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex
```

Repeat the final `pdflatex` pass if cross-references indicate another pass is needed.

## Access Requests

Review-access inquiries for private research artifacts may be opened via GitHub Issues on this repository or directed through Ntara.

## Citation

```bibtex
@misc{thompson2026pxmbench,
  author       = {Luke Thompson},
  title        = {{PXM-Bench}: A Stateful, Deterministic Benchmark for Enterprise Product Experience Management Agents},
  year         = {2026},
  month        = dec,
  note         = {Fractional AI Practice Lead, Ntara. Version 1.0 (Engine v2.6.1)},
  url          = {https://github.com/Theopsguide/pxm-bench-public}
}
```

## License & Rights

Copyright (c) 2026 Luke Thompson and Ntara. All rights reserved.

This repository—including the whitepaper, manuscript sources, figures, grading specification, and scrubbed `public_dev` split—is made available strictly for viewing, inspection, verification, peer review, and citation. No rights are granted to copy, redistribute, modify, create derivative works, or use the contents commercially or non-commercially without prior written permission from the rights holders. See [`LICENSE`](LICENSE) for full terms.
