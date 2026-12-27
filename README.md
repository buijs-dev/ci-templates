# CI Templates
[![](https://img.shields.io/badge/Buijs-Software-blue)](https://buijs.dev/)
[![GitHub](https://img.shields.io/github/license/buijs-dev/ci-templates?color=black)](https://github.com/buijs-dev/ci-templates/blob/main/LICENSE)

Shared GitHub Actions.

## Contents

| Path                                     | Type              | Purpose                                                                                                     |
|------------------------------------------|-------------------|-------------------------------------------------------------------------------------------------------------|
| `.github/actions/setup-java`             | composite action  | Installs the JDK from `java` in `<root-dir>/mise.toml`, else from `.sdkmanrc`, and sets up Gradle           |
| `.github/actions/setup-dart`             | composite action  | Installs the Dart SDK from `dart` in `<root-dir>/mise.toml`, or the version of its `sdk` input              |
| `.github/actions/release-changelog`      | composite action  | Moves `## [Unreleased]` of the changelog to `## [X.Y.Z] - <date>`, or reads the notes of a released version |
| `.github/actions/notify-repository`      | composite action  | Sends a `repository_dispatch` event to another repository (warns and skips without a token)                 |
| `.github/actions/horizon-check`          | composite action  | Checks a `horizon/` directory: the manifest, the frontmatter and that every relative link resolves          |
| `.github/workflows/astro-pages.yml`      | reusable workflow | Build an Astro (Starlight) site, optionally from other public repositories, and deploy to GitHub Pages      |
| `.github/workflows/coverage.yml`         | reusable workflow | `./gradlew check koverXmlReport` and upload to Codecov                                                      |
| `.github/workflows/horizon-docs.yml`     | reusable workflow | Check a `horizon/` directory (it no longer asks a documentation site to rebuild)                           |
| `.github/workflows/publish-snapshot.yml` | reusable workflow | Publish the `-SNAPSHOT` version to Repsy                                                                    |
| `.github/workflows/prepare-release.yml`  | reusable workflow | From a `v*` tag on `develop`: open a pull request with the changelog to `develop`; once merged, open the release pull request to `main` |
| `.github/workflows/publish-release.yml`  | reusable workflow | When the release pull request is merged: run `./gradlew check`, publish to Maven Central or Repsy (`target`) and create the GitHub Release |
| `.github/workflows/dart-prepare-release.yml` | reusable workflow | The same as `prepare-release.yml` for one Dart package, from a `<package>-v*` tag on `develop` |
| `.github/workflows/dart-publish-release.yml` | reusable workflow | When the release pull request is merged: analyze and test the Dart package, publish it to pub.dev and create the GitHub Release |

Every workflow accepts a `root-dir` input (default `.`). This is the directory that contains
`mise.toml` (or `.sdkmanrc`), `gradle.properties` and the Gradle wrapper; all Gradle commands run as `./gradlew` from there.
Callers pass it through the `ROOT_DIR` repository variable so it can be changed without editing workflows:

```yaml
with:
  root-dir: ${{ vars.ROOT_DIR || '.' }}
```

## Repository setup

| Name             | Kind                | Needed for                     |
|------------------|---------------------|--------------------------------|
| `ROOT_DIR`       | variable (optional) | All workflows, defaults to `.` |
| `CODECOV_TOKEN`  | secret              | `coverage.yml`                 |
| `REPSY_USERNAME` | secret              | `publish-snapshot.yml`, `publish-release.yml` with `target: repsy` |
| `REPSY_PASSWORD` | secret              | `publish-snapshot.yml`, `publish-release.yml` with `target: repsy` |
| a dispatch token | secret              | `notify-repository` (`DOCS_DISPATCH_TOKEN`)                     |
| `DOCS_SOURCES_TOKEN` | secret (optional) | `astro-pages.yml` as `sources-token`: read access to private repositories |
| `MAVEN_CENTRAL_USERNAME`, `MAVEN_CENTRAL_PASSWORD` | secret | `publish-release.yml` with `target: maven-central`: a Central Portal user token |
| `SIGNING_KEY`, `SIGNING_PASSWORD` | secret | `publish-release.yml` with `target: maven-central`: the ASCII-armored GPG key and its passphrase |
| `RELEASE_APP_ID`, `RELEASE_APP_PRIVATE_KEY` | secret | A GitHub App with **Contents: Read and write** and **Pull requests: Read and write**, installed on the repository. Required by `dart-publish-release.yml`; optional for `prepare-release.yml` and `dart-prepare-release.yml`, see below |
| `pub.dev` | environment | `dart-publish-release.yml`: the environment that automated publishing on pub.dev requires |

For `astro-pages.yml`, enable GitHub Pages with source **GitHub Actions** (Settings → Pages).
`prepare-release.yml` and `publish-release.yml` use the built-in `GITHUB_TOKEN`, and `publish-release.yml` also the
secrets of its target above (pass them with `secrets: inherit`). They need:

- a `CHANGELOG.md` in the repository root in [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) format, with
  a non-empty `## [Unreleased]` section when you tag;
- **Allow GitHub Actions to create and approve pull requests** (Settings → Actions → General);
- rulesets on `develop` and `main` that require a pull request may stay as they are, without a bypass: no workflow
  pushes to `develop` or `main`. Every change reaches them through a pull request that you merge. The workflows push
  only tags and `release/*` branches, so leave `release/*` unprotected.

The prepare workflows open two pull requests: one to `develop` and one to `main`. With the secrets `RELEASE_APP_ID` and
`RELEASE_APP_PRIVATE_KEY` (and `secrets: inherit` in the caller) the GitHub App opens them, and their checks start by
themselves. Without the secrets `GITHUB_TOKEN` opens them, and GitHub holds their checks back: approve the workflow run
on the pull request, or close and reopen it yourself. Branches and tags are always pushed with `GITHUB_TOKEN`, as a tag
pushed by the App would start the prepare workflow again.

The Gradle build must define a maven repository named `Repsy`, for snapshots and for releases with
`target: repsy`:

```kotlin
publishing {
    repositories {
        maven {
            name = "Repsy"
            url = uri("https://repo.repsy.io/mvn/buijs-dev/maven")
            credentials {
                username = System.getenv("REPSY_USERNAME")
                password = System.getenv("REPSY_PASSWORD")
            }
        }
    }
}
```

For releases with `target: maven-central`, the build also applies the
[vanniktech maven-publish plugin](https://vanniktech.github.io/gradle-maven-publish-plugin/), whose
`publishToMavenCentral` task signs and uploads to Maven Central. Central requires a `-sources.jar` and a
`-javadoc.jar`; the plugin builds the latter with Dokka, so Dokka stays in the build. The `dev.buijs.conventions.publishing`
plugin of [gradle-conventions](https://github.com/buijs-dev/gradle-conventions) defines `Repsy` always, and sets up
Maven Central when `gradle.properties` has `conventions.mavenCentral=true`.

The two targets:

- `maven-central` (the default): the public libraries. Every dependency of an artifact on Central must resolve from
  Central too, so it never depends at runtime on something that is only on Repsy.
- `repsy`: the build tooling (Gradle plugins and the style rules), to the public Repsy repository
  `https://repo.repsy.io/mvn/buijs-dev/maven`. It is never released to Central.

All snapshots of all repositories go to the same Repsy repository. Reading needs no credentials, so a repository
that depends on a SNAPSHOT adds it to `pluginManagement` and build.gradle(.kts) repositories:

```kotlin
maven("https://repo.repsy.io/mvn/buijs-dev/maven")
```

## Usage

Add the callers below to `.github/workflows/` of a repository.

### CI: coverage and snapshot

One workflow, `ci.yml`, with a job per check and the snapshot last. Separate workflows on the same push do not wait
for each other, so a snapshot in its own workflow is published even when a check fails.

```yaml
name: CI

on:
  push:
    branches: [ main, develop ]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read
  packages: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  coverage:
    uses: buijs-dev/ci-templates/.github/workflows/coverage.yml@main
    with:
      root-dir: ${{ vars.ROOT_DIR || '.' }}
    secrets: inherit

  snapshot:
    needs: [ coverage ]
    if: github.ref == 'refs/heads/develop'
    uses: buijs-dev/ci-templates/.github/workflows/publish-snapshot.yml@main
    with:
      root-dir: ${{ vars.ROOT_DIR || '.' }}
    secrets: inherit
```

- A repository's own jobs (a build on several systems, a site) go in the same file; add each one to `needs` of
  `snapshot`. When one of them fails or is cancelled, nothing is published.
- `concurrency`: a new push to a pull request cancels its running CI. On `develop` a run waits for the one before it, so
  an older snapshot never replaces a newer one. Of several waiting runs GitHub keeps only the newest.
- A check that must not hold up the snapshot, such as a build on macOS, whose runners can take long to start, goes in a
  workflow of its own.

### Java version

`setup-java`, and so every Gradle workflow, takes the JDK from `java` in `[tools]` of `mise.toml`, the same file
that pins `dart` for the Dart workflows:

```toml
[tools]
java = "temurin-25.0.4"
```

The vendor prefix of mise is the distribution of `actions/setup-java`: `temurin` or `microsoft`, the only two whose
package signature it can verify (`verify-signature: true` fails the job for any other); without one it is `temurin`.
A build after `+` is dropped. Without a `java` in `mise.toml` it reads `java=25.0.4-tem` from
`.sdkmanrc`, always as `temurin`.

### Dart coverage

Runs the tests of every package in `packages-dir` (default `packages`) that has a `test` directory, with line and
branch coverage, and uploads the reports to Codecov. Each such package needs the dev dependency `coverage`. The Dart
SDK is the `dart` of `mise.toml` in `root-dir` (default `.`), unless `sdk` names another; the same goes for
`dart-publish-release.yml`. A repository's own jobs install it the same way:

```yaml
      - uses: actions/checkout@v4
      - uses: buijs-dev/ci-templates/.github/actions/setup-dart@main
```

```yaml
name: Coverage

on:
  push:
    branches: [ main, develop ]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  coverage:
    uses: buijs-dev/ci-templates/.github/workflows/dart-coverage.yml@main
    secrets: inherit
```

### Astro Pages

Builds the site in `root-dir` with `npm ci`, the optional `prebuild` command and `npm run build`, and deploys
`dist` to GitHub Pages. The Node version comes from `.nvmrc`. A site that is built from other repositories lists
them in `sources` (public repositories only, cloned shallow into the given path); when one of them needs Gradle,
`java-root` installs the JDK from its `mise.toml` or `.sdkmanrc`. Docker is available on the runner. The optional secret
`sources-token` reaches the prebuild as `STX_SOURCES_TOKEN`, for a sync that reads private repositories too.

```yaml
name: Pages

on:
  push:
    branches: [ main ]
  repository_dispatch:
    types: [ contract-updated ]
  workflow_dispatch:

permissions:
  contents: read
  packages: read
  pages: write
  id-token: write

concurrency:
  group: pages
  cancel-in-progress: false

jobs:
  pages:
    uses: buijs-dev/ci-templates/.github/workflows/astro-pages.yml@main
    with:
      sources: |
        buijs-dev/stratastax-contract@main:_sources/stratastax-contract
      java-root: _sources/stratastax-contract
      prebuild: npm run sync
```

For a custom domain, set it under Settings → Pages → Custom domain and add a `CNAME` record for it that points
at `<owner>.github.io` (DNS only, not proxied, or GitHub cannot issue the certificate). With a deployment from
GitHub Actions no `CNAME` file is needed in the site.

### Horizon docs

A `horizon/` directory (a `horizon.yaml` manifest, an `index.md` and further pages) used to be a repository's
documentation on docs.stratastax.dev. That site is no longer built from these directories, so this workflow only
checks the directory on every pull request that touches it; it no longer asks a site to rebuild. The input
`docs-repository` and the secret `docs-dispatch-token` are still accepted, so that existing callers keep working, but
they are ignored. New repositories do not need this workflow.

```yaml
name: Horizon docs

on:
  pull_request:
    paths: [ horizon/** ]
  push:
    branches: [ main ]
    paths: [ horizon/** ]

permissions:
  contents: read

jobs:
  horizon:
    uses: buijs-dev/ci-templates/.github/workflows/horizon-docs.yml@main
```

### Notify repository

Triggers a workflow in another repository, for example a rebuild of a documentation site when its sources
change. The target listens with `on: repository_dispatch: types: [<event-type>]`. The token is a fine-grained
personal access token (or GitHub App token) with **Contents: Read and write** on the target repository only;
the built-in `GITHUB_TOKEN` cannot dispatch to another repository. Without the secret the step only warns.

```yaml
      - name: Rebuild the docs
        uses: buijs-dev/ci-templates/.github/actions/notify-repository@main
        with:
          token: ${{ secrets.DOCS_DISPATCH_TOKEN }}
          repository: buijs-dev/stratastax-docs
          event-type: contract-updated
          client-payload: '{"sha": "${{ github.sha }}"}'
```

### Prepare and publish release

Two callers: one starts a release from a tag on `develop`, the other publishes it when the release pull request is
merged into `main`.

```yaml
name: Prepare Release

on:
  push:
    tags: [ 'v*' ]
  pull_request:
    types: [ closed ]
    branches: [ develop ]

permissions:
  contents: write
  pull-requests: write

jobs:
  prepare:
    uses: buijs-dev/ci-templates/.github/workflows/prepare-release.yml@main
    with:
      root-dir: ${{ vars.ROOT_DIR || '.' }}
    secrets: inherit
```

The tag starts the job that opens the pull request from `release/<version>` to `develop`. A merged pull request into
`develop` from a `release/*` branch starts the job that opens the release pull request to `main`; any other closed
pull request runs nothing. The input `next-version` (`minor`, the default; `patch`, `major` or `none`) sets which
next `-SNAPSHOT` goes into `gradle.properties`.

```yaml
name: Publish Release

on:
  pull_request:
    types: [ closed ]
    branches: [ main ]

permissions:
  contents: write

jobs:
  publish:
    uses: buijs-dev/ci-templates/.github/workflows/publish-release.yml@main
    with:
      root-dir: ${{ vars.ROOT_DIR || '.' }}
    secrets: inherit
```

This publishes to Maven Central. Build tooling publishes to Repsy instead:

```yaml
    with:
      root-dir: ${{ vars.ROOT_DIR || '.' }}
      target: repsy
    secrets: inherit
```

A `target` other than `maven-central` or `repsy` fails the workflow.

### Prepare and publish a Dart release

The same two callers for a repository of Dart packages in `packages/<package>` (`packages-dir`), each with its own
`CHANGELOG.md`. Both also listen to the push of a release tag: the prepare workflow handles a tag on `develop`, the
publish workflow a tag on `main`.

```yaml
name: Prepare Release

on:
  push:
    tags: [ '*-v*' ]
  pull_request:
    types: [ closed ]
    branches: [ develop ]

permissions:
  contents: write
  pull-requests: write

jobs:
  prepare:
    uses: buijs-dev/ci-templates/.github/workflows/dart-prepare-release.yml@main
    secrets: inherit
```

```yaml
name: Publish Release

on:
  push:
    tags: [ '*-v*' ]
  pull_request:
    types: [ closed ]
    branches: [ main ]

permissions:
  contents: write
  id-token: write

jobs:
  publish:
    uses: buijs-dev/ci-templates/.github/workflows/dart-publish-release.yml@main
    secrets: inherit
```

### Upgrading

- `publish-snapshot.yml`: call it from `ci.yml`, with `needs` on every check, and delete the separate callers of
  `coverage.yml` and `publish-snapshot.yml` (see [CI](#ci-coverage-and-snapshot)).
- `publish-release.yml`: pass `secrets: inherit` and drop `packages: write` from `permissions`. A public library
  keeps the default `target` (`maven-central`); build tooling sets `target: repsy`. The GitHub Packages target is
  gone.
- `prepare-release.yml`: add `pull_request: types: [ closed ], branches: [ develop ]` to `on:`, and pass
  `root-dir` when `gradle.properties` is not in the repository root. Without the new trigger the release stops after
  the pull request to `develop` is merged.
- `dart-coverage.yml` and `dart-publish-release.yml`: the default of `sdk` is no longer `stable` but the `dart` of
  `mise.toml` (`[tools]`). Add a `mise.toml` with it and drop `sdk`, or keep passing `sdk`.
- `dokka.yml` is gone: delete a caller of it. Dokka itself stays in the build, for the `-javadoc.jar`.

## Publishing

Branch strategy:

```
feature/* ──PR──▶ develop ──tag vX.Y.Z──▶ release/X.Y.Z ──PR──▶ develop ──PR──▶ main ──merge──▶ Maven Central or Repsy
                     │                  (changelog, next SNAPSHOT)                              + GitHub Release
                     └─ every push that passes CI: X.Y.Z-SNAPSHOT ─▶ Repsy
```

`develop` is never merged back from `main`: the changelog commit reaches `main` through `develop`, so both
branches share it.

### Snapshots

Every push to `develop` publishes the version from `gradle.properties` to Repsy, once the other jobs of `ci.yml` pass.
That version must end with `-SNAPSHOT`, otherwise the workflow fails.

### Releases

1. Merge `feature/*` into `develop` through a pull request, with an entry under `## [Unreleased]` in the changelog.
2. When `develop` is ready to release, tag it and push the tag:
   ```shell
   git checkout develop
   git pull
   git tag v1.2.0
   git push origin v1.2.0
   ```
3. The prepare workflow then:
   - checks the tag: `v*`, `X.Y.Z` or `X.Y.Z-<pre-release>`, not a SNAPSHOT, on `develop`, and not released yet;
     nothing is pushed when a check fails;
   - creates the branch `release/1.2.0` from the tag;
   - on it, renames `## [Unreleased]` to `## [1.2.0] - <date>` (UTC) below a new, empty `## [Unreleased]`, and moves
     an `[Unreleased]: .../compare/v1.1.0...HEAD` link, if present, to the new tag. A missing `CHANGELOG.md`, a
     missing or empty `## [Unreleased]` section, or an existing `## [1.2.0]` section fails the workflow;
   - sets `version` in `<root-dir>/gradle.properties` to the next snapshot, `1.3.0-SNAPSHOT` (`next-version`; a
     pre-release such as `1.0.0-rc.1` is followed by `1.0.0-SNAPSHOT`);
   - commits both, pushes `release/1.2.0`, and moves the tag to that commit;
   - opens the pull request `chore: release v1.2.0` from `release/1.2.0` to `develop`.
4. Review that pull request and merge it **with a merge commit** (no squash or rebase): the tag is on its commit,
   and the release needs it on `develop`.
5. The prepare workflow then checks that the tag is on `develop`, opens the pull request `release: v1.2.0` from
   `develop` to `main` with the release notes (or updates the open one), and deletes `release/1.2.0`.
6. Review the pull request and merge it **with a merge commit** (no squash or rebase, so `main` keeps the commits of
   `develop`). Commits merged into `develop` while the pull request is open are part of the release.
7. The publish workflow then:
   - finds the latest `v*` tag on the merged `develop` commit without a GitHub Release; a merge from `develop`
     without one publishes nothing, so `develop` can also be merged into `main` without a release;
   - runs `./gradlew check` on the merge commit; when it fails, nothing is published and the tag stays where it is;
   - publishes version `1.2.0` (the tag without `v`) with `-Pversion=1.2.0`, regardless of the version in
     `gradle.properties`: to Maven Central, signed, or with `target: repsy` to Repsy;
   - moves the tag to the merge commit on `main`, so it marks exactly the published code;
   - creates a GitHub Release with the `## [1.2.0]` section of the changelog as release notes.
8. Update your clone: `git pull && git fetch --tags --force`.

The tag moves twice (to the commit on `release/1.2.0`, then to the merge commit on `main`) and only before the release
exists. Run `git fetch --tags --force` to get its final place.

A release on Maven Central can never be removed or replaced: a failed release is always a new version.

### Dart packages

Dart packages follow the same branch strategy, with two differences:

- **No snapshots.** Neither Repsy nor GitHub Packages hosts pub packages, so nothing is published from `develop`.
  A consumer keeps the released constraint in `pubspec.yaml`, and takes `develop` with a `pubspec_overrides.yaml`
  next to it (gitignored, so it never reaches a release):
  ```yaml
  dependency_overrides:
    rialto_generator:
      git:
        url: https://github.com/buijs-dev/rialto-dart
        ref: develop
        path: packages/rialto_generator
  ```
- **A tag per package**: `<package>-vX.Y.Z`, e.g. `rialto_generator-v1.2.0`. pub.dev only publishes from a workflow
  started by the push of a tag that matches the package's tag pattern, and only when `version` in `pubspec.yaml`
  equals the version of the tag.

A release:

1. Tag `develop` and push the tag: `git tag rialto_generator-v1.2.0 && git push origin rialto_generator-v1.2.0`.
2. `dart-prepare-release.yml` checks the tag (`<package>-vX.Y.Z` or `<package>-vX.Y.Z-<pre-release>`, the package
   exists in `packages-dir`, on `develop`, not released yet), creates `release/rialto_generator-v1.2.0`, releases the
   `## [Unreleased]` section of the package changelog, sets `version: 1.2.0` in the package `pubspec.yaml`, moves the
   tag to that commit and opens the pull request to `develop`. There is no next snapshot version: `develop` keeps the
   released version until the next release.
3. Merge it with a merge commit; the release pull request from `develop` to `main` opens. Merge that with a merge
   commit too.
4. `dart-publish-release.yml` moves every unreleased package tag of the merged commits to the merge commit on `main`
   and pushes it with the token of the GitHub App: a tag pushed with `GITHUB_TOKEN` would start no workflow.
5. That push first runs `dart analyze` and `dart test` in the package; when one fails, nothing is published. Then the
   publish job starts in the environment `pub.dev`: it checks the version in `pubspec.yaml`, runs
   `dart pub publish` (skipped when pub.dev already has the version, so a re-run is safe) and creates the GitHub
   Release with the changelog section as notes.

Setting up a package:

- Remove `publish_to: none` from its `pubspec.yaml`, and run `dart pub publish --dry-run --ignore-warnings` in CI
  (the changelog on `develop` has no section for the version in `pubspec.yaml` until the release, which pub warns about).
- pub.dev only automates publishing of a package that exists, so publish the first version by hand: go through the
  release up to the merge into `main`, run `dart pub publish` on the tag, and then enable it on pub.dev (the package's
  **Admin** tab → **Automated publishing**: the repository, the tag pattern `<package>-v{{version}}` and the required
  environment `pub.dev`). Re-run the publish job: it skips the upload and creates the GitHub Release.
- Create the GitHub App once (no webhook, **Contents: Read and write** and **Pull requests: Read and write**), install it on the repository and add its
  ID and private key as `RELEASE_APP_ID` and `RELEASE_APP_PRIVATE_KEY`. When a ruleset protects tags, add the App
  as a bypass.

### Consuming releases

No authentication is needed. Libraries are on Maven Central: `mavenCentral()` in build.gradle(.kts)
`repositories` is enough. Build tooling is on Repsy: add it to `pluginManagement` (and to build.gradle(.kts)
`repositories` for a dependency such as a rule set):

```kotlin
maven("https://repo.repsy.io/mvn/buijs-dev/maven")
```

`coverage.yml` and `publish-snapshot.yml` still request `packages: read` and pass `GITHUB_TOKEN` to the build, for
builds that still resolve older releases from GitHub Packages. They go once no caller needs them.

`astro-pages.yml` keeps `packages: read` for good: npm packages in the `@buijs-dev` scope, such as the site style
`@buijs-dev/fondamenta`, are installed from GitHub Packages with the workflow's own `GITHUB_TOKEN`. A site that uses
such a package needs read access to it (on the package page, under Package settings → Manage Actions access), and
its `.npmrc` points the scope at the registry with `@buijs-dev:registry=https://npm.pkg.github.com`. Sites without
such a package are not affected.

## Documentation

The Stratastax documentation is on [docs.stratastax.dev](https://docs.stratastax.dev/). Its page there is [Gradle and CI](https://docs.stratastax.dev/technical/components/gradle/).
