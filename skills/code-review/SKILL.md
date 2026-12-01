---
name: code-review
description: "Review code changes against their issue and PR, grade the risks, and give a human review order. Use when the user asks to review a branch, local diff, or PR, or when an implementation finishes and needs review."
---

Review the change, report confirmed findings grouped by risk, and give the human a review order with inline reading notes in Crit. Read code and run bounded checks; edit no project files, commit nothing, push nothing, and post no remote comments. Crit reading notes are the permitted review annotation output. When another skill calls this skill, that caller decides which findings to fix.

End state: the issue and PR context is understood, all five review assignments have a result or an explicit coverage gap, every reported finding is verified against the reviewed revision, correctness evidence accounts for every requirement and significant changed behavior, the human review order accounts for every changed file, and Crit reading notes are published or their delivery gaps reported. Stop and report when the target or base cannot be resolved, the code cannot be read, or there is no change to review. Report unavailable context as a limitation rather than inventing requirements.

## Modes

- Full review (default): the whole change, every reviewer at the full deadline.
- Re-review: the caller passes a round number, the previous round's findings, and the base of the fix diff. Read [`rounds.md`](rounds.md) before preparing.

For backports, identify the source revision and include it in the shared brief. Treat its code quality as already accepted: review fidelity to the source logic and coding style, target-branch compatibility, and regressions. Apply the `code-quality` rubric only to compatibility adaptations introduced by the backport; inherited quality concerns and opportunities to rewrite logic or refactor the ported code are outside review scope. Give this scope to every reviewer.

## Prepare the review

1. Resolve the target from the user or calling skill: a PR number, URL, `<owner>/<repo>#<n>`, branch, or local changes. Without a target, review the current local branch. For GitHub, resolve the repo from the reference or `git remote -v`; on a fork use upstream for the tracker. Pass `--repo <owner>/<repo>` to every `gh` call.

2. Pin the change:
   - For a PR, read `gh pr view <n> --repo <r> --json number,title,url,state,isDraft,baseRefName,baseRefOid,headRefName,headRefOid,body,files,closingIssuesReferences,statusCheckRollup,reviews,comments` and the paginated inline comments with `gh api repos/<r>/pulls/<n>/comments --paginate`. Read the full `gh pr diff <n> --repo <r>`. Use the recorded base and head SHAs for surrounding code; a local checkout is usable only if it matches the revision being reviewed. Fetch review-thread resolution state when needed to distinguish settled discussion from open objections. If the PR head changes during collection, refresh the context before dispatch.
   - For local changes, use the base named by the user or caller; otherwise use `git merge-base HEAD <remote>/<default>` with the repo's default branch, upstream on a fork. Read `git diff <base>`, `git log --oneline <base>..HEAD`, and every untracked file from `git status --porcelain`. The scope includes committed and uncommitted changes. Record HEAD, base, and working-tree state so later edits are not silently mixed into the review.

3. Read the issues and PR discussion to establish the problem. Use issues named by the user or caller, linked by the PR, or referenced in the branch and commit messages. Read each issue body and all comments, including linked acceptance criteria and decisions that change scope. For a local branch, also read an associated PR when one exists. Use a local spec when the caller names one. Produce a shared brief: problem, requirements, explicitly excluded scope, design decisions already accepted (existing mechanisms reused or replaced, non-hermetic access accepted), unresolved decisions, and sources. When no issue or PR exists, derive intent from the available request and commits and label it as inferred. Distinguish explicit exclusions from work merely absent from the diff.

4. Collect applicable rules from `CODING_STANDARDS.md`, `CONTRIBUTING.md`, root `AGENTS.md` (or a non-stub `CLAUDE.md`), and nested instructions governing changed paths. Call the Skill tool with "code-quality" and include its rubric in the brief. Identify relevant callers, consumers, configuration, schemas, and test commands. Share the target revisions, diff, requirements brief, rules, rubric, code access method, and check/CI results with every subagent. Preparation is complete when each reviewer can inspect the same change and trace its requirements to sources.

## Five subagent reviews

Create exactly five subagents, one for each assignment below. Dispatch every subagent on the harness's most capable model tier. Run them concurrently where capacity permits; if fewer than five slots are available, launch the remaining assignments as slots free up. Each subagent reviews the entire relevant change through its assigned lens and may read surrounding code. It must not delegate again or invoke this skill recursively.

Each subagent has a maximum of eight minutes of wall-clock time from dispatch (a re-review sets a shorter round deadline), including reading, checks, and reporting. Give it an absolute deadline and require it to return partial results before that deadline. Track each deadline in the parent, use bounded waits and command timeouts that fit the remaining budget, and stop or interrupt an unfinished subagent at its deadline. Do not extend the budget by restarting its assignment. If delegation is unavailable, report that the five-agent review could not run and mark its coverage incomplete.

| Subagent | Assignment | Required coverage |
| --- | --- | --- |
| Correctness | Does the code implement all requirements? What is outside this implementation's scope? | Map requirements to code; identify missing, wrong, or extra behavior. Separate agreed exclusions from unimplemented requirements and inferred scope. For backports, verify that the target branch's release settings are preserved by default, including image repository, tag, digest, chart version, and `appVersion`. Changes require a user request or an explicit requirement in the repo's backport/release rules; a change in the source commit alone is not sufficient justification. |
| Boundaries | Are Owns, Delegates, and Must not do respected, including implicit assumptions? | Establish each changed component's responsibilities from contracts, callers, and prior behavior. Trace input validation and transformation, output shape and semantics, delegated work, forbidden responsibilities, and wiring through call sites, registration, configuration, and dependency injection. Cite evidence for implicit assumptions. |
| System | Does the change preserve Invariants and coexist with system assumptions and existing tech debt? | Trace affected flows beyond the changed files. For each changed shared file, including configuration and tests, trace its consumers and inventory other affected features, including those outside the spec. Check that each feature preserves its prior behavior except for explicitly agreed changes; report the evidence or a verification gap for each. Check relevant state transitions, ordering, concurrency, persistence, compatibility, failure recovery, and workarounds. List every non-hermetic access the change adds at build, test, or CI time and whether the system already assumes it. Show the concrete interaction through which an existing assumption or tech debt would cause a failure. |
| Tests | Do tests cover relevant Edge Cases and fit the test pyramid? | Compare changed behavior with existing and new tests: boundaries, empty or invalid inputs, failure paths, and relevant state or concurrency cases. Verify that regression checks cover the other features affected by shared file changes, using the System reviewer's inventory. When shared test files change, compare with the base revision to establish that those checks still exercise the behavior to preserve. Assess assertions, mocks, and test level: broad fast unit coverage, focused integration coverage of real seams, and selective end-to-end coverage of critical flows. Use the repo's architecture and documented test strategy; require no fixed ratios. |
| Quality | Does the changed code meet the `code-quality` rubric? | Apply every rubric category to the changed code and its tests, with accepted design decisions from the brief taken as given. |

Give every subagent these reporting rules:

- Return findings with a proposed risk grade, changed file and line, concrete trigger, consequence, and supporting code or requirement source. Trace surrounding code as needed, but anchor the finding in the reviewed change.
- Separate confirmed defects from design alternatives, unresolved intent, and unverifiable assumptions. A reasonable alternative alone is not a defect. A standards finding cites the exact rule and its source; skip style already enforced by the repo's formatter or linter.
- Report files and flows checked, requirement coverage relevant to the assignment, commands and results, and anything left unverified. Run only relevant repo-defined checks that fit the deadline and avoid shared infrastructure; record skips. Coordinate checks through the parent so reviewers can reuse results and avoid competing runs. The tests reviewer may run focused checks; static inspection and CI status alone do not establish a local test pass.
- Finish with `complete` or `partial`, explaining coverage gaps, unavailable evidence, or timeout. Use `None found` when no supported finding was found; never equate incomplete coverage with a clean bill of health.

## Consolidate and grade

Deduplicate findings by root cause, preserving distinct consequences and supporting evidence. Open the cited hunk and trace the trigger before accepting each finding. Drop unsupported claims; place unresolved intent, design choices, open review disagreements, and behavior needing unavailable runtime or domain evidence under human confirmation. Every non-hermetic access the change adds also goes under human confirmation, accepted or not, with the system assumption it follows or the hermetic alternative that was available. If the reviewed revision or local files changed during review, mark the affected coverage stale and incomplete rather than applying old findings to new code.

Assign the final grade by concrete impact, reachability, blast radius, and reversibility. The review lens does not determine severity. Missing tests alone do not prove a production defect.

| Grade | Rule |
| --- | --- |
| critical | A demonstrated reachable path to catastrophic impact, such as widespread irreversible data loss, broad security compromise, or system-wide outage, with no effective containment or practical recovery. |
| high | A reachable defect causing serious impact, such as data corruption, an auth bypass, a broken critical flow, or incompatible API/schema behavior affecting existing consumers. A check that silently stops checking on a critical path is high. Impact is substantial but does not meet critical scope or irreversibility. |
| medium | A reachable defect with limited impact, incomplete requirements, a concrete error-handling or performance gap, missing meaningful coverage of changed behavior, or a `code-quality` finding in changed core logic that leaves a reader unable to verify it without re-deriving it. State the affected case and consequence. |
| low | A minor issue with limited functional impact, such as misleading documentation, local maintainability problems, or a documented convention breach. Explain its concrete cost. |

Use the highest grade supported by evidence, not a hypothetical worst case. List `None found` for empty grades. Report coverage limits separately from risk severity.

## Correctness evidence

Show what supports the change being correct, including when no defects are found. Map every requirement and significant changed behavior to the implementing file and symbol, a concrete input or scenario with its expected outcome, and the evidence that establishes the observed result. Include relevant failure paths and preserved behavior of affected consumers. Reuse the five reviewers' evidence and coordinated checks.

For executed checks, give the reproducible command or procedure, reviewed revision, and observed result with the relevant assertion, output excerpt, or artifact. Tie CI evidence to the reviewed revision and the specific behavior it checks. For static evidence, cite the code path and explain how it produces the expected outcome for the scenario; label it as static inspection. A green suite or `None found` alone does not establish requirement coverage. Mark behavior without sufficient evidence as unverified, state what remains to be checked, and bound the correctness conclusion to the evidence available.

## Human review order

Plan the route a human reviewer takes through the change so they spend the least time and can assemble the logic as they go. Account for every changed file, including tests, configuration, documentation, deletions, renames, and generated files.

- Start with one stop that orients: the entry point or contract that states what the change does.
- For code, make each changed function or method its own stop. Split a long function into multiple stops at logical stages, branches, or failure paths, each with its own verification focus and line anchor. A stop covers one function or one part of it; name the symbol and the relevant lines.
- Follow the execution or data flow from there through the core logic and its failure handling. Put each test next to the behavior it checks, so the reader verifies a rule right after reading it.
- For code outside functions and for non-code files, use the relevant declaration, block, or section as the stop. Group purely mechanical and generated changes into a final skim stop, naming every file and its generator when known.

Give each stop a review priority, separate from finding grades:

| Priority | Criteria |
| --- | --- |
| High | Changes core behavior, has effects that rollback does not recover (data writes, migrations, external consumers), or carries a critical or high finding. |
| Medium | Changes supporting behavior with recoverable effects, or core impact or reversibility is uncertain. |
| Low | Local, readily reversible, outside core behavior, with no evidence of downstream impact. |

For each stop, state what to verify in one or two sentences and which findings sit there. For a Low stop, one sentence on what to skim.

## Crit reading notes

After consolidating the review and planning the human review order, publish inline notes through Crit. Read [`crit-notes.md`](crit-notes.md) for scope, note format, anchors, and delivery checks. The parent reviewer owns these notes so subagent results become one consistent reading route.

## Report

Write the full report in chat in the user's language. Use plain Markdown and cite sources inline. Give each finding in full.

```markdown
# Code review: <target>

Scope: <base and head SHAs, local working-tree state, mode and round>
Checks: <commands and results; CI state; skips and reasons>
Review coverage: <each subagent: complete | partial; timeout or other gaps>
Crit notes: <published count; delivery gaps and reasons>

## Correctness evidence
| Requirement or changed behavior | Implementation | Scenario and expected outcome | Evidence and observed result | Verification gap |
| --- | --- | --- | --- | --- |
| <source-backed requirement or behavior> | <file:symbol> | <concrete case> | <executed check, CI artifact, or static trace, with revision and result> | <remaining check or none> |

## Human review order
1. <High|Medium|Low> <file:symbol or lines> - <what to verify> - <findings here>
2. ...
N. Low, skim: <grouped files>

## Risks
### critical
- <file:line - defect - trigger - consequence - evidence>
### high
- ...
### medium
- ...
### low
- ...

## Needs human confirmation
- <intent | design choice | non-hermetic access | unverifiable | open thread> - <question, evidence, and why unresolved; alternatives and tradeoffs for design choices>

## Previous findings (re-review only)
- <finding> - <fixed | not fixed | fixed with a new problem> - <evidence>

## Sources and limitations
<problem and requirements in two sentences, issue/PR links, rules, unverified paths, stale revisions, and incomplete assignments>
```
