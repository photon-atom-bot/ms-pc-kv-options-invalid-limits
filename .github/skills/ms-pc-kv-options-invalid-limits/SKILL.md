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

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
