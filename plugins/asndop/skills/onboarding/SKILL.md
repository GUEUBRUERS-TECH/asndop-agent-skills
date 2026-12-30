---
name: onboarding
description: Audit an Asndop company's integration in Cloud or on-premises — read the integration checklist through the Asndop MCP server, report each step as done, missing, or can't tell with its console link and ready-to-use prompt, then guide the gaps one at a time with the user's approval. Use first, before any other Asndop skill.
---

Description (fr) : auditer l'intégration Asndop d'une compagnie, en Cloud ou sur site — lire la checklist d'intégration par le serveur MCP Asndop, présenter chaque étape comme faite, manquante ou indéterminable avec son lien dans la console et son prompt prêt à l'emploi, puis traiter les manques un par un avec l'accord de l'utilisateur. À lancer en premier, avant tout autre skill Asndop.

# Audit and complete an Asndop integration

## When to use this skill

Use this skill when the user wants to know where their Asndop integration stands — "is Asndop set up in my app?", "what's left before we go live?", "why doesn't the assistant answer?" — or when they paste the start prompt from the console's **Integration** page. It reads the company's integration checklist through the Asndop MCP server, reports each step as **Done**, **Missing**, or **Can't tell**, links each row to its console screen, and hands each gap to the skill that fixes it.

It checks the company's Asndop state, not the host application's code. Pair it with:

- `widget` for the widget key, origins, and the `<asndop-chat>` tag in the host application.
- `identity` for the identity proof mode and the host-side code it needs.
- `tools` for the OpenAPI import, curation, and publication of tools.
- `context` for context variables and `setContext`.
- `knowledge` for the Markdown knowledge base and `search_knowledge`.
- `testing` for "Test the assistant" (no real writes, no counted chat).
- `on-premise` for the installation, licence activation, domains, and version.
- `go-live` for the first real chat, the plan or paid licence, quotas, and retention.

Code-side items — the script and tag in the host app, the `userinfo` route, the session endpoint — aren't visible to Asndop until a real session opens. If the user's codebase is open, check them too; otherwise report them as can't tell.

## Before you start

- **Know the two Asndop MCP servers.** The plugin declares (this plugin is configured with `api_base` = `${user_config.api_base}`):
  - `asndop-docs`, on `<api_base>/mcp/docs/v1`, **public, no key**: `docs_search(query, locale, limit)` and `integration_guide(step, locale, offer)`, the generic guide of each integration step. Its tools are named `mcp__plugin_asndop_asndop-docs__<tool>`. Use it for every documentation question, even before any key is set.
  - `asndop`, on `<api_base>/mcp/v1`, authenticated with the company's **integration key** (`asi_…`), sent by Claude Code as `Authorization: Bearer …`: the company's checklist, configuration and tools. Its tools are named `mcp__plugin_asndop_asndop__<tool>`. Use it only for what belongs to the company.
- **The key is configured by the user, never in the chat.** An `ADMIN` creates it in the console's **Connectors** screen (it's shown once). Claude Code takes it in the plugin configuration (option `integration_key`, marked sensitive, masked when typed) and keeps it in the system's secure storage. If the key isn't configured — the `asndop` server is missing from `/mcp`, or `whoami` fails with `401` `integration.unauthorized` — tell the user to run `/plugin configure asndop@asndop-agent-skills` in Claude Code to enter the key (Claude Code also lists the options still to set after `claude plugin install`). **Never ask the user to paste the key into the conversation.** If they paste one anyway, don't use it: tell them to revoke it in **Connectors** right away and create a new one, then enter the new one with `/plugin configure asndop@asndop-agent-skills`.
- **The company comes from the connection.** No tool takes a company argument. `whoami` returns the company, the connection, the person, the write domains granted to this connection (`writeDomains`), `apiBase`, `mcpUrl`, `consoleUrl`, and `connectorsUrl`.
- **Know the offer.** `integration_status` returns `offer`: `CLOUD` or `ON_PREMISE`. On-premises, the MCP server is served by the installation itself, so `api_base` must be the installation's public URL, not `https://api.asndop.com`.
- **Know the console menus.** A company can have several widgets (one per application) and several shared assistants. The **Widgets** menu (`/widgets`) lists the widgets; a widget's detail, `/widgets/{widgetId}/{tab}`, has the tabs `reglages` (key, origins, snippet, language), `identite` (proof mode, company keys, allowed paths), `acces-public` (public access and the widget's retention), `theme`, `licence`, and `consommation`. The **Assistants** menu (`/assistants`) leads to `/assistants/{assistantId}/{tab}`: `prompt` (model, prompt, confirmation delay), `versions`, `outils` (enabled tools, including `documentation_search`), `variables` (context variables), and `widgets` (widgets that use it); **Publish**, **Test the assistant**, and rename sit in its header. A company with a single widget or assistant lands straight on its detail. English pages carry the `/en/` prefix with the same segments. Name tabs and buttons as the console shows them in the user's language — in French, the widget tabs read **Réglages**, **Identité**, **Accès public**, **Thème**, **Licence**, **Consommation**, the assistant tabs **Prompt**, **Versions**, **Outils activés**, **Variables de contexte**, **Widgets qui l'utilisent**, and the header button **Tester l'assistant**. HTTP tools, host tools, OpenAPI import, MCP, and connectors stay at company level. The old `/widget`, `/identite`, and `/assistant` addresses only redirect: never link to them.
- **Read before you write.** Run the whole audit with reads only, report, then propose fixes one at a time. Never change anything during the audit.
- **Expect read-only access.** Every connection starts read-only. An `ADMIN` grants writes per domain — `widget`, `identite`, `outils`, `contexte`, `assistant`, `connaissances` — in the **Connectors** screen, and can revoke them at any time. Members, AI model keys, billing, licences, and privacy settings are never writable through the MCP server.

## Choose your method

Pick the highest-ranked method that's available to you:

1. **Asndop MCP server** — if `whoami` and `integration_status` from `asndop` are in your toolset, use them. **Always prefer this.** Without a key, you can still explain each step with `integration_guide` from `asndop-docs`, but you can't tell the company's state.
2. **Console (manual)** — if no server connects, walk the user through the console's **Integration** page (first entry of "My space" until everything is done) and ask them to tell you each step's state. In Cloud the console is `https://console.asndop.com`; on-premises it's the installation's public URL.

If the server doesn't connect, check in this order: `api_base` (Cloud `https://api.asndop.com`, on-premises the installation URL, no trailing slash, no `/mcp/v1`); then that the key was entered in the plugin configuration (`/plugin configure asndop@asndop-agent-skills`) and isn't revoked or expired in **Connectors**. An installation without Internet access can't reach `asndop.com`: install the plugin from a local folder (`claude --plugin-dir <folder>`) and rely on the documentation embedded in the installation.

> Asndop's MCP server is stateless Streamable HTTP. Besides its own four tools — `whoami`, `integration_status(widgetId)`, `integration_prompt(step, locale)`, `docs_search(query, locale, limit)` (the same search as `asndop-docs`) — it exposes one tool per operation of the customer console, generated from the console's operation manifests: `get_company`, `list_widgets`, `list_assistants`, `get_widget_integration`, `list_widget_keys`, `list_origins`, `get_identity_proof`, `get_widget_public_access`, `list_tool_bindings`, `get_assistant`, `list_assistant_versions`, `list_llm_models`, `get_company_subscription`, `get_company_usage_quota`, `list_company_licenses`, `list_company_domains`, `preview_conversation_retention`, and more. Widget tools take an optional `widgetId` and assistant tools an optional `assistantId`; without them, they use the default widget or assistant. Each carries the MCP annotations `readOnlyHint` and `destructiveHint`. Write tools are listed only when their domain is granted to the connection; called without the grant, a write returns `integration.write_not_granted` with `connectorsUrl`. Errors come back as `{ "code": "…", "message": "…" }` in the tool result.

## Step 1: Audit the integration (read-only)

1. Call `whoami`. Note the company name, the key's name and prefix, `writeDomains`, and `consoleUrl`. If it fails with an authentication error, stop and fix the connection (see [Choose your method](#choose-your-method)).
2. Call `integration_status`. It returns:
   - `offer`, `companyName`, `apiBase`, `mcpUrl`, `plugin` (marketplace and install commands), `complete`, `completedSteps`, `totalSteps`, `checkedAt`;
   - `steps[]`, each with `step` (the key), `state` (`DONE`, `MISSING`, `UNKNOWN`, `FORCED`), `consolePath` (relative to `consoleUrl`), `skill` (`asndop:<skill>`), `signals[]` (`signal`, `value`: `MET`, `NOT_MET`, `UNKNOWN`), `reachedAt`, and `forcing` (reason, author, date) when the step was forced.
3. Call `list_widgets`. With several widgets, the widget steps (`WIDGET_CONFIGURED`, `WIDGET_SEEN`, `IDENTITY_PROVEN`) are read per widget: call `get_integration_status` with each widget's `widgetId` (same answer as `integration_status`, which takes `widgetId` too on recent servers; an older server ignores it there and answers for the default widget) and report them per widget. Without `widgetId`, the checklist reads the default widget only: never report another widget's step as done, or "inherited", from it. The other steps stay per company.
4. If the codebase is open, look for the code-side items, without changing anything: the widget script `/widget/v1/asndop.js` and the `<asndop-chat>` tag, the `widget-key` and `api-base` values, a `userinfo` route or a session endpoint, an OpenAPI contract, and `setContext` calls.

The checklist depends on the offer:

| Step                     | Offer           | Done when (signal)                                                                                      | Skill        |
| ------------------------ | --------------- | ------------------------------------------------------------------------------------------------------- | ------------ |
| `ACCOUNT_CREATED`        | Both            | The company is active (`COMPANY_ACTIVE`)                                                                | `onboarding` |
| `LLM_KEY`                | Both            | An AI model key is saved and tested (`LLM_KEY_TESTED`), or free credit remains in Cloud (`PLATFORM_CREDIT_LEFT`) | `onboarding` |
| `WIDGET_CONFIGURED`      | Both            | An active widget key and at least one declared origin (`WIDGET_KEY_AND_ORIGIN`)                         | `widget`     |
| `WIDGET_SEEN`            | Both            | At least one session opened from a declared origin (`WIDGET_SESSION_OPENED`)                            | `widget`     |
| `IDENTITY_PROVEN`        | Both            | A verified proof mode is set (`IDENTITY_MODE_SET`; `DECLARED_BY_HOST_PAGE` never meets it) and at least one session's proof succeeded (`IDENTITY_PROOF_SUCCEEDED`) | `identity`   |
| `TOOLS_PUBLISHED`        | Both            | At least one active tool in the published assistant version (`TOOLS_PUBLISHED`)                        | `tools`      |
| `ASSISTANT_TESTED`       | Both            | At least one finished "Test the assistant" run (`ASSISTANT_TEST_ANSWERED`)                              | `testing`    |
| `FIRST_CHAT`             | Both            | At least one counted chat (`REAL_CHAT_COUNTED`)                                                         | `go-live`    |
| `INSTALLATION_ACTIVATED` | On-premises     | The licence is activated on the installation (`INSTALLATION_ACTIVATED`)                                 | `on-premise` |
| `DOMAINS_PROVEN`         | On-premises     | The licence's domains are `DNS_VERIFIED` (`DOMAINS_DNS_VERIFIED`)                                       | `on-premise` |
| `VERSION_CURRENT`        | On-premises     | The installation's version isn't withdrawn (`VERSION_NOT_WITHDRAWN`)                                    | `on-premise` |
| `PRODUCTION`             | Both            | A paid plan is active in Cloud (`PAID_PLAN_ACTIVE`) or a paid licence on-premises (`PAID_LICENSE_ACTIVE`) | `go-live`    |

Context variables and the knowledge base have no checklist step of their own. If the assistant has tools that take an identifier the page already knows, suggest `context` after `tools`; if the user wants the assistant to answer from their own documents, suggest `knowledge`.

### Reading the results

- **`UNKNOWN` is can't tell, not missing.** A signal can be invisible from where the answer comes from. For example, the Cloud doesn't see inside an on-premises installation, and an installation doesn't see the domains proven in the Cloud company account. Report it as can't tell, name the signal, and say where the user can check it: the `consolePath`, or the other console.
- **`FORCED` counts as done.** The Asndop team or an `ADMIN` forced the step with a reason (for example "reprise de la checklist manuelle"). Report it as done, show the reason, and mention that the real signal isn't met yet if `signals[]` says so.
- **A tool that fails is can't tell.** Keep the error `code` and carry on with the rest of the audit.
- **Order matters.** Steps build on each other: a widget can't be seen without a widget key and origin, and an identity can't be proven without a session. Recommend the first missing step in table order, except `LLM_KEY` in Cloud while free credit remains.

## Step 2: Report

Report one row per step, in checklist order, with a status of **Done**, **Missing**, or **Can't tell**. Link each row to `consoleUrl` + `consolePath`, and name the skill that handles it. For example, in Cloud:

| Status     | Step                         | What you found                                              | Console                                            | Skill                |
| ---------- | ---------------------------- | ----------------------------------------------------------- | -------------------------------------------------- | -------------------- |
| Done       | Account and company created  | Company "Example Corp" is active                            | [Members](https://console.asndop.com/membres)      | `/asndop:onboarding` |
| Done       | AI model key                 | Free credit remains                                         | [AI model key](https://console.asndop.com/compagnie/cle-llm) | `/asndop:onboarding` |
| Done       | Widget configured            | 1 active key, 2 origins                                     | [Widget settings](https://console.asndop.com/widgets/<widgetId>/reglages) | `/asndop:widget` |
| Missing    | Widget seen on the app       | No session opened yet                                       | [Widget settings](https://console.asndop.com/widgets/<widgetId>/reglages) | `/asndop:widget` |
| Missing    | Identity proven              | Mode set to `HOST_PAGE_JWT`, no successful proof yet        | [Widget identity](https://console.asndop.com/widgets/<widgetId>/identite) | `/asndop:identity` |
| Can't tell | Tools published              | `get_assistant` failed: `…`                                 | [OpenAPI import](https://console.asndop.com/import-openapi) | `/asndop:tools` |

For the widget steps, `consolePath` is `/widgets`: once you know the widget (`list_widgets`), link straight to its tab, `reglages` for the key, origins, and widget seen, `identite` for the identity. With several widgets, name the widget on each of these rows.

Add a line for code-side findings if the codebase is open (for example, "the tag is present in `src/App.vue` with key `gbw_pub_…`, but `api-base` points to the wrong host").

End with the next step: name the first missing step and offer its prompt. Get it with `integration_prompt(step: "<KEY>", locale: "<fr|en|de>")`, in the user's language. It returns `text` — a ready-to-follow prompt filled with the company's non-secret values (offer, `api_base`, public widget key, origins, identity mode, languages) — and `skill`. Show the text, then follow it with the skill it names. `integration_prompt(step: "START")` returns the start prompt that installs the plugin and runs this audit: offer it when the user wants to share the setup with a colleague.

## Step 3: Guide the gaps, one at a time

For each gap, in order:

1. Say what's missing and why it matters, in one or two sentences.
2. Hand off to the skill in the step's `skill` field, with the prompt from `integration_prompt`. Don't redo the skill's work here.
3. If the fix is an Asndop setting, check `whoami.writeDomains`:
   - **Granted** — name the tool, show the current value and the proposed value, and wait for a clear yes before calling it. Make one change at a time, then re-read it and report the result.
   - **Not granted** — give the user the console steps instead: `consoleUrl` + `consolePath`. If they'd rather let you do it, tell them an `ADMIN` can grant that domain in **Connectors** (`connectorsUrl`); never ask for the grant as a way around a refusal.
4. Re-run `integration_status` and report the step's new state. A step is finished only when it reads `DONE` (or `FORCED`).

The two steps this skill handles itself:

- **`ACCOUNT_CREATED`** — if the company is missing or suspended, send the user to the console (Cloud: create the account at `https://console.asndop.com/inscription?offre=cloud`) or to the Asndop team. Never create anything yourself. On-premises, an uninitialised installation goes to `on-premise` (first start, installation code, first `ADMIN`).
- **`LLM_KEY`** — the AI model key is never writable through the MCP server and never belongs in the chat. In Cloud, the company gets a 100,000-token credit on creation; once it's used up, or after the trial, the user registers their own provider key. Tell them where: Cloud, **Company > AI model key** (`/compagnie/cle-llm`); on-premises, the **Prompt** tab of an assistant (**Assistants** menu, company models). They choose the provider, paste the key in the console themselves, and click **Test the connection**. `list_llm_models` shows the models available to the company. On-premises, the installation must reach the provider from its own network; an OpenAI-compatible server on the internal network is accepted. See `docs_search("AI models")`.

## Step 4: Hand off console-only steps

These have no MCP write, by design. Give the user the console location and re-read the matching tool afterwards to confirm:

- **Members and roles** — **Members** (`/membres`). `list_members` and `list_company_join_requests` show the current state.
- **AI model key** — see `LLM_KEY` above.
- **Plan, quote, pro forma, payment** (Cloud) and **licences** (on-premises) — see `go-live` and `on-premise`.
- **Conversation retention and end-user erasure** — the privacy settings. `preview_conversation_retention` and `list_end_user_erasures` read them.
- **Integration keys and write grants** — **Connectors** (`connectorsUrl`), `ADMIN` only.

## Guardrails

- **Never write to Asndop without the user's explicit yes**, even when the domain is granted. Name the tool, the current value, and the new value first. One change at a time.
- **Never ask for a secret in the chat** — integration key (`asi_…`), AI model key, company key (`gbk_…`), licence key — and never write one into a versioned file. A key pasted into the chat is exposed: have it revoked and replaced. Tell the user where to find it and where to put it (plugin configuration, secret manager, `.env` kept out of git).
- **Never pass a company ID as a tool argument.** The company comes from the integration key.
- **Don't treat `UNKNOWN` as missing, or `FORCED` as proven.** Say which signal you couldn't see.
- **Don't copy the documentation.** Use `docs_search` from `asndop-docs` (public, no key) and link the page; the documentation is versioned with the product, your memory isn't.
- **Leave the host application's code to the matching skill**, and only change it with the user's agreement.

## Common pitfalls

- **Auditing the wrong company or installation.** Two connected servers may reach two companies, and Cloud and on-premises are separate. Check `whoami` and `offer` before you report.
- **`api_base` with a path.** The servers append `/mcp/v1` themselves. `https://api.asndop.com/mcp/v1` as `api_base` gives `…/mcp/v1/mcp/v1`.
- **Expecting writes on a fresh connection.** Every connection is read-only until an `ADMIN` grants a domain. `integration.write_not_granted` is expected, not a bug.
- **Reading `WIDGET_SEEN` as a code check.** It turns `DONE` only when a real session opens from a declared origin. Adding the tag isn't enough: the page must be loaded by a signed-in user.
- **Running the audit on-premises against `https://api.asndop.com`.** The Cloud doesn't know the installation's widget, tools, or sessions. Point `api_base` at the installation.

## Related docs

Prefer `docs_search` from `asndop-docs` (public, no key; it returns the current page and excerpt in the user's language). The pages:

- [Integrate with Claude Code](https://asndop.com/en/docs/integrate-with-claude-code) ([fr](https://asndop.com/docs/integrer-avec-claude-code), [de](https://asndop.com/de/dokumentation/mit-claude-code-integrieren))
- [Get started with Cloud](https://asndop.com/en/docs/cloud-get-started)
- [Integrator quickstart](https://asndop.com/en/docs/quickstart)
- [Identity and proof](https://asndop.com/en/docs/identity-and-proof)
- [Tools and actions](https://asndop.com/en/docs/tools-and-actions)
- [Context variables](https://asndop.com/en/docs/context-variables)
- [AI models](https://asndop.com/en/docs/ai-models)
- [On-premises installation](https://asndop.com/en/docs/on-premises-installation)
- [Licence and updates](https://asndop.com/en/docs/licence-and-updates)

### MCP write tools by domain

Listed by the server only when the domain is granted to the connection (`whoami.writeDomains`); they keep `readOnlyHint: false`, so Claude Code asks before each call.

| Domain | Tools |
|---|---|
| `widget` | `create_widget_key`, `replace_origins` (full list), `update_widget_theme` |
| `identite` | `update_identity_proof` (Cloud and on-premises alike, by a company `ADMIN`, D103) |
| `outils` | `create_openapi_source` (`name`, `pathPrefix`, `publishAs` `HTTP` or `HOST`, `documentUrl`), `run_openapi_import`, `list_openapi_candidates` / `get_openapi_candidate` (read), `replace_openapi_curation` (including `hostMode`), `update_openapi_selection` (`select`, `deselect`), `publish_openapi_selection` (`candidateIds`, `enableNew`, `dryRun` first) |
| `contexte` | `set_context_variables` (replaces the draft's context variables only) |
| `assistant` | `update_assistant_draft` (full replacement: send back every field read by `get_assistant`), `publish_assistant_version`, `activate_assistant_version` |

A write called without its domain answers `integration.write_not_granted` with `connectorsUrl`: then give the console steps instead. Since D103, `identite` and `outils` are granted and used the same way in both offers; the path allowlist, the host base URL, testing a tool with a real session, and secrets stay with the Asndop team in Cloud.
