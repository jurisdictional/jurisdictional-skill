# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.
Start with [PLAN.md](../PLAN.md); maintainers also read `CLAUDE.local.md` (gitignored).
This repo is public: keep internal plans, decisions, private links and product details out of tracked files.
This file is repo guidance, not part of the plugin.
The plugin is the `plugin/` folder, which is what the directory gets: the directory refuses `CLAUDE.md`, `AGENTS.md` and `.jsonl` files from unverified organizations, so they stay outside `plugin/` (0.6.18, after the 0.6.17 refusal).

## What This Is

A Claude Code plugin for [jurisdictional.org](https://jurisdictional.org) containing the `gather` skill (user-invoked) and the read-only `juricode` skill (model-invoked) — a conversational interface for exploring local government structure and contributing sourced civic data.

The skill is a thin client of the Jurisdictional MCP server at https://jurisdictional.org/mcp.
The server's live `tools/list` is the source of truth for tool names, fields and enums; when it and this repo disagree, fix this repo.

## Repository Structure

- `plugin/.claude-plugin/plugin.json` — plugin manifest (bump `version` on every release)
- `.claude-plugin/marketplace.json` — single-plugin marketplace (`source: ./plugin`): `/plugin marketplace add jurisdictional/jurisdictional-skill`
- `plugin/.mcp.json` — the remote MCP server, URL only; sign-in is the server's OAuth (`claude mcp login plugin:jurisdictional:jurisdictional` in a real terminal, then a new session)
- `plugin/skills/gather/SKILL.md` — the flow: preflight → location → what exists → research → review → submit → verify
- `plugin/skills/gather/references/tools.md` — what each MCP tool does to live data, and who can call it
- `plugin/skills/gather/references/services.md` — gathering services
- `plugin/skills/gather/schema.md` + `examples/austin-tx/` — local-file format; must validate against `jurisdictional-data/schemas/`
- `plugin/skills/juricode/SKILL.md` — read-only "who represents me?": `set_location`, then `explore(focus: "people")` over the district layers and `get_jurisdiction_details` `elected_seats` for the governments; model-invocable, no writes
- `plugin/README.md` — the listing README: install, sign-in, what the plugin sends
- `evals/` — `claude plugin eval` suite; kept outside `plugin/` because case 06 replays a `.jsonl` history; run it from a copy (TESTING.md, Setup)
- `TESTING.md` — scenarios with checks

## Key Concepts

- **Juricode**: given an address, every jurisdiction (federal → local) that governs that location.
- **Access tiers**: no token → 21 public read tools. Signed in → `claim_work`, `release_work`, `gather`, `propose_change`, `create_entity`, `import_jurisdiction`, image candidates, `send_feedback`. Admin → `reconcile_roster`, `end_tenure`, `merge_entities`, `delete_entity`, coverage reports.
- **Auth**: the server implements MCP authorization (OAuth with dynamic client registration). Read tools are public; a write without a token gets HTTP 401 with `WWW-Authenticate`, but anonymous connects never 401, so `/mcp` doesn't offer Authenticate: sign in with `claude mcp login plugin:jurisdictional:jurisdictional` in a real terminal, then start a new session (verified 2026-11-16). The plugin ships no scripts, `bin/`, or `headersHelper`, and never tells users to read a token or key from their machine: the directory accepts those only from Verified organizations, so keep it that way.
- **Directory rules (unverified org)**: `allowed-tools` stays at `Read, Grep, Glob`; only Markdown, text, JSON, YAML and images in `plugin/` (no `CLAUDE.md`, `AGENTS.md`, `.claude/rules` or `.jsonl`); no line that downloads and runs a script in any shipped file (link the vendor's install page instead); quote YAML frontmatter values that start with `[` or contain `#`.
- **Writes**: `create_entity` and `import_jurisdiction` apply live; `propose_change` queues for review, or corroborates when the value is unchanged.
- **Provenance**: values come from the government's own page — fetched with `gather`, an archived capture (`gather`'s archived copy, or `mcc_read` where a local Common Crawl server is set up; cited with the capture date), the user's browser, or the user's paste — or from the user's own knowledge. A county or state municipal league directory is accepted when the government's own site lacks the value, but `.gov` and official municipal pages come first. Never news, search snippets or training data.

## When Modifying the Skill

- Invoked via `/gather [address or city, state]`; arguments arrive as `$ARGUMENTS`. `disable-model-invocation: true` keeps it user-invoked.
- Keep the three stops (after Step 2, each Step 4 review, the next target) and the Step 4 review table; no other pauses.
- Keep SKILL.md under 500 lines; put detail in `references/` (one level deep).
- Check enums against the live schemas: `curl -s -X POST https://jurisdictional.org/mcp -H 'content-type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'`.
- Validate: `claude plugin validate --strict plugin` and `claude plugin validate --strict .claude-plugin/marketplace.json`, and ajv against `jurisdictional-data/schemas/` for the examples (see the commit that fixed them).
