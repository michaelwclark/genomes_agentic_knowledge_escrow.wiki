# How It Works

```mermaid
flowchart LR
  subgraph Harness["Codex · Claude Code (planned)"]
    A[Agent] -->|memory_read / memory_write| MCP
    H[Hooks] -.-> A
    S[Skills] -.-> A
  end
  subgraph Plugin["Knowledge Escrow (runs locally)"]
    MCP[MCP server] --> R[Router]
    R --> RD[Redaction] --> C[Classifier]
    C --> J[(Ledger: JSONL)]
    C --> Q[(SQLite: full-text + vectors)]
    E[Offline embeddings] --> Q
    R --> HM[Recent transcripts]
  end
```

## Saving a memory
1. The agent calls `memory_write` with one self-contained item, for example: *"Commitment (2026-10-01): Priya owes Sam the pilot invite list by 2026-10-03."*
2. **Redaction** replaces sensitive values with `[REDACTED:type]`.
3. The **classifier** assigns a kind (fact, preference, lesson, …) and scope. Skills can pass a hint.
4. **Dedupe:** identical content is never stored twice.
5. The item is appended to the **ledger** and indexed in **SQLite** with an embedding.
6. The response says exactly where it landed.

## Finding a memory
1. The agent calls `memory_read` with a short question.
2. Search runs in parallel over the SQLite index (keyword **and** meaning), the ledger, and recent transcripts.
3. Results are merged, de-duplicated, ranked, and redacted again before the agent sees them.

Ranking blends keyword relevance (BM25) with semantic similarity: `0.6 × lexical + 0.4 × vector`.

## Offline semantic search
Embeddings come from [potion-base-8M](https://huggingface.co/minishlab/potion-base-8M), an MIT-licensed static embedding model. It runs in plain JavaScript: no GPU, no native add-ons, no network. Each embedding takes about 0.05 ms.

## Components
| Component | Role |
|---|---|
| MCP server | `memory_read`, `memory_write`, `memory_link`, `memory_forget`, `memory_health`, `memory_analytics` over stdio or HTTP |
| Router | Single entry point for reads and writes |
| Ledger | Append-only JSONL; tolerant of torn writes; rotating backups |
| SQLite store | Node's built-in SQLite with FTS5; rebuildable with `escrow backfill sqlite` |
| Redaction | Built-in detectors plus custom regex patterns |
| Skills | **Meeting Prep** and **Capture** |
| Optional add-ons | Postgres/pgvector, Ollama embeddings, file search over folders you choose |

## Packaging
The plugin ships a single self-contained executable, with Node embedded, so nothing needs to be installed first. A small launcher falls back to an existing Node if the executable can't run.
