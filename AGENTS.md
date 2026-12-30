# AGENTS.md: `nomancry-inprod/registry`

Instructions for AI coding agents and automated contributors working in this repository.

## 1. Repository Purpose & Invariants

`nomancry-inprod/registry` is the central, Git-backed index for **NC** packages. It stores **index records only**. Package source trees remain in their own Git repositories.

**Non-negotiable invariants:**
- **Immutability:** Published `packages/<name>/<version>.toml` records MUST never be modified (`M`), deleted (`D`), renamed (`R`), or have their file type changed (`T`). CI enforces this in `.github/workflows/validate.yml` (`policy-audit`). Ship a new SemVer version instead.
- **Revocation (yanking):** Never edit an existing `.toml` record to withdraw a release; publish a sibling `packages/<name>/<version>.yank` record.
- **Post-quantum signatures:** Every new record MUST use `schema = 2` and carry a valid **ML-DSA-65** (FIPS 204) signature in `[signature]` over the exact UTF-8 bytes preceding the `[signature]` line:
  - `algorithm = "ML-DSA-65"`
  - `public_key`: 3904 lowercase hex characters (1952 bytes)
  - `sig`: 6618 lowercase hex characters (3309 bytes)
  - `[signature]` MUST be the final TOML table in the file (no unsigned trailing sections).
- **Exact source pinning:**
  - `git`: HTTPS Git URL ending in `.git` from an allowlisted GitHub org (`nomancry-inprod` by default; `benthica` retained in validator for immutable legacy records).
  - `rev`: full 40-character lowercase hexadecimal commit SHA.
  - `entry`: safe relative path (no leading `/`, no `\`, no `:`, no `..`).
  - `checksum`: `sha256:<64 lowercase hex>` covering the deterministic source tree (excluding `.git` and symlinks).
- **Explicit capability surface:** Declare `capabilities` / `[capabilities] uses` (or `pure = true` / `[]`). Bare/unscoped `FFI` is forbidden, use scoped `FFI("<library>")`.
- **Current inventory (baseline at `284c2b9`):** 41 distinct packages / 52 immutable `.toml` records.

## 2. Repository Map

| Path | Purpose |
| --- | --- |
| `packages/<name>/<version>.toml` | Immutable, ML-DSA-65 signed package index records (41 packages, 52 records) |
| `scripts/verify_registry.py` | Zero-dependency Python 3.11+ policy & provenance validator (`--warn-missing-provenance` / `--strict` / `--json`) |
| `tests/test_verify_registry.py` | Stdlib `unittest` suite for `scripts/verify_registry.py` |
| `.github/workflows/validate.yml` | CI pipeline: immutability gate, Python policy audit, unit tests, and `nc` cryptographic/source verification |
| `PROVENANCE.md` | Supply-chain security & strict-mode transition policy |
| `assets/brand/` | Brand banner (`banner.jpg`) and logo (`logo.png`) |
| `README.md` | Public documentation, schema reference, and package index |

## 3. Local Verification Commands

Run before opening any pull request that touches manifests, scripts, or tests:

```sh
# 1. Zero-dependency validator unit tests (stdlib unittest)
python3 -m unittest discover -s tests -v

# 2. Policy audit in CI transition mode (expects 0 errors)
python3 scripts/verify_registry.py --registry . --warn-missing-provenance

# 3. Strict mode check (fails until all non-allowlisted records declare proved = true & capabilities)
python3 scripts/verify_registry.py --registry . --strict

# 4. Full cryptographic ML-DSA-65 signature & pinned source-tree verification (requires nc CLI)
nc registry verify --registry . --require-signature --check-sources --legacy-allowlist legacy-records.txt
```

## 4. Versioning Rule (`MAJOR.FEATURE.HOTFIX`)

- All releases and package versions follow **`MAJOR.FEATURE.HOTFIX` (`X.Y.Z`)**:
  - `MAJOR` (`X`): breaking schema, CLI, API, or language/ABI changes.
  - `FEATURE` (`Y`): backward-compatible new features or capabilities.
  - `HOTFIX` (`Z`): backward-compatible bug fixes, security patches, or urgent repairs.
- **No autonomous releases:** Agents MUST NOT autonomously bump versions, publish signed package records, create Git tags, or trigger releases without explicit human approval.

## 5. Branding Rules

- Use **strict `nc` / `nomancry-inprod` / `.nc`-only branding** in all new documentation, scripts, manifests, examples, and commit messages.
- Do not introduce legacy compiler/org names or `.isr` extensions in new text or examples.
- Exception: never rewrite immutable published `packages/**/*.toml` files or rename existing published package directory names solely for rebranding.

## 6. Pull Request & Merge Workflow

1. Branch from `main` using a descriptive branch name (e.g., `docs/agents-and-readme-sync`, `feat/register-<pkg>-<ver>`).
2. Make minimal, focused changes; self-review `git diff` before committing.
3. For **docs-only** commits (no manifest/script/workflow changes), include `[skip ci]` in the commit message.
4. Open a pull request against `main` and merge via squash-merge with branch deletion:
   ```sh
   gh pr merge --squash --delete-branch
   ```
5. Remove any temporary local clones or scratch artifacts after merging.
