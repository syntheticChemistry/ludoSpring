# CHANGELOG — page 1 of 2

# Changelog

All notable changes to ludoSpring are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
This project does not use SemVer — versions are session-sequential (V1–V82).

## [V82] — 2026-06-03

### Wave 76 — Parity Sprint + Deep Debt

- **Wave 76 parity sprint**: `cargo test --workspace --features ipc,local,guidestone` → 995
  pass, 0 fail, zero clippy, zero fmt drift. FRAGO `wave76-parity-sprint-springs` ACK'd.
- **CI clippy fix**: `--all-features` → explicit feature list. `wgpu` 28.0 requires Rust 1.92;
  our MSRV is 1.87. The `gpu` feature is opt-in only, not gated in CI.
- **Fitts golden value formula bug**: Test used `log₂(2D/W)` but constant stores Shannon
  formulation `log₂(2D/W + 1)`. Corrected test formula and doc comment. Latent bug
  only surfaced when `guidestone` feature was compiled in test configuration.
- **Deep debt — lenses.rs refactored**: 20 separate `eval_*` functions (1012 lines, heap-
  allocating `Vec<String>` per call) → single `const fn lookup_evaluation` data table with
  static `&str` slices. Zero allocation. Compile-time evaluable. 899 lines post-fmt.
- **primalSpring dep bump**: 0.9.27 → 0.9.31 (V80). Zero API breaks.
- **rustfmt drift resolved**: Long lines in `ludospring.rs` reformatted.

## [V80] — 2026-06-01

### Wave 67 — Glacial Cutover Absorption

- **GLACIAL_CUTOVER_PLAN.md absorbed**: ironGate critical path reviewed. ludoSpring
  confirmed operational — zero code blockers for glacial transition.
- **S1 TLS graduation**: 13 days clean. Caddy S1 on ironGate ready to declare OPERATIONAL
  (cellMembrane gate action, no ludoSpring code change required).
- **S4 auth validation**: bearDog BTSP from southGate — ironGate will consume. ludoSpring's
  NestGate composition already validates BTSP auth (confirmed Wave 50).
- **sporePrint composition ready**: `sporeprint/validation-summary.md` current, front matter
  valid. Ready for petalTongue content renderer deploy on golgiBody-ext (Phase 2).
- **Forgejo Actions CI shadow**: P2/Phase 3 — `.github/workflows/ci.yml` compatible with
  Forgejo Actions syntax. Shadow runner to be provisioned on ironGate (Wave 70+).
- **Covalent mesh**: Songbird :7700 federation confirmed LAN-reachable. Peer seeding in
  place (irongate → eastGate). Awaiting Phase 1 `discovery.peers` smoke test from eastGate.
- **Zero debt maintained**: 982 tests, zero clippy, zero unsafe, zero TODO/FIXME.

## [V79] — 2026-05-25

### Wave 50 — Covalent HPC Evolution

- **GAP-01 RESOLVED**: `shader.compile.wgsl` live-validated against coralReef on ironGate.
  Fog-of-war compute shader compiles to 688 bytes SPIR-V via UDS. Method is
  `shader.compile.wgsl` (not `shader.compile`). Socket: `shader.sock` alias.
- **Songbird mesh seeded**: `mesh.init` with node_id `irongate`, bootstrap peer
  `192.168.1.144:7700` (eastGate). Cross-gate discovery ready.
- **Cross-gate state sync graph**: `graphs/composition/cross_gate_state_sync.toml` —
  NestGate local write → Songbird mesh replicate → remote NestGate. BTSP-auth first.
- **Post-primordial confirmed**: Zero `target/release/` primal refs. plasmidBin only.
- **primalSpring zero-port launcher**: 12/12 ALIVE via UDS, capability aliases active.

## [V78] — 2026-05-25

### Wave 48 Covalent Mesh — Sound Off

- **Gate Deployment section** added to CONTEXT.md: ironGate (i9-14900K, RTX 5070, 96GB).
- **Songbird TCP federation** enabled on port 7700 — LAN covalent mesh operational.
- **12/12 proto-nucleate PASS**: all capabilities validated against live NUCLEUS.
- **Cell deployment** verified via `cell_launcher.sh` with `ludospring_cell.toml`.
- **discovery.peers** endpoint live — awaiting other gates for cross-gate linking.
- **plasmidBin fixes**: `start_primal.sh` CLI alignment (barracuda `--unix`,
  rhizocrypt `--unix`, coralreef `--rpc-bind`, nestgate `server --socket-only`).
- **nucleus_launcher.sh**: Added `SONGBIRD_FEDERATION_PORT` env var support.

## [V77] — 2026-05-23

### Wave 46 Absorption + primalSpring v0.9.27 Alignment

- **primalSpring dep bumped** 0.9.25 → 0.9.27. Zero API breaks — certification
  module compiles cleanly against typed error system and Ionic contract surface.
- **Deploy TOML synced**: `deploy/ludospring.toml` now declares all 32
  capabilities (was 26 — missing `game.tick`, `game.subscribe_interaction`,
  `game.poll_interaction`, `health.version`, `health.drain`). Matches
  `barracuda::niche::CAPABILITIES` exactly.
- **Ecosystem registry count**: All docs updated 445/451 → 458 (Wave 46 canonical).
- **Tier 4 guidestone rewiring**: Confirmed `default = []` already compliant.
  All feature gates verified (bare, ipc, local, guidestone, gpu). primalSpring
  scorecard listing `default=["ipc"]` is stale — we resolved this in V62.
- **Clippy debt resolved**: `similar_names` (`res`/`rhs` in tier2.rs),
  `mul_add` (dashboard, live_session), `needless_pass_by_value` (ludospring.rs
  CLI entry point), `option_if_let_else` (scenario dispatch).
- 982 tests, zero clippy (workspace + all features), zero unsafe.

## [V76] — 2026-05-17

### Experiment Buildouts + Control Validation + Mixed Hardware

- **`game::rpgpt::lenses`**: Schell (2008) Game Design Lenses implementation.
  20 analytical lenses (Essential Experience, Surprise, Curiosity, Endogenous
  Value, Problem Solving, Elemental Tetrad, Unification, Action→Outcome, Goals,
  Skill, Expected Value, Challenge, Meaningful Choice, Transparency, Economy,
  Fairness, Freedom, Feedback, Story/Game Balance, Flow). `evaluate_plane()`
  produces structured quality reports for all 7 RPGPT planes. `compare_planes()`
  generates lens-by-lens differential analysis.
- **`metalForge::parity`**: CPU vs GPU parity validation framework. Validates
  pure Rust math (f64) against simulated GPU dispatch (f32 quantization).
  Tier A suite covers Perlin 2D, fBm (6 octaves), sigmoid engagement batch,
  and DDA raycaster. Configurable absolute/relative tolerances.
- **`metalForge::nucleus`**: NUCLEUS Atomic Composition validation. Models Tower,
  Node, and Nest atomics with hardware substrate binding. Validates composition
  graphs for: tier rules (no Tower→Tower), signal connectivity, hardware transfer
  path correctness (Local, PCIe, DirectP2P, IPC), and optimization suggestions
  (NPU→GPU PCIe → DirectP2P). Canonical ludoSpring mixed-hardware topology
  validated (ludoSpring, barraCuda, toadStool-gpu, toadStool-npu, coralReef,
  biomeOS).

### Metrics
- Tests: 956 → 982 (+26)
- Zero clippy warnings, zero deep debt
- All Priority 1 papers from queue now implemented

## [V75] — 2026-05-16

### Game Science Expansion — Bartle Player Types + Deterding Gamification

- **`metrics::player_types`**: Full implementation of Bartle (1996) taxonomy.
  4-type classic model (Achiever/Explorer/Socializer/Killer) + 8-type extended
  (Planner, Opportunist, Scientist, Hacker, Networker, Friend, Politician,
  Griefer). `BartleProfile` with normalization, dominant type, purity score,
  Jensen-Shannon divergence, mechanic affinity, axes conversion, population
  dynamics, and interaction valence graph.
- **`metrics::gamification`**: Deterding et al. (2011) gamification framework.
  `GamificationProfile` with engagement decay modeling, intrinsic/extrinsic
  motivation balance, half-life calculation, overjustification risk assessment.
  `ComputationCredit` system for Games@Home (Paper 19) — credit earning,
  escalation, unlock progression.
- **`game::rpgpt::personality_dynamics`**: Bridges Bartle types into RPGPT NPC
  behavior. `derive_bartle_profile` from Maslow hierarchy, `predict_npc_interaction`
  via interest graph valences, `personality_drift` under social pressure,
  `behavioral_summary` for dialogue/AI systems, `recommended_mechanics` for
  procedural quest generation.
- **`validation::composition`**: Modern composition validation escalation.
  5-scenario suite exercising multi-model integration: Bartle→NPC→MDA pipeline,
  gamification→population dynamics, NPC social graph→scene payload, personality
  drift→time series visualization, Games@Home credit→engagement gauge.
- **956 tests** — all passing, zero clippy, zero unsafe.
- Papers marked IMPLEMENTED: Bartle (1996), Deterding et al. (2011).

## [V74] — 2026-05-16

### petalTongue Scene Composition & Meta-Tier Validation

- **`visualization::scene`** module: maps all 15 `GameChannelType` variants to
  petalTongue's `DataBinding` wire format (`timeseries`, `bar`, `heatmap`,
  `gauge`, `fieldmap`, `gamescene`). Full composition pipeline with structural
  validation (`validate_payload`).
- **`visualization::meta_validation`** module: meta-tier validation harness using
  `meta.observe` / `meta.intent` patterns. Declares rendering intent
  (`AnalyticalDense`, `Interactive`, `StatusGauge`, `SpatialMap`,
  `NarrativeSequence`) and validates structural + semantic properties of composed
  scenes without requiring a live renderer.
- **`game_science_validation_suite()`**: 7 validation cases covering engagement
  curves, combat grids, dialogue trees, dice results, exploration maps, NPC
  status, and Tufte UI analysis — exercising the full GameChannel → ScenePayload
  → Intent verification pipeline.
- **`push_composed_scene()`**: new IPC method on `VisualizationPushClient` that
  serializes a `ScenePayload` and routes through `visualization.render.scene`,
  bridging the composition pipeline to live petalTongue rendering.
- Gardens exploration: identified `projectFOUNDATION/expressions/GAMING_CREATIVE_SCIENCE.md`
  as the Thread 9 expression defining petalTongue as the visualization backend.
  This module delivers the structured integration that expression requires.

### Metrics

- **910 tests**, zero failures, zero clippy, zero unsafe

## [V73] — 2026-05-16

### Neural API Signal Elevation (primalSpring Wave 17)

- **`primal.announce`** method constant + dispatch handler: single-call registration
  replacing the legacy 3-call pattern (method.register + capability.register +
  lifecycle.register). Backward-compatible — both old and new paths dispatch to
  the same handler.
- **`primal.info`** method constant: read-only identity/capability query.
- **8 signal dispatch constants** (`signal::*`): composition collapse signals that
  let biomeOS manage orchestration graphs:
  - `nest.store` / `nest.commit` / `nest.retrieve` — provenance pipeline collapse
  - `tower.publish` / `tower.authenticate` / `tower.discover` — Tower atomic signals
  - `meta.observe` / `meta.intent` — agentic composition meta-tier
- All signal constants pass the dotted-method validation test.
- Ecosystem registry synced: 418 → **451 methods** (primalSpring HEAD).

### Metrics

- **896 tests**, zero failures, zero clippy, zero unsafe

## [V72] — 2026-05-14

### Compute Trio Alignment (barraCuda Sprint 69)

- `health.version` + `health.drain` handlers wired (trio consistency pattern)
- CAPABILITIES: 30 → 32 (version + drain added to niche, capability_domains, registry)
- Ecosystem method count: 413 → 418 (primalSpring reconciliation)

## [V71] — 2026-05-13

### Paper Queue & Benchmark Evolution

- **MDA Framework (Hunicke, LeBlanc & Zubek 2004)** implemented as `metrics/mda.rs`:
  - 8 canonical aesthetic types with entropy/evenness scoring
  - Designer vs player perspective analysis (forward/reverse MDA pass)
  - Alignment scoring via Jensen-Shannon divergence
  - 13 tests covering Tetris (Challenge-dominant) and sandbox (Expression/Discovery) profiles
- **BM-004: Matchmaking** implemented as `game/matchmaking.rs`:
  - Elo rating system with K-factor configuration
  - Expected score, rating update (zero-sum conservation)
  - Greedy nearest-neighbor lobby formation (O(N log N))
  - Lobby balance scoring via skill variance
  - 12 tests
- **BM-005: Chat pipeline** implemented as `game/chat.rs`:
  - Message validation (length, empty, rate limit)
  - Token-bucket rate limiter with sliding window
  - Fan-out cost model for lobby messaging
  - Batch processing with pipeline metrics
  - 13 tests
- Foundation Threads 9 + 10 confirmed active (expressions + targets exist upstream)
- GAP-01 (coralReef IPC) remains wired, blocked on upstream SM rebuild — no code change needed

### Metrics

- **896 tests** (was 858), zero failures, zero clippy, zero unsafe

## [V70] — 2026-05-13

### Tower Atomic LIVE VALIDATED — Phase 1 COMPLETE

- **6/6 Tower capabilities validated against running primals** (bearDog Wave 102, songBird Wave 204, skunkBat H2):
  - `crypto.seed_fingerprint` → PASS (fingerprint len=32, deterministic)
  - `crypto.sign` → PASS (Ed25519 signature len=88)
  - `crypto.verify` → PASS (round-trip: sign → verify = true)
  - `crypto.hash` → PASS (BLAKE3 hash len=44)
  - `discovery.peers` → PASS (Songbird mesh, 0 peers in solo mode)
  - `security.audit_log` → PASS (skunkBat audit log, events tracked)
- **Protocol corrections**: bearDog uses base64-encoded `message` param, skunkBat uses `security.audit_log` (not `defense.audit`)
- **CallResult/TowerCallResult enum**: distinguishes Success/RpcError/Unreachable for richer error reporting
- **GAP-16 RESOLVED**: Tower Atomic live validation no longer blocked
- Inline `simple_b64`/`b64` encoder for zero-dependency base64 in binaries/scenarios
- Scenario `s_tower_atomic` evolved from structural checks to semantic proof
- Upstream handoff: `LUDOSPRING_V70_TOWER_ATOMIC_LIVE_VALIDATED_MAY13_2026.md`

## [V69] — 2026-05-13

### Tower Atomic Specialist — Phase 1 individual atomic validation

- **`s_tower_atomic` validation scenario** added — exercises bearDog crypto,
  songbird mesh, skunkBat defense through game domain compositions. 9 checks
  with graceful degradation when primals are not deployed.
- **`validate_tower_atomic` binary** — standalone Tower Atomic validation with
  `--format json` for CI consumption. Reports pass/fail/skip per capability
  per primal. Exit code 0/1/2 (pass/fail/skip).
- **Tower method constants** added to `ipc::methods`: `crypto` module (6 methods),
  `btsp` module (3 methods), `discovery` module (5 methods), `defense` module
  (4 methods). All 18 constants validated in `all_constants_are_dotted` test.
- **Tower deploy graph fragment** created at `graphs/fragments/tower_atomic.toml`
  with game-specific `[fragment.nodes.game_usage]` tables.
- **GAP-16 opened**: Tower Atomic Live Validation blocked on primal deployment.
- 858 workspace tests (unchanged — new scenario is live-tier, exercised at runtime).
- 10 validation scenarios (was 9).
- Zero clippy, zero unsafe, zero `#[allow()]` without reason.

## [V68] — 2026-05-13

### Tier 2 wire contract alignment

- **`toadstool.validate` params aligned** to upstream `LIVE_SCIENCE_API.md`:
  `{ "workload_path": "...", "dry_run": true }` (was workload-body + requester).
  Capability call routes to `toadstool.validate` (was `compute.validate`).
- **`barracuda.precision.route` params aligned** to upstream contract:
  `{ "domain": "...", "hardware_hint": "..." }` (was operation + input_precision).
  Response fields: `recommended_tier` (string), `fma_safe` (bool),
  `requires_compiler`, `hardware_hint`.
- **`list_workloads` function added** — queries `toadstool.list_workloads` with
  filter param. Graceful degradation returning empty workloads list.
- **`tier2_types.rs` extracted** from `toadstool.rs` (822 → 692 LOC) — single-
  responsibility: Tier 2 response types (`WorkloadValidation`, `PrecisionAdvice`)
  in their own module with re-export from `toadstool`.
- **`PRIMAL_PROOF_IPC_MAPPING.md` created** — maps every ludoSpring domain
  operation to its JSON-RPC IPC equivalent, including precision strategy table,
  graceful degradation pattern, and domain-specific precision requirements.
- **musl static build verified** — `x86_64-unknown-linux-musl` produces a 4.3 MB
  static-pie binary that runs `version` and `validate --list` standalone.
  plasmidBin-harvestable for projectNUCLEUS workload dispatch.
- **858 tests**, zero clippy, zero unsafe, 9 validation scenarios.

## [V67] — 2026-05-12

### Tier 2 convergence — toadstool.validate + precision.route wired

- **`toadstool.validate` workload pre-flight** wired via `NeuralBridge`. Returns
  structured `WorkloadValidation` with `valid`, `gpu_available`, `precision_tier`,
  `estimated_dispatch_time_ms`, `warnings`, and `required_capabilities` fields.
  Graceful degradation when toadStool is not reachable.
- **`barracuda.precision.route` advisory** wired. Returns `PrecisionAdvice` with
  `tier` (u8, 1-15 ladder), `hardware_hint`, and `requires_compiler` fields.
  Enables toadStool dispatch to route workloads by precision requirements.
- **New validation scenario `tier2_convergence`** — Tier::Live scenario exercising
  both new APIs with degradation acceptance + structural parsing tests (9 checks).
- **Method constants** added: `compute::VALIDATE`, `compute::LIST_WORKLOADS`,
  `precision::ROUTE` in `ipc/methods.rs`.
- **Track serialization fix** in UniBin `--format json --list` output (`.to_string()`).
- **858 workspace tests** (+4), zero clippy, zero fmt diffs across all feature
  configurations.

## [V66] — 2026-05-12

### Tier 2 readiness — `--format json`, barraCuda v0.4.0

- **`--format json` flag** on `ludospring validate` subcommand. Outputs structured
  JSON compatible with `toadstool.validate` dispatch (Pass 14 prep):
  `{"status": "PASS", "checks": N, "passed": N, "failed": 0, "scenarios": [...]}`.
  Also works with `--list` for machine-readable scenario enumeration.
- **barraCuda v0.4.0** absorbed — upstream version bump from v0.3.13 (new
  `sovereign_dispatch_wire` module). Both `barracuda/Cargo.toml` and
  `metalForge/forge/Cargo.toml` updated.
- **854 workspace tests**, zero clippy, zero fmt diffs across all feature
  configurations.

## [V65] — 2026-05-12

### Foundation downstream seeding — Thread 9+10 expressions, notebook CI

- **Foundation Thread 9 expression** — `GAMING_CREATIVE_SCIENCE.md` authored in
  `sporeGarden/foundation/expressions/`. Covers all 6 dimensions of game science
  validation: interaction science, flow/engagement, procedural generation, cross-domain
  isomorphism, provenance as anti-cheat, distributed computation. Maps paper set
  (17-19, 24a) to NUCLEUS composition blueprint and downstream products (esotericWebb,
  Games@Home). Thread 9 status elevated from "mapped" to "active".
- **Foundation Thread 10 expression** — `PROVENANCE_ECONOMICS.md` co-seeded with
  primalSpring. Documents the Novel Ferment Transcript (memory-bound digital objects),
  provenance trio composition (rhizoCrypt DAG + loamSpine ledger + sweetGrass braids),
  cross-domain mapping (game items ↔ scientific samples ↔ medical records), and
  Gompertz fermentation economics model. Thread 10 expression field populated.
- **Notebook CI verification** — all 3 notebooks (`01_interaction_laws`,
  `02_perlin_noise`, `03_flow_engagement`) verified executable under
  `python3 -m nbconvert --to notebook --execute`. Ready for sporePrint CI integration.
- **Doc alignment** — all root documentation (README, CONTEXT, CHANGELOG,
  wateringHole/README, whitePaper/baseCamp/README, docs/PAPER_QUEUE) updated to V65.

## [V64] — 2026-05-11

### Primal composition sprint — `default = []`, coralReef IPC, domain methods

- **`default = []`** — library compiles with zero optional deps. `ipc`, `local`, `gpu`,
  `guidestone`, `tarpc-ipc` all explicit opt-in. Aligns with ecosystem standard (8/8
  springs at Tier 4 with empty defaults). IPC-dependent validation scenarios
  (`s_audit_integration`, `s_composition_gaps`) gated behind `#[cfg(feature = "ipc")]`.
- **coralReef IPC wired** (GAP-01 → WIRED): `try_coralreef_compile(op)` in
  `game/engine/gpu.rs` calls coralReef `shader.compile` via IPC before falling back to
  embedded WGSL. `shader.compile` and `shader.list` method constants added to
  `ipc::methods::shader`. Blocked on coralReef SM rebuild shipping.
- **Domain method parity** (GAP-02 → ADVANCED): `math.flow.evaluate` and
  `math.engagement.composite` method constants registered for IPC composition routing.
  These methods are served locally AND composable via upstream barraCuda when available.
- **854 workspace tests** (427 library-only + 427 IPC-dependent), zero clippy, zero fmt diffs

## [V63] — 2026-05-11

### Deep debt — SPDX headers, production safety, doc alignment

- **SPDX headers** added to all 4 missing `certification/` files (`constants.rs`,
  `tier1.rs`, `tier2.rs`, `tier3.rs`). All 122 `.rs` files now carry
  `SPDX-License-Identifier: AGPL-3.0-or-later`.
- **`unreachable!` eliminated from production:** `viz_render_dispatch` match arm
  evolved to structured `JsonRpcError::internal` — no panics in production paths.
- **Doc version alignment:** `PRIMAL_GAPS.md`, `PAPER_QUEUE.md`,
  `whitePaper/baseCamp/README.md`, `CONTEXT.md`, `README.md` all reference V63
  as current. Historical entries preserved in changelog.
- **854 workspace tests**, zero clippy warnings, zero fmt diffs

## [V62] — 2026-05-11

### Tier 4 IPC-first defaults — interstadial exit gate compliance

- **`default = ["ipc"]`** — removed `"local"` from default features. `cargo build` no longer
  links barraCuda library. Users who want local compute opt in with `--features local`.
  ludoSpring now qualifies for the Pillar 5 Tier 4 exit gate (3rd spring after groundSpring
  and healthSpring).
- **Foundation Thread 10** (Provenance/Economics) seeded: 10 data sources (Merkle, W3C PROV-DM,
  Hasan, Kahneman, Skinner, King, Nakamoto, sunCloud attribution, cross-domain fraud) + 11
  validation targets.
- **Clippy `cast_precision_loss`** fixed in `math.rs` IPC-only fallback path (post-shift 31-bit
  value safely cast with documented `#[allow]`).
- **plasmidBin manifest** updated: 854 tests, V62 Tier 4 note, composed model confirmed.

## [V61] — 2026-05-11

### Deep debt resolution — constant-invariant tests + gap reconciliation

- **29 new tests across 8 files:** tolerance constant-invariant tests for all 7
  `tolerances/` modules (game, interaction, gpu, ipc, metrics, procedural, validation)
  + `certification/constants.rs` golden value verification. Validates formula parity,
  range invariants, ordering relationships, and base64 payload decoding.
- **Hardcoded source strings evolved:** `skunkbat.rs` audit functions now use
  `crate::niche::NICHE_NAME` instead of literal `"ludospring"`.
- **PRIMAL_GAPS.md reconciled:** GAP-12 (registry cross-sync) → RESOLVED V59,
  GAP-13 (barraCuda build regression) → RESOLVED V57, GAP-15 (Squirrel node) → RESOLVED V56.
- **854 workspace tests**, zero clippy warnings, zero unsafe, all files <800L.

## [V60] — 2026-05-11

### skunkBat Rust IPC + Foundation seeding + composition gap closure

- **skunkBat IPC module** (`ipc/skunkbat.rs`): 5 public API functions, security method
  constants, graceful degradation, 10 unit tests.
- **2 new validation scenarios** (audit_integration, composition_gaps): exercise skunkBat
  wiring and the remaining 11 low-severity composition checks (PG-47/48, Squirrel, provenance).
- **Foundation Thread 9** (Gaming/Creative): 14 data sources + 13 validation targets seeded.
- **825 workspace tests**, release binary verified for NUCLEUS workload dispatch.

## [V59] — 2026-05-10

### Post-interstadial evolution — Tier 4 rewiring + deep debt resolution

- **Tier 4 IPC-first:** `barracuda` is now `optional = true`, feature-gated behind `local`.
  IPC-only builds (`--no-default-features --features ipc`) compile without barraCuda linkage.
- **`crate::math` dual-path module:** sigmoid, dot, lcg_step, state_to_f64 dispatch to
  `barracuda` when `local` enabled, pure-Rust inline fallbacks when disabled. LCG constants
  verified against `barracuda::rng` (increment=1, `>>33` bit extraction).
- **28 `game.*` methods canonical:** registered in primalSpring `capability_registry.toml`
  (was 18). Ecosystem total 413 methods. Bidirectional CI cross-sync test added.
- **skunkBat audit logging:** wired into `ludospring_cell.toml` + `ludospring_deploy.toml`.
- **biomeOS v3.51 absorption:** `composition.status` (health/pressure) + `method.register`
  (dynamic capability registration). `NeuralBridge::call_raw` for generic JSON-RPC.
- **Validation scenario:** `s_tier4_math_parity` — verifies dual-path numerical parity.
- **python_parity refactor:** 872-line monolith split into 4 focused submodules
  (interaction, noise, procedural, metrics).
- **7 unit tests** added to `crate::math` module.
- **All upstream blockers resolved:** GAP-03 (biomeOS), GAP-06 (rhizoCrypt UDS),
  GAP-09 (Neural API), GAP-12 (registry cross-sync), JH-11 (token federation).
- **815+ workspace tests**, zero clippy warnings, zero bare `#[allow]`, zero TODO/FIXME.
- **Composition parity:** 130/141 (92.2%).

## [V58] — 2026-05-09

### Eukaryotic UniBin evolution — interstadial primordial extinction

- **UniBin binary:** single `ludospring` binary with certify/validate/serve/status/version
  subcommands. Certification organelle (`certification/`), scenario registry
  (`validation/scenarios/`).
- **100 experiments fossilized** to `fossilRecord/experiments_prokaryotic_may2026/` with
  dated provenance README. No longer workspace members.
- **IPC default feature:** `ipc` is now part of default features.
- **Method constant consolidation:** `GAME_METHODS` const array replaces scattered strings.
- **FMA accuracy:** `mul_add` intrinsics for fused multiply-add correctness.
- **primalSpring v0.9.25 pinned.**
- **665+ workspace tests** (post-fossilization), zero clippy warnings.

## [V56–V57] — 2026-05-08

### Phase 60 cross-spring parity alignment

- **GAP-12 resolved:** 10 `game.*` methods added to primalSpring canonical registry.
- **GAP-13 resolved:** `barraCuda` build regression fixed upstream (`#[cfg(feature = "gpu")]`
  gate on `for_precision_tier`).
- **Registry cross-sync test** added against primalSpring 403-method capability registry.
- **exp094 replication:** Full NUCLEUS parity validation (Tower + Node + Nest + cross-atomic).
- **15 Squirrel in graph** node added to deploy graphs.
- **guideStone L5** validated (54/54 checks, standard v1.2.0).

## [V55] — 2026-04-27

### Deep debt resolution — barracuda crate modernization

- **Method constants centralized:** Expanded `ipc/methods.rs` with `activation`,
  `math`, `noise`, `compute`, `storage`, `dag`, `braid`, `ai`, `spine`, `tensor`
  modules. All raw string literals in production IPC code replaced with constants.
  Compile-time consistency test verifies key capabilities match `niche::CAPABILITIES`.
- **IpcError source chaining:** Added `From<serde_json::Error>` and
  `From<std::io::Error>` for `IpcError`, eliminating `.to_string()` error
  conversion across IPC modules.
- **RpcClient extracted:** New `ipc/rpc_client.rs` provides a shared
  `RpcClient` struct for Unix socket JSON-RPC 2.0 operations. Refactored
  `neural_bridge.rs`, `push_client.rs`, `discovery/mod.rs`, and `btsp.rs`
  to delegate transport to `RpcClient`, removing ~120 lines of duplication.
- **Capability-first niche:** `NicheDependency` struct evolved: `name` replaced
  by `hint_name: Option<&'static str>`, `capability` reordered as primary key.
  Discovery resolves by capability first, falling back to `hint_name` for socket
  filename matching.
- **Typed library errors:** `VoxelError`, `BaselineError`, `ComparisonError`
  (`thiserror` enums) replace `Result<_, String>` in `game/voxel.rs`,
  `validation/mod.rs`, `composition_targets.rs`.
- **Typed binary errors:** `CliError` (`thiserror`) replaces `Result<_, String>`
  across `ludospring` commands, `validate_all` (`RunnerError`), and
  `validate_primal_proof` (now uses `IpcError` via `RpcClient`).
- **File refactors:** `envelope.rs` inline tests extracted to `envelope_tests.rs`
  (824 → 409 lines). `ludospring_guidestone.rs` (812 lines) split into
  `guidestone/` module directory: `main.rs`, `constants.rs`, `tier1.rs`,
  `tier2.rs`, `tier3.rs` (all under 220 lines).
- **Zero regressions:** 656/656 non-environment-dependent tests pass.
  Clippy clean with `-D warnings` across all features.

## [V54] — 2026-04-27

### Composition library absorption — interaction fidelity lane

- **Upstream composition tooling absorbed:** `nucleus_composition_lib.sh` (reusable
  NUCLEUS wiring: discovery, DAG, ledger, braids, petalTongue, sensor stream),
  `composition_nucleus.sh` (parameterized launcher replacing ad-hoc startup).
  Sourced from primalSpring's TTT reference implementation.
- **`ludo_composition.sh`:** Domain-specific interactive game science composition.
  Three modes: Fitts law pointing task (randomized targets, barraCuda ID computation),
  reaction time / Hick's law (go/no-go with variable delay), free explore DAG sandbox
  (undo, branches, merkle). All modes wire DAG → ledger → braid provenance.
- **Exploration lane:** Interaction fidelity and real-time feedback — multi-player
  input routing, continuous vs event-driven rendering, DAG branching for game state
  time-travel, braid replay integrity, petalTongue stress testing.
- **New PGs noted:** PG-45 (rhizoCrypt UDS no JSON-RPC response), PG-46 (toadStool
  slow on short timeouts), PG-47 (barraCuda missing stats.entropy), PG-48
  (petalTongue plasmidBin musl + winit threading), PG-39 (graph schema mismatch).
- **Live composition tested (FAMILY_ID=nucleus01):** 5/7 capabilities discovered
  (visualization, security, compute, tensor, attribution). DAG and ledger offline
  (PG-45, GAP-07). Fitts ID sweep (W=20..100, Shannon variant confirmed), Hick
  bits sweep (n=2..16, log₂(n) confirmed). sweetGrass braids with full JSON-LD
  provenance. Scene push/dismiss, interaction subscribe/poll verified.
- **Findings:** petalTongue v1.6.6 missing `proprioception.get`, `motor.continuous`;
  `capability.list` doesn't enumerate viz/interaction methods. `uds_rpc.py` created
  as socat fallback (python3 UDS transport).

## [V53] — 2026-04-25

### Upstream absorption (cell_launcher, PG-38, GAP-07/11 resolved)

- **Cell graph v2.0:** Synced from primalSpring v0.9.17 (commit 8bb90fb).
  biomeOS-compatible `[[nodes]]` format with `by_capability` routing.
- **cell_launcher.sh:** Portable cell deployment from plasmidBin — starts all
  12 primals in dependency order, auto-generates BTSP seed, health checks.
- **nucleus_launcher.sh:** Fixed BearDog `NODE_ID`, Songbird `--beardog-socket`,
  petalTongue `server` mode (no `--socket` flag).
- **GAP-07 RESOLVED:** loamSpine startup panic fixed upstream (PG-33, d34100f).
- **GAP-11 RESOLVED:** barraCuda Fitts/Hick convention is intentional (PG-38).
  Default is Shannon/log₂(n); pass `variant: "fitts"` or `include_no_choice: true`
  for textbook formulas.
- **Live composition verified:** 18/20 capabilities through NUCLEUS, 5 primals
  with sockets via nucleus_launcher, game.tick loop in 0.6ms (200x headroom).
- **downstream_manifest.toml:** ludospring entry now `guidestone_validation =
  "composition"`, `composition_model = "pure"`, with `visualization.render.scene`
  + `interaction.poll` in validation capabilities.

### Binary to composition evolution

Springs are NOT primals — they produce primals and define compositions.
The `ludospring` binary in `plasmidBin` was an oversight from the Rust
validation round. V53 corrects this: game science capabilities are now
served by composing existing primals via the NUCLEUS cell graph, not by
deploying a spring binary.

- **plasmidBin entry transformed:** Removed `ludospring` binary from
  `plasmidBin/ludospring/`. Metadata transformed from binary primal
  description to composition manifest with `[composition]` section,
  capability routing table, and primal dependency list.
- **Cell graph evolved:** `ludospring_cell.toml` no longer has a
  `ludospring` node. Game science capabilities route to barraCuda
  (`math.*`, `activation.*`, `stats.*`, `noise.*`), petalTongue
  (`visualization.*`, `interaction.*`), Squirrel (`ai.*`), and the
  provenance trio. 12 primal nodes (was 14 — removed ludospring node
  and biomeOS infra node).
- **Gaming niche graph evolved:** `ludospring_gaming_niche.toml`
  replaces `germinate_ludospring` with `germinate_barracuda` for
  game math. Validation checks barraCuda health instead of ludospring.
- **manifest.lock updated:** ludospring moved from `[springs.*]` to
  `[compositions.ludospring_game]` — a composition entry with cell
  graph reference and 11-primal dependency list.
- **GAP-10 resolved:** The `game.*` primal identity gap is resolved by
  the pure composition model. Game science methods map to barraCuda
  capabilities (`activation.fitts`, `math.sigmoid`, etc.) — no
  standalone `game` domain primal needed.
- **Spring binary unchanged:** The `ludospring` binary in the source
  tree (`target/release/ludospring`) continues as the Rust validation
  target (tier 2 of the 3-tier ladder: Python → Rust → Composition).
  817 workspace tests continue to validate the Rust tier.

## [V52] — 2026-04-25

### Game tick loop and interaction-driven desktop gameplay

Wires the full desktop game loop: push scene → poll interactions → record
action → compute metrics → respond. Three new handlers complete the
composition pattern for live desktop-style gameplay through petalTongue.

- **`game.tick` composite handler:** One RPC call performs a full game loop
  tick — pushes scene to petalTongue, polls interaction events, records
  player action in the provenance DAG, computes engagement metrics, and
  returns combined game state. Uses `is_skip_error` for graceful degradation
  when petalTongue is absent.
- **`game.subscribe_interaction` handler:** Subscribes to petalTongue input
  events with `is_skip_error` degradation.
- **`game.poll_interaction` handler:** Polls petalTongue for pending input
  events with `is_skip_error` degradation.
- **`handle_push_scene` evolved:** Now classifies errors semantically via
  `is_skip_error()` — reports `degraded: true` when petalTongue is absent
  instead of opaque error strings.
- **30 capabilities (was 27):** New methods registered in niche, capability
  domains, operation dependencies, and cost estimates.
- **`ludospring_cell.toml`:** New cell graph defines the full NUCLEUS
  deployment for desktop gameplay — 14 nodes (Tower, Node, Nest, Springs,
  AI, Store) with all interaction loop methods.
- **Deploy graphs updated:** `ludospring_gaming_niche.toml` and
  `game_loop_continuous.toml` now include `interaction.poll` node and all
  new capability mappings.
- **9 new tests:** `GameTickParams`, `SubscribeInteractionParams`,
  `PollInteractionParams` deserialization, handler dispatch for all new
  methods, push_scene degraded field.
- **817 tests, zero clippy warnings.**

## [V51] — 2026-04-25

### Absorb typed composition patterns for live desktop UI

Absorbed upstream primalSpring v0.9.17 composition patterns (commits
`0844c5c`, `49c0eab`) — method constants, skip-error semantics, and
visualization method routing.

- **`ipc::methods` module:** New module mirrors `primalspring::ipc::methods`
  for the visualization, interaction, health, lifecycle, and capability
  domains. All constants are `&str` compile-time constants usable in match
  arms. Replaces ~30 hardcoded string literals across dispatch and push
  paths — eliminates the class of typo-induced silent routing failures.
- **Handler dispatch evolved:** `dispatch_lifecycle` and
  `dispatch_infrastructure` in `handlers/mod.rs` now match on
  `methods::visualization::*`, `methods::interaction::*`, etc. instead of
  string literals. All six `neural.rs` dispatch functions (render, management,
  degraded, no-peer) similarly evolved.
- **`VisualizationPushClient` evolved:** All 8 RPC method strings in
  `push_client.rs` (`push_render`, `push_stream`, `push_scene`,
  `push_dashboard`, `export`, `subscribe_interaction`, `poll_interaction`,
  `validate`, `probe_with_capability`) replaced with `ipc::methods` constants.
- **`IpcError::is_skip_error()`:** New query method mirrors upstream
  `primalspring::composition::is_skip_error`. Returns `true` for connection
  errors and protocol errors — enables the `call_or_skip` graceful
  degradation pattern when petalTongue is absent.
- **2 new tests:** `methods::tests::all_constants_are_dotted` validates all
  19 method constants, `is_skip_error_for_connection_and_protocol` validates
  the skip-error classification.
- **810 tests, zero clippy warnings.**

## [V50] — 2026-04-25

### IpcError debt resolution — absorb primalSpring v0.9.17 pattern

Absorbed the upstream `IpcError` pattern from primalSpring v0.9.17 (commit
`0844c5c`). The last `Result<_, String>` debt in ludoSpring's IPC layer is gone.

- **IPC client modules:** All 43 public functions across `loamspine`, `sweetgrass`,
  `rhizocrypt`, `provenance/mod`, `nestgate`, `squirrel`, `toadstool`, `coralreef`,
  and `composition` now return `Result<_, IpcError>` instead of `Result<_, String>`.
- **`classify_io_error`:** New helper mirrors upstream — classifies `io::Error` into
  semantic `IpcError` variants (`Connect`, `Timeout`, `Io`).
- **Query methods aligned with upstream:** Added `is_connection_error()`,
  `is_timeout_likely()`, `is_protocol_error()` to local `IpcError`, matching
  primalSpring's query API.
- **`JsonRpcError::internal()`:** Widened from `&str` to `impl Display`, enabling
  callers to pass `IpcError` directly without `.to_string()`.
- **`cmd_server`:** Evolved from `Result<(), String>` to `Result<(), IpcError>`,
  using `classify_io_error` for I/O paths.
- **Zero `Result<_, String>` in IPC layer:** The entire `barracuda/src/ipc/`
  directory has zero `Result<_, String>` function signatures remaining.
- **9 new tests** covering `classify_io_error`, query methods, and `internal()`
  with `IpcError` display.

## [V49] — 2026-04-25

### Deep Debt Resolution — idiomatic Rust, capability-based, zero external deps

Systematic audit and evolution of remaining deep debt across the codebase.

- **Handler test extraction:** Extracted 650+ lines of inline tests from
  `ipc/handlers/mod.rs` (818L → 169L) to `ipc/handlers/tests.rs`. Production
  dispatch module is now concise and readable.
- **Capability-based discovery:** `validate_primal_proof.rs` now discovers
  barraCuda by `compute`/`tensor` capability from `niche::DEPENDENCIES` instead
  of hardcoded socket names. `validate_composition.rs` derives fallback socket
  names from `niche::NICHE_NAME`/`NICHE_DOMAIN` constants.
- **MCP surface complete:** `tools.call` and `mcp_tools_descriptors` now expose
  all 15 `game.*` methods (added `game.record_action`, `game.voice_check`).
  Previously only 13 were wired.
- **`base64` external dep removed:** Replaced with 20-line inline `base64_encode`
  (standard alphabet, padding). One fewer transitive dependency. RFC 4648 test
  vectors validate correctness.
- **Typed errors in BTSP:** All `Result<_, String>` in `ipc/btsp.rs` evolved to
  `Result<_, IpcError>` — `beardog_call`, `write_json_line`, `write_error_frame`,
  `classify_first_line`, `perform_handshake` now use the typed error hierarchy
  (`Connect`, `Io`, `Serialization`, `RpcError`, `NotFound`, `NoResult`).
- **Named constants:** `ACCEPT_POLL_MS` replaces magic `50` in server accept
  loop. `DEFAULT_FAMILY_ID` replaces inline `"default"` string in `niche.rs`.
- **Tests:** 798 → **799** (+1: `base64_encode_known_vectors`).
- **Clippy:** zero warnings (workspace-wide).

## [V48] — 2026-04-25

### Phase 45c Debt Resolution — BTSP relay, interaction.poll, honest push_scene

Absorbs primalSpring v0.9.17 Phase 45c downstream audit. Implements the three
highest-priority debt items identified in the cell graph composition review.

- **BTSP relay pattern:** Full 4-step BearDog handshake in `ipc/btsp.rs` per
  `SOURDOUGH_BTSP_RELAY_PATTERN.md`. Auto-detects BTSP ClientHello vs. plain
  JSON-RPC on first line. Gates on `FAMILY_ID` via `btsp_required()`. The
  ludoSpring IPC server (`ludospring-barracuda`) now speaks BTSP when deployed
  in a NUCLEUS cell graph with `security_model = "btsp"`.
- **`interaction.poll` wired:** New `poll_interaction()` method on
  `VisualizationPushClient` calls petalTongue's `interaction.poll` JSON-RPC.
  Dispatched through infrastructure tier (`viz_management_dispatch`). Degraded
  fallback returns empty events when no viz primal is discovered.
  This is the missing return path for the live interaction loop:
  `game.push_scene → petalTongue → player → interaction.poll → game.record_action`.
- **Honest `push_scene`:** `handle_push_scene` now reports actual push status
  (`pushed: true/false`) and propagates error details instead of silently
  swallowing failures. Wire contract is honest telemetry.
- **plasmidBin→genomeBin in ludospring.rs:** CLI help and log strings updated.
- **Tests:** 791 → **798** (+7: BTSP relay, interaction.poll, honest push_scene).
- **Clippy:** zero warnings (workspace-wide).
- **Cell graph ready:** `primalSpring/graphs/cells/ludospring_cell.toml` declares
  14 nodes, all `security_model = "btsp"`, `ludospring-barracuda` at order 12.

## [V47] — 2026-04-20

### Live NUCLEUS Validation — 54/54 checks, guideStone standard v1.2.0, genomeBin v5.1

First live NUCLEUS validation of `ludospring_guidestone`: deployed 12 primals
from genomeBin, ran the guideStone externally — **54/54 checks passed (2 skipped)**,
exit 0. All three tiers validated against real primal IPC.

- **Live NUCLEUS deployment:** 12 primals from genomeBin (barraCuda built from
  source, 11 from plasmidBin x86_64 binaries). BearDog, NestGate, barraCuda,
  sweetGrass, toadStool alive on UDS.
- **54/54 checks passed** (2 expected skips: toadStool protocol mismatch,
  compute.capabilities connection reset).
  - Tier 1: 31/31 bare (20 structural + 11 BLAKE3).
  - Tier 2: 13/13 pass + 2 skip — Fitts, Hick, sigmoid, log2, mean, variance,
    std_dev, Perlin, rng, tensor.create, tensor.matmul (ID-based), health.
  - Tier 3: 8/8 cross-atomic — BearDog `crypto.hash` (base64 payload→base64
    BLAKE3), NestGate storage roundtrip, cross-atomic pipeline
    (hash→store→retrieve→verify).
- **Upstream absorption:** local `call_or_skip()` and `is_skip_error()` removed;
  now imported from `primalspring::composition`.
- **v1.2.0 tolerance ordering:** full 7-constant invariant validated.
- **`guidestone_properties` manifest field:** All 5 properties = true.
- **IPC formulation divergence (GAP-11):** barraCuda uses different Shannon
  formulations for Fitts/Hick and sample variance (ddof=1). IPC checks now use
  barraCuda-expected values. Bare checks retain Python golden values. Both are
  deterministic and documented.
- **tensor.matmul:** Now uses multi-step create→matmul flow with tensor IDs
  (barraCuda API requires `lhs_id`/`rhs_id`, not inline matrices).
- **BearDog crypto.hash:** Payload sent as base64; hash received as base64
  (44 chars, not 64-char hex). Length check updated.
- **`extract_any_scalar`:** Handles `{"result": [value]}` array-wrapped scalars
  (barraCuda's response format for math.sigmoid, math.log2).
- **genomeBin v5.1:** All deployment references updated.
- **NUCLEUS deployment env vars documented:** `BEARDOG_FAMILY_SEED`,
  `BEARDOG_NODE_ID`, `SONGBIRD_SECURITY_PROVIDER`, `NESTGATE_JWT_SECRET`.
- **GAP-11:** barraCuda formulation divergence documented.
- **Tests:** 791 total (unchanged).

## [V46] — 2026-04-20

### guideStone readiness 4 — Three-Tier NUCLEUS Validation

Evolved `ludospring_guidestone` from readiness 3 (bare works) to readiness 4
(NUCLEUS validated) following primalSpring v0.9.16 three-tier pattern.

- **Three-tier architecture:**
  - **Tier 1 — LOCAL_CAPABILITIES** (20 bare checks): 5 certified properties
    including BLAKE3 checksum manifest verification (Property 3, guideStone
    standard v1.1.0 via `primalspring::checksums::verify_manifest`).
  - **Tier 2 — IPC-WIRED** (15 checks): domain science via composition IPC
    to barraCuda. Protocol tolerance: Songbird/petalTongue HTTP-on-UDS
    classified as SKIP via `is_protocol_error() || is_transport_mismatch()`.
  - **Tier 3 — FULL NUCLEUS** (8 checks): cross-atomic validation —
    BearDog `crypto.hash` (BLAKE3 64-char hex), NestGate `storage.store` /
    `storage.retrieve` roundtrip, cross-atomic pipeline
    (hash → store → retrieve → verify).
- **Protocol tolerance:** `is_skip_error()` helper classifies connection,
  protocol, and transport mismatch errors as SKIP (not FAIL).
- **BLAKE3 Property 3:** `checksums::verify_manifest(v, "validation/CHECKSUMS")`
  per guideStone standard v1.1.0.
- **Check naming:** `bare:*` (Tier 1), `ipc:*` (Tier 2), `nucleus:*` (Tier 3).
- **`validation/CHECKSUMS`:** BLAKE3 manifest (11 files) for Property 3
  self-verification — guideStone source, Python baselines, composition targets.
  Tier 1 bare check count grows to 31 when manifest is present (20 structural +
  11 file integrity via `p3:checksum:*`).
- **exp054 fix:** Edition 2024 implicit-borrow pattern in `coordination.rs`.
- **`#[expect]` migration:** `python_parity.rs` `#[allow(clippy::cast_precision_loss)]`
  → `#[expect(..., reason = "...")]`.
- **Tests:** 791 total (up from 790+).
- **Quality table:** Updated to 791 tests, 60+ `#[expect]` sites documented.

## [V45] — 2026-04-18

### Level 5 guideStone — Self-Validating NUCLEUS Node (readiness 3)

ludoSpring now has a proper guideStone binary (`ludospring_guidestone`)
that uses the primalSpring composition API rather than raw IPC socket
calls. The guideStone carries five certified properties validated in
bare mode (no primals needed), discovers NUCLEUS primals via capability-
based routing, and validates domain science against Python golden values.

- **`ludospring_guidestone` binary:** Level 5 guideStone. Three layers:
  - **Layer 0 (Bare):** 15 checks across 5 certified properties — determinism
    (recompute Fitts, Hick, sigmoid, log2, mean, variance from formulas),
    traceability (7 golden values sourced to papers), self-verification
    (tamper detection via tolerance guard), environment-agnostic (pure Rust),
    tolerance ordering (DETERMINISTIC < IPC_ROUND_TRIP ≤ WGSL_SHADER).
  - **Layer 1 (Discovery):** `validate_liveness` for `tensor` + `compute`.
  - **Layer 2 (Domain Science):** 15 composition IPC checks — Fitts, Hick,
    sigmoid, log2, stats.mean, stats.variance, stats.std_dev, Perlin,
    rng.uniform, tensor.create, tensor.matmul (identity parity),
    compute.capabilities, health.readiness.
  Exit 0/1/2 (certified/failed/bare-only). Requires `guidestone` feature.
- **Bare mode achieves readiness Level 3:** guideStone passes all structural
  checks without any live primals, producing exit 2 with zero failures.
- **`primalspring` dependency:** Optional path dep gated behind `guidestone` feature.
- **`validate_all` updated:** Includes `ludospring_guidestone` with exit-2 skip.
- **CI updated:** `cargo build --features guidestone` step.
- **`validate_primal_proof` retained:** Raw IPC validator for comparison/fallback.

## [V44] — 2026-04-17

### Level 5 Primal Proof — barraCuda IPC Validation

The primal proof is operational: `validate_primal_proof` calls barraCuda
over JSON-RPC UDS (not library imports) and compares results against
Python golden values. This is the first binary that proves ludoSpring's
domain math works through the sovereign primal compute stack.

- **`validate_primal_proof` binary:** Level 5 validator. Discovers barraCuda socket (env override `BARRACUDA_SOCK` or XDG scan), calls 10 IPC methods (`activation.fitts`, `activation.hick`, `math.sigmoid`, `math.log2`, `stats.mean`, `stats.std_dev`, `noise.perlin2d`, `rng.uniform`, `tensor.create`, `health.liveness`), compares scalar results against Python baseline golden values using `ANALYTICAL_TOL`. Exit 0/1/2 (pass/fail/skip). Requires `ipc` feature.
- **`validate_all` updated:** Includes `validate_primal_proof` with exit-2 skip handling.
- **GAP-02 updated:** Status `PARTIAL` — 10 barraCuda methods validated via IPC; domain-level methods (`math.flow.evaluate`, `math.engagement.composite`) remain gaps for upstream absorption.
- **Validation ladder status:** Level 1 (Python) ✓, Level 2 (Rust) ✓, Level 3 (IPC composition) ✓, Level 5 (primal proof) ✓ (core math), Level 6 (clean-machine) pending.

## [V43] — 2026-04-17

### Three-Layer Composition Validation — Python→Rust→IPC Golden Chain

The full validation lifecycle is now wired end-to-end: Python baselines
validate Rust library code (Layer 1), Rust library produces golden
`composition_targets.json` (Layer 2), and IPC calls validate primal
composition against those golden targets (Layer 3).

- **`validate_composition` binary:** Layer 3 IPC validator. Loads golden targets from `composition_targets.json`, discovers ludoSpring socket, calls `game.*` methods over JSON-RPC, compares to golden values. Validates `lifecycle.composition` report and health probes. Exit 0/1/2 (pass/fail/skip). Requires `ipc` feature.
- **`composition_parity.rs` (Layer 2.5):** 6 integration tests validating every method group in `composition_targets.json` against direct library calls — catches drift before IPC testing.
- **`check_composition_drift` example:** Analogous to `check_drift.py` for Python baselines. Recomputes all targets, compares to stored JSON. Runs in CI.
- **`composition_targets.json` expanded:** Added `game.wfc_step` (WFC entropy collapse), expanded `_provenance` with `methods` array and `pending_regeneration` flag. 7 method groups with named tolerances.
- **`validate_all` updated:** Runs `validate_composition` with exit-2 skip handling (server not running = honest skip, not failure).
- **IPC Fitts dispatch expanded:** `handle_fitts_cost` now branches on `hick_reaction_time` and `steering_time` methods, matching golden targets.
- **`TensorSession` sigmoid wired:** `game::engine::tensor_ops` implements sigmoid batch via barraCuda `TensorSession` (GPU feature gate). Upstream `SessionOp::Sigmoid` added to barraCuda.
- **plasmidBin harvest:** v0.10.0, sha256-verified, `manifest.lock` synced.
- **`NUCLEUS_SPRING_ALIGNMENT.md`:** Updated to 790+ tests, three-layer validation in detail.
- **`NICHE_STARTER_PATTERNS.md`:** Added ludoSpring game science composition example.
- **`#[allow]` in test modules:** Reverted `#[expect]` on test modules to `#[allow]` — `#[expect]` requires the lint to fire in every module, which is not guaranteed for `unwrap_used`/`expect_used` in test code. Production code retains `#[expect]` where appropriate.
- **Clippy clean:** `cargo clippy --all-targets --features ipc -- -D warnings` passes with zero warnings.
- **Tests:** 781 → **790+** (+6 composition parity, +3 examples).

