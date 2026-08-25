# ZZAIM — Korean curriculum & lesson plan plugin

ZZAIM helps Korean teachers write lesson plans (수업 지도안). This plugin connects an
agent to the ZZAIM MCP server so it can search the Korean national curriculum, draft and
validate a lesson plan against the official form, and export the result to **HWPX**
(Hancom Office, the format Korean schools actually submit), **DOCX**, or **PPTX**.

- Product: <https://zzaim.vercel.app>
- MCP endpoint: `https://mcp.zzaim.jhlim.dev/mcp-claude/v2`
- Transport: Streamable HTTP
- Auth: OAuth 2.0 + PKCE with Dynamic Client Registration — see [Authentication](#authentication)

## Who operates this

ZZAIM operates both the product and the MCP server. The endpoint runs on a domain we
control, served by a Hugging Face Space under our maintainer's HF account:

| | |
|---|---|
| Product | <https://zzaim.vercel.app> |
| MCP endpoint | `https://mcp.zzaim.jhlim.dev/mcp-claude/v2` |
| Hosting Space | <https://huggingface.co/spaces/lovelymango/zzaim-mcp-hub> |
| Plugin source | <https://github.com/zzaim-app/zzaim-plugin> |

That Space also answers on its default `*.hf.space` hostname, and both names reach the
same server. The endpoint above is the canonical one, and it will change only via a
normal plugin update (a new pinned commit), never silently.

## Why HWPX matters

Korean schools submit lesson plans as HWPX/HWP (Hancom Office), not DOCX. A lesson plan
that cannot be opened in Hancom is not usable, so HWPX export is the point of this
plugin rather than a nice-to-have. The generated file opens in Hancom Office with the
lesson-plan table laid out in the standard form.

## Curriculum coverage

Elementary, middle, and high school. Results carry the curriculum version they belong
to: the database holds both the **2022 revision** and the **2024 revision**, and every
search result states which one applies. Agents must copy the version the tool returned
rather than assuming one — see [SKILL.md](./skills/zzaim-lesson-plan/SKILL.md).

## Install

### Grok (chat)

1. Go to <https://grok.com/connectors>
2. **New Connector** → **Custom**
3. Enter `https://mcp.zzaim.jhlim.dev/mcp-claude/v2`
4. Complete the sign-in prompt. You will be redirected to ZZAIM's consent screen,
   which lists exactly what the connector may do before you approve.

### Grok (CLI / plugin marketplace)

Install the `zzaim` plugin from the marketplace. The plugin ships `.mcp.json`, so the
MCP server is registered for you; the first request starts the OAuth flow.

### Any MCP client

Add the endpoint above as a remote MCP server over Streamable HTTP.

## Tools

**This endpoint is auth-first.** Every request needs an access token — an
unauthenticated `initialize` or `tools/list` returns `401` with an OAuth challenge, so
the connector must be signed in before any tool is reachable. The split below is about
what a tool *touches*, not about skipping sign-in.

Hosts usually namespace tool names, so you may see `zzaim___search_curriculum` rather
than `search_curriculum`. The bare names below are what the server registers.

### Read-only, no ZZAIM workspace needed (5)

| Tool | What it does |
|---|---|
| `search_curriculum` | Semantic search over the curriculum. Returns ranked achievement standards with their codes and curriculum version. Use when the standard code is not yet known. |
| `get_curriculum_info` | Look up one achievement standard by code (e.g. `[4사07-01]`). Use when the code is already known. |
| `get_document_template` | Return the lesson-plan document schema, so a draft can be built in the shape the exporters accept. |
| `get_lesson_plan_example` | Return a filled reference lesson plan. |
| `validate_lesson_plan` | Check a draft and report which required fields are missing. **`valid: true` is not a save guarantee** — the validator and the save path use different acceptance rules, and the tool says so itself. |

### Touches the user's own documents (6)

| Tool | What it does |
|---|---|
| `list_my_documents` | List the user's saved documents. It can reveal a `workspace_id` — **but only alongside an existing document.** A user with no saved documents gets a bare "no documents" reply and no id. |
| `get_document` | Read one of the user's saved documents. |
| `save_to_zzaim` | Save a document. Requires `kind` (`lesson-plan` \| `slides` \| `worksheet`), `title`, and `content`. `workspace_id` is optional; if omitted, the server uses the first workspace from `/api/workspace`. |
| `generate_docx` | Export to DOCX. Applies to **`lesson-plan` or `worksheet`** only, and requires the matching `kind` argument. |
| `generate_hwpx` | Export to **HWPX** for Hancom Office. Applies to **`lesson-plan`** only. |
| `generate_pptx` | Export to PPTX. Applies to **`slides` documents only** — it cannot render a lesson plan. |

Export links are signed URLs that expire after one hour.

### ⚠️ Workspace selection

`save_to_zzaim` accepts an optional `workspace_id`. If it is omitted, the server uses the
first workspace returned by `/api/workspace`. If the account has no workspaces, saving
fails with an error that tells the user to create a workspace first at
<https://zzaim.vercel.app>.

When a user intends a particular workspace, pass its `workspace_id` explicitly. Agents
must not guess or fabricate a workspace id.

### Export readiness is enforced, not guessed

HWPX export refuses to produce a file from an incomplete plan. The tool returns an
**error result** (not an HTTP status) whose text carries the readiness report:

```json
{"code":"HWPX_PROFILE_NOT_READY",
 "missingSections":[{"section":"overview","missingFields":["core_competency"]},
                    {"section":"assessment","missingFields":["criteria.high"]}],
 "nextAction":"REQUEST_STANDARD_ENRICHMENT"}
```

Field names are **relative to their section**. This is the contract working, not a bug:
fill the named fields, save again, then re-export.

## Authentication

- OAuth 2.0 authorization code flow with **PKCE** (`S256`), plus **Dynamic Client
  Registration**, so no client secret needs to be pre-provisioned or pasted anywhere.
- The authorization server is our own managed Supabase project. The MCP server validates
  the access token and never sees the user's password.
- Protected-resource metadata is published at
  `/.well-known/oauth-protected-resource/mcp-claude/v2`; an unauthenticated request
  returns `401` with a `WWW-Authenticate` challenge pointing at it.
- Scopes requested: `openid`, `email`, `profile`.
- The consent screen names every capability being granted before approval.

## Network endpoints and data handling

Endpoints the server calls, in full:

| Host | Why |
|---|---|
| `zzaim.vercel.app` | Our application API — documents, templates, export tokens |
| `lovelymango-zzaim-search.hf.space` | Our own curriculum search service |
| `*.supabase.co` | Our own managed Postgres and authorization server |

- **No third-party analytics.** The server contains no analytics, error-reporting, or
  session-replay SDK, and no third-party API is proxied.
- Curriculum search is not tied to an account and stores no personal data.
- Saved documents and export records belong to the signed-in user's ZZAIM account and
  are used to serve that user.
- The plugin requests no filesystem, shell, or network permission of its own beyond the
  MCP endpoint above. It ships no executable code and runs no install script.
- Service terms: <https://zzaim.vercel.app/terms> · Privacy:
  <https://zzaim.vercel.app/privacy>

## Support

Issues: <https://github.com/zzaim-app/zzaim-plugin/issues>

## License

**MIT covers this repository** — the manifests and the skill. It does not license the
ZZAIM service, which is governed by its own
[terms](https://zzaim.vercel.app/terms) and [privacy policy](https://zzaim.vercel.app/privacy).
See [LICENSE](./LICENSE).
