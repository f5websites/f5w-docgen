# Beads workflow

This repo's steps for the global `pickup-bead` and `backlog-review` skills,
which read the H2 sections below by name: keep the names. Rules, not
explanations; the reasons live in `CLAUDE.md` and the linked docs.

## Implement

- Keep the binary repo-neutral and the whole-tree contract tests on the seed
  fixture (`CLAUDE.md`, "Rules").
- Edit guidance in `guidance/`, never in a consumer's managed copy.

## Test Gate

- `make lint` (vet, gofmt) and `make test`. CI runs both, plus
  `go build ./...` and the knowledge lint.
- `knowledge/` changed: `make docs-lint`.
- `assets/runtime.js`, `assets/` or `internal/render/templates/` changed:
  `CHECKLIST.md` at the repo root, served and from `file://`.

## Documentation

- A new or changed doc under `knowledge/` follows
  [docs-site-authoring.md](docs-site-authoring.md); a new doc gets its nav
  entry in `docsite.json` in the same change.
- Behavior changed: the matching section of `README.md` (CLI, consuming,
  guidance contract).
- `guidance/*.md` changed: name it in the release notes; consumers pick it up
  on their next pin bump (`make docs-guidance`).

## Ship

- Branch, PR, wait for green CI, squash-merge (`ship-pr`).
- `knowledge/` changed: after the merge, `make docs-deploy` on the Mac. It
  deploys through ansible over SSH: probe the key first.
- A release only when the bead asks for one: `README.md`, "Releasing".

## Backlog Review

- Consumers, read-only: footfall, ansible and the-compound. Their pinned
  `DOCGEN_VERSION` against the latest tag is the premise that goes stale.
- No manager runs: the backlog is small.
- Record: `knowledge/raw/<yyyy-mm-dd>-backlog-review.md`.
