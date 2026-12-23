# Framework setups

These are starting points for common stacks. In each one, you give the library the issuer and it reads the discovery document. Library APIs change between major versions, so check the docs for the installed version before you copy the code.

## Next.js 16+ App Router (@authalla/nextjs)

Use Authalla's own SDK, `@authalla/nextjs`. It needs Next.js 16, React 19 and the App Router. It keeps the tokens on the server in an encrypted cookie and refreshes them. Follow its README: https://github.com/Authalla/authalla-nextjs#readme

- **URIs.** Register `{app URL}/api/auth/callback` as the redirect URI and the app's URL as the logout URI.
- **Environment variables.** Set `AUTHALLA_ISSUER`, `AUTHALLA_CLIENT_ID`, `AUTHALLA_APP_URL`, and `AUTHALLA_SECRET`, which you generate with `openssl rand -base64 32`. A confidential app also needs `AUTHALLA_CLIENT_SECRET`.

For Next.js 15 or earlier, the Pages Router, or an app that already uses Auth.js, use Auth.js below.

## Next.js (Auth.js v5)

```ts
// auth.ts
import NextAuth from "next-auth"

export const { handlers, signIn, signOut, auth } = NextAuth({
  providers: [
    {
      id: "authalla",
      name: "Authalla",
      type: "oidc",
      issuer: process.env.AUTH_AUTHALLA_ISSUER,
      clientId: process.env.AUTH_AUTHALLA_ID,
      clientSecret: process.env.AUTH_AUTHALLA_SECRET,
      checks: ["pkce", "state", "nonce"],
    },
  ],
})
```

- **Redirect URI.** Register `{app URL}/api/auth/callback/authalla` on the app.
- **Environment variables.** Auth.js reads the three `AUTH_AUTHALLA_*` names for a provider with the id `authalla`. It also needs `AUTH_SECRET`, which you generate with `npx auth secret`.
- **Session.** This config uses the default JWT strategy, because it needs no database. The session is an `HttpOnly` cookie encrypted with `AUTH_SECRET`. It contains the profile and no tokens.
- **Tokens.** If the app calls an API with the access token, copy the tokens into the session in the `jwt` callback, where they stay encrypted. If the app already has a database with an Auth.js adapter, use `session: { strategy: "database" }` to keep them on the server instead.
- **Sign-out.** In a server action, build the end-session URL with `client_id` and `post_logout_redirect_uri`, then call `signOut({ redirectTo: endSessionUrl })`. Add a `redirect` callback that allows the issuer's origin.
- **Route protection.** Export `auth` from the file for the app's Next.js version. Next.js 16 renamed `middleware.ts` to `proxy.ts` and deprecated the old name.
  - Next.js 16: `export { auth as proxy } from "@/auth"` in `proxy.ts`
  - Next.js 15 and earlier: `export { auth as middleware } from "@/auth"` in `middleware.ts`

  Add an `authorized` callback that returns `!!auth`, so that signed-out users are sent to sign in. Also check `auth()` in server actions and route handlers, because a matcher can miss them. In Pages Router apps, use `auth()` in `getServerSideProps`.

## Express / Node.js (openid-client v6)

```ts
import * as client from "openid-client"

const config = await client.discovery(
  new URL(process.env.AUTHALLA_ISSUER!),
  process.env.AUTHALLA_CLIENT_ID!,
  process.env.AUTHALLA_CLIENT_SECRET!, // omit for public clients
)

// GET /login
app.get("/login", async (req, res) => {
  const code_verifier = client.randomPKCECodeVerifier()
  const state = client.randomState()
  const nonce = client.randomNonce()
  req.session.oauth = { code_verifier, state, nonce }
  const url = client.buildAuthorizationUrl(config, {
    redirect_uri: process.env.AUTHALLA_REDIRECT_URI!,
    scope: "openid profile email",
    code_challenge: await client.calculatePKCECodeChallenge(code_verifier),
    code_challenge_method: "S256",
    state,
    nonce,
  })
  res.redirect(url.href)
})

// GET /callback
app.get("/callback", async (req, res) => {
  const { code_verifier, state, nonce } = req.session.oauth
  const tokens = await client.authorizationCodeGrant(
    config,
    new URL(req.originalUrl, process.env.AUTHALLA_REDIRECT_URI),
    { pkceCodeVerifier: code_verifier, expectedState: state, expectedNonce: nonce },
  )
  req.session.user = tokens.claims()
  req.session.tokens = tokens // server-side session store only
  delete req.session.oauth
  res.redirect("/")
})
```

To sign the user out, destroy the session, then redirect to `client.buildEndSessionUrl(config, { client_id, post_logout_redirect_uri })`.

## React SPA (oidc-client-ts / react-oidc-context)

```ts
import { AuthProvider } from "react-oidc-context"
import { InMemoryWebStorage, WebStorageStateStore } from "oidc-client-ts"

const oidcConfig = {
  authority: import.meta.env.VITE_AUTHALLA_ISSUER,
  client_id: import.meta.env.VITE_AUTHALLA_CLIENT_ID,
  redirect_uri: window.location.origin + "/callback",
  post_logout_redirect_uri: window.location.origin,
  scope: "openid profile email",
  // Tokens in memory; the default store is sessionStorage.
  userStore: new WebStorageStateStore({ store: new InMemoryWebStorage() }),
  // Strip code and state from the URL after sign-in.
  onSigninCallback: () => {
    window.history.replaceState({}, document.title, window.location.pathname)
  },
}
```

The app is a public client, so it has no secret. The library uses PKCE by default. Add the app's origin to the tenant's allowed origins, as in step 4 of [SKILL.md](SKILL.md). Protect routes with a component that calls `signinRedirect()` when `useAuth().isAuthenticated` is false.

## Go (coreos/go-oidc + golang.org/x/oauth2)

```go
provider, err := oidc.NewProvider(ctx, os.Getenv("AUTHALLA_ISSUER"))
conf := oauth2.Config{
    ClientID:     os.Getenv("AUTHALLA_CLIENT_ID"),
    ClientSecret: os.Getenv("AUTHALLA_CLIENT_SECRET"),
    RedirectURL:  os.Getenv("AUTHALLA_REDIRECT_URI"),
    Endpoint:     provider.Endpoint(),
    Scopes:       []string{oidc.ScopeOpenID, "profile", "email"},
}
idTokenVerifier := provider.Verifier(&oidc.Config{ClientID: conf.ClientID})

// Login: store verifier, state and nonce in the session.
verifier := oauth2.GenerateVerifier()
authURL := conf.AuthCodeURL(state, oauth2.S256ChallengeOption(verifier), oidc.Nonce(nonce))

// Callback: check state, then exchange and verify.
token, err := conf.Exchange(ctx, r.URL.Query().Get("code"), oauth2.VerifierOption(verifier))
rawIDToken, _ := token.Extra("id_token").(string)
idToken, err := idTokenVerifier.Verify(ctx, rawIDToken) // then check idToken.Nonce
```

Protect routes with HTTP middleware that checks the session before calling the handler.

## Python (Authlib, Flask)

```python
import os

from authlib.integrations.flask_client import OAuth
from flask import redirect, session, url_for

AUTHALLA_ISSUER = os.environ["AUTHALLA_ISSUER"]

oauth = OAuth(app)
oauth.register(
    name="authalla",
    server_metadata_url=f"{AUTHALLA_ISSUER}/.well-known/openid-configuration",
    client_id=os.environ["AUTHALLA_CLIENT_ID"],
    client_secret=os.environ["AUTHALLA_CLIENT_SECRET"],
    client_kwargs={"scope": "openid profile email", "code_challenge_method": "S256"},
)

@app.route("/login")
def login():
    return oauth.authalla.authorize_redirect(url_for("callback", _external=True))

@app.route("/callback")
def callback():
    token = oauth.authalla.authorize_access_token()  # checks state, nonce and the ID token
    session["user"] = token["userinfo"]
    return redirect("/")
```

For Django, use `authlib.integrations.django_client` in the same way.

## Anything else

Use a maintained OIDC client library for the stack. If there isn't one, implement Authorization Code with PKCE yourself:

1. Generate a `code_verifier` of 43 to 128 unreserved characters.
2. Send `code_challenge = BASE64URL(SHA256(code_verifier))` with `code_challenge_method=S256` in the authorization request.
3. Send the `code_verifier` in the token request.
4. Validate the ID token (RS256) against the `jwks_uri` with a maintained JWT library.
