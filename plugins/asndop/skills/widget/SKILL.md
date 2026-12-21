---
name: widget
description: Add the Asndop chat widget to a host web application — detect the framework (Vue, React, Angular, Nuxt, Next, plain HTML), load the widget script, place the asndop-chat tag, wire setLocale, setContext, asndop:session-required and clearSession, and check that the widget key and the app's origins are declared in Asndop. Finishes when the "Widget configured" and "Widget seen on the app" steps read DONE.
---

Description (fr) : ajouter le widget de chat Asndop à une application web hôte — repérer le framework (Vue, React, Angular, Nuxt, Next, HTML pur), charger le script du widget, placer la balise <asndop-chat>, brancher setLocale, setContext, asndop:session-required et clearSession, et vérifier que la clé du widget et les origines de l'application sont déclarées dans Asndop. Terminé quand les étapes « Widget configuré » et « Widget vu sur l'application » sont à Fait.

# Add the Asndop widget to a web application

## When to use this skill

Use this skill when the user wants the Asndop assistant to appear in their application — "add the Asndop chat to my app", "the widget doesn't show up", "the widget says my origin isn't allowed" — or when `onboarding` reports `WIDGET_CONFIGURED` or `WIDGET_SEEN` as missing. It writes the host-side code and checks the widget configuration in Asndop.

It covers the widget itself. Pair it with:

- `identity` for how the widget proves who the user is. The widget code below uses `userinfo-path` (mode `DECLARED_BY_HOST_PAGE`) as a starting point; `identity` replaces it with the mode the company chose.
- `context` to send the current screen and record to the assistant with `setContext`.
- `onboarding` to see the whole checklist.

## Before you start

- **Connect to the Asndop MCP server.** Use `asndop`, configured with the integration key, as described in `onboarding`. Call `whoami` for the company, `consoleUrl`, and `writeDomains`, then `integration_status` for the `offer`.
- **Know where the widget is served from.** The script is `<api_base>/widget/v1/asndop.js` and the tag's `api-base` is `<api_base>`: `https://api.asndop.com` in Cloud, the installation's public URL on-premises. On-premises, the licence must be active, or the widget refuses to open a session (see `on-premise`).
- **Get the public widget key and the origins.** Call `get_widget_integration`, `list_widget_keys`, and `list_origins`. The widget key (`gbw_pub_…`) is public: it can sit in front-end code and environment files. Or take it from `integration_prompt(step: "WIDGET_SEEN")`, which is filled with the company's key, origins, and languages.
- **Read the host app before you write.** Find the framework, the signed-in layout (the widget belongs to pages behind sign-in), the i18n library and the current locale, the router, the sign-out handler, and how environment variables reach the front end.

## Choose your method

1. **Asndop MCP server + edit the code** — read the widget configuration through the MCP server, then edit the host application. **Always prefer this.**
2. **Console + edit the code** — without a connected server, ask the user to read the public key and the origins in the console's **Widgets** menu (`/widgets`), on the widget's **Settings** tab (`/widgets/{widgetId}/reglages`), and tell you. A company with a single widget lands straight on its detail.

Asndop settings — a widget key, an origin, the appearance — are writes in the `widget` domain. Propose them, wait for a yes, and call the tool only if `whoami.writeDomains` contains `widget`. Otherwise give the console steps: **Widgets** menu, the widget's **Settings** tab, allowed origins.

## Step 1: Check the widget configuration in Asndop

1. `list_widget_keys` — at least one **active** key. If none, the user creates one on the widget's **Settings** tab, or you propose the write.
2. `list_origins` — every origin the app runs on must be declared, exactly: scheme, host, and port, without a path or trailing slash. For example `http://localhost:5173` for Vite dev, `http://localhost:3000` for Next or Nuxt dev, `http://localhost:4200` for Angular, plus each staging and production origin. Find them in the repo: dev server config, `.env*` files, deployment manifests, CORS settings. Declare only the origins the user confirms.
3. On-premises, every origin's domain must be covered by the licence's domains (see `on-premise`). The installation also reads `ASNDOP_WIDGET_ALLOWED_ORIGINS` at start-up.
4. Optional: `get_widget_theme` shows the name, colours, and welcome messages (the widget's **Theme** tab). Only change them if the user asks.

`WIDGET_CONFIGURED` turns `DONE` once a key is active and one origin is declared.

### Several widgets in one company

A company can run several widgets, for example one in its signed-in application and one, anonymous, on its public site. **Use one widget per application.** Each widget has its own key, origins, proof mode, public access, appearance, assistant, and licence. Assistants are shared: several widgets can use the same assistant (prompt, versions, enabled tools, context variables, model). Members, HTTP and host tools, OpenAPI sources, MCP servers, connectors, models, and data stay shared by the company.

In the console, the **Widgets** menu (`/widgets`) lists the widgets. Each widget's detail, `/widgets/{widgetId}/{tab}`, has the tabs **Settings** (`reglages`: key, origins, snippet, language), **Identity** (`identite`: proof mode, company keys for `HOST_BACKEND`, allowed paths), **Public access** (`acces-public`), **Theme** (`theme`: theme and logo), **Licence** (`licence`), and **Usage** (`consommation`). English pages carry the `/en/` prefix with the same segments. In French, the tabs read **Réglages**, **Identité**, **Accès public**, **Thème**, **Licence**, and **Consommation**: use these labels with a French-speaking user. With several widgets, a selector in the context bar (`?widget=`) switches the follow-up screens; it's hidden with a single widget. The old `/widget` and `/identite` addresses redirect to these tabs.

- Call `list_widgets` first. If it returns only the default widget, nothing changes: the tools above work as before.
- With several widgets, ask the user which application the widget is for, then pass that widget's `widgetId` to `list_widget_keys`, `list_origins`, `get_widget_theme`, `get_widget_integration`, `get_integration_status`, and the write tools. If you omit `widgetId`, the tools use the default widget.
- All of a widget's origins must belong to **one registrable domain** (for example `app.example.com` and `www.example.com`), with at most 5 origins by default. `localhost` and IP addresses used for development don't count. Refusals read `widget.origins_domain_mismatch` and `widget.origins_too_many`. Only the Asndop team can grant an exception. A different domain usually means a different widget.
- A widget without an active licence doesn't serve: conversations are refused with `subscription.expired`. A suspended widget answers `widget.suspended`. In Cloud, the user buys the new widget's licence in the console (the widget's **Licence** tab, or **Company > Plans**), or asks the Asndop team to activate it. On-premises, the signed licence sets how many widgets can serve (`license.widget_limit`).
- Creating, duplicating, suspending, or reactivating a widget is a console action (**Widgets** menu). Don't do it on the user's behalf.

### Public access of an anonymous widget

A widget for visitors without an account (proof mode `ANONYMOUS`, on its **Identity** tab) has its own guardrails on its **Public access** tab: ALTCHA when a session opens, message limits per IP per hour, per visitor per hour, per visitor per day, and per conversation, tool calls per turn, output-token cap, offered languages, contact link, and the widget's conversation retention (empty means the company's).

- They're saved at once and apply **without republishing the assistant**. The 24-hour counters and refusals shown on the tab are the widget's own.
- Read them with `get_widget_public_access`. Change them with `update_widget_public_access`, one setting at a time, after the user's yes. Both take an optional `widgetId` (the default widget otherwise). Retention is a privacy setting: the user sets it in the console.
- The `publicAccess` field of an assistant draft is no longer applied: never change public access through the assistant.
- Documentation search (`documentation_search`) is an enabled tool of the assistant (its **Enabled tools** tab), not a widget setting.

## Step 2: Add the widget to the host application

The widget is a web component. Every integration does the same five things:

1. Load the ES module script `<api_base>/widget/v1/asndop.js` once.
2. Place one `<asndop-chat>` in the signed-in layout, with `widget-key` and `api-base`, plus the identity attribute or call that `identity` sets (`userinfo-path` here).
   With `userinfo-path` (`DECLARED_BY_HOST_PAGE`), the route is called on the app's own origin with the user's cookies and must answer `200` with JSON carrying the stable user id in **`sub`** (the claim name set in the identity proof, `sub` by default — check `get_identity_proof`), plus optional `name` or `preferred_username` and `locale`; `401` when signed out. A route that answers `{ "id": … }` without `sub` leaves the widget on « The application could not be reached » and no session opens.
3. Call `setLocale(locale)` when the app's language changes (`fr`, `en`, `de`; without it, the widget follows `<html lang>`).
4. Call `setContext(object)` on navigation — see `context` for the variables.
5. Listen for `asndop:session-required` (`event.detail`: `{ reason, status }`, `reason` is `host_unauthenticated`, `host_redirect`, or `gbot_session_expired`) to start the app's own sign-in flow, without looping, and call `clearSession()` on sign-out.

Other methods: `open()`, `close()`, `toggle()`, `newConversation()`, `setSuggestions(list)`. Other events: `asndop:ready`, `asndop:opened`, `asndop:closed`, `asndop:error` (`detail.code`). Attributes: `lang`, `appearance` (`light`, `dark`, `auto`), `context` (JSON). Don't list them all from memory: `docs_search("quickstart widget attributes")` returns the current list.

Put the values in the app's front-end environment, one set per environment, so the widget can be turned off without a code change:

```dotenv
# Vite (Vue, React, plain Vite). Next: NEXT_PUBLIC_ASNDOP_…; Nuxt: NUXT_PUBLIC_ASNDOP_…; Angular: environment.ts
VITE_ASNDOP_ENABLED=true
VITE_ASNDOP_API_BASE=https://api.asndop.com
VITE_ASNDOP_WIDGET_KEY=gbw_pub_…
```

These are public values. Never put a company key (`gbk_…`), an integration key (`asi_…`), or an AI model key in a front-end variable.

Pick the section that matches the framework.

### Plain HTML

```html
<script type="module" src="https://api.asndop.com/widget/v1/asndop.js"></script>

<asndop-chat
  id="asndop-widget"
  widget-key="gbw_pub_…"
  api-base="https://api.asndop.com"
  userinfo-path="/rest/userinfo"
  appearance="auto"
></asndop-chat>

<script type="module">
  const widget = document.getElementById('asndop-widget')
  await customElements.whenDefined('asndop-chat')

  widget.setLocale(document.documentElement.lang || 'en')
  widget.setContext({ ecran: 'accueil' })

  widget.addEventListener('asndop:session-required', (event) => {
    if (event.detail?.reason !== 'gbot_session_expired') window.location.assign('/login')
  })

  document.getElementById('logout')?.addEventListener('click', () => widget.clearSession())
</script>
```

### Vue 3 (Vite)

Declare the custom element in `vite.config.ts`, or Vue looks for a component named `asndop-chat`:

```ts
vue({ template: { compilerOptions: { isCustomElement: (tag) => tag === 'asndop-chat' } } })
```

Then mount one component in the signed-in layout. The quickstart's full `AsndopWidget.vue` (script loading, `vue-i18n` locale, `vue-router` context) is the reference: `docs_search("Vue 3 example quickstart")`. Its core:

```vue
<script setup lang="ts">
import { onMounted, ref, watch } from 'vue'
import { useI18n } from 'vue-i18n'
import { useRoute } from 'vue-router'

interface AsndopChatElement extends HTMLElement {
  setLocale(locale: string): void
  setContext(context: Record<string, unknown> | null): void
  clearSession(): void
}

const enabled = import.meta.env.VITE_ASNDOP_ENABLED === 'true'
const apiBase = import.meta.env.VITE_ASNDOP_API_BASE as string
const widgetKey = import.meta.env.VITE_ASNDOP_WIDGET_KEY as string
const emit = defineEmits<{ sessionRequired: [] }>()

const { locale } = useI18n()
const route = useRoute()
const widget = ref<AsndopChatElement | null>(null)
const ready = ref(false)

onMounted(async () => {
  if (!enabled) return
  const src = `${apiBase}/widget/v1/asndop.js`
  if (!document.querySelector(`script[src="${src}"]`)) {
    const script = document.createElement('script')
    script.type = 'module'
    script.src = src
    document.head.appendChild(script)
  }
  await customElements.whenDefined('asndop-chat')
  ready.value = true
})

watch([widget, locale], () => widget.value?.setLocale(locale.value))
watch([widget, () => route.fullPath], () => widget.value?.setContext({ ecran: String(route.name ?? 'accueil') }))

defineExpose({ clearSession: () => widget.value?.clearSession() })
</script>

<template>
  <asndop-chat
    v-if="enabled && ready"
    ref="widget"
    :widget-key="widgetKey"
    :api-base="apiBase"
    userinfo-path="/rest/userinfo"
    :lang="locale"
    @asndop:session-required="emit('sessionRequired')"
  />
</template>
```

### Nuxt 3

Mark the tag as a custom element in `nuxt.config.ts`, and expose the public values through `runtimeConfig.public`:

```ts
export default defineNuxtConfig({
  vue: { compilerOptions: { isCustomElement: (tag) => tag === 'asndop-chat' } },
  runtimeConfig: {
    public: { asndopEnabled: false, asndopApiBase: 'https://api.asndop.com', asndopWidgetKey: '' },
  },
})
```

The widget only runs in the browser. Use the Vue component above as `components/AsndopWidget.client.vue` (the `.client` suffix keeps it out of server rendering), read the values with `useRuntimeConfig().public` instead of `import.meta.env`, and the locale from `@nuxtjs/i18n` (`useI18n().locale`). Mount it in the signed-in layout.

### React 18 and 19 (Vite or CRA)

React 19 passes properties and custom events to custom elements, but a ref works in both versions:

```tsx
import { useEffect, useRef, useState } from 'react'

type AsndopChatElement = HTMLElement & {
  setLocale(locale: string): void
  setContext(context: Record<string, unknown> | null): void
  clearSession(): void
}

declare module 'react' {
  namespace JSX {
    interface IntrinsicElements {
      'asndop-chat': React.DetailedHTMLProps<React.HTMLAttributes<HTMLElement>, HTMLElement> & {
        'widget-key'?: string
        'api-base'?: string
        'userinfo-path'?: string
        lang?: string
        appearance?: 'light' | 'dark' | 'auto'
      }
    }
  }
}

const apiBase = import.meta.env.VITE_ASNDOP_API_BASE as string
const widgetKey = import.meta.env.VITE_ASNDOP_WIDGET_KEY as string
const enabled = import.meta.env.VITE_ASNDOP_ENABLED === 'true'

export function AsndopWidget(props: { locale: string; screen: string; onSessionRequired: () => void }) {
  const ref = useRef<AsndopChatElement>(null)
  const [ready, setReady] = useState(false)

  useEffect(() => {
    if (!enabled) return
    const src = `${apiBase}/widget/v1/asndop.js`
    if (!document.querySelector(`script[src="${src}"]`)) {
      const script = Object.assign(document.createElement('script'), { type: 'module', src })
      document.head.appendChild(script)
    }
    customElements.whenDefined('asndop-chat').then(() => setReady(true))
  }, [])

  useEffect(() => ref.current?.setLocale(props.locale), [ready, props.locale])
  useEffect(() => ref.current?.setContext({ ecran: props.screen }), [ready, props.screen])

  useEffect(() => {
    const element = ref.current
    if (!element) return
    const listener = (event: Event) => {
      if ((event as CustomEvent<{ reason: string }>).detail?.reason !== 'gbot_session_expired') props.onSessionRequired()
    }
    element.addEventListener('asndop:session-required', listener)
    return () => element.removeEventListener('asndop:session-required', listener)
  }, [ready, props.onSessionRequired])

  if (!enabled || !ready) return null
  return <asndop-chat ref={ref} widget-key={widgetKey} api-base={apiBase} userinfo-path="/rest/userinfo" lang={props.locale} />
}
```

Call `clearSession()` from the sign-out handler, through a ref or `document.querySelector('asndop-chat')?.clearSession()`. With React Router, derive `screen` from `useLocation()` or the matched route.

### Next.js (App Router)

The widget is browser-only: put it in a client component, mounted from the signed-in layout. Reuse the React component above with these changes:

- add `'use client'` at the top of the file;
- read `process.env.NEXT_PUBLIC_ASNDOP_API_BASE`, `NEXT_PUBLIC_ASNDOP_WIDGET_KEY`, and `NEXT_PUBLIC_ASNDOP_ENABLED`;
- derive `screen` from `usePathname()`, and the locale from the app's i18n (`next-intl`'s `useLocale()`, or the `[locale]` segment).

Keep the script injection in `useEffect` as above rather than `next/script`, so it only loads on signed-in pages. With the Pages Router, the same component works; load it with `dynamic(() => import('…'), { ssr: false })`.

### Angular

Load the script once in `src/index.html` (or inject it from a service like the examples above, to keep it behind sign-in):

```html
<script type="module" src="https://api.asndop.com/widget/v1/asndop.js"></script>
```

Allow the custom element in the component that hosts it, and drive it through a `ViewChild`:

```ts
import { AfterViewInit, Component, CUSTOM_ELEMENTS_SCHEMA, ElementRef, ViewChild, inject } from '@angular/core'
import { NavigationEnd, Router } from '@angular/router'
import { filter } from 'rxjs'
import { environment } from '../environments/environment'

type AsndopChatElement = HTMLElement & {
  setLocale(locale: string): void
  setContext(context: Record<string, unknown> | null): void
  clearSession(): void
}

@Component({
  selector: 'app-asndop-widget',
  standalone: true,
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  template: `
    <asndop-chat
      #widget
      [attr.widget-key]="widgetKey"
      [attr.api-base]="apiBase"
      userinfo-path="/rest/userinfo"
      (asndop:session-required)="onSessionRequired($event)"
    ></asndop-chat>
  `,
})
export class AsndopWidgetComponent implements AfterViewInit {
  @ViewChild('widget') widget!: ElementRef<AsndopChatElement>
  readonly widgetKey = environment.asndopWidgetKey
  readonly apiBase = environment.asndopApiBase
  private readonly router = inject(Router)

  async ngAfterViewInit() {
    await customElements.whenDefined('asndop-chat')
    this.widget.nativeElement.setLocale(document.documentElement.lang || 'en')
    this.router.events.pipe(filter((event) => event instanceof NavigationEnd)).subscribe(() => {
      this.widget.nativeElement.setContext({ ecran: this.router.url.split('?')[0] })
    })
  }

  onSessionRequired(event: Event) {
    if ((event as CustomEvent<{ reason: string }>).detail?.reason !== 'gbot_session_expired') {
      this.router.navigateByUrl('/login')
    }
  }

  clearSession() {
    this.widget.nativeElement.clearSession()
  }
}
```

With `@ngx-translate` or Angular i18n, call `setLocale` when the language changes. In an NgModule app, add `CUSTOM_ELEMENTS_SCHEMA` to the module's `schemas`.

## Step 3: See the widget on the app

1. Start the app on a declared origin and sign in.
2. Open a page that carries the widget. The launcher appears; opening the panel opens a session.
3. If the browser console shows an error, read its code: an origin refusal (`403`) means the exact origin isn't declared; `session.widget_key_invalid` means the key is wrong or revoked; `host.unreachable` or a `401` on `userinfo-path` belongs to `identity`; on-premises, `license.inactive` belongs to `on-premise`.
4. Re-run `get_integration_status` with the widget's `widgetId`. `WIDGET_SEEN` turns `DONE` once one session has opened from a declared origin.

## Done when

`get_integration_status` for the widget's `widgetId` shows `WIDGET_CONFIGURED` and `WIDGET_SEEN` as `DONE`. Then point to `identity` if `IDENTITY_PROVEN` is missing.

## Guardrails

- **Never write to Asndop without the user's explicit yes** — no widget key, origin, or appearance change. Name the tool and the value first; one change at a time. Without the `widget` grant, give the console steps.
- **Declare only origins the user confirms**, never a wildcard, never someone else's domain.
- **Never put a secret in front-end code or a versioned file.** Only the public widget key (`gbw_pub_…`) belongs in the browser.
- **One widget per page.** Mount `<asndop-chat>` once in the signed-in layout, not in each page.
- **One widget per application, and the right widget's key.** With several widgets, each application gets the key of its own widget, never another widget's key.
- **Don't recopy the documentation.** Use `docs_search` for attributes, methods, and events; link the quickstart.

## Common pitfalls

- **The framework treats `<asndop-chat>` as a component.** Vue and Nuxt need `isCustomElement`; Angular needs `CUSTOM_ELEMENTS_SCHEMA`. Otherwise the build warns and the tag is dropped or rendered empty.
- **Calling methods before the element is defined.** Wait for `customElements.whenDefined('asndop-chat')` before `setLocale` or `setContext`.
- **Rendering the widget on the server.** Nuxt and Next render on the server, where `customElements` doesn't exist. Keep the widget in a client-only component.
- **Origin mismatch.** `http://localhost:5173` and `http://127.0.0.1:5173` are different origins, and so are `https://app.example.com` and `https://www.app.example.com`.
- **A login loop.** Don't redirect on `reason: 'gbot_session_expired'` (the widget renews its own session), and don't redirect again while a sign-in is already in progress.
- **Forgetting `clearSession()` on sign-out.** The next user on the same browser would see the previous session until it expires.
- **On-premises: loading the script from `api.asndop.com`.** The installation serves its own widget at `<installation URL>/widget/v1/asndop.js`.

## Related docs

- [Integrator quickstart](https://asndop.com/en/docs/quickstart) — `docs_search("quickstart")`
- [Get started with Cloud](https://asndop.com/en/docs/cloud-get-started)
- [Identity and proof](https://asndop.com/en/docs/identity-and-proof)
- [Context variables](https://asndop.com/en/docs/context-variables)
- [On-premises installation](https://asndop.com/en/docs/on-premises-installation), step 6
