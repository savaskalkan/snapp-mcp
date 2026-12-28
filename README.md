<p align="center"><img src="assets/icon.png" width="96" alt="Snapp"></p>

# Snapp MCP server

Build real mobile apps (iPhone and Android), websites and games from your AI assistant. Describe what you want in the chat, and [Snapp](https://snappai.co) builds it in your own account. Change it in your own words, then publish it to the App Store and Google Play from Snapp in one tap.

This is a hosted (remote) MCP server. There is nothing to install or run.

```
https://snappai.co/mcp
```

Streamable HTTP, sign-in with OAuth 2.1 (PKCE). Any Snapp account works, also a free one.

## Connect it

**Claude (web, desktop, mobile).** Add it from the directory: [claude.ai/directory/connectors/snapp](https://claude.ai/directory/connectors/snapp). Or open Settings, Connectors, Add custom connector, and paste the address above.

**Claude Code**

```bash
claude mcp add --transport http snapp https://snappai.co/mcp
```

Then run `/mcp` and sign in.

**Cursor.** Add this to `~/.cursor/mcp.json` (or Settings, MCP, Add new server), then sign in when Cursor asks:

```json
{
  "mcpServers": {
    "snapp": { "url": "https://snappai.co/mcp" }
  }
}
```

**ChatGPT.** Settings, Connectors, add a custom connector (developer mode) with the address above.

**Muse.** Ask in the chat: "Create a custom connector for https://snappai.co/mcp".

**Any other MCP client** that supports remote servers with OAuth:

```json
{
  "mcpServers": {
    "snapp": { "type": "http", "url": "https://snappai.co/mcp" }
  }
}
```

On the sign-in page you choose what the assistant may do: build and change apps, or only look.

## Things to ask

- Use Snapp to build a booking app for my hair salon, with services, free times and a list of my bookings.
- Make a one-page website for my bakery with Snapp, with opening hours and a map.
- Turn my website into a mobile app with Snapp.
- Show me my Snapp apps. Is my salon app ready?
- In my salon app, add a page with photos of our work.
- Give me the share link of my bakery website.
- Put my salon app back to the version before the last change.

Building takes a few minutes and goes on if you close the chat. Ask for the status, then open the link to see your app. To try a mobile app on your phone, open it in the Snapp app ([App Store and Google Play](https://snappai.co)).

## Publish to the stores in one tap

When the app is ready, open it in Snapp and press Publish. Snapp prepares the release and sends it to the App Store and Google Play for you: no Xcode, no Android Studio, no build setup. Publishing needs a paid Snapp plan. The assistant can follow the release with `get_store_status`; pressing Publish stays with you in Snapp.

## Tools

| Tool | Access | What it does |
|---|---|---|
| `get_profile` | read | Name and email of the connected account |
| `list_apps` | read | Your apps and the credits you have left |
| `get_app_status` | read | Whether an app is being built, is ready, or needs an answer from you, with the link to open it |
| `create_app` | write | Builds a new mobile app, website or game, also a mobile app from your own website |
| `change_app` | write | Changes one of your apps, answers a question from Snapp or approves a plan |
| `share_app` | write | Turns the share link of an app on or off |
| `list_versions` | read | The last versions of an app: what changed and when |
| `restore_version` | write | Puts an app back to one of those versions |
| `get_store_status` | read | Where your app stands in the App Store and Google Play |

Scopes: `apps:read` and `apps:write`.

## What it cannot do

It cannot delete your apps, buy anything, or see your keys, code or database. Sending an app to the stores is one tap for you in Snapp; the assistant cannot press it for you. With "Only let it look" it cannot build or change anything either.

## Good to know

- Builds and changes use the same credits as in Snapp. The connector sells nothing.
- One app is worked on at a time: wait until a change is done before you ask for the next.
- An assistant can start up to 20 builds or changes in an hour.
- Pictures: give the picture's web address in the chat, or add it in Snapp's own chat.

## Privacy and disconnecting

Snapp gets only what the assistant sends for your request, not the rest of your chat. The assistant gets your name, email, app names, their status and your credits. Read the [privacy policy](https://snappai.co/privacy).

To disconnect, open [Account](https://snappai.co/account) in Snapp and press Disconnect, or remove Snapp in your assistant. Access ends at once.

## Listings

- Official MCP Registry: `io.github.savaskalkan/snapp`
- [Glama](https://glama.ai/mcp/connectors/io.github.savaskalkan/snapp)
- [Claude connector directory](https://claude.ai/directory/connectors/snapp)

## Help

- Guide: [snappai.co/connect](https://snappai.co/connect)
- Problems and ideas: open an issue here, or write to snappaico@gmail.com

The server itself runs inside Snapp and is not open source. This repository holds its documentation, its registry file and a small plugin (`.cursor-plugin/plugin.json`, `mcp.json` and one skill) that adds the server to editors that load plugins, under the MIT license.

Snapp is made by Sincapp Mobi LTD.
