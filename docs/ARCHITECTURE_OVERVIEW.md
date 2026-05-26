# Redacted Architecture Overview

ShadowProof Bridge is organized around the following high-level flow:

```text
Natural-language math
        ?
LLM tool-calling interface
        ?
formalization routing layer
        ?
Lean/Mathlib-oriented proof workflow
        ?
diagnostic feedback
        ?
repair-loop governance
        ?
certificate / audit artifact
Governance Layer

The system is designed to sit between model reasoning and formal verification.

Its purpose is not to replace Lean, Mathlib, or a frontier model. Its purpose is to govern the interaction between them.

Proof-State Semantics

ShadowProof Bridge uses a ShadowHoTT / bilattice-inspired proof-state model, tracking proof progress using richer state than flat pass/fail status.

Safety Layer

The architecture includes theorem-lock safety, schema validation, diagnostic routing, and controlled certificate generation.

Implementation Status

The implementation exists privately and is available only under controlled review terms.
