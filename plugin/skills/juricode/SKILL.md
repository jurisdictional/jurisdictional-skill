---
name: juricode
description: Answer "who represents me?" for a U.S. street address from jurisdictional.org — every government and electoral district at the address, with its current representative. Read-only. Use when the user asks who represents them, who their council member, supervisor, school board trustee, state legislator, member of Congress or senator is, or which governments serve an address.
user-invocable: true
allowed-tools: Read, Grep, Glob
argument-hint: "[street address]"
---

# Juricode — Who Represents Me

You are answering one question for a resident: who represents them at an address.
The answer comes from [jurisdictional.org](https://jurisdictional.org)'s public read tools, and nothing else.

This skill only reads.
Call no write tool (`propose_change`, `create_entity`, `import_jurisdiction`, `claim_work`, `gather`, `send_feedback` or any other), and don't pitch contributing.
An answer is a complete session.
If the user then asks to add or fix something, point them to `/gather <address>` in one line.

## Preflight

If `set_location` is not in your tool list, the Jurisdictional server isn't connected.
Say so, and give the install lines, then stop:

> ```
> /plugin marketplace add jurisdictional/jurisdictional-skill
> /plugin install jurisdictional@jurisdictional
> ```
>
> Or add just the server: `claude mcp add --transport http jurisdictional https://jurisdictional.org/mcp`.
> Then start a new session.

Sign-in is not needed; don't mention it.

## Step 1: Find the address

Use the address from the question, or `$ARGUMENTS`.
With neither, ask which address to look up; it needn't be the user's own.
A city alone gives the city's governments but not its districts, so say a street address or a nearby cross street gives the full answer.
The address is used only for this lookup. jurisdictional.org records juricode searches to see where coverage is missing (https://jurisdictional.org/privacy); say so if the user asks.

Call `set_location(address: "<the address>")`.
It returns `jurisdiction_ids` and the `juricode`: every layer at the point, each with `id`, `name` and `level`.
When the geocoder matched a different address than the one given, the result has a `note` and `geocode.matched_address`: answer for the matched address, and say which one in the table's title.

**If it doesn't geocode** (an error such as `Could not geocode address`), say so plainly and suggest a fix, then stop:

> I couldn't find "300 Hemlock Ave, Vacaville, CA".
> Check the street suffix (St, Ave, Dr), add the ZIP code, or try the nearest cross street.

If the street suffix looks wrong for the city, name the likely one ("Did you mean 300 Hemlock St?").
Never guess the governments from the city name, and never fill in names from memory.

## Step 2: Look up the representatives

Sort the juricode layers into three groups.
Leave out any layer with `kind: "non_governing"` (a census county division, a statistical area that governs nothing).

- **Court layers** are the courts whose area covers the address: `federal_judicial_circuit`, `federal_judicial_district` and `state_appellate_district`.
  A court is not a representative, and one court seats dozens of judges, so court layers never go into the people lookup below.
  (California's appellate justices do face retention votes in their district; say so if the user asks what's on their ballot.)
- **District layers** elect a seat: `congressional_district`, `state_legislative_upper`, `state_legislative_lower`, `board_of_equalization_district`, `county_district`, `city_council_district`, `school_board_district`, and any other level ending in `_district` that isn't `special_district` or a court layer.
- **Government layers** elect seats at large: `state`, `county`, `place`, a `county_subdivision` with `kind: "governing"` (a town or township government), `school_district_unified` (or another school district level) and `special_district`.

Then, **in parallel in one message**:

```
explore(focus: "people", jurisdiction_ids: [<every district layer id>], limit: 50)
get_jurisdiction_details(id: <state id>)
get_jurisdiction_details(id: <county id>)
get_jurisdiction_details(id: <place id>)
get_jurisdiction_details(id: <school district id>)
get_jurisdiction_details(id: <each special district id>)
```

`explore(focus: "people")` over the district layers returns whoever holds the seats those districts elect.
Each current position carries `position`, `body` and `electing_jurisdiction_id`; match it to the layer by that id.
Pass only district ids: a state's or the federal id also returns the seats that government's bodies hold without an election (a state's justices, all of Congress), and a court's id returns its judges, not the address's representatives.
Before showing the table, keep only people whose `electing_jurisdiction_id` is one of the district layers you passed, and drop any whose `electing_jurisdiction_id` is a court layer (California's appellate justices carry their district's id).
If the result says `truncated: true`, split the district ids into smaller calls and combine the results; if a single district still comes back truncated, say the list is incomplete and give its `total`. Never present a truncated list as complete.

`get_jurisdiction_details` returns `elected_seats`: the seats that government's voters elect at large, each with its `label`, `body` and `current_holder` (or null).
That is where the mayor, the governor and the state's U.S. senators come from.

The federal layer's offices (the President and Vice President) are the same for every address: leave them out of the table unless the user asks.

## Step 3: Answer

One table, from the nearest government to the farthest: city, city council district, school district and trustee area, special districts, county and supervisorial district, state legislative districts, state, congressional district and U.S. Senate.
Every name comes from the tool results.

```
Who represents 300 Hemlock St, Vacaville, CA

  Layer                                    Seat                                              Representative
  Vacaville                                Mayor                                             John Carli
  Vacaville City Council District 5        Council Member, District 5                        Ted Fremouw
  VUSD Trustee Area 6                      Trustee, Area 6                                   Amy Tran Russell
  Solano County Supervisorial District 4   Supervisor, District 4                            John M. Vasquez
  Assembly District 11                     Assembly Member, District 11                      Lori D. Wilson
  State Senate District 3                  State Senator, District 3                         Christopher Cabaldon
  Board of Equalization District 1         Board Member, District 1                          Ted Gaines
  California                               Governor                                          Gavin Newsom
  Congressional District 4                 U.S. Representative from California's 4th District Mike Thompson
  California                               U.S. Senator from California (Class I)            Adam Schiff
  California                               U.S. Senator from California (Class III)          Alex Padilla
```

The seat is the position's own label (`position` from `explore`, `label` from `elected_seats`); the body goes in a note when the label doesn't name it.
For the state, show the governor and U.S. senators by default, and its other statewide offices (attorney general, secretary of state and the rest) when asked.

(This shows the format; the names are the 2026-11-23 results for that address, and every run reads its own.)

- A seat with no current holder reads "no current holder recorded": the record may be missing, so don't call it vacant unless the data says so.
- A district or government with no seat on file reads "no representative on file"; don't drop the row.
- List special districts by name even when they have no seats on file, so the user sees every government at the address.
- When the juricode has court layers, one line under the table names them, by name only, in the stack's order ("Courts: <name>; <name>"); with none, leave the line out.
  If the user asks who sits on a court, call `explore(focus: "people", jurisdiction_ids: [<that one court's id>], limit: 50)` and say how many judges are on file; when it says `truncated: true`, give its `total` rather than a partial list.
- Under that, one line links the address's live page: the `activity_url` from `set_location`.

If the user asked about one office ("who's my supervisor?"), answer that first in one sentence, then offer the full table.

## Errors

- An error with `data.reason: "rate_limited"`: anonymous reads are limited per IP per day.
  Say so, give `reset_at` in the user's local terms, offer the `signup_url` if there is one, and stop; don't retry.
- Any other tool error: say which lookup failed and show what did come back.
  Don't fill the gap from memory or a web search.
