# pgrx, with YugabyteDB compatibility

A fork of [pgrx](https://github.com/pgcentralfoundation/pgrx) carrying three adaptations for
YugabyteDB's PostgreSQL 15 fork, each behind a `yb-pg15` Cargo feature.

**Not affiliated with, or endorsed by, Yugabyte, Inc. or the PostgreSQL Extension Network.**
"YugabyteDB" is a trademark of Yugabyte, Inc.; this fork is named for what it is compatible with.

> **This fork is meant to be temporary.** The three patches are `cfg`-gated, so upstream can take
> them at zero risk to anyone not enabling the feature. The intent is an upstream PR; if it lands,
> this repository should be archived rather than maintained. See *Retirement* below.

## Why it exists

Without these, an extension built with pgrx does not compile against YugabyteDB's PG15 headers:

| # | What YugabyteDB does differently | The adaptation |
|---|---|---|
| 1 | YSQL is multi-threaded, so the process-global `CurrentMemoryContext` is a **thread-local** `YbCurrentMemoryContext` | one crate-root alias in `pgrx-pg-sys`, covering every site pgrx names the upstream symbol |
| 2 | `index_build_range_scan` takes **14** parameters, not upstream's 11 (`YbBackfillInfo*`, `YbPgExecOutParam*`, `YbIndexBuildCallback`) | pass the three extra as `null, null, None`, at all 7 generated call sites |
| 3 | `BackgroundWorker` carries `char bgw_oom_score_adj[BGW_MAXLEN]` | zero the field in the builder's struct literal |

Nothing else is changed. The diff against the upstream tag a branch is based on is 33 added lines
across 5 files, and **every added line is either a comment or inside a
`#[cfg(feature = "yb-pg15")]`** — so with the feature off, the crate compiles byte-identical to the
upstream release it is based on.

## Using it

`[patch.crates-io]` matches on **crate name**, so the crates here are still called `pgrx` and
`pgrx-pg-sys` and still declare the upstream version they are based on. Only the repository is
renamed. In your workspace root `Cargo.toml`:

```toml
[patch.crates-io]
pgrx        = { git = "https://github.com/pt-immer/pgrx-yugabytedb", tag = "v0.19.2-yb.1" }
pgrx-pg-sys = { git = "https://github.com/pt-immer/pgrx-yugabytedb", tag = "v0.19.2-yb.1" }
```

Then forward the feature from your extension crate and combine it with a PostgreSQL major:

```toml
# your-extension/Cargo.toml
[features]
yb-pg15 = ["pgrx/yb-pg15"]
```

```
cargo pgrx package -p your-extension --no-default-features --features pg15,yb-pg15
```

**`yb-pg15` is orthogonal to the `pg1x` majors, not an alternative to one.** Those are mutually
exclusive with each other; `yb-pg15` composes with whichever you pick. YugabyteDB 2025.2.x is PG15.

### Two things that will bite you

- **Do not renumber the crates.** `cargo-pgrx` refuses to build an extension whose `pgrx` version
  differs from the CLI's own. Keep the upstream number and distinguish releases by git tag.
- **Both crates must be patched.** Patching only `pgrx` leaves `pgrx-pg-sys` resolving from
  crates.io, and the build fails confusingly at link time rather than at resolve time.

## Compatibility

Validated means: the extension built against that YugabyteDB image's own headers, loaded, and
behaved **byte-identically to stock PostgreSQL 15** under a full test suite — not merely compiled.

This table is maintained here, at the branch tip. A tag is a snapshot of the code, and a tag
cannot honestly carry its own validation result: the run that earns the word happens after the
tag exists.

| tag | upstream pgrx | YugabyteDB | image digest | status |
|---|---|---|---|---|
| `v0.19.2-yb.1` | `v0.19.2` | `2025.2.5.1-b1` (`PostgreSQL 15.12-YB`) | `sha256:640d29f1…c952b` | validated |
| `v0.19.1-yb.1` | `v0.19.1` | `2025.2.5.1-b1` (`PostgreSQL 15.12-YB`) | `sha256:640d29f1…c952b` | validated |

## When a new YugabyteDB release lands

The three adaptations are facts about YugabyteDB's headers, and YugabyteDB is free to change any
of them. A textual patch that stops matching does not fail loudly on its own, so **check the
symbols before trusting a build**:

- `YbCurrentMemoryContext` still declared, and no upstream-style `CurrentMemoryContext` extern
  beside it (the alias would shadow a process-global with a thread-local)
- `index_build_range_scan` still takes 14 parameters
- `BackgroundWorker` still carries `bgw_oom_score_adj`

Downstream consumers are encouraged to run that check in their own build. A reference
implementation is `probe-yb-abi.sh` in the consuming project.

## Retirement

If upstream accepts the patches, this fork's job is done: consumers drop the `[patch.crates-io]`
block, keep `features = ["yb-pg15"]`, and depend on pgrx from crates.io again. Archive rather than
maintain — a compatibility fork that outlives its incompatibility is just a fork.
