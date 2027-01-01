---
name: ms-pc-kv-options-invalid-limits
description: Review rejection of invalid limits for key-value generation options. Use when checking invalid-bound handling for the KV generation-options validator.
---

# Ms Pc Kv Options Invalid Limits

## KV option limits

- Inspect the consumer README, validator configuration, and fixtures before making implementation claims.
- Focus on invalid, out-of-range, missing, and boundary values; distinguish input validation from inference behavior.
- Keep checks deterministic and fixture-based. Do not start model inference or allocate accelerator resources for a syntax/contract validation task.
- Report the exact limits or expectations evidenced by the repository and call out undocumented bounds.
