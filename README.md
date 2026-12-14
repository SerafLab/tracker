# EasyTrack

An offline-first PWA for tracking personal projects on kanban boards: flat hunting, renovations, paperwork — anything with stages, agreements and next steps.

**[Live demo](https://seraflab.github.io/tracker/)** · [Русская версия](README.ru.md)

![EasyTrack board on desktop](docs/screenshots/board-desktop.png)

<img src="docs/screenshots/board-mobile.png" alt="EasyTrack board on a phone" width="260">

EasyTrack is a pet project built to practise the full product cycle with AI coding agents and spec-driven development: from product discovery and design to a published, installable app with a strict quality gate.

## Features

- **Projects and boards.** A catalogue of projects; each project is a board with its own statuses (or a preset status set) and cards.
- **Cards with history.** Description with clickable links, a dated note history for agreements and next steps, *important* / *urgent* flags that order the column.
- **Drag and drop** for cards on desktop and touch, with keyboard and menu alternatives.
- **Offline and installable.** Data lives in IndexedDB; after the first visit the app opens and saves changes without a network. Updates are offered, never forced.
- **Backup and restore** of all data to a versioned JSON file, validated before it replaces anything.
- **English and Russian** interface, two colour themes, responsive from 320 px phones to desktop.
- **Agent tools.** The board exposes typed [WebMCP](https://developer.chrome.com/docs/ai/webmcp/imperative-api) tools, so an AI agent in a supporting browser can read and edit cards in the open tab.

Data never leaves the browser: there is no backend and no account.

## Tech stack

React 19 · TypeScript · Vite · Zustand · Dexie (IndexedDB) · Zod · React Router · i18next · dnd-kit · vite-plugin-pwa (Workbox)

Quality: Vitest + Testing Library, Playwright, oxlint (type-aware), stylelint, `tsc -b`. Hosting: GitHub Pages via GitHub Actions.

## How it is built

- **Spec-driven development with [OpenSpec](https://github.com/Fission-AI/OpenSpec).** Every feature starts as a change proposal with design, delta specs and tasks. Current requirements live in [`openspec/specs/`](openspec/specs); about 50 completed changes are kept in [`openspec/changes/archive/`](openspec/changes/archive) as a decision trail.
- **Architecture decisions** are recorded as [ADRs](docs/adr), for example [local-first on GitHub Pages](docs/adr/0001-static-local-first-github-pages.md) and [versioned backups](docs/adr/0002-indexeddb-and-versioned-backups.md).
- **Layered feature module.** `src/features/project-board` is split into `domain → application → infrastructure / state → presentation`; [`scripts/check-architecture.mjs`](scripts/check-architecture.mjs) fails the build on imports that break the layering.
- **One quality gate.** `npm run check` runs lint, type checks, the architecture check, unit and component tests, a production build and Playwright end-to-end tests (offline reopen, service-worker updates, drag and drop, backup round trips, several viewports). The same command runs in the pre-push hook and in CI; a pull request merges only when it passes.
- **AI agents with guardrails.** Claude Code and Codex implement changes in separate worktrees and pull requests. Each PR gets a clean-context review and a second review by a model from another family. Changes to risky paths (storage schema, backup format, service worker, CI, agent rules) are listed by [`scripts/risk-paths.mjs`](scripts/risk-paths.mjs) and need a human `human-approved` label before merge. Agent rules: [`AGENTS.md`](AGENTS.md), [`REVIEW.md`](REVIEW.md).

## Repository map

| Path | Contents |
|---|---|
| [`src/`](src) | Application code: `app/` (shell, PWA, backup, settings, WebMCP), `features/project-board/` (the domain), `ui/` (shared components), `i18n/` |
| [`e2e/`](e2e) | Playwright end-to-end tests |
| [`scripts/`](scripts) | Architecture, contrast and risk-path checks, review helpers |
| [`openspec/`](openspec) | Current specs and the archive of completed changes |
| [`docs/`](docs) | Product vision and roadmap, ADRs, technical plan, design QA records, agent notes |
| `PRODUCT.md`, `DESIGN.md` | Product context and the implemented design system (read by the design skill) |
| `GLOSSARY.md` | Domain vocabulary |
| `AGENTS.md`, `REVIEW.md` | Rules for AI agents and for code review |

## Getting started

Requires Node.js 24 (see `.nvmrc`).

```bash
npm ci
npm run dev
```

Production build and preview (the app is served under `/tracker/`):

```bash
npm run build
npm run preview
```

Full check, as in CI (install Chromium for Playwright once):

```bash
npx playwright install chromium
npm run check
```

To run checks in parallel worktrees, give each its own port: `E2E_PORT=4391 npm run check`.

## License

[MIT](LICENSE)
