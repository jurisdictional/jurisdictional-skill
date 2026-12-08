# jurisdictional-skill

A [Claude Code plugin](https://code.claude.com/docs/en/plugins) that connects you to the governments that serve your address, and helps you add what's missing to [jurisdictional.org](https://jurisdictional.org).

Tell it where you live.
It shows you every layer of government — federal to local — the agencies, the councils and the people on them, the services you can use, and what nobody has recorded yet.
Then, if you want, it helps you fill the gaps from the government's own website, with a source link on every fact.

## Install

In Claude Code:

```
/plugin marketplace add jurisdictional/jurisdictional-skill
/plugin install jurisdictional@jurisdictional
```

Start a new session, then:

```
/gather 300 Hemlock St, Vacaville, CA
```

Just want to know who represents you?
Ask it plainly ("who represents me at 300 Hemlock St, Vacaville, CA?"): the read-only `juricode` skill answers with every government and district at the address and its current representative, with no `/gather` and no sign-in.

Already contributing?
`/gather next CA` skips the address and picks the most useful place in California to work on next.

The plugin connects Claude to the Jurisdictional MCP server at `https://jurisdictional.org/mcp`.
To use the server without the skill: `claude mcp add --transport http jurisdictional https://jurisdictional.org/mcp`.

### Other assistants

The same server works from Grok: as a custom connector on grok.com, with `grok mcp add --transport http jurisdictional https://jurisdictional.org/mcp` in Grok Build, or as a remote MCP tool in the xAI API.
xAI's docs say Grok Build also reads Claude Code marketplaces, plugins and skills.
Per-assistant steps, with sign-in, are at [jurisdictional.org/skill](https://jurisdictional.org/skill).

Privacy: [jurisdictional.org/privacy](https://jurisdictional.org/privacy).
Support: [jurisdictional.org/support](https://jurisdictional.org/support).

## Usage

The skill starts by showing you what's there, not by asking what to contribute.
Exploring is a complete experience — you don't have to add anything.

If you do want to help, it reads the official website, shows you each proposed fact next to its source, and submits only what you approve.

## How it works

```mermaid
flowchart TD
    subgraph explore["Explore (no sign-in)"]
        e1["set_location\naddress → juricode"]
        e2["explore + get_coverage\nwhat exists, what's missing"]
    end

    subgraph contribute["Contribute (signed in)"]
        g1["gather\nfetch the official page"]
        g2["Review\nevery value beside its source"]
        g3["Submit\ncreate_entity · import_jurisdiction\npropose_change"]
        g4["Verify\nre-query · get_change_status\nget_coverage again"]
    end

    user["You: an address,\nlocal knowledge"] --> e1
    e1 --> e2
    e2 -->|"you want to help"| g1
    gov["The government's\nown website"] --> g1
    g1 --> g2 --> g3 --> g4
    g4 --> site["jurisdictional.org"]
```

## Signing in

**Exploring works without an account.**
Researching pages and contributing need you to sign in, which happens in your browser:

1. In a terminal window of its own, run:

   ```
   claude mcp login plugin:jurisdictional:jurisdictional
   ```

   (If you added the server by hand with `claude mcp add`, the name is `jurisdictional`.)
2. Approve on jurisdictional.org (sign in with GitHub if asked).
3. Start a new Claude Code session.
   Its `/mcp` tool list for `jurisdictional` now includes `propose_change`.

Claude Code stores and refreshes the sign-in for you.

### Other MCP clients

This plugin signs in only through the browser.
Other MCP clients connect to `https://jurisdictional.org/mcp` and sign in the same way.

## What the plugin sends

The plugin ships no code: it is two skills (`gather`, which you run, and the read-only `juricode`, which Claude uses on its own for "who represents me?") and the address of Jurisdictional's MCP server, `https://jurisdictional.org/mcp`.
Everything it sends goes to that server, run by Civic Studio, and nowhere else.

- **The address or place you ask about**, to find the governments that serve it.
  jurisdictional.org records each such search (the address, where it was found and its jurisdictions) to see where coverage is missing; it's tied to your account only when you're signed in, and you can delete your searches in your account settings ([privacy](https://jurisdictional.org/privacy)).
- **Pages to read**: `gather` asks the server to fetch a public government page and returns it to Claude.
  A public government page you open in your browser or paste is sent along with a contribution as evidence of what you saw, and kept privately.
  Never a page behind a sign-in, and never your cookies, form entries or account details.
- **Your contributions**, only the values you approve at the review step, each with its source link.
  They are recorded with your account and published under the [ODbL 1.0](https://jurisdictional.org/license), each record under the DbCL 1.0.
- **Feedback**, only when you approve the exact text, stored with your account for the team and never published.

What the server records and how long it keeps it: [jurisdictional.org/privacy](https://jurisdictional.org/privacy).

## How it treats government websites

Government websites are public infrastructure, and the plugin reads them lightly.

- Pages are read one at a time, when a person's session needs them, never by crawling a whole site.
- Every request names itself, `JurisdictionalBot/1.0 (+https://jurisdictional.org/crawling)`, and follows the site's robots.txt, `Crawl-delay` included.
- An archived Common Crawl copy is read first where one exists, and a page fetched in the last day is reused, so the government's server isn't asked again.
- Requests to any one site are paced at no more than 12 fetches a minute, and a headless browser runs only to render a page that loaded but needs JavaScript.
- Only public pages are read: nothing behind a sign-in, and at most 5 MB a page.
- A page the site's robots.txt disallows, or one that answers HTTP 401 (sign-in required), is not asked for again and not read another way: `gather` says `gather refused:`. A 429 is left for later.
- Many government sites answer a cloud server with HTTP 403 or a block page but open for a reader's browser. Then `gather` says `gather blocked:`, and the page is read in your browser, or pasted by you, and goes along with your contribution as evidence.
- Every value cites the government page it came from, so anyone can check it against the source.
- Documents are linked at the government's own copy, never re-hosted, and photos show only after review under a stated license.
- A government that wants a page left alone, or a value corrected, can write to support@jurisdictional.org.

Terms of use: [jurisdictional.org/terms](https://jurisdictional.org/terms).

## What you can contribute

| Contribution | How it lands |
|------|-------------|
| Departments a city is missing, or a whole city's agencies, bodies and services at once | New entities, reviewed before they show (live right away for trusted contributors) |
| Services — what residents can pay, apply for, report or reserve, with the link to do it | New entities, reviewed before they show (live right away for trusted contributors) |
| Councils, boards and their seats, and who holds each seat | New entities and tenures, reviewed before they show (live right away for trusted contributors) |
| Meetings, with agenda, minutes and video links | New entities, reviewed before they show (live right away for trusted contributors) |
| Phone, email, website and other fixes to existing records | Proposed changes, reviewed by a person |
| A second source confirming a value already there | Corroboration, recorded right away |
| Official headshots, city logos and flags | Image candidates, reviewed before they're shown |

A new record from anyone but a trusted contributor or an admin is suggested: it is hidden until a person reviews it, and the session reports it as pending review, never as live.

Every value needs a source: a page from the government's own site (or, when it doesn't publish the value, its county's or state municipal league's directory), or your own local knowledge, attributed as yours.
Search snippets and the model's memory are never sources.

## Data format

Contributions go to jurisdictional.org through the MCP tools.
If you also want local files, the skill can write one JSON file per entity, in the format of the [jurisdictional/data](https://github.com/jurisdictional/data) repo:

```json
{
  "_meta": {
    "source": "https://www.cityofvacaville.gov/government/police-department",
    "retrieved_at": "2026-10-23",
    "contributor": "your-github-username"
  },
  "name": "Vacaville Police Department",
  "agency_type": "police",
  "jurisdiction": "vacaville-ca",
  "url": "https://www.cityofvacaville.gov/government/police-department",
  "phone": "707-449-5200"
}
```

See [schema.md](skills/gather/schema.md) for field definitions and [examples/austin-tx/](skills/gather/examples/austin-tx/) for a complete sample.

## Contributing

The best way to contribute is to run `/gather` for your city.

Changes to the skill itself are welcome.
The flow is in [SKILL.md](skills/gather/SKILL.md), and what each MCP tool does is in [references/tools.md](skills/gather/references/tools.md).
Before opening a pull request, run `claude plugin validate --strict plugin` from the repository root and the scenarios in [TESTING.md](https://github.com/jurisdictional/jurisdictional-skill/blob/main/TESTING.md).

## License

MIT — see [LICENSE.txt](LICENSE.txt).
