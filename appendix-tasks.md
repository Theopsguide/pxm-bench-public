# Appendix

## Snapshot identities

The reference and development snapshots are the inputs to the offline audit. Full replay requires approved access to both repositories. The post-fix commit identifies the separate full-suite run.

### Reference snapshot v0.4

- Git commit: `235406196a02f89cc7739e81f91be873f6929afe`
- Task pack SHA-256: `660aff5ea2f29abd5a8345562fb9a57acfe1256d4ca2de3c3cb54ef4a570a64c`

### Development snapshot v0.5

- Git commit: `ad8e96ddf346b84e71b70f956872fa9107d0ffc7`
- Task pack SHA-256: `4f108281d27672115e8d9298d5e08227b1acc51d6dd1d32acf82ab47de4fa480`

### Post-fix development run

- Git commit: `5297e9ea449e242e997837ee3b88e2b0be883d35`

## Illustrative inheritance decision

This example is written for the article. The fictional rule treats an explicit child value of `null` as an unknown value that blocks fallback. A missing field would instead inherit the parent value. The child is the source of the explicit unknown.

```json
{"sku":"K04","parent":{"id":"P","capacity_ml":500},"child":{"id":"K04","capacity_ml":null}}
```

The result under the stated rule is:

```json
{"status":"missing","value":null,"source_ids":["K04"]}
```

Because the child explicitly sets `capacity_ml` to `null`, `source_ids` attributes the blocking child record (`["K04"]`); if `capacity_ml` were absent at both child and parent, `source_ids` would be `[]`.

## Reproduction boundary

The research replay runs the archived scorer and offline tests without model calls, derives the pilot aggregates from recorded events and receipts, and compares regenerated audit and manuscript content. A manuscript-only check covers source integrity and consistent rendering inputs. The exact packs, model exchanges, and separate file-based instrument materials are held separately.
