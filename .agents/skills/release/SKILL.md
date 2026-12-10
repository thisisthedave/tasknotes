---
name: release
description: Prepare, verify, and publish GitHub releases for this TaskNotes keyboard fork. Use for kbd prereleases, release version bumps, and checking or publishing an approved release candidate.
---

# TaskNotes fork releases

## Choose the version and source

- Read the root `AGENTS.md` release rules and `I18N_GUIDE.md`. Confirm the fork remote and the intended source and maintenance branches from live Git refs. For a keyboard prerelease, use the current v5 keyboard line unless the user names another branch. Keep stable publication separate.
- Use the exact version the user requests. With no version, read the chosen source commit's `package.json`. A plain `X.Y.Z` becomes `X.Y.Z-kbd.1`. An existing `X.Y.Z-kbd.N` becomes `X.Y.Z-kbd.(N+1)`. For example, `5.2.0` becomes `5.2.0-kbd.1` and `5.2.0-kbd.1` becomes `5.2.0-kbd.2`. Ask which base to use if the current version has a different suffix. Check the exact version against local tags, remote tags, and GitHub releases. Stop on a collision and inspect its state before choosing a new version.
- Start a dedicated release worktree from the intended committed source. Preserve dirty files and unpublished work in the canonical checkout. Use the canonical `.ops/` collection if needed.

## Prepare and validate

1. Move the shipping entries from `docs/releases/unreleased.md` into `docs/releases/<version>.md` and retain the template comments. Verify issue and PR acknowledgements against the linked discussions. Follow the release-note conventions in `AGENTS.md`.
2. Run `npm version <version> --no-git-tag-version` from the release worktree. The version hook updates `manifest.json`, `versions.json`, and the documentation indexes. Inspect all hook changes, including generated documentation tracked by the repo, and confirm both copies of the version in `package-lock.json`. Run `node scripts/verify-release-source.mjs <version>`.
3. Initialize the tracked submodules with `git submodule update --init --recursive` and install the locked root and docs-builder dependencies in the release worktree. Match the Node version in `.github/workflows/release.yaml`. Use checkout line endings that match CI for byte-for-byte vendor checks, and run tasks that regenerate the same catalogues sequentially. Run the full Jest suite, integration and other applicable checks in `.github/workflows/test.yml`, strict lint, typecheck, i18n verification, docs checks, the production build, and the bundle and dependency checks. Run native Obsidian checks per `AGENTS.md` with a separate profile, vault, and debug port. Verify the vault over CDP before interacting and smoke-test keyboard and project workflows. Compare failures against the relevant base before calling them pre-existing. Report every failed, unavailable, or manual check.
4. Commit locally as `release <version>`. Present the exact commit, version, release notes, intended GitHub repository and branch, and validation results. Ask for approval to publish that candidate and stop. A request to prepare or push a branch cannot approve publication. A changed candidate needs validation and fresh approval.

## Publish an approved keyboard prerelease

1. Recheck the approved candidate and live remote refs. Create an annotated tag named exactly `<version>`, with no `v` prefix, on the approved commit, and push only that tag to the fork. Verify that the remote tag dereferences to the approved commit. Follow `AGENTS.md` for branch updates and stable releases. For the fork prerelease, fast-forward the approved keyboard maintenance branch only if that branch update is authorized and still safe.
2. Wait for the tag-triggered **Release Obsidian Plugin** workflow for that tag and commit. It builds the production bundle, checks the size budget, attests the files, and uploads `main.js`, `manifest.json`, and `styles.css` to a GitHub draft. Verify the draft's approved notes, all three assets, manifest version and minimum Obsidian version, asset digests, and provenance for the approved commit.
3. If an existing draft is missing an asset, inspect the workflow and recover the attested artifact from that exact approved build. Use the draft editor's file upload or run `gh release upload <version> main.js manifest.json styles.css --repo <owner/repo>`, passing only missing files from the verified artifact directory. Stop for provenance mismatches or existing assets that would need replacement. Inspect uncertain remote state before retrying.
4. Publish the verified draft as a prerelease. With GitHub CLI, use `gh release edit <version> --draft=false --prerelease=true --latest=false --repo <owner/repo>`. Verify the release URL, tag, publication state, prerelease flag, and assets on GitHub, and report the branch, tag, and release states separately. Keep a failed or published tag intact. Correct bad source with a new candidate and version.
