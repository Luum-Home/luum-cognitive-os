# Dependency Adoption Evidence — Rust Dependency Refresh — 2026-12-01

## Scope

Refresh the dependencies of `cos-script-exposure-audit-rs`, the only Rust crate in this repository, to the latest published releases. No dependency is added or removed by hand; the original adoption is recorded in [dependency-adoption-rust-script-exposure-audit-2026-05-12.md](dependency-adoption-rust-script-exposure-audit-2026-05-12.md).

Dependency manifests staged in this slice:

- `Cargo.lock`
- `crates/cos-script-exposure-audit-rs/Cargo.toml`

Toolchain: `cargo 1.100.1`, `rustc 1.100.1` (rustup `stable`). The repository pins no Rust version.

## What Changed

| Dependency | Requirement before | Requirement after | Locked before | Locked after |
|---|---|---|---|---|
| `yaml-rust2` | `0.11` | `0.13` | 0.11.0 | 0.13.2 |
| `clap` (`derive`) | `4.5` | `4.6` | 4.6.1 | 4.6.10 |
| `assert_cmd` (dev) | `2.0` | `2.2` | 2.2.2 | 2.2.2 |
| `anyhow` | `1.0` | unchanged | 1.0.102 | 1.0.105 |
| `json` | `0.12` | unchanged | 0.12.4 | 0.12.4 |

`yaml-rust2` is the only change across an incompatible version line. It brings `hashlink` 0.11.1 → 0.12.2 and `hashbrown` 0.16.1 → 0.17.2. `cargo update` also moved transitive crates to their latest releases, among them `syn` 2.0.117 → 3.0.10, and the lockfile went from 45 to 49 packages (`multiversion_no_op`, `rustversion`, `scopeguard` and `simdutf8` are new transitive entries).

No source file changed: the crate uses `yaml_rust2::{Yaml, YamlLoader}` in `src/lib.rs`, and that API compiles unchanged against 0.13.2.

## License Posture

`cargo metadata` over the refreshed workspace reports 49 packages, none without a license and none matching `AGPL`, `SSPL`, `BSL`, `ELv2`, `BUSL` or `GPL`. The crates named above are all `MIT OR Apache-2.0` (`json`: `MIT/Apache-2.0`).

Command:

```bash
cargo metadata --format-version=1 | python3 -c "
import json,sys
pk=json.load(sys.stdin)['packages']
bad=[(p['name'],p.get('license')) for p in pk if any(x in (p.get('license') or '').upper() for x in ['AGPL','SSPL','BSL','ELV2','BUSL','GPL'])]
print('packages',len(pk),'blocked',bad,'no-licence',[p['name'] for p in pk if not p.get('license')])"
```

Observed result:

```text
packages 49 blocked [] no-licence []
```

## Closure Contract

| ADR-208 field | Evidence |
|---|---|
| Imported source and license posture | Same crates as the 2026-05-12 adoption, at newer releases; metadata license check above. |
| COS target primitive | ADR-283 script exposure diagnostic, unchanged. |
| Producer | `crates/cos-script-exposure-audit-rs/src`, unchanged. |
| Consumer | Rust parity tests and optional operator invocation, unchanged. |
| Scheduler or trigger | Manual; the Python CLI remains the production default. |
| Evaluator/reward signal | Parity of the Rust report against the Python report on the real ledger. |
| Lifecycle owner | Rust migration Wave 1 diagnostic slice. |
| Contract tests | `cargo test --workspace`. |
| Demotion path | `git revert` of this commit restores the previous manifest and lockfile. |

## Validation Evidence

Run on 2026-12-01 in a worktree of `origin/main` at `30d893e9c`:

```bash
cargo build --workspace --all-targets
python3 scripts/primitive_readiness_ledger.py --project-dir .
cargo test --workspace
```

Observed result: the build finished without errors and `tests/parity.rs` reported `5 passed; 0 failed`, including `real_ledger_matches_python_report_exactly`.

The parity test reads `docs/06-Daily/reports/primitive-readiness-ledger-scripts-latest.json`, which is ignored by git. In a fresh worktree that file does not exist and the test fails with `scripts ledger not found` until the ledger script has run; the first run of this slice failed for that reason and passed once the ledger was generated. The ledger script also rewrites the tracked `primitive-readiness-ledger-scripts-latest.md`; that rewrite is not part of this slice.

## Not Verified

- The Rust edition stays at 2021; moving to 2024 was not attempted.
- The crate was not run by an operator against a live project beyond the parity test.
