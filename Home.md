# bevy_jeod wiki

Documentation that lives outside the source tree. Per-release audits,
roadmaps, and reference docs go here so the repo stays focused on code.

## Pre-release audit (April 2026)

Anchored at commit [`587e2e7`](https://github.com/simnaut/bevy_jeod/commit/587e2e7ee9a58ea49e14d223701032a19c8ac8d1) — every claim verifiable against that tree.

- **[JEOD-Capability-Matrix](./JEOD-Capability-Matrix)** — master cross-reference of every JEOD v5.4 capability against its bevy_jeod counterpart. 230 rows covering 38 JEOD models, 70 verification SIMs (with per-RUN expansion), 17 data files, 4 mission benchmarks. Every `tier3_*` test is listed in the row it covers.
- **[JEOD-Sim-Coverage](./JEOD-Sim-Coverage)** — per-SIM, per-RUN coverage map for all 70 JEOD production SIMs. Each "covered" claim verified by reading both the JEOD `input.py` config and the bevy_jeod tier3 test source. Distinguishes JEOD-CSV cross-validation from analytical-only coverage.
- **[Audit-Findings](./Audit-Findings)** — prioritized gap list derived from the matrix. 49 gaps triaged into release-blockers (10), doc/discoverability (4), and accepted-divergence (35) buckets.

## Reference docs in the repo

These stay in `docs/` because they are tightly coupled to source:

- [JEOD_invariants.md](https://github.com/simnaut/bevy_jeod/blob/main/docs/JEOD_invariants.md) — 68 runtime invariants tagged in source as `// JEOD_INV: XX.YY`
- [type_system.md](https://github.com/simnaut/bevy_jeod/blob/main/docs/type_system.md) — phantom-tag pattern primer
- [STRATEGY.md](https://github.com/simnaut/bevy_jeod/blob/main/STRATEGY.md) — architecture and phase history
- [numerical_differences.md](https://github.com/simnaut/bevy_jeod/blob/main/docs/numerical_differences.md) — known divergences from JEOD
- [earth_lighting_validation.md](https://github.com/simnaut/bevy_jeod/blob/main/docs/earth_lighting_validation.md) — shadow-geometry validation
- [tier3_regeneration.md](https://github.com/simnaut/bevy_jeod/blob/main/docs/tier3_regeneration.md) — Tier 3 reference data regeneration via Docker
