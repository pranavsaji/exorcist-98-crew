# Design: CI dist check

One workflow, `.github/workflows/ci.yml`, one job on `ubuntu-latest`,
triggered on `push` and `pull_request`, with `permissions: contents: read`.

Steps, in order:

1. `actions/checkout@v4`
2. `actions/setup-node@v4` with Node 22 and the npm cache
3. `npm ci`
4. `npm run typecheck`
5. `npm test`
6. `npm run build`
7. "Committed dist must match a fresh build": `git diff --exit-code -- backend/dist ui/dist`

The build is deterministic (verified byte for byte by the maintainer), so a
non-empty diff after step 6 means the committed files are stale or edited by
hand. `npm ci` pins the esbuild version through the lockfile, which keeps the
output stable across runs.

Limit: `git diff` does not report untracked files. A new, uncommitted output
file would pass. The current build writes only to existing tracked paths.
