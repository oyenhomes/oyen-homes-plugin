# Installing Oyen Homes (for AI agents)

Oyen Homes is a hosted remote MCP server. Nothing has to be downloaded, built or run, and there is no key to paste.

1. Add this server to the app's MCP settings. Some apps name the type `http` or `streamable-http`, or need only `url`.

```json
{
  "mcpServers": {
    "oyen-homes": {
      "type": "http",
      "url": "https://mcp.oyenhomes.com/mcp"
    }
  }
}
```

2. The app opens the Oyen Homes sign-in page. The person signs in there and chooses the permissions. A password never belongs in chat.
3. Check it: `get_account_status` returns the connected account and its permissions, and changes nothing.
