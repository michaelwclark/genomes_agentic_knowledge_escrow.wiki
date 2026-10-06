# Knowledge Escrow

**Local-first memory for AI agents.** Knowledge Escrow lets Codex (in the ChatGPT app or CLI), and soon Claude Code, remember decisions, commitments, people, and lessons across chats. Everything stays on your own computer.

> Your knowledge, held in escrow until the moment it's needed.

## Why
AI agents forget everything between chats. You re-explain context, decisions get re-argued, and promises made in a meeting vanish. Knowledge Escrow gives agents a small, durable memory with four tools: `memory_read`, `memory_write`, `memory_link`, `memory_forget`.

## What makes it different
- **Turnkey.** One install. No Node, Docker, databases, or API keys.
- **Private by design.** Memory lives in one folder in your home directory. Nothing is sent anywhere.
- **Redaction built in.** SSNs, card and account numbers, and your own custom patterns are replaced before anything is stored.
- **Built for work, not just code.** Meeting prep, capturing decisions and action items, notes about people.
- **Searches by meaning, offline.** A small embedding model runs on your machine.

## Status
| Piece | Status |
|---|---|
| Core engine (ledger, SQLite search, offline embeddings, redaction, MCP server) | Available on `main` |
| Codex plugin with skills | Available (build from source) |
| One-command installer + memory hooks + release downloads | In progress, milestone M1 |
| Claude Code plugin | Planned, M2 |
| Editions (your own branding, skills, and redaction patterns) | Planned, M3 |
| Smarter capture (people, commitments, initiatives) | Planned, M4 |

## Pages
- [[Getting Started]]
- [[How It Works]]
- [[Hooks]]
- [[Privacy and Security]]
- [[FAQ]]
- [[Roadmap]]
- [[Decisions]]

Plans and tickets live in [Issues](https://github.com/michaelwclark/genomes_agentic_knowledge_escrow/issues) and the [Project board](https://github.com/users/michaelwclark/projects/2).
