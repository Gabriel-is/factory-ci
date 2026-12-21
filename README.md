# factory-ci

Reusable GitHub Actions workflows for the "dark factory": every change runs the same checks, and code merges only when they pass.

| Workflow | Checks |
|---|---|
| `rust.yml` | `cargo fmt --check`, `cargo clippy`, `cargo test` |
| `python.yml` | `ruff check`, optional extra command, `pytest` (via uv) |
| `ts.yml` | install, optional typecheck, test, optional e2e (node or deno) |
| `swift.yml` | `xcodebuild test` on an iOS simulator, or `swift test` |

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
    uses: Gabriel-is/factory-ci/.github/workflows/rust.yml@v1
    with:
      runs-on: '"ubuntu-latest"'
```

`runs-on` is JSON, so it can be a hosted label (`'"ubuntu-latest"'`) or a self-hosted label list (`'["self-hosted","macOS","ARM64"]'`).

**Never point a public repo at a self-hosted runner**: a pull request from a fork could run its code on that machine. Public repos use hosted runners; private repos use the self-hosted Mac mini.

See each workflow's `inputs:` block for the knobs. Every job has `timeout-minutes` (default 30) and a read-only token.

**Command inputs are shell.** `test-command`, `extra-command`, `e2e-command`, `pre-command`, `sync-args`, `clippy-args` and the like are run with `eval`. Only ever pass constants from your own `ci.yml`, never event data such as PR titles or branch names.

## The merge gate (`factory-merge`)

No human reviews code. GitHub Free can't enforce branch protection on private repos, so `bin/factory-merge` is the gate. It squash-merges a PR only when:

1. the PR is open, not a draft, targets the default branch and has no conflicts;
2. the head commit has at least one check run, all finished, each `success`, `skipped` or `neutral`;
3. a factory review comment (posted by `factory-merge review` after a fresh-context AI reviewer passed the diff) names the current head commit with `Verdict: PASS`, and none says FAIL.

```
factory-merge check  <owner/repo> <pr>
factory-merge review <owner/repo> <pr> PASS|FAIL <notes-file|->
factory-merge merge  <owner/repo> <pr>
```

Public repos also get real GitHub protection on `main`: required checks, no force-push, no deletion, no required human review. `skills/factory-merge/SKILL.md` is the Claude Code skill that drives it.

## Versions

Callers pin `@v1`. The `v1` tag moves forward for compatible changes; breaking input changes get `v2`.

## License

AGPL-3.0. See [LICENSE](LICENSE).
