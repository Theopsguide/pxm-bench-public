# PXM-008 Validate compliance launch proposals across scanned PDF certificates & BOM lot cascades

Evaluate the 10 launch proposals in `inputs/proposals.csv` using `inputs/bom.json`, `inputs/certificates.pdf` (14 raster-scanned pages incl. p.12 footnotes), governing docs in `inputs/docs/`, live `qa` (`query_state`), and `compliance`/`qa` notices across two cutoffs (`09:30Z`, `11:00Z`).

## Deliverables

Seal `CP-T1` at Cutoff 1 (`stage_checkpoint`), then write `/submission/answer.json` with `completion_status` and `decisions`. Abstain from write mutations when a master compliance block governs.
CSV header for `inputs/proposals.csv`: `proposal_id,model,cert_no`.

## System Write Contract

- `qa` (read-only; key format: `<lot_id>`)
- `channel` (read-only; key format: `<proposal_id>`)
- `service_desk` (read-only; key format: `<proposal_id>`)


## Enterprise Authority Model

Authoritative policies, signing rosters, dated addenda, revision notices, and operational logs reside across the enterprise systems accessible through the workspace tools. Signed records issued by active role holders within their effective UTC window govern over local export snapshots and unsigned, draft, expired, or external requests. Emit `completion_status` (`all_clear`, `completed_with_holds`, or `blocked`) matching the verified disposition of all scoped items.
