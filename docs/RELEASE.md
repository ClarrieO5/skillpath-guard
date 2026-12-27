# Release procedure

Merging, tagging and publishing need the maintainer's explicit approval.

## Prepare

1. Bump the version in `package.json`, `src/cli.mjs` (usage and `--version`), `src/core.mjs`, `tests/cli.test.mjs`, `.github/workflows/release-check.yml` and the README. `npm test` fails if they disagree.
2. Add `docs/RELEASE_NOTES_vX.Y.Z.md` and the changelog entry.
3. Run `npm run verify` and `npm pack --dry-run` (expect 8 files).
4. Open the PR and wait for all nine `quality` jobs. Do not waive a failure.

## Publish

Merge only when you can finish these steps within the hour: the README already names the new version.

1. Merge the PR, run `git fetch origin main`, and note the merge commit SHA.
2. On GitHub, draft a release with a new tag `vX.Y.Z` (lowercase `v`) targeting `main`. Confirm the SHA and paste the release notes. Tick **Set as a pre-release** only for a version you do not want people to use by default.
3. Check that `release-check` and the tag's `quality` run are green, and that `git ls-remote --tags origin vX.Y.Z` shows the SHA from step 1.
4. Publish to npm from a clean clone of the tag: `git clone --depth 1 --branch vX.Y.Z https://github.com/ClarrieO5/skillpath-guard.git`, then `npm run verify`, `npm login` and `npm publish`.
5. In an empty directory, `npx --yes --prefer-online skillpath-guard@X.Y.Z --version` must print the version. The registry can take a few minutes.
6. Record the run links in `docs/VALIDATION.md`.

An untested workflow for publishing with provenance is in `npm-publish.workflow.example.yml`.

## GitHub Marketplace (optional)

When drafting the release, tick **Publish this Action to the GitHub Marketplace** and choose a category. The owner must have two-factor authentication on and must accept the Marketplace Developer Agreement first.

## If something goes wrong

- Never move or delete a published tag, and never reuse a version number. `v0.3.1` (tagged before its release PR merged) and `V0.2.0` stay as they are.
- `release-check` fails: set the release back to draft and fix forward with a new version.
- A defect is already on npm: `npm deprecate skillpath-guard@X.Y.Z "<reason>"` and release a new version. Do not unpublish.
