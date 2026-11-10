# Release Guide

## Prerequisites

- Local clone of the repo
- Node.js 24 or later and the npm that ships with it (the repository uses npm workspaces; yarn is not needed)
- Clean git state

```bash
git fetch origin
git checkout <your-branch>
npm ci
```

`npm ci` installs exactly what `package-lock.json` records, the same way CI and the publish workflow do.

## Documentation database (optional, before releasing)

`db/igniteui-docs.db` is a committed artifact shipped inside `@igniteui/mcp-server`. Rebuilding it is a separate, manual, **paid** workflow — `.github/workflows/build-docs-db.yml` — not part of the release. It opens a PR; merge that first, then release.

| Run it when | Skip it when |
|---|---|
| Upstream docs changed (submodule pointers moved) | MCP server code only — tools, renderers, providers |
| Compression or group-summary **prompt** changed | Schema/grouping changes you already built locally with `npm run release:db` |
| Compression **model** changed | Version bumps, CHANGELOG, docs |

**Mode:** prefer `incremental` — it recompresses only what changed upstream. `full` recompresses all ~1,230 docs (~3.5M output tokens, hours) *and* churns `component` metadata wholesale, so use it only for a prompt or model change that must reach every doc.

Dispatch it from the branch holding your `build-db.ts` changes, not `master` — a run on `master` builds against `master`'s schema. Verify the resulting PR with:

```bash
npm run report:toc-coverage --workspace=@igniteui/mcp-server   # 0 uncovered docs, no missing group summaries
npm run build                                                  # refreshes dist/ from db/
npm run validate:package --workspace=@igniteui/mcp-server
```

Both DB scripts live in the MCP package, so they need the workspace selector when run from the repo root — `npm run build` is the root script and does not.

## Steps

### 1. Build and test

```bash
npm test
```

This is the full gate: `pretest` runs `lint` then `build`, and `test` runs Jasmine under coverage.

> **If `lint` reports thousands of errors,** check whether the documentation submodules are checked out locally. They are in no tsconfig project, so typed linting cannot parse them, and CI never sees this because `nodejs.yml` checks out without submodules. Confirm none of the errors are in repo-owned files before proceeding:
>
> ```bash
> npm run lint 2>&1 | grep -E "^D:|^/" | grep -v "igniteui-doc-mcp/\(angular\|blazor\|react\|webcomponents\|common\)/"
> ```

### 2. Bump versions

```bash
npm run release -- <version>
```

Example: `npm run release -- 14.10.0-alpha.0`

npm appends everything after `--` to `lerna version`. A bare version would reach lerna without it too, but anything starting with `-` (e.g. a lerna option) is taken by npm itself unless it comes after `--`, so keep the `--` habit.

This runs `lerna version` (bumps all 5 packages), then the root `version` hook: `versionScript.ts` (adjusts Angular-derived versions and the `@igniteui/*` dependency ranges, syncs `server.json`). Lerna then refreshes `package-lock.json` itself (`npm install --package-lock-only`, because `lerna.json` sets `npmClient: npm`), so the lockfile records the new versions. It does **not** write the CHANGELOG; that is step 4.

The hook runs the compiled `scripts/versionScript.js`, so run step 1 first; on a fresh clone the script does not exist yet and the hook fails with `Cannot find module`.

**Always pass an explicit version.** `lerna.json` sets `"version": "independent"` and `release` runs with `--conventional-commits`, so omitting it lets Lerna derive a bump *per package* from that package's own commits — `igniteui-cli` can land on a minor while `@igniteui/cli-core` takes a patch. `versionScript.ts` will not repair that: it rewrites the two Angular-derived packages' versions and every dependency *range*, but it never rewrites `cli` / `core` / `mcp-server`'s own versions. The result is a broken lockstep, and since `npm-publish.yml` validates `@igniteui/mcp-server` against the git tag, the publish fails.

### 3. Review version changes

```bash
node -e "
  const pkgs = ['packages/core','packages/cli','packages/igx-templates','packages/ng-schematics','packages/igniteui-mcp/igniteui-doc-mcp'];
  pkgs.forEach(p => { const j = require('./' + p + '/package.json'); console.log(j.name + ': ' + j.version); });
"
```

Expected versions:
- `igniteui-cli` and `@igniteui/cli-core` → `<version>`
- `@igniteui/mcp-server` → `<version>` (versioned in lockstep with the core — `versionScript.ts`, `coreVersionedPackages`)
- `@igniteui/angular-templates` and `@igniteui/angular-schematics` → Angular-derived version
- CLI's dep on `@igniteui/mcp-server` is updated
- `packages/igniteui-mcp/igniteui-doc-mcp/server.json` matches the new version
- `package-lock.json` is modified too: it records each workspace package's version and its `@igniteui/*` ranges. Commit it with the rest; if it is left stale, the next `npm install` on anyone's machine rewrites it.

**How the Angular-derived version is built:** `<angular-major>.<angular-minor>.<core-version-with-dots-removed>`. The major/minor come from the latest supported Angular; the patch is `packages/core`'s version with its dots stripped, keeping any prerelease suffix. It reads `core`, not `cli` — normally identical, but not if the lockstep broke above.

So with Angular `9.0` and `npm run release -- 5.1.0-beta.3`:

| Package | Version |
|---|---|
| `igniteui-cli`, `@igniteui/cli-core`, `@igniteui/mcp-server` | `5.1.0-beta.3` |
| `@igniteui/angular-schematics`, `@igniteui/angular-templates` | `9.0.510-beta.3` |

Worth checking by hand — it is the one version the script computes rather than copies.

### 4. Edit CHANGELOG.md

The version bump does not touch `CHANGELOG.md`. The repository's `igniteui-cli-changelog` agent skill drafts the section (the bump prints the exact prompt to use); review it before committing.

Keep only relevant entries per package. Remove duplicates across packages — leave each entry only in the main affected package. For packages with no changes, leave a version-bump note.

### 5. Verify package contents

```bash
cd packages/igniteui-mcp/igniteui-doc-mcp && npm pack --dry-run && cd ../../..
cd packages/cli && npm pack --dry-run && cd ../..
```

Then run the same gate the publish workflow runs, so a failure surfaces here rather than mid-publish:

```bash
npm run validate:package --workspace=@igniteui/mcp-server -- --expected-version <version>
```

It checks `package.json` and `server.json` against the tag, the shipped DB's size, and that the DB is fully grouped with a summary for every group. `npm-publish.yml` runs it too — a DB that is not fully grouped **fails the publish**.

### 6. Commit

```bash
git add -A
git commit -m "release: <version>"
```

### 7. Push

```bash
git push origin <branch>
```

### 8. Create GitHub Release

- Go to **Releases → Draft a new release**
- **Target:** `master` (or the release branch, if the version commit is not on `master`)
- **Tag:** `<version>` (create new tag)
- **Title:** `<version>`
- **Description:** changelog excerpt
- **Pre-release:** check if version contains `alpha`, `beta`, or `rc`
- Hit **Publish release**

The `npm-publish.yml` workflow triggers automatically. It detects pre-release tags and publishes with the `next` npm dist-tag, otherwise `latest`.

**Prereleases reach npm but not the MCP Registry.** The registry publish steps are guarded by `if: ${{ !github.event.release.prerelease }}`, because the registry has no dist-tag equivalent — a prerelease there would present itself as the current version to every MCP client. So `@igniteui/mcp-server@<version>-alpha.N` is installable from npm, while the MCP Registry keeps showing the last stable release until you ship one.

### 9. Verify

Check the exact version published and where the dist-tags now point:

```bash
npm view @igniteui/mcp-server@<version> version
npm view igniteui-cli@<version> version
npm view igniteui-cli dist-tags
npm view @igniteui/mcp-server dist-tags
```

A stable release should move `latest`; a prerelease should move `next` and leave `latest` alone.

To inspect a published package:

```bash
npm pack @igniteui/mcp-server@<version>
tar tzf igniteui-mcp-server-<version>.tgz
```

### 10. Update references in igniteui-angular

[igniteui-angular](https://github.com/IgniteUI/igniteui-angular) (>= 9) depends on `@igniteui/angular-schematics`. That reference must be updated whenever at least a major version of `igniteui-cli` / `@igniteui/angular-schematics` is released. It is a manual edit — the reference is not in the project's main `package.json` and there is no lockfile entry. Use [this PR](https://github.com/IgniteUI/igniteui-angular/pull/6435/files) as the model.

> **Note:** as that PR shows, `@angular-devkit/schematics` must be kept in sync between the two repos. Angular dependency updates in `igniteui-angular` and `igniteui-cli` therefore need to happen together, and **before** publishing from this repo.

## Troubleshooting

### "You cannot publish over the previously published versions"

All packages must be bumped to a new version. Run `npm run release -- <new-version>`, commit, and create a new release.

### "402 Payment Required" on scoped package

First publish of a scoped package requires public access. Ensure `"publishConfig": { "access": "public" }` is in the package's `package.json`.

### Need to redo a release

1. Delete the release on GitHub (Releases page → click release → Delete)
2. Delete the tag:
   ```bash
   git push --delete origin <tag>
   git tag -d <tag>
   ```
3. Push fixes
4. Create a new release

**Note:** If some packages already published at the old version, you must bump to a new version — npm does not allow republishing.
