---
name: factory-merge
description: Merge a pull request through the dark-factory gate (all checks green + one fresh-context AI review). Use when asked to merge a PR on any Gabriel-is repo, to "ship", "land" or "factory-merge" a PR, or when your own PR's CI has gone green and it is ready to merge. Never merge a Gabriel-is PR any other way.
---

# factory-merge

No human reviews code. A PR merges only when a script says the gate is met. On private repos (GitHub Free) GitHub cannot enforce this, so the script IS the gate. On public repos GitHub branch protection also enforces the checks.

The script: `~/.local/bin/factory-merge` (source: `Gabriel-is/factory-ci`, `bin/factory-merge`).

## The gate

`factory-merge merge` squash-merges only when all of these hold:

1. PR open, not draft, targets the default branch, no conflicts.
2. Head commit has at least one check run, all finished, each `success`, `skipped` or `neutral` (not all skipped). Legacy statuses all `success`.
3. A **security scan check run is present on the head commit and concluded `success`**. Rule 2 only punishes a check that exists and is red; a scan that never ran attaches no check run at all, so presence is asserted separately. A check counts when any `/`-separated segment of its name is `security` or starts with `security` plus a separator (`security / security`, `security-macos / security`, a bare `security`). `skipped` and `neutral` do not count here.
4. A factory review comment by a trusted login (the repo owner, plus `FACTORY_REVIEWERS`) exists for the current head commit with `Verdict: PASS`, and none says FAIL. Marker comments from anyone else are ignored. Pushing a new commit makes the review stale, so review again.

It merges with `--match-head-commit`, so a push that lands mid-merge aborts it. The gate fails **closed**: if it can't be determined (gh failure, rate limit, an unexpected API shape) it refuses and says why.

If the gate refuses for a missing security scan, the fix is almost always to add `.github/workflows/security.yml` from `Gabriel-is/factory-ci` to that repo (pinned to a ref that HAS it — `bin/factory-new-repo` scaffolds it correctly) and push. Only a repo with genuinely nothing to scan uses the explicit override, and the reason goes in a comment on the PR:

```
factory-merge merge Gabriel-is/<repo> <n> --allow-missing-security-scan '<why this repo has nothing to scan>'
```

It waives absence only — a security check that exists and is not green is never waived. Never reach for it to get a merge unstuck.

## Steps

1. Wait for CI: `gh pr checks <n> -R Gabriel-is/<repo> --watch`. If anything is red, fix it (new commit) and wait again. Never merge red, never disable a suite to get green.
2. Get a fresh-context review: spawn ONE separate subagent (Agent tool, general-purpose). Give it only the repo, the PR number and this brief, not your own reasoning or conclusions:

   > Review PR #<n> in Gabriel-is/<repo>. Read the diff with `gh pr diff <n> -R Gabriel-is/<repo>` and anything in the repo you need for context. Look for bugs, security problems (secrets, self-hosted runners on public repos, injection), broken behaviour and missing tests. Ignore style nits. Reply with first line `PASS` or `FAIL`, then a short list of findings (blocking ones marked BLOCKING). FAIL only for blocking findings.

3. Post its verdict and notes verbatim:
   ```
   factory-merge review Gabriel-is/<repo> <n> PASS|FAIL notes.md   # or - for stdin
   ```
   One round only. If it FAILs, fix the blocking findings, push, and repeat from step 1 with a NEW subagent.
4. Merge: `factory-merge merge Gabriel-is/<repo> <n>`. If it refuses, read the `NO` lines and fix the cause; do not work around the gate.
5. `factory-merge check Gabriel-is/<repo> <n>` reports without merging.

## Rules

- Don't merge any other way: no `gh pr merge`, no pushing to main, no GitHub UI.
- The reviewer must be a fresh subagent, never the session that wrote the code.
- Public repos run CI on hosted runners only. Self-hosted runners (the Mac mini) are only for private repos.
