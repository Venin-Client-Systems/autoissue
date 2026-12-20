# Continuous integration

This repository has 2 enabled workflow files. Both use GitHub-hosted ARM64 runners.

## Checks

- [CI](workflows/ci.yml) tests pushes to `main`, `develop` and `feat/*` and pull requests into `main` or `develop`. It runs on Node.js 22 and 24.
- End-to-end tests run on Node.js 22 for pushes and pull requests to `main`. Pull request titles must follow the types in the CI workflow.
- [PR Check](workflows/pr-check.yml) runs on opened, synchronised or reopened pull requests. It tests on Node.js 22 and checks package metadata. Its coverage warning depends on an existing coverage report.

Run these checks from the repository root before opening a pull request.

```sh
npm ci
npm run typecheck
npm test
npm run build
```

Review any type errors directly. CI tolerates a failure in its explicit type check step, but the lint script also runs the compiler.

## Releases

The [release workflow](workflows/release.yml.disabled) is disabled. Pushing a tag does not publish a package through it. Do not add publishing credentials for the disabled workflow.

Review [workflow runs](https://github.com/Venin-Client-Systems/autoissue/actions) and [releases](https://github.com/Venin-Client-Systems/autoissue/releases) separately.
