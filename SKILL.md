---
name: "ptoas-debug-harness"
description: "Use when a task needs to turn a PTOAS `.pto` case into a debug harness: run `ptoas`, inspect the generated `kernel.cpp`, add targeted `TPRINT` instrumentation, generate `launch.cpp` and `main.cpp`, and build either a text or numpy-based reference for validation."
---

# PTOAS Debug Harness

## When to use
- A `.pto` case already exists and the user wants a debug-ready `kernel.cpp`.
- The task is to add `TPRINT` to PTOAS-generated C++ rather than editing the original `.pto`.
- The user needs `launch.cpp` and `main.cpp` around a generated kernel.
- The user wants a readable `expected_tprint_reference.md` for small data, or a numpy-based golden for large data.
- The case follows the same pattern as `TPushTPop/test7`: raw `.pto` input, generated `kernel.cpp`, then host harness and reference output.

## Required inputs
- The source `.pto` file.
- A target directory for generated artifacts.
- Either an existing `kernel.cpp` or enough information to run `ptoas` and create one.

Optional but useful:
- An existing `expected_tprint_reference.md`.
- Existing `launch.cpp` or `main.cpp` to preserve naming and calling conventions.
- A note describing which tile or stage should be printed.

## Core workflow
1. Treat the `.pto` as the source of truth for kernel structure.
2. Generate `kernel.cpp` with `ptoas` if it does not already exist.
3. Inspect the generated C++ and locate:
   - exported kernel wrapper name
   - AIC/AIV function names and signatures
   - GM argument types and order
   - tile variables that are stable and meaningful for debugging
4. Add `TPRINT` only to the intended debug points.
   - Prefer tiles after `TLOAD`, `TMOV`, `TPOP`, `TPUSH`, `TCVT`, `TMATMUL`, or final store-prep steps.
   - Avoid spraying `TPRINT` on every temporary tile.
   - Keep print placement reproducible and easy to explain.
5. Generate `launch.cpp`.
   - Include `kernel.cpp`.
   - Expose one thin `Launch...(...)` wrapper.
   - Mirror the generated kernel argument order exactly.
   - Keep all business logic out of `launch.cpp`.
6. Generate `main.cpp`.
   - Build deterministic host inputs.
   - Allocate/copy device buffers.
   - Launch the kernel and synchronize.
   - If value validation is required, also copy outputs back and compare.
7. Choose the reference format.
   - Small, human-readable debug prints: write `expected_tprint_reference.md`.
   - Large tensors or many prints: use a numpy-based reference path instead of a giant markdown dump.

## Golden selection rules
Use `expected_tprint_reference.md` when all of these hold:
- the printed shapes are small enough to inspect by eye
- the print count is limited
- the value pattern is stable and worth reviewing in text

Use numpy-based reference generation when any of these hold:
- shapes are large
- multiple `TPRINT` blocks would create noisy markdown
- the value pattern is derived and easier to compute than to hand-maintain

For text references:
- include dtype, layout, shape, and valid shape when the output format exposes them
- explicitly note when logs from multiple subblocks may interleave
- organize the reference by printed tile identity, not by guessed runtime ordering alone

## Output contract
The final harness should usually contain:
- `kernel.cpp`
- `launch.cpp`
- `main.cpp`

Add one of these depending on scale:
- `expected_tprint_reference.md`
- a numpy-based reference script and, if needed, a compare helper

## Guardrails
- Do not rewrite the `.pto` unless the user explicitly asks for IR changes.
- Start from PTOAS-generated `kernel.cpp`; do not hand-author the whole kernel from scratch.
- Preserve function names and argument order across `kernel.cpp`, `launch.cpp`, and `main.cpp`.
- Keep `launch.cpp` thin.
- Put host input construction and checks in `main.cpp`, not in `launch.cpp`.
- When adding `TPRINT`, prefer the smallest tile that still answers the debugging question.
- When a case already ships with a textual reference, treat it as the first-choice golden unless it has become too large to maintain.

## Reference pattern
For the concrete `TPushTPop/test7` pattern and file roles, read `references/test7_pattern.md`.
