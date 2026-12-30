# ADR-001: Immutable Append-Only Index Records with Post-Quantum ML-DSA-65 Signatures

- **Status:** Accepted
- **Date:** 2026-12-30
- **Scope:** `registry`

## Context

Package registries are high-value supply-chain targets. Silent re-uploads, tag rewriting, or classical-only key compromises can poison downstream builds without leaving forensic evidence. `nomancry-inprod/registry` must allow any user or CI runner to verify package authenticity offline with zero central server trust.

## Decision

Store package index manifests as **immutable, append-only TOML files** in Git, signed with **FIPS 204 ML-DSA-65** (`schema = 2`) over the exact UTF-8 bytes preceding `[signature]`, pinned to exact 40-character Git commit SHAs and deterministic SHA-256 source-tree checksums. Withdrawals use sibling `.yank` records rather than mutating or deleting published records.

## Alternatives Considered

| Option | Pros | Cons | Reason Rejected |
| :--- | :--- | :--- | :--- |
| Mutable central HTTP registry server | Fast search and instant edits | Requires trusted server ops; mutable history weakens offline reproducibility | Violates zero-server-trust and auditability goals. |
| Ed25519-only signatures | Smaller signature size | Vulnerable to future quantum harvest-now-decrypt/forge risks over long-lived archives | ML-DSA-65 provides standardized FIPS 204 post-quantum assurance directly in `nc`. |
| Deleting withdrawn versions | Simpler directory tree | Breaks historical lockfiles and erases audit trail | Sibling `.yank` records preserve forensic history cleanly. |

## Consequences

- **Positive:** Complete offline cryptographic verification, tamper-evident Git history, and zero server hosting dependencies.
- **Negative / Trade-offs:** Published records can never be edited to fix typos or rebrand historical package paths; legacy records must remain untouched and tracked via `legacy-records.txt`.
- **Follow-up / Verification:** Enforced on every PR via `scripts/verify_registry.py`, `tests/test_verify_registry.py`, and `nc registry verify`.
