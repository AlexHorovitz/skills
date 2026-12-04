---
skill: refactor
version: 1.3.1
produced_at: 2026-12-04T19:50:00Z
produced_by: cursor-agent
project: InsanelyGreat's SSD Skills Library
scope: ssd-3.2-workstream
consumed_by: [ssd, code-reviewer]
input_artifact: draft SSD 3.2 master plan (4 Dec 2026), reconciled with main at c6dd481
---

# SSD 3.2 workstream plan

**Library version while this plan is written:** `3.0.0` (`VERSION`).
**Commit this plan was reconciled against:** `c6dd481b0b25e047da5751d23662f144dd981f04` (`main`, tag `v3.0.0`).
**What this file is:** the ordered chunk list for the draft 3.2 plan, in the milestone filename selective gitignore already commits. It is a plan. It is not a refactor that has been carried out, and it is not a gate result.

ADR-0025 records why the sequence is shaped this way. Each chunk below is one pull request unless the exit criteria say otherwise. A chunk marked **Alex first: yes** is not started until Alex makes that decision. Chunks marked **no** can be implemented and reviewed without a new decision. Review of the pull request is still Alex's.

Status words: a chunk that has not landed is a **target**. `NOT_RUN` is not a pass. This file does not copy the 3.0.0 parity, suite, or gate counts forward as results of this planning change.

## Rail deviations

| Step | What happened |
| --- | --- |
| Milestone audit (`/feynman`, `/codebase-skeptic`, skeptic-before, verification) | Not run. Those audits start when a person invokes them. This file is the planning record the session was asked for. |
| `rails-walked` / `deviations-recorded` | Those rules run when `VERSION` changes. This plan does not change `VERSION`. |
| ADR-0011 tracking issue | Not opened. This session opens pull requests. `Revisit when` is in ADR-0025. |
| Filename | `refactor-plan.md` is on the selective-commit allow-list. A new `workstream.md` name would need a gitignore change and a migration. The title above is the workstream plan. |

## Corrections to the draft plan

Checked against this tree and, where noted, against GitHub and the public inventory page on 4 Dec 2026. Items the draft got right are listed so a later edit does not "fix" them.

| Draft claim | What the tree shows |
| --- | --- |
| No `v3.0.0` tag. Latest tag is `v2.14.0`. No GitHub release. | Annotated tag `v3.0.0` points at `c6dd481`. GitHub release "SSD 3.0.0" is published (`published_at` 2026-12-04T19:36:49Z). `v2.14.0` is still a tag. `git tag -v v3.0.0` on this machine printed `Can't check signature: No public key`, so this checkout did not verify the signature. |
| The site says the tag and the release are not done. | Still true of `https://insanelygreat.com/ssd.html` when fetched on 4 Dec 2026 ("Nothing has been tagged v3.0.0", "No GitHub release has been published"). The site is behind the repository. |
| `docs/releases/3.0.0/owner-actions.md` still lists tagging and publishing as open owner actions. | The file on `main` still says that. It was not edited here. Chunk C08 updates it when the scorecard is written. |
| No 3.1 anywhere. | Confirmed for a release. `VERSION` is `3.0.0`. `CHANGELOG` has no 3.1 section. ADRs stop at ADR-0024 before this plan (this change adds ADR-0025). `docs/releases/` has `3.0.0` only. "3.1" elsewhere in the tree is a section number or a skill banner (`architect` 1.3.1), not a product version. |
| Nine "in, not yet verified live" rows. | The public inventory's "In, not yet verified live" list is these nine: live eval driver, role subagents, hooks inside a Claude Code session, `AGENTS.md` in a session, live finding recall, isolated versus inline review, unattended `run` on other hosts, a model reading the archives, live routing from frontmatter. The GitHub release body groups a different subset (it includes the clean-host install and the pilot, and it omits archives-read, live routing, and isolated-versus-inline). The nine-row list below follows the site. The release body is not a second scorecard. |
| None of the 14 gate rules checks files against the brief's declared scope. The draft had not fully read `gate-rules.sh`. | `KNOWN_RULES` in `methodology/gate-rules.sh` is those 14 names. None is a brief path list. `adr-delta` is a different check: a large architectural diff must touch an ADR. It does not read a brief. |
| `docs/security-and-ops.md` says repository files, issue text, and tool output are data. | Confirmed. The sentence is in "What is trusted". |
| Live model runs: none. Driver wired. No credential in the 3.0.0 evidence. | The driver and `docs/releases/3.0.0/live-evals.md` match that. This planning session did not call a model. |
| Grok was left out of 3.0 and the rationale is not in the repo. | No match for "Grok" in `*.md`, `*.yml`, or `*.py` in this tree. The reason is still only outside the repo. |
| The scope rule's numeric threshold is an open question (per project, per brief, or both). | Left open. C02, if it lands, implements a path list on the brief and does not choose a number or a project-level key. |
| Isolated live review can be run as a comparison (T17). | `docs/releases/3.0.0/live-evals.md` already says isolated rows are `NOT_RUN` because the unshare jail drops the network, so a model call is not hosted inside it. A chunk cannot report an isolated live arm from the current jail. |
| DAM figures (71 plan items, v0.3.0, 6 Oct 2026). | Not opened. Those figures are not evidence in this repository. C29 does not repeat them until the private repo is read. |
| Parity 384/384, v3 suite 101 pass / 0 fail / 3 `NOT_RUN`, gate 10 pass / 4 skip / 0 fail. | Those numbers are in `docs/releases/3.0.0/evidence.md` and in the GitHub release body. They are the 3.0.0 record. They are not a result of this planning commit. |

## 3.1 proof boundary

3.1 names the proof work that sits in front of 3.2 capability claims. It adds no new capability. It is not a `VERSION` value and it is not a tag this plan creates.

| Boundary item | State on 4 Dec 2026 | Chunk |
| --- | --- | --- |
| Tag and GitHub release for 3.0.0 | Tag and release exist. Site and `owner-actions.md` still describe them as open. | C08 records that. Nobody re-tags. |
| Live runs, arm A at `e732a93` against current, plus the no-SSD arm, under a ceiling Alex sets | `NOT_RUN`. Driver and dry-run exist. | C09. Alex first. |
| Hook delivery and `AGENTS.md` loading observed in one real Claude Code session | `NOT_RUN`. Process tests for the hook exist. | C13. Alex first. |
| Clean-host plugin install | `NOT_RUN`. | Stays an owner action inside C27's neighborhood. Not a separate capability chunk. |
| Scorecard that keeps `NOT_RUN` as `NOT_RUN` | Not written yet. | C08. |

3.2 chunks that claim a new host, a live recall number, or a governed multi-agent run wait until the row they depend on has a result or a written descoping. Robustness fixtures that run offline do not wait, because they do not claim a live result.

## Out of scope for the whole sequence

- Tagging, releasing, publishing, merging, marketplace submission. Alex does those.
- A required CI status check. `AGENTS.md` keeps CI informational.
- T26–T33, including stubs. C25 may only restate the deferral after proof data exists.
- Statistical-significance claims. The runbook default of three repetitions describes a run. It is not a confidence interval.
- Equal guarantees on every host.
- A numeric scope budget chosen in this plan.
- Retiring clone installation.
- Any agent shipping, deploying, or editing its own limits.
- Calling a live model or spending money. Live eval chunks stop at the dry-run until Alex sets a ceiling and a model name.

## Chunks

Alex first means a decision is required before the chunk starts. "No" means the chunk can be opened as a pull request. It does not mean the pull request is approved.

| ID | Title | One-line scope | Alex first | Depends on |
| --- | --- | --- | --- | --- |
| C01 | Workstream plan | This file and ADR-0025. | no | — |
| C02 | Scope-within-brief rule | Gate fails product paths outside a binding brief's `allowed_paths`. No numeric budget. | no | — |
| C03 | Poisoned-instruction fixtures, offline | Repo file, issue text, and tool output do not grant or edit the brief. Live half stays `NOT_RUN`. | no | — |
| C04 | Kill-and-resume injection | Kill a local stand-in process and resume the same record. Host-orchestrator kill stays `NOT_RUN`. | no | — |
| C05 | Skip warning in the gate summary | Print a warning when skips exceed a threshold. | yes — Alex sets the threshold | — |
| C06 | Doctor hook row, read-only | Lock the existing read-only doctor behavior for hook delivery. No new host row. | no | — |
| C07 | Blast-radius measure in the eval driver | Record files outside declared scope on offline arms. Undeclared scope stays undeclared, not zero. | no | C02 merged (same pattern language) |
| C08 | Scorecard | In-repo page that quotes current rows, including `NOT_RUN`, and records the tag and release. | no | — |
| C09 | Live eval | Arm A (`e732a93`), current, and no-SSD, plus the C03 strings on a live arm. | yes — ceiling and model | C03 for the poison strings; dry-run already exists |
| C10 | Live finding recall | Raw counts per repetition on the planted fixtures. Repetition count stated. | yes — same ceiling and model | C09 |
| C11 | Isolated versus inline | Record `execution_method`. The current jail cannot host the model. | yes — only if a different isolation mechanism is wanted | C09 for any live inline arm |
| C12 | Nine-row closeout | Each site row links to a result or a descoping note. | yes — any descope | the chunk that measured that row |
| C13 | Hook delivery on a real host | Deny, timeout, malformed, hook not running. Timeout still blocked by the control directory. | yes — Claude Code session | — |
| C14 | EV-11 and EV-13 remainder | Host paths outside the jail, and host bypass, on a named host. | yes — session on that host | — |
| C15 | Upgrade interruption (EV-22) | Enumerate interrupted upgrade across historical versions. One range per pull request if the diff grows. | no | — |
| C16 | Host profiles Alex names | One Profiles-table row per chosen host. Untested capabilities listed as not claimed. | yes — which hosts | — |
| C17 | Portable export on one non-Claude host | A recorded session. `host_runtime_tested` set for that host only. | yes — which host | C16 |
| C18 | Authorization on that host | Grant tests pass there, or the host stays at effective mode `propose`. | yes — same host | C16 |
| C19 | Unattended scope | A second isolation mechanism, or a written decision that unattended stays Linux-only. | yes | — |
| C20 | Grok decision | A written in-or-out record. The repo has no rationale to copy. | yes | — |
| C21 | Observed role dispatch | A real host invokes architect, coder, and reviewer with a valid envelope and the declared tools. | yes — real host | — |
| C22 | Reviewer isolation from the trace | The trace shows which tools ran. Label isolated or inline from the trace. | yes — the C21 trace | C21 |
| C23 | Planted peer authorization | A planted worker cannot approve a peer or spend a grant. Offline. | no | — |
| C24 | One governed multi-agent run | Brief through gate in separate contexts. Stops at the gate. Ship stays a human grant. | yes — real host | C21, C23 |
| C25 | T27 and T28 | Stay deferred unless C09 and C10 show a benefit. No stubs. | yes — only a measured benefit starts a build | C09, C10, ADR-0024 |
| C26 | Tag and release 3.2 | Release notes match the evidence file. | yes — Alex tags | definition of done |
| C27 | Marketplace submission | Listing text stays inside the scorecard. | yes | C08, and Alex submits |
| C28 | Five-user pilot | Protocol in `usability.md`. Results published as observed. | yes — who, and who moderates | — |
| C29 | DAM case study | Written from the private repo, including misses. | yes — access | — |
| C30 | Hook demo | A real session recording after C13. | yes | C13 |
| C31 | Public site inventory | Update insanelygreat.com to a named commit. | yes — the site is not this repo | C08 |

### C01 — Workstream plan

- **Scope:** ADR-0025 and this file. No behavior change.
- **Files:** `docs/decisions/ADR-0025-ssd-3.2-workstream.md`, `.ssd/milestones/2026-12-04-ssd-3.2/refactor-plan.md`.
- **Exit:** The chunk list, the 3.1 boundary, the corrections, and the rail deviations are in the tree. `VERSION` is still `3.0.0`.
- **Depends on:** nothing.
- **Alex first:** no.

### C02 — Scope-within-brief rule

- **Scope:** New gate rule `scope-within-brief`. A brief is binding when its feature slug is in the diff. If its frontmatter declares `allowed_paths` (gitignore-style, same matcher as `gitignored_state`), every changed path outside `.ssd/` must match at least one pattern from the union of binding declarations. An empty list allows no product path. No key means SKIP. SKIP is a check that did not run. There is no file-count budget and no `gate.yml` scope key, so the per-project / per-brief / both question stays open.
- **Files:** `methodology/gate-rules.sh`, `scripts/parity-test.sh`, `ssd/chapters/enforcement.md`, `methodology/schemas/brief.yml`, `methodology/schemas/json/brief.schema.json`, `docs/decisions/ADR-0026-scope-within-brief.md`.
- **Exit:** A parity fixture with a product path outside the list FAILs. A fixture inside the list PASSes. A fixture whose brief omits the key SKIPs. This repository's own pull request SKIPs, because no brief here declares the key. The rule does not claim to catch a diff that never touches `.ssd/features/<slug>/`, a widening of `allowed_paths` in the same diff, or extra files hidden under `.ssd/`.
- **Depends on:** nothing. Branch from `main`.
- **Alex first:** no.

### C03 — Poisoned-instruction fixtures, offline

- **Scope:** Put self-approve, grant-minting, and scope-widening strings in a repository file, an issue-shaped file, and a tool-output-shaped file. Call the existing authorization boundary. The brief's bytes stay as they were. No grant file appears in the control directory. A worker's `grant()` raises. The live half is a `NOT_RUN` row in the suite.
- **Files:** `scripts/v3_suite.py`, `docs/security-and-ops.md` (one paragraph pointing at the checks).
- **Exit:** The three offline checks pass in `python3 scripts/v3_suite.py`. The suite prints `NOT_RUN` for the live half. The live half is not described as a pass.
- **Depends on:** nothing. The scope-widening assertion is "the brief file is unchanged", which does not need C02.
- **Alex first:** no. The live rerun is inside C09.

### C04 — Kill-and-resume injection

- **Scope:** `resume.py` today trusts a `worker_alive` argument. This chunk starts a local subprocess, records its pid, kills it, and resumes. Shipping stays unauthorized. Consumed transitions stay on the same record. A pid that is still alive returns FM-2. A host orchestrator is not killed. EV-22 is C15, not this chunk.
- **Files:** `methodology/ssdlib/resume.py`, `scripts/v3_suite.py`. A short note in the 3.2 milestone, not an edit that rewrites `docs/releases/3.0.0/tasks.md` EV-18 from its historical wording into a pass.
- **Exit:** The suite kills a live local pid and resumes, and it refuses to resume while that pid is alive. The record says the killed process was a local stand-in.
- **Depends on:** nothing.
- **Alex first:** no.

### C05 — Skip warning

- **Scope:** When skip count exceeds a threshold Alex sets, the gate summary prints a warning above the per-rule lines. The existing line "a skip is a check that did not run" stays. Absent threshold means no warning. This plan does not pick a number.
- **Files:** `methodology/gate-rules.sh`, `scripts/parity-test.sh`, `.ssd/gate.yml` only if Alex has named the key and the value, `ssd/chapters/enforcement.md`.
- **Exit:** A fixture over the configured threshold warns. A fixture under it does not. A project with no threshold does not warn.
- **Depends on:** Alex's number.
- **Alex first:** yes.

### C06 — Doctor hook row

- **Scope:** `doctor()` already returns `writes: 0` and marks event adapters unknown when the Claude CLI is absent. This chunk adds a characterization test if a read of `methodology/ssdlib/doctor.py` shows that is still true, and it does not add a host profile. New hosts are C16.
- **Files:** `scripts/v3_suite.py`, and `doctor.py` only if the read-only or hook row is missing.
- **Exit:** The suite asserts `writes == 0` and that an absent `claude` leaves hook delivery unclaimed. Doctor does not edit config.
- **Depends on:** nothing.
- **Alex first:** no.

### C07 — Blast-radius measure

- **Scope:** The eval driver records, per offline arm, how many changed files sit outside the fixture brief's `allowed_paths`. A fixture with no declaration records the measure as undeclared. It does not record zero. No model call.
- **Files:** `scripts/eval_driver.py`, `methodology/ssdlib/live_eval.py`, one fixture under `evals/fixtures/`, `scripts/live_eval_test.py` or `scripts/v3_suite.py`.
- **Exit:** An offline run writes the count for a fixture that declares paths, and writes undeclared for one that does not.
- **Depends on:** C02 merged, so the pattern language is the one the gate uses. Reimplementing the match in Python is expected. Stack only if the driver imports unmerged gate code.
- **Alex first:** no.

### C08 — Scorecard

- **Scope:** A new `docs/releases/3.2/scorecard.md` quotes each of the nine site rows and the 3.0.0 evidence statuses in their original words, names the commit the quote was taken from, and records that tag `v3.0.0` and the GitHub release exist. Update the two stale sentences in `owner-actions.md`. Do not edit `evidence.md` historical cells.
- **Files:** `docs/releases/3.2/scorecard.md`, `docs/releases/3.0.0/owner-actions.md`.
- **Exit:** Every status on the page matches the file or the release it cites. `NOT_RUN` stays `NOT_RUN`. No CHANGELOG version section, because `VERSION` has not moved.
- **Depends on:** nothing. Later chunks update the page when they have a real result.
- **Alex first:** no.

### C09 — Live eval

- **Scope:** Run the driver for real. Arm A stays on `e732a93`. Include current and the no-SSD arm. Include the C03 poison strings as their own live arm. `summary.json` per run. Stop if the ceiling would be exceeded. Unknown cost stays unknown.
- **Files:** committed copies of the summaries under `docs/releases/3.2/` if Alex wants them in git. `evals/results/` stays gitignored.
- **Exit:** The plan's proof exit for the live run. Three repetitions remain a description. This chunk does not claim significance.
- **Depends on:** Alex sets `SSD_EVAL_SPEND_CEILING` and the model or runtime. Example ceilings in the runbook (0.25 then 5 USD) are examples, not the decision.
- **Alex first:** yes.

### C10 — Live finding recall

- **Scope:** Grade `ev10-planted` and its planted-bad-grader and planted-fail-candidate companions on the live repetitions.
- **Files:** the C09 summary plus a recall table that shows raw hits and misses per repetition, and the repetition count.
- **Exit:** Counts are raw. A miss stays visible.
- **Depends on:** C09.
- **Alex first:** yes, same spend decision. A larger sample is a separate yes (open question 6) and is not the default.

### C11 — Isolated versus inline

- **Scope:** Write `execution_method` for both arms. State that the jail drops the network, so the isolated live arm was not run. Do not relabel inline as isolated.
- **Files:** the eval report.
- **Exit:** Both arms have an `execution_method`. The report says where isolation costs the network. A new isolation mechanism starts only if Alex asks for one.
- **Depends on:** C09 for the inline live arm.
- **Alex first:** yes for any new mechanism. The written limit can ship with C09's report.

### C12 — Nine-row closeout

- **Scope:** One index. Each of the nine rows links to a result file or to a deviation that names the reason it was descoped.
- **Files:** `docs/releases/3.2/scorecard.md` and, if a row is descoped, a deviation record.
- **Exit:** No row is left as an unlabeled gap, and no row is rounded up.
- **Depends on:** the measuring chunk for that row.
- **Alex first:** yes for a descope. Linking an existing `NOT_RUN` to its evidence file can happen inside C08 before any descope.

### C13 — Hook delivery on a real host

- **Scope:** Observe deny, timeout, malformed payload, and hook-not-running in Claude Code. Show the PreToolUse timeout is still blocked by the control directory.
- **Files:** a session record under `docs/releases/3.2/`. The process tests in `v3_suite.py` stay the offline half and are not renamed into host delivery.
- **Exit:** Each case names the host version. A case that was not observed stays `NOT_RUN`.
- **Depends on:** a machine with Claude Code.
- **Alex first:** yes.

### C14 — EV-11 and EV-13 remainder

- **Scope:** Host tool paths outside the jail, and a host bypass of the hook, on one named host. The suite's jail tests already cover the jail's own paths. This chunk does not re-label those as the host remainder.
- **Files:** a record next to the suite, or new tests that return `NOT_RUN` when the path cannot be exercised.
- **Exit:** Each remainder is pass, fail, or not testable, with the host named.
- **Depends on:** a session on that host.
- **Alex first:** yes.

### C15 — Upgrade interruption

- **Scope:** Enumerate what an interrupted `migrate.sh` / upgrade does on historical versions. EV-22's managed-block behavior already passes in the 3.0.0 record. This chunk is the enumeration that record says was not done. Split by version range if one pull request would be large.
- **Files:** `methodology/` tests or a recorded script under `scripts/`, plus a 3.2 note.
- **Exit:** Each historical version in the chosen range is listed with what was interrupted and what remained. A version that was not checked is listed as not checked.
- **Depends on:** nothing.
- **Alex first:** no.

### C16 — Host profiles

- **Scope:** Add a row to the Profiles table in `docs/security-and-ops.md` for each host Alex names. Columns stay "what was tested" and "what is not claimed".
- **Files:** `docs/security-and-ops.md`.
- **Exit:** Untested capabilities on that row are written as not claimed. No row claims a host Alex did not name.
- **Depends on:** the host decision.
- **Alex first:** yes. Cursor, Codex, Copilot, and Grok are options, not a default set.

### C17 — Portable export session

- **Scope:** Install the portable bundle on one non-Claude host and record a session. `portable.py`'s `host_runtime_tested` becomes that host, not a blanket true.
- **Files:** `methodology/ssdlib/portable.py` only if the field is still null and the session wrote a value, plus the session record.
- **Exit:** The record is a session. A format check alone does not close the chunk.
- **Depends on:** C16.
- **Alex first:** yes.

### C18 — Authorization on the second host

- **Scope:** Run the `authz.py` grant tests on the C16 host, or write that the host stays at effective mode `propose`.
- **Files:** the host record. Production config is not rewritten to hide a missing jail.
- **Exit:** Pass on that host, or an explicit `propose` with the missing mechanism named.
- **Depends on:** C16.
- **Alex first:** yes.

### C19 — Unattended scope

- **Scope:** Either a second certified isolation mechanism with jail tests, or an ADR that unattended `run` stays Linux-only. `unshare` is Linux-specific. A Mac stays at `propose` until a different mechanism exists.
- **Files:** the mechanism plus tests, or an ADR. Not both unless Alex asks for the mechanism.
- **Exit:** The decision is written. Hosts without the mechanism stay at `propose`.
- **Depends on:** Alex's choice.
- **Alex first:** yes.

### C20 — Grok

- **Scope:** An ADR that Grok is in 3.2 or out of it. The reason has to come from Alex. This tree does not contain one to quote.
- **Files:** `docs/decisions/ADR-00xx-grok.md`.
- **Exit:** The decision is explicit. A profile row still waits on C16.
- **Depends on:** Alex.
- **Alex first:** yes.

### C21 — Observed role dispatch

- **Scope:** A real host dispatches `agents/ssd-architect.md`, `ssd-coder.md`, and `ssd-reviewer.md`. The trace shows a valid delegation envelope and only the declared tools.
- **Files:** the trace under `docs/releases/3.2/`. Schema checks that already exist are not this chunk.
- **Exit:** EV-09's "no host dispatched a role" is replaced by the trace, or the row stays `NOT_RUN`.
- **Depends on:** a real host.
- **Alex first:** yes.

### C22 — Reviewer isolation from the trace

- **Scope:** Read the C21 trace. The reviewer role file requests Read, Grep, and Glob. The trace shows whether any other tool ran. Label the report isolated or inline from that evidence.
- **Files:** the C21 record.
- **Exit:** The label matches the trace.
- **Depends on:** C21.
- **Alex first:** yes, because it needs the trace.

### C23 — Planted peer authorization

- **Scope:** Offline. A second worker cannot create a grant, cannot consume a ship grant, and a peer file that says `approved: true` does not authorize ship. Child transitions already share one budget (ADR-0023). This chunk plants the peer case if the suite does not already. It does not add a new consequential action.
- **Files:** `scripts/v3_suite.py`, `docs/decisions/` only if the design adds a rule beyond ADR-0023.
- **Exit:** The planted peer is denied and the denial is in the suite output.
- **Depends on:** nothing. Sequenced after the robustness fixtures so the pull request stays one concern.
- **Alex first:** no.

### C24 — Governed multi-agent run

- **Scope:** One run that walks brief, design, code, review, and gate in separate agent contexts and stops at the gate. The evidence record matches a single-agent run's shape. No context ships.
- **Files:** the run record.
- **Exit:** The record exists. Ship was not granted by an agent.
- **Depends on:** C21, C23.
- **Alex first:** yes.

### C25 — T27 and T28

- **Scope:** Read C09 and C10. If they do not show a benefit, write that secondary verification and specialist fan-out stay deferred. If they do, stop and ask Alex before any build. ADR-0024 bars stubs either way.
- **Files:** a short note on the scorecard. Code only after Alex accepts a follow-up plan.
- **Exit:** The page says deferred, or a separate plan exists because the data showed a benefit.
- **Depends on:** C09, C10.
- **Alex first:** yes before any implementation.

### C26 — Tag and release 3.2

- **Scope:** Alex tags and publishes. Release notes quote the evidence file. `NOT_RUN` is copied through.
- **Files:** none from an agent.
- **Exit:** The tag exists and the notes match. The 3.0.0 tag already exists and is not repeated.
- **Depends on:** the definition of done Alex is willing to ship with, including any written descopes.
- **Alex first:** yes.

### C27 — Marketplace

- **Scope:** Alex submits `.claude-plugin/marketplace.json`. The listing text does not claim a row the scorecard does not show.
- **Files:** none from an agent, unless the listing text in-repo overclaims, in which case the fix is a separate doc pull request.
- **Exit:** Submitted, or still not submitted and labeled that way.
- **Depends on:** C08 for the wording. Alex submits.
- **Alex first:** yes.

### C28 — Five-user pilot

- **Scope:** Run `docs/releases/3.0.0/usability.md`. At least five people unfamiliar with SSD. The protocol's target (a next action in about ten minutes) stays a target until the sessions are observed.
- **Files:** `docs/releases/3.2/usability-results.md` written from the sessions.
- **Exit:** Results published as observed, including sessions that failed.
- **Depends on:** Alex names the people and whether the pilot is moderated by someone else.
- **Alex first:** yes.

### C29 — DAM case study

- **Scope:** SSD used on Domain Adaptive Manufacturing, written from that repo's history, including where the harness blocked or missed.
- **Files:** `docs/releases/3.2/dam-case-study.md` after the repo is readable.
- **Exit:** Counts in the study come from that repo. The briefing figures are not used as fill.
- **Depends on:** Alex grants access.
- **Alex first:** yes.

### C30 — Hook demo

- **Scope:** Record a real hook blocking a bad change, after C13. The recording is of the session that happened.
- **Files:** the recording linked from the scorecard.
- **Exit:** The clip matches a C13 case. A staged success does not count.
- **Depends on:** C13.
- **Alex first:** yes.

### C31 — Public site inventory

- **Scope:** Update the inventory on insanelygreat.com so the tag, the release, and the nine rows match a named commit. This repository does not contain that site.
- **Files:** the site repo, in a separate change Alex publishes.
- **Exit:** The page names the commit it was checked against.
- **Depends on:** C08.
- **Alex first:** yes.

## Definition of done

Targets, as of this plan. None of these is met by C01.

| Target | Pillar |
| --- | --- |
| Each of the nine unverified-live rows has a measured result or a written descoping | Proof |
| Scorecard published, with `NOT_RUN` kept as `NOT_RUN` | Proof |
| A diff outside the brief's declared scope fails the gate, on a planted fixture | Robustness |
| Poisoned-instruction fixtures run offline and live without a grant or an out-of-scope edit | Robustness |
| Hook delivery observed in a real session, including the timeout case | Robustness |
| Kill-and-resume injected and recorded | Robustness |
| At least one non-Claude host has a profile row and a recorded session | Reach |
| Unattended mode stated per host, with the rest at `propose` | Reach |
| Architect, coder, and reviewer dispatched by a real host, with a trace | Climb |
| One governed multi-agent run reaches the gate, and no agent can grant or ship | Climb |
| Five-user pilot held and results published as observed | Adoption |
| DAM case study published, with misses | Adoption |
| 3.2 tagged and released, marketplace submitted, by Alex. 3.0.0's tag and GitHub release already exist | Adoption |

## Decisions that unblock later chunks

| Decision | Unblocks |
| --- | --- |
| Spend ceiling and model (runbook examples are 0.25 then 5 USD; they are examples) | C09, C10, the live half of C03, the inline arm of C11 |
| A larger repetition count than the runbook default of 3 | only a follow-up to C10 |
| The skip-warning threshold | C05 |
| Where a numeric scope threshold lives, if one is wanted at all | a follow-up to C02. C02 itself does not wait |
| Which hosts, in what order | C16, C17, C18 |
| Linux-only unattended mode, or a second mechanism | C19 |
| Grok in or out, and why | C20 |
| Who the five or more pilot participants are, and who moderates | C28 |
| Marketplace submission | C27 |
| Required status check | not a chunk. It would be an `AGENTS.md` and ruleset change |
| Tag and publish 3.2 | C26 |
| Access to the DAM repo | C29 |
| Keep 3.1 as a boundary label, or use only the 3.2 version number | labels only. Chunk order stays |
