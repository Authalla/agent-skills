---
name: authalla-protect-mcp
description: Protect your own MCP server with Authalla, so users sign in and approve Claude, ChatGPT and other AI agents before they can call its tools. Use when adding sign-in or OAuth to an MCP server, or registering an MCP server as an Authalla resource server.
metadata:
  author: authalla
  version: "1.1.0"
allowed-tools: Bash, AskUserQuestion, Read, Glob, Grep, Edit, Write
---

# Protect an MCP server with Authalla

This skill involves two MCP servers. **The user's MCP server** is the one you protect. **The Authalla MCP server** gives you the tools to configure Authalla.

The user hosts their own MCP server. Authalla is its **authorization server**. Authalla signs users in, shows them a consent screen, and issues access tokens. The user's server only verifies those tokens, locally, against the tenant's public keys. It runs no OAuth flows of its own.

The full guide is at https://docs.authalla.com/docs/build-an-mcp-server. If this file and the guide disagree, follow the guide.

## Steps

### 1. Connect the Authalla MCP server

Look for the Authalla MCP tools, such as `get_me`, `list_tenants` and `create_resource_server`. The Claude Code plugin adds a prefix to their names, as in `mcp__plugin_authalla_authalla__get_me`. If you have the tools, go to step 2.

**If you aren't Claude Code**, don't run the `claude` command. Send the user to https://docs.authalla.com/docs/mcp-server to add the server to their agent, then stop. On claude.ai or in Cowork, the user connects it from the plugin's **Connectors** tab.

**If you are Claude Code**, run `claude mcp list` and look for a server with the URL `https://api.authalla.com/mcp`. Only the user can sign in to it. What to do depends on its status:

- **Needs authentication.** The server is usually `plugin:authalla:authalla`, from the Authalla plugin. Tell the user to run `/mcp`, pick that server and choose **Authenticate**, then sign in to Authalla in the browser and approve the access. Ask them to tell you when they've signed in, and end your turn. The tools then appear in this session, without a restart.
- **Any other status**, such as failed, disabled, or connected but without tools in this session. Tell the user to run `/mcp`, pick the server and choose **Reconnect** or **Enable**. If the server was added after this session started, they need to start a new session instead.
- **Not listed.** The user needs an Authalla account, which they can create at https://authalla.com. Then add the server:

  ```bash
  claude mcp add --transport http authalla https://api.authalla.com/mcp
  ```

  This session can't see a server added after it started. Tell the user to start a new Claude Code session in this project, run `/mcp`, pick `authalla`, choose **Authenticate**, then sign in and approve the access. Then stop.

**Done when** `get_me` returns the user and their account.

### 2. Read the user's MCP server

Find these in the user's code:

- **The language and MCP SDK.** The SDK is `@modelcontextprotocol/sdk` for TypeScript and `mcp` for Python. Also find where the HTTP transport handles requests.
- **The identifier.** This is the server's public URL including the MCP path, such as `https://mcp.acme.com/mcp`. If the server isn't deployed yet, ask the user what the URL will be. An `http` URL works only on `localhost` or `127.0.0.1`.
- **Every tool.** Mark each one as **read** if it only looks at data, or **write** if it changes data or acts on the user's behalf.

**Done when** you have the identifier and every tool is marked read or write.

### 3. Agree the scopes with the user

Propose these to the user:

- **A scope prefix.** It is short and lowercase, such as `crm`. It can't be changed later.
- **One scope per kind of access**, such as `read` and `write`. With the prefix, tokens carry them as `crm:read` and `crm:write`.
- **A description for each scope.** End users see it on the consent screen, so write it for them, such as "Read your contacts and deals".

Then ask who gets each scope:

- **All users.** Every current and future user of the tenant has the scope. This is the usual choice for `read`.
- **Chosen users.** Only users an administrator grants the scope to have it. If an agent requests a scope the user doesn't have, Authalla leaves it out of the token without an error.

**Done when** the user has confirmed the prefix, the scopes, their descriptions and who gets each one.

### 4. Configure Authalla

1. Call `list_tenants` and pick the tenant whose users will sign in. If there are several, ask the user. Pass its ID as `tenant_id` on every later call that takes one. Note the tenant's **issuer** URL, which replaces `ISSUER` everywhere below.
2. Call `create_resource_server` with the identifier, the prefix and a name users will recognize. The consent screen shows the name, as in "Claude wants access to <name>".
3. Call `add_resource_server_scope` for each scope. Set `grant_to_all_users` for the scopes that all users get.
4. Check whether the tenant allows **Client ID Metadata Documents**, which AI agents use to connect. They are off on new tenants, and the `create_resource_server` result says so if they are. In that case, explain to the user that turning them on lets any agent start a sign-in on this tenant, and that users still have to sign in and approve the agent on the consent screen. Then ask whether to turn them on:
   - If they agree, set `allow_client_id_metadata_documents` with `update_tenant`.
   - If they decline, tell them that Claude and ChatGPT can't connect until it's on. Finish step 5, then stop.

**Done when** `get_resource_server` lists every agreed scope, and the tenant allows Client ID Metadata Documents or the user declined.

### 5. Add token verification to the user's server

Follow the file for the server's language:

- TypeScript (`@modelcontextprotocol/sdk`): [typescript.md](typescript.md)
- Python (`mcp`): [python.md](python.md)
- Any other language: implement the [token checks](#token-checks) with a JWT library, and serve the metadata as the guide describes.

You add three things:

- **A metadata route.** It serves the protected resource metadata document that `get_resource_server` returned, with the same values.
- **A token verifier.** It makes the [token checks](#token-checks).
- **A bearer check on the MCP endpoint.** Every request must have the read scope, so put that scope in the **required scopes**. Check each write scope inside the tools that need it.

**Done when** every write tool checks its scope, and the metadata route returns the same JSON as `get_resource_server`.

### 6. Test the server

Start the server, then check that:

1. `curl -i -X POST <identifier>` without a token returns `401` with `WWW-Authenticate: Bearer ... resource_metadata="<metadata URL>"`.
2. `curl <metadata URL>` returns the metadata document.
3. `claude mcp get <name>` shows the server, after you add it with `claude mcp add --transport http <name> <identifier>`.

**Done when** all three pass. The user signs in in step 7.

### 7. Hand over to the user

This session can't see the server you just added, so the user signs in from a new one. Tell them to:

1. Start a new Claude Code session in this project, run `/mcp`, pick `<name>` and choose **Authenticate**.
2. Sign in to the tenant in the browser and approve the consent screen. It lists the scopes from step 3.
3. Ask the agent to use a read tool, then a write tool. If the sign-in or a tool call fails, they should give the agent the error. The agent should then use [Troubleshooting](#troubleshooting).

Also tell them:

- **How to revoke access.** They revoke it for each user under **Users → (user) → Connected apps**. A token that was already issued stays valid until it expires, 15 minutes by default, because the server checks tokens locally.
- **What a custom domain changes.** If the tenant gets a custom domain later, its issuer changes. They must then update `ISSUER` and the metadata together.

**Done when** you have told the user all of this.

## Reference

### Token checks

Access tokens are RS256 JWTs (RFC 9068). Check all of these:

| Check | Expect |
| --- | --- |
| Signature | RS256, with a key from `{ISSUER}/.well-known/jwks.json` |
| `typ` header | `at+jwt`, so that an ID token is refused |
| `iss` | `ISSUER`, exactly |
| `aud` | The identifier, exactly |
| `exp` | In the future |
| `scope` | Space-separated, and contains what the request or tool needs |

`sub` is the user's ID. `client_id` identifies the agent, for example by Claude Code's metadata URL.

### Troubleshooting

- **Sign-in fails with `invalid_target`.** The `resource` the agent sent isn't a registered identifier. The identifier must match the URL the agent was given character for character, including the path and any trailing slash.
- **`/mcp` doesn't offer Authenticate for the server, or shows it as failed.** Either the server doesn't answer `401` with `resource_metadata`, or it doesn't serve the metadata at the path RFC 9728 expects. That path is `/.well-known/oauth-protected-resource` followed by the identifier's path.
- **The consent screen lists no scopes, or calls return `403 insufficient_scope`.** The user doesn't have the scope. Grant it to the user, or turn on Grant to all users. The agent gets a newly granted scope at its next sign-in, not at a token refresh, so the user must choose **Re-authenticate** in `/mcp`.
- **The agent can't connect at all.** Check that the tenant allows Client ID Metadata Documents (step 4). Claude, Claude Code and ChatGPT use them. An agent that supports only Dynamic Client Registration can't connect, because Authalla doesn't offer it.
- **A bad token returns `500` instead of `401` (TypeScript).** The verifier must throw `InvalidTokenError`. Any other error becomes a `500`.
