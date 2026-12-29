# factory-ci

Reusable GitHub Actions workflows for the "dark factory": every change runs the same checks, and code merges only when they pass.

| Workflow | Checks |
|---|---|
| `rust.yml` | `cargo fmt --check`, `cargo clippy`, `cargo test` |
| `python.yml` | `ruff check`, optional extra command, `pytest` (via uv) |
| `ts.yml` | install, optional typecheck, test, optional e2e (node or deno) |
| `swift.yml` | `xcodebuild test` on an iOS simulator, or `swift test` |
| `security.yml` | gitleaks (secrets), osv-scanner (Cargo/npm/pip/Go deps), cargo-audit + npm audit (reports), semgrep `p/default` |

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

## The merge gate (`factory-merge`)

No human reviews code. GitHub Free can't enforce branch protection on private repos, so `bin/factory-merge` is the gate. It squash-merges a PR only when:

1. the PR is open, not a draft, targets the default branch and has no conflicts;
2. the head commit has at least one check run, all finished, and the latest run of each check is `success`, `skipped` or `neutral` (not all skipped); legacy commit statuses must all be `success`;
3. a factory review comment names the current head commit with `Verdict: PASS`, and none says FAIL. Only comments by the repo owner (plus logins in `FACTORY_REVIEWERS`, comma-separated; required for org-owned repos) count, and only the first `Verdict:` / `Reviewed-SHA:` lines (the header) are read, so a stranger's comment on a public PR can't pass or block it. The comment is posted with `factory-merge review` after a fresh-context AI reviewer (a separate agent that saw only the diff) has passed the change; the script can't prove that, so it is a process rule (see the skill).

```
factory-merge check  <owner/repo> <pr>
factory-merge review <owner/repo> <pr> PASS|FAIL <notes-file|->
factory-merge merge  <owner/repo> <pr>
```

Public repos also get real GitHub protection on `main` (set by hand per repo, not by this tooling): required checks, no force-push, no deletion, no required human review. `skills/factory-merge/SKILL.md` is the Claude Code skill that drives it.

## Versions

**Tags are immutable snapshots. They are never moved.** Callers pin an exact tag — currently `@v1.1` — and a new release gets a new tag.

This replaces an earlier "the `v1` tag moves forward" policy, which caused a silent outage: `security.yml` was added after `v1` was cut and the tag was never moved, so every caller pinning `@v1` got a security job that GitHub resolved to nothing. It ended in about a second with no log, which reads as green at a glance. A ref that is missing a workflow fails *open*, so a moving tag that nobody remembers to move is invisible; a stale exact pin is at least auditable:

```
gh api repos/<owner>/<repo>/contents/.github/workflows/security.yml \
  -H "Accept: application/vnd.github.raw" | grep factory-ci
```

`bin/factory-new-repo` defaults to the current tag and refuses to scaffold a ref that does not carry the workflows it is about to reference.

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
