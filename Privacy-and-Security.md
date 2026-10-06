# Privacy and Security

- **Local only.** No network calls at runtime. The embedding model ships with the plugin.
- **One folder.** Everything lives under `~/.knowledge-escrow/`, covered by your disk encryption. Delete the folder to erase it all.
- **Redaction before storage.** Built-in detectors: US Social Security numbers, employer IDs, payment card numbers (Luhn-checked), bank routing numbers (checksum-verified), account numbers, and dates of birth. Search results are redacted again on the way out.
- **Custom patterns.** Add your own, such as internal customer or case IDs, with `KNOWLEDGE_ESCROW_REDACTION_PATTERNS`, a JSON list of `{ "name", "regex" }`.
- **Redaction is a safety net, not a guarantee.** Pattern matching cannot catch everything. The skills instruct agents never to save credentials or customer personal data in the first place.
- **Forget.** `memory_forget` tombstones a memory and removes it from the search index.
- **Supply chain.** Releases are published with SHA-256 checksums, and the installer verifies them. CI runs a secret scan on every change, plus a privacy check over source and built artifacts.
- **Consent.** Hooks only run after you approve them in Codex. See [[Hooks]].

Found a security problem? Please open a private security advisory on the repository rather than a public issue.
