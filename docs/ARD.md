# NodeTrace Agent Requirement Document

**Decision in one line:** Let a reviewer trace a UI number or status to its captured proof, without mistaking missing evidence or a client permission toggle for verified authority.

**Evidence and status:** Code and repository evidence at [source baseline](https://github.com/HomenShum/NodeTrace/tree/19a250d087d855e83ee7e6a9aaf7fcde70864147). This is a design and verification document, not release acceptance or approval. Items under proposed gates are not outcomes.

## 1. Business problem, current workflow and alternatives

Reviewers otherwise ask an engineer to trace a screenshot, reconstruct logs and map a label to code. Prefer a static receipt link if a feature has one stable finished artifact. Trace Lens earns its extra UI and storage only where users need bounded runtime context. Time-to-evidence and coverage in a real host are not measured here.

## 2. Scope, triggers and platform

A host tags regions with a surface key and supplies business proof plus runtime trace records. The local SQLite happy path projects a public state snapshot; the React demo loads and validates it before rendering. The portable inspector opens through a standard control or keyboard modifier shortcut. Installer, capture CLI and MCP capture tools are packaging surfaces, not an agent runtime.

### System context (current)

```mermaid
flowchart LR
  H["Host runtime"] --> R[("Bounded trace records")]
  P["Host proof producer"] --> R
  R --> S["Validated public snapshot"]
  S --> L["Trace Lens"]
  U["Reviewer and tagged UI surface"] --> L
  H --> A["Server authorization"]
```

### Execution flow (current)

```mermaid
flowchart TD
  E["Seed SQLite and project demo state"] --> V{"State valid and available?"}
  V -->|No| F["Show explicit timeout or retry state"]
  V -->|Yes| C["Match surface key"]
  C --> L["Open accessible trace dialog"]
  L --> T["Show proof and trace without inventing missing details"]
```

## 3. Guardrails, human review and governance

Reviewers can inspect authorized records; internal code links require host server authorization. Public producers must filter privileged records before publishing JSON. Missing, stale, failed, or incomplete records stay explicitly marked. The package displays imported records, not their truth or release status.

```mermaid
flowchart LR
  B["Request for internal code ownership"] --> A{"Host server authorizes?"}
  A -->|Yes| E["Expose allowed ownership detail"]
  A -->|No| W["Withhold privileged detail"]
  R["Imported proof record"] --> L["Display and cite; do not certify"]
```

## 4. Evaluation and acceptance

| Gate | Expected observable evidence |
| --- | --- |
| First-use | Local happy path and smoke open actual tagged surface and link relevant trace events. |
| Access | Review session cannot receive privileged code data; server-authorized builder may see bounded detail. |
| Rendered UI | Test retry, keyboard, focus, narrow layout and history; independently match event IDs to the selected surface. |

Local replay/checks for reviewers (run in isolation):

```sh
npm run happy-path
npm run smoke
npm run check
node scripts/ui-readiness.mjs
```

**Evidence limitations:** Handoff distinguishes local source-demo findings and portable installation from actual host proof/approval. Installed demo does not include guided source/UI captures by default.

## 5. Ownership, rollout, risks and timeline

The package maintainer owns rendering and bounded schemas; host owner owns identity, data filtering, retention and release. Start with one tagged surface and safe sample data. Before production require mixed authorized/unauthorized session checks and a fresh replay. Roll back by unlinking the surface inspector without changing host execution.

## 6. Evidence map

- [Demo entry](../src/main.tsx)
- [Public-state parser](../src/demoState.ts)
- [Runtime walkthrough](START_HERE.md)
- [Ownership map](NODEKIT_ADOPTION.md)
- [Handoff and commands](../HANDOFF.md)

Method reference: [Anthropic's agent delivery playbook](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents), adapted to the repository's actual role and evidence.
