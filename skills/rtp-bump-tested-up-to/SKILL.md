---
name: rtp-bump-tested-up-to
disable-model-invocation: true
description: Update a WordPress plugin's Tested up to metadata and publish through rtp-build. Use a patch release by default, or propose a combined release for approval when functional changes are pending.
---

# rtp-bump-tested-up-to

By default, prepare a patch release for the WordPress tested-up-to update.
Invoking this skill authorizes that release, including commits, tagging and
pushing. If unreleased functional changes are present, get approval for the
combined release as described below. Both paths commit the metadata line
separately and use `rtp-build` to commit and publish the remaining release work.

## Inputs

- **Plugin:** An optional plugin directory path or slug. If omitted, use the
  current directory only when it is the plugin's root directory. Resolve a slug
  against the available workspace; if it does not identify exactly one plugin,
  ask for its directory. Do not choose a plugin from a parent directory containing
  several plugins.
- **WordPress version:** An optional target such as `7.1`. If omitted, resolve the
  latest stable release from the official WordPress download page or version API.
  Record the full release version and use its first two components for the
  proposed `Tested up to` value. Do not select a beta or release candidate by
  default. If the lookup fails, ask for the target.

An explicit WordPress target must be a numeric version. Preserve the requested
target branch; do not silently replace it with the latest branch. A target is an
input to preparation, not evidence that compatibility testing has passed.

## 1. Check Git readiness

Run this check in the resolved plugin directory before discovering release
details or modifying plugin files.

1. Confirm the plugin has its own Git repository and identify its root, current
   branch and configured upstream. Stop if it is merely inside another project's
   repository, has a detached HEAD or has no unambiguous upstream.
2. Inspect Git status, including staged, unstaged and untracked files. If there
   is any uncommitted work, stop and explain that the plugin is not ready for a
   bump release. Identify the files involved. Do not stash, commit, discard or
   clean anything automatically. Ignored files are not uncommitted work.
3. Fetch the configured upstream remote to establish current remote state. If
   fetching fails, stop and report that being up to date could not be verified.
4. Compare the current branch with its upstream:
   - **Equal:** Continue.
   - **Ahead only:** Continue and report the unpublished commits that publication
     will also push.
   - **Behind only:** Fast-forward to the fetched upstream with
     `git merge --ff-only @{upstream}`. Do not create a merge commit or rebase.
   - **Diverged:** Stop and report the divergence. Do not push or reconcile
     branches automatically.
5. After a fast-forward, check Git status and the upstream comparison again.
   Continue only when the worktree is clean and the branch matches its upstream.
   If the fast-forward fails, stop without attempting a repair.

## 2. Discover plugin conventions

Read the plugin's build instructions and identify the files needed for the release.

### Build instructions

- Look for `BUILD.md`, `_build.md` or `build.md`, or similar in the plugin root.
- If none is present, report that the build instructions are missing. If several
  candidates exist, report the ambiguity and ask which is authoritative before
  proceeding with release preparation.
- Read the identified document and follow any explicit references needed to
  understand this plugin's build and release process.

### Readmes and version fields

- Locate the WordPress `readme.txt` and the GitHub Markdown readme, respecting
  their existing filenames and capitalization. Report missing or ambiguous files.
- Identify both changelog sections and their existing heading, date and entry
  conventions.
- Identify the upgrade-notice section in `readme.txt` and the versions it retains.
- Locate the main plugin PHP header and record its current version, the readme's
  stable tag and tested WordPress value, and the latest relevant release tag.
- Use the build instructions and source references to identify other plugin
  version fields, such as constants or package metadata. Distinguish plugin
  release versions from dependency versions; do not assume every version string
  should be bumped.
- Report conflicting version values without correcting them. Stale npm root
  package versions are handled by `rtp-build` during publication and do not block
  preparation when the plugin release version is unambiguous.

### Build and release commands

- Identify the documented checks and any compilation required before `rtp-build`.
  npm package version synchronization, POT generation and packaging belong to
  `rtp-build` during publication.

## 3. Determine the release scope and version

If `Tested up to` already matches the WordPress target, stop because no bump is
needed. Otherwise, inspect all changes since the latest relevant release tag
through HEAD, including commits already pushed and unpublished commits.

- **Metadata-only patch:** If there are no unreleased functional changes,
  increment the patch version and proceed without an interim approval prompt.
- **Combined release:** If there are unreleased functional changes, assess the
  version from the full release diff. Use a patch for backward-compatible bug
  fixes, a minor version for backward-compatible features or public API
  deprecations, and a major version for breaking public API changes. Use the
  highest applicable bump and reset lower version components to zero. The
  WordPress target is independent of the plugin's release version.

For a combined release, show the pending user-facing changes, the proposed
plugin version and rationale, the WordPress metadata update, and the proposed
changelog entries. Identify any unpublished commits the release would push.
Ask for explicit approval of that release scope and version before editing
files or building. If the approved scope or version changes, get approval
again. Approval covers preparation, commits, tagging and pushing, subject to
any review pause or preparation-only limit the user requests.

## 4. Prepare the release

1. Before the first build, check for a running watcher; ask if its status cannot
   be established. Reuse its output and avoid duplicate builds.
2. Update `Tested up to` in `readme.txt` to the target WordPress branch.
3. Set the selected plugin version in the applicable references identified
   from its build instructions, including the plugin
   header, stable tag and relevant constants. Do not edit version fields in
   `package.json` or `package-lock.json`, or run `npm version` during preparation;
   `rtp-build` synchronizes those to the plugin release version using `npm version`
   during publication. Leave dependency versions and minimum WordPress/PHP
   requirements unchanged.
4. Add the release changelog to both readmes using their existing heading and
   date formats. Use the same entry text in both. Document the WordPress
   metadata update and, for a combined release, the user-facing fixes, features
   and any breaking changes or upgrade steps. Claim successful compatibility
   testing only when supported by actual testing or the user's confirmation.
   Update the `readme.txt` upgrade notice to highlight the most important change
   for users and retain at most the latest three versions of notices.
5. Run any required compilation and relevant checks against the prepared changes.
   Stop if required checks fail.
6. Review Git status and the full diff, run `git diff --check`, and confirm that
   the changes contain only intended release preparation and generated files.
   Keep everything unstaged and uncommitted until the metadata commit below.

## 5. Commit metadata and publish

Briefly report the version changes, check results and any outstanding manual
compatibility testing, then continue directly to the metadata commit and
`rtp-build`. Do not claim compatibility testing passed without evidence.

If the user explicitly requested preparation only or a review pause, show the
prepared diff and stop here with changes unstaged and uncommitted.

1. Check that the remaining changes contain only the intended release preparation.
   `rtp-build` stages all remaining changes with `git add -A`.
2. Stage only the `Tested up to` metadata change. The same readme also contains
   the stable-tag, changelog and upgrade-notice changes, so stage the exact
   metadata line. Inspect the staged diff to verify that nothing else is included.
3. Commit that staged change as:

   ```text
   docs(meta): bump tested up to X.X
   ```

   Replace `X.X` with the target WordPress branch. Leave all other preparation
   changes uncommitted.
4. Run `rtp-build` from the plugin root with the remaining preparation changes
   uncommitted. It synchronizes npm root package versions using `npm version`,
   generates the POT and package, commits all remaining changes as
   `chore(release): deploy vX.Y.Z`, tags that commit and pushes.
5. Report the command result. If it fails, stop and identify the failed step.
