# Installing the Blacksmith MCP server

Blacksmith's MCP server is hosted. There is nothing to clone, build or run, and no API key to collect: the user signs in with GitHub in the browser.

## Requirements

- The user's GitHub account belongs to an organization that has the [Blacksmith GitHub App](https://github.com/apps/blacksmith-sh) installed.
- A browser on the same machine for the OAuth sign-in.

## Steps

1. Open the MCP settings file (`cline_mcp_settings.json`). In the Cline extension: MCP Servers icon, **Configure** tab, **Configure MCP Servers**. In the Cline CLI: `~/.cline/data/settings/cline_mcp_settings.json`.
2. Add this entry under `mcpServers`, keeping any servers already there. `"type": "streamableHttp"` is required; without it Cline uses the legacy SSE transport instead of Streamable HTTP.

   ```json
   {
     "mcpServers": {
       "blacksmith": {
         "type": "streamableHttp",
         "url": "https://mcp.blacksmith.sh/mcp",
         "disabled": false,
         "autoApprove": []
       }
     }
   }
   ```

3. Save the file. Cline connects, gets a 401 and starts OAuth. If no browser opens, use **Authorize OAuth** for `blacksmith` in the MCP Servers panel, or in the Cline CLI's MCP menu.
4. In the browser, sign in with GitHub, pick the organization, and choose **Read only** or **Read and write**. Read and write is needed to run Proof, start [code]smith sessions or delete caches.
5. Verify: call the `whoami` tool. It returns the organization and the repositories this connection can read.

## If OAuth is not possible

Without a browser, use a Blacksmith CLI token instead. The user runs `blacksmith auth login` (or `blacksmith org-token create` as an org admin) and pastes the token into the config themselves. Do not ask them to paste it into the chat.

```json
{
  "mcpServers": {
    "blacksmith": {
      "type": "streamableHttp",
      "url": "https://mcp.blacksmith.sh/mcp",
      "headers": { "Authorization": "Bearer <token>" }
    }
  }
}
```

Docs and troubleshooting: https://docs.blacksmith.sh/blacksmith-mcp/overview
