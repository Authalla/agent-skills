---
name: authalla
description: Add Authalla sign-in to an app. Analyzes the codebase, creates the OAuth2 app, themes the sign-in page to match the app's own colors, logo and light/dark modes, and implements an OAuth 2.1 / OIDC integration. Also sets up a custom domain, sender address and social login. Use when adding Authalla login to an app.
metadata:
  author: authalla
  version: "2.1.0"
---

# Authalla

Authalla is a hosted OAuth2/OIDC provider. A **tenant** is one issuer with its own users, sign-in page and apps. Its address is `https://{tenant-id}.authalla.com` or a custom domain. An **app** is an OAuth2 client of a tenant, and the app's ID is the `client_id`.

Configure Authalla through the Authalla MCP tools, then write the integration in the user's code. To protect the user's own MCP server with Authalla, use the `authalla-protect-mcp` skill instead.

The tools' schemas describe every parameter. This file gives the order of the steps and what the schemas don't tell you. If no tool covers something, send the user to the dashboard at https://app.authalla.com.

## What this skill may do

- It changes Authalla only through the Authalla MCP tools, in the account the user signed in to.
- It changes the user's code only after they confirm the approach, and asks before it adds dependencies.
- It keeps secrets out of code, chat and committed files (step 4).
- It runs commands only through the agent's normal permission prompts. It grants itself no tools.

## Steps

Get sign-in working first, with a sign-in page that matches the app (steps 1 to 7). Then offer the optional setup in step 8. Do a part of step 8 earlier only if the user asked for it.

### 1. Connect the Authalla MCP server

Look for the Authalla MCP tools, such as `get_me`, `list_tenants` and `create_app`. The Claude Code plugin adds a prefix to their names, as in `mcp__plugin_authalla_authalla__get_me`. If you have the tools, go to step 2.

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

### 2. Pick the tenant

`get_me` lists the account's tenants. Every account starts with one. If the user named a tenant, use it without asking again. Otherwise ask which tenant to use, or whether to create a new one, for example one per environment.

Pass the chosen tenant's ID as `tenant_id` on every later call that takes one. The server remembers no selection between calls.

To create a tenant, call `create_tenant`:

- **Tenant ID.** The ID is permanent and is part of the sign-in address, `https://{id}.authalla.com`. Ask whether the user wants to choose it. If they do, pass an adjective and two nouns as `id`, such as `brave-otter-lantern`. If you omit `id`, Authalla picks a random one.
- **Defaults.** A new tenant allows sign-ups unless you set `allow_registration` to false. Its users sign in with email and passkeys.

Then compare `get_tenant` with what the user wants, and correct it with `update_tenant`:

- **Registration.** Users can sign up themselves, or someone must create them first with `create_user`.
- **Product name.** Users see this name in sign-in emails, such as `Acme`. If it isn't set, they see the tenant's name. Step 5 sets it from the app.
- **Authentication methods.** The methods are `magic_link` and `passkeys`. `magic_link` sends one email with a one-time code and a link. `auth_methods` replaces the whole list. With an empty list, users can sign in only through a connection, which is social login or enterprise SSO. Social login is not a method. It works while the tenant has an enabled connection (step 8).

If users are moving from another provider, create them with `create_user`. To keep their old user IDs, provision them through SCIM instead. Apps receive SCIM's `externalId` as the `external_id` claim if the app allows and requests the `external_id` scope. See https://docs.authalla.com/docs/scim.

**Done when** you have the tenant's ID, and its registration, product name and methods are what the user asked for.

### 3. Agree the approach

Read [integration.md](integration.md) and do its sections 1 and 2: read the codebase, then propose an approach. As part of reading the codebase, do section 1 of [branding.md](branding.md), so that the proposal includes the theme. The library you choose decides the redirect URI, so settle it before you create the app.

**Done when** the user has confirmed the approach, and you know:

- the library
- the application type, from the table in step 4
- the redirect URI and logout URI, exactly as the library sends them
- the local URL and port the app runs on
- the theme for the sign-in page, or that the user wants to skip it

### 4. Create the app

Choose the type by what you agreed in step 3:

| Application | `application_type` | Client |
| --- | --- | --- |
| Server-rendered web app, or SPA with its own backend handling login | `web` | confidential (has a secret) |
| Browser-only SPA | `spa` | public (PKCE, no secret) |
| Mobile or desktop app | `native` | public (PKCE, no secret) |
| Machine-to-machine service, no users | `backend` | `client_credentials` only |

Start with an app for local development. Name it for that, such as `Acme (development)`, and give it the localhost URIs the app runs on. Production gets its own app later, with its own URIs and secret.

Call `create_app` with the name, tenant, type, `redirect_uris` and `allowed_logout_uris`:

- **Redirect URIs** must match exactly, except for the port of an `http` loopback URI (`localhost`, `127.0.0.1` or `[::1]`). For example, `http://localhost/callback` also covers `http://localhost:3000/callback`.
- **Logout URIs** must match exactly, including the port. Register the local one exactly as the app sends it, such as `http://localhost:3000/`.
- **Scopes** default to `openid profile email`. To get refresh tokens, the app requests `offline_access` at sign-in, which needs no setting here. Add any other scope to the app's `scopes`. Authalla drops scopes the app isn't allowed, without an error.
- **`require_consent`** shows users a consent screen before the app gets access. Set it for a third-party app, for example.

**Client secret.** For a confidential app, the result contains the client secret, which is **shown only once**. Don't repeat it in chat, and never write it to code, an env example file or a committed file.

- **Development app.** Write the secret to the local env file the app reads, such as `.env.local`. First run `git check-ignore <file>`. If git doesn't ignore the file, add it to `.gitignore` before you write the secret.
- **Production app.** Give the user the variable name, and ask them to put the secret in their hosting's secret settings themselves.

If the secret is lost, `add_app_secret` issues another.

**Allowed origins.** A `spa` calls Authalla from the browser, so the tenant must allow its origin, such as `http://localhost:3000`. Call `list_allowed_origins`:

- **The list has origins, but not this one.** Add it with `add_allowed_origin`.
- **The list is empty.** Leave it empty. The tenant then normally allows the origins of its apps' redirect URIs. This check compares the port, so register the redirect URI with the port the app runs on. If you add an origin, the tenant allows only the origins on the list, and its other browser apps stop working until theirs are added.

A list that someone emptied in the dashboard allows no origin, and `list_allowed_origins` can't tell you that this happened. If the browser reports a CORS error in step 7, add this app's origin and the origins of the tenant's other browser apps.

**Done when** all of these are true:

- `get_app` shows the redirect URIs, logout URIs and scopes the app will use.
- For a confidential app, the secret is in a git-ignored local env file (development), or the user has saved it (production).
- For a `spa`, `list_allowed_origins` shows the origin of this app. If the list is empty, the app's redirect URI has the same scheme, host and port as the app.

### 5. Match the sign-in page to the app

Do section 2 of [branding.md](branding.md) with the theme the user confirmed. Do it before the user signs in for the first time, so that the first sign-in page they see looks like their app.

**Done when** `get_theme` returns the confirmed theme, or the user chose to skip it.

### 6. Write the integration

Do sections 3 to 5 of [integration.md](integration.md): read the discovery document, write the code and audit it.

**Done when** the security audit in integration.md passes.

### 7. Prove that sign-in works

1. Start the app and request a protected page or the sign-in route. Check that the redirect goes to the issuer's authorization endpoint with the app's `client_id` and `redirect_uri`, `code_challenge_method=S256`, `state` and `nonce`.
2. Ask the user to sign in through the app in their browser, then sign out. End your turn and wait for the result. The dashboard's onboarding page, https://app.authalla.com/onboarding, shows each step as it happens and why one failed.
3. If something fails, find the cause before you change code. Authalla's error page names the problem, and `get_app` shows the registered URIs. The usual cause is a redirect URI that differs from the one the app sends. Tell the user what you're changing, then correct it with `update_app`. It replaces the whole list, so pass the existing URIs too.

**Done when** the user has signed in through the app, sees their own account in it, and has signed out. If they can't test now, say in the summary that sign-in is untested.

### 8. Offer the optional setup

Ask which of these the user wants: a custom domain, a sender address or social login. Skip the rest.

#### Custom domain

A custom domain, such as `auth.example.com`, serves the sign-in pages and OAuth2 endpoints. It also becomes the **issuer**, so the `iss` claim and discovery URL change to it. A tenant can have one custom domain. Use a subdomain, because the apex of a domain usually can't have a CNAME record.

Before you create the domain, tell the user what the switch does to an app that already has users:

- Passkeys work only on the host where they were created, so passkeys created on `{tenant-id}.authalla.com` stop working.
- Sessions don't carry over, so everyone has to sign in again.

For these reasons, they should add the domain before real users sign up.

1. Call `create_custom_domain` with the domain and tenant. It returns a CNAME record.
2. Show the user the record and ask which DNS provider they use. Any proxy or CDN setting on the record must be off, because Authalla issues the certificate itself. In Cloudflare, that setting is "DNS only", with a grey cloud.
3. When the user has added the record, call `verify_custom_domain`, then read `status` with `get_custom_domain`:
   - `active`: the domain works.
   - `pending`: the DNS change isn't visible yet. This takes minutes, sometimes hours. Offer to check again.
   - `error`: the record is wrong or proxied.

When the status is `active`, change the issuer in the app's config to `https://{custom domain}`, then repeat step 7. Until then, leave the app on its current issuer.

Reference: https://docs.authalla.com/docs/tenant-custom-domains

**Done when** the status is `active` and sign-in works with the new issuer, or the user chose to finish it later.

#### Sender address

Sign-in emails come from `noreply@authalla-mail.com` until the tenant has its own **sender address**, such as `hi@example.com`. Sender addresses belong to the account, so several tenants can use the same one. The display name in the emails is the tenant's product name (step 2).

1. Call `add_sender_address` with the address. It returns DNS records for the domain: a `_authalla` TXT record that proves ownership, and the SPF, DKIM and DMARC records that authenticate its mail.
2. Show the user the records exactly as returned. Explain that the names are relative to the domain, so `_authalla` on `example.com` is `_authalla.example.com`.
3. When the user has added the records, call `verify_sender_address`. It returns `verified` or `pending`, and a `Found` state for each record. If any are missing, ask the user to check those records, then verify again.
4. When the status is `verified`, call `set_tenant_sender_address` with the tenant and address.

Reference: https://docs.authalla.com/docs/custom-email

**Done when** the tenant sends from the address, or the user chose to finish verification later.

#### Social login

The providers are `google`, `github`, `microsoft`, `facebook`, `linkedin`, `x` and `discord`. A tenant can have one connection per provider. For each provider the user picks:

1. Call `get_social_login_redirect_uri` and give the user the URL. They register it in the provider's developer console as the OAuth redirect or callback URL, and get a client ID and secret.
2. Ask whether they want to share the client secret in chat.
3. Call `create_social_login` with `provider_type` and `client_id`, and the secret if they shared it. Without the secret, the social login is created disabled. The response then has a dashboard link where the user pastes the secret and enables it.

Enterprise SSO connects a company's own OIDC or SAML identity provider, chosen by email domain. It is set up only in the dashboard.

Reference for both: https://docs.authalla.com/docs/sso-connections

**Done when** `list_social_logins` shows each chosen provider with status `active`, or the user chose to finish it in the dashboard.

### 9. Summarize

Tell the user:

- The tenant's name and ID, the issuer URL, and the discovery URL (`{issuer}/.well-known/openid-configuration`).
- What you configured, such as the theme and which files its values came from, the custom domain and its status, the sender address and its status, and the social logins.
- The app's name, `client_id`, type, redirect URIs and logout URIs.
- The files you created or changed, and the environment variables to set.
- Anything still pending, such as DNS records or a social login secret to paste, and where to finish it.
- That production needs its own Authalla app, with its production URIs and its own secret.
