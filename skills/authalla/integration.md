# Implement the Authalla integration

Sections 1 and 2 come before you create the app in Authalla (SKILL.md step 4). Sections 3 to 5 come after it (step 6).

Read the user's codebase before you write any integration code. Use a maintained OAuth2/OIDC library for the stack, and configure it with the tenant's issuer.

## Security policy

Every integration this skill writes follows OAuth 2.1.

- **Authorization Code with PKCE (S256).** Use it for every client type. Authalla requires PKCE for public apps and accepts it from confidential ones, so send it from both. Never use the implicit, password or `client_credentials` grants for user sign-in.
- **`state` and `nonce`.** Send `state` on every authorization request and check it on the callback. Authalla rejects requests without it. Also send a `nonce`, and check it in the ID token.
- **Exact redirect URIs.** Register them on the app exactly as the code uses them. Redirect URIs that aren't on localhost use HTTPS.
- **Tokens in requests.** Send tokens in the `Authorization` header or a POST body, never in a URL.
- **Client secrets.** Keep them on the server. Confidential apps authenticate at the token endpoint with `client_secret_post` or `client_secret_basic`. Authalla refuses a request that uses both. The library's default is fine.
- **Refresh token rotation.** Each refresh returns a new refresh token and invalidates the old one. If an old one is used again, Authalla revokes every token in that family. Store the new token after every refresh, and run refreshes one at a time so that two requests don't use the same token.

### Token storage

- **Server-side apps.** The browser gets a session cookie that is `HttpOnly`, `Secure` and `SameSite=Lax`. Browser code can never read `access_token` or `refresh_token`. Keep tokens in the server-side session store. If the app has no such store, it may keep them in a cookie encrypted with a server-only key, as Auth.js's default JWT session does ([frameworks.md](frameworks.md)). If the app never calls an API with the access token, don't keep any tokens.
- **Browser-only SPAs.** Keep tokens in memory. After a reload, the app has to redirect to Authalla again. To keep users signed in across reloads, move token handling to a backend (the backend-for-frontend pattern). Don't store tokens in the browser.
- **Mobile and native apps.** Use the platform's secure storage: Keychain, Keystore or the OS credential manager.

### Existing code that breaks the policy

Tell the user about any of these, and replace them with the secure equivalent:

- Tokens in `localStorage`, `sessionStorage` or URLs
- The implicit flow
- Missing PKCE or `state`
- Secrets in browser code
- Wildcard redirect URIs

## 1. Read the codebase

Find out:

- **Stack.** Read the framework config files, package manifests (`package.json`, `go.mod`, `pyproject.toml`), monorepo layout and deployment files (`Dockerfile`).
- **Existing auth.** Look for auth libraries such as Auth.js, passport, oidc-client-ts, Auth0, Clerk, Supabase, Firebase, Lucia and iron-session. Also look for auth config files, OAuth/OIDC code (`code_verifier`, `/.well-known/openid-configuration`), JWT handling, session handling, and auth middleware and guards.
- **Architecture.** Find the routing pattern, protected routes, app entry point, layout and API routes. Check how environment variables are loaded and named (`.env.example`).
- **Integration points.** Find where the app checks sign-in, where it sends signed-out users, how it stores session and user data, and which user fields it reads, such as name, email, avatar and roles.

**Done when** you can name the stack, the existing auth (or none), the session mechanism, every protected route, and each place that reads the user.

## 2. Propose the approach

Choose the approach by what the app already has:

- **No auth.** Add it with the stack's standard library: config, callback route, sign-in and sign-out handlers, route protection and an env template.
- **A library that takes custom OIDC providers**, such as Auth.js, passport or authlib. Add Authalla as a provider and keep the existing structure. If Authalla replaces another provider, remove all of that provider's code and config.
- **An SDK tied to one vendor**, such as Auth0, Clerk, Supabase Auth or Firebase Auth. This is a migration, not a new provider. List the files that change. Migrate the auth config first, then the middleware, then the UI.
- **Custom auth code.** If it follows the security policy, integrate with it. If it doesn't, recommend replacing it and say why.

Present the approach in this format:

```
## Codebase analysis
**Stack:** Next.js 15 (App Router), TypeScript
**Existing auth:** none
**Sessions:** none
**Protected routes:** /dashboard/*, /settings
**Approach:** Auth.js v5 with Authalla as an OIDC provider; middleware protects /dashboard and /settings
**Sign-in page:** matches your app, light and dark (follows the system setting)
- Brand #0F766E, dark #2DD4BF (`--primary` in app/globals.css)
- Page #FAFAF9, dark #0C0A09; card #FFFFFF, dark #1C1917
- Rounded corners, Inter, logo from public/logo.svg

Shall I proceed?
```

Wait for the user's answer before you go on.

**Done when** the user has confirmed the approach.

## 3. Read the discovery document

```bash
curl -s https://{tenant-id}.authalla.com/.well-known/openid-configuration
```

If the tenant has a custom domain with status `active`, use that domain instead.

Check that `code_challenge_methods_supported` includes `S256` and `response_types_supported` includes `code`. Configure the library with the issuer, and let it read the endpoints from this document. Don't copy the endpoints by hand.

**Done when** the document loads and its `issuer` is the URL you'll configure. If it doesn't load or the issuer differs, stop and tell the user.

## 4. Write the code

Follow the project's conventions for naming, style, imports and folder structure. Read [frameworks.md](frameworks.md) for the stack's library and configuration.

Every integration has these parts:

- **Auth configuration.** It has the issuer, client ID, redirect URI and the scopes `openid profile email`. Add `offline_access` if the app needs refresh tokens. Add the client secret for confidential apps only.
- **Callback route.** It does this in order:
  1. Checks `state`.
  2. Exchanges the code, with the `code_verifier`.
  3. Validates the ID token: the signature against `jwks_uri`, `iss`, `exp`, `nonce`, and that `aud` contains the client ID.
  4. Creates the session.
  5. Redirects to the `returnTo` that the app stored before sign-in. Never take `returnTo` from the callback's query.
- **Sign-out.** It destroys the local session first, then redirects to the `end_session_endpoint` with `client_id` and `post_logout_redirect_uri`. Without `client_id`, Authalla shows its sign-in page instead of redirecting back. `post_logout_redirect_uri` must match one of the app's `allowed_logout_uris` exactly. If you omit it, Authalla uses the first one.
- **Route protection.** Use the app's existing pattern, such as middleware, guards or server checks. List the public routes, and require sign-in for every other route.
- **Environment variables.** Add them to the env example file with placeholders, named by the project's convention. If the library reads its own names, keep those. For example, Auth.js reads `AUTH_AUTHALLA_ISSUER`, `AUTH_AUTHALLA_ID` and `AUTH_AUTHALLA_SECRET` for a provider with the id `authalla`. Otherwise use:

  ```bash
  AUTHALLA_ISSUER=https://{tenant-id}.authalla.com
  AUTHALLA_CLIENT_ID=
  AUTHALLA_CLIENT_SECRET=   # confidential apps only
  ```

- **User mapping.** Map these claims to the app's user model, and tell the user about any field the app expects that Authalla doesn't provide:

  | Claim | Scope | Notes |
  | --- | --- | --- |
  | `sub` | `openid` | The stable user ID |
  | `email` | `email` | |
  | `email_verified` | `email` | Left out when false, so treat a missing claim as false |
  | `name` | `profile` | Only when it is set |
  | `picture` | `profile` | Only from a social login |

**Done when** every part above exists in the code.

## 5. Audit the code

Check the code you wrote:

1. It sends `code_challenge` (S256) and uses the `code_verifier` in the exchange.
2. It generates, sends and checks `state` and `nonce`.
3. `response_type` is `code`.
4. No token appears in a URL.
5. Token storage follows the policy for the app type.
6. The redirect and logout URIs match the ones registered on the app exactly (`get_app`). Those that aren't on localhost use HTTPS.
7. The client secret appears only in server-side code and in env files that git ignores.
8. It checks the ID token's signature, `iss`, `aud`, `exp` and `nonce`.
9. Sign-out destroys the local session and calls the end-session endpoint with `client_id`.
10. If the app refreshes tokens, it stores the new refresh token each time.

**Done when** all ten pass. Fix any that fail before you report back.
