# Cruxia-Labs

**Provably true GPU kernels, cryptographic receipts, and agent memory — recomputable offline with zero telemetry.**

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-111111?style=flat-square)](https://github.com/Cruxia-Labs/.github/blob/main/LICENSE)
[![Telemetry: Zero](https://img.shields.io/badge/Telemetry-Zero_Egress-EB0F10?style=flat-square)](https://cruxia.ai/)
[![Spec: .crux v2 / ER1](https://img.shields.io/badge/Spec-.crux_v2_%2F_ER1-111111?style=flat-square)](https://cruxfile.org/)

Modern GPU kernels fail silently on strided views and precision cliffs, and AI coding agents routinely revive retracted rules across `CLAUDE.md`, `AGENTS.md`, and `SKILL.md` (**belief rot**). Everything published here runs locally on your machine with **zero accounts, zero API keys, and zero outbound telemetry**—emitting offline-verifiable `.crux` (`CANON_VERSION = 2`) and `ER1` receipts under **Apache-2.0** (plus zero-NDA source-evaluation shader packs under **CRUXIA-SOURCE-EVAL-1.0**).

---

## Run It Locally in 30 Seconds

| Tool & Repository | One-Command Local Check | What It Verifies Offline |
| :--- | :--- | :--- |
| **[`cruxia`](https://github.com/Cruxia-Labs/cruxia)**<br>*(PyTorch & Multi-Silicon GPU Gate)* | `pip install cruxia && cruxia qualify --declarative-op "F.silu(gate) * up"` | **12-check `FP64` differential hardware gate** (non-contiguous strides, canary guard buffers, autograd Jacobians, `NaN`/`Inf` traps) minting Ed25519-signed `.crux` v2 receipts (`CRUXIA_NO_TELEMETRY=1`). |
| **[`cruxia-unreal-pack`](https://github.com/Cruxia-Labs/cruxia-unreal-pack)**<br>*(UE 5.4–5.6 Zero-LUT & Pure-`FP32` `.ush`)* | Open `cruxia_unreal_shockwave_capsule.html` or paste into UE5 `Custom` HLSL node | **Drop-in pure-`FP32` `LWC` (`10,000 km → 0.1 mm`, `1.06×`), `2.86×` Zero-LUT `Substrate` (`64 MB → 0 MB`, `100.00%` White-Furnace), and `100,000:1` `3DGS` conics** backed by `20` zero-`sorry` `Lean 4` theorems (`CRUXIA-SOURCE-EVAL-1.0`). |
| **[`onesesh`](https://github.com/Cruxia-Labs/onesesh)**<br>*(Signed `.crux` v2 MCP & Verifier)* | `uvx --from onesesh 1sesh cloak .` | Mounts **Ed25519 + DigiCert RFC-3161 + Sigstore Rekor** verified `.crux` capsules into Claude Code, Cursor, Codex, and Antigravity (`0.5 ms` causal memory routing, socket-blocked offline verify). |
| **[`collexiv-capsules`](https://github.com/Cruxia-Labs/collexiv-capsules)**<br>*(Verified Capsules & Repo Brains)* | `uvx --from onesesh 1sesh pull exp-p2` | **`61` peer-verified scientific/forensic `.crux` capsules**, `127` zero-`sorry` `Lean 4` proofs, and **`250` mountable OSS repository brains** (`vLLM`, `PyTorch`, `Transformers`, `SGLang`, `MCP`). |
| **[`sagrada-linter`](https://github.com/Cruxia-Labs/sagrada-linter)**<br>*(Agent Belief-Rot Linter & CI Action)* | `uvx sagrada-linter read .` | Deterministic git-history linter & GitHub Action catching retracted rules revived across `CLAUDE.md`, `AGENTS.md`, `.cursorrules`, and `SKILL.md` (test fixture: [`sagrada-specimen`](https://github.com/Cruxia-Labs/sagrada-specimen)). |
| **[`sagrada-distill`](https://github.com/Cruxia-Labs/sagrada-distill)**<br>*(Git History to `.crux` Compiler)* | `pipx install sagrada-distill && sagrada-distill transform --demo` | Compiles repository lockfiles, configs, and rule histories into byte-stable `~22 KiB` signed `.crux` timelines and catch ledgers. |
| **[`sagrada-mcp`](https://github.com/Cruxia-Labs/sagrada-mcp)**<br>*(MCP Write-Barrier & ER1 Preflight)* | `pip install sagrada-mcp` | 21-tool Model Context Protocol server gating consequential agent actions against typed repo beliefs and minting offline-verifiable `ER1` receipts. |
| **[`er1-spec`](https://github.com/Cruxia-Labs/er1-spec)**<br>*(Open Receipt Format & Verifiers)* | `uvx --from er1-verify er1-verify golden_vectors.json` | Reference `ER1` specification and `12` frozen golden vectors verified identically across **Python, Node.js, and `12 ms` browser WebCrypto**. |
| **[`campanile`](https://github.com/Cruxia-Labs/campanile)**<br>*(Git Line-Custody Observatory)* | `uvx campanile replay xz` | Pure diff-structure analyzer calibrated on `CVE-2024-3094` (`xz`) and a `406`-repo PyPI fleet—measuring file-class custody inversions and prohibition scar birth dates offline. |
| **[`buto`](https://github.com/Cruxia-Labs/buto)**<br>*(Bit-Exact ML Pre-Registration Loop)* | `uvx buto demo` | Ten-second CPU research loop binding training data, order, and held-out test worlds to a signed prediction hash so any stranger can recompute every bit offline. |

---

## Live Verification Surfaces

- **[cruxia.ai](https://cruxia.ai/)** — Multi-silicon verification architecture, [60s MCP mount](https://cruxia.ai/mount/), `127` zero-`sorry` `Lean 4` theorems, and research preprints ([Papers A, B & Note C](https://cruxia.ai/research/)).
- **[cruxfile.org](https://cruxfile.org/)** — Open `.crux` (`CANON_VERSION = 2`) specification and `12 ms` zero-upload browser WebCrypto verifier.
- **[onesesh.ai](https://onesesh.ai/)** — `1sesh` CLI and socket-blocked MCP runtime (`ai.onesesh/onesesh`).
- **[collexiv.org](https://collexiv.org/)** — Peer-verified scientific capsules and `250` mountable OSS repository brains.
- **[beliefrotindex.com](https://beliefrotindex.com/)** — Weekly empirical census of zombie rules across public AI repositories.

Machine-readable discovery: [`cruxia.ai/llms.txt`](https://cruxia.ai/llms.txt) · [`cruxia.ai/llms-full.txt`](https://cruxia.ai/llms-full.txt) · [`cruxia.ai/.well-known/agent-card.json`](https://cruxia.ai/.well-known/agent-card.json)  
*Airgap Covenant: Every Cruxia CLI defaults to `--no-telemetry` (`CRUXIA_NO_TELEMETRY=1`). Zero customer or evaluator code ever leaves your machine or trains our weights.* — **Mars Ausili (`mars@cruxia.ai`)**
