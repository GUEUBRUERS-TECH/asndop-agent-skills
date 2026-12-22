---
name: identity
description: Choose and implement how the Asndop widget proves who the signed-in user is — compare the five proof modes (DECLARED_BY_HOST_PAGE, HOST_PAGE_JWT, HOST_BACKEND, GATEWAY_RELAYED_JWT, USERINFO_SERVER_SIDE) against the host's architecture, write the host-side code (userinfo route, signed token handed to the widget, server-side session opening), and set the mode in Asndop with the user's approval. Finishes when "Identity proven" reads DONE.
---

Description (fr) : choisir et mettre en œuvre la façon dont le widget Asndop prouve l'identité de l'utilisateur connecté — comparer les cinq modes de preuve (DECLARED_BY_HOST_PAGE, HOST_PAGE_JWT, HOST_BACKEND, GATEWAY_RELAYED_JWT, USERINFO_SERVER_SIDE) à l'architecture de l'hôte, écrire le code côté hôte (route userinfo, jeton signé remis au widget, ouverture de session par le serveur) et régler le mode dans Asndop avec l'accord de l'utilisateur. Terminé quand l'étape « Identité prouvée » est à Fait.

# Prove the user's identity to Asndop

## When to use this skill

Use this skill when the user needs Asndop to know who is chatting — "which identity mode should we use?", "the widget says I'm not signed in", "connect Asndop to our Keycloak" — or when `onboarding` reports `IDENTITY_PROVEN` as missing. Asndop creates no end-user accounts and never asks for a password: the widget reuses the sign-in already active in the host application, through one of five proof modes set per widget: each widget has its own proof mode, on its **Identity** tab.

Pair it with:

- `widget` first: the tag must be in place and `WIDGET_SEEN` done.
- `tools`: the mode decides which tools are safe. A tool called by the Asndop server must never rely on an identity that only the browser declared.

## Before you start

- **Connect to the Asndop MCP server** (`asndop`, configured with the integration key, see `onboarding`). Call `whoami` and `integration_status` for the `offer`.
- **Pick the widget.** Call `list_widgets`. With several widgets, ask which application the user means (one widget per application) and pass that widget's `widgetId` to `get_identity_proof`, `update_identity_proof`, and `get_integration_status` (for the widget's `IDENTITY_PROVEN`); without `widgetId`, the tools use the default widget. A widget for anonymous visitors of a public site uses the `ANONYMOUS` mode instead, with its own guardrails on its **Public access** tab (see `widget`): prove identity on the signed-in application's widget.
- **Read the current mode** with `get_identity_proof`: `config.mode`, its parameters, `identityLevel`, and any `transition` (old mode still accepted until a date). Never change a mode that already works in production without saying what breaks during the switch.
- **Check the offer before you say how to change the mode**, even for a read-only question: call `integration_status` and read `offer`. In Cloud (`CLOUD`), the widget's **Identity** tab only shows the mode to the company: say where to *read* it, never that the user can change it there, nor that a role or the `identite` domain lets them. To change it, point to the request to the Asndop team (**Requests**, **Demandes** in French, `/compagnie/demandes`, see [Choose your method](#choose-your-method)). On-premises (`ON_PREMISE`), an `ADMIN` changes it on that tab.
- **Read the host's authentication before you recommend anything.** Find out, in the codebase or by asking:
  - how users sign in: session cookie (`HttpOnly` or not), OIDC/OAuth with a Bearer token in the browser (Keycloak JS, `oidc-client-ts`, MSAL, Auth0 SPA), or server-side sessions only;
  - whether an API gateway sits in front (Spring Cloud Gateway, Kong, NGINX, Traefik, Azure APIM) and whether it already relays JWTs;
  - whether the app renders on the server or has a BFF (Next, Nuxt, Spring MVC, Rails, Django, Laravel);
  - where the identity provider's JWKS lives, and whether the Asndop server can reach it: Cloud needs a public URL; on-premises, the installation's network.
- **Know which tools the assistant will call.** Tools executed in the browser (host tools) go out with the user's real session. Tools called by the Asndop server need an identity that Asndop verified.

## Choose your method

1. **Asndop MCP server + edit the code** — read the mode through the MCP server, write the host code, then propose the mode change. **Always prefer this.**
2. **Console + edit the code** — without a connected server, the user reads and sets the mode on the widget's **Identity** tab, in the console's **Widgets** menu (`/widgets/{widgetId}/identite`; a company with a single widget lands straight on its detail).

Setting the mode is a write in the `identite` domain. Propose it, wait for a yes, and call the tool only if `whoami.writeDomains` contains `identite`. Otherwise give the console steps.

**In Cloud, the Asndop team sets the proof mode.** Neither the company's `ADMIN` nor the MCP server can change it: the widget's **Identity** tab is read-only for the company (`403`), and `update_identity_proof` is listed on-premises only. In Cloud, write the host code, then draft the request for the Asndop team — widget name, mode, and every parameter, as in Step 3 — for the user to file in the company space (**Requests**, `/compagnie/demandes`). Never file it yourself. The team needs a temporary support access to the company's security settings, which an `ADMIN` grants.

## Step 1: Choose the mode

| Mode | Who checks the identity | Host change | Pick it when |
| --- | --- | --- | --- |
| `DECLARED_BY_HOST_PAGE` — identity read by the widget | No one server-side: the browser declares it, Asndop flags anomalies | A same-origin `userinfo` route (often already there) | Front-end-only integration, and the tools run in the browser |
| `HOST_PAGE_JWT` — signed token handed over by the page | Asndop, through your JWKS (`iss`, `exp`, audience or `azp`) | A few lines in the page: hand the user's JWT to the widget | The browser already holds an OIDC access token (Keycloak JS, MSAL, Auth0 SPA) |
| `HOST_BACKEND` — session opened by your server | Your backend, authenticated with the company key | One server endpoint that opens the Asndop session | Server-side rendering, BFF, mobile webview, strict portals, no token in the browser |
| `GATEWAY_RELAYED_JWT` — signed token relayed by your gateway | Asndop, through your JWKS | One route on the gateway, no app code | `HttpOnly` cookies behind a gateway that already relays a JWT |
| `USERINFO_SERVER_SIDE` — checked by your identity service | Your `userinfo` endpoint, called server to server by Asndop | None, if the endpoint exists and Asndop can reach it | Single-page app with a Bearer token, without touching the gateway |

Guidance:

- In **production with server-called tools**, recommend a verified mode: `HOST_PAGE_JWT`, `HOST_BACKEND`, or `GATEWAY_RELAYED_JWT`.
- `DECLARED_BY_HOST_PAGE` is fine to start, and for assistants whose actions all run in the browser with the user's session. A modified page can declare another `sub`, so say so. **It never completes the `IDENTITY_PROVEN` step**: a declared identity isn't a proof (`IDENTITY_MODE_SET` stays unmet at the `DECLARED` level). Say so before the user picks it, and propose a verified mode when the checklist must read `DONE`.
- Present at most two options, with what each guarantees and doesn't, and let the user decide. Use `docs_search("identity and proof")` for the current guarantees rather than paraphrasing from memory.
- Check how the widget opens the session in the chosen mode. The widget opens a session in three ways: `userinfo-path` (`DECLARED_BY_HOST_PAGE`), `setIdentityTokenProvider()` (`HOST_PAGE_JWT`), and `setSession()` (`HOST_BACKEND`). For `GATEWAY_RELAYED_JWT` and `USERINFO_SERVER_SIDE`, confirm with `docs_search` how the user's widget version opens the session before writing code. If you can't confirm it, say so and recommend `HOST_PAGE_JWT` or `HOST_BACKEND` instead.

## Step 2: Write the host code

### `DECLARED_BY_HOST_PAGE`: a same-origin `userinfo` route

The widget calls `userinfo-path` on the page's own origin, with the browser's cookies, and reads `sub` (required, stable), `name` or `preferred_username` (display name), and any other claims. Return `401` when the user is signed out: the widget then emits `asndop:session-required`.

```ts
// Express
app.get('/rest/userinfo', requireSession, (req, res) => {
  if (!req.user) return res.status(401).end()
  res.set('Cache-Control', 'no-store').json({ sub: String(req.user.id), name: req.user.displayName })
})
```

```java
// Spring Boot (Spring Security)
@GetMapping("/rest/userinfo")
ResponseEntity<Map<String, Object>> userinfo(Authentication authentication) {
    if (authentication == null || !authentication.isAuthenticated()) {
        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).build();
    }
    return ResponseEntity.ok().cacheControl(CacheControl.noStore())
            .body(Map.of("sub", authentication.getName()));
}
```

```ts
// Next.js App Router: app/rest/userinfo/route.ts
import { NextResponse } from 'next/server'
import { getSession } from '@/lib/auth'

export async function GET() {
  const session = await getSession()
  if (!session) return new NextResponse(null, { status: 401 })
  return NextResponse.json({ sub: session.userId, name: session.name }, { headers: { 'Cache-Control': 'no-store' } })
}
```

Use a stable, non-reassignable identifier for `sub` (an internal user ID, not an email that can change). Set the tag's `userinfo-path` to the route. In Asndop, the mode's parameter is the identity endpoint (`declaredByHostPage.identityEndpoint`).

### `HOST_PAGE_JWT`: hand the user's JWT to the widget

The page gives the widget a function that returns the user's current access token. The widget sends it once, when it opens its session; Asndop verifies it against your JWKS and discards it.

```ts
const widget = document.querySelector('asndop-chat')
await customElements.whenDefined('asndop-chat')

// Keycloak JS
widget.setIdentityTokenProvider(async () => {
  await keycloak.updateToken(30)
  return keycloak.token
})

// oidc-client-ts / react-oidc-context
widget.setIdentityTokenProvider(async () => (await userManager.getUser())?.access_token)

// MSAL
widget.setIdentityTokenProvider(async () =>
  (await msal.acquireTokenSilent({ scopes: ['openid'], account: msal.getActiveAccount()! })).accessToken)
```

Returning `null` or an empty string means "signed out": the widget emits `asndop:session-required`. Call `setIdentityTokenProvider(null)` and `clearSession()` on sign-out. Don't set `userinfo-path` in this mode.

In Asndop, the mode needs `hostPageJwt.issuer` (the token's exact `iss`), `hostPageJwt.jwksUri`, and the accepted `audiences` or `authorizedParties` (`azp`, the front-end client ID). Read them from the identity provider's discovery document (`<issuer>/.well-known/openid-configuration`) and show them to the user. The JWKS must be reachable from the Asndop server: public in Cloud, on the installation's network on-premises.

### `HOST_BACKEND`: open the session from your server

Your backend opens the Asndop session for a user it has already authenticated, with the **company key** (`gbk_…`), and returns the short-lived session token to the page.

The company key is a secret. An `ADMIN` creates it in the console, on a widget's **Identity** tab (**Widgets** menu), company keys section. Company keys belong to the company, not to one widget. It's shown once, and at most two keys are active, for rotation. The user stores it in the server's secret manager or environment, for example `ASNDOP_COMPANY_KEY`. Never ask for it in the chat, never write it in a versioned file, never send it to the browser.

```ts
// Express: POST /api/asndop/session, behind the app's own authentication
app.post('/api/asndop/session', requireSession, async (req, res) => {
  const response = await fetch(`${process.env.ASNDOP_API_BASE}/v1/sessions`, {
    method: 'POST',
    headers: {
      Authorization: `Bearer ${process.env.ASNDOP_COMPANY_KEY}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      externalUserId: String(req.user.id),
      displayName: req.user.displayName,
      locale: req.user.locale ?? 'fr',
    }),
  })
  if (!response.ok) return res.status(502).json({ error: 'asndop_session_failed' })
  const { sessionId, sessionToken, sessionTokenExpiresAt } = await response.json()
  req.session.asndopSessionId = sessionId
  res.set('Cache-Control', 'no-store').json({ sessionToken, sessionTokenExpiresAt })
})
```

```java
// Spring Boot: same endpoint with RestClient
@PostMapping("/api/asndop/session")
Map<String, Object> openAsndopSession(@AuthenticationPrincipal AppUser user) {
    Map<String, Object> opened = restClient.post()
            .uri(asndopApiBase + "/v1/sessions")
            .header(HttpHeaders.AUTHORIZATION, "Bearer " + asndopCompanyKey)
            .contentType(MediaType.APPLICATION_JSON)
            .body(Map.of("externalUserId", user.id(), "displayName", user.displayName(), "locale", user.locale()))
            .retrieve()
            .body(new ParameterizedTypeReference<>() {});
    return Map.of("sessionToken", opened.get("sessionToken"), "sessionTokenExpiresAt", opened.get("sessionTokenExpiresAt"));
}
```

In the page, hand the token to the widget, and ask for a new one when it expires:

```ts
const widget = document.querySelector('asndop-chat')
await customElements.whenDefined('asndop-chat')

async function openAsndopSession() {
  const response = await fetch('/api/asndop/session', { method: 'POST', credentials: 'same-origin' })
  if (response.ok) widget.setSession((await response.json()).sessionToken)
}

await openAsndopSession()
widget.addEventListener('asndop:session-required', () => openAsndopSession())
```

Rules: `externalUserId` matches `^[A-Za-z0-9._:@-]{1,128}$` and must be stable; `locale` is `fr`, `en`, or `de`; the optional `expiresAt` is capped at 24 hours. With several widgets, add `widgetKey`, the public key of this application's widget: without it, the session opens on the default widget (`session.widget_key_invalid` when the key isn't the company's). On sign-out, call `DELETE <api_base>/v1/sessions/{sessionId}` with the company key, then `widget.clearSession()`. If server-called tools need the user's credentials to call your API, the request's `credentials` object deposits them (`BEARER` or `SESSION_COOKIE_XSRF`); check `docs_search("session opened by your server")` before using it. The mode has no parameters in Asndop. Errors: `session.proof_mode_mismatch` (company not in `HOST_BACKEND`), `auth.company_key_invalid`, `license.inactive` on-premises.

### `GATEWAY_RELAYED_JWT`: one route on the gateway

The gateway exposes a same-origin route to Asndop's `POST <api_base>/gbot/session`. It strips the browser cookie, relays the user's JWT as `Authorization: Bearer`, and preserves the `Host` header. Asndop resolves the company from `iss`, checks the signature, `exp`, and `aud` or `azp`, and checks that `Host` is in the company's `relayHosts`.

```yaml
# Spring Cloud Gateway
spring:
  cloud:
    gateway:
      routes:
        - id: asndop-session
          uri: https://api.asndop.com
          predicates: [ "Path=/gbot/session", "Method=POST" ]
          filters: [ TokenRelay=, RemoveRequestHeader=Cookie, PreserveHostHeader ]
```

In Asndop, the mode needs `gatewayRelayedJwt.issuer`, `jwksUri`, `relayHosts` (the host names the gateway preserves), and `audiences` or `authorizedParties`. Check widget support first (see [Step 1](#step-1-choose-the-mode)).

### `USERINFO_SERVER_SIDE`: your identity service checks it

When the session opens, the widget passes the agreed credentials (a Bearer token or named cookies), and the Asndop server calls your `userinfo` endpoint itself, then discards them. In Asndop, the mode needs `userinfoServerSide.userinfoUrl`, reachable from the Asndop server, and `credentialsMode`, plus `tokenSource` or `cookieNames`. Check widget support first (see [Step 1](#step-1-choose-the-mode)).

## Step 3: Set the mode in Asndop

1. Show the user the full proposed configuration: mode, parameters, and, if a mode is already active, a `transitionHours` window during which the old mode is still accepted, so live users aren't cut off.
2. Wait for a clear yes. On-premises, if `identite` is granted, call the write tool; otherwise give the steps of the widget's **Identity** tab (`consoleUrl` + `/widgets/{widgetId}/identite`). In Cloud, draft the request for the Asndop team instead (see [Choose your method](#choose-your-method)).
3. Re-read with `get_identity_proof`.

## Step 4: Prove it with a real session

1. Start the app on a declared origin, sign in, and open the widget.
2. A failure shows in the browser console or as `asndop:error`: `session.proof_mode_mismatch` means the page and Asndop disagree on the mode; `session.host_session_required` means no token was handed over; a `401` points to the issuer, JWKS, audience, or expiry. Compare the token's claims (decode it locally, never paste it into a chat or a website) with the configured parameters.
3. Re-run `get_integration_status` with the widget's `widgetId`. `IDENTITY_PROVEN` turns `DONE` when a verified mode is set (`IDENTITY_MODE_SET`: any mode but `DECLARED_BY_HOST_PAGE`) and one session's proof has succeeded (`IDENTITY_PROOF_SUCCEEDED`).

## Done when

`get_integration_status` for the widget's `widgetId` shows `IDENTITY_PROVEN` as `DONE`. Then point to `tools`.

## Guardrails

- **Never change the identity mode without the user's explicit yes**, and never in production without a transition window or the user's acceptance of the cut-off.
- **Never ask for, print, or commit a secret**: company key (`gbk_…`), user tokens, cookies, client secrets. Read tokens and keys from the environment or a secret manager.
- **Never put the company key in the browser**, a front-end variable, or a mobile app bundle.
- **Don't let identity grant rights.** The host's API keeps checking every request; the identity only tells Asndop who is chatting.
- **Don't rely on `DECLARED_BY_HOST_PAGE` for server-called tools.**
- **Use `docs_search` from `asndop-docs`** (public, no key) for the modes' current guarantees and parameters instead of recopying them.

## Common pitfalls

- **Expecting `DECLARED_BY_HOST_PAGE` to complete the checklist.** The widget works, but `IDENTITY_PROVEN` stays missing: switch to a verified mode.
- **Telling a Cloud company to change the mode in the console.** Its widgets' **Identity** tab is read-only: draft the request for the Asndop team.
- **An unstable `sub`.** Emails and usernames change; Asndop would see a new user and lose the history.
- **`iss` mismatch.** `https://idp.example.com/realms/app` and `https://idp.example.com/realms/app/` are different issuers. Copy `issuer` from the discovery document.
- **A JWKS on a private network with Cloud.** The Asndop Cloud can't reach it. Use a public JWKS, or `HOST_BACKEND`.
- **An expired token handed over.** Refresh it in the provider (`updateToken`, `acquireTokenSilent`) before returning it.
- **A cached `userinfo` response.** Add `Cache-Control: no-store`, or one user may see another's identity.
- **Redirecting the `userinfo` route to a login page.** Return `401` instead; the widget handles a `302` as a lost session, but the JSON is never read.
- **Opening one `HOST_BACKEND` session per page load.** Reuse the token until the widget asks for a new one with `asndop:session-required`. The limit is 600 sessions per minute per company key.

## Related docs

- [Identity and proof](https://asndop.com/en/docs/identity-and-proof) — `docs_search("identity proof modes")`
- [Integrator quickstart](https://asndop.com/en/docs/quickstart)
- [Context variables](https://asndop.com/en/docs/context-variables), security section
