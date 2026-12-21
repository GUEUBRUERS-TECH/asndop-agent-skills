---
name: context
description: Tell the Asndop assistant what the user has on screen — inventory the host's screens and identifiers, propose context variables (name, type TEXT / NUMBER / IDENTIFIER / ENUM, description for the model, aliases, tool bindings DEFAULT or LOCKED), declare them with the user's approval, and wire setContext or the context attribute screen by screen in the host application.
---

Description (fr) : dire à l'assistant Asndop ce que l'utilisateur a sous les yeux — inventorier les écrans et identifiants de l'hôte, proposer des variables de contexte (nom, type TEXT / NUMBER / IDENTIFIER / ENUM, description pour le modèle, alias, liaisons d'outils DEFAULT ou LOCKED), les déclarer avec l'accord de l'utilisateur, et brancher setContext ou l'attribut context écran par écran dans l'application hôte.

# Pass the screen context to the assistant

## When to use this skill

Use this skill when the assistant should know what the user is looking at — "when I ask about 'this record', the assistant doesn't know which one", "the assistant reads all my contracts to find the right one", "send the current page to Asndop" — or after `tools`, when a tool takes an identifier the page already knows. Context variables have no checklist step of their own; they make answers more precise and save tool calls.

Pair it with:

- `widget`: the `<asndop-chat>` tag must already be in place.
- `tools`: bindings fill tool parameters from variables.
- `testing`: "Test the assistant" lets you send simulated variables with each message.

## Before you start

- **Connect to the Asndop MCP server** (`asndop`, configured with the integration key, see `onboarding`). Call `whoami` and `integration_status`.
- **Pick the assistant.** Call `list_assistants`. With several assistants, ask which one serves the application (`list_widgets` gives each widget's `assistantId`; absent means the default assistant) and pass its `assistantId` to the assistant tools; without it, they use the default assistant. Variables belong to the assistant, so every widget that uses it gets them.
- **Read what's declared.** `get_assistant` returns the assistant's configuration, including its context variables; `list_assistant_versions` shows the draft and published versions. Variables are versioned with the assistant, like the prompt.
- **Read what the page already sends.** Search the host code for `setContext(` and the `context` attribute on `<asndop-chat>`. As long as no variable is declared, the assistant receives the free-form context as is. **As soon as the first variable is declared, only declared variables get through**, so declare everything the page already relies on, using aliases for existing keys.

## Choose your method

1. **Asndop MCP server + edit the code** — read the variables through the MCP server, propose the declarations, then wire the pages. **Always prefer this.**
2. **Console + edit the code** — without a connected server, the user declares variables on the assistant's **Context variables** tab, in the console's **Assistants** menu (`/assistants/{assistantId}/variables`).

Declaring variables and bindings is a write in the `contexte` domain, and they go live only when the assistant version is published (`assistant` domain). Propose each change, wait for a yes, and call a tool only if `whoami.writeDomains` grants it. Otherwise give the console steps.

## Step 1: Inventory the screens

From the router and the pages, list each screen behind sign-in and what it shows: a record, a contract, an order, a customer area, a list. For each, note the identifier in the URL or the state, and the screen's name. Keep only what changes the assistant's answer: the target ("this record") and the topic (billing vs contract). Three to six variables are usually enough; the maximum is 20.

## Step 2: Propose the variables

Propose a table, one line per variable:

| Name | Type | Max length | Description for the model | Aliases | Personal data | Bindings |
| --- | --- | --- | --- | --- | --- | --- |
| `dossier_id` | `IDENTIFIER` | 64 | Identifier of the record open on screen. Default target when the user talks about "this record". | `dossierId` | no | `crm_get_dossier.dossierId`, `DEFAULT` |
| `ecran` | `ENUM` (`accueil`, `dossier`, `contrat`, `facturation`) | — | Screen displayed by the application. | — | no | — |

Rules (check them with `docs_search("context variables")`):

- **Name** — lowercase letters, digits and `_`, starts with a letter, 40 characters at most. It's the key `setContext` sends and the name the model sees.
- **Type** — `TEXT`, `NUMBER`, `IDENTIFIER` (letters, digits, `_ . : @ -`: UUID, reference, code), or `ENUM` (1 to 30 allowed values). Non-compliant values are rejected, never corrected.
- **Description for the model** — 1 to 300 characters: what the value designates and when to use it. It's the only text the model reads about the variable.
- **Aliases** — up to 4 keys the page already sends under another name, so the page's code doesn't have to change.
- **Personal data** — flag emails, phone numbers, names. Only declare them if the assistant truly needs them.
- **Bindings** — fill a tool parameter with the variable:
  - `DEFAULT` (filled in when omitted, the default): the parameter stays visible and optional; the model can still name another target ("and record DOS-2025-117?"). Right in most cases.
  - `LOCKED` (enforced and hidden): the parameter disappears from the model's schema and the value is always imposed; without a value the tool doesn't run. Only for a scope the user must never leave, such as the customer area displayed.
- **"Ask for the target when it's ambiguous"** — an assistant option (`askTargetWhenAmbiguous`) that makes the assistant ask which item when the page doesn't say. Suggest it when users have several records or contracts.

Never bind a parameter that amounts to a right: role, access level, another user's or another organisation's ID. Values come from the browser; they guide the assistant and never grant anything.

## Step 3: Wire the pages

`setContext(object)` replaces the whole context; `setContext(null)` clears it. Only top-level keys are read, 4 KiB at most, and the call can happen at any time. Each message is sent with the context of the moment. Send `undefined` for keys that don't apply on a screen (they drop out of the JSON) rather than an empty string.

Plain JavaScript, per screen:

```js
const widget = document.querySelector('asndop-chat')
await customElements.whenDefined('asndop-chat')

function showRecord(dossierId) {
  widget.setContext({ dossier_id: dossierId, ecran: 'dossier' })
}

function showHome() {
  widget.setContext({ ecran: 'accueil' })
}
```

Vue (`vue-router`), bound to the attribute:

```vue
<script setup lang="ts">
import { computed } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const context = computed(() => JSON.stringify({
  dossier_id: route.name === 'dossier' ? String(route.params.id) : undefined,
  ecran: String(route.name ?? 'accueil'),
}))
</script>

<template>
  <asndop-chat :context="context" widget-key="gbw_pub_…" api-base="https://api.asndop.com" />
</template>
```

React (React Router), with the widget ref from `widget`:

```tsx
const { pathname } = useLocation()
const match = matchPath('/dossiers/:id', pathname)

useEffect(() => {
  ref.current?.setContext({ dossier_id: match?.params.id, ecran: match ? 'dossier' : 'accueil' })
}, [pathname])
```

Angular: call `setContext` on `NavigationEnd`, reading the identifier from `ActivatedRoute` snapshot params. Next: derive the values from `usePathname()` and `useParams()` in the client component. On sign-out, call `setContext(null)` with `clearSession()`.

## Step 4: Declare, test, publish

1. With the user's yes, declare the variables and bindings (the assistant's **Context variables** tab, or the `contexte` write tool).
2. Test them with `testing`: "Test the assistant" sends simulated variables with each message, and its **Details** pane shows the context passed and the parameters filled in.
3. With the user's yes, publish the assistant version (**Publish**, in the header of the assistant's detail).
4. In the app, open a screen, ask "where does this record stand?", and check that the assistant uses the right target without asking.

## Guardrails

- **Never declare, bind, or publish without the user's explicit yes.** One change at a time.
- **Never bind a right.** Roles, tenants, other users' IDs stay under the host's control.
- **Never send secrets or tokens** in the context. It goes to the AI model with the conversation.
- **Declare existing keys before switching** to declared variables, or the page's current context stops getting through.
- **Use `docs_search` from `asndop-docs`** (public, no key) for the current rules rather than recopying them.

## Common pitfalls

- **Nested objects.** Only top-level keys are read; `{ dossier: { id } }` sends nothing useful.
- **Arrays, booleans, dates.** `setContext` throws a `TypeError` on a non-object, and the server rejects arrays and booleans as values.
- **Stale context.** Forgetting to update on navigation leaves the previous record as the target. Update on every route change.
- **Overusing `LOCKED`.** The tool becomes unusable on pages that don't pass the value.
- **Unreadable `context` attribute.** Invalid JSON is ignored with an `asndop:` warning in the browser console; the previous context stays.

## Related docs

- [Context variables](https://asndop.com/en/docs/context-variables) — `docs_search("setContext context variables")`
- [Integrator quickstart](https://asndop.com/en/docs/quickstart)
- [Tools and actions](https://asndop.com/en/docs/tools-and-actions)
