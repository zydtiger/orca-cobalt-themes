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

## Cover screenshot

Regenerate `images/cover.png` (`1600x1000` PNG, under the large-file hook
limit) from a real isolated Orca window rather than a synthetic mockup. Launch
the Orca binary directly with a temporary directory passed to both
`--user-data-dir` and `ORCA_USER_DATA_PATH`. When running inside an existing
Orca session, unset inherited `ORCA_*` variables before launching the app and
invoke the CLI with `env -i PATH="$PATH" HOME="$HOME" ORCA_USER_DATA_PATH=<dir>`
so commands target the isolated runtime. Install only this plugin and open only
this repository in the isolated profile so no private workspaces appear,
capture with `orca plugin shot local.cobalt-themes --window --out <file>`, and
stop the isolated process and delete the temporary directory afterward.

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
