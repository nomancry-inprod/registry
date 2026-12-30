<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/y2k-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/brand/y2k-light.png">
    <img src="assets/brand/y2k-light.png" width="280" alt="registry logo">
  </picture>
</p>

# NC Package Registry

The central, Git-backed index for **NC** packages (`nomancry-inprod/registry`). The registry is an index, not a package store: package sources stay in their own Git repositories and every published record pins an exact commit and content checksum.

## Index layout

```text
packages/<name>/<version>.toml
```

Examples:

```text
packages/conduit/0.3.0.toml
packages/strata/0.7.0.toml
packages/shoal/0.3.0.toml
packages/sonar/0.3.0.toml
```

## Record schema

Each record declares `schema = 1` (legacy, unsigned) or `schema = 2` (signed). New records MUST use `schema = 2`.

| Field | Meaning |
| --- | --- |
| `schema` | Record schema version: `1` (legacy) or `2` (signed) |
| `name` | Package name; must match the directory name and the package's `nc.toml` `[package].name` |
| `version` | Exact `MAJOR.FEATURE.HOTFIX` (`X.Y.Z`) SemVer 2.0.0 version; must match `<version>.toml` and the package manifest |
| `git` | HTTPS clone URL of the package's Git repository (allowlisted org: `nomancry-inprod`) |
| `rev` | Full 40-character lowercase hexadecimal commit SHA |
| `entry` | Safe relative entry source file inside the repository tree (for example `src/main.nc` or `lib.nc`) |
| `checksum` | SHA-256 content checksum of the package source tree, in `sha256:<64 lowercase hex>` form |
| `capabilities` | Explicit capability declarations (or `[capabilities] uses = [...]` / `pure = true`); FFI must be scoped as `FFI("<library>")` |
| `[dependencies]` | Map of dependency alias to SemVer requirement range; alias must equal the dependency package name |
| `[provenance]` | Optional provenance attestation table (`proved = true`, `builder`, `reproducible`, `source_sha256`, `git`, `rev`) |
| `[signature]` | ML-DSA-65 signature over the record body (required for `schema = 2`, must be the final TOML table) |

The `checksum` covers the deterministic source tree used by `nc lock` (sorted relative paths and file bytes, excluding `.git` and any symlinks). Registry trees must not contain symlinks or entry paths that escape the package root.

A package may expose a library entry (`lib.nc`) that differs from the executable entry in its `nc.toml`; both are covered by the same checksum.

## Signatures

`[signature]` contains:

```toml
[signature]
algorithm = "ML-DSA-65"
public_key = "<3904 hex characters = 1952 bytes>"
sig = "<6618 hex characters = 3309 bytes>"
```

The signed payload is the exact UTF-8 byte sequence of the record before the line containing only `[signature]` (including the blank line that precedes it). Records are immutable, so the signature covers the exact published bytes.

Generate a signing key with:

```sh
nc keygen
```

Keys are stored under `~/.nc/keys/mldsa65.key` (override with `NC_SIGNING_KEY` or `--key`).

## Publishing & Verification

Publishing happens through a pull request against this repository:

```sh
# In a clean checkout of the package repository (root == repository root):
nc publish --registry ../registry --entry lib.nc
# commit the new packages/<name>/<version>.toml and open a pull request
```

`nc publish` refuses to overwrite an existing record, signs the record with ML-DSA-65, and verifies the signature before writing it.

CI validates immutability, schema, name/version consistency, 40-hex `rev`, capability declarations, checksums, and ML-DSA-65 signatures:

```sh
python3 -m unittest discover -s tests -v
python3 scripts/verify_registry.py --registry . --warn-missing-provenance
nc registry verify --registry . --require-signature --check-sources --legacy-allowlist legacy-records.txt
```

`legacy-records.txt` is an exact SHA-256 allowlist of immutable historical records that predate the current checksum/signing conventions. Editing any allowlisted record invalidates the exemption and fails verification; all other records are verified strictly.

See [`PROVENANCE.md`](PROVENANCE.md) for the full zero-supply-chain-attack policy and strict-mode transition checklist.

## Immutability and yanking

- Published records are immutable. Editing, deleting, or renaming an existing `<name>/<version>.toml` is never allowed. Ship a new version instead.
- Version withdrawal (yank) uses a signed sibling file `packages/<name>/<version>.yank` without rewriting the immutable `.toml` record.

## Development and local registries

For offline development, fixtures, and CI, a registry can also be a local directory containing the same `packages/<name>/<version>.toml` tree. A dependency may point at a local directory registry explicitly, or tools may be configured to use one as the active registry via `NC_REGISTRY`. Resolution, fetch, and offline `nc fetch`/`nc lock --check` verify every tree against both the index record checksum and the lockfile checksum before acceptance.

## Packages (47 distinct packages / 58 immutable records)

### Reference Infrastructure Stack (`nomancry-inprod/ncp-*`, 6 packages / 6 records, `schema = 2`, ML-DSA-65 signed)

- `ncp-db` `0.9.0`: pure-NC multi-model database engine with native PostgreSQL v3 wire protocol, SQL transactions/JOIN/GROUP BY, and `nc_reflex` Bloom filter. Entry: `src/main.nc`.
- `ncp-broker` `1.0.0`: pure-NC durable message broker, job queue, pub/sub streams, consumer groups, cron scheduler, and `nc_reflex` adaptive routing. Entry: `src/main.nc`.
- `ncp-vault` `0.2.0`: pure-NC secrets & lease vault daemon with atomic `/compact` and ML-DSA-65/PQC primitives. Entry: `src/main.nc`.
- `ncp-gateway` `0.2.0`: pure-NC reverse proxy & capability-bounded API gateway daemon. Entry: `src/main.nc`.
- `ncp-metrics` `0.2.0`: pure-NC metrics ingestion, Prometheus scrape, and observability daemon. Entry: `src/main.nc`.
- `ncp-storage` `0.2.0`: pure-NC object/blob storage daemon with atomic `/compact` and content verification. Entry: `src/main.nc`.

### Ecosystem & Application Packages (`nomancry-inprod/*`, 9 packages / 13 records)

- `amber` `0.2.0`: deterministic time-travel replay & tamper-evident BLAKE2b-256 / ML-DSA-65 audit ledger engine.
- `conduit` `1.0.0` (`0.2.0`–`0.9.0` retained), zero-panic, capability-bounded, linear-lease durable message broker, job queue & cron scheduler (Work Queues + DLQ + Pub/Sub Streams + Consumer Groups + Cron + BLAKE2b Merkle WAL + HTTP/1.1 Server + Prometheus `/metrics`) in pure NC (`.nc`). Entry: `src/main.nc`.
- `glassbox` `1.0.0`: single-binary AI agent & MCP capability firewall with honey deception.
- `mycelium` `0.1.0`: zero-trust capability-market AI agent swarm with linear `TaskToken` handoffs.
- `shoal` `0.3.0` (legacy `0.2.0` retained), deterministic linear/XOR/edge MLP models, training, and ML-DSA-65 checkpoint signing helpers.
- `sonar` `0.3.0` (legacy `0.2.0` retained), PQC-sealed Swimmer dialect: pulse encoding/decoding, the acoustic ratchet, and X-Wing/ML-DSA-65 channels.
- `strata` `0.7.0` (`0.4.0` retained), zero-panic, capability-bounded, linear-transaction multi-model database engine (KV/TTL + JSON Tables + Vector Search + MVCC Time-Travel + BLAKE2b Merkle WAL + HTTP/1.1 Server) in pure NC (`.nc`). Entry: `src/main.nc`.
- `terrarium` `0.1.0`: living ecosystem & micro-economy arena with compile-time linear energy conservation.
- `veil` `0.1.0`: zero-oracle secrets & lease broker with `secret[str]` zeroization.

### Core Stable Packages (`nomancry-inprod/nomancry`, 32 packages / 32 records, `0.1.0`, `schema = 2`, ML-DSA-65 signed)

- **HTTP & Web (7)**: `http_client`, `http_router`, `http_guard`, `http_problem`, `rate_limit`, `health_probe`, `url_query`
- **Auth & Security (3)**: `jwt_policy`, `auth_claims`, `isurus_oauth2_oidc`
- **CLI & Config (3)**: `cli_args`, `env_config`, `feature_flags`
- **SQL & Database (7)**: `sql_builder` (Postgres + SQLite), `sql_guard`, `db_pool`, `db_tx`, `db_migrate`, `isurus_sql_query`, `isurus_sql_migrate`
- **Observability & Logging (4)**: `structured_log`, `otel_trace`, `obs_log`, `isurus_otel_otlp`
- **Resilience & Protocols (5)**: `circuit_breaker`, `retry_budget`, `jsonrpc`, `isurus_grpc`, `isurus_protobuf`
- **Formats & Tools (3)**: `yaml`, `md`, `diff`
