# contagion-core

## General folder structure

```text
contagion-core/                    repo root (Cargo workspace)
├── Cargo.toml                     workspace manifest; shared versions and lints
├── rust-toolchain.toml            pin the Rust version
├── README.md
├── LICENSE
├── CHANGELOG.md
├── .github/workflows/ci.yml       fmt, clippy -D warnings, tests, benches compile
│
├── crates/
│   ├── contagion-core/            the engine: pure Rust, no Python or R knowledge
│   │   ├── Cargo.toml
│   │   ├── src/
│   │   │   ├── lib.rs             public API and module declarations
│   │   │   ├── error.rs           [1] EpiError, Result alias
│   │   │   ├── ids.rs             [1] AgentId, CompartmentId, ColumnId
│   │   │   ├── rng.rs             [2] seeded streams, fork, draws
│   │   │   │
│   │   │   ├── data/              storage layer (the "data-oriented" part)
│   │   │   │   ├── mod.rs
│   │   │   │   ├── schema.rs      [3] ColumnKind, Scalar, ColumnSpec, Schema
│   │   │   │   ├── column.rs      [3] Column enum, ColumnType trait, typed slices
│   │   │   │   ├── population.rs  [5] column set, agent count, multi-column access
│   │   │   │   ├── builder.rs     [5] locality-ordered construction, household offsets
│   │   │   │   ├── compartments.rs [4] compartment names to CompartmentId
│   │   │   │   └── index.rs       [6] sparse-set membership per compartment
│   │   │   │
│   │   │   ├── commands.rs        [7] deferred state changes, apply phase
│   │   │   ├── params.rs          [8] parameter table, time-varying schedules
│   │   │   │
│   │   │   ├── contact/           who can infect whom
│   │   │   │   ├── mod.rs         ContactSampler trait
│   │   │   │   ├── mixing.rs      [9] random mixing
│   │   │   │   ├── household.rs   [9] household sampler using offsets
│   │   │   │   ├── network.rs     [16] CSR adjacency
│   │   │   │   ├── grid.rs        [16] spatial hash
│   │   │   │   └── metapop.rs     [16] patches and between-patch coupling
│   │   │   │
│   │   │   ├── sim/               orchestration
│   │   │   │   ├── mod.rs
│   │   │   │   ├── system.rs      [10] System trait
│   │   │   │   ├── scheduler.rs   [10] ordered phases
│   │   │   │   └── world.rs       [10] owns population, rng, params, commands as separate fields
│   │   │   │
│   │   │   ├── systems/           the epidemiological rules
│   │   │   │   ├── mod.rs
│   │   │   │   ├── transmission.rs [11]
│   │   │   │   ├── transitions.rs  [12]
│   │   │   │   ├── vital.rs        [15] births, deaths, ageing
│   │   │   │   ├── vaccination.rs  [15]
│   │   │   │   └── intervention.rs [15]
│   │   │   │
│   │   │   ├── output/
│   │   │   │   ├── mod.rs
│   │   │   │   ├── collectors.rs  [13] counts, incidence, Rt
│   │   │   │   └── export.rs      tabular and Arrow-ready output (later)
│   │   │   │
│   │   │   ├── batch.rs           [17] parallel replicates (rayon)
│   │   │   └── config.rs          declarative model definition (serde); the layer bindings use
│   │   │
│   │   ├── tests/                 integration tests
│   │   │   ├── conservation.rs    S+E+I+R+D = N at every step
│   │   │   ├── determinism.rs     same seed same result; 1 thread equals 8 threads
│   │   │   ├── reference_seir.rs  distributions against the Python reference
│   │   │   └── common/mod.rs      shared test helpers
│   │   │
│   │   ├── benches/               Criterion benchmarks
│   │   │   ├── step_scaling.rs    time per step against N
│   │   │   ├── index_moves.rs     sparse-set operations
│   │   │   └── contact_sampling.rs  random against locality-ordered ids
│   │   │
│   │   └── examples/
│   │       ├── seir_minimal.rs    [14] the walking skeleton
│   │       ├── household_seir.rs
│   │       └── metapop_seir.rs
│   │
│   ├── contagion-cli/             optional thin binary: run a config file, write CSV
│   │   └── src/main.rs
│   │
│   ├── contagion-py/              [18] PyO3 + maturin
│   │   ├── Cargo.toml
│   │   ├── pyproject.toml
│   │   ├── src/lib.rs             native module (contagion._core)
│   │   └── python/contagion/      Python-side wrapper and type stubs
│   │       ├── __init__.py
│   │       └── _core.pyi
│   │
│   └── contagion-r/               [18] extendr
│       ├── DESCRIPTION
│       ├── NAMESPACE
│       ├── R/
│       └── src/rust/              Rust glue
│
├── data/                          small fixtures: reference outputs, example configs
├── docs/
│   ├── design.md                  data layout, update semantics, invariants
│   ├── column-access-table.md     per system: reads, writes, access pattern
│   └── benchmarks.md              recorded numbers per milestone
└── scripts/
    └── make_reference.py          runs the old Python model, saves reference distributions
```
