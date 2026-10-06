# Decisions

| Decision | Why |
|---|---|
| Local-first by default; databases and hosted APIs are optional add-ons | Non-technical users should not need infrastructure, and private notes should stay private |
| Ship a self-contained executable instead of requiring Node | Codex launches plugin servers with whatever `node` is on the user's PATH; many users have none |
| Static embeddings (potion-base-8M) in pure JavaScript | ONNX-based models in Node need a large native runtime per platform; static embeddings need none and performed well on work-style queries |
| Node's built-in SQLite with FTS5 | Zero native dependencies. Requires Node 22.22+, where FTS5 is available |
| Append-only JSONL ledger as the source of truth | Easy to inspect, back up, and rebuild indexes from |
| Redaction off in the bare engine, on in the plugin | The engine stays neutral for embedders; the end-user product is safe by default |
| Hooks ship in the plugin; users approve them in Codex | Respect the harness's consent model; never write trust state |
| The Stop hook copies transcripts for short-term recall only | Automatic bulk import is noisy and risks storing sensitive text permanently |
| Release binaries as GitHub Release assets, not in git | Marketplace installs clone full history; large binaries would bloat it forever |
| Planning lives in GitHub Issues, Projects, and this wiki | One public place for plans and tickets |
