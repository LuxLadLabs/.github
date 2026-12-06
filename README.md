# luxladlabs/.github

The quality baseline for every LuxLad Labs repository, defined once
(`docs/repo-setup.md` §3–§4 and ADR 0018 in `flock-end-docs`).

| Path | What |
| --- | --- |
| `.github/workflows/hygiene.yml` | Reusable: gitleaks over full history, typos, actionlint, zizmor |
| `.github/workflows/osv-scanner.yml` | Reusable: dependency vulnerabilities across every lockfile |
| `.github/workflows/docs.yml` | Reusable: markdownlint and offline link check |
| `configs/` | Shared defaults: `_typos.toml`, `.markdownlint-cli2.jsonc`, `zizmor.yml`, `.yamllint.yml`, `.editorconfig`, `lefthook-base.yml` |
| `.github/pull_request_template.md`, `.github/ISSUE_TEMPLATE/`, `SECURITY.md` | Org-wide defaults for repositories without their own (product repositories carry their own PR template) |
| `profile/README.md` | The organisation's public profile |

Language workflows (`go.yml`, `swift-package.yml`, `ios-app.yml`, `web.yml`) are added by
WP01.

## Calling a workflow

```yaml
jobs:
  hygiene:
    uses: luxladlabs/.github/.github/workflows/hygiene.yml@main
    permissions:
      contents: read
```

A repository's own config file (`_typos.toml`, `.markdownlint-cli2.jsonc`, `zizmor.yml`)
replaces the shared default.

## Licence

Apache-2.0. See [LICENSE](LICENSE).
