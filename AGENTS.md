# Working in family-website

## Branches

Grove standard (willow-knowledge `Incoming/claude/2026-12-02-grove-branch-and-deploy-standard.md`):

- `main` is the only long-lived branch. Branch from it as `<agent>/<topic>` (blog posts too, not `blog/*`) (`claude/`, `codex/`, `bramble/`, `willow/` and so on).
- Open a draft PR to `main`; mark it ready when tests pass. Never push straight to `main`.
- Merging ships: the Build & Deploy workflow runs on every push to `main`. Never create `deploy`, `release/*`, `next/*` or `recovery/*` branches.
- Merged branches delete themselves. Stale unmerged work becomes an `archive/<date>/<branch>` tag.
