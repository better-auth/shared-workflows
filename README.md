# Better Auth shared workflows

Reusable GitHub Actions workflows for Better Auth repositories.

## `.github/actions/setup-pnpm`

Sets up Node.js and pnpm, then installs dependencies with a frozen lockfile. The pnpm store cache remains disabled.

Requires pnpm 11 or newer in `packageManager`, a numeric Node.js version in `.nvmrc`, and a committed `pnpm-lock.yaml`.

```yaml
- uses: actions/checkout@<commit-sha>
  with:
    persist-credentials: false

- uses: better-auth/shared-workflows/.github/actions/setup-pnpm@<commit-sha>
```

Set `node-version` to override `.nvmrc`, such as in a matrix job:

```yaml
- uses: better-auth/shared-workflows/.github/actions/setup-pnpm@<commit-sha>
  with:
    node-version: ${{ matrix.node-version }}
```

## `release-bumpp-library.yml`

Publishes packages from a pnpm project when a bumpp release pull request is merged.

The calling repository must export its release branch and npm tag from `bump.config.ts`:

```ts
export const releaseConfig = {
  branch: "main", // Release PR target
  npmTag: "latest", // npm dist-tag for stable releases
} as const;
```

It must also use pnpm, provide a `build` script and `.nvmrc`, and configure npm trusted publishing in a `release` environment.

For a maintenance branch, use the branch name and its npm tag instead, such as `v1.3.x` and `release-1.3`.

The `build` job installs, builds and packs without write access. The `publish` job holds the OIDC token and only publishes those tarballs with Node.js 24. The `release` job tags the merge commit and creates the GitHub release after npm has the packages.

Call the workflow from the package repository and pin it to a full commit SHA. Queue the calling workflow so each release sees the previous release's tag:

```yaml
name: Release

on:
  pull_request:
    types: [closed]

permissions: {}

concurrency:
  group: release
  queue: max

jobs:
  release:
    permissions:
      contents: write
      id-token: write
    uses: better-auth/shared-workflows/.github/workflows/release-bumpp-library.yml@<commit-sha>
    with:
      version-file: packages/example-library/package.json
```

Set `stage: true` to publish with `npm stage publish`. Nothing reaches npm users until a maintainer approves each staged version with 2FA, on npmjs.com or with `npm stage approve`. The tag and GitHub release are created when the packages are staged, before approval. Restrict the trusted publisher to staged publishing once the repository uses this.

```yaml
with:
  version-file: packages/example-library/package.json
  stage: true
```

## `lint-github-actions.yml`

Validates GitHub Actions workflows with actionlint and ShellCheck.

```yaml
name: Lint GitHub Actions

on:
  pull_request:
  push:
    branches: [main]

permissions: {}

jobs:
  lint:
    permissions:
      contents: read
    uses: better-auth/shared-workflows/.github/workflows/lint-github-actions.yml@<commit-sha>
```

## `zizmor.yml`

Runs zizmor in read-only blocking mode without GitHub Code Scanning.

```yaml
name: Zizmor

on:
  pull_request:

permissions: {}

jobs:
  zizmor:
    permissions:
      actions: read
      contents: read
    uses: better-auth/shared-workflows/.github/workflows/zizmor.yml@<commit-sha>
```

## `zizmor-code-scanning.yml`

Uploads zizmor findings to GitHub Code Scanning. Repository rulesets determine whether findings block merges.

```yaml
name: Zizmor Code Scanning

on:
  pull_request:
  push:
    branches: [main]

permissions: {}

jobs:
  zizmor:
    if: github.event_name == 'push' || !github.event.pull_request.head.repo.fork
    permissions:
      actions: read
      contents: read
      security-events: write
    uses: better-auth/shared-workflows/.github/workflows/zizmor-code-scanning.yml@<commit-sha>
```
