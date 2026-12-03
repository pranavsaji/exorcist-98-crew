# Tasks: CI dist check

- [x] 1. Write the spec (requirements.md, design.md, tasks.md) in `.kiro/specs/ci-dist/`.
- [x] 2. Add `.github/workflows/ci.yml` with checkout, Node 22 setup with npm cache, `npm ci`, typecheck, test, build, and the dist diff step; permissions `contents: read`.
- [x] 3. Add one sentence to the Develop section of `README.md` saying CI rebuilds the dist files on every push and fails if they differ.
