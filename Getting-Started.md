# Getting Started

## Requirements
- macOS (Apple Silicon today; Intel, Windows, and Linux are on the [[Roadmap]])
- Codex, either inside the ChatGPT desktop app or as the `codex` CLI

## Install (coming with the first release)
The one-command installer is being finished in milestone M1:

```sh
curl -fsSL https://raw.githubusercontent.com/michaelwclark/genomes_agentic_knowledge_escrow/main/install.sh | sh
```

It will download a verified release, register the plugin with Codex, set up the memory hooks, and run a self-test. It ends with one manual step: approve the hooks in Codex (see [[Hooks]]).

## Build from source (today)
Requires Node 22.22 or newer.

```sh
git clone https://github.com/michaelwclark/genomes_agentic_knowledge_escrow.git
cd genomes_agentic_knowledge_escrow
npm ci
npm run build:codex-plugin
codex plugin marketplace add "$(pwd)/release/codex-marketplace"
codex plugin add knowledge-escrow@knowledge-escrow
```

## Try it
In Codex:
1. Paste some meeting notes and say **"Capture the decisions and action items from these notes."** You'll see a numbered list to confirm, then each item is saved separately.
2. Later, in a new chat: **"Prep me for my next meeting with Dana about the vendor contract."**
3. Or just ask: **"What do I already know about the SSO decision?"**

## Where your data lives
`~/.knowledge-escrow/` holds:
- `memory_ops.jsonl`: the append-only ledger, which is the source of truth.
- `escrow.sqlite`: the search index, rebuildable from the ledger.
- `ingest/`: recent session transcripts for short-term recall, pruned automatically.

To wipe everything, delete that folder, or run the installer with `--uninstall --purge-data`.
