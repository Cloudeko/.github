# Cloudeko build workflows

The reusable GitHub Actions workflows of the Cloudeko repositories, and their Renovate preset. A repository calls the
workflows at the tag `v1`. A change that breaks a caller gets the next major tag.

## Workflows

The repository has the following workflows:

| Workflow | Runs on | What it does |
| --- | --- | --- |
| `build.yml` | `workflow_call` | Runs `mvn verify` on Linux with Docker for each profile, and deploys a snapshot version on a push to `main`. |
| `native.yml` | `workflow_call` | Builds and tests the native binary of each platform with `mvn -Pnative verify`, and uploads it. |
| `release-please.yml` | `workflow_call` | Runs release-please, deploys a release to GitHub Packages, and attaches its files. |
| `renovate.yml` | a schedule, once a day | Runs Renovate on each `Cloudeko/*` repository that has a `renovate.json`. |

`build.yml` has the following input:

| Input | Required | Description |
| --- | --- | --- |
| `profiles` | no | A JSON array of Maven profile names, `'[""]'` when it is missing. |

Each name runs `mvn verify` once with `-P<PROFILE>`, and an empty name runs it without a profile. Each run is a job
named by its profile, such as `verify (oldest-databases)`, or `verify (default)` for the empty name.

`native.yml` has the following inputs:

| Input | Required | Description |
| --- | --- | --- |
| `module` | yes | The Maven module of the native binary, such as `cloudeko-kms` or `cloudeko-state-dist`. |
| `binary` | yes | The name of the native binary, such as `cloudeko-state`. |
| `ref` | no | The Git ref to build. Empty builds the commit of the run. |

It runs `mvn -Pnative verify -pl <MODULE> -am`, which builds the binary and runs the start test of the repository
through failsafe. When a test fails, it uploads the test reports. It uploads `<BINARY>-linux-x64.tar.gz`, `<BINARY>-linux-arm64.tar.gz`, `<BINARY>-macos-arm64.tar.gz` and
`<BINARY>-windows-x64.zip`. Each archive has the binary at its top level.

`release-please.yml` has the following inputs:

| Input | Required | Description |
| --- | --- | --- |
| `module` | no | The Maven module of the native binary. Empty means a library. |
| `binary` | no | The name of the native binary. Empty means a library. |

A library attaches the jars that start with the name of its repository to the release. A service builds its native
binaries through `native.yml` and attaches the archives.

Each workflow reads the packages of other Cloudeko repositories, such as `cloudeko-parent`, with the token of the run.
It sets up the Maven server `github` for this. A package grants read access to each repository that uses it.

## Callers

A library has these two workflows. This one, like `cloudeko-data`, also runs its tests with the profile
`oldest-databases`:

```yaml
name: build

on:
  push:
    branches: [ main ]
  pull_request:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  build:
    uses: Cloudeko/.github/.github/workflows/build.yml@v1
    with:
      profiles: '["", "oldest-databases"]'
    permissions:
      contents: read
      checks: write
      packages: write
    secrets: inherit
```

```yaml
name: release-please

on:
  push:
    branches: [ main ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  release-please:
    uses: Cloudeko/.github/.github/workflows/release-please.yml@v1
    permissions:
      contents: write
      pull-requests: write
      packages: write
    secrets: inherit
```

A service also builds its native binaries, and passes its module and binary to the release:

```yaml
name: build

on:
  push:
    branches: [ main ]
  pull_request:
  workflow_dispatch:

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  build:
    uses: Cloudeko/.github/.github/workflows/build.yml@v1
    permissions:
      contents: read
      checks: write
      packages: write
    secrets: inherit

  native:
    uses: Cloudeko/.github/.github/workflows/native.yml@v1
    with:
      module: cloudeko-state-dist
      binary: cloudeko-state
    permissions:
      contents: read
      packages: read
    secrets: inherit
```

```yaml
name: release-please

on:
  push:
    branches: [ main ]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  release-please:
    uses: Cloudeko/.github/.github/workflows/release-please.yml@v1
    with:
      module: cloudeko-state-dist
      binary: cloudeko-state
    permissions:
      contents: write
      pull-requests: write
      packages: write
    secrets: inherit
```

## Renovate

`default.json` is the Renovate preset of every repository. A repository uses it with this `renovate.json`:

```json
{ "extends": ["local>Cloudeko/.github"] }
```

The preset has the following rules:

- Each update of a `dev.cloudeko` dependency, `cloudeko-parent` included, gets its own pull request.
- Vert.x updates in one pull request, and JUnit, AssertJ, Testcontainers, and the JDBC drivers in another.
- Each commit is a Conventional Commit of the type `deps`.
- No update merges on its own.
- Renovate reads the `dev.cloudeko` artifacts from `https://maven.pkg.github.com/cloudeko/*` with the token of the run.

Renovate also updates the tag of each call to these workflows, such as `@v1`, through its `github-actions` manager.

`renovate.yml` opens the pull requests as the Cloudeko GitHub App. It makes a token for one run from the secrets
`RENOVATE_APP_ID` and `RENOVATE_APP_PRIVATE_KEY` of this repository. The app needs read and write access to contents,
pull requests and workflows, and is installed on the organization.
