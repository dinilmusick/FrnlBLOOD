# FrnlBLOOD Parity Matrix (vs. `dinilmusick/FrnlTS@3fcd094`)

| TypeScript Area (`FrnlTS`) | Blood Module (`FrnlBLOOD`) | Blood Ecosystem Replacement / Integration | Status |
| --- | --- | --- | --- |
| `src/runtime/semantic*` | `frnl_blood.semantic` | Native Blood | Parity |
| `src/runtime/presentation*`, `surface` | `frnl_blood.surface`, `frnl_blood.runtime` | Native Blood; pair with `anomalyco/blood` `pkg/ui` (native GPU UI) & `orhun/batatui` (TUI) | Parity |
| `src/runtime/accessibility.ts` | `frnl_blood.accessibility` | Native Blood (WCAG 2.1 contrast & focus/ARIA audit) | Parity |
| `src/runtime/orchestration.ts`, `libraries.ts`, `dependencies.ts` | `frnl_blood.orchestration` | Native Blood | Parity |
| `packages/validate/*` | `frnl_blood.validate` | Native Blood | Parity |
| `src/react/*` (React hook bindings) | Platform UI target | `anomalyco/blood-web` (SSG/SSR/islands/SPA) & `anomalyco/blood` `pkg/ui` | Ecosystem |
| `packages/cli/*` | CLI generator | `elcoosp/aorte` (Blood CLI experience layer) | Ecosystem |
