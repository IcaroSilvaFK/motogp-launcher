# HLD: how the MotoGP Mod Launcher is developed

High-level design of the **development process**: who does what, how a demand becomes merged code, and how BDD, TDD and Clean Architecture are enforced. The product architecture is summarized only as far as the process depends on it. Rules live in [CLAUDE.md](../CLAUDE.md); gate details in [validation-workflow.md](validation-workflow.md).

## 1. At a glance

| Item | Value (snapshot 2026-12-09) |
|------|------------------------------|
| Period | 2026-11-18 (design doc) → 2026-11-27 (last merge on `dev`) |
| Merged PRs | 90 |
| Gherkin `.feature` files | 89 (49 Rust, 40 frontend) |
| Gherkin scenarios | 616 |
| Rust `#[test]` functions | ~1,480 |
| Frontend `it`/`test` cases | ~710 (plus bound BDD scenarios) |
| Coverage gate | ≥ 90% domain/application, ≥ 80% overall |
| Who writes the code | Claude agents only (PO, Coordinator, devs, QA); the human sets goals and reviews outcomes |

## 2. Product architecture (what the process builds)

Three deliverables, all in Clean Architecture with dependencies pointing inward.

```mermaid
flowchart LR
  subgraph Desktop["Desktop app (Tauri 2, Windows)"]
    UI["React 19 + TS<br/>src/ui"] --> APP_FE["src/application<br/>hooks, use cases, ports"]
    APP_FE --> DOM_FE["src/domain<br/>pure types/rules"]
    INFRA_FE["src/infrastructure<br/>Tauri invoke()"] --> APP_FE
    INFRA_FE -- IPC --> CMD["src-tauri<br/>thin #[tauri::command]s"]
    CMD --> APP_RS["crates/application<br/>use cases + port traits"]
    CMD --> INFRA_RS["crates/infrastructure<br/>fs, zip, steam, http"]
    INFRA_RS --> APP_RS --> DOM_RS["crates/domain<br/>entities, rules"]
  end
  subgraph Server["Community server (server/)"]
    API["api (axum 0.8)"] --> S_APP["application"] --> S_DOM["domain"]
    S_INFRA["infrastructure (sqlx + SQLite)"] --> S_APP
  end
  INFRA_RS -- HTTPS --> API
  CI["GitHub Actions"] -- NSIS/MSI + latest.json --> REL["GitHub Release<br/>(auto-update)"]
```

The layering is not just a convention:

- **Rust:** each layer is its own crate, so an outward dependency does not compile. `src-tauri/tests/architecture.rs` also reads `cargo metadata` and fails if a crate depends outward.
- **Frontend:** `eslint-plugin-boundaries` fails lint when, for example, `ui` imports `infrastructure`.

## 3. Roles: a multi-agent team

```mermaid
flowchart TB
  USER(["User (product owner)"]) <--> PO["PO — main chat<br/>Opus"]
  PO -- "issue + demand" --> CO["Coordinator (1 per issue)<br/>elaborates task + Gherkin"]
  CO -- "task" --> DEV["Dev agents<br/>Sonnet (TDD)"]
  CO -- "visual task" --> UX["ui-designer<br/>Opus (TDD)"]
  DEV --> QA["QA agents<br/>Haiku (gates + BDD)"]
  UX --> QA
  QA -- "fail report" --> CO
  QA -- "pass" --> PO
  PO -- "commit, rebase, PR, merge, close" --> GH[("GitHub")]
```

| Role | Model | Responsibility | Never does |
|------|-------|----------------|------------|
| PO | Opus (main chat) | Talks to the user, classifies size, opens issues, integration check, commits, PR, merge, closes issue | Implements complex tasks |
| Coordinator | inherits | Context, scope, contracts, Gherkin, file list; routes QA failures to new devs | Writes code |
| Dev | Sonnet | One task, TDD in the issue worktree, hands to QA | Commits |
| ui-designer | Opus | Visual redesigns, tokens, usability in `src/ui` (same TDD rules) | Copies other brands |
| QA | Haiku | Gates on impacted parts, completes BDD scenarios, verifies acceptance | Fixes code |

Cheap models do the repetitive work (Sonnet codes, Haiku checks); the expensive model plans and integrates.

### Size decides the process (since 2026-11-26)

```mermaid
flowchart LR
  D{"Demand"} -->|Trivial: copy, docs, config, one-liner| T["PO edits on a branch → PR → merge on green CI"]
  D -->|Simple: one layer/crate, no new port/IPC| S["Issue + Gherkin by PO → 1 dev (TDD + gates) → CI"]
  D -->|Complex: cross-layer, new port/IPC, session state, design decision| C["Full pipeline: Coordinator → devs → QA → PO"]
```

When unsure, pick the smaller size; CI still guards the merge. This was introduced after the full pipeline proved too slow and costly for small changes.

## 4. Demand-to-merge flow

```mermaid
sequenceDiagram
  autonumber
  actor U as User
  participant PO
  participant GH as GitHub
  participant CO as Coordinator
  participant DEV as Dev (Sonnet)
  participant QA as QA (Haiku)
  participant CI as GitHub Actions
  U->>PO: request (Portuguese)
  PO->>GH: gh issue create (English)
  PO->>CO: demand
  CO->>GH: task: context, scope, contracts, Gherkin
  CO->>DEV: task in .worktrees/<issue> (branch from dev)
  DEV->>DEV: Red → Green → Refactor
  DEV->>QA: hand-off (no commit)
  alt gate or scenario fails
    QA->>CO: failure report
    CO->>DEV: new dev, fix task
  else all green
    QA->>PO: approved
  end
  PO->>PO: commit, rebase on origin/dev, integration gate
  PO->>GH: push + PR to dev ("Closes #N", Cost section)
  GH->>CI: Rust core, Frontend, Server, Windows build
  CI-->>PO: green
  PO->>GH: merge --delete-branch, close issue, remove worktree
  PO->>U: report
```

Key decisions in this flow:

- **One branch and one worktree per unit of work** (`.worktrees/<issue>`), so up to 10 agents work in parallel without touching each other's files.
- **Integration check before every push:** QA approved the branch against an older `dev`; the PO rebases and reruns a cheap gate (`cargo check --workspace --all-targets`, the touched crates' tests, `tsc` + frontend tests) to catch breaks like a new enum variant hitting another issue's exhaustive `match`.
- **Shared registration points are serialized:** migrations, router routes, `AppState` fields, Tauri command lists and IPC error mappings collide on every rebase, so features that add them run one after another or stack on a small wiring PR.
- **Every PR ends with a Cost section:** tokens and wall-clock time summed over every agent that worked on it.

## 5. BDD: behavior first

Every issue carries Gherkin acceptance criteria, and **every scenario becomes an executable test**. A scenario that cannot be tested means the issue is badly defined and goes back to the Coordinator.

```gherkin
Feature: Install mod
  Scenario: A valid mod is added to the library
    Given the user has an active profile
    When they import the file "mod.zip"
    Then the mod appears in the library
    And the library.json file is updated
```

```mermaid
flowchart LR
  G["Gherkin in the issue"] --> F1["crates/*/tests/features/*.feature<br/>server/api/tests/features"]
  G --> F2["tests/features/frontend/*.feature"]
  F1 --> R1["cucumber crate<br/>steps in tests/bdd/*.rs<br/>cargo test --test features"]
  F2 --> R2["@amiceli/vitest-cucumber<br/>src/ui/__tests__/*.feature.test.tsx<br/>Testing Library"]
  R1 --> T["Traceability table<br/>scenario → test<br/>(validation-workflow.md)"]
  R2 --> T
```

How it is kept honest:

- **Scenarios live at the layer they describe.** Domain rules run against pure types, application scenarios against fake ports (fake clock, fake repository, no disk), infrastructure scenarios against temp directories, and UI scenarios against rendered React components.
- **Strict binding on the frontend.** A scenario added or renamed without step code, a step never called, or step code for a removed scenario fails the suite. Hand-written Vitest tests must not duplicate a bound scenario.
- **Traceability.** Each issue's section in [validation-workflow.md](validation-workflow.md) maps every scenario to the tests that prove it, including edge cases added by QA (ZIP bombs, accented Windows paths like `Usuário Padrão`, failed atomic writes).

## 6. TDD: Red → Green → Refactor

```mermaid
flowchart LR
  R["RED<br/>write the test,<br/>see it fail for the right reason"] --> G["GREEN<br/>minimum code<br/>to pass"]
  G --> RF["REFACTOR<br/>clean up,<br/>tests stay green"]
  RF --> R
```

- The test always comes before the code; QA rejects code without a test that drove it.
- Tests check **behavior, not implementation**, with as few mocks as possible: Rust ports are faked by hand-written in-memory adapters (no mocking crate); the frontend uses `vi.mock` only at a few module boundaries.
- Hard-to-test edges are made injectable instead of skipped (Windows registry reader, clock, process inspector), so no test touches the real registry, starts the real game or sleeps.
- Coverage limits live in `tooling/coverage-thresholds.json` and are shared by Vitest, the Rust coverage script and the BDD checks. The only exclusions are composition roots that need a real window (`main.rs`, `bootstrap.rs`, `main.tsx`).

## 7. Quality gates

| # | Gate | Rust | Frontend |
|---|------|------|----------|
| 1 | Formatting | `cargo fmt --check` | `prettier --check` |
| 2 | Lint | `clippy -D warnings` | ESLint |
| 3 | Types | compiler | `tsc --noEmit` |
| 4 | Unit tests (TDD) | `cargo test` | `vitest run` |
| 5 | BDD | `cargo test --test features` | vitest-cucumber |
| 6 | Architecture | `tests/architecture.rs` (cargo metadata) | eslint-plugin-boundaries |
| 7 | Coverage | `cargo llvm-cov` + check script | `vitest --coverage` |
| 8 | Acceptance | every Gherkin scenario has a passing test | same |

**Local vs CI split (since 2026-11-26):** locally, devs and QA run gates **only on the impacted parts** (`cargo test -p <crate>`, `vitest related <files>`, clippy on touched crates) and never coverage. CI ([validacao.yml](../.github/workflows/validacao.yml)) runs everything on everything and is the only merge gate, enforced by branch protection (PR required, `Rust core` and `Frontend` checks required, no force-push, applies to admins).

## 8. Branches and delivery

```mermaid
flowchart LR
  F["feat/N-slug<br/>fix/N-slug<br/>docs/slug"] -- PR --> DEV["dev<br/>installer as artifact"]
  DEV -- promotion PR --> QAS["qas<br/>staging artifact"]
  QAS -- promotion PR --> MAIN["main<br/>GitHub Release vN + latest.json"]
  HF["hotfix from main"] -.-> MAIN & QAS & DEV
  MAIN -. auto-update .-> APP["Installed launchers"]
```

Promotion only moves forward. On `main` the pipeline publishes the NSIS/MSI installer and the `latest.json` that the installed app uses to update itself ([auto-update.md](auto-update.md)).

## 9. Operating constraints

The work runs on the user's own PC, which must stay usable (e.g. for Teams calls), so agent parallelism never becomes process parallelism:

- One Rust build at a time, 2 jobs, one shared `target-dir`; concurrent builds queue on Cargo's lock.
- A watchdog script gives build/test processes idle priority and pins them to cores 0–3.
- Heavy validation (full suite, coverage, installer builds) is pushed to GitHub Actions.
- Worktrees install their own `node_modules`; junctions are removed before deleting a worktree (a recursive delete once wiped the main checkout's dependencies).

## 10. How the process evolved

| Date | Decision | Why |
|------|----------|-----|
| 2026-11-18 | Design doc, TDD + BDD + Clean Architecture mandatory, `dev → qas → main` | Quality and traceability from day one |
| 2026-11-19 | Codex removed; whole pipeline inside Claude; PO merges on its own | Fewer hand-offs, faster loop |
| 2026-11-23 | Cap of 10 concurrent agents; `ui-designer` specialist (Opus) | Control load and cost; better visual quality |
| 2026-11-26 | Size classes (trivial/simple/complex); incremental local testing; Cost section in PRs; serialize shared registration points | Full pipeline was too slow and costly for small work; parallel server issues caused 20-file rebase conflicts |
