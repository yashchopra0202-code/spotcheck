<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->

<!-- BEGIN:build-workflow -->
## Build Workflow (mandatory)

All build work in this project, by Claude Code, Codex or any other agent, must follow
`docs/BUILD_WORKFLOW.md`. Read it in full before writing build code. Before using
parallel workers or a worktree, also read `docs/git-worktrees.md`.

- Work from dependency-ordered tickets. Wait for the user's explicit build instruction.
- Branch explicitly from `origin/main`. If there is no remote, agree the base with the user first.
- Use one worktree per worker when building 2+ independent tickets.
- Before building any UI: get the user's design approval.
- Before merge: default-off feature flag (user-facing), cold review by a reviewer who did
  not build it, and the user's decision to ship.
- Before every push, run `git fetch origin && git diff origin/main...HEAD --stat`.
  Only this ticket's files may appear. Never push directly to `main`.
- State a retry cap before any fix loop. Stop after two rounds without progress.
- Keep small work lightweight. If a rule cannot be met, say so. Do not skip it silently.
<!-- END:build-workflow -->
