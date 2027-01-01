---
name: copilotfusion-single-pass
description: Handle bounded work in one deliberate cycle while minimizing unnecessary delegation and repeated effort. Use for focused Single Pass tasks that can be completed in one bounded work cycle.
---

# Copilotfusion Single Pass

## Single Pass

- Keep the task bounded to the Single Pass role; inspect only the relevant consumer files and, when available, upstream `.copilotfusion/src/05_SinglePass`.
- For a small change, inspect, make the focused edit, and review the result once; avoid repeated passes over unchanged work.
- Complete the work directly when it is safe and tractable; delegate only when needed or requested.
- Prefer static checks and avoid broad or disruptive tests by default.
- Report the change, checks, evidence, and any behavior that remains untested.

Upstream reference module: `.copilotfusion/src/05_SinglePass`. Inspect its current contents when that source is available; this skill does not establish implementation details.

## Zenith Training and Brainwave Inference Context

- Perform model training locally in the configured Zenith environment. Project Brainwave is an FPGA target for inference with an already-trained model; it is not a training accelerator.
- Keep training, model conversion/compatibility, and inference/deployment as separate stages. Treat Brainwave as a possible inference destination only after training has produced an identified artifact.
- Do not assume a Zenith runner, hardware details, commands, data or artifact paths, resource limits, Brainwave model format, compiler/runtime, endpoint, service, or credentials. Follow only configuration documented in the project or explicitly supplied by the user; identify missing requirements instead of guessing.
- Do not start or resume training, consume compute, incur costs, deploy, or invoke inference unless explicitly requested and the relevant authorized configuration is available. Do not claim target compatibility or successful execution without validation evidence.
- Protect datasets, checkpoints, model artifacts, and credentials; keep them in authorized locations, preserve existing outputs, and respect applicable data/model licenses and approvals.
