---
name: go-live
description: Take an Asndop integration to production — check the first real conversation, the published assistant version and the widget on production origins, review the plan (Cloud) or paid licence (on-premises), quotas and alerts, conversation retention and support access, then run a real-conditions acceptance with the user. Finishes when "First real conversation" and "In production" read DONE.
---

Description (fr) : mettre une intégration Asndop en production — vérifier la première conversation réelle, la version publiée de l'assistant et le widget sur les origines de production, passer en revue le forfait (Cloud) ou la licence payante (sur site), les quotas et alertes, la conservation des conversations et les accès du support, puis mener une recette en conditions réelles avec l'utilisateur. Terminé quand les étapes « Première conversation réelle » et « En production » sont à Fait.

# Go live with Asndop

## When to use this skill

Use this skill when the integration works in tests and the user wants real users on it — "are we ready for production?", "what happens when we reach the quota?", "how do we pay for a plan?" — or when `onboarding` reports `FIRST_CHAT` or `PRODUCTION` as missing. It checks what Asndop can see, reviews the business settings with the user, and leaves every payment and privacy decision to them.

Run `onboarding` first: every earlier step should be done. This skill doesn't replace `testing`.

## Before you start

- **Connect to the Asndop MCP server** (`asndop`, configured with the integration key, see `onboarding`). Call `whoami` and `integration_status` for the `offer`. On-premises, the installation and the Cloud company account each see part of the picture (see `on-premise`).
- **Know what's never writable here.** Plans, quotes, payments, licences, members, AI keys, conversation retention, and end-user erasure are never changed through the MCP server. You read them and guide the user in the console.

## Choose your method

1. **Asndop MCP server + console** — read the state through the MCP server; the user acts in the console. **Always prefer this.**
2. **Console only** — without a connected server, walk the user through the screens named below.

## Step 1: Pre-flight check (read-only)

| Check | Tool | Ready when |
| --- | --- | --- |
| Published assistant version | `get_assistant`, `list_assistant_versions` | The version tested in `testing` is the published one |
| Active tools | `list_tool_bindings` | Only the tools the user approved are active |
| Widget on production | `list_widgets`, then `list_widget_keys`, `list_origins`, `get_widget_integration` with each `widgetId` | Each application has its own widget, its production origins are declared, and its production build uses that widget's key and `api-base` |
| Public access | `get_widget_public_access` (`widgetId`) | For an anonymous widget, ALTCHA, limits, output-token cap, and contact link fit the public traffic |
| Identity | `get_identity_proof` | A verified mode for server-called tools (see `identity`) |
| AI model | `list_llm_models`, `integration_status` (`LLM_KEY`) | The company's own key is tested; Cloud free credit doesn't last |
| Quotas | `get_company_usage`, `get_company_usage_quota` | The monthly volume fits the expected traffic |
| Retention | `preview_conversation_retention`, `get_widget_public_access` | The user has chosen how long conversations are kept, for the company and, if needed, per widget |
| Support access | `list_support_access_grants`, `list_support_access_requests` | No grant left open by mistake |

If the codebase is open, check the production build: the widget's environment variables for the production environment (`…_ASNDOP_ENABLED=true`, key, `api-base`), and that no secret is in front-end code.

## Step 2: First real conversation (`FIRST_CHAT`)

1. Ask the user to have a real conversation from the application, on a declared origin, with a real signed-in account, or to let a pilot user have one.
2. Remind them that a real chat is counted: in Cloud, on the free credit or the plan (a chat covers up to 20 messages; each user message, model answer, and tool call is one message); on-premises, in the monthly usage statement.
3. The conversation appears in the console's **Conversations** screen. Re-run `integration_status`: `FIRST_CHAT` turns `DONE` with one counted chat.

## Step 3: Plan or paid licence (`PRODUCTION`)

The user decides and pays. Never do it for them.

**Cloud.** A plan sets a monthly volume of chats and a duration: monthly, quarterly (−5%), or annual (−15%). It never covers AI model consumption, which runs on the company's own key. In the console, **Company > Plans** (`/compagnie/forfaits`): calculate the plan, approve the quote (valid 30 days), complete the billing details, then pay the pro forma by bank transfer or card. The plan activates on payment, and the final invoice follows. Each widget has its own licence: the widget's **Licence** tab (**Widgets** menu) shows it. `get_company_subscription`, `list_company_quotes`, `list_company_proformas`, and `list_company_invoices` show where they are. The Cloud trial lasts 14 days; after that, a plan is required.

**On-premises.** A paid licence comes from the Cloud company account: the plan produces the licence, which the user then installs and activates (see `on-premise`). `list_company_licenses` in the Cloud and the installation's **License** screen show it.

Re-run `integration_status`: `PRODUCTION` turns `DONE` with a paid plan (`PAID_PLAN_ACTIVE`) or a paid licence (`PAID_LICENSE_ACTIVE`).

## Step 4: Review limits and alerts with the user

- **Quota**: alerts go out at 80% and 100% of the monthly volume. At 100%, everything stops, including conversations in progress, and the widget shows a neutral message. Service resumes once a top-up (batches of 500 chats, at the plan's unit price, valid until the end of the month) or a new plan is paid. There's never a surprise invoice. Make sure the alert recipients are the right people.
- **AI costs**: they're billed by the AI provider on the company's key. Suggest a spending limit on the provider's side.
- **Retention**: `preview_conversation_retention` shows what the current setting would delete. The user sets retention in the console, for the company and, on a widget's **Public access** tab, for that widget (empty means the company's), and handles end-user erasure requests there too; these are privacy settings, never changed through the MCP server.
- **Support access**: Asndop support only reads conversations or changes security settings under a time-limited grant from an `ADMIN`. Review open grants.

## Step 5: Real-conditions acceptance

Agree with the user on a short acceptance run in production, with real accounts and real data:

1. The scenarios from `testing`, now with real writes after confirmation, on a test record the user chooses.
2. Sign-out and sign-in again: the widget asks to reconnect (`asndop:session-required`) and the session is cleared.
3. Language switch, mobile layout, and each production origin.
4. A forbidden request: the host's API refuses, and the assistant says so.

Write down what passed and what didn't. Fix one thing at a time with the matching skill.

## Done when

`integration_status` shows `FIRST_CHAT` and `PRODUCTION` as `DONE`, `complete` is `true`, and the user has signed off the acceptance run.

## Guardrails

- **Never subscribe, pay, accept a quote, change retention, erase data, or grant support access for the user.** Show where and let them do it.
- **Never write to Asndop without the user's explicit yes**, even when a domain is granted.
- **Never ask for or print a secret**, and never paste real personal data into the chat.
- **Don't switch the production widget on before** the published version, identity mode, and tools have passed `testing`.
- **Use `docs_search` from `asndop-docs`** (public, no key) for current prices, limits, and plan rules: they change, and they differ by offer.

## Common pitfalls

- **Going live on the free credit.** In Cloud, the credit runs out and the trial ends after 14 days; then the assistant stops until a key and a plan are in place.
- **Production origins not declared.** The widget works in staging and is refused in production.
- **Publishing an untested draft.** Publish the version that passed `testing`.
- **Quota sized on tests.** Tests aren't counted; size the plan on expected real traffic.
- **On-premises: paying without installing the new licence.** `PRODUCTION` reads the licence active on the installation.

## Related docs

- [Get started with Cloud](https://asndop.com/en/docs/cloud-get-started) — plans, quotas, first chat
- [Cloud pricing](https://asndop.com/en/cloud/pricing)
- [Licence and updates](https://asndop.com/en/docs/licence-and-updates)
- [Cloud security](https://asndop.com/en/docs/cloud-security) and [Cloud data](https://asndop.com/en/cloud/data)
- `docs_search("plan quota alerts")`
