# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Effort-based versioning](https://jacobtomlinson.dev/effver/).

## [1.2.0] - 2026-12-14

### Added

- `qpe_circuit` and `qpe_gates` (`estimation`): generic QPE circuit from arbitrary per-phase-qubit unitaries. Each power `U^(2^k)` is an independent, possibly lazy, gate list, enabling non-squaring implementations such as Shor's algorithm. `with_iqft=False` stops after the controlled unitaries.
- `evolution_powers`, `exact_evolution_powers` and `trotter_evolution_powers` to build these unitaries from a `Hamiltonian`, and `trotter_evolution_gates` for a single Trotterized evolution `U(t)`.
- `qpe_gate_list` to build the QPE gate list without simulation, for resource analysis and serialization (`savefile`).
- `measure_rpe_phases` and `refine_rpe_phases`, splitting `robust_phase_estimation` into a measurement stage and a simulation-free classical refinement stage.
- `add_gate_controls` (`circuit`), lazily yielding controlled copies of gates.
- `SU4SWAP` two-qubit gate, quimb's `SU4` with swapped output legs so it tends to the identity at zero parameters; registered with `quimb` on import of `qpe_toolbox.circuit`, with its array generator `su4swap_gate_param_gen`.
- `Hamiltonian.to_sparse_matrix`.
- MPO-to-circuit transpilation: `transpile_mpo_to_circuit` fits a brickwall circuit ansatz to a reference MPO in one call; it and `init_cost_tn` are exported from `qpe_toolbox.circuit`, and the lower-level steps live in `qpe_toolbox.circuit.mpo_circuit_transpilation`.
- `tn_fit` (`circuit`) to fit a tensor network to a target one.
- Trotter-Suzuki MPOs in `qpe_toolbox.hamiltonian.trotterization`: `trotter_approx_as_MPO` (also exported from `qpe_toolbox.hamiltonian`), `trotter1/2/4_approx_as_MPO`, `exp_Pauli_string_as_MPO`.
- `state_preparation_mpo` (`tensor`): MPO mapping the all-zero state to a target MPS.
- `ansatz_circuit`, `ansatz_circuit_su4`, `ansatz_circuit_sym`: `parametrize` and `psi0` arguments. `generate_rand_circuit`: `parametrize` argument. `generate_brickwall_circuit`: `include_1qubit_gates` argument.

### Changed

- **Breaking:** `controlled_mpo(mpo, k_ctrl, *, ctrl=1)` no longer takes `phys_reg` and `aux_reg`; the control qubit may now sit anywhere in the MPO.
- **Breaking:** `qpe_sample` and `qpe_first_stage` take `n_trotter_steps` instead of `dt`, and `qpe_energy` renames `n_steps` to `n_trotter_steps`. All three drop `run_simulation` / `write_gates`; use `qpe_gate_list` instead.
- **Breaking:** `set_search_window` returns `(E_max, evolution_time, global_phase)`: `E_const` is dropped and `E_max` is in physical energy units, including `hamiltonian.e_const`.
- **Breaking:** `robust_phase_estimation(hamiltonian, psi0, n_repetitions, n_trotter_steps, n_shots, *, t0=1.0, trotter_order=1, cutoff=1e-10, max_bond=None, rng=None, verbosity=0)`: `epsilon` replaced by `n_repetitions`, `sign_E0` removed, `n_steps` renamed, `trotter_order` default 2 → 1. The estimated phase is `E0 * t0`, and the returned list has length `n_repetitions`. Each phase now comes from a single ancilla-free overlap simulation instead of two Hadamard tests, which is more accurate at a given `max_bond`. `verbosity=1` prints the raw and refined phases; per-iteration progress moved to `verbosity=2`.
- **Breaking:** `rpe_get_hadamard_output` renamed `estimate_overlap_phase(psi0, unitary, n_shots, *, cutoff=1e-10, max_bond=None, rng=None)`; it takes a prebuilt unitary instead of a Hamiltonian and evolution time.
- **Breaking:** `rpe_distance` renamed `angular_distance`, now vectorized.
- **Breaking:** `rpe_update_theta(phi_m, theta_ref, m)` returns a single angle.
- **Breaking:** `build_hadamard_test_circuit(init_mps, unitary, phase_gate_angle, *, cutoff=1e-10, max_bond=None)` and `run_hadamard_test(init_mps, unitary, phase_gate_angle, n_shots, *, cutoff=1e-10, max_bond=None, rng=None)`: `U_gate` renamed `unitary` (a single gate or an iterable of uncontrolled gates), `theta` renamed `phase_gate_angle`, `seed` replaced by `rng`.
- **Breaking:** `Hamiltonian.get_U_exact` renamed `get_exact_unitary(evolution_time, *, phys_reg=None, controls=None)`; `get_trotter_step(dt, trotter_order, *, phys_reg=None)`. `data_reg` renamed `phys_reg`, defaulting to all qubits.
- **Breaking:** `shift_control_gates` returns a one-shot generator instead of a list.
- **Breaking:** `draw_layered_circuit` / `draw_layered_expval` replace `list_names` with `state_label`, `labels_1qubit` and `labels_2qubit`.
- **Breaking:** `two_qubit_rand_layer`: `parametrize` defaults to `False`.
- `ansatz_circuit_su4` uses `SU4SWAP` instead of quimb's `SU4`, so a small `param_scaling` starts close to the identity.
- `Hamiltonian.to_dense` and `Hamiltonian.get_exact_unitary` are faster for larger systems.
- Subpackages are reachable as attributes of `qpe_toolbox` without an explicit import, and are loaded on first access.
- `optuna` moved from core dependencies to the `recommended` extra.

### Removed

- `hyperoptimization` example and all QAOA code, including `brute_force_maxcut`, `compute_qaoa_contraction_costs` and `study_optimization_time_costs`.
- `start_ent` argument of `generate_brickwall_circuit` and `generate_rand_circuit`.
- `reverse` argument of `two_qubit_nn_layer` and `two_qubit_rand_layer`: it only changed the order in which overlapping gates were applied.
- Unused helpers `count_gates_qft_swapped`, `make_fermionic_hamiltonian_auto` and `add_creg_mpo`.

### Fixed

- `controlled_mpo` checked the wrong site, so `run_qpe_lcu_walk_operator` with `m_ph=1` raised `ValueError`.
- `draw_layered_expval`: two-qubit layer labels were indexed in the opposite direction to single-qubit ones.
- `draw_layered_circuit` / `draw_layered_expval`: unlabelled diagrams drew `['']` next to every qubit.
- `run_hadamard_test` with `n_shots=EXACT` did not normalize by the state norm, so a truncated MPS gave a biased phase.

## [1.1.0] - 2026-04-02

### Changed

- misc documentation improvement.
- `qiskit-aer` switched from test group to core dependency.
- `kahypar` switched from core to optional dependency.
- `cotengrust` added as optional dependency.

## [1.0.0] - 2026-03-18

### Added

- Initial public release of `qpe-toolbox`.
- `circuit` module: `quimb` circuit construction, parametrized circuits, QAOA, gate counting, serialization, and plotting.
- `hamiltonian` module: `Hamiltonian` class, spin models, `pyscf` interface for molecular chemistry, fermionic encodings via `openfermion`.
- `estimation` module: textbook and robust QPE variants, LCU walk operators, block encoding, QFT, Hadamard test.
- `tensor` module: MPS/MPO utilities beyond what `quimb` provides natively.
- Sphinx documentation deployed to GitHub Pages.
- Full test suite with ≥ 70 % branch coverage.
- CI/CD workflows for testing and PyPI publishing.

[Unreleased]: https://github.com/Quobly/qpe-toolbox/compare/v1.2.0...HEAD
[1.2.0]: https://github.com/Quobly/qpe-toolbox/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/Quobly/qpe-toolbox/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/Quobly/qpe-toolbox/releases/tag/v1.0.0
