# Signing in to contribute

Reading needs no account.
Researching pages (`gather`) and every write need sign-in, which is the server's own OAuth at jurisdictional.org in every host.
Nothing secret enters the conversation.

## A host with a connector or app settings page

Ask the user to connect, or sign in to, Jurisdictional there (the server is `https://jurisdictional.org/mcp`), and approve on jurisdictional.org in the browser.
Then the write tools appear in the tool list.

## Grok Build

`grok mcp add --transport http jurisdictional https://jurisdictional.org/mcp`, then in a session `/mcps`, select the server and press `i` to authenticate.

## Claude Code

1. Ask them to open a separate terminal window (not a `!` command here, which has no terminal for the sign-in) and run:

   ```
   claude mcp login plugin:jurisdictional:jurisdictional
   ```

   If they added the server by hand rather than through the plugin, the name is `jurisdictional`.
2. They approve on jurisdictional.org in the browser (sign in with GitHub if asked).
3. They start a new Claude Code session; reconnecting from `/mcp` in this one keeps the anonymous tool list.
   In the new session, `propose_change` appears in the tool list.

`/mcp` doesn't offer Authenticate here: the server answers anonymously, so Claude Code never sees the 401 that would prompt it.

Claude Code keeps the sign-in and refreshes it.
