# luxladlabs/.github — working agreement

Shared CI and lint configuration for every LuxLad Labs repository. **This repository is
public**: nothing here may name a club, a person or a product's internals. Product-specific templates (the full definition-of-done PR template) live in each product repository.

The planning documents live in `luxladlabs/flock-end-docs` (private): read its
`CLAUDE.md`, `docs/adr/0018-separate-repositories-and-modular-clients.md` and
`docs/repo-setup.md` before changing anything here.

## Rules

- A change here lands in every repository at once. Open it as a PR and check one caller
  repository's CI against the branch (`uses: …@<branch>`) before merging.
- Every outside action is pinned to a full commit SHA with the version in a comment.
  Downloaded tools are pinned by version and SHA-256 together; record both in
  `DEPENDENCIES.md`.
- Default `permissions: {}` at the top of each workflow; grant per job, read-only unless
  a job writes.
- `actions/checkout` always with `persist-credentials: false`.
