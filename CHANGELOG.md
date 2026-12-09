# s2i-build Changelog

## v3.1.1

### CI & Infrastructure
- Add workflow to rebuild bundle on Dependabot PRs. [#76](https://github.com/redhat-actions/s2i-build/pull/76)
- Add workflow to auto-approve and auto-merge Dependabot PRs. [#88](https://github.com/redhat-actions/s2i-build/pull/88)
- Change Dependabot schedule from weekly to monthly.
- Switch link checker from `markdown-link-check` to `lychee`. [#82](https://github.com/redhat-actions/s2i-build/pull/82)
- Block Dependabot from proposing TypeScript 7 upgrades. [#71](https://github.com/redhat-actions/s2i-build/pull/71)
- Update CODEOWNERS to use `@redhat-actions/maintainers`; remove repo-level `SECURITY.md` in favor of org default.

### Dependency Updates
- Bump `cross-spawn` from 7.0.6 to 7.1.2. [#96](https://github.com/redhat-actions/s2i-build/pull/96)
- Bump `minimatch` from 11.0.5 to 11.0.10. [#94](https://github.com/redhat-actions/s2i-build/pull/94), [#98](https://github.com/redhat-actions/s2i-build/pull/98)
- Bump `glob` from 13.0.6 to 14.0.6. [#93](https://github.com/redhat-actions/s2i-build/pull/93), [#95](https://github.com/redhat-actions/s2i-build/pull/95)
- Bump `undici` from 6.27.0 to 6.29.1. [#75](https://github.com/redhat-actions/s2i-build/pull/75), [#87](https://github.com/redhat-actions/s2i-build/pull/87), [#91](https://github.com/redhat-actions/s2i-build/pull/91)
- Bump `js-yaml` from 3.15.0 to 3.15.2. [#83](https://github.com/redhat-actions/s2i-build/pull/83)
- Bump `brace-expansion` from 5.0.7 to 5.0.12. [#74](https://github.com/redhat-actions/s2i-build/pull/74), [#90](https://github.com/redhat-actions/s2i-build/pull/90)
- Bump `@types/node` from 24.13.3 to 26.5.1. [#72](https://github.com/redhat-actions/s2i-build/pull/72), [#86](https://github.com/redhat-actions/s2i-build/pull/86)
- Bump `redhat-actions/openshift-tools-installer` from 1 to 3. [#68](https://github.com/redhat-actions/s2i-build/pull/68), [#78](https://github.com/redhat-actions/s2i-build/pull/78)
- Bump the dev-dependencies group with 3 updates. [#73](https://github.com/redhat-actions/s2i-build/pull/73), [#89](https://github.com/redhat-actions/s2i-build/pull/89), [#92](https://github.com/redhat-actions/s2i-build/pull/92), [#97](https://github.com/redhat-actions/s2i-build/pull/97)
- Bump the dev-dependencies group with 4 updates. [#80](https://github.com/redhat-actions/s2i-build/pull/80), [#85](https://github.com/redhat-actions/s2i-build/pull/85)
- Bump the dev-dependencies group with 2 updates. [#81](https://github.com/redhat-actions/s2i-build/pull/81), [#84](https://github.com/redhat-actions/s2i-build/pull/84)
- Bump `typescript-eslint` in the dev-dependencies group. [#77](https://github.com/redhat-actions/s2i-build/pull/77)

## v3
- Upgrade action runtime to Node24
- Upgrade s2i to `v1.6.2` with tool-cache caching for faster builds
- Switch to ESM output to fix `@actions/*` module resolution
- Upgrade all dependencies to current stable versions (`@actions/core` v3, `@actions/exec` v3, `@actions/io` v3, `@actions/tool-cache` v4, TypeScript v6)
- Fix docker tag bug and correct action metadata ([#61](https://github.com/redhat-actions/s2i-build/pull/61))
- Modernize CI workflows to current GitHub Actions standards ([#60](https://github.com/redhat-actions/s2i-build/pull/60))
- Add CODEOWNERS, SECURITY.md, and Dependabot configuration
- Remove defunct CRDA code scanning workflow

## v2.4
- Update s2i version to `v1.3.9`
- Update action to run on Node20. https://github.blog/changelog/2023-09-22-github-actions-transitioning-from-node-16-to-node-20/

## v2.3
- Update action to run on Node16. https://github.blog/changelog/2022-05-20-actions-can-now-run-in-a-node-js-16-runtime/

## v2.2
- Feature include `.git` folder in s2i build. https://github.com/redhat-actions/s2i-build/pull/40

## v2.1
- Skip `s2i` installation if already installed in the runner.

## v2
- Rename `image_tag` input to `tags`, to allow you to build multiple tags of the same image
- Rename `image_name` input to `image` to maintain consistency across all redhat actions
- Add outputs `image` and `tags`, which output the image name and all tags of the image that was created

## v1.1.1
- Fix input `env_vars` bug

## v1.1
- Add support to provide environment variables

## v1.0
- Initial marketplace release

## v0.1
- Initial pre-release
