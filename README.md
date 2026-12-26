<img src="logo.png" alt="Node4" width="96" height="96">

# Node4 MCP connector

Ask your AI assistant about your Node4 account.

The Node4 connector links Claude, Cursor, ChatGPT, VS Code or any MCP client to your account. Test your proxies on a site, find out why one fails, and ask about your connection limit, bandwidth, plan and invoices in plain language. You sign in with Node4, so there is no API key to copy.

**Connector URL:** `https://node4.io/mcp`

Full documentation: https://node4.io/docs/mcp

This repository holds the connector's client configuration and listing files. The connector itself is a hosted service run by Node4 at the URL above, so there is nothing to download, build or run: setting it up means adding that URL to your MCP client as a remote server and signing in, as shown below. Step-by-step setup for coding agents such as Cline is in [llms-install.md](llms-install.md).

## What the connector does

The connector is a remote MCP server at https://node4.io/mcp. MCP (Model Context Protocol) is the open standard AI assistants use to reach outside tools. Once it is connected, your assistant reads your Node4 account directly, so you ask a question instead of copying figures out of the dashboard.

Answers come from your live account: open connections against your limit, bandwidth by day, connection strings with country, city and session targeting ready to paste, renewal dates and invoices. It can also send real test requests through your proxies, to a site you name, and find out why something stopped working. Every request runs through the same checks as the Node4 API, so the assistant sees exactly what your account allows.

Read access is the default. Changes, such as adding an allowed IP or creating a proxy login, happen only when you allow them while connecting.

## Before you start

- A Node4 account with a verified email address. Free accounts can connect. [Create a free account](https://node4.io/sign-up).
- An MCP client that supports remote servers with sign-in.

## Connect in three steps

Every client follows the same pattern: add the connector URL, sign in with your Node4 account, and approve on the Node4 page that opens.

### Claude (claude.ai)

1. In Claude, open Customize, then Connectors. Click + Add, then Add custom connector.
2. Name it Node4 and enter `https://node4.io/mcp` as the server URL. Click Continue, choose Sign in now under Authentication, and click Add.
3. Sign in to Node4 in the window that opens and click Approve. In a chat, click + and open Connectors to switch Node4 on.

Custom connectors work on every Claude plan; a Free plan holds one. On Team and Enterprise, an Owner adds the connector first and members then connect their own Node4 accounts.

### ChatGPT

1. In ChatGPT on the web, open Plugins, select the + button, then Add custom MCP server.
2. Name it Node4, enter `https://node4.io/mcp` in the URL field under Connection and choose OAuth for authentication. Tick I understand and want to continue, then select Create as a plugin.
3. Sign in to Node4 when ChatGPT asks and click Approve. ChatGPT then lists the Node4 tools it found.

Custom MCP servers are available on ChatGPT Business and Enterprise/Edu workspaces, on the web.

### Cursor

1. Open `~/.cursor/mcp.json` to use Node4 in every project, or `.cursor/mcp.json` inside one project.
2. Add the Node4 entry below under `mcpServers` and save the file. No client ID or secret is needed: Cursor registers itself with Node4.
3. When Cursor connects, sign in to Node4 in the browser and click Approve. The Node4 tools are then available in chat.

```json
{
  "mcpServers": {
    "node4": {
      "url": "https://node4.io/mcp"
    }
  }
}
```

### VS Code (GitHub Copilot)

1. Open the Command Palette and run MCP: Add Server.
2. Choose HTTP, enter `https://node4.io/mcp` as the server URL and give the server a name, such as Node4.
3. When VS Code asks you to sign in, sign in to Node4 in the browser and click Approve. Copilot can then use the Node4 tools in chat.

### Claude Code

1. Run the command below in your terminal. Add `--scope user` to make Node4 available in every project.
2. Start Claude Code, run `/mcp`, select the Node4 server you just added and choose to authenticate.
3. Sign in to Node4 in the browser tab that opens and click Approve. Claude Code stores the token and refreshes it on its own.

```bash
claude mcp add --transport http node4 https://node4.io/mcp
```

### Gemini CLI

1. Run the command below in your terminal. Leave out `--scope user` to add Node4 to the current project only.
2. Start Gemini CLI and run `/mcp auth node4`.
3. Sign in to Node4 in the browser tab that opens and click Approve.

```bash
gemini mcp add --transport http --scope user node4 https://node4.io/mcp
```

Or install this repository as a Gemini CLI extension:

```bash
gemini extensions install https://github.com/Node4-io/node4-mcp
```

### Cline

1. In the Cline panel, click the MCP Servers icon and open the Remote Servers tab.
2. Enter Node4 as the Server Name and `https://node4.io/mcp` as the Server URL, choose Streamable HTTP, and click Add Server.
3. When Cline asks you to sign in, sign in to Node4 in the browser and click Approve.

### Any other client

Any other client that supports remote MCP servers with OAuth sign-in connects the same way: give it `https://node4.io/mcp` and sign in to Node4 when it asks.

## Questions to ask

Ask in your own words. A few that work well:

- Test my proxies on example.com and tell me which ones get through.
- My proxies return error 407. What is wrong?
- Am I hitting my connection limit this week?
- How much bandwidth did I use in the last 30 days, and where will I end the month?
- Give me a Python requests snippet for a residential proxy in Chicago with a sticky session.
- Which of my proxies failed their last health check?
- When does my plan renew, and what will it cost?
- Show my latest invoice and give me the PDF.
- Is my plan the right size for how I actually use it?
- Add 203.0.113.7 to my allowed IPs.
- Open a support ticket about slow speeds in Spain and include my recent usage.

The last two are changes, so they work only when you allowed changes while connecting.

## What it can see and change

When you connect, Node4 shows a page that names the app, the account it will connect to and the address it returns to. Nothing is shared until you click Approve.

**Always, with read access**

- Your proxies, logins and connection details
- Your bandwidth and connection usage
- Your plans, renewal dates, invoices and orders
- Your profile, notifications and support tickets
- Test requests through your own proxies, when you ask for a test (they use a little of your bandwidth)

**Only if you tick Also allow it to make changes**

That box starts unticked. Ticked, the app can also:

- Add and remove allowed IPs
- Create, edit and delete logins, including turning a login off and changing its monthly bandwidth cap (either can stop its traffic), and changing its name or its advisory connection guideline
- Replace and refresh IPs
- Open and reply to your support tickets

**Preview, then confirm.** Replacing or refreshing IPs, and adding an address to your allow list, take two steps. The app first shows exactly what would change (and, for IPs, how many refreshes you have left this month), and only that change can then go ahead, within 10 minutes. When an app adds an address to your allow list, we email you.

**No purchases, ever.** The connector can never buy anything, cancel or pause a plan, top up, change a payment method or edit webhooks, at any permission level.

**Passwords on request only.** Proxy passwords stay out of answers unless you ask for them.

The full list of tools and ready-made prompts is at https://node4.io/docs/mcp.

## Disconnect an app

1. Sign in at node4.io and open Account Settings.
2. Go to the API & Webhooks tab and find Connected apps. Each app shows when it connected, when it was last used, what it can do and its recent actions.
3. Click Revoke beside the app, or Revoke all. The app loses access right away.

Changing or resetting your Node4 password, or signing out of all sessions, also disconnects every app. To give an app access again, connect it again from the app.

## Links

- Documentation: https://node4.io/docs/mcp
- Support: https://node4.io/support
- Privacy policy: https://node4.io/privacy
- Terms of service: https://node4.io/terms

## License

The files in this repository are released under the [MIT License](LICENSE). The license covers this documentation and configuration only; the Node4 service is provided under the [Node4 Terms of Service](https://node4.io/terms).
