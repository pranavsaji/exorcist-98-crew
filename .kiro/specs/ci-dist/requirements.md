# Requirements: CI proof that committed dist matches source

## Background

Kiro Crew runs `backend/dist/server.mjs` and serves `ui/dist/*.mjs` directly
from the repository, with no build step (see `app.json` and
`docs/MANIFEST_CHECK.md`). The built files must therefore stay committed.

## User stories and acceptance criteria

1. As a reviewer, I want proof that the committed dist files are what the
   source builds, so that I can trust them without rebuilding.
   - WHEN code is pushed or a pull request is opened, THE CI SHALL install
     dependencies with `npm ci`, run `npm run build`, and fail if
     `git diff --exit-code -- backend/dist ui/dist` reports any difference.
2. As a maintainer, I want type and test failures caught in the same run.
   - THE CI SHALL run `npm run typecheck` and `npm test` before the build.
3. As a maintainer, I want CI to be least-privilege.
   - THE workflow SHALL request only `contents: read`.
4. As a reader, I want to know this check exists.
   - THE README SHALL state that CI rebuilds the dist files on every push and
     fails if they differ from the committed files.
