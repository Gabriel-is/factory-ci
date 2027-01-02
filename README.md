# factory-ci

Reusable GitHub Actions workflows for the "dark factory": every change runs the same checks, and code merges only when they pass.

| Workflow | Checks |
|---|---|
| `rust.yml` | `cargo fmt --check`, `cargo clippy`, `cargo test` |
| `python.yml` | `ruff check`, optional extra command, `pytest` (via uv) |
| `ts.yml` | install, optional typecheck, test, optional e2e (node or deno) |
| `swift.yml` | `xcodebuild test` on an iOS simulator, or `swift test` |
| `security.yml` | gitleaks (secrets), osv-scanner (Cargo/npm/pip/Go deps), cargo-audit + npm audit (reports), semgrep `p/default` |

This repo also runs `security.yml` on itself: `self-security.yml` on every PR (Linux), and `nightly-macos-security.yml` nightly (macOS — see [below](#macos-coverage-is-nightly-not-per-pr-deliberate-2026-12-29)).

## New repos born ready: `bin/factory-new-repo`

Create a repo that is public-ready from commit 1 — noreply identity, AGPL-3.0 LICENSE, a README written for strangers, a sane `.gitignore`, and the `security.yml` scan (plus `ci.yml` for a known language) all in the first commit:

```
factory-new-repo <name> --lang rust|python|ts|node|swift|none [--description "..."] [--private] [--push]
```

- Sets the repo-local identity to `Gabriel-is <211889516+Gabriel-is@users.noreply.github.com>` before the first commit, so no real name or hostname is ever committed.
- `.gitignore` ignores `.env*`, `*.local` and `.mcp.json` by default (so secrets and local config are never committed) plus language build output.
- Public by default (public-by-default). `--private` starts private but keeps it public-ready for a later flip; it wires `security.yml`/`ci.yml` to the self-hosted Mini runner instead of hosted.
- `--push` creates the GitHub repo under `Gabriel-is` and pushes `main`. Without it, the scaffold is local only.
- AGPL text is copied from this repo's canonical `LICENSE` (or fetched from `Gabriel-is/factory-ci` via `gh`).

## Use

Add `.github/workflows/ci.yml` to a repo:

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]
jobs:
  rust:
    uses: Gabriel-is/factory-ci/.github/workflows/rust.yml@v1.1
    with:
      runs-on: '"ubuntu-latest"'
```

`runs-on` is JSON, so it can be a hosted label (`'"ubuntu-latest"'`) or a self-hosted label list (`'["self-hosted","macOS","ARM64"]'`).

**Never point a public repo at a self-hosted runner**: a pull request from a fork could run its code on that machine. Public repos use hosted runners; private repos use the self-hosted Mac mini.

See each workflow's `inputs:` block for the knobs. Every reusable-workflow job has `timeout-minutes` (default 30) and a read-only token.

**Command inputs are shell.** `test-command`, `extra-command`, `e2e-command`, `pre-command`, `sync-args`, `clippy-args` and the like are run with `eval`. Only ever pass constants from your own `ci.yml`, never event data such as PR titles or branch names.

## Security scan (`security.yml`)

Add `.github/workflows/security.yml` to a repo:

```yaml
name: security
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "23 9 * * *"
  workflow_dispatch:
permissions:
  contents: read
jobs:
  security:
    uses: Gabriel-is/factory-ci/.github/workflows/security.yml@v1.1
    with:
      runs-on: '"ubuntu-latest"'   # private repos: '["self-hosted","macOS","ARM64","mini"]'
```

- **PRs and pushes** scan only what changed and fail on: any secret in the new commits, any *new* dependency vulnerability with CVSS >= 9.0 that the base didn't have, and any *new* semgrep ERROR finding. Old findings don't block unrelated PRs.
- **Nightly / manual** runs scan everything (all history for secrets) and report only: the job summary and a `security-report` artifact (locations and counts, never secret values). The Aegis security role reads them.
- Tools are pinned binaries verified by SHA-256, downloaded into the runner's temp dir and deleted after the run, so nothing accumulates on the self-hosted Mini.
- False positives: `.gitleaksignore` (finding fingerprint), `# nosemgrep: <rule-id>` with a reason, or `osv-scanner.toml` `[[IgnoredVulns]]` with a reason and `ignoreUntil`.

### The secret scan carries one rule of our own, and proves it is alive every run

**gitleaks 8.30.1's default ruleset does not detect an AWS access key ID.** Measured against the same pinned binary this workflow downloads: a file containing nothing but `AKIA` + 16 uppercase alphanumerics produces **zero** findings, and `aws_access_key_id = <same>` — the contextual form, which you would expect a keyword-driven scanner to catch — produces zero as well.

A key ID alone is not a credential. It names the AWS account and the IAM user, and in practice it is committed a line away from the secret access key that *is* one. That pairing is the only reason this gap ever surfaced: in testing, the adjacent secret tripped `generic-api-key` while the key ID itself stayed invisible. Remove the neighbour and the scan goes quiet.

So `security.yml` layers one rule on top of whatever each repo already has:

- If the repo has a `.gitleaks.toml`, the generated config **extends from it** — its rules and its allowlists are inherited, including the base-branch copy the `setup` step swaps in for PR runs, so a PR still cannot silence its own findings. Repos with no config extend the default ruleset, exactly as before. `.gitleaksignore` is read from the repo root independently of `--config` and is untouched.
- The rule is anchored with `\b` on both sides, so it only matches a 20-character word. `SCREAMING_SNAKE` constants cannot match it — an underscore is not in `[A-Z0-9]`.
- `entropy = 3.0` screens out padded placeholders; real key IDs measure ~3.6–4.2.
- A rule-scoped allowlist drops AWS's own documented example keys. No real key ID ends in `EXAMPLE`.

**Measured false-positive rate: zero.** Run across eight repositories' working trees — `portal`, `goop` (the largest, 313 MB checked out), `morph`, `scrub-media`, `trees`, `garden`, `cone`, `burst` — the rule produced no findings. A plain `grep -E` for the key-ID shape across all eight found no matches at all, so the zero is a property of the corpus, not of a lucky threshold. A rule that floods every repo gets switched off, which is worse than not having it.

**Only this one rule was added.** Seven other common shapes were probed against the default ruleset first, and all seven were already caught: GitHub PAT, Slack bot token, Stripe live key, Google API key, GitLab PAT, Anthropic API key, OpenAI project key. (An Anthropic key of the wrong length is *not* caught, which is a reminder that these rules are length-sensitive, not a gap to patch.) The AWS access key ID was the real hole.

#### The canary

A scan never seen to fail is not evidence. So every run of the secret scan, in every repo, plants a freshly generated AWS-shaped key in a directory outside the worktree and **requires the scan to find it** before its clean result is believed. The key is 16 *distinct* characters, so its entropy is exactly 4.0 and the threshold above can never make the canary flaky; it is never written into the repo, and it is deleted immediately.

If the canary does not fire, the run records `gitleaks-canary-error` — a code distinct from `gitleaks-error` on purpose. `gitleaks-error` means gitleaks did not run; `gitleaks-canary-error` means it ran and came back blind, most likely because a repo's own `.gitleaks.toml` carries an allowlist broad enough to swallow the rule. Different diagnosis, different fix. Both feed the existing `fail-on-scanner-error` path, so a blind scan fails closed rather than passing quietly.

The canary was itself mutation-tested: given a repo whose `.gitleaks.toml` allowlists `AKIA[A-Z0-9]+`, the step emits the error and writes `gitleaks-canary-error`. A canary never seen to fail would be no better than the scan it is checking.

### macOS coverage is nightly, not per-PR (deliberate, 2026-12-29)

This repo scans itself (`self-security.yml`). It used to do that twice per PR, on Linux and on
macOS. The macOS leg now runs on a nightly schedule only, in `nightly-macos-security.yml`.

**Why.** GitHub's free macOS pool would not give that job a runner. On PR #8 the
`security-macos / security` check was cancelled twice with **no runner assigned and zero
steps** (15m2s and 15m1s, measured 2026-12-29). `factory-merge` rule 2 reads a cancelled check
as red, so *no* factory-ci PR could merge — including the gate hardening in #9. Retrying is
free but may never land; paying for macOS capacity is a money call. Gabe chose nightly-only
(Aegis decision 8).

**What this costs, plainly.** A problem that only shows up on macOS — the `darwin_arm64`
gitleaks/osv/cargo-audit binaries, the `shasum` fallback where Linux has `sha256sum`, anything
else platform-shaped — is now caught up to ~24 h *after* a change reaches `main`, instead of
before it merges. That is a real reduction in pre-merge checking, chosen knowingly, not an
accident. It is not a reduction in *findings* coverage: the scanners read the same files and
the same rules on both platforms, so secrets, dependency vulnerabilities and semgrep findings
are still caught pre-merge by the Linux leg. What moved to nightly is confidence that the
darwin toolchain itself still works — which matters because private repos run this scan on the
self-hosted Mac mini.

**What did not change.** The Linux leg still runs on every PR and every push to `main`, and its
`security / security` check is what satisfies gate rule 3 here. Removing it would reopen the
fail-open hole #9 closed.

**How a bad night reaches a human.** `nightly-macos-security.yml` runs with `fail-full: true`,
so findings fail the run rather than being filed as a report; a `notify` job then opens — or
comments on — a GitHub issue labelled `nightly-security`, which notifies the repo owner. It
fires on `cancelled` too, so "GitHub never gave us a runner" is reported as "the scan did not
happen", not as silence. A scheduled job whose only output is a red square in a tab nobody
opens is not a security control.

Revisit if free macOS capacity recovers or the repo starts paying for runners: put the job back
in `self-security.yml` and the per-PR check returns with no other change.

One thing to know about moving a check to a schedule: GitHub **disables a scheduled workflow
after 60 days with no repo activity**, and says so only by email. A nightly that has quietly
stopped existing looks exactly like a nightly that keeps passing. If factory-ci goes quiet for
two months, check that `nightly-macos-security` is still enabled
(`gh workflow list -R Gabriel-is/factory-ci`).

## The merge gate (`factory-merge`)

No human reviews code. GitHub Free can't enforce branch protection on private repos, so `bin/factory-merge` is the gate. It squash-merges a PR only when:

1. the PR is open, not a draft, targets the default branch and has no conflicts;
2. the head commit has at least one check run, all finished, and the latest run of each check is `success`, `skipped` or `neutral` (not all skipped); legacy commit statuses must all be `success`;
3. a **security scan check run is present on the head commit and concluded `success`**;
4. a factory review comment names the current head commit with `Verdict: PASS`, and none says FAIL. Only comments by the repo owner (plus logins in `FACTORY_REVIEWERS`, comma-separated; required for org-owned repos) count, and only the first `Verdict:` / `Reviewed-SHA:` lines (the header) are read, so a stranger's comment on a public PR can't pass or block it. The comment is posted with `factory-merge review` after a fresh-context AI reviewer (a separate agent that saw only the diff) has passed the change; the script can't prove that, so it is a process rule (see the skill).

```
factory-merge check  <owner/repo> <pr>
factory-merge review <owner/repo> <pr> PASS|FAIL <notes-file|->
factory-merge merge  <owner/repo> <pr>
```

### Why rule 3 is separate from rule 2

Rule 2 only punishes a check that exists and is red. A security scan that never ran attaches **no check run to the commit at all** — the dead-ref failure mode above produces a workflow run named after the raw path, with no jobs and no check run — so the PR's check list simply has no security entry, and rule 2 has nothing to complain about. The gate used to fail *open*: a repo with no security scan merged exactly as smoothly as one that passed. Rule 3 asserts presence, so absence is a refusal.

A check run counts as the security scan when any `/`-separated segment of its name is `security`, or starts with `security` followed by `-`, `_`, `.` or a space. GitHub names a reusable workflow's check `<caller job> / <called job>`, so the real scan appears as `security / security`, a per-platform caller as `security-macos / security`, and an inlined job as a bare `security`. Matching a whole segment rather than a substring keeps `CodeQL`, `frontend-security-docs`, `test-security` and `insecurity` from satisfying the rule.

`skipped` and `neutral` do **not** satisfy rule 3, even though rule 2 accepts them: a skipped scan is the same absence wearing a green tick.

**Fail closed.** If any part of the gate can't be determined — `gh` failed, a rate limit, a response of an unexpected shape — the merge is refused and the reason is printed (exit 1). A gate that passes because it errored is the same bug as one that passes because a check was absent.

**Override.** A repo with genuinely nothing to scan can merge with an explicit, logged exception:

```
factory-merge merge <owner/repo> <pr> --allow-missing-security-scan 'docs-only repo, no code and no dependencies'
```

The reason is required and must be at least 10 characters. It waives **absence only** — a security check that exists and is not green is never waived. Every use is loud in three places: three `!!   SECURITY SCAN OVERRIDE: ...` lines in the gate output, a `-- SECURITY SCAN OVERRIDDEN: <reason>` suffix on the `MERGED` line, and a durable comment on the PR itself (marker `<!-- factory-security-override -->`) naming the head commit and the reason. If that comment can't be posted, the merge is refused, because an override with no record is a silent skip.

The correct fix for almost every repo is not the override: add `.github/workflows/security.yml` from this repo (`bin/factory-new-repo` scaffolds it).

`bin/test-factory-merge` pins all of this offline, against check-run payloads captured from real commits: the
matching rule, both refusal cases, every fail-closed path, the wiring in `evaluate()`/`cmd_check()`, and the
merge path itself (the override record is posted before the merge, and a merge whose record cannot be posted is
refused). It runs on every PR here as the `gate-guard` check.

Rule 3 trusts the check's **name**, not its origin: any green check run with a `security`-shaped name satisfies
it, including one a PR's own workflow defines. Rule 4's trusted-reviewer requirement is the backstop. Requiring
the run to come from this repo's reusable workflow is possible (the check-runs API exposes the app and workflow
path) and is on the Aegis hardening backlog.

Public repos also get real GitHub protection on `main` (set by hand per repo, not by this tooling): required checks, no force-push, no deletion, no required human review. `skills/factory-merge/SKILL.md` is the Claude Code skill that drives it.

## Versions

**Tags are immutable snapshots. They are never moved.** Callers pin an exact tag — currently `@v1.1` — and a new release gets a new tag.

This replaces an earlier "the `v1` tag moves forward" policy, which caused a silent outage: `security.yml` was added after `v1` was cut and the tag was never moved, so every caller pinning `@v1` got a security job that GitHub could not resolve.

**What that looks like, precisely, because it is not what you would expect.** Measured on the last repo it happened to:

| | dead ref (`@v1`) | working ref (`@v1.1`) |
| --- | --- | --- |
| the run's `name` | the raw file path, `.github/workflows/security.yml`, rather than the workflow's `name:` | `security` |
| conclusion | `failure` | `success` |
| jobs | 0 | 1, 16 steps |
| duration | 0s (`created_at` == `updated_at`) | ~26s |
| log | `log not found` | ~645 lines, with a scan result table |
| **security check run on the commit** | **none** (unrelated checks still appear) | `security / security` |

That red entry, plus the run-failure email GitHub sends the triggering actor, is the whole of the warning — easy to read as "that flaky workflow again", especially when something else on the same commit is also red. The part that bites is the last row: **the dead workflow run creates no check run at all**, so the commit, the PR's check list and `bin/factory-merge`'s gate never see a security check — and a gate that requires only "every check that exists is green" is satisfied by a check that does not exist. That is how this gate used to fail *open*; [rule 3](#why-rule-3-is-separate-from-rule-2) now asserts the scan's presence, so the same dead ref is a refusal instead. A moving tag that nobody remembers to move is therefore invisible, whereas a stale exact pin is at least auditable:

```
gh api repos/<owner>/<repo>/contents/.github/workflows/security.yml \
  -H "Accept: application/vnd.github.raw" | grep factory-ci
```

`bin/factory-new-repo` defaults to the current tag and refuses to scaffold a ref that does not carry the workflows it is about to reference.

**That guard only covers repos born from the scaffolder.** A hand-written workflow, or a bad edit to an existing one, still produces a missing check — which is why the merge gate asserts the scan separately (rule 3) rather than trusting the scaffolder. The `gh api` pin check just above, and the per-repo audit loop further down, are the second backstop, for repos whose pin is stale but resolvable.

| tag | contains |
| --- | --- |
| `v1` | reusable language CI (`python`, `rust`, `swift`, `ts`) only — **no `security.yml`** |
| `v1.1` | the above, byte-identical, plus `security.yml` (and this repo's own `self-security.yml`) |

Immutable tags have one cost, and it is the mirror of the bug above: **a fix to `security.yml` does not reach any existing caller on its own.** Under the old moving-tag policy it would have. So cutting a tag is not done until the callers are moved.

When cutting a new tag, in the same PR:

1. bump the `--ci-ref` default in `bin/factory-new-repo`;
2. bump the examples above and the per-workflow header comments;
3. add a row to the tag table.

Then, before calling the release done, list every caller and open a bump PR for each:

```
for r in $(gh repo list Gabriel-is --limit 200 --json name --jq '.[].name'); do
  for f in $(gh api "repos/Gabriel-is/$r/contents/.github/workflows" --jq '.[].name' 2>/dev/null); do
    gh api "repos/Gabriel-is/$r/contents/.github/workflows/$f" \
      -H "Accept: application/vnd.github.raw" 2>/dev/null \
      | grep -o "factory-ci/\.github/workflows/[a-z-]*\.yml@[A-Za-z0-9._-]*" \
      | sed "s|^|$r $f |"
  done
done
```

Run the same loop to audit for stale pins at any time. `bin/test-factory-new-repo` covers the scaffolder's ref guard and runs on every PR here.

## License

AGPL-3.0. See [LICENSE](LICENSE).
