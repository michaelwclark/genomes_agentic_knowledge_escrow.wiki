# FAQ

**Does my data leave my computer?**
No. There is no server component and no network call at runtime.

**Codex already has memories. Why this?**
They complement each other. Codex's built-in memories are generated summaries injected at session start. Knowledge Escrow is a memory the agent can *search* on demand and write to deliberately. It adds redaction and skills for work such as meeting prep and capture.

**Do I need Node, Docker, or an API key?**
No. The plugin includes everything it needs.

**How big is it?**
About 200 MB installed. Most of that is the embedded runtime and the embedding model.

**Can my team share memories?**
Not yet. Today each person has their own local memory. A shared team store is being considered as an optional add-on.

**Can I use my own branding, skills, or redaction rules?**
That is the **Editions** milestone (M3): layer your own display name, skills, and redaction patterns on the core without forking.

**How do I back up or move my memory?**
Copy `~/.knowledge-escrow/memory_ops.jsonl`. The search index rebuilds from it with `escrow backfill sqlite`.

**Does it work with Claude Code?**
Planned for milestone M2.
