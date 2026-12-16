# Cruxia-Labs

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-111111?style=flat-square)](https://github.com/Cruxia-Labs/.github/blob/main/LICENSE)
[![Telemetry: Off](https://img.shields.io/badge/Telemetry-Off_by_Default-EB0F10?style=flat-square)](https://cruxia.ai/)
[![Spec: .crux / ER1](https://img.shields.io/badge/Spec-.crux_%2F_ER1-111111?style=flat-square)](https://cruxfile.org/)

Open-source tools for testing GPU kernels against `FP64` references, tracking retracted rules in git history, and verifying cryptographic execution receipts offline.

Every CLI below runs locally with no account, no API key, and outbound network telemetry disabled by default.

## Tools and repositories

| Repository / Package | Try it locally | What it does |
| :--- | :--- | :--- |
| **[`cruxia`](https://github.com/Cruxia-Labs/cruxia)** | `pip install "cruxia[runtime]" && cruxia qualify --declarative-op "F.silu(gate) * up"` | Tests PyTorch GPU subgraphs against an `FP64` reference across 12 stride, buffer-canary, autograd, and `NaN` checks, routes `FP64 -> FP32` lowering, and emits Ed25519 `.crux.json` receipts. |
| **[`cruxia-metal`](https://pypi.org/project/cruxia-metal/)** | `pip install cruxia-metal && cruxia-metal taste` | Pure-GPU `PyTorch MPS` and `Apple MLX` numerical firewall, table-free `Metal` shaders, and 4-engine `16 KB` zero-copy Unified Memory loader for `M1`–`M6` Macs. |
| **[`cruxia-unreal-pack`](https://github.com/Cruxia-Labs/cruxia-unreal-pack)** | Paste into a UE 5.4–5.6 `Custom` HLSL node | Pure-`FP32` `.ush` headers for Unreal Engine 5 (`LWC` large-world rays, table-free `Substrate` BRDFs, and high-aspect-ratio `3DGS` conics) with Lean 4 proofs (`CRUXIA-SOURCE-EVAL-1.0`). |
| **[`onesesh`](https://github.com/Cruxia-Labs/onesesh)** | `uvx --from onesesh 1sesh cloak .` | Verifies Ed25519, RFC-3161, and Sigstore Rekor `.crux` archives with network sockets blocked and serves them over stdio MCP (`1sesh mcp`). |
| **[`collexiv-capsules`](https://github.com/Cruxia-Labs/collexiv-capsules)** | `uvx --from onesesh 1sesh pull exp-p2` | 61 signed `.crux` study archives, Lean 4 proof modules, and 270 pre-compiled git-history capsules for open-source repositories. |
| **[`sagrada-linter`](https://github.com/Cruxia-Labs/sagrada-linter)** | `uvx sagrada-linter read .` | Git-history linter and GitHub Action that detects retracted rules re-entering `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, or `SKILL.md` (fixture: [`sagrada-specimen`](https://github.com/Cruxia-Labs/sagrada-specimen)). |
| **[`sagrada-distill`](https://github.com/Cruxia-Labs/sagrada-distill)** | `pipx install sagrada-distill && sagrada-distill transform --demo` | Compiles git history across lockfiles, configs, and rule files into compact `.crux` timelines showing retired values that reappeared. |
| **[`sagrada-mcp`](https://github.com/Cruxia-Labs/sagrada-mcp)** | `pip install sagrada-mcp` | Model Context Protocol server for recording design decisions, claim revisions, and `ER1` receipts. |
| **[`er1-spec`](https://github.com/Cruxia-Labs/er1-spec)** | `uvx --from er1-verify er1-verify golden_vectors.json` | Specification and 12 frozen test vectors for `ER1` receipts, verified across Python, Node.js, and browser WebCrypto. |
| **[`campanile`](https://github.com/Cruxia-Labs/campanile)** | `uvx campanile replay xz` | Replays git diff structure to measure file-class line custody shifts, calibrated on `CVE-2024-3094` (`xz`) and a 406-repo PyPI sample. |
| **[`buto`](https://github.com/Cruxia-Labs/buto)** | `uvx buto demo` | Ten-second CPU machine-learning loop where training data and held-out evaluation worlds derive deterministically from a pre-registered prediction hash. |

## Web verifiers and documentation

- **[cruxia.ai](https://cruxia.ai/)** — `cruxia` documentation, interactive shader benchmarks, and [research preprints](https://cruxia.ai/research/).
- **[cruxfile.org](https://cruxfile.org/)** — `.crux` / `ER1` format specification and client-side WebCrypto verifier.
- **[onesesh.ai](https://onesesh.ai/)** — `1sesh` CLI and MCP documentation.
- **[collexiv.org](https://collexiv.org/)** — Public index of signed `.crux` capsules.
- **[beliefrotindex.com](https://beliefrotindex.com/)** — Empirical census of revived rules across public repositories.

Machine-readable docs: [`cruxia.ai/llms.txt`](https://cruxia.ai/llms.txt) · [`cruxia.ai/llms-full.txt`](https://cruxia.ai/llms-full.txt) · [`cruxia.ai/.well-known/agent-card.json`](https://cruxia.ai/.well-known/agent-card.json)

Contact: `mars@cruxia.ai`
