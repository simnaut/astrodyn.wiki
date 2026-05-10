# JEOD ↔ astrodyn Capability Matrix

> **Audit anchor**: this matrix reflects the astrodyn tree at commit
> [`7619f2f`](https://github.com/simnaut/astrodyn/commit/7619f2f)
> (`[#396] Type KinematicNodeState.trans via mass-tree wildcard phantom`,
> 2026-05-10) versus JEOD v5.4. Each row's claim ("port exists at path X",
> "tested by tier3_Y") is verifiable against that specific tree. When the
> tree advances, regenerate or annotate; do not silently update. After
> the workspace rebrand (#387) the `astrodyn` orchestration crate moved
> to the workspace root (`src/...`), and `tier3_*`/`bevy_parity_*` tests
> live in `crates/astrodyn_verif_jeod/tests/` and
> `crates/astrodyn_verif_parity/tests/` respectively.

Master cross-reference of every JEOD v5.4 capability against its astrodyn
counterpart. Built per JEOD model + per algorithm so sub-feature gaps are
visible (e.g. "gravity is covered, but solid-body tides has only static
verification, no Tier 3 trajectory cross-validation").

This matrix is the consolidated view of three existing per-axis artifacts:

- [JEOD_invariants.md](https://github.com/simnaut/astrodyn/blob/main/docs/JEOD_invariants.md) — catalog of JEOD runtime invariants (287 rows across 19 sections at `7619f2f`)
- [JEOD-Sim-Coverage](./JEOD-Sim-Coverage) — 70 production sims mapped to Tier 3 tests at per-RUN granularity
- [Strategy](./Strategy) — phase history and architectural choices

It expands those into a per-capability surface that includes algorithm
sub-rows, data files, mission benchmarks, and JEOD's `verif/SIM_dyncomp`
RUNs at per-RUN granularity. Companion gap-list lives at
[Audit-Findings](./Audit-Findings).

## Conventions

**Status terms** (aligned with [JEOD-Sim-Coverage](./JEOD-Sim-Coverage)):

- **covered** — capability is ported AND exercised by ≥1 Tier 3 test that
  cross-validates against the corresponding JEOD reference
- **partial** — code is ported but with at least one of: (a) sub-feature
  missing, (b) no direct Tier 3 cross-validation, (c) tolerance widened
  beyond JEOD's, (d) Phase-5-deferred invariants apply
- **derived** — exercised transitively through a sim that includes this
  capability as a component (e.g. time scales tested by every trajectory)
- **not covered** — no implementation; this is a gap to triage
- **n/a** — deliberately out of scope; rationale identifies the Rust/Bevy
  equivalent and how it covers the original JEOD capability

**Row IDs**: `DOM.NN` where DOM ∈ {DYN, ENV, INT, UTL, EXP, VRF, DAT, BCH}.

**Tier 3 references**: function names (e.g. `tier3_simulation_run3a_sh4x4`),
not file names. After the #387 redistribution there are ~378 distinct test
functions: 196 `tier3_*` in `crates/astrodyn_verif_jeod/tests/` plus 182
runner ↔ Bevy parity siblings in `crates/astrodyn_verif_parity/tests/`
(141 prefixed `tier3_bevy_*`, 41 prefixed `bevy_parity_*` for the
infrastructure / lifecycle invariants introduced by #389). The 9 wrappers
added in [#414](https://github.com/simnaut/astrodyn/pull/414) and the
deferred parity migrations in [#406](https://github.com/simnaut/astrodyn/pull/406)
/ [#415](https://github.com/simnaut/astrodyn/pull/415) account for most
of the parity-side growth since the previous anchor.

---

## Section DYN — Dynamics

| ID | Capability | JEOD location | astrodyn location | Status | Verification | Notes |
|----|-----------|---------------|---------------------|--------|--------------|-------|
| DYN.01 | Rigid body container (DynBody) — three-frame model (structure / composite_body / core_body) | `models/dynamics/dyn_body/` (DynBody, 1200-line god class) | decomposed across `src/components.rs` (Components: TranslationalState, RotationalState, MassProperties, GravityAcceleration, GravityControls, TotalForce, FrameDerivatives) | partial | `tier3_dyncomp_*` (7 invariance tests), `tier3_simulation_run*` (RUN_2..10 series) | Three-frame model is partially modeled; structure/core_body separation is Phase-5 deferred. JEOD_INV: DB.04, DB.12 deferred. |
| DYN.02 | 3-DOF translational dynamics gating | `dyn_body` (`three_dof` flag) | `src/vehicle_config.rs`, `vehicle_builder.rs` (`three_dof_point_mass()`) | covered | `tier3_dyncomp_point_mass_3dof_conservation` | Type-state builder enforces flag at compile time. JEOD_INV: DB.05 enforced. |
| DYN.03 | 6-DOF translational + rotational dynamics | `dyn_body` (full state) | `crates/astrodyn_dynamics/src/state.rs`, `rotational.rs`, `forces.rs` | covered | `tier3_bevy_full_stack_sixdof`, `tier3_bevy_point_mass_sixdof`, `tier3_dyncomp_6dof_rigid_body_invariance`, `tier3_dyncomp_attitude_stability_major_axis` | Quaternion-normalized after every step (DB.09). |
| DYN.04 | Force collection (structural-frame → inertial rotation) | `dyn_body::collect_forces` | `src/systems.rs::force_collection_system` | covered | `tier3_dyncomp_external_force_impulse_response`, `tier3_force_and_torque_decoupled`, `tier3_force_constant_acceleration`, `tier3_force_symmetric_impulse_returns_to_rest` | JEOD_INV: DB.28 enforced. |
| DYN.05 | Torque collection (structural-frame → body-frame rotation) | `dyn_body::collect_torques` | `src/systems.rs::force_collection_system` | covered | `tier3_bevy_external_torque_per_body`, `tier3_dyncomp_external_torque_impulse_response`, `tier3_torque_constant_angular_acceleration` | JEOD_INV: DB.29 enforced. |
| DYN.06 | Total acceleration (gravity + non-gravitational forces) | `dyn_body::propagate` | `crates/astrodyn_dynamics/src/forces.rs::compose_total_force` | covered | `tier3_dyncomp_drag_point_mass_monotonic_decay` | F = inverse_mass × force; JEOD_INV: DB.18 enforced. |
| DYN.07 | Frame-attached body (integrated_frame is parent's structure) | `dyn_body::integrate_frame_state` | `crates/astrodyn_runner/src/simulation.rs` (`attach_to_frame`, `attach_to_frame_aligned`, `attach_to_frame_named_point`), `crates/astrodyn_dynamics/src/mass_body.rs` chain wrenches | covered | `tier3_sim_ref_attach_matrix`, `tier3_sim_ref_attach_pt2pt`, `tier3_sim_dyncomp_run_attach_to_ref_frame`, `bevy_parity_frame_attach_gravity_sees_propagated_state`, `bevy_parity_frame_attach_non_root_integ_source_lowers_to_integ_frame` | JEOD_INV: DB.13–DB.17, DB.21 enforced via #198/#206/#324/#350. Multi-body chained-attach re-rooting + maneuver windows validated by #298/#305/#348. |
| DYN.08 | Frame switching (change integration frame mid-sim) | `dyn_body::switch_integration_frame` | `crates/astrodyn_dynamics/src/state.rs` (basic frame swap) | partial | `tier3_apollo8_frame_switch` | Apollo Earth↔Moon switch covered; arbitrary structure↔composite_body switching is Phase-5 deferred. |
| DYN.09 | DynManager — register all bodies, orchestrate force/torque collection, integration | `models/dynamics/dyn_manager/` | `src/pipeline.rs` + `src/systems.rs` (Bevy schedule) | covered | `tier3_bevy_matches_simulation_bit_identical`, `tier3_pre_step_smoke_drives_source_position_through_simcontext` | ECS scheduler replaces Trick scheduler. JEOD_INV: DM.01–DM.13 mostly enforced. |
| DYN.10 | Dynamic add/remove of body actions at runtime (lifecycle management) | `dyn_manager` (`add_action`, `remove_action`) | `crates/astrodyn_bevy/src/body_action.rs` (lifecycle events + Bevy-side adapter, #199) | covered | `bevy_parity_body_action_lifecycle`, `bevy_parity_body_action_init_mass_resets_abm4_history`, `bevy_parity_body_action_init_trans_resets_abm4_history`, `bevy_parity_body_action_startup_message_applies_exactly_once`, `tier3_bevy_parity_body_action_init_lifecycle` | SIM_removable_body_action `RUN_1` mirrored: add → remove → re-add lifecycle on Bevy, propagated against `dyncomp_run2_state.csv`. |
| DYN.11 | Mass properties — mass, CoM, inertia tensor | `models/dynamics/mass/` (Mass, MassPropertiesCalculator) | `crates/astrodyn_dynamics/src/mass.rs` (MassProperties), `mass_body.rs` | covered | `tier3_mass_inertia_tensor_symmetry`, `tier3_mass_parallel_axis_theorem` | inverse_mass / inverse_inertia precomputed. JEOD_INV: MA.01–MA.10 enforced. |
| DYN.12 | Mass tree (parent + children, attach/detach, parallel-axis composition) | `mass_body` (MassBody hierarchy) | `crates/astrodyn_dynamics/src/mass_body.rs` | partial | `tier3_apollo_mass_tree`, `tier3_mass_detach_all_children`, `tier3_mass_detach_recovers_original`, `tier3_mass_many_children_composite`, `tier3_mass_multi_level_hierarchy`, `tier3_mass_negligible_mass_child`, `tier3_mass_single_attach_composite`, `tier3_mass_symmetric_children_zero_com_shift` | Steiner's-theorem composition correct; root-delegation invariants Phase-5 deferred (MA.11–MA.20 partial/deferred). |
| DYN.13 | Body initialization from orbital elements (a, e, i, Ω, ω, M) | `models/dynamics/body_action/dyn_body_init_orbit/` | `crates/astrodyn_dynamics/src/body_init.rs` + `src/recipes/orbital_elements.rs` | covered | `tier3_bevy_orbinit_cross_consistency`, `tier3_orbinit_circular_leo`, `tier3_orbinit_docker_run0001_iss_inertial`, `tier3_orbinit_docker_run0101_sts_inertial`, `tier3_orbinit_docker_run0201_iss_pfix`, `tier3_orbinit_docker_run0301_sts_pfix`, `tier3_orbinit_eccentric`, `tier3_orbinit_equatorial`, `tier3_orbinit_highly_eccentric`, `tier3_orbinit_hyperbolic`, `tier3_orbinit_near_parabolic`, `tier3_orbinit_polar`, `tier3_orbinit_retrograde`, `tier3_simulation_orbinit_cross_consistency` | Time-periapsis convention bug fixed in Phase 5; JEOD_INV: BA.01–BA.05 enforced. |
| DYN.14 | Body initialization from LVLH frame | `body_action::dyn_body_init_lvlh_*` | `src/recipes/orbital_elements.rs` (LVLH origin spec) + `crates/astrodyn_dynamics/src/body_init.rs::init_rot_from_lvlh` (`BodyAction::InitLvlhRot`, ports #318) | covered | `tier3_simulation_run2_lvlh_rot_init_propagation`, `bevy_parity_init_lvlh_rot_lvlh_rate_frame_dispatches`, `bevy_parity_init_lvlh_rot_writes_rotational_state_in_body_frame` | Computes t=0 attitude from JEOD's YPR + LVLH-rate IC (#318/#337) and propagates 8 h vs run2 CSV; Bevy parity siblings added in #345. |
| DYN.15 | Body initialization from NED (north-east-down) | `body_action::dyn_body_init_ned_*` | `src/recipes/orbital_elements.rs` | covered | `tier3_simulation_ned_polar`, `tier3_simulation_ned_sph_inc`, `tier3_simulation_ned_sph_polar`, `tier3_bevy_ned_sph_*` | Polar-orbit longitude tolerance widened due to atan2 instability (documented). |
| DYN.16 | Body initialization from explicit translational state (Cartesian inertial / planet-fixed) | `body_action::dyn_body_init_trans_state` | `src/vehicle_builder.rs::from_trans_state()` | covered | `tier3_orbinit_docker_run0401_sts_trans_state` | |
| DYN.17 | Body attachment by aligned axes / by transformation matrix | `body_action::body_attach_aligned`, `body_attach_matrix` | `crates/astrodyn_dynamics/src/mass_body.rs::attach_*`, `crates/astrodyn_runner/src/simulation.rs::attach_to_frame_aligned` (#334) | covered | `tier3_mass_reattach_different_position`, `tier3_sim_ref_attach_matrix`, `tier3_sim_ref_attach_pt2pt`, `bevy_parity_chained_attach_event_topology`, `bevy_parity_chained_attach_reroot_intermediate_states`, `bevy_parity_chained_attach_reroot_storage` | `BodyAttachAligned` 180°-yaw mass-point alignment ported in #334. |
| DYN.18 | Reference-frame attachment (SIM_ref_attach) | `body_action::ref_frame_attach` | `crates/astrodyn_runner/src/simulation.rs::attach_to_frame*` | covered | `tier3_sim_ref_attach_matrix`, `tier3_sim_ref_attach_pt2pt`, `tier3_sim_dyncomp_run_attach_to_ref_frame` | Vehicle attached to a non-inertial planet-fixed frame; both matrix and named-point (BodyAttachAligned) paths covered (#198/#206/#334/#348/#350/#382). |
| DYN.19 | Derived state — orbital elements (osculating Keplerian from Cartesian) | `models/dynamics/derived_state/orb_elem_derived_state.cc` | `crates/astrodyn_math/src/orbital_elements.rs` + `src/derived.rs` | covered | `tier3_bevy_derived_states`, `tier3_bevy_eccentric_derived_states`, `tier3_bevy_orbelem`, `tier3_bevy_orbelem_t01`, `tier3_bevy_orbelem_t10`, `tier3_bevy_orbelem_t20`, `tier3_bevy_orbelem_t30`, `tier3_bevy_orbelem_t40`, `tier3_bevy_orbelem_t50`, `tier3_bevy_orbelem_t55`, `tier3_simulation_orbelem`, `tier3_simulation_orbelem_t01`, `tier3_simulation_orbelem_t10`, `tier3_simulation_orbelem_t20`, `tier3_simulation_orbelem_t30`, `tier3_simulation_orbelem_t40`, `tier3_simulation_orbelem_t50`, `tier3_simulation_orbelem_t55` | |
| DYN.20 | Derived state — Euler angles (3-1-3 and other YPR conventions) | `derived_state/euler_derived_state.cc` | `crates/astrodyn_math/src/euler_angles.rs` | covered | `tier3_bevy_euler`, `tier3_bevy_euler_ecc`, `tier3_bevy_euler_equ`, `tier3_simulation_euler`, `tier3_simulation_euler_ecc`, `tier3_simulation_euler_equ` | 6 JEOD test vectors pass at Tier 2. |
| DYN.21 | Derived state — NED (north-east-down) | `derived_state/ned_derived_state.cc` | `src/derived.rs` (delegates to math + planet_fixed) | covered | `tier3_bevy_ned_sph_inc`, `tier3_bevy_ned_sph_polar`, `tier3_simulation_ned_polar`, `tier3_simulation_ned_sph_inc`, `tier3_simulation_ned_sph_polar` | |
| DYN.22 | Derived state — LVLH (radial-tangential-normal) | `derived_state/lvlh_derived_state.cc` | `crates/astrodyn_math/src/lvlh.rs` + `src/derived.rs` | covered | `tier3_bevy_lvlh`, `tier3_bevy_lvlh_ecc`, `tier3_bevy_lvlh_equ`, `tier3_simulation_lvlh`, `tier3_simulation_lvlh_ecc`, `tier3_simulation_lvlh_equ` | |
| DYN.23 | Derived state — LVLH-relative (state of body B in body A's LVLH frame) | `derived_state/lvlh_relative_derived_state.cc` | `src/derived.rs` (LVLH composition) | covered | `tier3_bevy_lvlhrel_test0`, `tier3_bevy_lvlhrel_test1`, `tier3_sim_lvlh_relative_consistency`, `tier3_simulation_lvlhrel_test0`, `tier3_simulation_lvlhrel_test1` | |
| DYN.24 | Derived state — relative state (range, range-rate, relative attitude) | `derived_state/relative_derived_state.cc` | `src/derived.rs` | covered | `tier3_bevy_relative_a_rot_no_trans`, `tier3_bevy_relative_ab_rot_ab_trans`, `tier3_bevy_relative_no_rot_ab_trans`, `tier3_relative_different_inclinations`, `tier3_relative_hohmann_transfer_geometry`, `tier3_relative_round_trip_frames`, `tier3_relative_same_orbit_phase_difference`, `tier3_relative_two_coorbiting_vehicles`, `tier3_simulation_relative_a_rot_no_trans`, `tier3_simulation_relative_ab_rot_ab_trans`, `tier3_simulation_relative_no_rot_ab_trans` | |
| DYN.25 | Derived state — solar beta angle | `derived_state/solar_beta_derived_state.cc` | `crates/astrodyn_math/src/solar_beta.rs` + `src/derived.rs` | covered | `tier3_bevy_equatorial_solar_beta`, `tier3_bevy_solar_beta`, `tier3_bevy_solar_beta_equ`, `tier3_bevy_solar_beta_obliquity`, `tier3_simulation_solar_beta`, `tier3_simulation_solar_beta_equ`, `tier3_simulation_solar_beta_obliquity`, `tier3_solar_beta_bounded`, `tier3_solar_beta_equatorial_at_equinox`, `tier3_solar_beta_iss_orbit`, `tier3_solar_beta_polar_orbit`, `tier3_solar_beta_sun_in_orbital_plane`, `tier3_solar_beta_sun_perpendicular_to_plane` | |
| DYN.26 | Derived state — planetary (geodetic lat/lon/alt) | `derived_state/planetary_derived_state.cc` | `crates/astrodyn_math/src/geodetic.rs` + `src/derived.rs` | covered | `tier3_bevy_planetary_geo`, `tier3_bevy_planetary_leo_ecc`, `tier3_bevy_planetary_leo_equ`, `tier3_bevy_planetary_leo_inc`, `tier3_bevy_planetary_leo_polar`, `tier3_simulation_planetary_geo`, `tier3_simulation_planetary_leo_ecc`, `tier3_simulation_planetary_leo_equ`, `tier3_simulation_planetary_leo_inc`, `tier3_simulation_planetary_leo_polar` | WGS84 ellipsoid; polar-orbit longitude has documented numerical instability. |
| DYN.27 | Relative kinematics (rel_kin) — frame-tree-walking transforms + kinematic propagation | `models/dynamics/rel_kin/`, `dyn_body::compute_kinematic_child_state` | `crates/astrodyn_frames/src/frame_tree.rs` + `src/derived.rs` + `astrodyn::propagate_state_via_storage` | covered | `tier3_relative_*` analytical, `tier3_simulation_relative_*`, `tier3_relative_round_trip_frames`, `tier3_sim_kinematic_propagation_simple`, `bevy_parity_kinematic_propagation_simple_chain` | Kinematic-propagation kernel cross-validated against JEOD's `SIM_verif_attach_detach` reference CSVs (#294/#301/#333). SIM_RELKIN_VERIF still not directly run. |

---

## Section ENV — Environment

| ID | Capability | JEOD location | astrodyn location | Status | Verification | Notes |
|----|-----------|---------------|---------------------|--------|--------------|-------|
| ENV.01 | Time manager — master clock, time-scale registration, advance | `models/environment/time/time_manager.cc` | `crates/astrodyn_time/src/time_manager.rs`, `simulation_time.rs` | covered | `tier3_time_all_scales_24h_propagation`, `tier3_time_calendar_roundtrip_extended` | |
| ENV.02 | Time scale TAI (atomic) | `time/time_tai.cc` | `crates/astrodyn_time/src/simulation_time.rs` (TAI is the master scale) | covered | `tier3_sim_timescale`, `tier3_time_v1..v6_*` | |
| ENV.03 | Time scale UTC (with leap seconds) | `time/time_utc.cc` | `crates/astrodyn_time/src/time_utc.rs`, `leap_second.rs` | covered | `tier3_time_utc_leap_second_boundaries` | Leap_Second.dat parsed; updated to current epoch. JEOD_INV: TM.01–TM.05 enforced. |
| ENV.04 | Time scale UT1 (Earth rotation, EOP-driven) | `time/time_ut1.cc` | `crates/astrodyn_time/src/time_manager.rs` (UT1 conversion, EOP table) | covered | `tier3_time_v4_common`, `tier3_time_v5_all` | EOP table eopc04_14_IAU2000.62-now ingested. |
| ENV.05 | Time scale TT (terrestrial) | `time/time_tt.cc` | `crates/astrodyn_time/src/time_converter_tai_tt.rs` | covered | `tier3_time_tt_tdb_relationship` | TAI + 32.184s offset. |
| ENV.06 | Time scale TDB (barycentric dynamical) | `time/time_tdb.cc` | `crates/astrodyn_time/src/time_converter_tai_tdb.rs` | covered | `tier3_bevy_timescale_tdb`, `tier3_simulation_timescale_tdb`, `tier3_time_tdb_julian_date_propagation` | Series expansion (Fairhead-Bretagnon). |
| ENV.07 | Time scale GMST (Greenwich Mean Sidereal Time) | `time/time_gmst.cc` | `crates/astrodyn_time/src/time_converter_ut1_gmst.rs` | covered | `tier3_time_gmst_increases_with_ut1` | |
| ENV.08 | Time scale GPS | `time/time_gps.cc` | `crates/astrodyn_time/src/time_gps.rs` | covered | `tier3_time_gps_through_manager`, `tier3_time_gps_week_rollover` | TAI − 19s offset. |
| ENV.09 | Time scale MET (mission elapsed time) | `time/time_met.cc` | `crates/astrodyn_time/src/time_met.rs` | covered | `tier3_time_met_hold_resume` | |
| ENV.10 | Time scale DYN (dynamic / sim-internal) | `time/time_dyn.cc` | `crates/astrodyn_time/src/time_dyn.rs` | covered | `tier3_time_dyn_scale_factor` | |
| ENV.11 | Time scale UDE (user-defined extension) | `time/time_ude.cc` | `crates/astrodyn_time/src/time_ude.rs` | covered | `tier3_time_ude_custom_epoch` | |
| ENV.12 | Time reversal (negative dt propagation, all-scales) | `time/time_manager.cc::set_time_direction` | `crates/astrodyn_time/src/simulation_time.rs` | covered | `tier3_sim_time_reversal_run1/run3a/run8b`, `tier3_time_forward_reverse_all_scales` | |
| ENV.13 | Leap-second table parsing (Leap_Second.dat) | `time/data/Leap_Second.dat` | `crates/astrodyn_time/src/leap_second.rs` | covered | unit tests in `astrodyn_time` | After #387 the verbatim NASA mirror lives at `crates/astrodyn_verif_jeod/test_data/jeod_inputs/`. |
| ENV.14 | Gravity — point mass (μ/r²) | `models/environment/gravity/spherical_harmonics_calc_*.cc` (degree=0 path) | `crates/astrodyn_gravity/src/compute.rs` (point-mass branch) | covered | `tier3_simulation_run2`, `tier3_dyncomp_point_mass_*`, `tier3_orbinit_*` | |
| ENV.15 | Gravity — spherical harmonics (Gottlieb algorithm, arbitrary order/degree) | `gravity/spherical_harmonics_calc_nonspherical.cc` | `crates/astrodyn_gravity/src/spherical_harmonics_calc_nonspherical.rs`, `compute.rs` | covered | `tier3_simulation_run3a_sh4x4` (4×4), `tier3_simulation_run3b_sh8x8` (8×8), `tier3_simulation_run7a/7b/7c/7d` (with 3rd-body), `tier3_bevy_sh4x4_rnp`, Tier 2: 40 static test vectors via `astrodyn_gravity::jeod_validation::spherical_harmonics_40_test_vectors` | Order/degree configurable up to source-data limit. JEOD_INV: GV.04 enforced. |
| ENV.16 | Gravity — solid-body tides (Love numbers, Sun + Moon perturbations on Earth) | `gravity/spherical_harmonics_solid_body_tide.cc` | `crates/astrodyn_gravity/src/tides.rs` | covered | `tier3_bevy_tidal_sh4x4`, `tier3_simulation_tide_run01` | |
| ENV.17 | Gravity — relativistic 1PN corrections (Mercury perihelion shift) | `gravity/relativistic_*.cc` | `crates/astrodyn_gravity/src/relativistic.rs` | covered | `tier3_bevy_mercury_relativistic`, `tier3_bevy_relativistic_moving_source`, `tier3_mercury_jeod_advance_rate`, `tier3_mercury_perihelion_advance_rate`, `tier3_sim_relativistic_gravity_consistency`, `tier3_simulation_mercury_relativistic_effect` | |
| ENV.18 | Gravity controls (per-body enable/disable, perturbations toggle) | `gravity/gravity_controls.cc` | `crates/astrodyn_gravity/src/gravity_controls.rs`, `spherical_harmonics_gravity_controls.rs` | covered | every gravity Tier 3 test exercises controls | JEOD_INV: GC.01–GC.10 enforced. |
| ENV.19 | Gravity — third-body perturbations (differential acceleration form) | `dyn_body::collect_grav_accel` | `src/gravity.rs` (subtracts central-body accel of Earth) | covered | `tier3_dyncomp_point_mass_plus_thirdbody_conservation` | Differential form per JEOD pitfall noted in CLAUDE.md. |
| ENV.20 | Gravity — CSR (UT-Austin Center for Space Research) coefficient set | JEOD CSR data + `SIM_csr_compare` | not implemented | not covered | — | We use GGM05C/GGM02C only. |
| ENV.21 | Ephemerides — DE4xx binary format reader (DE405, DE421, DE430, DE440) | `models/environment/ephemerides/de4xx_ephem/` | not implemented (replaced by ANISE) | n/a | every trajectory test | **Equivalent**: `crates/astrodyn_ephemeris/src/ephemeris.rs` uses [ANISE](https://nyxspace.com/) which reads NAIF SPK `.bsp` files. Coverage: DE421/DE430 used in tests; ANISE is widely deployed in flight dynamics and bit-validated against SPICE. |
| ENV.22 | Ephemerides — manager (register bodies, schedule lookups) | `ephemerides/ephem_manager.cc` | `crates/astrodyn_ephemeris/src/ephemeris.rs`, `bodies.rs` | covered | every trajectory exercise; `tier3_simulation_earth_moon_clem`, `tier3_bevy_earth_moon_clem` | |
| ENV.23 | Ephemerides — propagated planet (vs ephemeris-sourced) | `ephemerides/SIM_prop_planet` | not implemented | not covered | — | Pattern where a planet is propagated under sim physics rather than read from ephemeris. Niche capability. |
| ENV.24 | Ephemerides — simple analytical ephemeris fallback | `ephemerides/simpl_ephemerides.cc` | not implemented | not covered | — | Low-fidelity fallback for sims without DE files. We require ANISE. |
| ENV.25 | Planet model — radii, flattening, μ, rotation rate, base frame | `models/environment/planet/planet.cc` | `crates/astrodyn_planet/src/planet.rs`, `presets.rs` | covered | every sim using planet constants | Earth, Moon, Mars, Sun, Jupiter, Mercury presets. |
| ENV.26 | Atmosphere — base interface | `atmosphere/base_atmos/atmosphere.cc` | `crates/astrodyn_atmosphere/src/lib.rs` (trait) | covered | derived from drag tests | |
| ENV.27 | Atmosphere — MET (Marshall Engineering Thermosphere) | `atmosphere/MET/met_atmosphere.cc` | `crates/astrodyn_atmosphere/src/met.rs` | covered | `tier3_bevy_met_atmosphere_drag_sixdof` | F10.7, Ap solar indices; 37 altitude breakpoints. SIM_MET runs 5A/5B/5C exercise solar min/mean/max. |
| ENV.28 | Atmosphere — wind velocity (corotation + thermospheric wind) | `atmosphere/MET/SIM_wind` | `crates/astrodyn_atmosphere/src/met.rs` (corotation built into MET state) | covered | `tier3_drag_corotation_wind_effect` | |
| ENV.29 | Atmosphere — exponential (scale-height fallback) | not in JEOD core; astrodyn-only | `crates/astrodyn_atmosphere/src/exponential.rs` | n/a (astrodyn addition) | `tier3_drag_constant_density_energy_loss`, analytical drag tests | **Coverage rationale**: simpler model used for analytical drag tests where MET's solar inputs add noise. Doesn't reduce JEOD parity. |
| ENV.30 | RNP J2000 — precession (IAU 1976) | `environment/RNP/RNPJ2000/rotation_j2000.cc` | `crates/astrodyn_frames/src/precession_j2000.rs` | covered | `tier3_simulation_run2p_polar_motion`, `tier3_bevy_run2p_polar_motion`, `tier3_bevy_sh4x4_rnp` | |
| ENV.31 | RNP J2000 — nutation (IAU 1980 series) | `RNPJ2000/nutation_j2000.cc` | `crates/astrodyn_frames/src/nutation_j2000.rs`, `data_nutation_j2000.rs` | covered | same as ENV.30 | 1980 IAU coefficient series. |
| ENV.32 | RNP J2000 — polar motion (xpyp_daily / xpyp_monthly) | `RNPJ2000/polar_motion_j2000.cc` + `data/xpyp_*.cc` | `crates/astrodyn_frames/src/rotation_j2000.rs` (EOP-driven polar motion) | covered | `tier3_simulation_run2p_polar_motion`, `tier3_sim_polar_motion`, `tier3_bevy_run2p_polar_motion` | |
| ENV.33 | RNP Mars — precession + nutation + rotation | `environment/RNP/RNPMars/` | `crates/astrodyn_frames/src/rotation_mars.rs` | covered | `tier3_sim_mars_rotation_dispatch`, `tier3_sim_multi_source_rotation` | |
| ENV.34 | RNP Generic (configurable per-planet) | `environment/RNP/GenericRNP/` | `crates/astrodyn_frames/src/rotation_moon.rs` (Moon-specific) | partial | `tier3_reference_run10a_libration_period` (Moon) | Moon and Mars covered; arbitrary-planet generic-RNP not fully exercised. |
| ENV.35 | Earth lighting — shadow detection (cylindrical / conical) | `environment/earth_lighting/` | `crates/astrodyn_interactions/src/earth_lighting.rs`, `shadow.rs` | covered | `tier3_bevy_earth_lighting_pipeline`, `tier3_bevy_earth_lighting_t01`, `tier3_bevy_earth_lighting_t02`, `tier3_bevy_earth_lighting_t03`, `tier3_bevy_earth_lighting_t04`, `tier3_bevy_earth_lighting_t05`, `tier3_bevy_earth_lighting_t06`, `tier3_bevy_earth_lighting_t07`, `tier3_bevy_earth_lighting_t08`, `tier3_bevy_earth_lighting_t09`, `tier3_bevy_earth_lighting_t10`, `tier3_sim_earth_lighting_consistency` | See [Earth-Lighting-Validation](./Earth-Lighting-Validation). |
| ENV.36 | SPICE kernel interface (CSPICE bindings) | `models/environment/spice/` | n/a (replaced by ANISE) | n/a | — | **Equivalent**: ANISE reads SPK kernels natively in Rust; no FFI required. |

---

## Section INT — Interactions

| ID | Capability | JEOD location | astrodyn location | Status | Verification | Notes |
|----|-----------|---------------|---------------------|--------|--------------|-------|
| INT.01 | Aerodynamic drag — cD/ballistic-coefficient model | `interactions/aerodynamics/aero_drag.cc` | `crates/astrodyn_interactions/src/aero_drag.rs` | covered | `tier3_drag_altitude_decay`, `tier3_drag_attitude_invariance_ballistic`, `tier3_drag_constant_density_energy_loss`, `tier3_drag_higher_density_faster_decay`, `tier3_drag_larger_area_faster_decay`, `tier3_drag_no_drag_at_zero_density`, `tier3_sim_drag_ver_bc`, `tier3_sim_drag_ver_cd` | |
| INT.02 | Aerodynamic drag — flat-plate facet model (specular / diffuse / mixed) | `aerodynamics/aero_drag_facet.cc` + `surface_model::FlatPlate` | `crates/astrodyn_interactions/src/flat_plate_aero.rs`, `aero_drag.rs` | covered | `tier3_sim_drag_ver_flatplate_calc_eps00`, `tier3_sim_drag_ver_flatplate_calc_eps05`, `tier3_sim_drag_ver_flatplate_calc_eps1`, `tier3_sim_drag_ver_flatplate_diffuse`, `tier3_sim_drag_ver_flatplate_mixed`, `tier3_sim_drag_ver_flatplate_orbiter`, `tier3_sim_drag_ver_flatplate_specular`, `tier3_sim_drag_ver_flatplate_torque` | All 7 SIM_VER_DRAG flat-plate variants ported. |
| INT.03 | Aerodynamic drag — 6-DOF (drag + drag torque from CoP offset) | `aerodynamics/aero_dynamics.cc::compute_torque` | `crates/astrodyn_interactions/src/aero_drag.rs` (with surface model) | covered | `tier3_bevy_drag_atmosphere_sixdof`, `tier3_drag_with_rotation_energy_loss` | |
| INT.04 | Aerodynamic drag — thermal coupling (rider) | `aerodynamics::FlatPlateThermalAeroFactory` + `thermal_rider/` | `crates/astrodyn_interactions/src/thermal_rider.rs` | partial | `tier3_sim_srp_rk4_thermal` (SRP-thermal coverage), no aero-thermal Tier 3 | Aero side of thermal_rider exists but no JEOD-cross-validated aero-thermal scenario. |
| INT.05 | Solar radiation pressure — flat-plate facet (absorption + specular + diffuse + thermal-emit) | `interactions/radiation_pressure/radiation_pressure.cc` | `crates/astrodyn_interactions/src/radiation_pressure.rs`, `surface_model.rs` | covered | `tier3_bevy_srp_basic_default`, `tier3_bevy_srp_basic_varied_cr`, `tier3_bevy_srp_derivative_first_order`, `tier3_bevy_srp_derivative_rk4`, `tier3_bevy_srp_derivative_rk4_with_rotated_struct_frame`, `tier3_simulation_srp_basic_default`, `tier3_simulation_srp_basic_varied_cr`, `tier3_simulation_srp_flat_plate`, `tier3_srp_1st_order_trajectory` | SIM_1_BASIC, SIM_3_ORBIT, SIM_3_ORBIT_1st_ORDER, SIM_4_DEFAULT covered. |
| INT.06 | SRP — third-body source contributions | `radiation_pressure/radiation_third_body.cc` | `crates/astrodyn_interactions/src/radiation_pressure.rs` | derived | exercised by Mars/lunar orbit tests | |
| INT.07 | SRP — Earth shadow (umbra/penumbra cylindrical/conical) | `radiation_pressure::SIM_2_SHADOW_CALC` + `earth_lighting/` | `crates/astrodyn_interactions/src/shadow.rs`, `earth_lighting.rs` | covered | `tier3_bevy_flat_plate_srp_with_shadow`, `tier3_bevy_shadow_2a_annular`, `tier3_bevy_shadow_2a_cooling`, `tier3_simulation_shadow_2a_annular`, `tier3_simulation_shadow_2a_cooling` | SIM_2_SHADOW_CALC + SIM_2A_SHADOW_CALC covered. |
| INT.08 | SRP — thermal rider (absorbed → re-emitted re-radiation) | `thermal_rider/thermal_model_rider.cc` | `crates/astrodyn_interactions/src/thermal_rider.rs` | covered | `tier3_srp_rk4_thermal_differs_from_scheduled` | |
| INT.09 | Gravity gradient torque (first-order tensor on extended body) | `interactions/gravity_torque/gravity_torque.cc` | `crates/astrodyn_interactions/src/gravity_torque.rs` | covered | `tier3_bevy_gravity_torque_sixdof`, `tier3_torque_simple_run01`, `tier3_torque_simple_run02`, `tier3_torque_simple_run03`, `tier3_torque_simple_run04`, `tier3_torque_simple_run05`, `tier3_torque_simple_run06` | |
| INT.10 | Contact — point-pair contact (Hertzian) | `interactions/contact/point_contact_pair.cc` | `crates/astrodyn_interactions/src/contact.rs` | covered | `tier3_contact_point_off_center`, `tier3_contact_point_pair` | Tests load JEOD CSVs, integrate at matching RK4 dt=0.01s, cross-validate trajectory + contact force/torque. |
| INT.11 | Contact — line-pair contact | `contact/line_contact_pair.cc` | `crates/astrodyn_interactions/src/contact.rs` | covered | `tier3_contact_line_pair`, `tier3_contact_line_point`, `tier3_contact_line_side_to_side` | Same JEOD-CSV cross-validation as INT.10 across line-pair geometries. |
| INT.12 | Contact — ground contact (terrain) | `contact::SIM_ground_contact` | `crates/astrodyn_interactions/src/contact.rs` (ground contact branch), `crates/astrodyn_runner/src/simulation.rs` (`GroundFacet`, `SphericalTerrain`, `Phase::Initialization` / `Phase::SteadyState`) | covered | `tier3_contact_ground` | `GroundFacet` (sphere-vs-plane terrain) ported (#88/#205); test cross-validates against `contact_ground_contact_state.csv`. |
| INT.13 | Contact — spring-pair interaction (damped spring between bodies) | `contact/spring_pair_interaction.cc` | not implemented | not covered | — | Niche; primarily for joint/cable models. |
| INT.14 | Surface model — articulated facets (moving panels, e.g. solar arrays) | `surface_model::SIM_ARTICULATION` | not implemented | not covered | — | Static surfaces only. Limits modeling of antenna-pointing or solar-array tracking. |

---

## Section UTL — Utilities

| ID | Capability | JEOD location | astrodyn location | Status | Verification | Notes |
|----|-----------|---------------|---------------------|--------|--------------|-------|
| UTL.01 | Reference frame tree (parent/children DAG, transform composition) | `models/utils/ref_frames/ref_frame.cc`, `ref_frame_manager.cc` | `crates/astrodyn_frames/src/frame_tree.rs`, `ref_frame_state.rs` | covered | every relative-state and trajectory test | Bevy Parent/Children hierarchy. |
| UTL.02 | Reference frame state (position, velocity, attitude, angular rate — relative to parent) | `ref_frames/ref_frame_state.cc` | `crates/astrodyn_frames/src/ref_frame_state.rs` | covered | every Tier 3 test transitively | |
| UTL.03 | Reference frame subscription / lazy update | `ref_frames/ref_frame.cc::subscribe` | n/a (Bevy ECS handles eager refresh per-tick) | n/a | — | **Equivalent**: Bevy schedule with `AstrodynSet` ordering ensures all derived frames are recomputed each step; no subscription bookkeeping needed. |
| UTL.04 | Integrator — RK4 (4th-order Runge-Kutta, fixed step) | `utils/integration/` (via JEOD's GeneralizedSecondOrder) | `crates/astrodyn_dynamics/src/integration.rs` (RK4 path) | covered | `tier3_integ_rk4_convergence_order`, `tier3_integ_rk4_energy_conservation`, `tier3_integ_rk4_vs_analytical`, `tier3_integ_rk4_vs_gj_agreement`, `tier3_integ_rk4_vs_rkf45_agreement` | |
| UTL.05 | Integrator — RKF45 (Runge-Kutta-Fehlberg, adaptive step) | `integration/rkf45_*` (JEOD has it as a standard option) | `crates/astrodyn_dynamics/src/rkf45.rs` | covered | `tier3_bevy_rkf45_matches_simulation_bit_identical`, `tier3_integ_rkf45_convergence_order`, `tier3_integ_rkf45_energy_conservation`, `tier3_integ_rkf45_more_accurate_than_rk4`, `tier3_integ_rkf45_vs_analytical` | |
| UTL.06 | Integrator — Gauss-Jackson (multi-step predictor-corrector, orders 4/8/12) | `integration/gauss_jackson/` (~30 .hh files, state machine, rational coeffs) | `crates/astrodyn_dynamics/src/gauss_jackson/` (8 modules: state_machine, rational_coeffs, ratio128, etc.) | covered | `tier3_bevy_gj_dt1`, `tier3_bevy_gj_order12`, `tier3_bevy_gj_order4`, `tier3_bevy_gj_point_mass`, `tier3_bevy_parity_gj_bootstrap_default`, `tier3_bevy_parity_gj_bootstrap_standard`, `tier3_bevy_parity_gj_bootstrap_tsf`, `tier3_bevy_parity_gj_dt10`, `tier3_bevy_parity_gj_order12`, `tier3_bevy_parity_gj_order4`, `tier3_bevy_parity_gj_order8`, `tier3_integ_gj8_vs_analytical`, `tier3_integ_gj_energy_conservation`, `tier3_integ_gj_order12`, `tier3_integ_gj_order4`, `tier3_integ_gj_order8`, `tier3_integ_gj_order_comparison`, `tier3_simulation_gj_dt10`, `tier3_simulation_gj_order12`, `tier3_simulation_gj_order4`, `tier3_simulation_gj_order8` | Rational-coefficient arithmetic for exact predictor coefficients. |
| UTL.07 | Integrator — LSODE (variable-order Adams/BDF, stiff/non-stiff) | `integration/lsode/` (~10 .hh files, control data interface) | not implemented | not covered | `tier3_simulation_lsode_abm4`, `tier3_simulation_lsode_default` | **GAP**: LSODE not ported. JEOD's `SIM_integ_test` covers RK/Adams variants; we cover RK4 + RKF45 + GJ + ABM4 only. Stiff-system support absent. |
| UTL.08 | Integrator — ABM4 (Adams-Bashforth-Moulton 4) | not a top-level JEOD integrator | `crates/astrodyn_dynamics/src/abm4.rs` | covered (astrodyn addition) | `tier3_integ_*` agreement tests, `tier3_simulation_lsode_abm4` | Used as the multi-step option in cases where JEOD would use LSODE-Adams. |
| UTL.09 | Integration loop / time-change subscriber | `integration/jeod_integration_time.cc`, `time_change_subscriber.cc` | `src/integration.rs` + Bevy schedule | n/a | every trajectory test | **Equivalent**: Bevy `FixedUpdate` schedule with `AstrodynSet::Integration` set; subscriber pattern replaced by ECS query semantics. |
| UTL.10 | Integration group (collection of bodies sharing one integrator) | `integration/jeod_integration_group.cc` | `src/integration.rs` (per-vehicle integrator) | partial | `tier3_simulation_run4` and any multi-body sim | We support per-entity integrator; group-level coordination (e.g. shared time step across attached bodies) is implicit through Bevy schedule. |
| UTL.11 | Quaternion math (scalar-first, multiply, conjugate, normalize, derivative) | `utils/quaternion/` | `crates/astrodyn_math/src/quaternion.rs` (`NormalizedQuat` type-state) | covered | `tier3_*` rotation-using tests; Tier 1 in `astrodyn_math` | |
| UTL.12 | Vector3 / Matrix3x3 math | `utils/math/vector3.cc`, `matrix3x3.cc`, `numerical.cc` | `glam::DVec3`, `DMat3` (kernel) + `crates/astrodyn_quantities` (typed) | covered | every test | |
| UTL.13 | Gauss quadrature | `utils/math/gauss_quadrature.cc` | not implemented | not covered | — | Used in JEOD only for surface-model integration in some legacy paths; unused in main pipeline. |
| UTL.14 | Orbital elements (Kepler ↔ Cartesian, hyperbolic + parabolic, anomaly solvers) | `utils/orbital_elements/` | `crates/astrodyn_math/src/orbital_elements.rs` | covered | `tier3_battin_vs_direct_trajectory`, `tier3_orbinit_roundtrip_circular`, `tier3_orbinit_roundtrip_eccentric`, `tier3_orbinit_roundtrip_equatorial`, `tier3_orbinit_roundtrip_hyperbolic`, `tier3_orbinit_roundtrip_molniya`, `tier3_orbinit_roundtrip_polar`, `tier3_orbinit_roundtrip_retrograde` | Newton-Raphson for hyperbolic/parabolic anomaly. |
| UTL.15 | Orientation (rotation matrix + angular velocity + angular acceleration) | `utils/orientation/` | `crates/astrodyn_dynamics/src/state.rs::RotationalState` + `crates/astrodyn_math/src/euler_angles.rs` | covered | every rotational-dynamics test | |
| UTL.16 | LVLH frame (radial-tangential-normal construction) | `utils/lvlh_frame/` | `crates/astrodyn_math/src/lvlh.rs` | covered | `tier3_lvlh_eccentric_orbit`, `tier3_lvlh_periodicity`, `tier3_lvlh_retrograde_orbit` | |
| UTL.17 | Planet-fixed coordinates — geodetic lat/lon/alt | `utils/planet_fixed/planet_fixed_posn/` | `crates/astrodyn_math/src/geodetic.rs` | covered | `tier3_bevy_geodetic_derived_state`, `tier3_bevy_polar_geodetic`, `tier3_simulation_geodetic` | |
| UTL.18 | Planet-fixed coordinates — north-east-down (NED) | `utils/planet_fixed/north_east_down/` | covered via `crates/astrodyn_math/src/geodetic.rs` + `lvlh.rs` | covered | `tier3_simulation_ned_*`, `tier3_bevy_ned_sph_*` | |
| UTL.19 | Surface model — flat-plate, circular, cylinder, thermal-flat-plate | `utils/surface_model/` (FlatPlate, FlatPlateCircular, Cylinder) | `crates/astrodyn_interactions/src/surface_model.rs` | partial | drag and SRP flat-plate Tier 3 tests | FlatPlate covered; FlatPlateCircular and Cylinder primitives not in astrodyn (uncommon in practice). |
| UTL.20 | Container utilities (JeodVector, JeodList, checkpointable containers) | `utils/container/` | `Vec`, `HashMap`, Bevy reflection | n/a | — | **Equivalent**: Rust standard collections + Bevy `Reflect` trait for serialization. JEOD's checkpoint-safety motivation does not apply (Rust has no separate Trick allocator). |
| UTL.21 | Memory manager (allocation tracking, MemoryItem, MemoryAttributes) | `utils/memory/` | n/a | n/a | — | **Equivalent**: Rust ownership and borrow checker eliminate the need for tracked allocation; Bevy ECS owns component memory. |
| UTL.22 | Message handler (suppressed/log/warn/error/fail with code suppression) | `utils/message/` | n/a | n/a | — | **Equivalent**: Rust `panic!` for fatal, `tracing` crate for logging. JEOD invariants that JEOD signals via `MessageHandler::fail()` are mapped to Rust panics or `Result::Err`. |
| UTL.23 | Named item (string-keyed object registry) | `utils/named_item/` | n/a | n/a | — | **Equivalent**: Bevy `Entity` IDs + `Name` component for human-readable labels. |
| UTL.24 | Sim interface — Trick memory introspection, integrator binding, checkpoint I/O | `utils/sim_interface/` | n/a | n/a | — | **Equivalent**: Bevy ECS schedule replaces Trick scheduler; Bevy reflection replaces Trick checkpointing for state dumps. We do not target Trick. |
| UTL.25 | Trick CSV (CSV recording via Trick logger) | `utils/trick_csv/` | n/a | n/a | — | **Equivalent**: `crates/astrodyn_verif_jeod/src/crossval.rs::CrossvalReport` writes JSON; CSV reading via `csv` crate in tests. JEOD CSV outputs are read for cross-validation, not produced. |
| UTL.26 | Model template (boilerplate for new JEOD models) | `utils/model_template/` | n/a | n/a | — | **Equivalent**: idiomatic Rust crate structure; no ceremonial boilerplate. |
| UTL.27 | Constraint solver (holonomic, multi-body kinematic constraints) | `experimental/constraints/` | `crates/astrodyn_dynamics/src/constraints.rs` | covered | `tier3_dyncomp_*` mass-tree, `tier3_*_constraint*` | Baumgarte stabilization; pendulum test case. |

---

## Section EXP — Experimental (JEOD-side experimental status)

| ID | Capability | JEOD location | astrodyn location | Status | Verification | Notes |
|----|-----------|---------------|---------------------|--------|--------------|-------|
| EXP.01 | Experimental constraint dynamics (multi-body kinematic constraints) | `models/experimental/constraints/` | `crates/astrodyn_dynamics/src/constraints.rs` (productionized) | covered | mass-tree tests | astrodyn treats this as production. |
| EXP.02 | Experimental math utilities | `models/experimental/math/` | `crates/astrodyn_math/` | covered | math Tier 1 tests | Productionized in astrodyn. |
| EXP.03 | Experimental message system | `models/experimental/message/` | n/a | n/a | — | **Equivalent**: Rust `tracing` crate. |

---

## Section VRF — Verification SIM/RUN coverage

This section enumerates JEOD's production sims (`models/*/verif/SIM_*`,
`sims/SIM_*`, `verif/Integrated_Validation/SIM_*`, top-level
`verif/SIM_dyncomp`). SIM_dyncomp's 30 RUNs are expanded individually because
each exercises a distinct physics combination. SIM_Earth_Moon and SIM_Mars
RUNs are also expanded.

### VRF — SIM_dyncomp (30 RUNs)

| ID | RUN | Physics | Our Tier 3 | Status |
|----|-----|---------|-----------|--------|
| VRF.dyncomp.01 | RUN_1 | Planetary constants validation (μ, radii, rotation) | derived (every gravity test reads same constants) | derived |
| VRF.dyncomp.02 | RUN_2 | Spherical-only gravity, ISS LEO, RK4, 8h | `tier3_bevy_run2_6dof`, `tier3_simulation_run2_3dof`, `tier3_simulation_run2_6dof` | covered |
| VRF.dyncomp.03 | RUN_2P | RUN_2 + polar motion | `tier3_bevy_run2p_polar_motion`, `tier3_simulation_run2p_polar_motion` | covered |
| VRF.dyncomp.04 | RUN_3A | 4×4 spherical harmonics, ISS LEO | `tier3_bevy_sh4x4_rnp`, `tier3_simulation_run3a_sh4x4` | covered |
| VRF.dyncomp.05 | RUN_3B | 8×8 spherical harmonics, ISS LEO | `tier3_bevy_run3b_3rd_body_sun`, `tier3_simulation_run3b_sh8x8` | covered |
| VRF.dyncomp.06 | RUN_4 | Planetary ephemeris (3rd body Sun + Moon) | `tier3_bevy_run4_3rd_body_sun_moon`, `tier3_simulation_run4_3rd_body` | covered |
| VRF.dyncomp.07 | RUN_5A | Atmosphere drag, solar minimum F10.7 | `tier3_bevy_met_run5a`, `tier3_simulation_met_run5a` | covered |
| VRF.dyncomp.08 | RUN_5B | Atmosphere drag, solar mean F10.7, elliptical | `tier3_bevy_run5b_atmosphere_mean`, `tier3_simulation_run5b_atmosphere_mean` | covered |
| VRF.dyncomp.09 | RUN_5C | Atmosphere drag, solar maximum F10.7, elliptical | `tier3_bevy_run5c_atmosphere_max`, `tier3_simulation_run5c_atmosphere_max` | covered |
| VRF.dyncomp.10 | RUN_6A | Drag + maneuver burn, baseline | `tier3_bevy_constant_density_drag_sixdof`, `tier3_simulation_run6a_const_density_drag` | derived |
| VRF.dyncomp.11 | RUN_6B | Drag, scenario b | `tier3_bevy_drag_run6b`, `tier3_simulation_drag_run6b`, `tier3_simulation_drag_run6b_rotated`, `tier3_simulation_run6b_drag`; Bevy parity wrapper reinstated by [#416](https://github.com/simnaut/astrodyn/pull/416) | covered |
| VRF.dyncomp.12 | RUN_6C | Drag, scenario c | not covered | not covered |
| VRF.dyncomp.13 | RUN_6D | Drag, scenario d | not covered | not covered |
| VRF.dyncomp.14 | RUN_7A | 4×4 SH + 3rd body, no drag | `tier3_bevy_run7a_3rd_body_sixdof`, `tier3_simulation_run7a_sh4x4_3rd_body` | covered |
| VRF.dyncomp.15 | RUN_7B | 8×8 SH + 3rd body, no drag | `tier3_bevy_run7b_3rd_body_sun_moon_sixdof`, `tier3_simulation_run7b_sh8x8_3rd_body` | covered |
| VRF.dyncomp.16 | RUN_7C | 4×4 SH + 3rd body + drag | `tier3_bevy_run7c_3rd_body_inclined`, `tier3_simulation_run7c_sh4x4_3rd_body_drag` | covered |
| VRF.dyncomp.17 | RUN_7D | 8×8 SH + 3rd body + drag | `tier3_bevy_run7d_3rd_body_polar`, `tier3_simulation_run7d_sh8x8_3rd_body_drag` | covered |
| VRF.dyncomp.18 | RUN_8A | Rotational propagation, zero ω | derived (rotational tests) | derived |
| VRF.dyncomp.19 | RUN_8B | Rotational propagation, initial ω | `tier3_sim_time_reversal_run8b` exercises this state | covered |
| VRF.dyncomp.20 | RUN_9A | Rot. with gravity-gradient torque | `tier3_bevy_run9a_torque`, `tier3_simulation_run9a_torque` | covered |
| VRF.dyncomp.21 | RUN_9B | Rot. with combined torques | not covered | not covered |
| VRF.dyncomp.22 | RUN_9C | Rot. with force + torque | `tier3_bevy_run9c_force_torque`, `tier3_simulation_run9c_force_torque` | covered |
| VRF.dyncomp.23 | RUN_9D | Rot. with force + torque + rate | `tier3_bevy_run9d_force_torque_rate`, `tier3_simulation_run9d_force_torque_rate` | covered |
| VRF.dyncomp.24 | RUN_10A | Circular orbit + gravity torque | `tier3_bevy_run10c_gravity_torque_elliptical`, `tier3_bevy_run10d_gravity_torque_elliptical_rate`, `tier3_reference_run10a_libration_period`, `tier3_simulation_run10a_gravity_torque`, `tier3_simulation_run10c_gravity_torque_elliptical`, `tier3_simulation_run10d_gravity_torque_elliptical_rate` | covered |
| VRF.dyncomp.25 | RUN_10B | Circular orbit + zero rate (rot. comparison) | not covered | not covered |
| VRF.dyncomp.26 | RUN_10C | Elliptic orbit + gravity torque | `tier3_simulation_run10c`, `tier3_bevy_run10c` | covered |
| VRF.dyncomp.27 | RUN_10D | Elliptic orbit + initial ω + gravity torque | `tier3_simulation_run10d`, `tier3_bevy_run10d` | covered |
| VRF.dyncomp.28 | RUN_attach_to_ref_frame | Body attached to non-inertial frame, multi-attach lifecycle | `tier3_sim_dyncomp_run_attach_to_ref_frame` | covered |
| VRF.dyncomp.29 | RUN_checkpoint_create | Checkpoint state dump | n/a (Bevy reflection covers state, not active integrator state) | n/a |
| VRF.dyncomp.30 | RUN_checkpoint_restart | Checkpoint state restore | n/a (same as VRF.dyncomp.29) | n/a |

### VRF — SIM_Earth_Moon (2 public RUNs of 7 in NASA-internal)

| ID | RUN | Physics | Our Tier 3 | Status |
|----|-----|---------|-----------|--------|
| VRF.em.01 | RUN_clem | Clementine lunar mission (multi-day Earth→Moon trajectory) | `tier3_simulation_earth_moon_clem`, `tier3_bevy_earth_moon_clem`, `tier3_reference_run10a_libration_period` | covered |
| VRF.em.02 | RUN_rosetta | Rosetta Earth swing-by (hyperbolic encounter) | not covered | not covered |

### VRF — SIM_Mars (3 RUNs)

| ID | RUN | Physics | Our Tier 3 | Status |
|----|-----|---------|-----------|--------|
| VRF.mars.01 | RUN_dawn | DAWN swing-by Mars | `tier3_simulation_mars_dawn`, `tier3_bevy_mars_dawn`, `tier3_sim_mars_orbit` | covered |
| VRF.mars.02 | RUN_phobos | Phobos orbit | not covered | not covered |
| VRF.mars.03 | RUN_orb_init_phobos | Phobos orbital initialization | not covered | not covered |

### VRF — Per-model SIMs (other than SIM_dyncomp)

| ID | JEOD SIM | astrodyn Tier 3 | Status |
|----|----------|------------------|--------|
| VRF.ba.01 | SIM_orbinit | `tier3_orbinit_docker_run0001..0401` (5 of 46 RUNs CSV-validated) + `tier3_orbinit_circular_leo`, `_eccentric`, `_equatorial`, `_highly_eccentric`, `_hyperbolic`, `_near_parabolic`, `_polar`, `_retrograde` (8 analytical, no JEOD CSV) + 8 `_roundtrip_*` analytical | partial |
| VRF.ba.02 | SIM_lvlh_init | `tier3_simulation_run2_lvlh_rot_init_propagation`, `bevy_parity_init_lvlh_rot_*` (2 functions) | partial |
| VRF.ba.03 | SIM_ref_attach | `tier3_sim_ref_attach_matrix`, `tier3_sim_ref_attach_pt2pt` | covered |
| VRF.ba.04 | SIM_verif_attach_mass | `tier3_sim_attach_mass` covers 8 of 21 JEOD RUNs (RUN_01, 02, 03, 04, 10, 11, 101, 102) | partial |
| VRF.ba.05 | SIM_verif_frame_switch | `tier3_apollo8_frame_switch`, `tier3_apollo8_eci_integ` | covered |
| VRF.ds.01 | SIM_Euler | `tier3_simulation_euler*` (3) + Bevy parity + `tier3_sim_euler_edge` | covered |
| VRF.ds.02 | SIM_LVLH | `tier3_simulation_lvlh*` + `tier3_lvlh_*` analytical + Bevy parity | covered |
| VRF.ds.03 | SIM_LvlhRelative | `tier3_simulation_lvlhrel_test0/test1`, `tier3_sim_lvlh_relative_consistency`, Bevy parity | covered |
| VRF.ds.04 | SIM_NED | `tier3_simulation_ned_*` + `tier3_bevy_ned_*` | covered |
| VRF.ds.05 | SIM_OrbElem | `tier3_simulation_orbelem*` + `tier3_bevy_orbelem*` (8 variants each) | covered |
| VRF.ds.06 | SIM_Planetary | `tier3_simulation_planetary_*` (5) + Bevy parity + `tier3_simulation_geodetic` | covered |
| VRF.ds.07 | SIM_Relative | `tier3_sim_relative_state_consistency` | covered |
| VRF.ds.08 | SIM_SolarBeta | `tier3_simulation_solar_beta*` + Bevy parity + `tier3_solar_beta_*` analytical | covered |
| VRF.db.01 | SIM_dyncomp_structure | `tier3_apollo_mass_tree`, `tier3_mass_*` | partial |
| VRF.db.02 | SIM_force_torque | `tier3_force_*` (3), `tier3_torque_*`, `tier3_sim_torque_simple_run01..06`, `tier3_sim_force_torque_response` | covered |
| VRF.db.03 | SIM_verif_attach_detach | `tier3_sim_attach_detach_trajectory_simple`, `tier3_sim_complex_attach_detach_pre_attach_trajectory`, `tier3_sim_complex_attach_detach_rerooting_topology`, `tier3_sim_compute_child_derivative_pre_attach_trajectory`, `tier3_sim_compute_child_derivative_rerooting_topology`, `tier3_sim_compute_child_derivative_full_trajectory`, `tier3_sim_kinematic_propagation_simple`, `bevy_parity_attach_detach_trajectory_simple`, `bevy_parity_chained_attach_*` (3 functions), `bevy_parity_kinematic_propagation_simple_chain`, `bevy_parity_attach_non_root_integ_source_*`, `bevy_parity_detach_non_root_integ_source_*`, `bevy_parity_mass_attach_*`, `bevy_parity_mass_detach_*` | covered |
| VRF.db.04 | SIM_verif_shutdown | — | not covered (n/a-equivalent — Rust Drop) |
| VRF.dm.01 | SIM_removable_body_action | `bevy_parity_body_action_lifecycle`, `bevy_parity_body_action_init_mass_resets_abm4_history`, `bevy_parity_body_action_init_trans_resets_abm4_history`, `bevy_parity_body_action_startup_message_applies_exactly_once`, `tier3_bevy_parity_body_action_init_lifecycle` | covered |
| VRF.rk.01 | SIM_RELKIN_VERIF | `tier3_relative_*` analytical + relative derived-state tests, `tier3_sim_kinematic_propagation_simple`, `bevy_parity_kinematic_propagation_simple_chain` | partial |
| VRF.tm.01 | SIM_1_dyn_only | `tier3_time_v1_dyn_only` | covered |
| VRF.tm.02 | SIM_2_dyn_plus_STD | `tier3_time_v2_std` | covered |
| VRF.tm.03 | SIM_3_dyn_plus_UDE | `tier3_time_v3_ude` | covered |
| VRF.tm.04 | SIM_4_common_usage | `tier3_time_v4_common` | covered |
| VRF.tm.05 | SIM_5_all_inclusive | `tier3_time_v5_all` | covered |
| VRF.tm.06 | SIM_6_extension | `tier3_time_v6_ext` | covered |
| VRF.tm.07 | SIM_7_time_reversal | `tier3_sim_time_reversal_round_trip`, `tier3_sim_time_reversal_run1`, `tier3_sim_time_reversal_run3a`, `tier3_sim_time_reversal_run8b`, `tier3_time_forward_reverse_all_scales` | covered |
| VRF.gv.01 | SIM_grav_accel_verif | Tier 2: 40 static vectors `spherical_harmonics_40_test_vectors`; Tier 3 via `tier3_simulation_run3a/3b` | covered |
| VRF.gv.02 | SIM_csr_compare | — | not covered |
| VRF.gv.03 | SIM_mercury | `tier3_mercury_*` (4) | covered |
| VRF.gv.04 | SIM_tide_verif | `tier3_simulation_tide_run01`, `tier3_sim_tide_verif`, `tier3_bevy_tidal_sh4x4`, `tier3_sh4x4_rnp` | covered |
| VRF.ep.01 | SIM_ephem_verif | derived (any DE-using test) + `tier3_simulation_earth_moon_clem` | derived |
| VRF.ep.02 | SIM_prop_planet | — | not covered |
| VRF.rnp.01 | SIM_RNP_J2000_prop | `tier3_simulation_run2p_polar_motion`, `tier3_bevy_run2p_polar_motion`, `tier3_bevy_sh4x4_rnp` | covered |
| VRF.rnp.02 | SIM_mars_orientation | `tier3_sim_mars_rotation_dispatch`, `tier3_bevy_mars_dawn` | covered |
| VRF.pl.01 | SIM_PLANET_VERIF | derived (every sim using planet constants) | derived |
| VRF.sp.01 | SIM_de4xx | derived (every test loading DE421/DE430 via ANISE) | derived |
| VRF.sp.02 | SIM_spice | n/a (replaced by ANISE) | n/a |
| VRF.at.01 | SIM_MET | `tier3_simulation_met_run5a`, `tier3_bevy_met_*`, `tier3_sim_met` | covered |
| VRF.at.02 | SIM_wind | `tier3_drag_corotation_wind_effect` | covered |
| VRF.el.01 | SIM_LIGHT_CIR | `tier3_sim_earth_lighting_consistency`, `tier3_bevy_earth_lighting_t01..t10`, `tier3_bevy_earth_lighting_pipeline` | covered |
| VRF.ad.01 | SIM_VER_DRAG | `tier3_sim_drag_ver_*` (10 variants), `tier3_drag_*` analytical (8) | covered |
| VRF.cn.01 | SIM_contact | `tier3_contact_point_pair`, `tier3_contact_point_off_center`, `tier3_contact_line_pair`, `tier3_contact_line_point`, `tier3_contact_line_side_to_side` (5 tests covering 8 RUNs with JEOD CSV cross-val) | covered |
| VRF.cn.02 | SIM_ground_contact | `tier3_contact_ground` | covered |
| VRF.gt.01 | SIM_grav_torque_verif | `tier3_simulation_run9a/9c/9d`, `tier3_simulation_run10a/10c/10d`, `tier3_bevy_gravity_torque_sixdof` | covered |
| VRF.gt.02 | SIM_torque_compare_simple | `tier3_sim_torque_simple_run01..06` | partial |
| VRF.rp.01 | SIM_1_BASIC | `tier3_simulation_srp_basic_default`, `..._varied_cr`, `tier3_bevy_srp_basic_*` | covered |
| VRF.rp.02 | SIM_2_SHADOW_CALC | `tier3_bevy_flat_plate_srp_with_shadow`, `tier3_simulation_shadow_2a_cooling`, `tier3_bevy_shadow_2a_cooling`, `tier3_sim_shadow_2a` | covered |
| VRF.rp.03 | SIM_2A_SHADOW_CALC | `tier3_simulation_shadow_2a_annular`, `tier3_bevy_shadow_2a_annular` | covered |
| VRF.rp.04 | SIM_3_ORBIT | `tier3_simulation_run7a/7b/7c/7d` | covered |
| VRF.rp.05 | SIM_3_ORBIT_1st_ORDER | `tier3_srp_1st_order_trajectory`, `tier3_sim_srp_1st_order` | covered |
| VRF.rp.06 | SIM_4_DEFAULT | `tier3_simulation_srp_basic_default`, `tier3_bevy_srp_basic_default` | covered |
| VRF.in.01 | SIM_integ_test | `tier3_integ_*` (12), `tier3_simulation_lsode_abm4`, `tier3_simulation_lsode_default` | covered |
| VRF.in.02 | SIM_GJ_test | `tier3_integ_gj_*`, `tier3_simulation_gj_*`, `tier3_bevy_gj_*` (12+) | covered |
| VRF.oe.01 | SIM_orb_elem | `tier3_simulation_orbelem*`, `tier3_orbinit_roundtrip_*` | covered |
| VRF.pf.01 | SIM_PFIXPOSN_VERIF | `tier3_simulation_geodetic`, `tier3_bevy_geodetic_derived_state`, `tier3_bevy_polar_geodetic` | covered |
| VRF.pf.02 | SIM_NED_VERIF | `tier3_simulation_ned_*`, `tier3_bevy_ned_*` | covered |
| VRF.lv.01 | SIM_LVLH_Frame | `tier3_simulation_lvlh*`, `tier3_lvlh_*` | covered |
| VRF.rf.01 | SIM_REF_FRAMES | derived (every relative-state test) | partial |
| VRF.mt.01 | SIM_math_verif | derived (Tier 1 unit tests in `astrodyn_math`) | derived |
| VRF.sm.01 | SIM_ARTICULATION | — | not covered |
| VRF.sm.02 | SIM_SURFACE_MODEL | static surfaces via SRP/drag tests | partial |
| VRF.sa.01 | SIM_Apollo (sims/) | `tier3_apollo8_eci_integ`, `tier3_apollo8_frame_switch`, `tier3_apollo_mass_tree`, `tier3_sim_apollo_trajectory` (2 functions) | partial |
| VRF.na.01 | SIM_container | rationale per UTL.20 — Rust collections + Bevy reflection | n/a |
| VRF.na.02 | SIM_memory | rationale per UTL.21 — Rust ownership and borrow checker | n/a |
| VRF.na.03 | SIM_message_handler_verif | rationale per UTL.22 — `panic!` + `tracing` crate | n/a |
| VRF.na.04 | SIM_integ_loop | rationale per UTL.09 — Bevy `FixedUpdate` schedule | n/a |
| VRF.na.05 | SIM_simulation_interface | rationale per UTL.24 — Bevy ECS replaces Trick scheduler | n/a |

---

## Section DAT — Data files

| ID | Capability | JEOD location | astrodyn ingestion | Status | Notes |
|----|-----------|---------------|---------------------|--------|-------|
| DAT.01 | Earth gravity GGM05C (180×180 spherical harmonics) | `models/environment/gravity/data/include/earth_GGM05C.hh` (C++ header arrays) | `crates/astrodyn_gravity/src/bin/extract_grav_coeffs.rs` (regex parser → `crates/astrodyn_gravity/test_data/gravity/*.bin`) | covered | Truncated to user-configured order/degree at load. |
| DAT.02 | Earth gravity GGM02C | `data/include/earth_GGM02C.hh` | parsed by same loader | covered | |
| DAT.03 | Earth gravity GEMT1 (legacy) | `data/include/earth_GEMT1.hh` | parsed by same loader | partial | Loader works; no Tier 3 GEMT1 trajectory test (rare in modern usage). |
| DAT.04 | Earth solid-body tides coefficients | `data/include/earth_solid_tides.hh` | `crates/astrodyn_gravity/src/tides.rs` | covered | Love numbers k₂₀, k₂₁, k₂₂. |
| DAT.05 | Earth spherical (μ + radius defaults) | `data/include/earth_spherical.hh` | `crates/astrodyn_planet/src/presets.rs::earth()` | covered | |
| DAT.06 | Moon gravity GRAIL150 | `data/include/moon_GRAIL150.hh` | parsed | covered | |
| DAT.07 | Moon gravity LP150Q (Lunar Prospector 150) | `data/include/moon_LP150Q.hh` | parsed | partial | Loader works; no Tier 3 LP150Q-specific trajectory test (GRAIL150 is the modern default). |
| DAT.08 | Moon spherical | `data/include/moon_spherical.hh` | `crates/astrodyn_planet/src/presets.rs::moon()` | covered | |
| DAT.09 | Mars gravity MRO110B2 | `data/include/mars_MRO110B2.hh` | parsed | covered | |
| DAT.10 | Mars spherical | `data/include/mars_spherical.hh` | `crates/astrodyn_planet/src/presets.rs::mars()` | covered | |
| DAT.11 | Sun, Jupiter spherical | `data/include/{sun,jupiter}_spherical.hh` | `crates/astrodyn_planet/src/presets.rs` | covered | |
| DAT.12 | Leap_Second.dat (TAI-UTC discontinuities) | `models/environment/time/data/Leap_Second.dat` | `crates/astrodyn_time/src/leap_second.rs` (parser); `crates/astrodyn_verif_jeod/test_data/jeod_inputs/Leap_Second.dat` (mirror) | covered | Updated through current epoch. |
| DAT.13 | EOP series eopc04_14_IAU2000.62-now (UT1-UTC, polar motion x/y) | `models/environment/time/data/eopc04_14_IAU2000.62-now` | `crates/astrodyn_time/src/time_manager.rs` (UT1 conversion), `crates/astrodyn_frames/src/rotation_j2000.rs` (polar motion) | covered | |
| DAT.14 | Polar motion daily/monthly tables (xpyp_daily, xpyp_monthly) | `RNP/RNPJ2000/data/xpyp_*.cc` | covered by EOP ingestion (DAT.13) | covered | JEOD's tables are subsumed by IERS EOP. |
| DAT.15 | Nutation 1980 coefficient series | `RNP/RNPJ2000/data/` | `crates/astrodyn_frames/src/data_nutation_j2000.rs` | covered | |
| DAT.16 | MET solar-cycle data (F10.7 min/mean/max, Ap) | `atmosphere/MET/data/` | embedded constants in `crates/astrodyn_atmosphere/src/met.rs` | covered | Solar min/mean/max profiles selectable. |
| DAT.17 | DE4xx binary ephemeris (DE421, DE430, DE440) | external (JPL); JEOD parses .405/.421 with own reader | replaced by ANISE `.bsp` SPK kernels | n/a | **Equivalent**: ANISE reads NAIF SPK kernels including all DE files. Test data: `test_data/de421.bsp`, `test_data/de430.bsp` committed. |

---

## Section BCH — Mission benchmarks (real-data validation)

| ID | Mission | JEOD scenario | astrodyn recipe + Tier 3 | Status | Notes |
|----|---------|---------------|---------------------------|--------|-------|
| BCH.01 | Clementine (lunar orbit) | `verif/Integrated_Validation/SIM_Earth_Moon/RUN_clem` | recipe: `src/recipes/scenarios/clementine_lunar.rs`; example: `crates/astrodyn_verif_jeod/examples/earth_moon.rs`; tests: `tier3_simulation_earth_moon_clem`, `tier3_bevy_earth_moon_clem`, `tier3_reference_run10a_libration_period` | covered | |
| BCH.02 | Rosetta (Earth swing-by, hyperbolic) | `SIM_Earth_Moon/RUN_rosetta` | — | not covered | **GAP**: hyperbolic Earth-encounter scenario absent. The orbital-elements layer supports hyperbolic orbits (`tier3_orbinit_hyperbolic`), but no full mission-recipe scenario exists. |
| BCH.03 | DAWN (Mars swing-by) | `SIM_Mars/RUN_dawn` | recipe: `src/recipes/scenarios/mars_orbit.rs`; example: `crates/astrodyn_verif_jeod/examples/mars_orbit.rs`; tests: `tier3_simulation_mars_dawn`, `tier3_bevy_mars_dawn`, `tier3_sim_mars_orbit` | covered | |
| BCH.04 | Phobos (Mars-Phobos system) | `SIM_Mars/RUN_phobos`, `RUN_orb_init_phobos` | — | not covered | **GAP**: small-body orbit scenario. Likely needs Phobos ephemeris (DE has it) and small-body gravity (we have point-mass only for moons). |
| BCH.05 | Apollo 8 (translunar coast, 12-phase mass tree) | `sims/SIM_Apollo` | recipe: `src/recipes/scenarios/apollo.rs`; example: `crates/astrodyn_runner/examples/apollo.rs`; tests: `tier3_apollo8_eci_integ`, `tier3_apollo8_frame_switch`, `tier3_apollo_mass_tree`, `tier3_sim_apollo_trajectory` (2 functions) | partial | Mass-tree validated phase-by-phase; 100 s ECI integ + Earth↔Moon switch covered. No multi-day full-mission cross-val against JEOD's RUN reference. |
| BCH.06 | LEO drag scripted run | astrodyn-only example | example: `crates/astrodyn_runner/examples/leo_drag.rs` | n/a (astrodyn addition) | Demonstrates batch propagation under MET drag; no JEOD reference. |
| BCH.07 | Batch propagation harness | astrodyn-only example | example: `crates/astrodyn_runner/examples/batch_propagation.rs` | n/a (astrodyn addition) | Drives `Simulation::step` over many independent scenarios; no JEOD reference. |

---

## Coverage summary

Aggregating across all sections (counts re-verified row-by-row at `0f9213e`):

| Domain | covered | partial | derived | not covered | n/a | Total |
|--------|---------|---------|---------|-------------|-----|-------|
| DYN (Dynamics) | 24 | 3 | 0 | 0 | 0 | 27 |
| ENV (Environment) | 29 | 1 | 0 | 3 | 3 | 36 |
| INT (Interactions) | 10 | 1 | 1 | 2 | 0 | 14 |
| UTL (Utilities) | 14 | 2 | 0 | 2 | 9 | 27 |
| EXP (Experimental) | 2 | 0 | 0 | 0 | 1 | 3 |
| VRF.dyncomp (30 RUNs) | 21 | 0 | 3 | 4 | 2 | 30 |
| VRF.em (Earth-Moon RUNs) | 1 | 0 | 0 | 1 | 0 | 2 |
| VRF.mars (Mars RUNs) | 1 | 0 | 0 | 2 | 0 | 3 |
| VRF.* (per-model SIMs) | 44 | 9 | 4 | 4 | 6 | 67 |
| DAT (data files) | 14 | 2 | 0 | 0 | 1 | 17 |
| BCH (mission benchmarks) | 2 | 1 | 0 | 2 | 2 | 7 |
| **Total** | **162** | **19** | **8** | **20** | **24** | **233** |

**Parity rate**: 162 covered + 8 derived + 24 n/a-with-equivalent = 194 of
233 rows are at parity (83.3%). Of the remaining 39, 19 are **partial**
(code ported, coverage gaps) and 20 are **not covered** (no implementation).
The gap list in [Audit-Findings](./Audit-Findings) triages all 39.

## Cross-references

- Runtime invariant catalog: [JEOD_invariants.md](https://github.com/simnaut/astrodyn/blob/main/docs/JEOD_invariants.md) (~287 invariants, tagged
  in source by `// JEOD_INV: XX.YY` comments).
- Sim coverage detail: [JEOD-Sim-Coverage](./JEOD-Sim-Coverage) (70 production sims,
  per-test mapping).
- Architecture context: [Strategy](./Strategy) (Phases 1–8).
- Type-system context: [Type-System](./Type-System) (which gaps are now structural).
- Numerical-divergence catalog: [Numerical-Differences](./Numerical-Differences) (where our
  numbers intentionally differ from JEOD's).
- Earth-lighting validation: [Earth-Lighting-Validation](./Earth-Lighting-Validation).

## How to keep this matrix current

When you add or remove a Tier 3 test, update the **Verification** column
of the affected rows. When you implement a new capability, update the
matching row's **Status** (and add a new row if it's a new
algorithm/model). When JEOD is upgraded (new version, new model), add new
rows; do not silently overwrite.

This matrix is built from a single read of JEOD v5.4 + astrodyn at the
date in the file's git log. It's a snapshot, not a derivation — keep it
honest.
