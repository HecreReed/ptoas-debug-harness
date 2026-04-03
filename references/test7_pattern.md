# test7 Pattern

This reference captures the structure of `test/samples/TPushTPop/test7` from branch `tpush-tpop-test6-scope3-20260402` at https://github.com/KurrinQu/PTOAS.

## Files and roles
- `scope3_incore_0_incore_0.pto`
  - Raw PTO IR.
  - This is the source input for `ptoas`.
- `kernel.cpp`
  - Generated from the `.pto` by `ptoas`.
  - The checked-in version includes extra `TPRINT` calls that were not present in the raw `.pto`.
- `launch.cpp`
  - Thin launcher that includes `kernel.cpp`, declares one `__global__` wrapper, and exposes one `Launch...(...)` function.
- `main.cpp`
  - Builds deterministic host data, allocates ACL buffers, copies inputs, launches the kernel, synchronizes, copies outputs back, and optionally compares against a golden result.
- `expected_tprint_reference.md`
  - Human-readable golden for the inserted `TPRINT` sequence.
  - Suitable because the printed tiles are still explainable in text.

## Observed shape of the test7 flow
1. `ptoas` lowers one `.pto` module into `kernel.cpp` with separate AIC and AIV functions.
2. Manual debug instrumentation adds `TPRINT` to selected vector-side tiles.
3. `launch.cpp` wraps the AIC/AIV pair in a single kernel entry.
4. `main.cpp` prepares fixed inputs and makes the printed values interpretable.
5. `expected_tprint_reference.md` documents what each `TPRINT` should show.

## What to imitate from test7
- Keep the `.pto` as the raw source artifact.
- Treat `kernel.cpp` as generated code with targeted debug edits.
- Keep launch glue minimal.
- Make host input formulas simple enough that printed tensors can be reasoned about.
- Use markdown reference only when the printed content is still human-reviewable.

## When to diverge
Prefer numpy-based golden generation instead of markdown when:
- the print volume becomes too large
- values are derived through many stages
- multiple subblocks or loops make a text golden too noisy to maintain
