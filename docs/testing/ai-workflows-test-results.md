# AI-Workflows Testprotokoll

**Issue:** woped-next#10 — Testing AI-Workflows (Epic 2: Quality Assurance & CI/CD)  
**Datum:** 2026-05-17  
**Bearbeiter:** LuisRastetter  
**Status:** Teilweise abgeschlossen — offene Punkte als Follow-up-Issues erfasst

---

## Zusammenfassung

| Komponente | Status | Ergebnis |
|---|---|---|
| AGENTS.md Review | ✅ Getestet | Inhaltlich korrekt und vollständig — eine Lücke dokumentiert |
| CI-Pipeline auf PRs | ✅ Getestet | Tests und Build laufen korrekt; TS-Check temporär deaktiviert |
| GitHub MCP Konfiguration | ✅ Geprüft | Config vorhanden, Setup-Anleitung in AGENTS.md verifiziert |
| Cursor Skills | ❌ Nicht implementiert | Follow-up-Issue erfasst |
| GitHub Issue-Templates | ❌ Nicht implementiert | Follow-up-Issue erfasst |
| auto-mate Action | ❌ Nicht implementiert | Außerhalb Scope dieses Tickets |

---

## 1. AGENTS.md Review

**Getestet durch:** Claude Code (claude-sonnet-4-6) — AI-Tool-Verifikation gemäß Acceptance Criteria  
**Hinweis:** Ein zweites Tool wie Cursor wurde zum Testen im ersten Schritt nicht verwendet.  
**Ergebnis:** ✅ Bestanden mit einer dokumentierten Lücke

### Geprüfte Bereiche

| Bereich | Befund |
|---|---|
| Projektbeschreibung | ✅ Korrekt: browser-basierte SPA, kein Backend, lokaler Dateiexport |
| Repository-Struktur | ✅ Entspricht dem tatsächlichen Aufbau unter `src/` |
| Tech-Stack | ✅ Vollständig und aktuell (Vue 3, Pinia, Konva, vue-i18n, Zod, Vitest) |
| Befehle (`npm run ...`) | ✅ Alle Befehle stimmen mit `package.json` überein |
| Coding-Konventionen | ✅ i18n, CSS-Variablen, `<script setup>`, Konva-Patterns, Service-Pattern dokumentiert |
| Datenmodell | ✅ `PetriNet`, `Place`, `Transition`, `Arc`, `Operator`, `SubProcess` korrekt beschrieben |
| Git-Workflow | ✅ Branch-Naming, Commit-Format, PR-Format vollständig |
| Test-Setup | ✅ Vitest + happy-dom, Beispielmuster vorhanden |
| Cursor-Referenzen | ✅ Verweis auf `.cursor/rules/` und `.cursor/skills/` vorhanden |
| GitHub MCP Setup | ✅ PAT-Anleitung und Konfigurationsverweis vorhanden |

### Dokumentierte Lücke

> **⚠️ TypeScript-Check-Status fehlt in AGENTS.md**
>
> Die CI-Pipeline hat den `typecheck`-Schritt aktuell auskommentiert, weil ~37 bestehende TS-Fehler im Projekt existieren. AGENTS.md erwähnt den TypeScript-Check als Teil der CI, ohne auf diesen Sonderstatus hinzuweisen. Neue Contributor (Mensch oder AI-Agent) könnten annehmen, dass `npm run typecheck` sauber durchläuft.
>
> **Empfehlung:** Hinweis in AGENTS.md ergänzen, solange die TS-Fehler nicht behoben sind. Alternativ: TS-Fehler beheben und den Check in CI wieder aktivieren.

---

## 2. CI-Pipeline auf PRs

**Ergebnis:** ✅ Bestanden

### Testdurchläufe

#### PR #1 — Erstinbetriebnahme
- **Titel:** `ci: Tests und Build bei Pull Requests`
- **Gemergt:** 2026-05-16
- **CI-Ergebnis:** ✅ Tests und Build erfolgreich

#### PR #2 — Verifikationstest (absichtlich fehlschlagend)
- **Titel:** `test(ci): verify CI fails on broken test`
- **Gemergt:** 2026-05-16
- **Ablauf:**
  1. PR mit absichtlich brechendem Test geöffnet → CI-Run **rot** (failure) ✅
  2. Fehler behoben, Test entfernt → CI-Run **grün** (success) ✅
  3. PR erst nach grünem CI gemergt ✅

### Aktueller Stand CI-Jobs

| Job | Status |
|---|---|
| `npm run test:run` | ✅ Aktiv und pflichtmäßig |
| `npm run build` | ✅ Aktiv und pflichtmäßig |
| `npm run typecheck` | ⚠️ Auskommentiert — `TODO` im Workflow vermerkt |

**Datei:** [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)

---

## 3. GitHub MCP Konfiguration

**Ergebnis:** ✅ Konfiguration vorhanden und korrekt

### Geprüfte Punkte

- **Datei:** [`.cursor/mcp.json`](../../.cursor/mcp.json) — vorhanden
- **Server:** `@modelcontextprotocol/server-github` via `npx -y` — korrekte Konfiguration
- **Token:** Wird aus Umgebungsvariable `GITHUB_TOKEN` gelesen — kein Hardcoding ✅
- **AGENTS.md:** Enthält Anleitung zur PAT-Erstellung (Scope: `repo`) ✅

**Hinweis:** Ein direkter End-to-End-Test (Agent liest Issue → erstellt PR) ist nur innerhalb von Cursor durchführbar und wurde in diesem Protokoll nicht ausgeführt. Die Konfiguration ist strukturell korrekt.

---

## 4. Cursor Skills

**Ergebnis:** ❌ Nicht implementiert

Das Verzeichnis `.cursor/skills/` existiert nicht. Die geplanten Skills (`create-feature`, `create-component`, `fix-issue`, `add-api-endpoint`) wurden noch nicht erstellt.

**Grund:** Implementierung steht noch aus — gehört zu Issue #3 (Cursor Skills & Rules definieren).

→ Keine gesonderten Follow-up-Issues notwendig, da bereits als offenes Ticket erfasst.

---

## 5. GitHub Issue-Templates

**Ergebnis:** ❌ Nicht implementiert

Das Verzeichnis `.github/ISSUE_TEMPLATE/` existiert nicht. Die drei YAML-Templates (`bug_report.yml`, `feature_request.yml`, `improvement.yml`) wurden noch nicht erstellt.

**Grund:** Implementierung steht noch aus — gehört zu Issue #4 (GitHub Issue Templates).

→ Ebenfalls bereits als offenes Ticket erfasst.

---

## 6. auto-mate Action

**Ergebnis:** ❌ Nicht implementiert

Die Datei `.github/workflows/auto-mate.yml` existiert nicht. Das `OPENAI_API_KEY`-Secret ist im Repository ebenfalls nicht konfiguriert.

**Grund:** Außerhalb des Scope von Ticket #10 — wird in Issue #5 (Proof of Concept: auto-mate) behandelt.

---

## Offene Punkte

| # | Beschreibung | Zugehöriges Issue |
|---|---|---|
| 1 | Cursor Skills implementieren | #3 |
| 2 | GitHub Issue-Templates anlegen | #4 |
| 3 | auto-mate Action implementieren | #5 |
| 4 | TypeScript-Fehler beheben, TS-Check in CI reaktivieren | Kein Issue — empfohlen |
| 5 | AGENTS.md: Hinweis zu deaktiviertem TS-Check ergänzen (bis #4 behoben) | Kein Issue — klein |

---

## Definition of Done — Abgleich

| Kriterium | Status |
|---|---|
| Pull Request erstellt | Ausstehend — wird mit diesem Dokument erstellt |
| Tests / Abnahmetests durchgeführt | ✅ Soweit möglich für implementierte Komponenten |
| Code reviewed | Ausstehend |
| Merged | Ausstehend |
