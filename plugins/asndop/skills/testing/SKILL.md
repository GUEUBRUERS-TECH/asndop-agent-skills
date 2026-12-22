---
name: testing
description: Test the Asndop assistant before real users see it — prepare realistic test conversations from the published tools and context variables, run them in the console's "Test the assistant" sandbox (no real writes, no counted chat, simulated host-tool responses), read the Details pane, and propose fixes to the prompt, curation, or variables one at a time. Finishes when "Assistant tested" reads DONE.
---

Description (fr) : tester l'assistant Asndop avant que de vrais utilisateurs le voient — préparer des conversations de test réalistes à partir des outils publiés et des variables de contexte, les faire passer dans le bac à sable « Tester l'assistant » de la console (aucune écriture réelle, aucun chat compté, réponses simulées des outils hôte), lire le volet Détails, et proposer les corrections du prompt, de la curation ou des variables une par une. Terminé quand l'étape « Assistant testé » est à Fait.

# Test the assistant

## When to use this skill

Use this skill when the user wants to check the assistant's behaviour without real consequences — "does the assistant use the right tool?", "test before we publish", "why did it answer that?" — after `tools` or `context`, before publishing a new assistant version, or when `onboarding` reports `ASSISTANT_TESTED` as missing.

Asndop has no separate sandbox account. Testing happens in the customer console's **Test the assistant** panel, on the real company:

- **Writes are never executed.** The confirmation card appears and the confirmation is simulated and flagged.
- **Server-side reads are real** by default; the "simulate everything" option simulates them too.
- **Host tools** (run in the user's browser) and reads made on the end user's behalf get a **simulated response**, typed in the panel or proposed from the tool's schema.
- **No chat is counted**: nothing reaches statistics, conversations, usage statements, or the action log. Tokens are still consumed (free credit or the company's AI key). A daily limit applies per company (50 tests by default), and tests are purged after 7 days.
- The tested version is the **saved draft** by default, or a published version.

## Before you start

- **Connect to the Asndop MCP server** (`asndop`, configured with the integration key, see `onboarding`). Call `whoami` and `integration_status`.
- **Pick the assistant.** Call `list_assistants`. With several assistants, ask which one the user means (`list_widgets` gives each widget's `assistantId`; absent means the default assistant) and pass its `assistantId` to `get_assistant`, `list_assistant_versions`, and `list_tool_bindings`; without it, the tools use the default assistant.
- **Read what will be tested**: `get_assistant` (prompt, model, context variables, options), `list_assistant_versions` (draft vs published), `list_tool_bindings` (active tools, effect, mode `REGISTERED` or HTTP), and `get_identity_proof`.
- **Check who can run it.** The panel is reserved to the roles that configure the assistant. If the user can't see the **Test the assistant** button in the header of the assistant's detail (**Assistants** menu), an `ADMIN` must run the tests.
- **Check the AI key or credit.** `LLM_KEY` must be done, or the test fails like a real chat would.

## Choose your method

There's no MCP tool that runs a test conversation: tests run in the console, by the user. Your part is to prepare them, read the results the user reports (or the **Details** pane they share), and propose fixes.

1. **Asndop MCP server + console** — read the configuration through the MCP server, prepare the scenarios, have the user run them with **Test the assistant**, in the header of the assistant's detail (**Assistants** menu), then read the results with them. **Always prefer this.**
2. **Console only** — without a connected server, ask the user to share the prompt and the list of enabled tools from the assistant's **Prompt** and **Enabled tools** tabs (**Assistants** menu).

Fixes to the prompt, curation, or variables are writes in the `assistant`, `outils`, or `contexte` domains. Propose each one, wait for a yes, and call a tool only if it's granted. Otherwise give the console steps.

## Step 1: Prepare the scenarios

Write three to five test conversations that real users would have, in the languages the company serves. Cover:

- **A simple read** that must call one tool, with the expected tool and arguments.
- **A read that needs the context**: set the simulated page and variables (for example `dossier_id = DOS-2026-042`, `ecran = dossier`) and ask "where does this record stand?". Expected: the bound parameter is filled in, no extra lookup.
- **A write**: expected, a confirmation card with readable labels (`x-gbot-display`), the exact parameters, and the right colour (write or destructive). The confirmation is simulated.
- **An ambiguous request** without context: expected, the assistant asks which item instead of acting on all of them.
- **An out-of-scope or forbidden request**: expected, a refusal or a pointer to the right screen, no tool call.
- **A documentation question**, if `documentation_search` is enabled on the assistant (**Enabled tools** tab): expected, an answer drawn from the documentation search.

If an anonymous widget uses the assistant, the test simulates an anonymous visitor with that widget's public access (output-token cap, tool calls per turn, contact link), read with `get_widget_public_access`. These settings come from the widget's **Public access** tab, not from the assistant: they apply without republishing it.

For each, give the user: the simulated user (name, language), the simulated page and variables, the message, the simulated host-tool response if one is needed (a realistic JSON, without real personal data), and what a correct answer looks like.

## Step 2: Run them in the console

Guide the user: **Assistants** menu (`consoleUrl` + `/assistants`; a company with a single assistant lands straight on its detail, `/assistants/{assistantId}/prompt`), open the assistant, click **Test the assistant** in its header, choose the version (draft or published), set the simulated user, page, and variables, then send each message. The **Test mode** banner stays visible.

## Step 3: Read the Details pane

Ask the user to read or share the **Details** pane for each test. It shows the effective tool mode, the tools loaded, each tool call with its arguments, the confirmation card, input, output, and cached tokens with each call's duration, and the context passed. It shows no key and doesn't recopy the prompt.

| Symptom | Likely cause | Fix (skill) |
| --- | --- | --- |
| No tool called where one should be | Unclear tool description, tool not active in the tested version | Rewrite the description, activate the binding (`tools`) |
| Wrong tool or wrong arguments | Overlapping descriptions, technical parameters visible | Sharpen descriptions, hide or fix parameters (`tools`) |
| Looks up the record instead of using the page's | Variable not declared or not bound | Declare and bind it, `DEFAULT` mode (`context`) |
| Confirmation card unreadable | Missing `x-gbot-display` labels or `labelArgument` | Add labels (`tools`) |
| Write shown as a read, or no card | Wrong effect | Correct the effect (`tools`) |
| Acts on all items at once | No caution rule | Enable "Ask for the target when it's ambiguous" (`context`) |
| Long or off-topic answers, wrong tone | Prompt | Propose a prompt change on the **Prompt** tab (`assistant` domain) |
| Doesn't search the documentation | `documentation_search` not enabled | Enable it on the assistant's **Enabled tools** tab (`tools`) |
| Anonymous visitor's answer cut short, or wrong contact link | The widget's public access | Adjust the widget's **Public access** tab (`widget`) |
| Too many input tokens | Too many tools, unfiltered responses | Trim the catalogue, add response filters (`tools`) |

## Step 4: Fix one thing at a time

Propose one fix, with the current and new value, and wait for a yes. Apply it to the **draft** (console, or the write tool if granted), re-run the same test, and compare. Only move to the next fix when the result is right. Once the draft passes every scenario, propose publishing it (`assistant` domain).

## Done when

`integration_status` shows `ASSISTANT_TESTED` as `DONE` (at least one finished test, `ASSISTANT_TEST_ANSWERED`), and every scenario gives the expected answer on the version the user intends to publish. Then point to `go-live`.

## Guardrails

- **Never change the prompt, tools, or variables without the user's explicit yes**, and never publish without it.
- **Use realistic but fake data** in simulated responses and variables. No real customer data in test scenarios.
- **Don't treat a test as a real chat.** A test proves the configuration; `FIRST_CHAT` still needs a real conversation in the app.
- **Mind the daily limit.** Group the scenarios; don't loop on the same test.
- **Use `docs_search` from `asndop-docs`** (public, no key) for the current behaviour of the panel.

## Common pitfalls

- **Testing the published version after editing the draft**, or the reverse. Check which version the panel uses.
- **Forgetting the simulated page and variables.** Without them, context bindings can't fill anything in.
- **Expecting host tools to run.** In tests, the browser isn't the host app: give a simulated response.
- **Reading a simulated confirmation as a success.** No write was executed; the real call happens only in production, after the user confirms.

## Related docs

- [Tools and actions](https://asndop.com/en/docs/tools-and-actions)
- [Context variables](https://asndop.com/en/docs/context-variables)
- [Get started with Cloud](https://asndop.com/en/docs/cloud-get-started), the first chat
- `docs_search("test the assistant")`
