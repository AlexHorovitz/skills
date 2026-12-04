<!-- Chapter of ssd/SKILL.md (spine). Loaded on demand by the /ssd orchestrator. License: see /LICENSE. -->

## Methodology Enforcement (runs on /ssd gate)

Before `/ssd gate` passes, the orchestrator invokes the executable gate-rules script and refuses to
pass on any FAIL:

```bash
bash methodology/gate-rules.sh --base <base-branch> --json
```

The script (defined in `methodology/SKILL.md` § "Gate Rules — Executable") emits structured results
per rule. Each rule maps to a principle in `methodology/core.md`.

| Rule (script) | Doctrine cite | What it checks |
|---|---|---|
| `wip-commits` | core.md §4 | `git log <base>..HEAD --grep='WIP\|checkpoint\|TODO.*tomorrow\|FIXME.*later' -i` is empty |
| `tests-pass` | core.md §1 | Project's `test_command` (from `.ssd/project.yml`) exits 0 |
| `feature-flag-present` | core.md §3 | Project's `feature_flag_marker` appears in non-doc changed files (skipped for documentation/config-only diffs) |
| `adr-delta` | core.md §2 | If architectural diff > 200 lines outside test/doc/migration scope, the ADR directory has a new or modified ADR. **The directory is configurable** via `project.yml.ssd.adr_dir` (or `gate.yml`), defaulting to `docs/decisions/` — a project whose spec requires *tracked* ADRs cannot use the default under `private` mode, where `docs/decisions/` is gitignored, and before this was configurable the rule probed an empty directory and FAILed forever while the ADRs sat committed elsewhere. **A diff is checked first** and taken whatever the mode, because it is the strongest evidence. Only when the diff shows no ADR **and** `gitignore_mode: private` does the rule fall back to a **worktree probe** (an `ADR-*.md` with mtime newer than the base commit): under private mode the ADRs may be gitignored or merely uncommitted, and demanding a committed delta the mode forbids would deadlock against `no-leaky-state` — both FAIL on any change over the threshold, an unpassable gate ([ADR-0017](../../docs/decisions/ADR-0017-private-mode.md)). The mtime probe is deliberately weaker than a diff and says so in its detail string. |
| `scope-within-brief` | [ADR-0026](../../docs/decisions/ADR-0026-scope-within-brief.md) | When a brief for a feature slug in the diff declares `allowed_paths` in its frontmatter, every changed path outside `.ssd/` must match that list (gitignore-style). An empty list allows no product path. No declaration, or a diff that never touches `.ssd/features/<slug>/`, is SKIP. A SKIP did not run. There is no file-count budget. Paths under `.ssd/` are the workstream record. A list in the brief body is ignored. |
| `frontmatter-valid` | ADR-0006 | Every changed `.ssd/features/<slug>/*.md` and `.ssd/milestones/<topic>/*.md` artifact validates against its skill schema (via `methodology/frontmatter-validate.py`) |
| `no-leaky-state` | [ADR-0008](../../docs/decisions/ADR-0008-ssd-commit-split.md) · [ADR-0017](../../docs/decisions/ADR-0017-private-mode.md) | No file matching the `.ssd/` selective-commit deny-list (machine state: `current.yml`, `init-log.md`, `archive/`, `audits/`, etc., plus project-supplied `project.yml.ssd.gitignored_state`) appears in the diff. Catches force-add and edited-gitignore bypasses. SKIPs cleanly on `gitignore_mode: blanket`. Under `private` it runs against an expanded deny-list (all of `.ssd/` + the three `docs/` trees) and is the primary enforcement of the privacy boundary. An **unrecognized** `gitignore_mode` value now **FAILs** — it used to SKIP, so a typo silently disabled leak detection. |
| `deviations-recorded` <span style="color:#0a84ff">new in v2.13.0</span> | [ADR-0019](../../docs/decisions/ADR-0019-rail-deviation-records.md) | The **reader** half of rail deviation records. On a `VERSION` bump, a feature directory that shipped code must either have walked each in-scope rail step or carry a `rail_deviations` entry saying why not. Scoped to **step 2** (systems-designer) and **step 6** (deploy log) — step 4 is `rails-walked`'s job and checking it here would produce two FAILs for one cause. **Step 2 is in scope only when `production_runtime` resolves true** (ADR-0015 chain); without that read the rule's first act on a markdown library would be to demand records for features that never needed them. Write a record with `methodology/deviation.sh`. |
| `store-link-sane` | [ADR-0018](../../docs/decisions/ADR-0018-ssd-artifact-store.md) | (v2.10.0+) When `.ssd` is a **symlink** into a private artifact store, the link must be safe: gitignored, **not tracked**, target present, content reachable through it, mode not `selective`, and `project.yml` in agreement. Every failure mode is a **FAIL, never a SKIP**, because each is a silent leak or data-loss path — a tracked symlink means the absolute store path (the user's home directory) is already committed in the repo they are keeping private. SKIPs cleanly for every project whose `.ssd` is an ordinary directory. |
| `skill-version-sync` | core.md §2 | Each `<project-root>/*/SKILL.md`'s required-frontmatter example `version:` matches that file's `**Version:**` banner (via `frontmatter-validate.py --check-skill-examples`). SKIPs files using a placeholder example or projects with no in-repo SKILL.md example blocks. |
| `rails-walked` | [ADR-0003](../../docs/decisions/ADR-0003-rails-as-canonical-path.md) · `rails.md` invariant 4 | (v2.11.0+) **The first gate rule that checks a rails invariant.** When a change set bumps `VERSION` — i.e. claims to be a release — every `.ssd/features/<slug>/` directory it touches must contain a code review whose frontmatter says `gate_pass: true`. Deliberately release-scoped: you commit a brief long before a review exists, and a rule that demanded one on every push would be turned off inside a week. Only `code-review*.md` / `round-*.md` artifacts count — `feynman.md` also carries `gate_pass:`, and a passing epistemic audit is not a code review. **Known blind spots, stated rather than implied:** a release touching no feature directory is unchecked (SKIP), and the rule does not verify the review belongs to the *iteration* being shipped. Added because PR #43 shipped v2.10.0 with zero review artifacts while all eleven other rules were green — for eleven releases the gate checked hygiene and not one rails invariant ([Feynman audit 2026-09-01](../../.ssd/milestones/2026-09-01-feynman-audit/feynman.md), C3). |
| `feynman-clean` | [ADR-0016](../../docs/decisions/ADR-0016-feynman-orchestrator-integration.md) | (v2.7.0+) Any `feynman.md` in the change set reports `claim_counts.contradicted == 0` and `theater == 0`. Reads the **counters, not `gate_pass`** (a rule cleared by flipping one boolean lets the report judge itself) and **frontmatter only, never the body** (report prose legitimately contains lines that look like counters). SKIPs when no audit is in scope — not running `/feynman` is not a violation — so a PASS means "no failing audit in this change set", **not** "this project's beliefs are calibrated". Under `gitignore_mode: private` it globs reports **on disk** instead of filtering the diff; diff-scoping would leave it permanently toothless there ([ADR-0017](../../docs/decisions/ADR-0017-private-mode.md)). |
| `issue-sync-current` | [ADR-0014](../../docs/decisions/ADR-0014-github-issue-state-tracking.md) | (v2.4.0+) Informational GitHub mirror check. FAILs only on hard drift: a recorded issue closed while its workstream is active, or a `ssd:phase/*` label disagreeing with local phase. SKIPs by default (tracking off, no `gh`, or no issue binding); checks bindings before any network call. **v2.9.0 fixed a defect that made this rule structurally unable to pass:** its workstream parser treated every nested `- ` line as a new workstream boundary, but `rail_deviations`, `adrs_authored` and `touches` are all list fields — so one workstream fragmented into ~18 records, the record carrying `issue:` had an empty slug, and the rule reported *"gh lookups all failed"* having made **zero** `gh` calls. It had almost certainly never passed on a real workstream since shipping. The parser is now indent-aware. |
| `migration-manifest-current` | [ADR-0013](../../docs/decisions/ADR-0013-project-upgrade-migration-manifest.md) | (v1.24.0+) `methodology/migrations.yml` is structurally healthy: required fields per entry, unique `id`s, ascending `introduced_in` (append-only), none newer than `VERSION`. Closes R2 (manifest drift) at the structural level. SKIPs cleanly in any project without `methodology/migrations.yml` (i.e. everything except the SSD skills-library repo itself). The "a convention changed but no entry was added" judgment remains a documented human release obligation. |

**Diff scope vs worktree scope (v2.8.0+, [ADR-0017](../../docs/decisions/ADR-0017-private-mode.md)).**
Rules that read SSD *artifacts* resolve their scope through `artifact_scope()`: `diff` normally,
`worktree` under `gitignore_mode: private`, where no SSD artifact is ever tracked and diff-scoping would
make a rule structurally unable to fire. `adr-delta` and `feynman-clean` carry the fallback;
`frontmatter-valid` already had an equivalent no-diff branch and needed no change. Worktree scope is
strictly weaker than diff scope, and every rule using it says so in its output.

Rule outputs:
- `PASS` — rule applied and verified.
- `SKIP` — rule didn't apply (no test command in `project.yml`, no diff vs base, doc-only change, etc.).
- `FAIL` — rule applied and was violated.

The script exits non-zero on any FAIL. The orchestrator parses the structured output, names the
failing rule with its doctrine cite, and refuses to pass the gate.

"I know better" is not an override — and, today, **neither is anything else**: `/ssd ship --force`
is unimplemented and `rail_deviations:` is never written (Feynman audit 2026-09-01, C4). A deliberate
exception is taken by merging past a red gate and **writing down why, by hand**, in the deploy log's
rail-deviations table. That is the whole mechanism. Direct invocation of the script is supported for
CI:

```bash
bash methodology/gate-rules.sh --base main           # text mode
bash methodology/gate-rules.sh --base main --json    # JSON for jq / CI parsing
```

See [ADR-0005](../../docs/decisions/ADR-0005-gate-execution-model.md) for why this is a bash script
rather than orchestrator-internal LLM checks.

**Cross-workstream overlap check (v1.17.0+).** When `/ssd gate` runs on a workstream that has
peers in `current.yml.active[]`, the orchestrator additionally (a) updates the gated workstream's
`touches:` by unioning `git diff --name-only <base>...HEAD` into the recorded list, and (b)
invokes `code-reviewer` which consults the peers' `touches:` fields and emits informational
OVERLAP-N findings (SUGGESTION tier) for any file-set intersections. The gate is NOT blocked
by overlap. See [`code-reviewer/SKILL.md`](../../code-reviewer/SKILL.md) § "Cross-Workstream Overlap
Check" for the full algorithm and [ADR-0007](../../docs/decisions/ADR-0007-parallel-features.md)
for the design rationale.

**Workstream-aware base detection (v1.17.0).** The default `--base main` for `gate-rules.sh`
is kept by design — the script remains standalone and CI-friendly. The orchestrator, when
invoking the script on behalf of a workstream, passes `--base <ref>` explicitly (typically
`origin/main`). Future iteration D's `/ssd workstream` commands may introduce a `base:` field
on the workstream entry; until then the orchestrator computes the appropriate base from the
git context.

---

