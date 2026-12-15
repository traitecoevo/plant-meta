# Family review, December 2026: the user's side, and why numerical fixes keep coming

Reviewed 2026-12-15 across `odelia`, `phylloptim`, `plant`, `regnans`, `plantpress` and `overstorey`, at the heads of their default branches on that day. This page records what was found, what was decided, and the order of work that follows from it. It is the plan of record for that work until the items are filed as issues; when they are, link them here and let the issues carry the detail.

## Summary

From a user's side the family is strong underneath and weak at the door. The model, the derivations and the top-level verbs are good, but there is no released, installable, citable set of the family, the front pages do not say who each package is for, and the documentation stops where the last three months of capability begin.

About a third of merged work since August has been numerical repair. The fixes are not scattered bugs: they come from gradients and new modes being layered onto a stack of nested solves that has no stated accuracy target, that is tested against numbers far tighter than its own tolerances, and that is never run on realistic cases before a change merges. The remedy is therefore a written accuracy contract, a gate in CI that resembles real use, and a release of what exists before more capability is added.

## Decisions

Daniel's response to the suggestions below, on 2026-12-15, was that he likes all of them. They are recorded here as adopted in principle. Two points were left for him to confirm, because each constrains other work, and he decided both on 2026-12-15. The accuracy figure is about 1% on a stand's offspring production and fitness, with relative differences below about 1e-4 treated as noise ([`governance/accuracy-contract.md`](../governance/accuracy-contract.md)). FF16, K93 and TF24 are supported on the deterministic runner, with schedule refinement, resumed runs, threads, event actions, invasion fitness from `run_mutant()` and regnans's seed-rain equilibrium; TF24f, TF24t, TF24w, stand gradients, the stochastic runner, landscapes, the continuous patch, fixed-step Euler and PPA shading are experimental ([`governance/support-tiers.md`](../governance/support-tiers.md)). Because event actions are supported, the gate in the second pull request below has to include a harvest and a pulsed-rain case.

**New capability is held until the family is released** (decided 2026-12-15). Until the release in the last pull request below is tagged, no new model, process, runner or analysis is started in any family repo, and the open capability epics stay parked. Work that continues: the ten pull requests below, fixes to what exists, documentation, and the two capability pull requests already open in plant (#916 and #944), which finish on the conditions given for them at the end of this page.

**TF24's soil-water coupling is fixed before the release** (decided 2026-12-16). [plant #954](https://github.com/traitecoevo/plant/issues/954) records that in dry summers the explicit coupling between root uptake and the soil holds TF24 runs at one-day steps for stability, not accuracy, which Daniel judged disabling for real use. So the release ([plant #955](https://github.com/traitecoevo/plant/pull/955) and what follows it) waits for the fix, and the soil design question below moves ahead of the release rather than after it. A prototype that carries uptake's dependence on soil water into odelia's soil substeps (design A, with the full 5x5 matrix) cut fieldtrial's alpine ash from 18,415 to 7,915 attempts with offspring within 0.03% of a tight reference; its patch and scripts are kept outside any repo until the fix is built. The fix touches odelia as well as plant, so odelia needs a release after 0.13.0 and plant 3.0.0 pins that one; it moves TF24 numbers by more than the contract's 1e-4 snapshot tolerance, so it carries a TF24 re-bless, and whether it bumps TF24's scientific version is Daniel's call. The fix is built as design A, with H taken from the leaf's analytic derivative rather than by differences, in [odelia #121](https://github.com/traitecoevo/odelia/pull/121) (merged and tagged v0.13.1 on 2026-12-16, so plant 3.0.0 and #955's pins move to 0.13.1) and [plant #956](https://github.com/traitecoevo/plant/pull/956). On alpine ash a run takes 7,921 attempts, is within 0.1% of the reference, and finishes in 1.65 times less wall time; a run that never substeps the soil is unchanged bit for bit. No TF24 stand snapshot in plant's suite moved; only the Control snapshot gained the new field. Two limits are part of the decision. The stand gradient refuses a run whose soil substeps took the slopes, because it would hold them fixed while they move with every trait (1 to 4% off a pinned-step difference), so a run to be differentiated sets `ode_soil_uptake_response = FALSE` and pays the old cost; differentiating them needs the leaf's second derivatives ([plant #957](https://github.com/traitecoevo/plant/issues/957), not needed for the release). TF24's scientific version is not bumped (Daniel, 2026-12-16). And a soil-side (rhizosphere) resistance, the report's third formulation, is a model change that stays a follow-up after the release, not part of this fix.

One conclusion is a decision not to do something: **odelia is not to be replaced by an external integrator.** Its own fixes were about a dozen commits, mostly already paid, and most of the churn is specific to the model, so no library would remove it. The open question in odelia is narrower, namely how the stiff soil subsystem is stepped.

## Order of work

The work is batched as about ten pull requests, one per repo and purpose, because the limit is the maintainer's reading time and not the number of changes that can be made. The first two stop the churn at its source and come first; the last is the release.

| # | Repo | One pull request that does | Depends on |
|---|---|---|---|
| 1 | plant-meta | The accuracy contract, the supported and experimental tiers, and a family CONTRIBUTING page. **Done**: [`accuracy-contract.md`](../governance/accuracy-contract.md), [`support-tiers.md`](../governance/support-tiers.md), [`CONTRIBUTING.md`](../CONTRIBUTING.md) | Nothing |
| 2 | plant | The gate on real use: the robustness sweep and the fieldtrial attempt-count harness on a CI schedule with thresholds, fused multiply-add off, a check that fails on a new clamp in rate code, and one cross-platform baseline held to the contract's tolerance. **Done**: [plant #949](https://github.com/traitecoevo/plant/pull/949), merged 2026-12-15, whose first comment has the contract's three measurements. Nothing regressed. The contract now holds invasion fitness in the terms an analysis uses it in, and the default `Control` meets it everywhere but TF24's selection gradient, about 5% out, which the gate records | 1 |
| 3 | plant | Surface and help: internals unexported, the cross-package name clashes resolved, examples on the most-used help pages, a real `Control` page, and the README. **Done**: [plant #953](https://github.com/traitecoevo/plant/pull/953), merged 2026-12-15 with `Leaf` unexported (phylloptim's binding lacks twelve of its members, so plant's own stays reachable as `plant:::Leaf`) and the registry named `plant_registry()` | Tiers from 1 |
| 4 | odelia | README, a methods and references article, a citation file, the duplicate setters unexported, and a plant job in CI. **Done**: [odelia #119](https://github.com/traitecoevo/odelia/pull/119), odelia 0.13.0; the non-Claude review was not run, as no such model was available on the day | Nothing |
| 5 | phylloptim | README with an install line, a citation file, and a plant job in CI. **Done**: [phylloptim #296](https://github.com/traitecoevo/phylloptim/pull/296); the plant job runs plant's leaf and TF24 test files against the pull request's phylloptim | Nothing |
| 6 | regnans | plant pinned by tag, `trait_matrix` renamed, the README's `@v1.0.0` line removed, and one worked example from a plant run to an attractor | 10 for the tag |
| 7 | plantpress | plant pinned by tag, and one worked example | 10 for the tag |
| 8 | overstorey | The family page, an install block for the whole set that leaves one known plant in the library, a "start here" path and "which model should I use"; every guide names the packages it uses and calls no internal function. **Done**: [overstorey #62](https://github.com/traitecoevo/overstorey/pull/62), merged 2026-12-15. The follow-up that moves overstorey's plant pin past #953 and replaces the names it unexported is on branch `plant-953-repin`, with no pull request yet; it is opened once plant is tagged `v3.0.0`, pinned to that tag, so the TF24 pages render once against the released model | 3 for names |
| 9 | overstorey | Guides for a failed or slow run, events, and stochastic runs. **Done**: [overstorey #63](https://github.com/traitecoevo/overstorey/pull/63), merged 2026-12-15; its three guides first execute on `plant-953-repin` | 3 for names |
| 10 | plant | The release: `develop` to `master`, migration notes, the reference site, then tags on odelia, phylloptim and plant; regnans and plantpress are tagged once 6 and 7 pin to plant's tag. **Started**: phylloptim `v0.42.4` is tagged (2026-12-16), odelia is at `v0.13.1` (the #954 fix, [plant #956](https://github.com/traitecoevo/plant/pull/956)), and the release is plant **3.0.0** (decided 2026-12-16); [plant #955](https://github.com/traitecoevo/plant/pull/955) sets the version and pins phylloptim by tag beside odelia's, then `develop` goes to `master` by a merge commit, not a squash | 1 to 5, 8; not #916 or #944 (decided 2026-12-16) |

Two choices keep the list this short. **The tests are not re-based in a sweep.** The contract becomes a rule instead: when a test forces reference values to be regenerated, that test is loosened to the contract's tolerance in the same pull request, so the tight pins retire as they are touched. And the guides on gradients and fitness, the regnans algorithms page and the plantpress gallery wait until after the release. plant #916 and #944 are already open and are not counted.

Three design questions are deliberately outside this list, because each is a project of two to six weeks that should begin with a design session and follow the release: stepping the stiff soil subsystem implicitly (since moved ahead of the release, above), making the leaf solve smooth and stateless with a tolerance tied to the ODE's, and one driver for run, replay and gradient. Soil comes first of the three, since it is the measured cost in fieldtrial runs.

## Part 1: the user's side

### What works

The top-level verbs in plant (`run()`, `scenario()`, `tidy()`, `landscape()`) are intuitive. The theory pages in overstorey derive the size-structured model, the characteristic method, the stepping, the canopy and the TF24 leaf and soil equations, and phylloptim's `the-models` vignette does the same for the leaf. regnans and plantpress call only exported plant functions, so the R-level hand-offs are clean.

### What a newcomer meets

**The packages do not yet connect as one thing.** plant's default branch is `develop` and its last release is v2.0.0 from February 2021, which predates odelia and phylloptim. `develop` pins odelia exactly by tag and phylloptim exactly by commit, and it changed one of those pins in 27 commits between October and mid-December. regnans follows `plant@develop` unpinned, and plantpress pins a plant commit that is already behind. regnans and plantpress have no tags. The install guide installs plant alone and offers `@v2.0.0`; the plant and regnans READMEs offer `@v1.0.0`, a tag regnans does not have. Four names are exported by two packages each: `trait_matrix` by plant and regnans, and `Leaf`, `model_registry` and `registry_values` by plant and phylloptim. No page explains what each package is for and how they fit; overstorey's front page and guide index do not mention odelia, phylloptim, regnans or plantpress. plant's reference site is deployed from `master`, so it shows the 2021 interface.

**The pitch is buried.** plant's README does not say what is new since the 2016 paper and opens with a caveat. odelia's opens on a feature list and a demonstration system, and the reason to choose it over deSolve or CVODE arrives late. phylloptim's runs to 667 lines across R, C++, Python and benchmarks, and has no R install line. Only plant has a citation file, and it cites the 2021 release.

**The documentation covers the 2016-era core and little beyond it.** In plant, 24 of 95 help pages have examples, and `run`, `scenario`, `base_parameters`, `add_strategies`, `fixed_point_fitness` and `stand_gradient` are not among them. `Control` is a generated stub with no fields, units or defaults. No guide covers stochastic runs, landscapes, events, gradients and fitness, the choice between FF16, K93, TF24, TF24f, TF24t and TF24w, or what to do when a run fails or is slow. regnans and plantpress have no vignette. Two pages are already wrong: the models index counts five models and omits TF24w, and the calibration guide says the fitness functions have left plant.

**The numerical machinery is less documented than the model.** odelia's error-control rule, stiff stepper, event location and substepped coupling are described in NEWS and source only, as are stand gradients in plant and the solvers in regnans.

**The exported surface is wider than a user needs.** plant exports 115 names, including quadrature and schedule classes, 24 model-class names, a pipe, a colour helper and old entry points. In odelia, 26 of 36 exports are procedural setters that duplicate the R6 classes. regnans exports 65 names, among them four toy harnesses. Names drift within packages too: `Control` beside `control()`, `census` beside `stand_census` and `node_census`, three `seq_*` helpers, and model codes used as prefixes in four styles.

**It is not clear how to get involved.** No repo has a CONTRIBUTING file or a code of conduct, and there is nowhere to ask a question. The rules exist, but in `AGENTS.md` files and in this repo's governance pages, which are written for the core team and its agents.

### What happened when the instructions were followed

The published instructions were then followed literally in an empty R library: `guides/install.qmd`, the code of the `first-individual`, `patch-dynamics` and `emergent-properties` guides, and the regnans and plantpress READMEs.

**Each install silently replaces plant.** Because every package names its own plant in `Remotes`, a newcomer who follows the instructions in order is moved to a different plant at each step, and nothing says so.

| Step | plant left in the library | odelia |
|---|---|---|
| Install plant | Head of `develop` | 0.12.10 |
| Install fieldtrial, as the install guide instructs | `b85beb26`, the commit fieldtrial pins | 0.12.10 |
| Install regnans, as its README instructs | Head of `develop` again, since regnans follows `plant@develop` | 0.12.10 |
| Install plantpress, as its README instructs | `efc4b49a`, the commit plantpress pins, 11 commits behind `develop` | Downgraded to 0.12.7 |

The newcomer therefore ends on an older plant and an older odelia than the ones first installed. regnans still loaded afterwards, but the user cannot tell which plant is running. Only plantpress's README warns of the replacement. This is the plainest case for releasing the family as a set and pinning on tags.

The smaller stalls were these. The first guide calls `deSolve::lsoda()` without saying to install deSolve, which is not among plant's dependencies, and ggplot2 was missing when a later chunk needed it. Three guides (`emergent-properties`, `patch-dynamics`, `initialising-a-patch`) call the internal functions `plant:::trapezium` and `plant:::pad_list_to_array`. `emergent-properties` runs but warns four times that labels were truncated. The regnans README has install lines and no first example, and a guessed first call failed.

What worked is worth recording too. The install guide's check passed, and all three guides ran in full once deSolve and ggplot2 were installed, each in about a second. plantpress's first example ran in 15 seconds and wrote a stand report, peaking at 5.7 GB of memory. A first install of plant, odelia, phylloptim and fieldtrial from source took 8.7 minutes, most of it CRAN dependencies, with a further 3.4 minutes for regnans and 76 seconds for plantpress.

### Suggestions, in order of value

1. Release the family as a set: tag all five packages together, pin on tags only (fieldtrial's pin included), and add a CI job that installs the set into an empty library, runs the first guide, and fails if any later install changes the plant already there.
2. Write one family page with a diagram, put it on overstorey's front page and link it from every README, with a "start here" path and a "which model should I use" page.
3. Rewrite the plant, odelia and phylloptim READMEs to one screen each: who it is for, why this and not the alternative, a short quickstart, where to go next.
4. Put examples on the twenty most-used help pages, and generate a `Control` page (field, meaning, unit, default, when to change it) from the source so that it cannot drift.
5. Cut the exported surface and resolve the four name clashes.
6. Fill the guide gaps in the order users meet them: diagnosing a failed or slow run, events, stochastic runs, gradients and fitness, a regnans walk from a plant run to an attractor, a plantpress gallery. A guide becomes part of the definition of done for a capability PR.
7. Add a methods and references article to odelia, citation files to odelia, phylloptim and regnans, and an algorithms page to regnans.
8. Add a family CONTRIBUTING page and a questions route, short and written for a newcomer, linking to the governance detail.
9. Deploy plant's reference site from `develop`, and render overstorey's guides against the released set in CI so that a stale page fails.

## Part 2: why numerical fixes keep coming

### What the record shows

Counting from commit subjects, numerical fixes, guards, re-tolerancing and regenerated reference values make up 62 of 206 plant commits since August, 54 of 175 in phylloptim and 12 of 50 in odelia. Across the six repos since September, 140 of 403 commits are numerical, 93 are refactors, 75 add capability and 26 are user documentation. In plant the fixes sit in the TF24 family (about 39%), the shared solver and schedule (34%) and gradients (19%); FF16 and K93 have almost none of their own. Fixes add complexity, as refusals, counters, floors and options, about twice as often as they remove it. Nearly every defect was found downstream, by fieldtrial, regnans, plantpress or plant's use of the libraries, and not by the tests of the package that had it.

### Five causes

1. **Gradients were retrofitted onto a model built to run forward.** Whole-run reverse-mode differentiation needs every rate to be at least once continuously differentiable and the run to replay exactly. The model had clamps, `min` and `max`, hard bounds, events and hand-set shut states, and each became a defect once differentiated. This is the largest thread in both plant and phylloptim.
2. **The model is a stack of nested approximations with no shared error budget.** The leaf optimum is a root-find inside every ODE rate, the ODE sits inside node refinement, which sits inside a seed-rain fixed point, with attractor solves and gradients on top. Each tolerance was set by hand and moved on its own, so the stopping noise of an inner solve appears to the level above as roughness.
3. **The regression check is tighter than the numerics it guards.** plant's solver tolerance defaults to 1e-5, yet about 190 test lines hold values to 1e-10 or tighter and the default baseline is held to 1e-12 on one platform. Used as the regression check, such numbers turn each legitimate improvement into a round of regenerating reference values, and turn platform rounding into apparent bugs; fused multiply-add alone was met four separate times.
4. **TF24 has non-smooth forms and a stiff soil that is stepped explicitly.** [`governance/model-robustness.md`](../governance/model-robustness.md) states the right rules, but they are prose that no test or CI job enforces, and they reached practice only in mid-November.
5. **Nothing that resembles real use runs before a merge.** The robustness sweep is opt-in and no workflow turns it on, the fieldtrial harness is a script, and odelia and phylloptim changes are never run against plant before they merge.

Behind all five is pace. plant merged 133 pull requests in November, and capability arrived faster than it was hardened; each new mode multiplies the combinations of model, runner, gradient route and events that must all be right.

### Is the effort in the right place?

Roughly a third of the effort adds capability and refactors around it, a third repairs the numerics of that capability, and about 6% goes to what a user reads. plant has not released since 2021, and every open plant issue is internal or new capability. The science this serves, calibrated TF24 at field sites and trait evolution, needs a frozen, validated, citable model more than it needs the next mode. The fixing has mostly been the right work done at the wrong level, symptom by symptom and without a stated standard, and the mix has been short on consolidation and release.

### Suggestions, in order of value

1. **Write the accuracy contract and re-base the tests on it.** One page here: which outputs matter and to what accuracy (stand offspring production and fitness to about 1% is the figure already in use), and the tolerance each level receives from that budget. Every numeric expectation is then one of three kinds: an identity, which stays tight; accuracy against an independent reference, held to the budget; or a regression snapshot, held to a few times the solver's tolerance on every platform. Tests move to those kinds as they are touched, not in a sweep.
2. **Gate on real use**, as in the second pull request above.
3. **Declare a supported core and an experimental tier.** A numerical issue in the experimental tier is triaged against whether a planned analysis needs it and whether it moves an output by more than the budget, and is not fixed on discovery.
4. **Hold new capability until the family is released.** One exception, decided 2026-12-16: TF24's soil water, which is recent and is costing the most time, is open to redesign, both the column and its coupling to root uptake. On fieldtrial's alpine ash set the solver holds November to April to one-day steps at the stability edge of that coupling, so the aim is a soil that responds smoothly at the step the plants need.
5. **Enforce the robustness rules mechanically**: a check that fails on a new clamp in rate code unless it is on the allow-list, and a sweep of automatic against finite-difference derivatives across the parameter range as the test that a model is differentiable.

## The open pull requests in plant

[plant #916](https://github.com/traitecoevo/plant/pull/916) reuses the core runner well, but it is a second numerical system on top of it, with its own approximation settings, a fixed point and a hand-mirrored adjoint. The emergent graph is checked against plant's patch-age run and against analytic chains, and one declared-graph test compares a class share with finite patches to 10%. No test yet compares a forking, merging graph's output with the mean over finite patches, or shows convergence as the graph's settings tighten, and a seed rain that fails to converge raises a warning where it should raise an error. The recommendation was to merge it as experimental once those two tests exist and non-convergence is an error, and to split it only if the graph and the patches turn out to disagree.

Non-convergence is now an error. The comparison was measured and the two do disagree under a partial disturbance: leaf area agrees, but offspring production drifts away from the finite patches as the graph's settings tighten, and mean height sits about 4% low, because FF16's default merge columns leave height out (numbers in the [conditions comment on #916](https://github.com/traitecoevo/plant/pull/916)). **Daniel decided on 2026-12-16 to merge #916 as experimental without that accuracy test**, with the measured gap stated in the graph's help and in [`support-tiers.md`](../governance/support-tiers.md), and to give the declared graph the emergent graph's "does not persist" check, so that a species dying out is reported as such and not as an unconverged seed rain. The release does not wait for #916 or #944, and both merge after it (Daniel, 2026-12-16), so they go out in the release after 3.0.0. Each adds NEWS lines, which must move into a new `## plant (development version)` block above 3.0.0's when the branch is brought up to date with the released `develop`.

[plant #944](https://github.com/traitecoevo/plant/pull/944) is sensibly limited to fully dispersed offspring. Because it is a second route to fitness beside `run_mutant()`, it should carry a test that the two routes agree on a plain patch.

## How the review was done, and its limits

Twelve narrow, read-only reviews by AI agents, one question each, with the specific claims above checked by hand against the files; one reviewer claim that did not hold was dropped. A thirteenth agent then ran the install guide, three guides and two READMEs in an empty library, and its findings were checked against the guide text and the library it built; it did not test the tagged-release install or the later plantpress examples. Commit categories come from subject lines, so shares are good to a few points. Judgements about naming are opinions. The assessment of #916 is a read of its design that reproduced none of its numbers.
