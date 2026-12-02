# Installing the Neotask MCP server

Neotask's MCP server is hosted. There is nothing to download, build or run, and no API key.

1. Add this server to the MCP settings file:

   ```json
   {
     "mcpServers": {
       "neotask": {
         "type": "streamableHttp",
         "url": "https://neotask.ai/mcp",
         "disabled": false,
         "autoApprove": []
       }
     }
   }
   ```

2. The server answers its first request with `401` and OAuth protected-resource metadata (`https://neotask.ai/.well-known/oauth-protected-resource/mcp`). The client then signs in with OAuth 2.1 against Neotask's authorization server at `https://neotask.ai`, registering itself with a Client ID Metadata Document or dynamic client registration and using PKCE. Ask the user to finish the sign-in in their browser: they sign in to Neotask, choose the account and whether the connection may only view or also make changes.

3. Check the connection with the read-only tool `neotask_capabilities`, which reports the account and what this connection may do.

The user needs a Neotask account (sign up at https://neotask.ai). The tool catalog is at https://neotask.ai/docs/mcp.md.
