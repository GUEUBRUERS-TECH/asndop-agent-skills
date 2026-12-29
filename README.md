# Asndop agent skills

Claude Code plugin to integrate the [Asndop](https://asndop.com) assistant into your application, in Cloud or on-premises. Each skill guides Claude Code through one integration task. The plugin also connects your company's Asndop MCP server, which reads your integration checklist and your configuration.

The plugin guides your coding agent: it writes code in your application with your agreement, and it never changes your Asndop configuration without your explicit yes.

## Install

```bash
claude plugin marketplace add GUEUBRUERS-TECH/asndop-agent-skills
claude plugin install asndop@asndop-agent-skills
```

Then start with the audit:

```text
/asndop:onboarding
```

The console's **Integration** page gives you a ready-to-paste prompt for each step, filled with your company's values.

## Configure

After `claude plugin install`, Claude Code lists the options still to set. Set them, and change them later, with `/plugin configure asndop@asndop-agent-skills` in Claude Code (verified with Claude Code 2.1.281: the key is masked in the form and stored outside `settings.json`).

| Option | Required | Value |
| --- | --- | --- |
| `api_base` | Yes | Root URL of the Asndop API, without a trailing slash. Cloud: `https://api.asndop.com` (default). On-premises: your installation's public URL (`ASNDOP_PUBLIC_URL`). |
| `integration_key` | For the company's checklist and tools (asked by Claude Code) | Integration key (`asi_…`). An `ADMIN` creates it in the console's **Connectors** screen; it's shown once. Claude Code asks for it in the plugin configuration and stores it in your system's secure storage, never in `settings.json` nor in the conversation. To set or change it: `/plugin configure asndop@asndop-agent-skills` in Claude Code. |

The plugin declares two MCP servers:

- `asndop-docs`, on `<api_base>/mcp/docs/v1`, **public and without a key**: `docs_search` and `integration_guide` (the generic guide of each integration step). You can ask Claude Code about Asndop's documentation right after installing the plugin, without an account or a key.
- `asndop`, on `<api_base>/mcp/v1`, authenticated by the integration key: your company's checklist, configuration and tools. Never paste the key into a conversation; if it happens, revoke it in **Connectors** and create a new one.

Every connection starts **read-only**. An `ADMIN` grants writes per domain (`widget`, `identite`, `outils`, `contexte`, `assistant`, `connaissances`) in the **Connectors** screen, and can revoke them at any time. Members, AI model keys, billing, licences, and privacy settings are never writable through the MCP server.

## On-premises without Internet access

Copy this repository (or the `plugins/asndop` folder) to the machine, then load the plugin from the folder:

```bash
claude --plugin-dir /path/to/asndop-agent-skills/plugins/asndop
```

Set `api_base` to your installation's URL. Both servers are served by the installation; `docs_search` uses the documentation embedded in the installation when `asndop.com` can't be reached.

## Skills

| Skill | What it does |
| --- | --- |
| `/asndop:onboarding` | Audits the integration checklist: done, missing, or can't tell, with console links and the prompt for each step. Start here. |
| `/asndop:widget` | Adds the `<asndop-chat>` widget to Vue, React, Angular, Nuxt, Next, or plain HTML, with `setLocale`, `setContext`, `asndop:session-required`, and `clearSession`. Checks the key and origins of each application's widget, and the public access of an anonymous widget. |
| `/asndop:identity` | Chooses one of the five identity proof modes and writes the host code: `userinfo` route, token handed to the widget, or server-side session opening. |
| `/asndop:tools` | Imports your OpenAPI contract, proposes the curation (effects, `x-gbot-display` labels, hidden parameters, filters), or registers host tools in the browser. |
| `/asndop:context` | Declares context variables and wires `setContext` screen by screen. |
| `/asndop:knowledge` | Creates knowledge base collections, writes or imports Markdown documents (console, MCP, or a CI's integration key), checks indexing, and turns `search_knowledge` on for the assistant. |
| `/asndop:testing` | Prepares test conversations for "Test the assistant" (no real writes, no counted chat) and reads the results. |
| `/asndop:on-premise` | Installation with Docker Compose, cosign check, licence activation, DNS-proven domains, updates, and monthly statement. |
| `/asndop:go-live` | First real chat, plan or paid licence, quotas, alerts, retention, and real-conditions acceptance. |

## Documentation

- [Integrate with Claude Code](https://asndop.com/en/docs/integrate-with-claude-code)
- [Integrator quickstart](https://asndop.com/en/docs/quickstart)
- [Identity and proof](https://asndop.com/en/docs/identity-and-proof)
- [Tools and actions](https://asndop.com/en/docs/tools-and-actions)
- [Context variables](https://asndop.com/en/docs/context-variables)
- [Knowledge base](https://asndop.com/en/docs/knowledge-base)
- [On-premises installation](https://asndop.com/en/docs/on-premises-installation)

---

## Résumé en français

Plugin Claude Code pour intégrer l'assistant [Asndop](https://asndop.com) dans votre application, en Cloud ou sur site. Chaque skill guide Claude Code pour une tâche d'intégration. Le plugin branche aussi le serveur MCP Asndop de votre compagnie, qui lit votre checklist d'intégration et votre configuration. Il n'écrit jamais rien dans Asndop sans votre accord explicite.

- **Installation** : `claude plugin marketplace add GUEUBRUERS-TECH/asndop-agent-skills`, puis `claude plugin install asndop@asndop-agent-skills`, puis `/asndop:onboarding` pour l'audit fait / manquant / indéterminable.
- **Configuration** : `api_base` (`https://api.asndop.com` en Cloud, l'URL publique de l'installation sur site) ; `integration_key` (facultative pour la documentation ; clé `asi_…` créée par un ADMIN dans l'écran Connecteurs, demandée par Claude Code dans la configuration du plugin et conservée dans le stockage sécurisé du système ; pour la saisir ou la changer : `/plugin configure asndop@asndop-agent-skills` dans Claude Code). Ne jamais la coller dans une conversation : si c'est arrivé, la révoquer et en créer une autre.
- **Deux serveurs MCP** : `asndop-docs` sur `<api_base>/mcp/docs/v1`, public et sans clé (`docs_search`, `integration_guide`) : on interroge la documentation dès l'installation, sans compte ni clé ; `asndop` sur `<api_base>/mcp/v1`, authentifié par la clé d'intégration, pour la checklist et les outils de la compagnie.
- **Lecture par défaut** : un ADMIN accorde l'écriture par domaine (`widget`, `identite`, `outils`, `contexte`, `assistant`, `connaissances`) dans l'écran Connecteurs. Jamais d'écriture sur les membres, les clés du modèle IA, la facturation, les licences et la confidentialité.
- **Sur site sans Internet** : `claude --plugin-dir <dossier>/plugins/asndop`, avec `api_base` égal à l'URL de l'installation.
- **Skills** : `onboarding` (audit), `widget`, `identity`, `tools`, `context`, `knowledge` (base de connaissances Markdown), `testing`, `on-premise`, `go-live`.
- **Documentation** : [Intégrer avec Claude Code](https://asndop.com/docs/integrer-avec-claude-code).
