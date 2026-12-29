<!-- generated: readmeerkat org-kit -->
<p align="center">
  <a href="https://cmoniq.eu">
    <img src="./assets/hero-banner.svg" alt="Cmoniq — Did your agent build what you asked for? Zero setup friction." width="100%" />
  </a>
</p>

<p align="center">
  <a href="https://cmoniq.eu"><strong>Website</strong></a> ·
  <a href="https://cmoniq.eu/#tools"><strong>Tools</strong></a> ·
  <a href="https://github.com/cmoniq"><strong>Repositories</strong></a> ·
  <a href="https://github.com/cmoniq/.github/blob/main/CONTRIBUTING.md"><strong>Contributing</strong></a> ·
  <a href="https://github.com/cmoniq/.github/blob/main/SECURITY.md"><strong>Security</strong></a>
</p>

# Cmoniq

**Did your agent build what you asked for? Zero setup friction.**

Cmoniq’s core CLIs are free, local, open source tools. They keep your coding agent on the task you gave it and show you what it checked.

- Website: https://cmoniq.eu
- Organization: https://github.com/cmoniq
- License: `Apache-2.0` (free, local, open source core)

## Flagship Tools

| Tool | Package | Status | Purpose |
| :--- | :--- | :--- | :--- |
| <img src="./assets/icons/rizzstructions.svg" width="20" height="20" alt="rizzstructions" /> [rizzstructions](https://github.com/cmoniq/cmoniq-rizzstructions) | [`@cmoniq/cmoniq-rizzstructions`](https://www.npmjs.com/package/@cmoniq/cmoniq-rizzstructions) | Published (`v0.14.0`) | Just-in-time agent instructions, playbooks, and craft domains |
| <img src="./assets/icons/rattorney.svg" width="20" height="20" alt="rattorney" /> [rattorney](https://github.com/cmoniq/cmoniq-rattorney) | [`@cmoniq/cmoniq-rattorney`](https://www.npmjs.com/package/@cmoniq/cmoniq-rattorney) | Published (`v0.16.0`) | Request contracts, tasks, memories, and worktree landing |
| <img src="./assets/icons/tracehound.svg" width="20" height="20" alt="tracehound" /> [tracehound](https://github.com/cmoniq/cmoniq-tracehound) | [`@cmoniq/cmoniq-tracehound`](https://www.npmjs.com/package/@cmoniq/cmoniq-tracehound) | Published (`v0.6.0`) | Read-only unified session & cross-tool trace inspector |
| <img src="./assets/icons/squirrelevant.svg" width="20" height="20" alt="squirrelevant" /> [squirrelevant](https://github.com/cmoniq/cmoniq-squirrelevant) | [`@cmoniq/cmoniq-squirrelevant`](https://www.npmjs.com/package/@cmoniq/cmoniq-squirrelevant) | Published (`v0.7.1`) | Cache-aware context pruning proxy |
| <img src="./assets/icons/reqcoon.svg" width="20" height="20" alt="reqcoon" /> [reqcoon](https://github.com/cmoniq/cmoniq-reqcoon) | [`@cmoniq/cmoniq-reqcoon`](https://www.npmjs.com/package/@cmoniq/cmoniq-reqcoon) | Published (`v0.10.0`) | Local-first requirement traceability and drift detection |
| <img src="./assets/icons/reqoncile.svg" width="20" height="20" alt="reqoncile" /> reqoncile | `@cmoniq/cmoniq-reqoncile` | Cmoniq Pro — coming soon | LLM-assisted requirement-to-implementation audit engine |
| <img src="./assets/icons/reqflect.svg" width="20" height="20" alt="reqflect" /> [reqflect](https://github.com/cmoniq/cmoniq-reqflect) | [`@cmoniq/cmoniq-reqflect`](https://www.npmjs.com/package/@cmoniq/cmoniq-reqflect) | Published (`v0.5.0`) | In-context requirement lookup, human review, and proposal handoff |
| <img src="./assets/icons/quotapus.svg" width="20" height="20" alt="quotapus" /> [quotapus](https://github.com/cmoniq/cmoniq-quotapus) | [`@cmoniq/cmoniq-quotapus`](https://www.npmjs.com/package/@cmoniq/cmoniq-quotapus) | Published (`v0.8.0`) | Use every drop of your AI subscription room |
| <img src="./assets/icons/taskybara.svg" width="20" height="20" alt="taskybara" /> taskybara | `@cmoniq/cmoniq-taskybara` | Cmoniq Pro — coming soon | Unattended overnight batch runner for coding agents |
| <img src="./assets/icons/benchhound.svg" width="20" height="20" alt="benchhound" /> benchhound | `@cmoniq/cmoniq-benchhound` | Free — Preview | Deterministic offline fixture verifier and reqcoon benchmark recorder |
| <img src="./assets/icons/converseal.svg" width="20" height="20" alt="converseal" /> [converseal](https://github.com/cmoniq/cmoniq-converseal) | [`@cmoniq/cmoniq-converseal`](https://www.npmjs.com/package/@cmoniq/cmoniq-converseal) | Published (`v0.3.0`) | One sealed window for two people and their coding agents |
| <img src="./assets/icons/wotter.svg" width="20" height="20" alt="wotter" /> [wotter](https://github.com/cmoniq/cmoniq-wotter) | [`@cmoniq/cmoniq-wotter`](https://www.npmjs.com/package/@cmoniq/cmoniq-wotter) | Published (`v0.5.0`) | Local control plane, installer, and version updater for Cmoniq packs and services |

## How They Cooperate (rizzstructions + rattorney + reqcoon + reqflect + squirrelevant + quotapus + tracehound)

<!-- diagram-spec: ./assets/ecosystem.json -->
![Cmoniq tool ecosystem diagram](./assets/ecosystem.svg)

<details>
<summary>Verified cooperation pairs (11)</summary>

- **rizzstructions ↔ rattorney:** rattorney tells rizzstructions what you asked for and which step is open, so the rules match the work.
- **rizzstructions → squirrelevant:** When a long chat is summarised, your agent keeps the open requests and can still recall what squirrelevant cut.
- **rizzstructions → tracehound:** See which rule your agent got and why.
- **rizzstructions ↔ quotapus:** When the project of a request is unclear, rizzstructions can ask a model through quotapus.
- **rattorney ↔ reqcoon:** Your agent has to know the current requirements of a project before changing the project's code.
- **tracehound → rattorney:** See what you asked for and what was checked, next to the log of the same session.
- **tracehound → squirrelevant:** See how much squirrelevant cut and how often the cache helped.
- **reqflect → reqcoon:** reqcoon supplies the requirements that reqflect shows, and keeps your reviews and proposals. When the records service is offline, reviews and proposals wait and are handed over later.
- **reqflect → tracehound:** See what reqflect looked up and whether your reviews arrived.
- **quotapus → tracehound:** See every model call: which tool made the call, how long the call took and why a call was refused.
- **wotter → reqcoon:** See which recorded version each of your builds belongs to, and whether each build matches your code.

</details>

<details>
<summary>Gains that several tools share (8)</summary>

- **A guide for your agent** (rizzstructions → rattorney, reqcoon, squirrelevant, reqflect, tracehound, quotapus, wotter): Your agent gets the guide to the tool when the work calls for the tool. You install no extra skill.
- **Details of a run** (tracehound → rattorney, rizzstructions, reqcoon, squirrelevant, reqflect, quotapus, wotter): Hunt down the details of a run of the tool: logged steps, warnings and refusals, in order.
- **Tools that report their state** (rattorney, squirrelevant, reqcoon, quotapus → tracehound): Next to the log of a session, tracehound can show what the other tools report.
- **Tools that mark their text in the chat** (squirrelevant → rattorney, rizzstructions): squirrelevant can cut what the work no longer needs: older copies of a task or an instruction, instructions that no longer apply, and the steps of a finished request.
- **Tools that show their requirements** (reqflect → rattorney, reqcoon): See the requirements behind a rattorney command or a reqcoon page, and give feedback on the spot.
- **Setup and updates** (wotter → rattorney, rizzstructions, reqcoon, squirrelevant, reqflect, tracehound, quotapus, converseal): wotter installs, updates and checks the tool for you, and shows you every step first.
- **Tools with a background service** (wotter → rizzstructions, squirrelevant, quotapus): wotter looks after the background service of the tool and shows whether the service answers.
- **Tools with an MCP server** (wotter, rizzstructions → rattorney, reqcoon): Your agent hears when a running MCP server is older than the installed version.

</details>

<details>
<summary>Shared Foundation Libraries (6)</summary>

| Library | Package | Status | Purpose |
| :--- | :--- | :--- | :--- |
| <img src="./assets/icons/cmon-logging.svg" width="20" height="20" alt="cmon-logging" /> [cmon-logging](https://github.com/cmoniq/cmoniq-logging) | [`@cmoniq/cmoniq-logging`](https://www.npmjs.com/package/@cmoniq/cmoniq-logging) | Published (`v0.7.1`) | Structured archive logger and parser shared across Cmoniq CLIs |
| [cmoniq-config](https://github.com/cmoniq/cmoniq-config) | [`@cmoniq/cmoniq-config`](https://www.npmjs.com/package/@cmoniq/cmoniq-config) | Published (`v0.10.0`) | Canonical JSON config and installed-tools manifest helper |
| <img src="./assets/icons/ide-adapter.svg" width="20" height="20" alt="ide-adapter" /> [ide-adapter](https://github.com/cmoniq/cmoniq-ide-adapter) | [`@cmoniq/cmoniq-ide-adapter`](https://www.npmjs.com/package/@cmoniq/cmoniq-ide-adapter) | Published (`v0.16.0`) | Unified hook events, actions, and settings adapter for agentic IDEs |
| <img src="./assets/icons/lockodile.svg" width="20" height="20" alt="lockodile" /> [lockodile](https://github.com/cmoniq/cmoniq-lockodile) | [`@cmoniq/cmoniq-lockodile`](https://www.npmjs.com/package/@cmoniq/cmoniq-lockodile) | Published (`v0.3.1`) | Zero-dependency secret resolver for sops://, env://, and file:// references |
| <img src="./assets/icons/redactor.svg" width="20" height="20" alt="redactor" /> [redactor](https://github.com/cmoniq/cmoniq-redactor) | [`@cmoniq/cmoniq-redactor`](https://www.npmjs.com/package/@cmoniq/cmoniq-redactor) | Published (`v0.2.5`) | Deterministic secret and personal-data redaction engine and rule set |
| <img src="./assets/icons/rizzler.svg" width="20" height="20" alt="rizzler" /> [rizzler](https://github.com/cmoniq/cmoniq-rizzler) | [`@cmoniq/cmoniq-rizzler`](https://www.npmjs.com/package/@cmoniq/cmoniq-rizzler) | Published (`v0.7.0`) | Single-source rizzdeck compiler for native IDE skills and rizzplays |

</details>

## Zero-Friction Lifecycle

- **Works with the setup you have:** Keep using Claude Code, OpenCode, Antigravity, or Codex. Tools wire in additively and back up any routed config before changing it.
- **Easy to keep up to date:** Verify every tool locally with doctor --json or check, and update via npm when you’re ready — zero hand-edited config sprawl.
- **One command removes it:** Run <tool> uninstall to restore editor wiring and hooks, or npm uninstall -g for standalone CLIs. Your local data stays on disk.

<!-- /generated -->
