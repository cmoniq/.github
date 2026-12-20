<!-- generated: readmeerkat hub -->
# Cmoniq

**Modular AI coding tools. Zero setup friction.**

Plugs additively into your existing Claude Code, OpenCode, or Antigravity setup — self-updating, self-checking, and cleanly removable in one command.

- Website: https://cmoniq.dev
- Organization: https://github.com/cmoniq
- License: `FSL-1.1-ALv2` (100% local execution, publicly readable Fair Source)

## Flagship Tools

| Tool | Package | Purpose |
| :--- | :--- | :--- |
| [rizzstructions](https://github.com/cmoniq/cmoniq-rizzstructions) | `@cmoniq/cmoniq-rizzstructions` | Just-in-time agent instructions, playbooks, and craft domains |
| [rattorney](https://github.com/cmoniq/cmoniq-rattorney) | `@cmoniq/cmoniq-rattorney` | Request contracts, task tracking, memories, and safe worktree landing |
| [tracehound](https://github.com/cmoniq/cmoniq-tracehound) | `@cmoniq/cmoniq-tracehound` | Read-only unified session & cross-tool trace inspector |
| [squirrelevant](https://github.com/cmoniq/cmoniq-squirrelevant) | `@cmoniq/cmoniq-squirrelevant` | Cache-aware context pruning proxy |
| [reqcoon](https://github.com/cmoniq/cmoniq-reqcoon) | `@cmoniq/cmoniq-reqcoon` | Local-first requirement traceability and drift detection |
| [reqoncile](https://github.com/cmoniq/cmoniq-reqoncile) | `@cmoniq/cmoniq-reqoncile` | LLM-assisted requirement-to-implementation audit engine |
| [reqflect](https://github.com/cmoniq/cmoniq-reqflect) | `@cmoniq/cmoniq-reqflect` | Requirement reflection and specification refinement CLI |
| [quotapus](https://github.com/cmoniq/cmoniq-quotapus) | `@cmoniq/cmoniq-quotapus` | Multi-provider AI coding quota tracker and budget planner |
| [taskybara](https://github.com/cmoniq/cmoniq-taskybara) | `@cmoniq/cmoniq-taskybara` | Unattended overnight batch runner for coding agents |
| [benchhound](https://github.com/cmoniq/cmoniq-benchhound) | `@cmoniq/cmoniq-benchhound` | Repeatable agent workflow benchmarking harness |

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
| [ide-adapter](https://github.com/cmoniq/cmoniq-ide-adapter) | `@cmoniq/cmoniq-ide-adapter` | Normalizes hooks and tool events across Claude Code, OpenCode, and Antigravity |
| [lockodile](https://github.com/cmoniq/cmoniq-lockodile) | `@cmoniq/cmoniq-lockodile` | Local secret storage and keychain abstraction |
| [redactor](https://github.com/cmoniq/cmoniq-redactor) | `@cmoniq/cmoniq-redactor` | Deterministic PII and secret scrubbing library |
| [rizzler](https://github.com/cmoniq/cmoniq-rizzler) | `@cmoniq/cmoniq-rizzler` | Single-source rizzdeck compiler for native IDE skills and rizzplays |

## Zero-Friction Lifecycle

- **Seamless integration:** Additive hooks beside your current Claude Code, OpenCode, or Antigravity setup. Never overwrites your IDE configs or disables native features.
- **Effortless maintenance:** One-command init --yes, update, and doctor --json keep every tool verified and current without hand-edited config sprawl.
- **One-command uninstall:** <tool> uninstall cleanly removes hooks, restores reversible proxy settings, and leaves your exact prior IDE state intact. Zero lock-in.

<!-- /generated -->
