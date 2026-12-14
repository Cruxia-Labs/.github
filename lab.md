# Cruxia-Labs — What We Build

We think reliable intelligence is less about fluent generation than **verifiable revision and ground-truth execution** — holding a constraint or physical invariant, revising it deterministically when counter-evidence arrives, and emitting a cryptographic receipt any stranger can recompute offline.

## The Two Silent Failure Modes

1. **Silent Numerical & Memory Drift in GPU Compute:** Unit tests and single-pass code reviews routinely miss strided-view memory overwrites, `FP32` catastrophic cancellation, and autograd gradient leaks across production GPU stacks.
2. **Belief Rot in Agent Memory:** Flat Markdown instruction files (`CLAUDE.md`, `AGENTS.md`, `SKILL.md`) carry zero causal retraction; models and merges routinely re-assert dead rules that were already retired.

## What Ships Here Today (All Apache-2.0 · Offline-Verifiable)

- **Differential Hardware Oracles ([`cruxia`](https://github.com/Cruxia-Labs/cruxia)):** 12-check `FP64` differential qualification across PyTorch subgraphs with honest hardware provenance and Ed25519-signed `.crux` v2 receipts (`CRUXIA_NO_TELEMETRY=1`).
- **Signed `.crux` v2 Memory & MCP Runtimes ([`onesesh`](https://github.com/Cruxia-Labs/onesesh), [`sagrada-mcp`](https://github.com/Cruxia-Labs/sagrada-mcp), [`collexiv-capsules`](https://github.com/Cruxia-Labs/collexiv-capsules)):** Socket-blocked `.crux` capsule verification (Ed25519 + DigiCert RFC-3161 + Sigstore Rekor), `0.5 ms` causal query routing, and `250` distilled open-source repository brains.
- **Git-History Verification & Pre-Registration ([`sagrada-linter`](https://github.com/Cruxia-Labs/sagrada-linter), [`sagrada-distill`](https://github.com/Cruxia-Labs/sagrada-distill), [`campanile`](https://github.com/Cruxia-Labs/campanile), [`buto`](https://github.com/Cruxia-Labs/buto), [`er1-spec`](https://github.com/Cruxia-Labs/er1-spec)):** Deterministic zombie-rule CI gates ([worked diachronic example](showcase/diachronic/)), git-to-`.crux` compilers, diff-structure custody observatories, and bit-exact CPU pre-registration loops.

## Where the Proof Stops (Honest Scope Fence)

Receipt verifiers (`er1-spec`, `1sesh verify`) certify **coherence, provenance, and causal ordering** — that a verdict follows deterministically from the recorded inputs and signatures — while hardware differential gates (`cruxia qualify`) certify **numerical agreement against an `FP64` reference across the tested shapes and boundary traps**. Every tool states its exact verification boundary in `SCOPE_OF_CERTIFICATION.md` or `HONESTY.md`.

---

*A claim about code, math, or agent memory should be something you can recompute yourself, offline, without trusting whoever made it. Run the command. The bytes either agree or they don't.* — **Mars Ausili (`mars@cruxia.ai`)**
