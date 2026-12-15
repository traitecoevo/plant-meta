# Supported and experimental (family-wide)

Every model and every way of running one is in one of two tiers. Daniel Falster decided the lists below on 2026-12-15, following [the December 2026 review](../reviews/2026-12-family-review.md), which found that each new mode multiplied the combinations of model, runner, gradient route and events that all had to be right at once.

## What the tiers mean

**Supported** means the family stands behind the numbers. A supported model on a supported runner is held to [the accuracy contract](accuracy-contract.md), is run by the gate in plant's CI, and is what the guides and the release describe. A numerical defect there is a bug and is fixed when it is found.

**Experimental** means the code is exported and tested and can be used, but it is not held to the contract's figure, its interface may change without migration notes, and its results should be checked before they are relied on. A numerical issue there is triaged and not fixed on discovery. Two questions decide it: does a planned analysis need this, and does the issue move a supported output by more than the contract's budget? If the answer to both is no, the issue is recorded and left.

A run is supported only when its model and everything it uses are supported. TF24f on the deterministic runner, or FF16 on a landscape, is experimental.

## Models

| Model | Tier | Why |
|---|---|---|
| FF16 | Supported | The published model, used by every downstream package, with almost no numerical fixes of its own since August 2026 |
| K93 | Supported | The smallest complete model, equally stable, and the one plantpress and the guides use beside FF16 |
| TF24 | Supported | The model the science is waiting on: all three of fieldtrial's parameter sets are TF24. It is also where most of plant's numerical fixes sit, so supporting it is a commitment to bring it to the contract, not a statement that it already meets it |
| TF24f | Experimental | TF24 with a plastic hydraulic operating point carried as a state. No parameter set uses it |
| TF24t | Experimental | TF24 with leaf thermal damage and acclimation. No parameter set uses it |
| TF24w | Experimental | TF24 with a private soil column for each cohort. No parameter set uses it |

## Ways of running

| What | Tier | Where |
|---|---|---|
| The deterministic run with adaptive steps, on the node-introduction schedule and with patch-age weighting | Supported | `run()`, `scenario()`, `tidy()` |
| Schedule refinement | Supported | `run(refine_schedule = TRUE)` |
| Resuming a run from an exported state | Supported | `run(from = )`, `export_patch_state()`, `set_initial_state()` |
| Threads | Supported | `run(threads = )` |
| Invasion fitness by replaying a recorded resident | Supported | `run_mutant()` |
| Event actions | Supported | `harvest()`, `rainfall_pulse()`, `resource_pulse()`, `climate_extreme()` |
| The seed-rain equilibrium | Supported | regnans's equilibrium solve, for FF16 and TF24 |
| Stand gradients, for every model | Experimental | `stand_gradient()`, `node_census_gradient()` |
| The stochastic runner | Experimental | `run(method = "stochastic")` |
| Landscapes | Experimental | `landscape()`, and the landscape graph of [plant #916](https://github.com/traitecoevo/plant/pull/916). The graph is not held to finite patches: under a partial disturbance its offspring production and mean height differ from theirs by several standard errors (decided 2026-12-16) |
| The continuous patch | Experimental | `Control(absorb_epsilon = )`, `run_until_converged()`, `fixed_point_fitness()`, and [plant #944](https://github.com/traitecoevo/plant/pull/944) |
| Fixed-step Euler | Experimental | `Control(fixed_time_step = )` |
| PPA shading | Experimental | `Control(shading_model = "ppa")` |

Three of these deserve a word of reasoning. Gradients are experimental although regnans uses them, because they are the largest thread of numerical fixes and still refuse some rows; regnans differences whatever plant does not supply. The stochastic runner models a finite stand whose mean differs from the deterministic stand by design, so the contract's 1% does not yet say what it should be held to. Event actions are supported because a replay carries every action of the residents' run, so invasion fitness under events has a tested route; the gate in plant's CI therefore has to include a harvest and a pulsed-rain case. `run_mutant()` still refuses a harvest or climate extreme aimed at one species, which is a refusal and not a defect.

## Not yet tiered

Some things were not part of the decision, and each is settled here when it first matters:

- how TF24's soil is stepped (`ode_soil_substep`, `control_tf24()`), which is an open design question in the review;
- shading models other than a model's default and `ppa`;
- what odelia and phylloptim offer on their own, beyond the paths the supported models call, which are supported with those models;
- regnans beyond the seed-rain equilibrium, and plantpress.

## Moving between tiers

A model or runner becomes supported by a maintainer's decision, recorded on this page with its date. The evidence expected is that it passes the gate in plant's CI, that it has an accuracy test against an independent reference at the contract's budget, and that a guide describes it. A supported item that cannot be brought to the contract is moved to experimental in the same way, and the reason is recorded. While new capability is held until the family is released, nothing new is added to either list.
