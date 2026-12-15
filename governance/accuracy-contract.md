# The accuracy contract (family-wide)

**A stand's offspring production and fitness are held to about 1% of their converged values, and a relative difference below about 1e-4 is not real.** Daniel Falster decided both figures on 2026-12-15. Every tolerance in the family and every number a test holds is set from them, and they change only by a maintainer's decision recorded here.

## What is held

The figure covers a stand's `offspring_production`, its net reproduction ratios and the invasion fitness from `run_mutant()`, for whatever [`support-tiers.md`](support-tiers.md) lists as supported, at the default `Control` with the node schedule refined (`refine_schedule = TRUE`). Stand totals over the same size distribution, such as leaf area and biomass, inherit it. The error is relative, against the same run with its tolerances tightened until the output stops moving.

The floor matters as much as the figure. A run is built from adaptive steps and stopped iterations, so where a step lands or a solve stops moves the output a little, and that movement is noise. Two results from different builds, platforms or settings that are closer than 1e-4 are therefore the same result, and no snapshot, benchmark or comparison may treat them as different; only an identity test, below, asks for more.

## The budget, level by level

The model is a stack of nested solves, so the 1% is shared among them. An inner level receives less than the level outside it, because everything above it sees its error.

| Level | Share of the 1% | Default that delivers it | Set in |
|---|---|---|---|
| Leaf solve | None: run to rounding | `collar_root_tol = 1e-12`, `ci_root_tol = 1e-13` | `phylloptim`, `inst/include/phylloptim/leaf.hpp` |
| ODE | 1e-4 | `ode_tol_rel = ode_tol_abs = 1e-5`, in the RMS norm | `plant`, `src/control.cpp` |
| Node schedule | 5e-3 | `schedule_eps = 2e-2`, with refinement on | `plant`, `src/control.cpp` |
| Seed-rain fixed point | 1e-3 | `equilibrium_eps = 1e-5` | `regnans`, `R/community_demography.R` |

The remaining 4e-3 or so is headroom for what the table leaves out, such as quadrature over the crown. Two rules govern any tolerance it does not name.

**A solve whose result is differenced or differentiated runs to rounding and takes no share.** The leaf solve sits inside every rate, so where it stops appears to the ODE as roughness and to a gradient as error. For the same reason `offspring_height_tol` is 1e-12: fitness magnifies that root-find's error by an elasticity of about 250 in FF16. (`GSS_tol_abs` and `ci_abs_tol`, both 1e-3 on `Control`, are not the leaf's tolerance; they reach only the golden-section fallback and the Medlyn route.)

**No solve stops tighter than the noise of the level inside it.** An iteration over runs that each choose their own steps and schedule inherits their noise, so its tolerance is no tighter than the floor unless the schedule is frozen for the iteration, as regnans freezes it within each round of TF24's Newton solve.

## Three kinds of numeric test

Every numeric expectation is one of three kinds, and its kind sets its tolerance. All three run on every platform.

| Kind | Compares | Held to |
|---|---|---|
| Identity | Two routes to one number within a build: a replay against its run, one thread count against another, an option that should change nothing, a conserved total | Identical, or rounding (1e-12 at most) |
| Accuracy | A result against an independent reference: an analytic solution, a second implementation, the run at `control_accurate()` or tighter, a finite difference for a derivative | The budget: the share of the level under test, or 1e-2 for a stand output at the default `Control`; for a derivative, the measured error of the difference |
| Regression snapshot | A result against numbers recorded from an earlier build | 1e-4 relative for anything a stand run produced. For a solve run to rounding, the largest difference measured between platforms, with headroom, as phylloptim's golden file does. Never tighter |

A snapshot shows that a number moved and not that it was right, so a test is better written as an identity or an accuracy test where it can be.

**A test that forces reference values to be regenerated is loosened to this contract in the same pull request.** That pull request says which kind the test is and gives it that kind's tolerance. Tests move as they are touched and not in a sweep. A snapshot that moves by more than its tolerance is a real change: the pull request explains it, and [`release-playbooks.md`](release-playbooks.md) §3 applies if a model's outputs changed for the same inputs.

## Where the code stands

On a local build of plant's `develop` (2026-12-15, macOS arm64, one species), the ODE level costs FF16 2e-6 and the refined schedule costs FF16 1.4e-3 and K93 5e-4, against the tightest run tried. Without refinement the default schedule costs FF16 9.6e-3, the whole budget, which is why the figure is stated for a refined schedule. Four things are not yet in line: TF24 is unmeasured, and its `ode_tol_scale_soil = 3` is recorded only as moving offspring by under 1%; plant's default baseline is held to 1e-12 on macOS arm64 alone; regnans iterates FF16's seed rain to 1e-5 while refining the schedule at every run, which is tighter than the floor; and many expectations are far tighter than their kind allows. The gate in plant's CI, the second pull request in [the December 2026 review](../reviews/2026-12-family-review.md), measures every supported model and replaces the baseline, and the rule above retires the rest.
