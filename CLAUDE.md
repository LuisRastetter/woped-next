# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

WoPeD Next is a browser-based Petri net editor and workflow analysis tool — a Vue.js 3 SPA reimplementing the legacy Java Swing WoPeD application. It has no backend; all state lives in the browser and files are exported locally.

## Commands

```bash
npm run dev           # Vite dev server at http://localhost:5173
npm run build         # Production build to /dist
npm run preview       # Preview production build
npm run test          # Vitest in watch mode
npm run test:run      # Run tests once (CI)
npm run test:coverage # Tests with coverage report
docker compose up --build  # Production stack at http://localhost:8080
```

Run a single test file: `npx vitest run src/__tests__/petriNet.store.test.ts`

## Architecture

**State layer** — Pinia stores in `src/stores/`:
- `petriNet` — all net data, viewport, selection, undo/redo history, multi-net support
- `config` — theme, language, editor settings (persisted to localStorage)
- `tokenGame` — current marking, enabled transitions, step statistics
- `simulation` — simulation config, results, resource allocation

**Canvas layer** — `src/components/canvas/` renders Petri net elements via Konva.js (vue-konva). Components here read directly from the `petriNet` store and should use Konva's native `visible` property instead of `v-if` on `v-layer`/`v-group`.

**Service layer** — `src/services/` holds all business logic decoupled from Vue:
- `file/` — PNML (XML) and JSON import/export, SVG/PNG image export
- `analysis/` — soundness checking, workflow structure validation, process metrics
- `simulation/SimulationEngine.ts` — discrete-event simulation (DES) with time models and resource allocation
- `templates/` — educational example nets

**Type definitions** live in `src/types/`; runtime validation uses Zod schemas from `src/utils/schemas.ts`.

**Data model** — A `PetriNet` holds flat arrays of `Place`, `Transition`, `Arc`, `Operator` (AND/XOR split/join workflow operators), and `SubProcess` (references a nested `PetriNet` by `subNetId`). Arcs connect Place↔Transition (never Place→Place or Transition→Transition). Arc weights ≥ 1. All IDs generated with `nanoid()`.

**Subprocess navigation** — The editor supports hierarchical nets. `store.navigateToSubProcess(id)` and `store.navigateUp()` switch the active net context. The breadcrumb nav in `src/components/editor/` reflects the current depth.

## Key Conventions

**All UI text must be translated.** Add new keys to both `src/i18n/locales/en.ts` and `de.ts`. In templates use `$t('key')`, in scripts use `const { t } = useI18n()`.

**No hardcoded colors.** Use CSS variables: `var(--color-bg)`, `var(--color-text)`, `var(--color-border)`, `var(--color-primary)`. Dark mode is applied via `data-theme="dark"` on `<html>`.

**Vue components** use `<script setup lang="ts">` (Composition API). Extract store reactive refs with `storeToRefs()`. For nested store state (e.g., `store.editor.showGrid`), expose it via a store getter or use `computed(() => store.$state.editor.showGrid)` — direct `storeToRefs` on nested objects loses reactivity.

**Service pattern** — simple services export a singleton object; stateful services (like `SimulationEngine`) are classes instantiated per-run. Services throw on error; components catch and display feedback.

**Reactivity with vue-konva** — avoid `v-if` on Konva layers/groups; use the `visible` config property via a computed object instead.

**Git** — commit and push only with explicit user permission.
