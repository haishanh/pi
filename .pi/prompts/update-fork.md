---
description: Update this fork
---

Sync this fork with `upstream/main` from https://github.com/earendil-works/pi.git.

- Inspect the current branch and worktree first. This fork's changes are on `trim`; if another branch is checked out, ask before switching or syncing it. Preserve unrelated staged, unstaged, and untracked files.
- Fetch upstream and merge or rebase using the least disruptive method. Preserve the fork's changes; follow `AGENTS.md` for conflicts and Git operations.
- Check the fork-specific CLI bundle against upstream changes. Read `TRIM-HANDOFF.md` for its scope and verification commands. Run `node --test scripts/coding-agent-bundle-profile.test.mjs` and verify the trimmed CLI build; ask for build permission if required. Do not use real provider credentials or paid API calls for verification.
- Run `npm run check` and, if upstream changed p2, `cd apps/p2 && npm run check`. Refresh dependencies and model data when needed, following `AGENTS.md` and the handoff.
- Report the sync result, checks, and any failures or unverified behavior. Do not push unless requested.

