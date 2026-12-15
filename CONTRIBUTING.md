# Contributing to the plant family

Thank you for taking an interest. This page is for someone new to the family who wants to ask a question, report a problem or propose a change. It is short on purpose, and it links to the fuller rules the core team works by.

## What the family is

`plant` is a model of forest demography in which individuals differ in size and traits. The other packages build on it: `odelia` solves its differential equations, `phylloptim` supplies leaf physiology, `regnans` adds community assembly and trait evolution, `fieldtrial` holds parameter sets and climate drivers, and `plantpress` draws figures of its runs. The guides and theory are on the [overstorey](https://github.com/traitecoevo/overstorey) site, and the map of how the repositories fit together is in [`AGENTS.md`](AGENTS.md).

## Asking a question

Open an issue in the repository your question is about, or in [`plant`](https://github.com/traitecoevo/plant/issues) if you are unsure, and begin the title with "Question:". A maintainer will add the `question` label. No question is too basic, and a question that the documentation should have answered is useful to us as a report that it did not.

## Reporting a problem

Open an issue in the repository the problem is in; [`governance/issue-guide.md`](governance/issue-guide.md) says how to title and label it. A report we can act on quickly has the smallest example that shows the problem, the model and its version (`plant::model_id("FF16")`), the output of `sessionInfo()`, and what you expected to see.

Check which plant you are running before you report a number. Each downstream package names its own plant in its `Remotes` field, so installing `fieldtrial`, `regnans` or `plantpress` can replace the plant already in your library without saying so. `packageDescription("plant")$RemoteSha` shows the commit you ended on.

## What we stand behind

Two pages say what to expect from the numbers. [`governance/support-tiers.md`](governance/support-tiers.md) lists which models and ways of running are supported and which are experimental. [`governance/accuracy-contract.md`](governance/accuracy-contract.md) gives the accuracy the supported ones are held to: about 1% on a stand's offspring production and fitness, with relative differences below about 1e-4 treated as noise. If two of your runs differ by less than that, on two machines or two versions, they agree.

## Proposing a change

For anything larger than a small fix, open an issue first so that we can agree on the approach before you spend time on it. Please note that **new capability is on hold until the family is released**: until then we are taking fixes, documentation and tests, and not new models, processes or runners. The reasons are in [the December 2026 review](reviews/2026-12-family-review.md).

When you are ready:

1. Fork the repository and work on a branch. Default branches differ across the family, and `plant`'s is `develop`; the list is in [`governance/triage.md`](governance/triage.md).
2. Open a pull request against the default branch. Every repository squash-merges, so the title and body of your pull request become the permanent commit message. Keep them short and say what changed and why; [`governance/commit-messages.md`](governance/commit-messages.md) has the detail.
3. Make sure the checks pass. `plant`, `odelia` and `phylloptim` compile C++, so a first build takes several minutes.

Two rules catch most first contributions to the model code:

- **If your change moves numbers in a test, do not simply regenerate them.** Say in the pull request why they moved and by how much, and give the test the tolerance its kind takes under the accuracy contract.
- **A model should run in a harsh environment and fail in an impossible one.** Zero growth is a result, whereas a negative mass is an error that must name the quantity, its value and where it happened. [`governance/model-robustness.md`](governance/model-robustness.md) explains the distinction and how to design the awkward case out.

`plant` and `odelia` carry a short contributor agreement (`CLA.md`), which you accept by opening a pull request there.

## For the core team and its agents

Each repository's `AGENTS.md` (`agents.md` in `plant`) is the working guide to its code, and the pages under [`governance/`](governance/) hold the family-wide rules on triage, labels, the project board and releases.
