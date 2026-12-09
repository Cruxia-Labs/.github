# Cruxia-Labs

Software and autonomous agents now act on persistent beliefs stored in flat Markdown (`SKILL.md`, `CLAUDE.md`, `AGENTS.md`) — unsigned prose executing with shell, filesystem, and `.env` permissions, with zero cryptographic signing and zero causal retraction when a rule is deleted or poisoned (**belief rot**).

Cruxia builds the missing cryptographic trust and causal retraction layer (all MIT / offline-verifiable), and tests what happens when heterogeneous frontier models coordinate over signed `.crux` v2 state instead of flat Markdown.

## The 5-Domain Cruxia & Collexiv Ecosystem

| Live Surface | Quickstart / Access | What It Verifies |
| :--- | :--- | :--- |
| **[cruxia.ai](https://cruxia.ai/)** | `uvx sagrada-linter read .` | Programme overview, [all 8 instruments](https://cruxia.ai/system/), [60s MCP mount](https://cruxia.ai/mount/), and empirical preprints ([Paper A: 585,968 receipts](https://cruxia.ai/research/testimony-vs-ledger/), [Paper B: 13+ DeepMind AlphaEvolve records beaten, 67.93% Zeta bound, 95 Lean 4 theorems, 82.7–91.1% HBM3 H100 kernels, Apache 2.0 Collexiv-Muse-30B](https://cruxia.ai/research/epistemic-potentiation/), [Note C: 5 Liger-Kernel TIER_A bugs PRs #1803–#1806 & 4 live scorer leaks](https://cruxia.ai/research/auditing-the-auditors/)) |
| **[cruxfile.org](https://cruxfile.org/)** | Zero-install WebCrypto (`12 ms`) | Open `.crux` (`CANON_VERSION = 2`) capsule spec (`Ed25519` `ER1` + `Sigstore Rekor` RFC-6962 + `4096-bit RFC 3161` TSA, `0.20 us` WASM DAG retraction, `mind/*` excluded) |
| **[onesesh.ai](https://onesesh.ai/)** | `uvx --from onesesh 1sesh cloak .` | Socket-blocked `.crux` verification (`1sesh pull`) & `0.5 ms` local stdio MCP memory server (`1sesh mcp`, `-96%` prompt tokens) for Claude Code, Cursor, Codex & Antigravity |
| **[collexiv.org](https://collexiv.org/)** | `uvx --from onesesh 1sesh pull <owner>/<repo>` | `61` 6-gate peer-verified `.crux` scientific capsules (including first-class `MAPPED CLIFF` negative boundaries) + `250` distilled OSS repository brains |
| **[beliefrotindex.com](https://beliefrotindex.com/)** | `uvx er1-verify receipt.er1.json` | Weekly consent-gated census of retracted rules revived across `SKILL.md`, `CLAUDE.md` & `AGENTS.md` + offline `ER1` receipt verifier |

## Shipped Open-Source Repositories

- **[onesesh](https://github.com/Cruxia-Labs/onesesh)** — `.crux` v2 runtime, socket-blocked `1sesh pull`, `1sesh mcp` stdio server, and 6-gate offline verifier
- **[sagrada-linter](https://github.com/Cruxia-Labs/sagrada-linter)** — zero-upload git-history belief-rot linter for `SKILL.md`, `CLAUDE.md`, and `AGENTS.md`
- **[sagrada-mcp](https://github.com/Cruxia-Labs/sagrada-mcp)** — 21-tool MCP write-barrier and `0.20 us` WASM belief-revision preflight gate
- **[er1-spec](https://github.com/Cruxia-Labs/er1-spec)** — signed `ER1` action-receipt specification with Python, Node, and browser WebCrypto verifiers
- **[collexiv-capsules](https://github.com/Cruxia-Labs/collexiv-capsules)** — peer-verified `.crux` v2 scientific capsules and negative boundaries
- **[sagrada-distill](https://github.com/Cruxia-Labs/sagrada-distill)** · **[campanile](https://github.com/Cruxia-Labs/campanile)** · **[buto](https://github.com/Cruxia-Labs/buto)**

Machine-readable discovery: [`cruxia.ai/llms.txt`](https://cruxia.ai/llms.txt) · [`cruxia.ai/llms-full.txt`](https://cruxia.ai/llms-full.txt) · [`cruxia.ai/.well-known/agent-card.json`](https://cruxia.ai/.well-known/agent-card.json) — *Mars Ausili (`mars@cruxia.ai`)*
