# PXM-Bench: Methods Preprint (v0.3.4)

**Author:** Luke Thompson (Fractional AI Practice Lead, Ntara)  
**Paper:** *PXM-Bench: A synthetic test suite for supplied-context product data decisions* (Manuscript revision 0.3.4, November 28, 2026)

## Overview

PXM-Bench isolates six supplied-context Product Experience Management (PXM) catalog release decision families—variant inheritance (`IF`), product fact resolution (`EX`), supplier normalization (`TR`), channel readiness (`EV`), asset eligibility (`RS`), and supported claims (`RB`)—across 30 synthetic development cases where the candidate returns a single JSON object governed by a fictional policy and strict deterministic matching (`exact-json-v2`).

This repository distributes **only the v0.3.4 methods preprint and its manuscript sources**. As documented in the manuscript, it reports zero live model dispatches on `pxm-decisions-0.4` or `pxm-decisions-0.5`, reports no comparative model rankings, and awaits independent practitioner validation and a sequestered held-out evaluation split before any ranking release.

## Contents

| File | Description |
| --- | --- |
| `PXM-Bench-v0.3.4.pdf` | Canonical compiled 13-page methods preprint PDF |
| `PXM-Bench-Whitepaper.md` | Markdown manuscript source |
| `appendix-tasks.md` | Snapshots, runtime/pilot tables, and 6 original illustrative examples (Markdown) |
| `main.tex` | LaTeX manuscript source |
| `appendix-tasks.tex` | LaTeX appendix source |
| `references.bib` | BibTeX bibliography (20 references) |
| `SHA256SUMS.txt` | SHA-256 checksums for all six canonical files above |
| `LICENSE` | All Rights Reserved copyright terms |

## Repository Boundary & Access Requests

Per Section 7 (*Authorship, disclosures, and artifact access*) of the manuscript, the benchmark harness, deterministic scorer implementation, synthetic task packs (`pxm-decisions-0.4`, `pxm-decisions-0.5`), parity fixtures, the separate file-based instrument in the private `v0.5` checkout, archived exchanges, and any future sequestered held-out scored split are maintained in private repositories and are **not** included in this public repository.

Review-access inquiries for private research artifacts may be opened via GitHub Issues on this repository or directed through Ntara.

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
  note         = {Fractional AI Practice Lead, Ntara. Manuscript revision 0.3.4}
}
```

## License & Rights

Copyright (c) 2026 Luke Thompson and Ntara. All rights reserved.

This repository is made available strictly for viewing, peer review, and citation. No rights are granted to copy, redistribute, modify, create derivative works, or use the contents commercially or non-commercially without prior written permission from the rights holders. See [`LICENSE`](LICENSE) for full terms.
