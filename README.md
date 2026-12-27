# FrnlBLOOD

Native **Blood** (`.blood`) variant of the Skipo **Frnl** headless semantic frontend runtime (`Gut -> Krnl -> Frnl -> Kloks -> Floks -> Skipo`).

## Modules

- `frnl_blood.semantic` — Headless semantic `Runtime` (states, transitions, event dispatch, active theme, snapshots, and deterministic interpolation curves).
- `frnl_blood.surface` — Mounted UI control descriptors (`Click`, `Input`, `Change`), parent-child hierarchy cycle detection, accessibility guards, and stable `FRNL_SURFACE_*` error codes.

## Verification

```sh
blood check
blood test
```
