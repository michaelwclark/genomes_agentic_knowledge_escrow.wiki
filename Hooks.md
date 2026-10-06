# Hooks

Tools alone aren't enough. Agents need a nudge to check memory before working and to save what they learned afterwards. Knowledge Escrow installs two hooks for that.

| Hook | What it does |
|---|---|
| **SessionStart** | Adds a short reminder to the session: check memory before non-trivial work; save decisions, commitments, and lessons afterwards; never store secrets or customer personal data. |
| **Stop** | Copies the session transcript into a local folder so the *next* chat can recall what you just discussed. It does **not** create permanent memories. |

Permanent memories are only created when the agent deliberately calls `memory_write`, usually through the Capture skill. Raw transcripts are noisy and can contain things you would not want stored forever.

## Approving the hooks in Codex (one manual step)
Codex only runs hooks you have approved. After installing:

1. Open Codex and run `/hooks`.
2. Find the two **Knowledge Escrow** hooks and trust them.

Until you do, memory still works whenever you ask for it. Codex just won't be reminded automatically.

**We never bypass this step.** The installer does not edit Codex's trust settings and does not touch your own hooks. Organizations can pre-approve hooks for their members through Codex's managed configuration.

## Claude Code
Claude Code runs a plugin's hooks as soon as the plugin is installed and enabled, so there is no separate approval step. Support is planned for milestone M2.
