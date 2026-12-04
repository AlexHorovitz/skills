# ADR-0026: A brief may declare the product paths a diff is allowed to touch

## Status

Accepted — 2026-12-04 — gate rule `scope-within-brief`.

Extends the gate. Does not add a file-count budget. Does not close the question of whether a numeric threshold should live on the project, on the brief, or on both. That question stays open. This ADR is the path-list half only.

## Context

The failure mode is a diff that rewrites files the brief did not name. `adr-delta` checks something else: a large architectural diff must touch an ADR. It does not read a brief. None of the previous gate rules compared the diff to a declared path list.

A number of extra files would be a threshold this change would have to invent. The 3.2 workstream plan (ADR-0025) leaves that number, and where it would live, for Alex.

## Decision

1. Optional brief frontmatter `allowed_paths` is a gitignore-style list, matched by the same rules as `gitignored_state` (`**`, `*`, `?`, a trailing `/`). The authored schema records the field as optional. Historical briefs that omit it stay valid.
2. A brief is binding when its feature slug appears in the diff. The root `00-brief.md` binds for that slug. An iteration `brief.md` binds when that iteration is in the diff. Patterns from every binding brief that declares the key are unioned.
3. When at least one binding brief declares the key, every changed path outside `.ssd/` must match a pattern. An empty list allows no product path. Paths under `.ssd/` are the workstream record and are not counted as product overreach.
4. When no binding brief declares the key, the rule SKIPs. A diff that never touches `.ssd/features/<slug>/` SKIPs, including a later commit that edits product files while the brief sits unchanged on the base. SKIP means the check did not run.
5. The list is read from the frontmatter block only. A list in the brief body with the same name is ignored.
6. There is no `gate.yml` key and no numeric budget in this rule.

## Revisit when

- Alex chooses a numeric budget, or a project-level scope key, or both. Add it in a follow-up. Do not silently treat this path list as that decision.
- A product-only diff, with the declaring brief already on the base, needs to fail. Today it SKIPs. Binding it needs a way to know which brief applies without guessing every historical brief in the tree.
- Union across briefs hides an overreach that one of the briefs would have rejected. A pull request that touches two declaring workstreams is the case.
- The overreach is files placed under `.ssd/` rather than in product paths. This rule does not look there.
- The same diff widens `allowed_paths` to match the extra files. The rule compares the diff to the declaration. It does not judge how the declaration got there.

## Consequences

Existing projects that never declare `allowed_paths` stay SKIP on this rule. The gate summary already says a skip is a check that did not run. This repository does not declare the key, so its own pull requests SKIP until a brief opts in.

Flow-list form splits on commas. A path that contains a comma has to be written as a block-list item.
