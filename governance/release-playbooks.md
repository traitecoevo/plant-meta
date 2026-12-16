# Release & cross-repo change playbooks

Cross-package change sequences for the plant family. The family is **hub-and-spoke around `plant`**,
so most ripples start there. See [`../AGENTS.md`](../AGENTS.md) and [`../dependencies.yml`](../dependencies.yml)
for the graph.

> ⚠️ These are templates, not verified runbooks. Confirm exact commands/scripts in each repo before
> executing. **TODO (maintainer):** replace bracketed steps with the real commands.

---

## 1. `plant` interface change → migrate `regnans`

**The `plant` ↔ `regnans` interface is the live fault line.** The fitness/equilibrium machinery
was moved out of `plant` into `regnans`, which pins a compatible `plant` via
`.plant-interface-version`. A change to `plant`'s SCM / control / fitness API is a **breaking change**
for `regnans`. Default to treating it as breaking.

1. **plant** — make the change on `develop`; note the public-API delta (e.g. the
   `build_schedule` → `run_scm(refine_schedule=TRUE)` / `scm_base_control()` → `control()`
   consolidation).
2. **regnans** — migrate call sites; update `.plant-interface-version` with the new `plant`
   ref and the `applied_breaking_changes` list. Run its test suite against the installed `plant`.
3. Check **`logpile`** campaigns and **`overstorey`** notebook posts pinned to the affected `plant`
   version still build / reproduce.
4. Cut the affected issues with `cross-package` + `breaking`; link across repos.

---

## 2. `odelia` solver/header change → recompile the next-gen `plant` core

1. **odelia** — make the change; if a header signature or the autodiff path changed, this affects
   anything that `LinkingTo` it.
2. Run odelia's own tests / `R CMD check` (it compiles C++).
3. **plant** (next-gen / `develop`, which links `odelia`) — recompile and run tests; a header change
   can break `plant` at **compile time**, not just runtime.
4. Label `cross-package` (the header-only solver is a cross-boundary artifact).

---

## 3. `plant` simulation-semantics change → bump the model's scientific version

Each `plant` model carries a **scientific version** (a `scientific_version` constant on the
strategy class, exposed as `plant::model_version()` / `model_id()`, e.g. `FF16@v1`) that is
independent of the package `Version`. `logpile` reads it into the request fingerprint, so cache
invalidation tracks *scientific* changes rather than software releases.

1. **plant** — if a change alters simulation **outputs for the same inputs** (a behavioural change,
   not a pure refactor, performance or interface change), **bump the model's `scientific_version`**
   in its header (`inst/include/plant/models/*_strategy.h`), in the same commit. The drift-guard test
   (`tests/testthat/test-model-version.R`) fails on a default-parameter change made without a bump;
   pure equation changes rely on the reviewer. TF24f is a fast approximation of TF24 and carries a
   **compound** version (`TF24f@v2.1`) whose major component auto-tracks TF24, so a TF24 bump
   invalidates TF24f too.
2. **logpile** — nothing to do: `resolve_request()` re-derives the version from `plant`, so a bump
   changes the fingerprint and the affected runs re-run automatically; a software-only `plant` release
   leaves it untouched and cached results are reused.
3. Re-run affected calibration/assembly campaigns (they re-run only for the bumped model).

---

## 4. Re-calibration (`plant-parameter-calibration`, against `phytofile`) → updated fitted values in `fieldtrial`

1. **phytofile** — add or update the evidence (a `targets` project, not an R package) that can inform `plant`'s parameters or test its predictions, incl. `mulga_plots_data` for the mulga project; record each entry's role (default, prior, fit, test or adequacy).
2. **plant-parameter-calibration** — re-run the fits against `phytofile`'s evidence, producing updated calibration records.
3. **fieldtrial** — update the fitted values in its parameter sets; the sets cite the calibration records.
4. Update downstream `plant` runs / `floracle` forecasts that consume them; note the parameter version.

---

## 5. Cutting a new `plant` release → update pins downstream

Verified on plant 3.0.0 (2026-12-16: #955, #958, #959). `develop` is the default branch and takes
squash merges; `master` holds releases and takes one merge commit per release, as in traits.build.
Since 3.0.0 the two share one history, so a release needs no reconciling.

1. **Tag what plant compiles.** odelia and phylloptim are pinned by tag, so each must have a tag at
   the version plant's `LinkingTo` pins (`==`). Tag only a commit whose `DESCRIPTION` carries that
   version, and ask the maintainer first. A tag that changes no header plant compiles moves no number.
2. **Release-prep PR into `develop`.** Set `Version: X.Y.Z`; pin odelia and phylloptim by tag in
   `Remotes` (with `LinkingTo ==` and `Imports >=` matching); rename NEWS's top block from
   `plant (development version)` to `plant X.Y.Z` with a short opening paragraph; point the README's
   install line at `@vX.Y.Z`. Review it like any PR, and let R-CMD-check and the real-use gate run
   (both run on a DESCRIPTION change). Squash-merge it.
3. **Release PR into `master`.** From a branch of `develop`, open a PR into `master` titled
   `Release plant X.Y.Z`. Check that its tree is the tree whose checks passed
   (`git rev-parse <branch>^{tree}` against the release-prep PR's head), then merge it **with a merge
   commit**, not a squash. The push to `master` deploys the pkgdown reference site, which needs
   `gh-pages` unprotected: protected, it refused the Actions bot from 2021 until 3.0.0. A push also
   runs every test file on Windows, which a pull request's check does not, so expect that leg to find
   what the pull requests could not.
4. **Tag and release.** Tag the merge commit on `master` (`git tag -a vX.Y.Z <sha>`), naming the
   `develop` commit and the odelia and phylloptim versions in the message, and create the GitHub
   release from the tag (`gh release create vX.Y.Z --verify-tag`) with a short summary that links NEWS.
5. **Reopen development.** A one-line PR into `develop` sets `Version: X.Y.Z.9000`, so that a
   development install no longer reports the release's version. The next change that needs a NEWS
   entry opens a new `plant (development version)` block above the release's.
6. **Downstream.** Pin to the tag, not a commit: overstorey's `renv.lock` (then re-render, as in its repin notes), regnans and plantpress `Remotes` (then tag them, as below), fieldtrial's `Remotes`, and each repo's `.plant-interface-version`. fieldtrial re-runs `check_set()` on every set. logpile and floracle are not part of the round: at 3.0.0 they were left at their existing pins, because it is not yet clear how useful they will be (decided 2026-12-16), so re-pin one only when work on it resumes.

**regnans, plantpress and fieldtrial release from one branch, by tag** (decided 2026-12-16). None of them has a `develop`. A release is one pull request into the default branch that sets `Version`, the plant pin and the NEWS heading, followed by an annotated tag on its squash commit (`git tag -a vX.Y.Z <sha>`, the message naming the commit and the plant version it pins), made after asking the maintainer. The first tags are regnans `v0.3.0` and plantpress `v0.1.0`, both on plant 3.0.0; fieldtrial's first is `v0.1.0`, on the same plant, once [fieldtrial #28](https://github.com/traitecoevo/fieldtrial/pull/28) merges (decided 2026-12-16 that it has one). plant keeps `master` apart from `develop` because its reference site deploys from `master` and its numbers move on `develop` between releases. These three are small and change in step with plant, and whoever needs a known state pins the tag, so a second branch would add a merge to every release and a second history that can drift from the first, which is what plant had to reconcile at 3.0.0.

The one-off reconciliation, for the record: 2.0.0 reached `master` as a squash (#285), so `master`
and `develop` had diverged. For 3.0.0 the release branch merged `master` with
`git merge -s ours origin/master`, which records its history as merged while keeping `develop`'s
tree, and the repo's merge-commit setting was switched on and left on.

---

## 6. Changing a trade-off or a parameter set in `fieldtrial`

1. **fieldtrial** — change the function or the set; re-run the bit-identity test against plant's
   frozen `default_parameters()` copy and state in the PR whether the two now differ and why.
2. **plant** — nothing to rebuild. Only if plant's frozen copy is deliberately moved as well: that
   re-blesses plant's goldens and is a plant PR of its own.
3. **logpile** — runs whose `Parameters` carry the changed function get a new fingerprint and
   re-run; no action needed, but expect the cache miss.
4. **overstorey** — worked examples that load the set re-render.

---

## Quick ripple reference

| You changed… | Must rebuild/check… |
|--------------|----------------------|
| `plant` SCM/control/fitness API | migrate `regnans` (+ `.plant-interface-version`); `logpile`/`overstorey` pins (breaking) |
| `odelia` solver/headers | recompile next-gen `plant` core (LinkingTo) |
| `plant` simulation semantics | bump the model's `scientific_version` in `plant`; `logpile` reruns automatically |
| `phytofile` evidence | re-fit in `plant-parameter-calibration` |
| `plant-parameter-calibration` fit | fitted values in `fieldtrial`'s sets; downstream `plant` runs / `floracle` forecasts consuming them |
| `plant` release/version | version pins/badges in `regnans`, `fieldtrial`, `overstorey`, `logpile`, `floracle` |
| `fieldtrial` trade-off or set | bit-identity test vs plant's frozen copy; `logpile` cache misses; `overstorey` examples |
