---
name: tools
description: Give the Asndop assistant actions in the host application, in the Cloud and on-premises alike — find the host's OpenAPI contract, choose server-called HTTP tools or browser host tools (DECLARATIVE, replayed by the widget, or REGISTERED, registerTool), propose the curation (read / write / destructive effect, x-gbot-display labels, confirmation labels, hidden parameters, response filters), then import and publish with the user's approval. Finishes when "Tools published" reads DONE.
---

Description (fr) : donner des actions à l'assistant Asndop dans l'application hôte, en Cloud comme sur site — trouver le contrat OpenAPI de l'hôte, choisir entre outils HTTP appelés par le serveur et outils hôte exécutés dans le navigateur (DECLARATIVE, rejoué par le widget, ou REGISTERED, registerTool), proposer la curation (effet lecture / écriture / destructif, libellés x-gbot-display, libellés de confirmation, paramètres masqués, filtres de réponse), puis importer et publier avec l'accord de l'utilisateur. Terminé quand l'étape « Outils publiés » est à Fait.

# Publish the assistant's tools

## When to use this skill

Use this skill when the user wants the assistant to read or act in their application — "let the assistant check an order's status", "import our OpenAPI into Asndop", "the assistant can't see our data" — or when `onboarding` reports `TOOLS_PUBLISHED` as missing. It prepares the tool catalogue from the host's OpenAPI contract, proposes the curation, and gets it published.

Pair it with:

- `identity`: server-called tools need a verified identity; browser tools use the user's own session.
- `context`: bind tool parameters to context variables so the page fills the target (record, contract) in.
- `knowledge`: a question about a policy or a procedure usually belongs in the knowledge base, not a tool — use tools for live, per-user data.
- `testing`: always test a new or changed tool in "Test the assistant" before publishing it.

## Before you start

- **Connect to the Asndop MCP server** (`asndop`, configured with the integration key, see `onboarding`). Call `whoami` and `integration_status` for the `offer`.
- **Read what exists**: `list_tool_bindings` (active tools, mode, effect), `get_tool_binding` for one tool, `get_assistant` and `list_assistant_versions` (draft and published versions: tools are part of the published version).
- **Find the host's OpenAPI contract** — OpenAPI 3.0 or 3.1, JSON or YAML: a file in the repo (`openapi.yaml`, `openapi/*.yaml`, `src/main/resources/**/openapi*`), or a generated endpoint (`/v3/api-docs` for springdoc, `/swagger.json`, `/openapi.json` for FastAPI, `/api-json` for NestJS). If there's none, offer to generate it from the code, or to declare a few tools by hand in the console.
- **Know where the API is reachable from.**
  - Reachable from the Asndop server (public in Cloud, on the installation's network on-premises): **HTTP tools**, called server to server.
  - Only reachable from the user's browser (intranet, cookie session, CSRF): **host tools**, executed by the widget in the page with the user's session.

## Choose your method

1. **Asndop MCP server + console** — read the catalogue and the bindings through the MCP server, prepare the curation in the conversation, then import and publish in the console's **OpenAPI import** screen (`/import-openapi`), or through the `outils` write tools if the domain is granted. **Always prefer this.**
2. **Console only** — without a connected server, walk the user through **OpenAPI import** and the assistant's **Enabled tools** tab (**Assistants** menu, `/assistants/{assistantId}/outils`).

HTTP tools, host tools, OpenAPI sources, and MCP servers belong to the company. Each assistant then enables its own tools from that catalogue, `documentation_search` included. With several assistants, call `list_assistants` and pass the `assistantId` of the assistant that serves the application (`list_widgets` shows the assistant each widget uses); without it, the tools use the default assistant.

Importing, curating, and publishing are writes in the `outils` domain (publishing the assistant version is in `assistant`). Propose each one, wait for a yes, and call a tool only if `whoami.writeDomains` grants it. Otherwise give the console steps.

### MCP write tools by domain

Listed by the server only when the domain is granted to the connection (`whoami.writeDomains`); they keep `readOnlyHint: false`, so Claude Code asks before each call.

| Domain | Tools |
|---|---|
| `widget` | `create_widget_key`, `replace_origins` (full list), `update_widget_theme` |
| `identite` | `update_identity_proof` (Cloud and on-premises alike, by a company `ADMIN`) |
| `outils` | `create_openapi_source` (`name`, `pathPrefix`, `publishAs` `HTTP` or `HOST`, `documentUrl`), `run_openapi_import`, `list_openapi_candidates` / `get_openapi_candidate` (read), `replace_openapi_curation` (including `hostMode`), `update_openapi_selection` (`select`, `deselect`), `publish_openapi_selection` (`candidateIds`, `enableNew`, `dryRun` first) |
| `contexte` | `set_context_variables` (replaces the draft's context variables only) |
| `assistant` | `update_assistant_draft` (full replacement: send back every field read by `get_assistant`), `publish_assistant_version`, `activate_assistant_version` |

A write called without its domain answers `integration.write_not_granted` with `connectorsUrl`: then give the console steps instead.

Since D103, a company `ADMIN` imports, curates, and publishes tools themselves in the Cloud, exactly as on-premises — no request to the Asndop team is needed for this. The platform still keeps a few things reserved in both offers, even with `outils` granted: the path allowlist (set in the console, not through the MCP server — see "Common pitfalls"), the host base URL, testing a tool with a real session, and secrets.

## Step 1: Select the operations

Read the contract and propose a short list, grouped by tag. A good first catalogue has 5 to 15 operations that answer the users' real questions.

- **Include**: reads users ask about (status, balance, history, search), and a few common, reversible writes.
- **Exclude**: internal and admin routes, back office, health checks, file uploads, bulk operations, anything about money movement or security, unless the user insists.
- **Prefix**: each source has a service name, a path prefix (`/rest/api/billing`), and a tool name prefix (`bill_`). Only paths inside the company's path allowlist can be published or executed.
- Tool names match `^[a-z][a-z0-9_]{2,63}$`.

## Step 2: Propose the curation

Curation is kept across re-imports. Propose it as a table the user can approve line by line:

| Operation | Tool name | Effect | Description for the model | Hidden or fixed parameters | Display (`x-gbot-display`) | Response filter |
| --- | --- | --- | --- | --- | --- | --- |
| `GET /orders/{id}` | `shop_get_order` | `READ` | Order status, items and delivery date. Use when the user asks about one order. | — | `id`: label "Order", format `REFERENCE` | keep `status`, `items[].name`, `deliveryDate` |
| `POST /orders/{id}/cancel` | `shop_cancel_order` | `DESTRUCTIVE` | Cancels an order not yet shipped. Only when the user explicitly asks. | `tenant` fixed | `id`: "Order", `REFERENCE`, `labelArgument: orderLabel` | keep `status` |

- **Effect** — `READ` runs straight away; `WRITE` shows a confirmation card with the exact parameters; `DESTRUCTIVE` shows a reinforced red card, armed after 2 seconds. The default comes from the HTTP method (`GET` read, `POST`/`PUT`/`PATCH` write, `DELETE` destructive). Correct it when the method lies: a `POST /simulate` is `READ`; a `POST /accounts/close` is `DESTRUCTIVE`. In the contract itself, the `x-gbot-effect` extension does the same.
- **Description for the model** — what the tool returns or does, and when to call it. Write it for the model, not for developers.
- **Hidden or fixed parameters** — remove technical parameters (tenant ID, idempotency key, API version) from what the model sees, and inject their value. Never let the model choose a tenant or another user's ID.
- **Display (`x-gbot-display`)** — per parameter: `label` (`{ "fr": "…", "en": "…" }`), `format` (`TEXT`, `NUMBER`, `MONEY`, `DATE`, `DATETIME`, `BOOLEAN`, `REFERENCE`, `HIDDEN`), `labelArgument` (a readable name the model provides only for the confirmation card, for example the beneficiary's name, never sent to your API), `currencyArgument` for `MONEY`, and `values` to label enum values. This is what the user reads on the confirmation card.
- **Response filter** — keep only the fields the model needs, to save tokens and avoid exposing internal attributes.
- **Sensitive fields** — mark balances, amounts, or confidential identifiers with `x-gbot-sensitive` so they're masked in the audit log.
- **Idempotency** — for writes, `idempotencyBodyField` injects the confirmed action's ID into the body, so a retry never duplicates the action.

Use `docs_search("tools and actions curation")` from `asndop-docs` for the current options, rather than this list.

## Step 3: Host tools, if the API is only reachable from the browser

Host tools run in the page, with the user's session and the browser's CSRF token. For each host-tool candidate, curation sets a `hostMode`, kept across re-imports and republications (D103):

- **`DECLARATIVE`** (the default) — the request is fully described by the curation (method, path, parameter mapping, fixed query/headers/body); the widget itself replays it with the browser's session, no page code needed. Pick this whenever the call is a plain HTTP request the browser can make directly.
- **`REGISTERED`** — the page registers a JavaScript handler under the tool's name; use it when the call needs logic the curation can't describe (a non-HTTP call, several requests combined, a reused API client). Asndop keeps the catalogue and the curation; the page registers one function per active `REGISTERED` tool:

```ts
const widget = document.querySelector('asndop-chat')
await customElements.whenDefined('asndop-chat')

widget.registerTool(
  'shop_get_order',
  async ({ id }, { signal }) => {
    const response = await fetch(`/rest/api/orders/${encodeURIComponent(String(id))}`, {
      credentials: 'same-origin',
      signal,
    })
    if (response.status === 401) return { ok: false, error: { code: 'host.unauthorized' } }
    if (response.status === 404) return { ok: false, error: { code: 'order.not_found', message: 'No such order' } }
    if (!response.ok) return { ok: false, error: { code: 'order.unavailable' } }
    const order = await response.json()
    return { ok: true, result: { status: order.status, deliveryDate: order.deliveryDate } }
  },
  { effect: 'read', description: 'Order status and delivery date' },
)
```

- Register the tool under the exact name of the active binding. For a `REGISTERED` binding, the widget only offers the model the tools that are both active in Asndop and registered by the page (100 at most). A `DECLARATIVE` binding needs no `registerTool` call at all.
- The handler returns the result (plain value, or `{ ok: true, result }`) or a failure `{ ok: false, error: { code, message } }`, where `code` is dotted lowercase like `order.not_found`. A thrown error becomes `host_tool.handler_failed`; a handler that runs past the abort `signal` becomes `host_tool.timeout`.
- The handler receives `(args, { requestId, actionId, locale, signal })`. For writes, the widget calls it only after the user confirms the card; pass `actionId` to your API as an idempotency key.
- Reuse the app's own API client, so the call carries the user's session, headers, and CSRF token. Never add a credential the page doesn't already have.
- Call `unregisterTool(name)` when the user leaves the area where the tool makes sense, and `listTools()` to check what's registered.
- A tool called by the Asndop server and a host tool can coexist; the importer produces both from the same contract.

## Step 4: Import, test, publish

1. With the user's yes, import the contract (screen **OpenAPI import** or the `outils` write tool) and apply the approved curation.
2. Test before publishing: hand off to `testing`. Writes are never executed in tests.
3. With the user's yes, activate the bindings and publish the assistant version (the assistant's **Enabled tools** tab, then **Publish** in its header, or the `assistant` write tool). Tools count only once they're in the **published** version.
4. Re-run `integration_status`. `TOOLS_PUBLISHED` turns `DONE` with at least one active tool in the published version.

When the API changes, re-import: the diff shows added, changed, and removed operations. A removed operation is marked `missing` and disabled, never erased without a decision.

## Done when

`integration_status` shows `TOOLS_PUBLISHED` as `DONE`, and the user has seen each new tool work in "Test the assistant".

## Guardrails

- **Never import, curate, activate, or publish without the user's explicit yes.** One change at a time, then re-read it.
- **Never mark a write as `READ`** to skip the confirmation card, and never downgrade `DESTRUCTIVE` without the user's explicit decision.
- **Never expose a parameter that amounts to a right** — role, tenant, another user's ID — to the model.
- **Never add a credential to a host tool** that the page doesn't already have, and never put a secret in front-end code or a versioned file.
- **Keep the host's API in charge.** It must check every call as if it came from its own UI.
- **Use `docs_search` from `asndop-docs`** (public, no key) for curation options rather than recopying the documentation.

## Common pitfalls

- **Too many tools.** Fifty raw operations confuse the model and cost tokens. Start small.
- **Developer descriptions.** "Returns OrderDTO" doesn't tell the model when to call the tool.
- **Paths outside the allowlist.** The tool imports but can't be published or executed. The source reports `pathAllowed: false`; the allowlist is set in the console, not through the MCP server.
- **A spec whose paths already carry the prefix.** The full path is `pathPrefix` + the operation's path, and `pathPrefix` can't be empty or `/`. With paths like `/api/orders`, either make them relative (`/orders`, prefix `/api`) or use a prefix that the spec's paths don't repeat.
- **A `documentUrl` the server may not fetch.** It must pass the outbound URL policy (`import.url_not_allowed`, for example a private address). Then create the source without `documentUrl` and have the user upload the file in the console's **OpenAPI import** screen: uploading isn't available through the MCP server.
- **A server-called tool on an intranet API.** The Asndop Cloud can't reach it. Use host tools, or run on-premises.
- **A `REGISTERED` host tool name that doesn't match the binding.** The widget answers `host_tool.not_registered`.
- **Forgetting to publish.** Draft changes aren't live; `TOOLS_PUBLISHED` reads the published version.

## Related docs

- [Tools and actions](https://asndop.com/en/docs/tools-and-actions) — `docs_search("OpenAPI import")`
- [Context variables](https://asndop.com/en/docs/context-variables), binding a tool parameter
- [Identity and proof](https://asndop.com/en/docs/identity-and-proof)
