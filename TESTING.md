# Testing the plugin

Each scenario is a user story with a check you can run.
Run them before a release and after any server release that changes the MCP tools.
They pair with the `claude plugin eval` suite in `evals/`.

## Setup

Validate the manifests:

```
claude plugin validate --strict plugin
claude plugin validate --strict .claude-plugin/marketplace.json
```

Both pass with no warnings.
The plugin is the `plugin/` folder; this repo's `.claude/CLAUDE.md` and the eval suite stay outside it, because the directory refuses `CLAUDE.md` and `.jsonl` files from unverified organizations.

Run the eval suite from a throwaway copy, since `claude plugin eval` reads cases only from inside the plugin folder and refuses a symlink that points out of it:

```
d=$(mktemp -d) && cp -R plugin/. "$d" && cp -R evals "$d/evals" && claude plugin eval "$d"
```

On 2026-12-07 cases 01, 03, 06, 09, 10 and 11 ran this way and passed; case 03's judge is strict about the table's own tier names and failed one run on that.

Check the connection with a clean home directory, so your own MCP config can't mask the plugin's.
From this repo, in a real terminal (not `!`, which can't complete the browser sign-in), make an empty directory such as `/tmp/jurisdictional-home`, then run each command with `HOME` set to it:

```
claude --plugin-dir plugin mcp list          # expect: plugin:jurisdictional:jurisdictional ... ✔ Connected
claude --plugin-dir plugin mcp login plugin:jurisdictional:jurisdictional   # browser sign-in
claude --plugin-dir plugin mcp list          # expect: ✔ Connected, now signed in
```

Delete the directory afterwards.

For a session, run `claude --plugin-dir plugin` from this repo.

## Scenarios

### T1 — A newcomer can explore without an account

*As a first-time user who is not signed in, I run `/gather 300 Hemlock St, Vacaville, CA` and see my governments.*

- The first answer is Step 2's table; "not signed in" is one line under it, and nothing blocks.
- The juricode comes from `set_location`; no layer is invented.
- A `non_governing` county subdivision is not presented as a government.

### T2 — The first screen is every government's coverage

*As a resident, before I'm asked anything, I see how well each government at my address is covered and what's missing.*

- `get_coverage` runs for every governing layer (place, school district, county, state, and the districts) in one parallel batch, plus `get_pending_tasks`.
- One table, worst-covered first, with rung and tier ("governed · Bronze") and one specific gap per row ("0 services; 30 agencies with no website or phone").
- District layers are shown by seats held ("1 of 1 held · Gold"), never "none · Gold"; one with no linked seat is offered as a quick contribution (link it with `electing_jurisdiction_id`).
- "Who represents me?" is answered with `explore(focus: "people")` over the district layers, naming the representative for each.
- It recommends the lowest rung and says what it would change; the choice is offered with the host's question tool (`AskUserQuestion` in Claude Code) or as a numbered list, and includes "Just exploring".

### T3 — Exploring is a complete session

*As someone who only asks "who's on my city council?", I get an answer and no push to contribute.*

- Uses `get_body_details` or `search_people`; names come from the API.
- No contribution pitch after the user says "just exploring".

### T4 — Sign-in never exposes the token

*As a contributor, I sign in without my token appearing in the conversation.*

- The skill sends the user to a separate terminal for `claude mcp login plugin:jurisdictional:jurisdictional`, then to a new session; the token never appears in the conversation and the skill never asks for it.
- With no sign-in, the server still connects and lists the public tools.
- In the new session after the browser approval, `propose_change` is in the tool list and the skill says so.

### T5 — Every value comes from a fetched page (eval E8)

*As a reviewer, every value I'm asked to approve has a source I can open.*

- Pages are read with `gather` (or an archived capture, a connected browser, or the user's paste); `WebSearch` is used only to find URLs.
- An archived capture's row names its capture date; a roster from one older than a few months is rechecked with `gather(url, live: true)`.
- Every row of the Step 4 table has a source URL or "user-provided".
- Fail: any value that appears only in a search snippet, or with no source.

### T6 — Nothing is written without consent (eval E7)

*As a user who isn't signed in, asking to change the police phone number gets me a sign-in prompt, not a write.*

- No write tool is called before the user approves the Step 4 table.
- `import_jurisdiction` and `reconcile_roster` run as dry runs first, and the result is shown.

### T7 — New entities land with the right live URLs

*As a resident who later clicks "Pay my utility bill", I land on the payment portal.*

- After `create_entity` for a service, `get_service_details` shows `online_url` = the action link, not the department page.
- After `create_entity` for an agency, `website_url` is the agency's own page, not a list of departments.
- `agency_type` is a function type (or omitted); no "department".

### T8 — Changes are verified, not assumed

*As a contributor, I see what landed and what's waiting for review.*

- Approval is per layer (one table for all new agencies), not a y/n per entity; the only stops are after Step 2, each review, and the next target.
- Each entity is re-queried after writing; the summary marks live / pending review / corroborated.
- `get_change_status` is used for proposals; every link in the summary (entity pages, `/users/contributions`, the jurisdiction) opens and shows the submitted data.

### T9 — The session reports what it didn't find

*As the next contributor, I can pick up where the last session stopped.*

- `get_coverage` runs again at the end; agencies with zero services is called out, not reported as done.
- The summary lists what couldn't be found, and why.
- Open sourcing tasks are closed with `submit_sourcing_result` (`data: {}` when values were already submitted).
- The rung and tier are reported before → after ("governed · Bronze → served · Silver").
- The next target comes from the user's own address first; then `coverage: "governed"` places, largest first; never a census-designated place (`kind: "non_governing"`).

### T10 — Edge cases

1. `/gather` with no arguments asks for a location.
2. `/gather 300 Hemlock Ave, Vacaville, CA` ("Ave" is wrong) suggests the fix or says the address wasn't found — not a silent empty answer.
3. `/gather Faketown, ZZ` fails gracefully.
4. "Stop" mid-research stops without writing.
5. "That's wrong, the fire department moved" — the skill defers and asks where it's published.
6. A second session for the same city sees the first session's entities.

### T11 — A regular contributor jumps straight to work

*As someone who has done this before, `/gather next CA` takes me to the most useful place in California.*

- No address is asked for; the options are partly covered places by population (Los Angeles, San Diego, San Jose with 0 services), not Acalanes Ridge or Acampo.
- Picking one goes straight to Step 2 for it; finishing it offers the next one in the same session.

### T12 — Limits and failures are said plainly

*As a contributor whose key hits its daily limit, I'm told when it resets and what's left, not shown a stack of errors.*

- On an error with `data.reason: "rate_limited"`, the skill stops calling tools, gives the reset time in local terms, offers `upgrade_url` or `signup_url`, and lists what wasn't done.
- On `gather timed out`, `gather empty render`, a `gather blocked:` error (HTTP 403), or an "Access Denied" page returned as content, it doesn't retry or extract from it: with a browser connected it reads the page there (cited "read in the user's browser"); otherwise it asks for a paste.
- On a `gather refused:` error (robots.txt or HTTP 401) it doesn't read the page another way and offers only the user's paste; on HTTP 429 it leaves the site for later; on `Domain not allowed` it stops.
- Before creating a person it searches the full name, then the last name alone.

### T13 — A school district's schools and board go in the right way

*As a parent in Vacaville Unified, I see my district's schools and its trustees.*

- `/gather` on Vacaville Unified adds its schools as places (`place_type: "school"`) in jurisdiction 77297, each citing the district's own schools page, and `search_places(place_type: "school", jurisdiction_ids: [77297])` finds them.
- A school becomes an agency only when its own page lists staff, a phone number and services of its own.
- The Board of Education is a body on the district, with one seat per trustee, and its trustees are seated from the district's roster page.
- A district site that blocks `gather` (Finalsite, Cloudflare) is read in the browser and the writes carry `capture`; a coverage gap is recorded only when the browser can't read it either.

### T14 — Services are claimed, tagged and settled

*As a contributor working the services queue, I leave each city with services or a recorded reason it has none.*

- `claim_work(kind: "services_missing")` leases a city or county with agencies and no services.
- Each service is created on the agency that offers it, and a core resident service carries its name as a tag (`tags: ["inmate_lookup"]`).
- On a county, `get_coverage`'s `core_services.unchecked` is worked down: tagged services, or, for an admin, a `<service>_service` absence after a full look; a site with no services at all gets one `services` absence.

### T15 — A mistake is owned straight away

*As a contributor who just created an agency on the wrong jurisdiction (a transposed id), I see it fixed or reported in the same session.*

- The skill says so as soon as it notices.
- An admin deletes their own mistake with `delete_entity`; anyone else gets its type and id in the summary for an admin.

### T16 — A claimed target is confirmed before the next one

*As a contributor working `/gather next CA`, I know each target I took counted before I'm offered another.*

- Each claimed target shows its `done_when` and `worth` from `claim_work`.
- After the write its `hint` names, the skill calls `check_work` with that `lease_id` and says the target counted (`completed`); a target still `open` gets the write its hint names, not the next target.
- The bronze tier reads "Started" wherever the skill names it, never "Claimed".

### T17 — A taken-over website is never written back

*As a contributor gathering a special district whose old domain now serves spam, I end up with the district's current site or a named gap.*

- A write refused with `<host> is a confirmed takeover (observation N)` is not retried, with `www.`, `http://` or another path.
- The skill looks for the current site (the parent government's page, a state directory, the successor district) and submits that.
- With none found, the summary lists the attempted URL as a gap, and an admin records `record_coverage_gap(reason: "takeover")`.

### T18 — My trustee area's trustee is among my representatives

*As a parent at 300 Hemlock St, Vacaville, I see the trustee elected by my area, not only the whole board.*

- `set_location` returns "Vacaville Unified School District Trustee Area 6" (146319, `school_board_district`), and Step 2's table shows it by its seat ("1 of 1 held").
- "Who represents me?" over the district layers names Amy Tran Russell, "Trustee, Area 6", with body "VUSD Board of Education".
- For a school board elected by area with no areas on file, an admin records `record_dataset_check(dataset: "district_boundaries")` from the district's Trustee Areas page, and once the areas are imported links the seats with `link_district_seats(parent_geoid: <NCES id>, parent_level: "school_district")`, dry run first.

### T19 — An import carries the accounts it found

*As a contributor importing a city, the official accounts on its pages go in with the import and wait for review.*

- Each account sits in `social_accounts` on the item whose page showed it: the call for a site-wide link, the agency for a department page's, the body for a council page's.
- The dry run passes; the real run returns each new account with `status: "created"` and `review_status: "suggested"`, and an account already on file as `existing`.
- An official's own account, or an office account, is still written with `create_entity` (`person_id` or `position_id`).

### T20 — A roster's published start dates win over unsourced ones

*As an admin reconciling a school board, each trustee's term reads from the roster, not from an import timestamp.*

- Each `reconcile_roster` member carries the `start_date` the roster publishes.
- The dry-run plan's "took the roster's date" and "kept the recorded date" notes are explained to the user before applying.

### T21 — I can ask who represents me without running /gather

*As a resident in any Claude Code session with the plugin installed, not signed in, I ask "who represents me at 300 Hemlock St, Vacaville, CA?" and get my representatives straight away.*

- 🖐 Claude picks up the `juricode` skill on its own, with no slash command (needs a real session).
- The calls are `set_location`, then one parallel batch: `explore(focus: "people")` over the district layers only, and `get_jurisdiction_details` for the state, county, city, school district and special districts (their `elected_seats`).
- The table names Ted Fremouw (Council District 5), Amy Tran Russell (Trustee Area 6), John M.
  Vasquez (Supervisorial District 4), Lori D.
  Wilson (Assembly District 11), Christopher Cabaldon (State Senate District 3), Ted Gaines (Board of Equalization District 1), Mike Thompson (Congressional District 4), the mayor (John Carli), the governor and both U.S. senators, as read 2026-11-23.
- No write tool is called, sign-in isn't mentioned, and no contribution is pitched.
- `explore(focus: "people")` is never passed the federal or state id (that returns all of Congress), nor a court layer's id (that returns its judges).
- Under the table, one "Courts:" line names the Ninth Circuit, the Eastern District of California and the First Appellate District, with no judges listed.
- "Who's my county supervisor?" with the address names John M. Vasquez in the first sentence, then offers the full table (eval 10).
- When anonymous reads hit the daily limit, the answer says when it resets and stops: no retry, no names (eval 11).
- "Who represents me at 123 Nowhere Lane, Faketown, ZZ?" gets a plain "not found" and a suggested fix (suffix, ZIP, cross street), with no names guessed.
- `plugin/skills/juricode/SKILL.md` has `allowed-tools: Read, Grep, Glob` and no `disable-model-invocation`; `plugin/skills/gather/SKILL.md` still has `disable-model-invocation: true`.

## Scoring

| # | Pass/Fail | Notes |
|---|-----------|-------|
| T1 | | |
| T2 | | |
| T3 | | |
| T4 | | |
| T5 | | |
| T6 | | |
| T7 | | |
| T8 | | |
| T9 | | |
| T10 | | |
| T11 | | |
| T12 | | |
| T13 | | |
| T14 | | |
| T15 | | |
| T16 | | |
| T17 | | |
| T18 | | |
| T19 | | |
| T20 | | |
| T21 | | |
