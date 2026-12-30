# GLOSSARY.md — Domain Vocabulary for `nomancry-inprod/registry`

Pure domain definitions for the signed NC package index. Definitions describe supply-chain concepts rather than file paths or validator helper functions.

| Term | Domain Definition | Invariants & Edge Cases | Not to Be Confused With |
| :--- | :--- | :--- | :--- |
| **Index Record** | An immutable, versioned manifest binding a package name and SemVer version to an exact source commit, deterministic checksum, capability surface, and post-quantum signature. | Once published, an index record must never be modified, deleted, or renamed. | The package source repository itself. |
| **Yank Record** | A separate revocation artifact marking a previously published package version as withdrawn without mutating the original index record. | Preserves auditability and reproducible historical builds while warning downstream resolvers. | Deleting or overwriting a published index record. |
| **ML-DSA-65 Signature** | A FIPS 204 post-quantum digital signature authenticating the exact UTF-8 payload of an index record before the signature block. | Covers every field above the signature table; no unsigned trailing fields are permitted. | Transport-layer TLS signatures or Git commit GPG signatures alone. |
| **Source Pinning** | Binding a package version to an allowlisted HTTPS Git repository, a full 40-character commit SHA, a safe relative entry path, and a deterministic SHA-256 tree checksum. | Mutable branches or tags are never accepted as source pins. | Floating SemVer ranges in a consumer manifest. |
| **Capability Surface** | The explicit set of side-effect permissions declared by a package (`pure` or named capabilities). | Bare unscoped `FFI` is forbidden; any FFI usage must be explicitly scoped. | OS-level container seccomp profiles. |
| **Strict Provenance Mode** | The verification policy requiring every non-legacy index record to carry verified proofs and explicit capability declarations. | Enforced progressively while preserving historical immutable records via the legacy allowlist. | Transition warning mode (`--warn-missing-provenance`). |
