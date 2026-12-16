# Cobalt Themes for Orca

Keep the plugin data-only. Preserve plugin and theme IDs across updates so
Orca can restore saved selections. Update README.md when installation or
visible behavior changes. Keep public examples free of local paths.

## Validation

Install [prek](https://prek.j178.dev/installation/) once and run `prek install`
in each clone. Run `prek run --all-files` for every change. For theme or
manifest changes, also run `orca plugin validate . --json` and
`orca plugin inspect . --json`. Confirm that only themes are contributed and
no permissions are requested.

## Git

The public repository is `zydtiger/orca-cobalt-themes` on GitHub.
Use a synchronized `main` for approved isolated edits. For larger changes,
use a short-lived `<prefix>/<task-name>` branch and a pull request.
Get explicit approval for commits, pushes, merges, tags and releases.

Write `prefix: imperative summary` without a scope or trailing period.
Use `feat` for additions, `fix` for corrections, `docs` for documentation
and `chore` for maintenance.

## Releases

The version in `orca-plugin.json` determines the annotated `vX.Y.Z` tag
and GitHub release title. Before 1.0, bump the minor version for breaking
changes to theme IDs or minimum Orca support and the patch for compatible
changes. Publish from a validated, synchronized `main`. GitHub protects
`refs/tags/v*` against updates and deletion. Never move a published tag.
Keep version history in GitHub release notes and verify the tagged install.
