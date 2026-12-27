# Oyen Homes for AI assistants

List homes for sale or rent on [Oyen Homes](https://oyenhomes.com) and answer buyers from your AI assistant, or look for a home: search, save, set an alert, and contact the seller. You sign in to your own free account and choose what the assistant may do. Drafts stay private until you ask for one to be submitted.

- [`oyen-homes`](oyen-homes/README.md) is the plugin: the server address and three short guides for the assistant.
- Server address for any assistant that accepts a remote MCP server: `https://mcp.oyenhomes.com/mcp`
- Steps, limits and help: [oyenhomes.com/assistants](https://oyenhomes.com/assistants)

## Install in Claude Code

```text
/plugin marketplace add oyenhomes/oyen-homes-plugin
/plugin install oyen-homes@oyen-homes-marketplace
```

Then type `/mcp`, choose `oyen-homes` and sign in.

Gemini CLI: `gemini extensions install https://github.com/oyenhomes/oyen-homes-plugin`

This repository holds only the connection files. It contains no scripts and collects nothing.
