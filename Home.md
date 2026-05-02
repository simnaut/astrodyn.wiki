# bevy_jeod wiki

Project documentation. Most docs live here; the only doc that stays in
the repo is [JEOD_invariants.md](https://github.com/simnaut/bevy_jeod/blob/main/docs/JEOD_invariants.md)
(tagged in source as `// JEOD_INV: XX.YY`, so it has to live next to the code).

## Pre-release audit (April 2026)

Anchored at commit [`587e2e7`](https://github.com/simnaut/bevy_jeod/commit/587e2e7ee9a58ea49e14d223701032a19c8ac8d1) — every claim verifiable against that tree.

- **[JEOD-Capability-Matrix](./JEOD-Capability-Matrix)** — master cross-reference of every JEOD v5.4 capability against its bevy_jeod counterpart. 230 rows covering 38 JEOD models, 70 verification SIMs (with per-RUN expansion), 17 data files, 4 mission benchmarks. Every `tier3_*` test is listed in the row it covers.
- **[JEOD-Sim-Coverage](./JEOD-Sim-Coverage)** — per-SIM, per-RUN coverage map for all 70 JEOD production SIMs. Each "covered" claim verified by reading both the JEOD `input.py` config and the bevy_jeod tier3 test source. Distinguishes JEOD-CSV cross-validation from analytical-only coverage.
- **[Audit-Findings](./Audit-Findings)** — prioritized gap list derived from the matrix. 48 gaps triaged into release-blockers (10), doc/discoverability (4), and accepted-divergence (37) buckets.

## Architecture and contributor docs

- **[Strategy](./Strategy)** — architecture, three-layer structure (jeod_*, jeod_sim, bevy_jeod), and phase history (Phases 1–8).
- **[Type-System](./Type-System)** — phantom-tag pattern primer; how to read compile-time physics errors, add a new frame/scale/quantity, escape hatches.
- **[Integration-Groups](./Integration-Groups)** — how JEOD's `JeodIntegrationGroup` maps onto Bevy's `FixedUpdate` schedule; multi-stage integrators, multi-body sims, and the escape hatch for separate groups.
- **[Tier3-Regeneration](./Tier3-Regeneration)** — regenerating Tier 3 reference CSVs in Docker.
- **[Numerical-Differences](./Numerical-Differences)** — catalogued irreducible differences between bevy_jeod and JEOD outputs, with rationale.
- **[Earth-Lighting-Validation](./Earth-Lighting-Validation)** — shadow-geometry validation notes for the earth_lighting model.

## In-repo reference

- [JEOD_invariants.md](https://github.com/simnaut/bevy_jeod/blob/main/docs/JEOD_invariants.md) — 68-row catalog of JEOD runtime invariants, tagged in source as `// JEOD_INV: XX.YY`. Stays in the repo because the catalog and the source tags are consistency-checked together.
