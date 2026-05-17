# AGENTS.md

This file provides project context for AI coding tools (Claude Code, Codex CLI, GitHub Copilot, Cursor). Read this before making any changes to the codebase.

## Project Overview

**WoPeD Next** is a browser-based Petri net editor and workflow analysis tool — a Vue.js 3 SPA reimplementing the legacy Java Swing WoPeD application. It is developed as a DHBW student project.

- No backend — all state lives in the browser, files are exported locally
- Live demo deployed to GitHub Pages via CI/CD
- Primary users: students and researchers working with Petri net models

## Repository Structure

```
woped-next/
├── src/
│   ├── components/         # Vue UI components (grouped by feature)
│   │   ├── canvas/         # Konva.js canvas elements (Place, Transition, Arc, Operator, SubProcess)
│   │   ├── editor/         # Main editor shell, toolbar, properties panel, breadcrumb nav
│   │   ├── analysis/       # Analysis results panel
│   │   ├── simulation/     # Quantitative simulation panel
│   │   ├── token-game/     # Token game controls and statistics
│   │   ├── file/           # Import/export UI
│   │   ├── settings/       # Settings dialog
│   │   └── resources/      # Resource management UI
│   ├── stores/             # Pinia state management
│   │   ├── petriNet.ts     # Net data, viewport, selection, undo/redo, multi-net
│   │   ├── config.ts       # Theme, language, editor settings (localStorage)
│   │   ├── tokenGame.ts    # Token marking, enabled transitions, statistics
│   │   └── simulation.ts   # Simulation config, results, resources
│   ├── services/           # Business logic (no Vue dependencies)
│   │   ├── file/           # PNML/JSON import-export, SVG/PNG image export
│   │   ├── analysis/       # Soundness checking, metrics, workflow validation
│   │   ├── simulation/     # Discrete-event simulation engine, XES export
│   │   └── templates/      # Educational example nets
│   ├── types/              # TypeScript interfaces (petri-net.ts, simulation.ts, etc.)
│   ├── utils/              # Helpers: geometry, routing, validation, layout, commands
│   ├── composables/        # Reusable Vue composition functions
│   ├── i18n/               # vue-i18n setup + locales/en.ts + locales/de.ts
│   └── __tests__/          # Vitest unit tests
├── .cursor/
│   ├── rules/              # Cursor IDE rules (always read these for Cursor users)
│   └── skills/             # Cursor Skills for automated workflows
├── .github/
│   ├── workflows/          # CI/CD pipelines
│   └── ISSUE_TEMPLATE/     # Structured issue templates
├── docs/                   # Architecture docs, migration guides, learning resources
├── CLAUDE.md               # Claude Code specific instructions
└── AGENTS.md               # This file — universal AI context
```

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Vue.js 3 (Composition API, `<script setup>`) |
| Build | Vite |
| State | Pinia |
| Canvas | Konva.js + vue-konva |
| i18n | vue-i18n (EN/DE) |
| Styling | Tailwind CSS v4 + CSS custom properties |
| Validation | Zod |
| ID generation | nanoid |
| Utilities | @vueuse/core |
| Testing | Vitest + @vue/test-utils + happy-dom |
| Deployment | Docker (nginx) + GitHub Pages |

## Commands

```bash
npm run dev           # Dev server at http://localhost:5173
npm run build         # Production build to /dist
npm run test:run      # Run all tests once (use this in CI)
npm run test          # Watch mode
npm run test:coverage # Coverage report
docker compose up --build  # Production stack at http://localhost:8080
```

Run a single test file:
```bash
npx vitest run src/__tests__/petriNet.store.test.ts
```

## Coding Conventions

### Translations (mandatory)
All UI text must be translated. Never use hardcoded strings in templates or scripts.

```typescript
// In templates
{{ $t('toolbar.addPlace') }}

// In scripts
const { t } = useI18n()
const label = t('toolbar.addPlace')
```

Always add new keys to **both** `src/i18n/locales/en.ts` **and** `src/i18n/locales/de.ts`.

### Theming (mandatory)
Never hardcode colors. Use CSS custom properties:

```css
background: var(--color-bg);
color: var(--color-text);
border-color: var(--color-border);
accent-color: var(--color-primary);
```

Dark mode is controlled via `data-theme="dark"` on `<html>`. It is applied automatically — do not add manual dark mode logic.

### Vue Components
```vue
<script setup lang="ts">
import { computed } from 'vue'
import { storeToRefs } from 'pinia'
import { useI18n } from 'vue-i18n'
import { usePetriNetStore } from '@/stores/petriNet'

const { t } = useI18n()
const store = usePetriNetStore()
const { net, selectedIds } = storeToRefs(store)
</script>
```

For nested store state (e.g. `store.editor.showGrid`), use a getter or `computed(() => store.$state.editor.showGrid)` — direct `storeToRefs` on nested objects loses reactivity.

### Konva / Canvas Components
- Place canvas components in `src/components/canvas/`
- Use `visible` config property instead of `v-if` on `v-layer`/`v-group`
- Pass all Konva config via a single computed object

### Services
- Simple services: export a singleton object
- Stateful services (e.g. `SimulationEngine`): export a class, instantiate per run
- Services throw on error — components catch and show user feedback

### IDs
Always generate element IDs with `nanoid()`:
```typescript
import { nanoid } from 'nanoid'
const id = nanoid()
```

## Data Model

```typescript
interface PetriNet {
  id: string
  name: string
  places: Place[]
  transitions: Transition[]
  arcs: Arc[]
  operators: Operator[]      // AND/XOR split/join workflow operators
  subProcesses: SubProcess[] // Nested hierarchical nets
}
```

**Arc invariant:** Arcs always connect Place↔Transition (or Operator/SubProcess). Never Place→Place or Transition→Transition. Arc weights ≥ 1.

**Subprocess navigation:** `store.navigateToSubProcess(id)` / `store.navigateUp()` switch the active net context.

**Operator types:** `AND_SPLIT`, `AND_JOIN`, `XOR_SPLIT`, `XOR_JOIN`, and combined variants.

## Git Workflow

### Branch naming
```
feature/short-description
fix/short-description
improvement/short-description
auto-mate/issue-{number}     # created by auto-mate action
```

### Commit messages
```
feat: add XOR split operator to toolbar
fix: arc routing ignores waypoints on reload
improvement: reduce canvas re-renders on token game step
docs: update architecture overview
```

Reference issues in fix commits:
```
fix: token count overflows on large nets (fixes #42)
```

### Pull Requests
- Title: short imperative sentence (max 70 chars)
- Body: summary bullets + test plan checklist
- CI must pass before merging

## Testing

Tests live in `src/__tests__/`. Use Vitest with happy-dom environment.

```typescript
import { describe, it, expect, beforeEach } from 'vitest'
import { setActivePinia, createPinia } from 'pinia'
import { usePetriNetStore } from '@/stores/petriNet'

describe('petriNet store', () => {
  beforeEach(() => {
    setActivePinia(createPinia())
  })

  it('adds a place', () => {
    const store = usePetriNetStore()
    store.addPlace({ x: 100, y: 100 })
    expect(store.net.places).toHaveLength(1)
  })
})
```

Write or update tests for every bug fix and new feature.

## For Cursor Users

See `.cursor/rules/` for detailed per-topic conventions and `.cursor/skills/` for step-by-step workflow automations:

| Skill | Purpose |
|-------|---------|
| `create-feature` | Scaffold a new feature end-to-end |
| `create-component` | Create a Vue component with all conventions applied |
| `fix-issue` | Read a GitHub issue and implement the fix |
| `add-api-endpoint` | Add a backend route with types and tests |

## GitHub MCP

To enable AI agents to read issues and create PRs directly, configure the GitHub MCP server in `.cursor/mcp.json`. Each developer needs a personal GitHub PAT with `repo` scope stored as `GITHUB_TOKEN` in their shell environment (e.g. `~/.zshrc`).

## auto-mate

Adding the `auto-mate` label to a GitHub issue triggers the Codex CLI to implement it automatically and open a PR. The generated PR always requires human review before merging. Only maintainers should assign this label.
