# PXM-Bench: Methods Preprint (v0.3.3)

**Author:** Luke Thompson (with support from Ntara)  
**Paper:** *PXM-Bench: A synthetic test suite for supplied-context product data decisions* (Methods preprint v0.3.3, November 27, 2026)

## Overview

PXM-Bench isolates six supplied-context Product Experience Management (PXM) decision families—variant inheritance, product fact resolution, supplier normalization, channel readiness, asset eligibility, and supported claims—across 30 synthetic development cases where the candidate returns a single JSON object governed by a fictional policy and strict deterministic matching (`exact-json-v2`).

This repository distributes **only the v0.3.3 methods preprint and its manuscript sources**. As documented in the preprint, it reports zero live model dispatches on `pxm-decisions-0.4` and `pxm-decisions-0.5`, provides no live model rankings, and awaits independent practitioner validation and held-out testing before any ranking release.

## Contents

| File | Description |
| --- | --- |
| `PXM-Bench-v0.3.3.pdf` | Compiled 10-page methods preprint PDF |
| `PXM-Bench-Whitepaper.md` | Markdown manuscript source |
| `appendix-tasks.md` | Task-family and snapshot identity appendix (Markdown) |
| `main.tex` | LaTeX manuscript source |
| `appendix-tasks.tex` | LaTeX appendix source |
| `references.bib` | BibTeX bibliography (18 references) |
| `SHA256SUMS.txt` | SHA-256 checksums for all six canonical files above |
| `LICENSE` | All Rights Reserved copyright terms |

## Repository Boundary

Per Section 7 (*Artifact availability*) of the preprint, the benchmark harness, deterministic scorer implementation, synthetic and held-out task packs, raw archived exchanges, and verification scripts are maintained in private repositories and are **not** included in this public repository.

## Verification & LaTeX Compilation

Verify the checksums of the canonical manuscript and PDF files:

```bash
shasum -a 256 -c SHA256SUMS.txt
```

Compile the LaTeX source with a standard TeX Live installation:

```bash
pdflatex -halt-on-error main.tex
bibtex main
pdflatex -halt-on-error main.tex
pdflatex -halt-on-error main.tex
```

Repeat the final `pdflatex` pass if cross-references indicate another pass is needed.

## Citation

```bibtex
@misc{thompson2026pxmbench,
  author       = {Luke Thompson},
  title        = {{PXM-Bench}: A synthetic test suite for supplied-context product data decisions},
  year         = {2026},
  month        = nov,
  note         = {With support from Ntara. Methods preprint v0.3.3}
}
```

## License & Rights

Copyright (c) 2026 Luke Thompson and Ntara. All rights reserved.

This repository is made available strictly for viewing, peer review, and citation. No rights are granted to copy, redistribute, modify, create derivative works, or use the contents commercially or non-commercially without prior written permission. See [`LICENSE`](LICENSE) for full terms.
