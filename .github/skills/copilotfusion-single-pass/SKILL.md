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
