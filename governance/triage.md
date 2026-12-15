# Triage & contribution discipline (family-wide)

Uniform conventions across the plant family so an issue/PR behaves the same in any family repo.
The label taxonomy lives in [`labels.yml`](labels.yml); board conventions in
[`project-board.md`](project-board.md).

## Labelling discipline

Every issue should end triage with:

- **work-type** — `bug` / `task` / `epic` (the shared org-wide core; same names as the AusTraits
  family).
- **Which repo** is the board's `Repository` field (automatic) — there are **no `pkg:` labels**. For a
  sub-area within a repo, prefix the title `[area]` (e.g. `[SCM] ...`, `[env drivers] ...`). See
  `project-board.md`.
- **Board Status** — set on the board card, **not** as a label. The board owns it; there are no
  `status:` labels. A new issue with **no Status** *is* the triage queue — there is no `triage` label
  (see [`project-board.md`](project-board.md) → "Division of labour"). Board #5 has no Priority field.
- **`blocked` / `needs-info`** — orthogonal flags that can apply at any board Status.

Add cross-package signals whenever work spans repos:

- **`cross-package`** — has consequences beyond this repo: coordinated changes/rebuilds across
  packages (see `release-playbooks.md`).
- **`breaking`** — a breaking change with downstream impact (often paired with `cross-package`; e.g. a
  `plant` interface change that forces a `regnans` migration).

`question` is the one community label.

## New issue → done (the short version)

1. New issue lands → auto-added to board #5 with **no Status** (= the triage queue); add a work-type
   (`bug`/`task`/`epic`).
2. Triaged → set board **Status = Backlog** (and `Area` if relevant).
3. Started → board **Status = In Progress**.
4. Cross-package? → add `cross-package` (and `breaking` if it breaks dependents) and **link the partner
   issues in the other repos**. Use the relevant playbook in `release-playbooks.md`.
5. Done → board **Status = Done**, close (comment the resolution rather than labelling it).

## PR discipline (family-wide)

- All work goes through a **feature branch + PR**; never commit to a repo's default branch.
- Default branches vary across the family — confirm before branching:
  `plant` → `develop`, `odelia` → `master`, `regnans` → `master`, `fieldtrial` → `main`, `logpile` → `main`,
  `phytofile` → `main`, `plant-parameter-calibration` → `main`, `overstorey` → `master`, `plantpress` → `master`, `plant-meta` → `main`,
  `phylloptim` → `master`.
- **The PR title and body are the commit message** — every repo squash-merges, so they land in
  permanent history verbatim. Keep the subject ≤72 characters including the ` (#NNN)` GitHub
  appends and the body under 20 lines; post the working detail (measurements, alternatives
  rejected, what you tried first) as the first PR comment instead. Full guidance, and the
  measurement that prompted it, in [`commit-messages.md`](commit-messages.md).
- R packages: PRs must pass `R CMD check` / testthat (see each repo's `.github/workflows/`).
  `plant` and `odelia` compile C++ — a green check means it built, not just that R code parsed.
- For cross-package changes, link the PRs to each other and to the tracking issue, and label
  `cross-package` (+ `breaking` if dependents must change). The `plant` ↔ `regnans` interface
  (`.plant-interface-version`) is the one to watch.

## Model behaviour (what should run vs. what should fail)

Models should run across a wide range of strategies and environmental conditions and produce
sensible biological outputs — including zero growth or reproduction — rather than crash; but a
physically unrealistic state should fail rather than be continued from. The decision rule, what
a failure message has to contain, and the questions to ask in review are in
[`model-robustness.md`](model-robustness.md).

## Numerical issues (what is held to what)

The family's outputs are held to the figures in [`accuracy-contract.md`](accuracy-contract.md): about 1% on a stand's offspring production and fitness, with relative differences below about 1e-4 treated as noise. A report that two results differ by less than the floor is closed with that explanation, and a pull request that regenerates a test's reference values also gives the test the tolerance its kind takes under the contract.

Which tier the issue is in decides what happens next, and the tiers are listed in [`support-tiers.md`](support-tiers.md). In the supported tier a numerical defect is a `bug` and is fixed when found. In the experimental tier it is triaged against two questions, whether a planned analysis needs the feature and whether the issue moves a supported output by more than the contract's budget; if neither holds, the issue is recorded, moved to Backlog and left.

## Source-of-truth reminders (don't fight the architecture)

- The forest model engine → **plant**. Don't fork the model downstream.
- The ODE integrator + autodiff → **odelia**. Link against it; don't re-vendor.
- Assembly / evolution machinery → **regnans** (moved out of `plant` deliberately).
- Evidence for calibrating `plant` → **phytofile**. Calibration runs → **plant-parameter-calibration**. The simulation cache → **logpile**.
- See [`../AGENTS.md`](../AGENTS.md) for the full rules and gotchas.

---

## Scope decisions

**Decided 2026-06-28 — governance covers the model-core, docs, and viz repos plus `floracle`.** The
label taxonomy applies to: model core (`plant`, `odelia`, `regnans`, `fieldtrial`, `logpile`,
`phytofile`, `plant-parameter-calibration`, `plant-meta`), docs/viz (`overstorey`, `plantpress`), and `floracle`. Each is listed explicitly in
`apply-labels.sh`. Still family-scoped — never org-wide.

**`mulgafutures` is excluded.** It is a project-delivery tracker with its **own board** and a
deliberate, bespoke taxonomy (work packages WP1/WP2/WP3, draft stages, `at-risk`, `dans-eyes`, …).
Imposing the generic family set would be disruptive. `mulga_plots_data` (private data repo) is
excluded until it gains a real issue workflow. Revisit if either adopts board #5.

### Resolved

- **No `pkg:` labels** (2026-06-28). "Which repo" = the board's `Repository` field; sub-area =
  `[prefix]` title; cross-package impact = `cross-package`/`breaking`.
- **Community labels trimmed** — dropped `good first issue` / `help wanted` / `duplicate` / `invalid` /
  `wontfix` / `documentation` (comment on close instead). No `triage` label (no-Status = triage queue).
- **Core recoloured** — `bug`/`task`/`epic` converged onto the shared palette (red/blue/purple); the
  old plant colours had `task` and `epic` both blue.

### Open

- `On-going` Status option on board #5? (austraits #9 has one.)
- A Priority field on board #5? (austraits #9 has one; plant currently doesn't.)
