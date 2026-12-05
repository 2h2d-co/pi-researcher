# pi-researcher Project Instructions

pi-researcher is a Pi package for web search, content retrieval, and research-oriented workflows.

## Conventions

- Format commit messages according to [Conventional Commits](https://www.conventionalcommits.org/).
- Maintain `CHANGELOG.md` using the [Keep a Changelog](https://keepachangelog.com/) style.
- Add changelog entries for changes whose commit would be `feat:` or `fix:`; keep entries under `Unreleased` until a release is made.
- Release commits should do the following:
  - update the package version;
  - keep changelog entries under `Unreleased` for prereleases and move them into a release section only for stable releases;
  - use `npm run release -- X.Y.Z` to build the package locally, create an SSH-signed `release: vX.Y.Z` commit containing its `Npm-Artifact-SHA256` trailer, verify a clean rebuild, and create the matching lightweight tag;
  - push the release commit and tag atomically; do not use `git tag -a`, `git tag -s`, `git tag -m`, or `cog bump --annotated`.
  - The tag workflow creates the immutable GitHub release from the verified archive and the version's changelog section. Never create GitHub releases by hand.

## Pi compatibility and validation

- Support only the Pi release the extension is developed and validated against. Keep the exact minimum in the peer range, `MINIMUM_PI_VERSION`, the load-time error, the README, and the tests.
- Run `mise run check` before committing. It runs `hk check --all --check`, `npm test`, `npm audit`, and `npm run pack:dry`.
- The release script must run `npm run test:live` against its exact candidate archive before signing. A missing prerequisite or a failed live test blocks the commit and tag. Cover release orchestration offline in `test/release.test.ts` with mocked child processes; never run the real release script in tests.
- Live tests report every error they meet as a test diagnostic, even when they pass: extension error and warning notices, extension errors, and failed responses. Use `test/support/error-log.ts`. Summarize failed responses by stop reason, HTTP status, and error category; never print provider error text or credentials.
- Live tests report the measured usage and cost of every test and of the whole run through `test/support/usage-log.ts`. Read it from each test's Pi session before removing the session, also when the test fails.
- Keep tests in `test/*.test.ts`, code that tests import or load into Pi in `test/support/`, and test data in `test/fixtures/`.
