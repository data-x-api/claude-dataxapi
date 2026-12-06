# Security policy

Please report security problems privately to **support@dataxapi.com** with "Security" in the subject, not in a public issue. Include what you found, how to reproduce it, and which part it affects: this plugin's files, the remote MCP server at `https://api.dataxapi.com/mcp` or its OAuth sign-in, or the DataXAPI API.

We reply within three working days, tell you whether we can reproduce it, and say when a fix is out.

## What the plugin does and does not do

- It runs no local code: it registers a remote MCP server by its address and adds skills written in Markdown.
- It stores no API key. Sign-in is OAuth; Claude keeps the token.
- The MCP tools only read public data and the signed-in account's own balance and usage. Nothing posts, deletes or changes anything on any platform.
