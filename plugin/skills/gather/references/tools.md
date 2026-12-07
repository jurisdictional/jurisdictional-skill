# Jurisdictional MCP tools — what each one does when contributing

Read 2026-10-26 from the live `tools/list` and the server code; `city_page_missing:<kind>` and `unsourced_value` checked 2026-11-26 against the 2026-11-23 handoffs; claim_work, release_work, send_feedback and get_data_source checked 2026-11-17; the `api` page kind, county claim_work kinds, record_field_absence fields and register_meeting_source checked 2026-11-18; the `notices`, `alerts` and `plan` page kinds and the meeting venue, status, `external_id` and `timezone` rules, `agency_description_missing`, `services_missing`, core resident services, schools as places, the `plan` page absence, the agency-website source rule and the meeting-feed vendors checked 2026-11-20 on jurisdictional main (deployed); `check_work` with `done_when` and `worth`, the full `claim_work` kind list, `get_pending_tasks`' two answers, the "Started" tier, `gather refused:` errors, confirmed-takeover refusals, `social_accounts` on `import_jurisdiction`, roster start dates, trustee areas (`school_board_district`, `record_dataset_check`, `link_district_seats` `parent_level`) and seat bodies in `explore` checked 2026-11-22 on jurisdictional main (deployed); school-district roster headshots as `public-domain` (Decision 10), the refusal of place fields on other entity types, `.edu` and PDF text in `gather`, `seats` on positions, demand-ordered `claim_work`, `list_searched_gaps`, the `submit_image` rate limit and admin-only `get_data_source` checked 2026-12-07 on jurisdictional main (deployed).
The tool list itself is the source of truth: if a schema here disagrees with the one Claude sees, the live schema wins.

## Who sees what

| Access | Tools |
|---|---|
| **Anyone** (not signed in; 21 tools) | `set_location`, `explore`, `search_*` (jurisdictions, agencies, services, people, bodies, positions, places), `get_*_details` (jurisdiction, agency, service, person, body), `find_*_at_point`/`_near_point`, `get_coverage`, `get_pending_tasks`, `get_next_uncovered`, `list_searched_gaps` |
| **Signed in** | `claim_work`, `check_work`, `release_work`, `gather`, `propose_change`, `propose_changes`, `create_entity`, `import_jurisdiction`, `import_directory` and `register_meeting_source` (admins and trusted contributors), `get_change_status`, `submit_sourcing_result`, `submit_image`, `get_image`, `send_feedback` |
| **Admin** | `delete_entity`, `merge_entities`, `reconcile_roster`, `end_tenure`, `link_district_seats`, `record_dataset_check`, `approve_image`, `record_coverage_gap`, `record_field_absence`, `set_meeting_source_status`, `list_data_sources`, `get_data_source`, `get_coverage_stats`, `get_integrity_report`, and other read-only reports |

**Limits.** Admins are unlimited. A free key gets 2,000 reads per UTC day; contributions (`gather`, every write, `get_change_status`, the image tools) aren't counted.
Not signed in: 100 requests a day per IP (live since 2026-10-26), shared by everyone behind that address; one address's Step 2 costs about 10.
A limit reached is an error with `data.reason: "rate_limited"`, `reset_at`, and `upgrade_url` (signed in) or `signup_url` (not signed in).
Say so plainly, with the reset time in the user's terms, offer whichever link is there, list what's left undone, and stop; don't retry.

If `propose_change` is not in your tool list, the user is not signed in.
If `reconcile_roster` is not in it, they are not an admin — use the non-admin path noted below.

## Reading

- `set_location(address | latitude+longitude)` → geocode and the juricode: every jurisdiction layer at the point.
  County subdivisions carry `kind`: `governing`, `non_governing` (a statistical area that governs nothing) or `unclassified`.
  Don't present a `non_governing` layer as a government, and don't gather for it.
- `search_jurisdictions(query, level)` — `level` is `federal`, `state`, `county` or `municipal`.
- `get_jurisdiction_details(id | ocd_id)` — also takes an Open Civic Data id.
  A place carries `kind` (`governing`, `non_governing` for a census-designated place, `unclassified`) and `census_funcstat`.
  `elected_seats` lists the seats this jurisdiction elects, with each current holder (or null).
- `get_coverage(jurisdiction_id)` → `coverage.coverage_level` (the ladder below), `tier`, counts per layer (including `counts.places`), missing-contact counts, ranked recommendations by level, `core_services: {on_file, known_miss, unchecked}` (the core resident services below) and the government's `field_absences`.
  For an electoral district, coverage is its seats: `counts.elected_seats` / `elected_seats_held`, the tier is based on them, and the recommendations are `link_district_seat` (with the exact `create_entity` call) or `add_officials`.
- `get_pending_tasks(jurisdiction_id, task_type?)` — task types: discover_agencies, extract_agency_contacts, discover_bodies, extract_officials, extract_services, extract_meeting_schedule, verify_stale_data, resolve_url, extract_budget.
  It answers one of two ways.
  A stored task has an id: close it with `submit_sourcing_result`.
  With no stored task, it lists the jurisdiction's coverage gaps instead (agencies still lacking a phone or website), with no id: write those directly with `propose_change` or `import_jurisdiction`, after `claim_work` so no one else takes the same gap.
- `get_next_uncovered(state, level, coverage, limit)` — `coverage`: `none` (no agencies, the default), `agencies` (agencies but no council or board), `governed` (agencies and a body but no services), `served`.
  Largest population first. For places, only those with a government of their own (no census-designated places) unless `include_statistical: true`.
  An empty result means that rung is done in that state (California has no governing place at `none`): try the next rung.
- `get_body_details(id, as_of?)` → the body's seats and current holders, with tenure ids.
  Check it before gathering a roster from a website.
- `explore(focus: "people", jurisdiction_ids)` also returns whoever holds the seats those jurisdictions elect, so passing the district layers from `set_location` answers "who represents me". There is no `positions` focus.
  Pass district ids only: a state's or the federal id returns everyone on file in that government (all of Congress, the whole Assembly); seats elected at large (mayor, governor, U.S. senators) are in `get_jurisdiction_details`' `elected_seats` (checked 2026-11-23).
  Each seat names its body ("Solano County Board of Supervisors"), and a county's own id returns its supervisors.
- `search_people(query)` matches first, last or full name, ignoring case and accents. A middle initial stored in the first name ("Jane Q.") breaks a full-name match, so if "Jane Doe" finds nothing, search "Doe" and filter by jurisdiction before creating anyone.
- `get_*_details` return each field's sources and a corroboration count.
  Jurisdiction, agency and body details also return `pages: [{id, kind, url}]`.
- `search_places(query, place_type?, jurisdiction_ids?, limit?)` finds parks, libraries, schools and community centers by name, description or city.
- Duplicate agencies are being merged: an agency id from an earlier session may stop resolving. Search by name again rather than reusing it.

## Claiming work: `claim_work`, `release_work`

Signed in only.
- `claim_work(kind, state?, n?)` leases up to `n` targets (1–10, default 5) that nobody else holds, for 8 hours each.
  Targets come in demand order: the governments people looked up most in the last 30 days first (`searches_30d`), then by population, largest first; `list_searched_gaps(state?)` shows that demand with what each government still lacks, and anyone can call it.
  Kinds: `no_agencies` (a governing place or county with no agencies, largest first), `jurisdiction_website_missing` (a government with agencies but no website), `agency_phone_missing` (an agency with no phone), `agency_description_missing` (an agency with services and no description: read its About page and `propose_change` its `description`; its services stay out of the HSDS feed until it has one), `services_missing` (a governing city or county with agencies and no services, largest first: `create_entity` a service on the agency that offers each thing a resident can do, or, when the site lists none at all, a `services` absence), `statewide_seat_unlinked` (a statewide office not linked to its state with `electing_jurisdiction_id`), and, for admins, `website_check_missing` (a site with no recent takeover check; its write is the admin tool `submit_domain_check`).
  County kinds cover the county governments component by component, website first: `county_website_missing` (no website), `county_body_missing` (agencies but no governing board), `county_seats_unheld` (a county body with no current seat holder; these targets are bodies), `county_page_missing:<kind>` for budget, financial_report, plan, meetings, agendas, open_data, api, gis, procurement, jobs, notices and alerts (a county with a website and no page of that kind), and `county_social_missing` (no confirmed social account).
  City kinds: `city_page_missing:<kind>` for the same page kinds, at governing cities (Census FUNCSTAT A or B, never a census-designated place) with a website on file, largest first; the fill is the same as a county's.
  `unsourced_value` hands out a field whose last published value cited no source (an agency's website, phone or address, a person's email, phone or party). Its target differs: `id` is the queue row and `entity_type` is `"unsourced_value"`; the record is in `field: {entity_type, entity_id, field_name, old_value, claimed_at, change_id}`.
  Write to `field.entity_type` and `field.entity_id`, never to the target `id`: `propose_change` the value as the official page gives it, with that page as `source_url`, or, when the page publishes none, an admin records `record_field_absence` on that field.
  Never write the old value back without a page that shows it. A person's `political_affiliation` needs the person's own official page (a legislature roster, the county elections page); a page that doesn't state the party gets an absence, never a guess.
  A county or city target is done when the value is on file, in review, or recorded absent with `record_field_absence` (its hint names both).
  The tool's own description lists every kind and what each asks for; an unknown kind is an error naming the valid ones.
  Returns `claimed` (each with `id`, `entity_type`, `name`, `jurisdiction`, `website`, `hint`, `lease_id`, `lease_expires_at`, `done_when` and `worth`), `open_leases`, and a `check` line pointing at `check_work`; an empty `claimed` means no open targets of that kind there.
  `done_when` says in words what counts as done; `worth` is `{fills: "<entity_type>.<field>", credit}`, the field the target fills and the contributor credit once it is accepted.
  Both are fixed per kind.
  A lease holds the target's field, not its kind: `county_website_missing` and `jurisdiction_website_missing` both fill a jurisdiction's website, so one county is leased once, under whichever kind claimed it first.
- The write the `hint` names (`propose_change phone`, `import_jurisdiction`) ends the lease on its own once the target is filled, in review, or recorded as blocked or absent.
  A lease nobody finishes expires after 8 hours and the target goes back out.
- `check_work(lease_ids)` → `leases`, each with its `status` (`in_progress`, `completed` once your write made the target done, `released`, `expired`) and its `target` (`open`, `in_review`, `blocked`, `resolved`).
  It resolves first, so a write just made reads `completed`.
  Call it after each write to confirm the target counted; a target still `open` needs the write its `hint` names.
- `release_work(lease_ids)` hands targets back early and returns `released`.
- Up to 25 open leases per person; past that `claim_work` returns an error asking to finish or release some.

## Fetching pages: `gather(url)`

Signed in only.
Renders the page in a headless browser and returns its HTML.
Where the server has a Common Crawl copy of the page, it returns that first, headed with its crawl and capture date; `live: true` skips it and fetches now (use it for rosters and people).
Allowed: `.gov`, `.mil`, `.us`, `.edu` (many school districts and community college districts publish there), `.com`, `.org`, `.net`, plus granicus.com, legistar.com and escribemeetings.com.
A PDF returns its extracted text, headed with the URL and the file's sha256: cite that URL as `source_url` and give the sha256 in `notes`. A PDF with no text layer (a scan) returns an empty-PDF error; fall back as below.
A call gives up after 60 seconds.

When it fails, fall back as in SKILL.md Step 3 (a connected browser, then the user's paste) rather than retrying:
- **`Error: gather timed out`** or **`Error: gather empty render`** (a JavaScript-only site): the error says to ask the user to paste.
- **`Error: Domain not allowed`**: off the allowlist.
- **`gather refused: …`**: the site's robots.txt disallows the page, or the site answered HTTP 401, 403 or 429.
  Every refusal starts with `gather refused:` and ends by saying to read the page in the person's own browser and send it as `capture` on the write that cites it.
  The server won't ask for that page again, so don't retry it.
- **`gather_ex rate limit: …`**: our own fetcher's quota is full, not a refusal by the site: wait and retry as the message says.
- **An "Access Denied" page returned as content**: the site's firewall blocks the fetcher (cityofvacaville.gov did on 2026-10-26). It is not an error, so read what came back before using it.
- Fetch the specific page, not `sitemap.xml` or other large indexes.

## Writing

### `propose_change` — fix or fill one field on an existing entity

```
propose_change(entity_type: "agency", entity_id: 1234, field_name: "phone",
               new_value: "707-449-5200", source_url: "https://www.cityofvacaville.gov/police",
               notes: "Listed on the department contact page")
```

- `source_url` is required: the http(s) page where the value was read. A proposal without one is refused.
- Creates a **pending** change for human review, and returns its `change_id` and a URL.
- `entity_type`: jurisdiction, agency, body, service, position, person, page (a page takes `field_name` `url` or `kind`), social_account, place. Meetings are not proposable.
- `field_name` must be a real field; a wrong name fails and lists the valid ones.
  Agency URL is `website_url`; service URL is `online_url`.
- **Corroboration:** proposing a field's *current* value with a new `source_url` is recorded as an applied, corroborating claim (status `corroborated`, no review).
  Corroboration counts independent sources by host, so a second site confirming a value is a real contribution.
- `agency_type` values are checked; see [schema.md](../schema.md).

### `propose_changes` — many fields read on one page

```
propose_changes(source_url: "https://www.kenosha.org/government/common-council",
                changes: [{entity_type: "person", entity_id: 92921, field_name: "phone", new_value: "262-653-4000"},
                          {entity_type: "person", entity_id: 92921, field_name: "email", new_value: "district1@kenosha.org"}])
```

- Up to 50 items, each `{entity_type, entity_id, field_name, new_value, notes?}`, all citing the one `source_url` (and `source_key`, `capture`, `notes`).
- Each item is recorded exactly as `propose_change` records it: pending, or corroborated when it is already the value.
- The response lists every item by `index` with its `change_id` and `status`, or its `error`; a failed item never blocks the others, so fix and resend only the failures.

### `capture` — the page as the user's browser received it

When the server cannot fetch `source_url` and the page was read in the user's browser (or pasted), pass it as `capture` on `propose_change`, `propose_changes`, `create_entity` or `import_jurisdiction`:
`{html_base64 | text, sha256, captured_at, via: "browser" | "paste"}`, exactly one of `html_base64` or `text`, `sha256` of the decoded bytes in lowercase hex.
It is kept privately as evidence and shown to reviewers beside each claim; the same page sent again is stored once.
A bad shape or a mismatched `sha256` fails the call, and nothing is written.

### `create_entity` — one new entity

Always search first (`search_agencies`, `search_bodies`, `search_services`, `search_people`, `search_positions`).
Every field set on the new row is recorded as a claim citing `source_url`.
For admins and trusted contributors the new row is **live immediately**, with no review.
When the server limits live writes to trusted contributors, anyone else's new row is **suggested**: hidden from public pages, the API, MCP reads and exports until an admin reviews it.
The response then carries `review_status: "suggested"` and `review: {status: "pending", entity_type, entity_id, change_id, contributions_url, message}`; report it as suggested and pending review, never as live.
A suggested row's id still works as a parent (`agency_id`, `body_id`, `position_id`) in your next `create_entity` calls, though reads like `search_agencies` won't show it.
`source_url` is only cited — it never becomes a link. Live links are their own arguments: `website_url` (agency) and `online_url` (service).

| entity_type | Needs | Notes |
|---|---|---|
| agency | `jurisdiction_id` | `entity_subtype` = agency_type (function only, or omit). `website_url` = the agency's own page, not the list of departments you found it on; omit it if the agency has none. The government itself is the jurisdiction: never create a "City of …" agency for it. |
| body | `jurisdiction_id` | Omit `agency_id` for a council or board: it belongs to the jurisdiction (a school board's is its school district). `entity_subtype` = legislative_type (council, commission, board). `meeting_schedule` = the regular schedule as the page prints it ("First and third Tuesdays at 6:00 p.m."). `source_url` becomes the body's `source`. |
| service | `jurisdiction_id`, `agency_id` | `entity_subtype` = service_type and `actions` (an array), both from the lists in [services.md](services.md). `online_url` = the action link (portal, form), not the page describing it. `tags`: a core resident service carries its name (see [services.md](services.md)). `cost`, `eligibility`. |
| position | `jurisdiction_id`, `body_id` (or `agency_id`) | A position with the same label under the same body is returned, not duplicated. When a body has several seats with one label (a court's judgeships, a board's at-large members), send `seats: N` with `body_id`: the body ends up with N seats of that label (missing ones created, none removed, safe to repeat), and `position_ids` lists them all, oldest first. For a district seat, `electing_jurisdiction_id` = the district whose voters elect it (county_district, city_council_district, school_board_district, board_of_equalization_district, congressional_district, state_legislative_upper/lower): "Supervisor, District 4" on the Board of Supervisors gets Supervisorial District 4. The body stays with its own jurisdiction. On an existing position, `propose_change(field_name: "electing_jurisdiction_id")`. |
| person | `jurisdiction_id`; `position_id` to seat them | Use `first_name`/`last_name` exactly as published. With `position_id`, a tenure is created and **`source_url` is required** (the roster or bio page). `start_date` and `term_ends_on` only when the source publishes them. Re-creating a person who already holds the seat refreshes that tenure's source instead of adding a second one. |
| meeting | `jurisdiction_id`, `body_id`, `start_time` | `agenda_url`, `minutes_url`, `video_url`, `status` (scheduled, completed, cancelled, postponed; left out, a new meeting is stored as completed, so send `scheduled` for an upcoming one), `external_id` (written `platform:id`: `legistar:<client>:<EventId>`, `granicus:<site>:<clip_id>`, `escribe:<host>:<guid>`; always send one, since a meeting without it can't be updated and a re-send creates a duplicate), `timezone` (the IANA zone the body meets in, such as America/Chicago; always send it). The venue goes in `location_name` (City Hall), `location_address` (its street address) and `location_room` (Council Chamber), never in `description`; the admin feed tool `submit_meeting_pull` takes the same fields. A `start_time` with no UTC offset is local time in `timezone`, and is refused when `timezone` is missing, so send Legistar and CivicClerk times without the trailing `Z` and with `timezone`. An empty value never blanks one on file; to correct a venue, resend the meeting with the same `external_id` (`propose_change` doesn't cover meetings). |
| agenda_item | `jurisdiction_id`, `meeting_id` | |
| page | `jurisdiction_id`, `kind`, `url`, `source_url` | No `name`. A government website page by what it is for. `kind` today: meetings, agendas, minutes, budget, financial_report (ACFR, CAFR, audits), plan (adopted plans: the general or comprehensive plan, strategic plan, capital improvement plan), municipal_code, open_data (a portal people browse), data_json (the DCAT-US catalog at /data.json), api (a developer API programs call: its documentation or base URL, such as a Socrata, ArcGIS REST or Legistar web API), gis (a GIS portal, ArcGIS Hub or map viewer; a GIS REST endpoint can be both `api` and `gis`, as two rows), procurement (open bids, RFPs and awards: the purchasing page or a vendor portal), jobs (open positions: the HR jobs page or GovernmentJobs/NEOGOV), notices (public and legal notices: its own page or the newspaper-of-record notice portal), alerts (the emergency alerts signup, even on a vendor or regional host such as CodeRED, Everbridge, Nixle or a 911 authority; never a call path or a news email list), about, open, foia, privacy, accessibility, vulnerability_disclosure, no_fear_act, inspector_general, digital_strategy; the list grows, and an unknown kind is an error naming the valid ones. Add `agency_id` (a department's own FOIA or budget page) or `body_id` (a council's own minutes page), one of them and in that jurisdiction; without either, the jurisdiction owns it. `source_url` is the page you read, usually the page itself. A page on a vendor host (eScribe, Granicus, Legistar) takes `source_key: "vendor_platforms"`. One page serving two kinds is two calls; the same owner, kind and url returns `duplicate: true`, so re-runs are safe. `jurisdictions.budget_url` moved here as kind `budget`. |
| place | `jurisdiction_id`, `place_type`, `name`, `source_url` | `place_type`: park, library, school, community_center. A public school is a place whose `jurisdiction_id` is its school district, from the district's own schools page; it becomes an agency only when its own page lists staff, a phone number and services of its own. Optional `managing_agency_id`, `website_url`, `street_address`, `city`, `state`, `zip_code`, `phone`, `latitude`, `longitude`, `description`. The same name and type in the jurisdiction returns the existing place with `duplicate: true`. |

The place fields (`phone`, `street_address`, `city`, `state`, `zip_code`, `latitude`, `longitude`, `place_type`, `managing_agency_id`) are read only for a place; sent with any other `entity_type` they are refused with an error. A body's or agency's phone goes through `propose_change`.

**Confirmed takeovers are refused.** Once an admin confirms a domain was taken over, `propose_change`, `propose_changes`, `create_entity`, `import_jurisdiction` and `submit_sourcing_result` refuse a `website`, `website_url` or `url` on that host: `<host> is a confirmed takeover (observation N); find the government's current site`.
`propose_changes` refuses only that item; `import_jurisdiction` is all or nothing, so one refused website rolls back the call.
The check covers the host, so `www.`, `http://` or another path is refused too; an empty value is never refused, so clearing a website still works.
Find the government's current site (its parent government's page, a state directory, the successor district) and submit that; with none, an admin records `record_coverage_gap(reason: "takeover")` with the attempted URL.

`source_key` names the source's registry entry, default `municipal_official_sites` (a government's own site).
That default also covers a page on the host of an agency's recorded `website_url`, for writes on that agency, its services, bodies and seats: a state agency on a `.com` or `.org` site needs no key once its website is on file (a website with a path, such as a Facebook page, covers only pages under it). With no `website_url` on file yet, pass `source_key: "municipal_official_sites"`.
A county directory or a state municipal league directory is an accepted source when the government's own site doesn't publish the value; say so in `notes`, and ask an admin for its key (`list_data_sources`; leagues have their own, such as `iowa_league_cities`). When the government's own page has the value, cite that instead.

### `import_jurisdiction` — a whole city in one call

For an empty or thin jurisdiction: agencies, their bodies and services, and jurisdiction-level bodies, in one transaction.

```
import_jurisdiction(jurisdiction_id: 70118, dry_run: true, source_url: "<the departments page>",
  bodies: [{ref: "council", name: "Vacaville City Council", legislative_type: "council",
            url: "...", source: "<roster page>"}],
  agencies: [{ref: "pd", name: "Vacaville Police Department", agency_type: "police",
              website_url: "...", phone: "...",
              services: [{ref: "pd-report", name: "File a Police Report", service_type: "public_safety", actions: ["report"],
                          online_url: "<the form>"}]}])
```

- Always run `dry_run: true` first and show the user the result.
- Retry-safe: an item whose name already exists in its scope comes back `existing`, not duplicated.
  An existing agency's description, agency_type, website_url, phone, email and address are proposed as pending changes (or corroborate when unchanged); other existing rows are left as they are, so fix them with `propose_change`.
- The dry run reports `would_create`, `would_propose` and `would_corroborate`.
- All or nothing; unknown fields are rejected and every error is listed by path.
- Agency fields: name, description, agency_type, website_url, phone, email, address, bodies, services.
  Body: name, description, legislative_type, url, source, meeting_url, meeting_schedule, phone, email, address.
  A person's office phone and official email go on the person with `propose_change` (field_name `phone` or `email`).
- Feedback (`send_feedback`, signed in): message (exactly as the person approved it), sentiment (positive, neutral, negative), actor (human, agent), feature_areas, optional context and entity_type with entity_id. Stored with the account for the team, never published; returns `feedback_id`.
- Social accounts ride along: `social_accounts: [{ref, url, platform_id?, source_url?}]` on the call itself (a site-wide link, the government's), on an agency (its department page's) or on a body (its council or board page's); any other field fails the shape check.
  An account cites its own `source_url`, then its owner's, then the call's; with none, it fails.
  They follow `create_entity` `social_account`'s rules below.
  A new account's ref reads `status: "created"`, `review_status: "suggested"` and the `change_id` of its review claim; one the owner already has reads `existing`, with no second review.
  A refused account (a post, a share link, another host) fails the whole import, with an error by path (`bodies[0].social_accounts[1]`): drop or fix that item and resend, after a dry run.
  A person's or position's account stays on `create_entity`.
- Social account (`create_entity`, `entity_type: "social_account"`): url (X, Facebook, Instagram, YouTube, LinkedIn, or a Nextdoor agency page `nextdoor.com/agency-detail/<state>/<city>/<agency>/`; Nextdoor profiles, posts and invites are refused), source_url (required), jurisdiction_id, and at most one owner: person_id, position_id, body_id or agency_id; none means the government's own account.
  Details tools list confirmed accounts as `social_accounts: [{id, platform, handle, url, status}]`.
  Service: name, description, service_type, actions, tags, online_url, eligibility_requirements, cost, contact_info.
- Each created row gets one claim per field set, citing the item's own `source_url`, or the top-level `source_url` for items without one; `counts.claims` reports how many.
  Give an item its own `source_url` whenever its values came from a different page than the top-level one.
  Matched (`existing`) rows get no claims.
- Positions and people are not part of it: seat officials afterwards with `create_entity` or `reconcile_roster`.
- Created rows follow `create_entity`'s rule: live for admins and trusted contributors, otherwise suggested, with each created ref carrying `review_status: "suggested"` and its review `change_id`.

`import_directory` (with `platform`, e.g. `"civicplus"`) imports a site's staff directory; it is for admins and trusted contributors, so skip it in conversation.

### Meeting feeds: `register_meeting_source`

Admins and trusted contributors only; for anyone else it is not in the tool list, so propose the body's `meeting_url` with `propose_change` and an admin reviews it.
- `register_meeting_source(body_id, url, legistar_body_id?, panel?, meeting_type?, event_names?, dry_run?)` turns a body's meeting page into a feed the server pulls every 24 hours, so its meetings arrive on their own instead of by hand.
- Vendors, read from the URL: Legistar (`<client>.legistar.com`), Granicus (`<site>.granicus.com/ViewPublisher.php?view_id=N`, or any page of that view), eScribe (`<host>.escribemeetings.com`), CivicClerk (`<tenant>.portal.civicclerk.com`, with `?category_id=N` when the page has one) CivicPlus AgendaCenter (`<site>/AgendaCenter`, or a board's category page `/AgendaCenter/<Board-Name>-<N>`), PrimeGov (`<client>.primegov.com/public/portal`, `?committee=N` names the board), Hyland OnBase Agenda Online (`<site>/OnBaseAgendaOnline`, `mtids=` names the meeting type) and Chicago's eLMS (`chicityclerkelms.chicago.gov`, `?bodyId=` names the body).
- A CivicClerk category that mixes boards takes `event_names` (`["Board of Commissioners"]`): the feed keeps only events whose name contains one, so two boards can share a category. Prefer a `?category_id=` URL with `event_names` over a portal URL matched by name alone; on any other vendor it is an error.
- Los Angeles's LMS (`lms.lacity.gov`) is not a feed (its robots.txt disallows all agents), so its meetings stay hand-entered.
- Pass the most specific URL: a Legistar `DepartmentDetail.aspx?ID=` page, an AgendaCenter category page, a CivicClerk `?category_id=` link.
  A Granicus view, eScribe host, CivicClerk portal or AgendaCenter root serves every board, and is narrowed to the body's name unless `panel` (Granicus) or `meeting_type` (eScribe) names it; a wrong guess shows up later as a failed feed.
- Returns `action`: `created`, `exists` (this body already has that feed; nothing to do) or `would_create` (`dry_run`), with the `source`.
- Errors: a feed registered to another body; a Legistar name with no unique match, listing `BodyId Name` candidates (pick one and call again with `legistar_body_id`); an unknown vendor, naming the supported ones (then enter meetings with `create_entity` as before).
- Admin: `set_meeting_source_status(source_id, status: "paused" | "due", reason, source_url?)` pauses a broken or replaced feed (a replaced one with a reason naming its replacement) and resumes it with `due`.
- Feed workers (admin), not used in conversation: `claim_meeting_sources` and `claim_document_sources` lease due feeds for 2 hours, or take `source_ids` to claim named ones now; `submit_meeting_pull` and `submit_document_pull` still count for 24 hours after the lease ran out, from its last owner, while nobody else has claimed it. A refusal names the holder or the re-claim call.

### Rosters (admin): `reconcile_roster`, `end_tenure`, `link_district_seats`

`reconcile_roster(body_id, source_url, as_of, members: [{position_id, first_name, last_name, start_date?, term_ends_on?, leadership_role?}], vacant_position_ids?)` brings a body's seat holders in line with its published roster.
Pass `start_date` whenever the roster publishes it: the date the person began serving in that seat (for a re-elected member, the date they first joined, when the page gives it).
A confirm takes the roster's date over a recorded one with no source of its own, and cites the roster page; the plan says "start_date: recorded X has no source, roster says Y; took the roster's date".
A recorded date with its own source is kept, and the plan says "start_date: recorded X, roster says Y; kept the recorded date".
It defaults to `dry_run: true`: run it, show the user the plan per seat (confirm, fill, replace, vacate, unlisted), then run it with `dry_run: false`.
Seats missing from the roster are left alone, never ended implicitly.

`end_tenure(tenure_id, end_date, source_url)` records that someone left a seat; tenure ids come from `get_body_details`.

`link_district_seats(parent_geoid, parent_level?, body_id?, dry_run)` links a county board's or city council's "District N" seats, or a school board's "Area N", "Trustee Area N" or "Zone N" seats, to the district boundaries that elect them (the county's 5-digit or the city's 7-digit Census geoid, e.g. "0681554" for Vacaville; for a school board, the district's 7-digit NCES id with `parent_level: "school_district"`, e.g. "0640590" for Vacaville Unified, since a city's geoid has 7 digits too). Dry run by default; fill only; at-large seats are left alone; needs the districts imported.
When two bodies number their seats alike it lists them in `ambiguous_boards`: pass `body_id`.

`record_dataset_check(jurisdiction_id, dataset: "district_boundaries", status, method, url?, district_field?, notes?)` records whether a county, city or school district publishes the districts its board is elected from in a form we can import (a school board's trustee areas included).
`status`: `layer_published` (a queryable layer; needs `url` and `district_field`, the attribute holding the district number), `webmap_only`, `pdf_only`, `image_only`, `service_blocked` (403, sign-in or firewall; needs `url`), `not_found` (needs `notes` saying where you looked).
`method`: scripted, browser or by_hand.
A district reads `imported` once its areas are on file.

Not an admin: seat each person with `create_entity(entity_type: "person", position_id, source_url)`, and report departures in the session summary for an admin to record.

### Images: `submit_image`

Officials' photos and a city's seal, logo or flag go into a private review queue, never straight onto a page.
A seal is the government's official emblem; a logo is its branding.
Only submit an image you saw on a page you fetched with `gather` — never one from search results.
`submit_image` is held to 10 calls in each 10-second window per key, admins included; a full roster goes in at about one a second.

```
submit_image(person_id: 400, source_url: "<image file URL>",
  source_page_url: "<the page it appeared on>", discovered_at: "2026-10-23T18:04:05Z",
  alt_text: "<the img alt, verbatim>", caption: "<nearby caption, verbatim>")

submit_image(jurisdiction_id: 70118, kind: "seal" | "logo" | "flag", source_url, source_page_url, discovered_at)
```

`get_image(image_id)` shows its review status: `fetched` with `original_stored: true` means it is ready for review; `failed` with HTTP 403 means the host blocks our server, so resubmit with the bytes your browser received (`image_base64` + `image_sha256`).

**Admin: approve in the same session** with `approve_image(image_id, license, license_evidence, attribution?)`.
Look at the image first (one face, the right person).
The license follows from where the photo was published:

| Where | `license` | `attribution` |
|---|---|---|
| A CA or FL city or county site | `public-domain-ca-gov` / `public-domain-fl-gov` | optional |
| Any other state's city or county site, the official's headshot | `government-published-headshot` (not a public-domain claim) | required: the government, e.g. "City of Austin" |
| A school district's own roster headshot of its trustee | `public-domain` | none; record any credit seen as `photographer_credit` |
| A college site | `unknown` (stays hidden) | |

A photographer credit doesn't hold an image: approve it with `photographer_credit` set to a clean credit line ("Lea Rhea Photography, LLC").
Left out, it defaults to the file's embedded credit (`get_image` `embedded_credit`); pass `""` when that names no photographer (a title, a placeholder, or the government itself).
Hold an image only when the file or the site states reuse terms ("do not use without consent").
A wrong credit on an approved image: `update_image_credit(image_id, photographer_credit)`, or `""` to clear it.

`license_evidence` names the page and the rule, e.g. "Official headshot on https://www.austintexas.gov/council; no photographer credited".
Non-admins leave candidates for an admin and list them in the session summary.

### Closing the loop

- `submit_sourcing_result(task_id, status: "success" | "partial" | "failed", data, evidence, failure_reason?)` closes a task from `get_pending_tasks`.
  Each `data` key is read as a field on the task's entity and proposed as a change (`{"phone": "707-449-5200"}`), so only put fields of that entity there.
  All fields are validated first: an unknown field fails the call, writes nothing, and lists the valid ones.
  A value the entity already has is recorded as a corroboration, as with `propose_change`.
  When you already submitted the values with `propose_change` or `create_entity`, pass `data: {}` so nothing is proposed twice.
  `evidence` is required for `success` and `partial`: `{"source_url": "<the page the values came from>"}`, optionally with `source_key`.
  `failed` needs a `failure_reason` ("no published roster", "site blocks the fetcher").
- `get_change_status(change_ids: [...])` → pending, approved, published or rejected for each; `not_found` for an unknown id.
- `record_coverage_gap(jurisdiction_id, reason, evidence_url, detail)` (admin) marks a jurisdiction as blocked so `get_next_uncovered` skips it.
  Reasons: cloudflare_challenge, no_website, dead_host, parked_domain, takeover, blocked_403, no_department_links, temporarily_unavailable, no_government, other.
- `record_field_absence(entity_type, entity_id, field_name, evidence_url, method, checked_on?, notes?, source_key?)` (admin) records that the government's own page publishes no value for a blank field, after reading it; a blocked or dead site is a coverage gap instead, and a value you couldn't find is not an absence.
  Fields: agency `phone`, `email`, `website_url`, `description`; body `meeting_url`, `phone`, `email`, `current_members`; position `current_holder`, `electing_jurisdiction_id`; jurisdiction `website`, `governing_body`, `social_accounts`, `services` (the site lists no service at all), `<service>_service` for a core resident service it doesn't offer (`inmate_lookup_service`; the list is in [services.md](services.md)), and `<kind>_page` for budget, financial_report, plan, meetings, agendas, open_data, api, gis, procurement, jobs, notices and alerts (`financial_report_page`: a county with no ACFR).
  For an `unsourced_value` target, any column it names, on jurisdiction, agency, body, service, position, person, page or place (a person's `political_affiliation` included).
  `method`: scripted, gather, browser or by_hand.
  It counts as a known miss for 6 months from `checked_on`, and `claim_work` stops handing the target out; recording again replaces the check, and a value written later supersedes it.

### Cleanup (admin)

- `merge_entities(entity_type, keep_id, merge_id, reason)` — person, position, agency, body.
  Prefer it over deleting when the duplicate has data: it moves tenures, positions, bodies and services to the kept row.
- `delete_entity(entity_type, entity_id, reason)` — agency, body, service, position, person, tenure or page; also deletes dependents such as tenures. A deleted page keeps the documents found on it.
  Use it on your own just-created mistake (an agency created on the wrong jurisdiction from a transposed id) as soon as you see it.

Not an admin: list duplicates in the session summary for an admin, and report a mistake you just created (its type, id and what went wrong) straight away rather than leaving it.
