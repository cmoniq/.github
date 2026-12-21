<!-- generated: readmeerkat hub -->
# Cmoniq

**Did your agent build what you asked for? Zero setup friction.**

Follow one request from your first prompt to the tests that prove it works.

- Website: https://cmoniq.dev
- Organization: https://github.com/cmoniq
- License: `FSL-1.1-ALv2` (100% local execution, publicly readable Fair Source)

## Flagship Tools

| Tool | Package | Purpose |
| :--- | :--- | :--- |
| [rizzstructions](https://github.com/cmoniq/cmoniq-rizzstructions) | `@cmoniq/cmoniq-rizzstructions` | Just-in-time agent instructions, playbooks, and craft domains |
| [rattorney](https://github.com/cmoniq/cmoniq-rattorney) | `@cmoniq/cmoniq-rattorney` | Request contracts, tasks, memories, and worktree landing |
| [tracehound](https://github.com/cmoniq/cmoniq-tracehound) | `@cmoniq/cmoniq-tracehound` | Read-only unified session & cross-tool trace inspector |
| [squirrelevant](https://github.com/cmoniq/cmoniq-squirrelevant) | `@cmoniq/cmoniq-squirrelevant` | Cache-aware context pruning proxy |
| [reqcoon](https://github.com/cmoniq/cmoniq-reqcoon) | `@cmoniq/cmoniq-reqcoon` | Local-first requirement traceability and drift detection |
| [reqoncile](https://github.com/cmoniq/cmoniq-reqoncile) | `@cmoniq/cmoniq-reqoncile` | LLM-assisted requirement-to-implementation audit engine |
| [reqflect](https://github.com/cmoniq/cmoniq-reqflect) | `@cmoniq/cmoniq-reqflect` | In-context requirement lookup, human review, and proposal handoff |
| [quotapus](https://github.com/cmoniq/cmoniq-quotapus) | `@cmoniq/cmoniq-quotapus` | Use every drop of your AI subscription room |
| [taskybara](https://github.com/cmoniq/cmoniq-taskybara) | `@cmoniq/cmoniq-taskybara` | Unattended overnight batch runner for coding agents |
| [benchhound](https://github.com/cmoniq/cmoniq-benchhound) | `@cmoniq/cmoniq-benchhound` | Offline verification for a word-count coding exercise |

## How They Cooperate (rizzstructions + rattorney + tracehound)

- **rizzstructions ↔ rattorney (Config-compiled playbooks & live gating):** rizzstructions compiles rattorney's rizzdeck directly from rattorney's active JSON config toggles, delivering only enabled rules and reminders while removing standalone skill duplication.
- **rizzstructions → tracehound (Rule & skill injection traces):** Every injected skill, handbook, and reminder logs structured cmon_session and cmon_trace records through cmon-logging.
- **rattorney → tracehound (Request, task & worktree audit trail):** Request readings, validations, task state transitions, and worktree gates emit correlated cmon_trace and cmon_task archive lines.
- **tracehound → rizzstructions (Read-only --siblings timeline & rule feedback):** tracehound session <id> --siblings merges every installed sibling's archives read-only into one chronological timeline so you can inspect failures and refine playbooks.

## Shared Foundation Libraries

| Library | Package | Purpose |
| :--- | :--- | :--- |
| [cmon-logging](https://github.com/cmoniq/cmoniq-logging) | `@cmoniq/cmoniq-logging` | Structured archive logger and parser shared across Cmoniq CLIs |
| [cmoniq-config](https://github.com/cmoniq/cmoniq-config) | `@cmoniq/cmoniq-config` | Canonical JSON config and installed-tools manifest helper |
| [ide-adapter](https://github.com/cmoniq/cmoniq-ide-adapter) | `@cmoniq/cmoniq-ide-adapter` | Unified hook events, actions, and settings adapter for agentic IDEs |
| [lockodile](https://github.com/cmoniq/cmoniq-lockodile) | `@cmoniq/cmoniq-lockodile` | Zero-dependency secret resolver for op://, sops://, env://, and file:// references |
| [redactor](https://github.com/cmoniq/cmoniq-redactor) | `@cmoniq/cmoniq-redactor` | Deterministic secret and personal-data redaction engine and rule set |
| [rizzler](https://github.com/cmoniq/cmoniq-rizzler) | `@cmoniq/cmoniq-rizzler` | Single-source rizzdeck compiler for native IDE skills and rizzplays |

## Zero-Friction Lifecycle

- **Seamless integration:** Keep using Claude Code or OpenCode. Before connecting, squirrelevant saves your current settings.
- **Effortless maintenance:** Run squirrelevant doctor to check your connection. Update with npm when you’re ready.
- **One-command uninstall:** Run squirrelevant uninstall to reconnect your editor the way it was. Your saved settings stay on disk.

<!-- /generated -->
