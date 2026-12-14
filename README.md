# DOB-EVO

DOB-EVO is a production-oriented CellScript profile for evolving Digital Object state on CKB without mutating the original Spore DOB Cell.

The core idea is simple:

```text
immutable Spore DOB + live DobEvolutionStateV1 + decoder = current render state
```

The base DOB remains stable. Evolution happens through a typed successor state Cell with explicit actions, fixtures, schemas, and proof evidence.

This repository is standalone. It is also consumed by the main CellScript compiler repository as a submodule at:

```text
proposals/evolving-dob/evolving-dob-profile-v1
```

## How The Profile Works

DOB-EVO separates identity from change. The Spore DOB stays the canonical object, while `DobEvolutionStateV1` records the live evolution line for that object. Renderers combine the immutable DOB, the latest live evolution state, and the committed decoder to produce the current view.

The CellScript profile enforces this as a state machine:

- `initialise_dob_state` starts the state line for one Spore/Cluster identity.
- `evolve_dob_state` replaces the live state with generation `+1` and a new event commitment.
- `finalise_dob_state` closes the line so later evolution is rejected.

The important invariant is continuity. The profile preserves identity fields, advances generation monotonically, binds each accepted action into `DobEvolutionEventV1`, and rejects stale state, replayed generations, legacy encodings, and mismatched rule or decoder commitments.

## What Is Included

| Path | Purpose |
| --- | --- |
| `src/evolving_dob_type.cell` | The CellScript source for initialise, evolve, and finalise actions. |
| `schemas/` | State, intent, and event layout notes. |
| `fixtures/` | Positive and negative scenario labels for builders and VM harnesses. |
| `proofs/` | Invariant matrix and proof-plan material. |
| `docs/` | Profile, security, production-readiness, and registry-pressure notes. |
| `tools/src/main.rs` | Local package and registry pressure check. |
| `tools/src/devnet.rs` | Local CKB devnet workflow for deployment and live registry evidence. |

## Quick Start

Use [CellScript 0.40 at a42bb6bd](https://github.com/CellScript-Labs/CellScript/commit/a42bb6bdef103400144b76f69f51b2a77e034887)
with Edition 2027 authoring v17 and metadata schema 82. The crate version
alone does not identify this source contract. Set `CELLC` to the absolute
path of the same compiler used on your PATH.

```bash
cellc build --frozen --release --target riscv64-elf --target-profile ckb
cellc check --frozen --target-profile ckb --primitive-strict 0.16
cellc package verify --json
cellc publish --dry-run
cargo run --quiet --locked --manifest-path tools/Cargo.toml -- --profile-root "$PWD" registry-pressure
```

These commands are intended to prove that the source package is internally coherent before you wire it into a registry or deployment process.

## Local Devnet Evidence

Use a disposable copy of the profile. The workflow writes Deployed.toml
for this node. Set CKB_REPO and CKB_BIN to the checkout and binary of
[CKB 0.207.0](https://github.com/nervosnetwork/ckb/commit/f7fa4436737756f97a24e254f22c13a36316ecea).

```bash
cargo run --quiet --locked --manifest-path tools/Cargo.toml -- --profile-root "$PWD" devnet-workflow --pretty
```

That workflow starts a local integration node, deploys the built type script as a live code Cell, writes deployment metadata, verifies the registry identity including `--live`, emits action build plans, generates the TypeScript builder, and runs the generated builder tests.

The local run on 14 December 2026 committed the 40,696-byte code Cell,
verified its data hash against Cell.lock, checked three action plans and
passed offline and live registry verification and generated builder tests.
The devnet tool resolves the funding Lock dependency by a unique genesis
data hash. The test covers deployment and builder generation. The eleven
fixture descriptions remain inputs for separate action execution tests.

The last retrievable [Edition 2027 source](https://github.com/CellScript-Labs/dob-evo/tree/a60bceba3cf08633022d38d849340b7220ac8ea9)
supplies the unchanged schemas, fixtures and proof documents. The state
still uses CKB Type ID. Events are create-only resources. The source keeps
the three action names, ordered fields, hash domains and guard order.

## Production Boundary

DOB-EVO/1 intentionally does not support legacy evolving-DOB encodings. It is scoped to the `DobEvolutionStateV1` model and the invariants documented under `docs/` and `proofs/`.

Start with:

- `docs/PROFILE.md`
- `docs/PRODUCTION_READINESS.md`
- `docs/SECURITY.md`
- `proofs/invariant_matrix.json`
