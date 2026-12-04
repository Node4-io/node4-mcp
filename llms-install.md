# Installing the Node4 MCP connector in Cline

Node4 is a hosted remote MCP server. There is nothing to download, build or run, and no API key: the user signs in with their Node4 account through OAuth.

## Configuration

Add this entry under `mcpServers` in Cline's MCP settings file, `cline_mcp_settings.json`. Keep any servers already there.

Where that file is:

- Cline 4 and later: `~/.cline/data/settings/cline_mcp_settings.json` (on Windows `%USERPROFILE%\.cline\data\settings\cline_mcp_settings.json`). This is the file Cline 4 reads; an entry written anywhere else does not appear in the MCP Servers panel.
- Cline 3: `cline_mcp_settings.json` under the extension's global storage, `saoudrizwan.claude-dev/settings/`, inside the VS Code user data folder.

If you cannot tell which version is running, check whether `~/.cline/data/settings/` exists; if it does, use that file. After saving, the server appears in the Cline panel under MCP Servers, Installed.

```json
{
  "mcpServers": {
    "node4": {
      "type": "streamableHttp",
      "url": "https://node4.io/mcp"
    }
  }
}
```

Or, in the Cline panel, open MCP Servers, then Remote Servers: Server Name `Node4`, Server URL `https://node4.io/mcp`, Transport Type Streamable HTTP, then Add Server.

## Sign in

On first use Cline opens a browser to sign in to Node4. The user signs in and clicks Approve on the Node4 page. Access is read-only unless the user ticks "Also allow it to make changes" on that page.

## Requirements

- A Node4 account with a verified email address. Free accounts can connect: https://node4.io/sign-up
- No environment variables, client ID or secret are needed.

## Check it works

Ask: "Which Node4 account am I connected to?" The `whoami` tool answers with the account's email address and whether the connection can read only or also make changes.

Documentation: https://node4.io/docs/mcp
