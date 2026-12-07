# PLAN

The plugin's maintainers track its tasks and listing work privately; this file keeps only what a contributor needs here.

## Now

The current version is in `plugin/.claude-plugin/plugin.json`.
The plugin is the `plugin/` folder; the repo root holds the marketplace, `TESTING.md` and the eval suite.
Directory submissions name `plugin/` as the plugin folder, never the repo root, which holds files the directory refuses.

## Working here

- Read `.claude/CLAUDE.md` for the layout and the directory's rules.
- Before a release, run the checks in `TESTING.md` (Setup) and bump `version`.
- When the server's live `tools/list` and this repo disagree, the server wins: fix this repo.
