---
trigger: model_decision
description: Apply when writing, validating, or documenting guard hooks (.agents/hooks.json, .agents/hooks/*), permission rules, or headless (agy -p) operation for any swarm workspace.
---

# Global Rule: Hook Contract & Headless Enforcement

Rule 03 §6 states the doctrine (hooks are the deterministic layer, always alongside prose + frontmatter). This rule carries the exact contracts, last verified against the official docs (antigravity.google/docs/hooks, /docs/cli/permissions, /docs/cli/headless) and CLI v1.1.26 on 2026-09-04.

## 1. `hooks.json` shape
- Location: `.agents/hooks.json` (workspace) or `~/.gemini/config/hooks.json` (global); plugins ship `hooks.json` too. Guard scripts live in `.agents/hooks/`.
- Events (5): `PreToolUse`, `PostToolUse`, `PreInvocation`, `PostInvocation`, `Stop`. Handler type: `command` only; `timeout` defaults to 30 s; every named hook carries `enabled` (default true).
- Entry: `{"<hook-name>": {"enabled": true, "PreToolUse": [{"matcher": "run_command", "hooks": [{"type": "command", "command": "python3 ./.agents/hooks/<slug>.py", "timeout": 30}]}]}}`. Matcher: `""`/`"*"` = all, exact name, `a|b` alternatives, or a regex. Invoke scripts through an explicit interpreter so no executable bit is required.

## 2. Contracts
- **PreToolUse stdin:** `toolCall{name, args}` — the payload key is **`args`** (NOT `arguments`; a script reading `arguments` sees an empty command and blocks nothing), plus `stepIdx` and the common fields `conversationId`, `workspacePaths`, `transcriptPath`, `artifactDirectoryPath`, `modelName`. Guard scripts scan every string inside `args` rather than trusting one field name, and read `arguments` as a fallback for older payloads.
- **PreToolUse stdout:** `{"decision": "allow"|"deny"|"ask"|"force_ask"|"deny_unless_prior_grant"}` with optional `reason` and `permissionOverrides` (array of `action(target)` grants, e.g. `["command(npm test)"]`). `deny` — or a non-zero exit code — hard-blocks the call; the model cannot override it.
- **PostToolUse stdin** adds `error`; output `{}`. **PreInvocation/PostInvocation stdin:** `invocationNum`, `initialNumSteps`; output may carry `injectSteps[]` of `{toolCall | userMessage | ephemeralMessage}`; PostInvocation `terminationBehavior` ∈ `force_continue | terminate | ""`.
- **Stop stdin:** `executionNum`, `terminationReason` (`model_stop`|`max_steps_exceeded`|`error`), `error`, `fullyIdle`; output `{"decision": "continue", "reason": "..."}` re-enters the loop (the reason is injected as a system message); anything else lets the agent stop. A Stop-based QA gate is legitimate — always alongside, never instead of, the `PreToolUse` barrier.

## 3. Permission engine (the headless barrier)
- Rules use `action(target)` syntax; actions: `read_file`, `write_file`, `read_url`, `execute_url`, `command`, `unsandboxed`, `mcp`. Precedence `deny > ask > allow`; `write_file` implies `read_file`. Examples: `command(npm test)`, `write_file(src/)`, `unsandboxed(git push)`.
- Headless (`agy -p`) cannot prompt: any tool call needing an ungranted permission is auto-denied (live-verified on v1.1.13 and again on v1.1.26 — the CLI prints `a tool required the "command" permission that headless mode cannot prompt for`). Since v1.1.20 workspace-scoped **reads** are auto-granted in the default review mode; writes, commands (including `code_search`, which needs the `command` permission), MCP calls and external access still need grants.
- Pre-approve headless work with `permissions.allow` rules in `~/.gemini/antigravity-cli/settings.json` (`toolPermission` modes: `request-review` (default), `proceed-in-sandbox`, `strict`, `always-proceed`). Generated swarm READMEs MUST list the exact allow rules their headless operation needs, so operators never reach for `--dangerously-skip-permissions` — that flag sets `always-proceed` (docs) and, as live-tested on v1.1.13, voids the hook layer as well.

## 4. What is measured vs. documented
- Hooks in headless runs: on v1.1.13 a deny-all `PreToolUse` hook did NOT fire under `-p` in either permission mode. On v1.1.26 the permission engine still denies first, so this could not be re-measured without allow rules; v1.1.17 "consolidated onto a single execution path … more consistent hook behavior" is a lead, not a verification. Doctrine stays: hooks = defense-in-depth for interactive/IDE surfaces; permission engine + `commandExecutionPolicy` + least-privilege `tools:` = the headless barrier. Never document hooks as headless protection.
- `overwrite` (argument rewriting) is NOT in the official contract — do not rely on it.
- Print-mode exit codes changed: benign tool errors and permission denials no longer exit non-zero (v1.1.20); a dropped agent stream now does (v1.1.18). Read the JSON envelope (`is_error`, `num_turns`, `command{name,data}` for slash commands), not the exit code alone.
