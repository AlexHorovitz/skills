# ADR-0025: SSD 3.2 is a sequence of reviewable chunks, with a 3.1 proof boundary

## Status

Accepted — 2026-12-04 — planning record only. No library version bump. No release.

The chunk list, the corrections to the draft plan, and the exit criteria live in
[`.ssd/milestones/2026-12-04-ssd-3.2/refactor-plan.md`](../../.ssd/milestones/2026-12-04-ssd-3.2/refactor-plan.md).
This ADR records why that list is shaped the way it is.

## Context

SSD 3.0.0 is `VERSION` on `main` at `c6dd481`, which is also the annotated tag `v3.0.0` and the published GitHub release. The draft 3.2 plan (4 Dec 2026) assumed there was no tag and no release, and it assumed a 3.1 proof release that does not exist anywhere in this repository. It also left seven decisions to Alex, including live-eval spend and which hosts get a profile.

ADR-0024 deferred T26–T33 until a measured benefit exists. AGENTS.md keeps CI informational. Shipping, tagging, publishing, and marketplace submission stay owner actions. A target is a target. `NOT_RUN` is not a pass.

ADR-0011 asks for a GitHub issue beside a consequential ADR, with falsifiable `Revisit when` triggers. This change opens a pull request and does not open an issue. The triggers are in this file so they are not only in a chat.

## Decision

1. **3.1 is a boundary label, not a version.** Nothing in `VERSION`, `CHANGELOG`, the ADRs, `docs/releases/`, or the README is a 3.1 release. The boundary means: 3.2 capability claims wait until each of the nine "in, not yet verified live" rows from the public inventory has a measured result or a written descoping. The label stays even if Alex later folds the proof work into the 3.2 version number. The chunks do not change when the label does.
2. **The work is an ordered list of chunks, one concern each, each a pull request from `main`.** A chunk that needs code from an earlier unmerged chunk says so and is stacked. Chunks that need an Alex decision are not started.
3. **This planning change does not choose those decisions.** Spend ceiling and model, host list, Grok, Linux-only unattended mode, where a numeric scope threshold lives, a larger eval sample, pilot invitations, marketplace submission, a required status check, and tagging 3.2 stay with Alex.
4. **The first behavior change after this plan is the brief path list, not a number.** Chunk C02 may enforce `allowed_paths` declared on a binding brief. It does not invent a file-count budget and it does not add a project-level scope key. That leaves the per-project / per-brief / both question open. The rule's own ADR, if C02 lands, records the limits.
5. **T26–T33 stay deferred.** A later chunk may write "still deferred" after proof data exists. It does not stub the features. ADR-0024 still bars that.
6. **Historical 3.0.0 evidence stays historical.** Later runs append their own records. They do not edit `docs/releases/3.0.0/evidence.md` to upgrade a past `NOT_RUN` into a pass.

## Revisit when

- Alex chooses one version number for the proof work and the capability work. Supersede the boundary paragraph. Keep the chunk order.
- Alex sets a spend ceiling and a model name. The live-eval chunks unblock. Until then they stay unstarted.
- Alex names the hosts, or writes that unattended mode stays Linux-only, or writes Grok in or out. The Reach chunks unblock only for what that note names.
- A chunk's diff has to stack because `main` does not yet contain a dependency. Say so on the pull request. Do not rebase the story into one large change.
- Someone opens the ADR-0011 tracking issue. Link it from this Status section. Do not delete these triggers.

## Consequences

The milestone file is named `refactor-plan.md` because selective gitignore commits that filename and does not commit a new `workstream.md`. The file is a workstream plan. It is not the output of `/refactor`, and `/feynman` and `/codebase-skeptic` were not invoked. Those audits start only when a person invokes them.

`rails-walked` and `deviations-recorded` fire on a `VERSION` bump. This change does not bump `VERSION`. The skipped milestone-audit steps are recorded in the plan under "Rail deviations" so the skip is in the committed tree.

No agent in this sequence tags, releases, publishes, merges, or submits a marketplace listing.
