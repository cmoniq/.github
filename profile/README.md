<!-- generated: readmeerkat hub -->
# Cmoniq

**Did your agent build what you asked for? Zero setup friction.**

Follow one request from your first prompt to the tests that prove it works.

- Website: https://cmoniq.eu
- Organization: https://github.com/cmoniq
- License: `FSL-1.1-ALv2` (100% local execution, publicly readable Fair Source)

## Flagship Tools

| Tool | Package | Status | Purpose |
| :--- | :--- | :--- | :--- |
| [rizzstructions](https://github.com/cmoniq/cmoniq-rizzstructions) | [`@cmoniq/cmoniq-rizzstructions`](https://www.npmjs.com/package/@cmoniq/cmoniq-rizzstructions) | Published (`v0.6.2`) | Just-in-time agent instructions, playbooks, and craft domains |
| [rattorney](https://github.com/cmoniq/cmoniq-rattorney) | [`@cmoniq/cmoniq-rattorney`](https://www.npmjs.com/package/@cmoniq/cmoniq-rattorney) | Published (`v0.3.3`) | Request contracts, tasks, memories, and worktree landing |
| [tracehound](https://github.com/cmoniq/cmoniq-tracehound) | [`@cmoniq/cmoniq-tracehound`](https://www.npmjs.com/package/@cmoniq/cmoniq-tracehound) | Published (`v0.3.0`) | Read-only unified session & cross-tool trace inspector |
| [squirrelevant](https://github.com/cmoniq/cmoniq-squirrelevant) | [`@cmoniq/cmoniq-squirrelevant`](https://www.npmjs.com/package/@cmoniq/cmoniq-squirrelevant) | Published (`v0.2.2`) | Cache-aware context pruning proxy |
| [reqcoon](https://github.com/cmoniq/cmoniq-reqcoon) | [`@cmoniq/cmoniq-reqcoon`](https://www.npmjs.com/package/@cmoniq/cmoniq-reqcoon) | Published (`v0.3.0`) | Local-first requirement traceability and drift detection |
| reqoncile | `@cmoniq/cmoniq-reqoncile` | Cmoniq Pro — coming soon | LLM-assisted requirement-to-implementation audit engine |
| [reqflect](https://github.com/cmoniq/cmoniq-reqflect) | [`@cmoniq/cmoniq-reqflect`](https://www.npmjs.com/package/@cmoniq/cmoniq-reqflect) | Published (`v0.2.1`) | In-context requirement lookup, human review, and proposal handoff |
| [quotapus](https://github.com/cmoniq/cmoniq-quotapus) | [`@cmoniq/cmoniq-quotapus`](https://www.npmjs.com/package/@cmoniq/cmoniq-quotapus) | Published (`v0.3.0`) | Use every drop of your AI subscription room |
| taskybara | `@cmoniq/cmoniq-taskybara` | Cmoniq Pro — coming soon | Unattended overnight batch runner for coding agents |
| benchhound | `@cmoniq/cmoniq-benchhound` | Coming soon | Offline verification for a word-count coding exercise |

## How They Cooperate (rizzstructions + rattorney + reqcoon + reqflect + squirrelevant + quotapus + tracehound)

- **rizzstructions ↔ rattorney (Config-compiled playbooks & live gating):** rizzstructions compiles rattorney's rizzdeck directly from rattorney's active JSON config toggles, delivering only enabled rules and reminders while removing standalone skill duplication.
- **reqcoon ↔ rattorney (Requirement-linked contracts & commits):** rattorney records governing reqcoon requirement IDs on request readings and verifies commit-message links against .reqcoon/ and .specify/.
- **reqflect ↔ reqcoon (In-context requirement review & proposals):** reqflect reads live reqcoon requirement chains and hands human reviews or wording proposals back to reqcoon's records service or local outbox.
- **rizzstructions → squirrelevant (Superseded context pruning with lossless recall):** rizzstructions and rattorney emit marked context landmarks so squirrelevant prunes older re-injected instructions and re-read task views only when prompt-cache savings pay off, keeping every cut recallable.
- **rizzstructions → tracehound (Rule & skill injection traces):** Every injected skill, handbook, and reminder logs structured cmon_session and cmon_trace records through cmon-logging.
- **rattorney → tracehound (Request, task & worktree audit trail):** Request readings, validations, task state transitions, and worktree gates emit correlated cmon_trace and cmon_task archive lines.
- **quotapus → tracehound (Gateway quota & structured run archives):** quotapus writes correlated cmon-logging archives and serves live GET /limits room reports so tracehound --siblings inspects quota headroom alongside session traces.
- **tracehound → rizzstructions (Read-only --siblings timeline & rule feedback):** tracehound session <id> --siblings merges every installed sibling's archives read-only into one chronological timeline so you can inspect failures and refine playbooks.

## Shared Foundation Libraries

| Library | Package | Status | Purpose |
| :--- | :--- | :--- | :--- |
| [cmon-logging](https://github.com/cmoniq/cmoniq-logging) | [`@cmoniq/cmoniq-logging`](https://www.npmjs.com/package/@cmoniq/cmoniq-logging) | Published (`v0.5.0`) | Structured archive logger and parser shared across Cmoniq CLIs |
| [cmoniq-config](https://github.com/cmoniq/cmoniq-config) | [`@cmoniq/cmoniq-config`](https://www.npmjs.com/package/@cmoniq/cmoniq-config) | Published (`v0.2.1`) | Canonical JSON config and installed-tools manifest helper |
| [ide-adapter](https://github.com/cmoniq/cmoniq-ide-adapter) | [`@cmoniq/cmoniq-ide-adapter`](https://www.npmjs.com/package/@cmoniq/cmoniq-ide-adapter) | Published (`v0.4.0`) | Unified hook events, actions, and settings adapter for agentic IDEs |
| [lockodile](https://github.com/cmoniq/cmoniq-lockodile) | [`@cmoniq/cmoniq-lockodile`](https://www.npmjs.com/package/@cmoniq/cmoniq-lockodile) | Published (`v0.2.1`) | Zero-dependency secret resolver for op://, sops://, env://, and file:// references |
| [redactor](https://github.com/cmoniq/cmoniq-redactor) | [`@cmoniq/cmoniq-redactor`](https://www.npmjs.com/package/@cmoniq/cmoniq-redactor) | Published (`v0.2.0`) | Deterministic secret and personal-data redaction engine and rule set |
| [rizzler](https://github.com/cmoniq/cmoniq-rizzler) | [`@cmoniq/cmoniq-rizzler`](https://www.npmjs.com/package/@cmoniq/cmoniq-rizzler) | Published (`v0.2.1`) | Single-source rizzdeck compiler for native IDE skills and rizzplays |

## Zero-Friction Lifecycle

- **Seamless integration:** Keep using Claude Code, OpenCode, Antigravity, or Codex. Tools wire in additively and back up any routed config before changing it.
- **Effortless maintenance:** Verify every tool locally with doctor --json or check, and update via npm when you’re ready — zero hand-edited config sprawl.
- **One-command uninstall:** Run <tool> uninstall to restore editor wiring and hooks, or npm uninstall -g for standalone CLIs. Your local data stays on disk.

<!-- /generated -->
