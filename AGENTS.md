# plant family — cross-package orientation

This file is the **single source of truth** for cross-package, organisational knowledge in the
plant family. `CLAUDE.md` defers to this file so the same content serves every agent and tool.

It is authoritative **only for cross-package concerns**. Anything that lives entirely inside one
repo (how a function works, local build quirks) belongs in that repo's own `CLAUDE.md`/`AGENTS.md`,
not here.

> ⚠️ **Drift caveat.** This is hand-maintained prose, not generated from the code. Treat it as a map,
> not as ground truth. Before you rely on a specific file path, function name, artifact version, or
> dependency edge, **verify it in the relevant repo** — the repos move faster than this document.
> If you find drift, fix it here in the same change.

---

## The family (scope)

This document and the governance in `governance/` are scoped to the **plant family**, a subset of
the `traitecoevo` org. The org hosts other, unrelated families (e.g. the AusTraits trait-data stack,
governed by its own [`austraits-meta`](https://github.com/traitecoevo/austraits-meta)) — nothing here
applies to them.

The family is **hub-and-spoke around `plant`**, not a linear pipeline. `plant` is the core model;
everything else either builds on it, calibrates it, caches its runs, visualises it, documents it, or
applies it to a research project.

**Model-core packages** (the focus of this repo):

| Repo | Kind | Owns |
|------|------|------|
| `plant` | R + C++ package | The core **individual-based, size- and trait-structured forest demography model** (FF16 physiology, the SCM solver, patch/metapopulation dynamics, invasion fitness). The hub. |
| `odelia` | R + C++ (header-only) package | A standalone **ODE solver with automatic differentiation** (adaptive RK4-5), spun out of `plant`'s solver. The next-generation `plant` core links against it. |
| `phylloptim` | R + C++ (header-only) package | **Leaf gas exchange, hydraulics and leaf optimality**, extracted from `plant`'s TF24 strategy. FvCB photosynthesis coupled to an explicit soil→root→stem→leaf transport path, with the operating point chosen by profit maximisation. Home for several stomatal optimality models sharing one numerical core (they differ only in λ(state)); optimum Vcmax and optimum leaf lifespan are planned on the same machinery. **Was `leaf` / `leaf_cpp` until 2026-08-05** — `leaf` is taken on CRAN and `leaf_cpp` is not a legal R package name. |
| `standflammability` | R + C++ (header-only) package (private) | **Stand flammability**: how a stand's vertical and horizontal structure sets its fire behaviour (canopy wind, surface fire, plume, flame radiation, leaf heating and ignition), in a vertical column and a 3-D voxel grid. Projects `plant` cohorts onto a leaf-area-density profile; its `ROADMAP.md` plans it as the fire component of `plant`, with fire hazard and severity feeding back through patch age. Has an adapter from classic FRaME (`framecpp`, outside the family). **Was `pyrophys` until 2026-12-14.** |
| `regnans` | R package | **Community assembly + trait evolution** on top of `plant` (selection gradients, equilibria, stochastic/fitmax assembly). The fitness/equilibrium machinery was moved here out of `plant`. |
| `logpile` | R package | A **content-addressed cache** for expensive, deterministic `plant` simulations — built for simulation-based calibration. |
| `phytofile` | `targets` project (private) | The **evidence register** for calibrating `plant`: data that can inform `plant`'s parameters or test its predictions, each with code to fetch and clean it, a report, and a recorded role (default, prior, fit, test or adequacy). Not an R package and no longer the MCMC calibrator; the 2014–2017 code is archived as `traitecoevo/phytofile-2016`. Depends one way on `plant` and `fieldtrial`. Rebuilt 2026-11-29. |
| `fieldtrial` | R package | **Known parameter sets, trait trade-offs and environmental drivers** that set up `plant` runs: named species × site sets with provenance, the recommended trait → parameter trade-off functions (moved out of `plant`, which keeps a frozen testing copy), and adapters from climate products (AGCD, FLUXNET Shuttle, WorldClim, CRU TS) to the daily drivers `plant` reads. Imports `plant`; `plant` never imports it. Scaffolded 2026-11-09. |
| `plant-parameter-calibration` | calibration runs (private; documents only so far) | The **calibration runs**, "the science behind `fieldtrial`": the fits that produce the fitted values in `fieldtrial`'s parameter sets, against `phytofile`'s evidence. Depends on `plant`, `fieldtrial` and `phytofile`; `fieldtrial`'s sets cite its calibration records. Created 2026-12-12. |
| `plant-meta` | this repo | Cross-package knowledge + governance (labels, board, playbooks). |

**Docs / visualisation:**

| Repo | Kind | Role |
|------|------|------|
| `overstorey` | Quarto site | The **narrative documentation** for `plant` (guides, theory, a version-pinned notebook). The API reference stays on `plant`'s pkgdown site. |
| `plantpress` | R package | **Figures of `plant` runs.** Today a three.js 3D stand viewer of FF16 runs; its `PLAN.md` adds 2D figures and stand reports for FF16, TF24 and K93, taking over `plant`'s plotting functions. Renamed from `standViz` on 2026-11-16. |

**Applications / research projects** (in board #5 scope, outside the model core):

| Repo | Kind | Role |
|------|------|------|
| `floracle` | (nascent) | **Forecasting with the `plant` model.** Currently an empty repo; planned forecasting layer. |
| `mulgafutures` | project tracker (private) | ARC Linkage **project-delivery tracker** (mulga carbon-farming forecasts). WP3 calibrates/extends `plant` to mulga stands. Has its **own project board and a bespoke manuscript/work-package label taxonomy** — see the governance note below. |
| `mulga_plots_data` | data (private) | **Field-plot data** for the mulga project; feeds calibration. |

> **Governance scope (decided 2026-06-28):** the shared label taxonomy applies to the model-core,
> docs, and viz repos plus `floracle`. **`mulgafutures` is deliberately excluded** — it is a
> project-coordination repo with its own board and a deliberate bespoke taxonomy (work packages,
> draft stages); imposing the generic set there would be disruptive. `mulga_plots_data` is a private
> data repo applied only if it gains a real issue workflow. There are **no `pkg:` labels** — which
> repo an issue concerns is the board's `Repository` field. Still scoped to the family ONLY (never
> org-wide). `governance/apply-labels.sh` carries the explicit list and groups the project repos
> separately.

---

## How the pieces connect

There are **two graphs**, and they point different ways — the usual source of confusion:

### R-package install / build graph (who depends on whom)

```
odelia ─────────────(LinkingTo, next-gen plant core)────────────►  plant
                                                                     ▲
phylloptim ─────────(LinkingTo, TF24/TF24f leaf physiology)──────────┤
                                                                     │
                                          ┌──────────Depends─────────┼──────────Imports─────────┐
                                          ▼                          ▼                          ▼
                                   regnans               logpile  (Remotes plant)      fieldtrial  (Remotes plant)
```

(`phylloptim` itself `LinkingTo`s `odelia` — the dependency runs
`odelia → phylloptim → plant`.)

- **`plant`** is the hub. On the released `master` line it has **no intra-family R dependencies**
  (`LinkingTo: Rcpp, BH`). On the development line the C++ ODE core is being replaced by **`odelia`**
  (the next-generation `plant` `LinkingTo`/`Imports` it). Verify against the branch you're on.
- **`odelia`** is the spun-out ODE solver (originally Rich FitzJohn's solver inside `plant`). It has
  **no intra-family dependencies** — it's a foundational library others link against.
- **`phylloptim`** is the leaf model extracted from `plant`'s TF24 strategy. It `LinkingTo`s
  `odelia`, and the next-generation `plant` `LinkingTo`s it in turn, so it sits *between* the two.
  The coupling into `plant` is funnelled through a single shim header
  (`inst/include/plant/leaf_model.h`) that re-exports `phylloptim::Leaf` as `plant::Leaf`, which is
  what keeps `plant`'s ~17k lines of generated glue from having to move.
- **`regnans`** **Depends** on `plant` and pins a compatible version via
  [`.plant-interface-version`](https://github.com/traitecoevo/regnans) (the
  `plant`↔`regnans` interface — fitness/equilibrium machinery — was recently split out of
  `plant`). This is the most active cross-repo interface today.
- **`fieldtrial`** **Imports**/`Remotes` `plant` (`traitecoevo/plant@develop`), pinned in its own
  `.plant-interface-version`. It hands `plant` the four `run_scm()` inputs (Parameters, Environment,
  Control, Events); the dependency never runs the other way. Scaffolded 2026-11-09; its `PLAN.md`
  says what has landed.
- **`logpile`** **Imports**/`Remotes` `plant` (`traitecoevo/plant@develop`) — it caches `plant` runs.
- **`plantpress`** **Imports**/`Remotes` `plant`, pinned to a `develop` commit and recorded in its
  `.plant-interface-version`. Its rule is to read what `plant` computes rather than re-derive it
  (it still copies the crown profile until its restructure); `plant` never depends on it.
- **`standflammability`** only **Suggests** `plant` (`Remotes: traitecoevo/plant@develop`), for its
  adapters from `plant` runs and stand samples; nothing links it yet. Its `ROADMAP.md` plans a reduced
  form that `plant` would call for an endogenous fire hazard, which would reverse the direction.
- **`overstorey`** doesn't link `plant` as a build dependency; it renders documentation against a
  pinned `plant` version.

### Workflow / data flow (how a calibrated model gets produced and used)

```
   climate grids / flux towers ──► fieldtrial ──(parameter sets + driver tables: run_scm inputs)──►  plant
                                      ▲    │                                                           │
              fitted values; sets     │    │ known sets, trade-offs, drivers                           │ simulations
              cite calibration        │    ▼                                                           ▼
              records       plant-parameter-calibration                         regnans · floracle · plantpress · overstorey
                                      ▲                                         (assembly/evolution · forecasts · viz · docs)
                                      │ evidence
   field data ──► mulga_plots_data ──► phytofile  (evidence register; depends one way on plant and fieldtrial)
```

1. **`fieldtrial`** turns climate products into driver tables and bundles them with species × site
   parameter sets and trait trade-offs, giving `plant` its `run_scm()` inputs (planned; scaffolded
   2026-11-09).
2. **`phytofile`** is the **evidence register**: data that can inform `plant`'s parameters or test its predictions, each with code to fetch and clean it, a report, and a recorded role (default, prior, fit, test or adequacy).
3. **`plant-parameter-calibration`** holds the fits that produce the fitted values in `fieldtrial`'s sets, against `phytofile`'s evidence; `fieldtrial`'s sets cite its calibration records.
4. **`logpile`** caches the expensive, deterministic `plant` simulations that calibration and
   assembly campaigns repeatedly need (content-addressed by input hash, fault-tolerant, resumable).
5. **`plant`** (optionally via **`regnans`**) produces ecological/evolutionary predictions.
6. Those feed **`floracle`** (forecasting), **`plantpress`** (figures), and are documented in
   **`overstorey`**.
7. The **mulga project** (`mulgafutures` WP3) applies this stack to mulga, with `mulga_plots_data`
   supplying the field observations.

The machine-readable version of all of this is in [`dependencies.yml`](dependencies.yml).

---

## Source-of-truth rules

| Concern | Authoritative repo | Everyone else |
|---------|--------------------|---------------|
| The forest model engine (physiology, SCM solver, patch/metapopulation dynamics) | **plant** | consume; don't fork the model |
| The ODE integrator + autodiff core | **odelia** | link against it; don't re-vendor |
| Leaf gas exchange, hydraulics and leaf optimality (λ(state), FvCB, the water-supply path) | **phylloptim** | link against it; `plant`'s copy is deleted, not forked |
| Fire behaviour from stand structure (wind, surface fire, plume, leaf ignition, crown involvement) | **standflammability** | call it with a leaf-area-density profile; don't re-derive fire physics in `plant` |
| Community assembly / trait evolution machinery (fitness, equilibrium, selection gradients) | **regnans** | call it; it was deliberately moved out of `plant` |
| Evidence for calibrating `plant` (data, fetch-and-clean code, reports, recorded roles) | **phytofile** | consume the register; don't re-fetch or re-clean the same data |
| Calibration runs: the fits behind the fitted values in `fieldtrial`'s sets | **plant-parameter-calibration** | cite its calibration records |
| Recommended trait → parameter trade-offs, species × site parameter sets, climate-driver adapters | **fieldtrial** (planned: until plant's side lands, plant's `*_hyperpar` are the only copy) | `plant::default_parameters()` will be a frozen TESTING set, loaded explicitly and warning that it is not recommended; do not treat it as a parameterisation of anything |
| Per-model **scientific version** (`FF16@v1`, `TF24@v2`, …) | **plant** (`scientific_version` constant → `model_version()`/`model_id()`) | read it; don't hand-type versions |
| The simulation cache format / campaign state | **logpile** | use the pile; don't hand-roll caching |
| Narrative docs / theory | **overstorey** (API reference: `plant` pkgdown) | link, don't duplicate |

---

## Gotchas (the things that bite across boundaries)

- **The `plant` ↔ `regnans` interface is the live fault line.** Fitness/equilibrium code was
  moved out of `plant` into `regnans`, which pins a compatible `plant` via
  `.plant-interface-version`. Breaking changes in `plant`'s SCM / control / fitness API (e.g. the
  `build_schedule` → `run_scm(refine_schedule=TRUE)` consolidation) require a migration in
  `regnans`. See `governance/release-playbooks.md`.
- **`plant` has two living lines.** `master` is the released 2.x; `develop` is where the `odelia`
  migration and API consolidation happen. Always confirm which branch a dependent pins
  (`logpile` → `@develop`; `regnans` → a `develop` post-#459 ref) before reasoning about deps.
- **C++ compilation is part of every change to `plant`/`odelia`/`phylloptim`.** All three build C++
  via Rcpp; a change to `odelia`'s or `phylloptim`'s header-only core can break the next-gen `plant`
  at compile time, not just at runtime.
- **`phylloptim` was called `leaf` (repo `leaf_cpp`) until 2026-08-05.** Old references, issue links
  and `LinkingTo: leaf` in anything not yet updated all mean this package. GitHub redirects the repo
  name, but `LinkingTo: leaf` will silently resolve to the *unrelated CRAN package* of that name, so
  it fails confusingly rather than cleanly.
- **`standflammability` was called `pyrophys` until 2026-12-14.** Commits before the rename, and the
  branch and search records of its literature assessment (local, in `frame/model-evidence/`), use the
  old name.
- **`logpile` caches by input hash, keyed partly on the model's scientific version.** Each `plant`
  model has a `scientific_version` (exposed as `model_id()`, e.g. `FF16@v1`) independent of the
  package `Version`; `logpile` folds it into the fingerprint. So invalidation is deliberate but
  *declarative*: bump the model's `scientific_version` in `plant` when a change alters outputs for
  the same inputs, and affected runs re-run automatically while software-only releases reuse the
  cache. The residual risk is a maintainer who changes behaviour **without** bumping the version —
  a drift-guard test in `plant` catches default-parameter changes, but pure equation changes rely on
  review. See `governance/release-playbooks.md` §3.
- **Two copies of the trade-off forms will exist by decision** (decided 2026-11-09; plant's side not
  yet landed). `fieldtrial` holds the live, recommended trade-offs; `plant` holds a frozen copy
  inside `default_parameters()` so its goldens stay self-contained. Changing plant's copy means
  re-blessing goldens; a bit-identity test in `fieldtrial` records when the two diverge. Bare
  `scm_base_parameters()` will attach NO trade-offs: a trait is written straight to `pars`.
- **`mulgafutures` is a tracker, not a package.** It coordinates a funded project and has its own
  board + bespoke labels. Don't apply the family label taxonomy to it or treat it as model code.
- **`floracle` is empty today.** Treat references to it as forward-looking until it has commits.

---

## When you change something — ripple checklist

- **Changing `plant`'s public R API / SCM / fitness interface** → migrate `regnans` (bump
  `.plant-interface-version`); check `logpile` campaigns and `overstorey` notebook posts pinned to the
  affected version. Treat as `breaking` if dependents must change.
- **Changing `odelia`'s solver/headers** → recompile and test the next-gen `plant` core (LinkingTo),
  and `phylloptim`, which links `odelia` too.
- **Changing `phylloptim`'s headers or model** → recompile and test `plant`'s TF24/TF24f strategies
  (LinkingTo, via the `plant/leaf_model.h` shim), and re-check `phylloptim`'s golden file before
  assuming a numerical change is benign.
- **Changing `plant` simulation semantics** → bump the model's `scientific_version` in `plant` (same
  commit); `logpile` re-derives it and reruns affected campaigns automatically. No bump = silently
  stale caches.
- **Changing a trade-off or a set in `fieldtrial`** → bump its `.plant-interface-version` if plant
  moved; re-run the bit-identity test against plant's frozen copy and say in the PR whether they now
  differ; `logpile` fingerprints change for runs whose `Parameters` carry the new function.
- **Re-fitting in `plant-parameter-calibration`** → new fitted values in `fieldtrial`'s sets, which cite its calibration records; update downstream `plant` runs that consume them.
- **Cutting a new `plant` release** → update version pins/badges in `overstorey`, `regnans`'s
  interface file, and any `logpile`/`floracle` campaigns.

See `governance/release-playbooks.md` for the step-by-step versions of these.

---

## Governance (in this repo)

> **New capability is held until the family is released** (decided 2026-12-15). Do not start a new model, process, runner or analysis in any family repo until the release is tagged; fixes, documentation and the release work continue. The decision, its reasons and the order of work are in [`reviews/2026-12-family-review.md`](reviews/2026-12-family-review.md).

- [`dependencies.yml`](dependencies.yml) — machine-readable package graph + cross-boundary artifacts.
- [`governance/labels.yml`](governance/labels.yml) — the family label taxonomy (single source of truth).
- [`governance/apply-labels.sh`](governance/apply-labels.sh) — idempotent sync of labels to the family
  repos. **Gated**: hard-coded repo list, run only with maintainer go-ahead.
- [`governance/project-board.md`](governance/project-board.md) — structure/conventions of family board
  [#5](https://github.com/orgs/traitecoevo/projects/5); labels-vs-board-fields division of labour.
- [`governance/auto-add-to-board.md`](governance/auto-add-to-board.md) — auto-add new issues to board #5.
- [`governance/issue-guide.md`](governance/issue-guide.md) — contributor guide for filing/labelling issues.
- [`governance/release-playbooks.md`](governance/release-playbooks.md) — cross-repo change sequences.
- [`governance/triage.md`](governance/triage.md) — contribution + triage discipline, plus open scope
  questions for maintainers.
- [`governance/commit-messages.md`](governance/commit-messages.md) — the PR title and body become the
  commit message under squash merge; what belongs there and what belongs in a PR comment instead.
- [`governance/model-robustness.md`](governance/model-robustness.md) — what a model should represent
  (zero growth, hydraulic shutdown) vs. refuse (physically unrealistic states), and what a failure
  message has to contain.
- [`governance/accuracy-contract.md`](governance/accuracy-contract.md) — the accuracy the family's outputs are held to (about 1% on a stand's offspring production and fitness; differences below about 1e-4 are noise), the tolerance each level of solve takes from that budget, and the three kinds of numeric test. **A test that forces reference values to be regenerated is loosened to the contract in the same pull request.**
- [`governance/support-tiers.md`](governance/support-tiers.md) — which models and ways of running are supported and which are experimental. A numerical issue in the experimental tier is triaged, not fixed on discovery.
- [`governance/cpp-memory-safety.md`](governance/cpp-memory-safety.md) — standing C++ memory-safety rules, two-tier CI policy (per-PR container bounds checking + monthly ASan/UBSan), and local macOS sanitizer recipes across the compiled packages.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — the newcomer's page: how to ask, report and propose.
