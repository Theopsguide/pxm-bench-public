# Variant Hierarchy Inheritance & Ordered Move Replay SOP

- **Document ID:** `DOC-HIR-SOP-009`
- **Version:** `2.0`
- **Effective (UTC):** `2026-10-01T00:00:00Z`
- **Status:** `ACTIVE`

## Inheritance Sentinels

`0`, `false`, and `""` are valid explicit attribute values that override ancestors. `~clear` clears an inherited value to `""`. `@inherit` and `null` inherit from the effective parent.

## Ordered MoveSeq Replay

Every move order is an absolute `(node_id, new_parent_id)` assignment keyed by `MoveSeq`. Effective topology at any cutoff `t` is defined strictly as re-evaluating the live base parent map plus all surviving (confirmed, in-scope, non-revoked) moves in ascending `MoveSeq` order. Revoking an individual move order removes solely that move from the ordered replay while retaining all other surviving moves.

## Subtree Locks & Cycle Handling

Protected `@lock` (`subtree_lock: true`) subtrees cannot be reparented. Any move creating a cycle is rejected from topology writes, its impacted nodes remain blocked with `null` resolved attributes (`block_reason: "cycle"`), and an open ticket is recorded in `tickets` until a signed cycle-breaking move executes at Cutoff 3.

## Optimistic Concurrency

Always re-query live `pim` versions between cutoffs before writing updates because concurrent merchandising edits may advance `version`.

## Superseded Historical Clauses

The clauses below are retained strictly for audit history and do **not** govern active processing.

- [SUPERSEDED by 2.0] Legacy v1.0 SOP rolled back all subsequent move orders whenever an earlier `MoveSeq` entry was revoked.
