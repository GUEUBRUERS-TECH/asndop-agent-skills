---
name: knowledge
description: Give the Asndop assistant answers sourced from the company's own Markdown documents — create or choose a collection, write or import documents through the console, the Asndop MCP server (domain `connaissances`), or an integration key from a CI pipeline, check their indexing status, then turn `search_knowledge` on for the assistant and pick its collections. No checklist step of its own; pair it with `tools` (actions) and `testing`.
---

Description (fr) : donner à l'assistant Asndop des réponses sourcées à partir des propres documents Markdown de la compagnie — créer ou choisir une collection, écrire ou importer des documents par la console, le serveur MCP Asndop (domaine `connaissances`) ou une clé d'intégration depuis une CI, vérifier leur statut d'indexation, puis activer `search_knowledge` pour l'assistant et choisir ses collections. Sans étape de checklist propre ; à associer à `tools` (actions) et `testing`.

# Give the assistant a knowledge base

## When to use this skill

Use this skill when the assistant should answer from the company's own written content — "the assistant should know our refund policy", "load our FAQ into Asndop", "sync our docs repo into the assistant on every deploy" — or when the user wants the assistant to stop guessing and cite a source instead. It covers collections and Markdown documents, the two ways to push them, the indexing status, and turning the internal `search_knowledge` tool on for the assistant.

The knowledge base has no `integration_status` checklist step of its own, like context variables. Pair it with:

- `tools`: tools act on the host application's live data; the knowledge base answers from static Markdown written once. Use both together when some questions need a live lookup and others a documented answer.
- `context`: a `collectionId` picked from context can scope which collection the user is in, but `search_knowledge` itself takes no argument beyond the query — the assistant always searches its configured collections.
- `testing`: always try a few real questions in "Test the assistant" after adding or changing documents, before counting on them in production.

## Before you start

- **Connect to the Asndop MCP server** (`asndop`, configured with the integration key, see `onboarding`). Call `whoami` (note `writeDomains`) and `get_assistant` (its `knowledgeEnabled` and `knowledgeCollectionIds`).
- **Pick the assistant.** Call `list_assistants`. With several assistants, ask which one serves the application (`list_widgets` gives each widget's `assistantId`) and pass it to `get_assistant`; without it, the default assistant is used. The knowledge base belongs to the company; each assistant chooses which collections it searches.
- **Read what exists.** `list_knowledge_collections` (name, description, document count), then `list_knowledge_documents(collectionId)` for a collection's documents (title, locale, status, `updatedAt`). A document's status is `PENDING` (just written, indexing not finished), `INDEXED`, or `FAILED` (with a reason).
- **Markdown only, for now.** No PDF, Word, scraped page, or dynamic content — only documents written or imported as Markdown. If the user's source is something else, suggest converting it to Markdown first.
- **Elasticsearch-dependent, on-premises.** The on-premises installation needs its optional Elasticsearch service for the knowledge base to work at all; without it, `create_knowledge_collection` and the others answer `409` `knowledge.unavailable`. Point to `on-premise` and the installation's Compose.

## Choose your method

1. **Asndop MCP server, domain `connaissances`** — read and write collections and documents directly through `asndop`, for a handful of documents authored or pasted during the conversation. **Prefer this for one-off or small batches.**
2. **Console** — without the domain granted, the user writes or imports in the **Knowledge** screen's Markdown editor (with preview) or **Import** button.
3. **Integration API from a CI** — for a whole repository of Markdown kept in sync automatically on every deploy (documentation sites, a `docs/` folder, a wiki exported to Markdown). This uses a **separate** integration key, created by the user for the CI and stored as its own secret — never the key configured in this plugin, which Claude Code keeps in secure storage and never shows you. Don't ask for it; write the script and the workflow step, and tell the user which secrets to create.

Creating, changing, or deleting a collection or a document is a write in the `connaissances` domain; turning `search_knowledge` on and choosing collections is a write in `assistant` (it's part of the assistant's configuration, published with its version). Propose each change, wait for a yes, and call a tool only if `whoami.writeDomains` grants it. Otherwise give the console steps.

### MCP tools (domain `connaissances` for writes)

| Tool | Effect | Notes |
|---|---|---|
| `list_knowledge_collections` | read | sorted by name, with each collection's document count |
| `create_knowledge_collection` | write | `name` (unique in the company), `description` (optional) |
| `get_knowledge_collection` | read | |
| `update_knowledge_collection` | write | renames or changes the description only |
| `delete_knowledge_collection` | write | removes the collection, its documents, and their chunks in Elasticsearch |
| `list_knowledge_documents` | read | sorted by title |
| `create_knowledge_document` | write | `title`, `locale` (`fr`, `en`, `de`), `markdown`, `sourceUrl` (optional, cited in answers) |
| `get_knowledge_document` | read | |
| `update_knowledge_document` | write | same fields as create; a changed checksum republishes indexing |
| `delete_knowledge_document` | write | its chunks are removed from Elasticsearch |

There's no MCP tool for bulk import, a full reindex, or "test the search" — those stay in the console (**Import**, the reindex action, and the **Test the search** box) or behind the integration API for sync. A write called without the `connaissances` domain answers `integration.write_not_granted` with `connectorsUrl`: give the console steps instead.

## Step 1: Create or choose a collection

Ask what the documents are about (a support knowledge base, a product catalogue, internal procedures) and whether they belong together in one collection or split by topic — an assistant can search several collections at once, so splitting mainly helps editing and access, not retrieval. Call `list_knowledge_collections` first; reuse an existing one by name before creating another. Collection names are unique in the company.

## Step 2: Add documents

**From the conversation (MCP, small batches):** for each document, confirm its title, language, and whether it needs a `sourceUrl` (recommended whenever the content lives somewhere the user can also read it — an intranet page, a repository file — so the assistant's answer can point there). Call `create_knowledge_document` one document at a time; don't invent content the user hasn't provided or approved.

**From a CI, for a whole repository:** write a small script, run at build or deploy time, that:

1. Reads the Markdown files to publish (for example everything under `docs/`), deriving `title` (an optional front matter key, or the first level-1 heading), `locale`, and `externalId` — a stable identifier such as the file's path, used to match the same document across runs.
2. Calls `PUT /integration/v1/knowledge/collections/{collectionId}/sync` with the collection's integration key, sending the full list of documents for that run. The server creates or updates each one and **deletes every document already in the collection whose `externalId` is no longer sent** — only documents that carry an `externalId` are ever deleted this way; a document written by hand in the console, without one, is never touched.
3. Skips cleanly, without failing the build, when the integration key or the collection ID isn't configured yet — this lets the step ship before the secrets exist.

```bash
curl --request PUT "$ASNDOP_KB_API/integration/v1/knowledge/collections/$ASNDOP_KB_COLLECTION_ID/sync" \
  --header "Authorization: Bearer $ASNDOP_KB_INTEGRATION_KEY" \
  --header "Content-Type: application/json" \
  --data "$(node build-knowledge-payload.js)"
```

Tell the user to create the collection first (console, or `create_knowledge_collection` if the domain is granted), then an **integration key** in **My space > Connectors** (an `ADMIN` creates it; it starts with `asi_` and shows only once) stored as a CI secret, distinct from the key configured in this plugin. For updating a single document outside a full sync, `PUT /integration/v1/knowledge/collections/{collectionId}/documents/{externalId}` is idempotent on its own. See `docs_search("knowledge base integration API")` for the full request and response shapes, and the limits below.

Either way, a document or a whole company is bounded by caps — a default 20 collections, 500 documents, and 20 MB per company, 200 KB per document — refused clearly at write time rather than silently truncated. A `409` `knowledge.cap_exceeded` means one of these was hit; tell the user which one from the error.

## Step 3: Check the indexing status

Call `list_knowledge_documents(collectionId)` and read each document's `status`: `PENDING` means indexing hasn't finished yet (it's asynchronous, usually seconds), `INDEXED` means it's searchable, `FAILED` carries a reason. If several documents stay `PENDING` or `FAILED` after a sync, suggest a full reindex (console action) rather than recreating documents one by one.

## Step 4: Turn it on for the assistant

1. Read the assistant's current configuration (`get_assistant`): `knowledgeEnabled` and `knowledgeCollectionIds` (empty or absent means every collection of the company).
2. Propose the change — usually `knowledgeEnabled: true` and the collection IDs that matter for this assistant — and, with the user's yes, call the assistant write tool (`update_assistant_draft`, sending back every field `get_assistant` returned, not just this one) or point to the console's **Prompt** tab, **Search the knowledge base** checkbox and collection picker.
3. Publish the assistant version for the change to reach the widgets that use it (`publish_assistant_version`, or the console's **Publish** button).
4. Hand off to `testing`: ask a question the documents should answer, and check the answer cites its source and says "I don't know" for something outside the collections.

## Done when

The assistant has `knowledgeEnabled: true` with at least one collection containing at least one `INDEXED` document, and a test question in "Test the assistant" returns a sourced answer from that content.

## Guardrails

- **Never create, change, delete, or publish without the user's explicit yes.** One change at a time, then re-read it.
- **Never ask for an integration key, in the chat or in a script you write for the user to fill in.** Tell them which secret or console field to set; never put a key in a committed file.
- **Never invent document content.** Write what the user gives you, or import files they point you to — don't fabricate a procedure or a policy to fill a collection.
- **Respect the sync's deletion rule.** A CI sync step removes documents absent from its list; make sure the list the script builds is actually complete before wiring it into a deploy pipeline, or test it once by hand first.
- **Use `docs_search` from `asndop-docs`** (public, no key) for the current limits and request shapes rather than recopying them.

## Common pitfalls

- **Confusing tools and the knowledge base.** A question about a specific record ("what's the status of order 4821?") needs a tool, not a document; a question about a policy or a procedure needs the knowledge base, not a tool that returns the current page's data.
- **A CI sync with no `externalId`.** Without it, nothing matches between runs: every sync looks like new documents, and old ones never get deleted. Derive it from a stable source, such as the file's path.
- **Forgetting to publish.** `knowledgeEnabled` and `knowledgeCollectionIds` live on the assistant's draft until a new version is published.
- **One collection for everything.** Works, but makes it harder to scope a specific assistant to only its own content later. Ask about the split before the first document, not after fifty.
- **On-premises without Elasticsearch.** Every knowledge base call fails with `knowledge.unavailable` until the optional service is added to the Compose — check with `on-premise` first.

## Related docs

- [Knowledge base](https://asndop.com/en/docs/knowledge-base) — `docs_search("knowledge base collections documents")`
- [Tools and actions](https://asndop.com/en/docs/tools-and-actions)
- [AI models](https://asndop.com/en/docs/ai-models) — the on-premises embeddings endpoint
