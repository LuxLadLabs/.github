# Dependencies

ADR 0018 dependency policy. Build tools never ship; they are still pinned and listed.
Bump a tool's version and its SHA-256 together.

| Tool | Version | Tier | Used in | Why |
| --- | --- | --- | --- | --- |
| `actions/checkout` | v7.0.1 (SHA-pinned) | GitHub | every workflow | Checkout |
| `actions/setup-node` | v7.2.0 (SHA-pinned) | GitHub | `docs.yml` | Node 22 for markdownlint-cli2 |
| gitleaks | 8.30.1 | tool | `hygiene.yml` | Secrets, full history (§3.1) |
| typos | 1.53.0 | tool | `hygiene.yml` | Spelling (§3.1) |
| actionlint | 1.7.12 | tool | `hygiene.yml` | Workflow lint (§3.1) |
| zizmor | 1.33.1 (PyPI, via pipx) | tool | `hygiene.yml` | Workflow security (§3.1) |
| osv-scanner | 2.7.1 | tool | `osv-scanner.yml` | Dependency vulnerabilities (§3.1) |
| markdownlint-cli2 | 0.24.2 (npm, via npx) | tool | `docs.yml` | Markdown structure (§3.1) |
| lychee | 0.24.2 | tool | `docs.yml` | Link check (§3.1) |

Dependabot raises the SHA-pinned actions. The downloaded tools are bumped by hand.
