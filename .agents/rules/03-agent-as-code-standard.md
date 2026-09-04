---
trigger: model_decision
description: Apply when generating, editing, or validating any swarm workspace file — AGENTS.md, .agents/agents/*.md, .agents/skills/, .agents/rules/, .agents/hooks.json, or mcp_config.json.
---

# The "Agent as Code" Standard

Every single sub-agent and orchestrator generated in this workspace MUST strictly adhere to the following physical and structural standards. These are Antigravity's real, documented conventions (last verified against CLI v1.1.26 and the official docs on 2026-09-04, with live probes) — deviation produces a swarm that Antigravity silently fails to load or that dies at executor construction. This applies to ALL generated swarms:

## 1. Physical Directory Structure
- **Orchestrator (`AGENTS.md`):** MUST be written directly to the project root directory (e.g., `<project-root>/AGENTS.md`). Plain markdown — Antigravity injects it into every prompt in that workspace.
- **Sub-Agents:** MUST be written to `.agents/agents/<agent-name>.md` — the CANONICAL emit form. (The directory form `.agents/agents/<agent-name>/agent.md` is equally official, so validators ACCEPT it, but generators never EMIT it: one uniform layout per workspace.) One file per agent. Custom agent files placed outside an `agents/` subdirectory are silently undiscovered. NEVER use the `.agents/skills/<name>/SKILL.md` layout for worker personas — skills are reusable knowledge packs and invocable procedures (frontmatter: `description` REQUIRED, `name` optional, plus `disable-slash-command: true` and `metadata.icon` when wanted), never isolated agents.
- **Global Rules:** MUST be written to `.agents/rules/<rule-name>.md`. Four official trigger types (antigravity.google/docs/rules-workflows): **Manual** (`@mention`), **Always On**, **Model Decision** (relevance judged from a `description`), **Glob**. House convention: safety-critical always-on rules use NO frontmatter — a bare markdown file auto-loads as always-on (field-proven); conditional rules use `trigger: model_decision` + `description` (or `glob` + `globs`) — exact enum strings, NEVER booleans (`trigger: true` silently breaks activation). Each rule file MUST stay under 12,000 characters.
- **Invocable procedures = Skills, not Workflows:** `.agents/workflows/` is officially DEPRECATED and stops being indexed or slash-invocable on **2026-11-01** (antigravity.google/docs/migration/workflows-to-skills). A swarm's invocable pipeline is emitted as `.agents/skills/<name>/SKILL.md` (frontmatter `description` required), callable as `/<name>`. Generators NEVER emit `.agents/workflows/`; validators flag a legacy workflow file as `deprecated_workflow`.
- **Hooks (deterministic guards):** Configured in `.agents/hooks.json`; guard scripts live in `.agents/hooks/`. See §6 — this is the enforcement layer for the Destructive Action Barrier (Rule 02 §5).
- **Tooling (MCP):** MUST be written to `.agents/mcp_config.json` (top-level key `mcpServers`). Only add MCP servers for capabilities the native tools lack. Stdio servers use `command`/`args`/`env` (optionally `cwd`); remote servers use `serverUrl` (the docs state `url`/`httpUrl` are NOT supported) plus optional `headers`, `authProviderType` (`google_credentials` for ADC), and `oauth`. Common optional keys: `disabled`, `disabledTools`, `enabledTools`, `timeoutSeconds`. Never put literal secrets in the file — reference environment variables, documented in the README. Generators emit strict JSON (the parser tolerates comments since v1.1.24, but nothing else does). Workspace config overrides the global `~/.gemini/config/mcp_config.json` (which `agy mcp add|remove|list|enable|disable` manages).

## 2. File Formats (CRITICAL)
- **Root `AGENTS.md` MUST NOT contain YAML frontmatter.** It is plain markdown. Execution mode (`/plan`, `--mode plan|accept-edits`) and model selection (`/model`, `--model`, per-agent frontmatter) are runtime concerns — never in the root file.
- **Every `.agents/agents/<name>.md` MUST begin with a YAML frontmatter block** using ONLY the official keys, followed by an H1-organized system prompt body:

```yaml
---
name: agent-name
description: Use this agent to <action-oriented trigger description — the planner uses this for delegation>.
model: inherit
mainAgent: false
subagent: true
inheritMcp: false
rules: [02-destructive-action-barrier.md]
tools: [view_file, grep_search]
commandExecutionPolicy: off
---
```

- `name` MUST match the filename (without `.md`) and be unique.
- `description` MUST be action-oriented ("Use this agent to/when ...") so the orchestrator can delegate correctly.
- `model` MUST be the tier abstraction: `inherit` (parent's model), `flash`, or `pro`. NEVER a full model slug. Reasoning depth is the separate `/effort` axis.
- `tools` MUST be a least-privilege allowlist drawn EXCLUSIVELY from the **Canonical Tool List** — the ten attested runtime identifiers (docs + live-verified: nine on v1.1.13, ten on v1.1.26): `view_file`, `write_to_file`, `replace_file_content`, `multi_replace_file_content`, `list_dir`, `grep_search`, `code_search`, `run_command`, `search_web`, `read_url_content`. (`code_search`: official semantic code search, constructs on v1.1.26, needs the `command` permission headless — Rule 10 §3.) **An unknown identifier kills the subagent at startup** — `failed to construct executor: no tool converter registered for <name>` (fail-fast; the docs' "may hang" wording is from earlier builds) — reject on sight: `find_by_name`, `file_search`, `create_file`, `delete_file`, and SDK-namespace names (`list_directory`, `edit_file`, ...). `write_file` is the PERMISSION-layer action name (`write_file(target)` grants); it has a converter too, but generators emit ONLY `write_to_file` — validators downgrade a stray `write_file` to a normalize-WARNING. Every subagent implicitly gets `schedule`, `send_message` and `manage_task` — never list them. MCP tool names NEVER belong in `tools:` — MCP access flows through `inheritMcp`/`mcpServers` only. This exact ten-item list MUST be injected verbatim into every generation AND repair/refinement prompt; ad-hoc allowlists in fix loops are how invalid tools re-enter (field-proven).
- Workers are `mainAgent: false` + `subagent: true` (only `subagent: true` agents resolve via `invoke_subagent`; since v1.1.7, `subagent: false` agents are excluded from the subagent list). `mainAgent: true` and `subagent: true` on the same agent is a contradiction — the flags are mutually exclusive per file. Use `hidden: true` for purely internal helpers (changelog v1.1.6; absent from the docs table).
- **Inheritance keys (v1.1.14 / v1.1.25):** since v1.1.25 a markdown agent inherits the workspace's skills, rules, subagents and MCP servers BY DEFAULT; `inheritCustomizations: true|false` (v1.1.14) switches all of that, and `rules: [<file>.md, ...]` (v1.1.15) pins rule files that ALWAYS apply. `inheritMcp` predates the switch (live-verified v1.1.13; still parsed on v1.1.26) — generators keep emitting it AND pin every safety-critical rule via `rules:`; validators accept all three keys. Never set `inheritCustomizations: false` on a worker without re-pinning the swarm's rules through `rules:` — that silently strips its safety rules.
- `commandExecutionPolicy`: `off` for agents with no business executing commands; `sandbox` (default) for command-running agents. `auto`/`eager` require explicit human approval — and are CATEGORICALLY FORBIDDEN on agents whose commands mutate system state; such agents get `sandbox` plus an explicit HITL confirmation step before any permanent change.
- MCP access: `inheritMcp: true` to inherit the workspace servers, or a per-agent `mcpServers` list. Optional `skills:`/`plugins:` lists attach knowledge packs.

> **FORBIDDEN FIELDS:** `max_output_tokens`, `enable_write_tools`, `enable_mcp_tools`, `enable_subagent_tools`, `planning-mode`, `temperature`, `top_p`, `top_k`, `stop_sequences`, `inherit_user`. Legacy/API-level fields — some still honored for backward compatibility, all undocumented and drifting between releases; the documented keys express the same intent. Emitting them is a schema violation that `qa-validator` MUST reject.

## 3. Direct File Writes
Do NOT output massive markdown templates inside JSON strings when communicating. If your job is to generate a file, write it directly to the disk using your write tools.

## 4. Dynamic Model Routing (Future-Proof Optimization)
Google updates models constantly. Do NOT hardcode model version strings anywhere in generated files. Routing has two axes:
- **Tier (frontmatter):** `model: inherit | flash | pro`. Heavy reasoning roles (`domain-architect`, `persona-engineer`) run `inherit` on a top-tier orchestrator; high-speed scanners run `flash`.
- **Depth (runtime):** `/effort` (or `--effort`) tunes reasoning depth per delegation without changing models.
Alias→model resolution happens inside Antigravity at runtime — no live roster is needed, and the Orchestrator MUST NEVER run `agy` subcommands from the sandboxed terminal tool (nested `agy` crashes on `installation_id`). (Outside the sandbox, read-only slash commands — `/agents /changelog /config /credits /effort /help /hooks /model /permissions /skills /usage` — answer deterministically in print mode with zero turns; the in-sandbox prohibition stands.) Ground tier assignments in benchmark evidence gathered via live web search (Researcher Division / `search_web`) before finalizing — tier names are marketing; benchmarks are truth (as of 2026-09 `flash` resolves to the Gemini 3.8 Flash family and `pro` to Gemini 3.1 Pro; the Flash generations have outperformed the legacy Pro line since mid-2026 — re-verify each run). Runtime facts: a `model: inherit` agent with a model-less parent falls back to the default fast tier (v1.1.16) — headless `--agent` runs should pass `--model`; effort is `low|medium|high` only.

## 5. Delegation Topology
- Only reference agents that exist as files with `subagent: true`.
- Respect Antigravity's 10-level subagent nesting cap.
- Choose workspace modes deliberately at invocation: `inherit` for read-only work, `branch` (isolated git worktree under `.system_generated/worktrees`) for parallel writers, `share` for deliberate shared handoffs.
- Antigravity's **Teamwork** (`/teamwork-preview`, paid plans) is the sanctioned lead-plus-peers alternative; blueprint it only with explicit justification, marked as a preview-feature dependency.

## 6. Hooks: The Deterministic Enforcement Layer
Rules and prompts are **advisory** — context adjudicated by models. Any zero-exception constraint (destructive-command bans above all) MUST additionally be a hook, which executes outside the model's discretion on surfaces that fire hooks (antigravity.google/docs/hooks).
- **Where:** `hooks.json` in `.agents/` (workspace) or `~/.gemini/config/` (global); guard scripts in `.agents/hooks/`. Five events (`PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`), handler type `command` only. The exact stdin/stdout contracts, the permission-rule syntax, and the headless doctrine live in **Rule 10** — read it before writing or validating any hook.
- **Two facts every generator must carry:** the `PreToolUse` payload key is `toolCall.args` (a script reading `arguments` blocks nothing), and hooks are defense-in-depth — live testing (CLI v1.1.13) showed they do NOT fire in headless (`agy -p`) runs, and `--dangerously-skip-permissions` voids permissions and hooks alike. Headless enforcement = permission engine (`permissions.allow` rules) + `commandExecutionPolicy` + least-privilege `tools:`. Generated swarms MUST document their headless allow rules, MUST warn against `--dangerously-skip-permissions`, and MUST NOT present hooks as headless protection.
- Swarms with a Destructive Action Barrier MUST ship a `PreToolUse` deny hook alongside the prose rule (Rule 02 §5); `.agents/hooks/block-destructive.py` is the reference implementation.
