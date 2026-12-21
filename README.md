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

See each workflow's `inputs:` block for the knobs.

## Versions

Callers pin `@v1`. The `v1` tag moves forward for compatible changes; breaking input changes get `v2`.

## License

AGPL-3.0. See [LICENSE](LICENSE).
