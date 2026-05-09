# astrodyn wiki

Project documentation. Most docs live here; the only doc that stays in
the repo is [JEOD_invariants.md](https://github.com/simnaut/astrodyn/blob/main/docs/JEOD_invariants.md)
(tagged in source as `// JEOD_INV: XX.YY`, so it has to live next to the code).

## Pre-release audit

Originally anchored at commit
[`587e2e7`](https://github.com/simnaut/astrodyn/commit/587e2e7ee9a58ea49e14d223701032a19c8ac8d1)
(April 2026). Re-anchored at [`0f9213e`](https://github.com/simnaut/astrodyn/commit/0f9213e)
(May 2026) after the workspace rebrand to `astrodyn` (#387), the
`AstrodynPlugin`/`AstrodynSet` rename (#392), and 90+ follow-up PRs
that landed Section-B audit findings, frame-tree refactors,
mass-tree attach/detach lifecycle, the body-action queue, end-to-end
typed phantoms (`<P: Planet>`, `<V: Vehicle>`), and the runner ↔ Bevy
parity bridge (#389).

- **[JEOD-Capability-Matrix](./JEOD-Capability-Matrix)** — master cross-reference of every JEOD v5.4 capability against its `astrodyn` counterpart. Rows cover the full set of JEOD models, verification SIMs (with per-RUN expansion), data files, and mission benchmarks. Every `tier3_*` test is listed in the row it covers.
- **[JEOD-Sim-Coverage](./JEOD-Sim-Coverage)** — per-SIM, per-RUN coverage map for the full set of JEOD production SIMs. Each "covered" claim verified by reading both the JEOD `input.py` config and the corresponding `astrodyn_verif_jeod` tier3 test source. Distinguishes JEOD-CSV cross-validation from analytical-only coverage.
- **[Audit-Findings](./Audit-Findings)** — prioritized gap list derived from the matrix, triaged into release-blockers, doc/discoverability, and accepted-divergence buckets. Many findings have closed since the original 587e2e7 anchor (Section-B typed-phantom work in #304/#306, joint-kinematics in #301, body-action lifecycle in #199, contact mechanics, audit §2.4 and §2.6 in #361/#362/#379, …); see the page itself for the current state.

## Architecture and contributor docs

- **[Strategy](./Strategy)** — architecture, three-layer structure (`astrodyn_*` physics, `astrodyn` gateway, `astrodyn_bevy` ECS adapter), and phase history (Phases 1–8 + Type-System refactor).
- **[Type-System](./Type-System)** — phantom-tag pattern primer; how to read compile-time physics errors, add a new frame/scale/quantity, escape hatches.
- **[Dependency-Graph](./Dependency-Graph)** — workspace dep graph (Mermaid + textual edge listing); production-path slice that published consumers see.
- **[Integration-Groups](./Integration-Groups)** — how JEOD's `JeodIntegrationGroup` maps onto Bevy's `FixedUpdate` schedule; multi-stage integrators, multi-body sims, and the escape hatch for separate groups.
- **[Frame-Tree-ECS-Native](./Frame-Tree-ECS-Native)** — frame-tree refactor design + landed-PR record (#198/#206/#263/#280/#299/#308/#312/#314/#319/#350/#357/#358/#363/#381). Useful as the historical execution log; the runtime model is summarized in Strategy.
- **[Tier3-Regeneration](./Tier3-Regeneration)** — regenerating Tier 3 reference CSVs in Docker.
- **[Numerical-Differences](./Numerical-Differences)** — catalogued irreducible differences between astrodyn and JEOD outputs, with rationale.
- **[Earth-Lighting-Validation](./Earth-Lighting-Validation)** — shadow-geometry validation notes for the earth_lighting model.
- **[Variable-Server](./Variable-Server)** — design-only spec for a future Bevy-native variable server (`bevy_var_server`). Not implemented; preserved as the contract a future implementation should hold itself to.

## In-repo reference

- [JEOD_invariants.md](https://github.com/simnaut/astrodyn/blob/main/docs/JEOD_invariants.md) — 68-row catalog of JEOD runtime invariants, tagged in source as `// JEOD_INV: XX.YY`. Stays in the repo because the catalog and the source tags are consistency-checked together.
