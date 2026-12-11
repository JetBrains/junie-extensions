# revyl

Cloud iOS and Android devices, cloud browsers and Atlas app maps via [Revyl](https://revyl.com)'s hosted MCP server.

## Features
- Start a cloud iOS simulator, Android emulator or browser session, take screenshots and act on the screen.
- Run Revyl end-to-end tests and read device logs and network requests.
- Search Atlas, Revyl's map of an app's screens and flows.

## Authentication
The server at `https://backend.revyl.ai/api/v1/mcp` uses OAuth 2.1 with dynamic client registration. After installing, run `/mcp authorize Revyl` (or select the server in `/mcp` and choose Authorize) and sign in in the browser.

To use an API key instead, add a header to the server entry: `"headers": { "Authorization": "Bearer <REVYL_API_KEY>" }`.

Docs: https://docs.revyl.com/agents/mcp. Support: support@revyl.ai.
