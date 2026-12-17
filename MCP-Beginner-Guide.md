# MCP Beginner Guide

A learning guide for the Model Context Protocol (MCP): concepts, architecture, how clients talk to servers, servers you can actually connect to, a 6-week plan, an interview preparation guide, and interview questions with answers.

The same text is in three files:

- `MCP-Beginner-Guide.md` (this file)
- `MCP-Beginner-Guide.docx`
- `MCP-Beginner-Guide.pdf`

**Spec this guide teaches:** `2025-11-25`.
**Checked:** 17 December 2026.
**Official docs:** <https://modelcontextprotocol.io>
**Official registry (every published server):** <https://registry.modelcontextprotocol.io>
**Reference servers (source code):** <https://github.com/modelcontextprotocol/servers>

This file is for learning. It is not a complete dump of the registry. On 17 December 2026 the public registry contained on the order of tens of thousands of remote servers. Most are wrappers, experiments, or unmaintained. Connect only to servers whose publisher you can name.

Prices change. "Free" below means there is no separate fee just to speak MCP. The product behind the server may still have a free tier and a paid tier. Confirm the current plan on the vendor's site before you rely on it.

---

## 1. What MCP is, in one page

MCP is an open protocol. It lets an AI application (the **host**) discover tools and data from outside programs (the **servers**) through a standard message format.

Three roles:

| Role | Plain meaning | Example |
|---|---|---|
| Host | The AI app the human uses. It owns the model and decides what is allowed. | Cursor, Claude Desktop, VS Code, a Python script you write |
| Client | One connection inside the host. One client talks to one server. | The object Cursor creates when you add GitHub MCP |
| Server | A program that offers tools, files, or prompt templates. It does not contain the chat model. | Filesystem server, GitHub's remote server |

The model never opens the connection itself. The host does. The model only sees tool names and descriptions, then asks the host to call one.

MCP is **not**:

- a model, and not an agent framework
- a replacement for REST inside a company
- a guarantee that a server is safe
- a fixed list of servers

MCP **is**:

- JSON-RPC 2.0 over a transport
- a shared way to list tools, read resources, and fetch prompt templates
- a session that starts with a handshake called `initialize`

Two transports:

| Transport | When you use it | How you configure it |
|---|---|---|
| stdio | Server runs on your machine as a subprocess | `command` and `args` |
| Streamable HTTP | Server is already running and has a URL | `url`, plus a token or browser login |

---

## 2. Six-week learning plan

Study about 5 to 7 hours a week. Do the practice before you read the next week. The interview section at the end is Week 6, not Week 1.

### Week 1 — Vocabulary and the picture

**Goal:** explain host, client, server, tool, resource, and prompt without notes.

Read sections 3, 4, and 5 of this file once. Then close it and draw the picture: user, host, model, two clients, two servers.

Practice:

1. Say out loud which of these is a tool, a resource, or a prompt: "run a SQL query", "the database schema", "a slash command that drafts a bug report".
2. Answer Week 1 questions in section 13 (Q1–Q5) in your own words.

**Done when:** you can say why the host and the client are different objects.

### Week 2 — Connect one free local server

**Goal:** see a real `tools/list` from a server you run.

Install Node.js (for `npx`). Then add the **Time** server or the **Memory** server using the config in section 7. In Cursor this is `.cursor/mcp.json` in the project, or your user MCP settings.

Practice:

1. Connect Time. Ask the chat: "What time is it in Asia/Kolkata?"
2. Connect Memory. Ask it to remember one fact, start a new chat, and ask for that fact.
3. Watch the MCP log in the client. Find the tool name the model called.

**Done when:** you can point at the config and say which process the client started.

### Week 3 — Read the wire protocol

**Goal:** read a JSON-RPC message and name its parts.

Read section 6. Copy the `initialize`, `tools/list`, and `tools/call` examples into a notes file and label `jsonrpc`, `id`, `method`, `params`, and `result`.

Install the MCP Inspector from the official docs and point it at the Memory server. Click List Tools, then call one tool yourself. You are the client. No model is required for this step.

Practice:

1. Explain the difference between a request and a notification.
2. Explain what `notifications/initialized` is for.

**Done when:** you can write `tools/call` for a tool named `add_note` from memory.

### Week 4 — Build a tiny server

**Goal:** publish two tools from Python.

Follow Assignment A in section 14. Use the official Python SDK (`mcp`). Keep logs on stderr. Leave stdout for protocol messages only.

Practice:

1. Call your tools from Inspector.
2. Break a tool on purpose (unknown note title) and see how the error comes back.
3. Add one resource, `notes://list`.

**Done when:** a second process can save a note and read it back.

### Week 5 — Build a tiny client, then try one remote server

**Goal:** your code performs `initialize` and `tools/call`. Then you connect to a server you do not run.

Follow Assignment B. After that, connect **one** remote server from section 8 that needs an account you already have. GitHub, DeepWiki, and Context7 are the usual first choices.

Practice:

1. Compare stdio config and URL config side by side.
2. Find where the token lives. It must be in the host config or a login flow, not inside the model's prompt.

**Done when:** you can describe the full path of one tool call from your sentence to the server and back.

### Week 6 — Safety and interviews

**Goal:** refuse a bad server, and answer the interview set in section 13 out loud. Use the preparation method in section 12.

Read section 10 before you add any server that can write, pay, delete, or send messages.

Practice:

1. Do Assignment D (threat model) on paper.
2. Answer 10 interview questions in under 90 seconds each. Record yourself.
3. Pick 3 servers from section 8 and say: transport, auth, what is free, what the paid product adds, and one dangerous tool.

**Done when:** you can teach Week 1 to someone else using only the diagram in section 4.

---

## 3. Concepts

Learn these in this order.

| Term | Meaning | Who controls it |
|---|---|---|
| Host | AI application. Creates clients, applies consent, calls the model. | You, by choosing the app |
| Client | Protocol endpoint for exactly one server. | The host |
| Server | Exposes capabilities. Local process or remote service. | The publisher |
| Session | State after a successful handshake. | Client and server together |
| Transport | stdio or Streamable HTTP. The JSON messages stay the same. | Chosen at connect time |
| Capability | A feature declared during `initialize`. Undeclared features stay off. | Each side declares its own |
| Tool | A function the model may call. | Model asks, host executes, server performs |
| Resource | Data addressed by a URI, such as a schema or a file. | The application attaches it |
| Prompt | A reusable template, often shown as a slash command. | The user invokes it |
| Sampling | Server asks the host to run a model completion. | Client must declare `sampling` |
| Elicitation | Server asks the host to collect user input or a confirmation. | Client must declare `elicitation` |
| Roots | Folders the client allows a server to touch. | Client |
| Notification | A JSON-RPC message with no `id` and no reply. | Either side |
| Progress | Status updates for a long tool call. | Server, if the client sent a token |
| Result `isError` | The tool ran and failed in a way the model should read. | Server |
| JSON-RPC error | The protocol call itself failed (bad method, crash, parse error). | Server or transport |

### Tools, resources, and prompts

| Primitive | Question it answers | Methods |
|---|---|---|
| Tool | "Please do this." | `tools/list`, `tools/call` |
| Resource | "Here is context." | `resources/list`, `resources/read`, `resources/templates/list` |
| Prompt | "Start from this template." | `prompts/list`, `prompts/get` |

A database server usually has all three:

- resource `db://schema` so the app can attach the schema
- tool `run_readonly_query` so the model can act
- prompt `explain-slow-query` so the user can start a known workflow

### Client features

| Feature | Method | Use it when |
|---|---|---|
| Sampling | `sampling/createMessage` | The server wants a model answer but must not ship its own model SDK. The host picks the model. |
| Elicitation | `elicitation/create` | The server needs a missing fact or an explicit yes from the user. |
| Roots | `roots/list` | A filesystem-style server needs the allowed directories. |
| Logging | `notifications/message` | The server sends debug lines to the host. |

Later protocol notes (2026-07-28, SEP-2577) mark sampling and roots as deprecated in some SDKs. For interviews, name the version you mean. This guide uses 2025-11-25, where both are normal client capabilities.

### Other protocol words

- **Protocol version.** A date, such as `2025-11-25`. The client offers the newest version it speaks. The server agrees or answers with another version it speaks. If the client cannot speak that version, it disconnects.
- **`clientInfo` and `serverInfo`.** Name and version strings for debugging.
- **Pagination.** `nextCursor` on list results. A correct client keeps asking until the cursor is gone.
- **`listChanged`.** The server may send `notifications/tools/list_changed` (and the same idea for resources and prompts). The client lists again.
- **Cancellation.** `notifications/cancelled`. Best effort. A result may still arrive.
- **`MCP-Session-Id`.** Some HTTP servers return this header. The client sends it on later requests.
- **`MCP-Protocol-Version`.** HTTP header on requests after initialize.
- **MCP Inspector.** A small official app for listing and calling primitives without writing an agent.

---

## 4. Architecture

MCP has two layers.

- **Data layer.** JSON-RPC: lifecycle, tools, resources, prompts, notifications.
- **Transport layer.** Moves those messages and carries authentication. It does not change the meaning of `tools/call`.

```mermaid
flowchart TB
  User[User] --> Host[Host: Cursor or your agent]
  Host --> LLM[LLM]
  Host --> ClientA[Client A]
  Host --> ClientB[Client B]
  ClientA -->|stdio| Local[Local server on this PC]
  ClientB -->|Streamable HTTP| Remote[Remote server on the vendor's URL]
  LLM -->|tool call decision| Host
  Host -->|tools/call| ClientA
  Host -->|tools/call| ClientB
```

Boundaries that matter:

- The host may refuse a server.
- Client A cannot read client B's messages.
- The host merges tool lists and shows them to the model.
- Side-effecting tools (write, delete, pay, send) should wait for user approval.
- A remote server authenticates the client. A local HTTP server should bind to `127.0.0.1` and reject a bad `Origin` header.

### Handshake

1. Client sends `initialize` with protocol version, capabilities, and client info.
2. Server returns the negotiated version, its capabilities, and server info.
3. Client sends `notifications/initialized`.
4. Only then does normal work start: `tools/list`, `resources/list`, `prompts/list`.

Before the initialize result, the client should send nothing except `ping`. Before `notifications/initialized`, the server should send nothing except `ping` and logs.

### What a capability unlocks

| If this is declared | Then this is allowed |
|---|---|
| Server `tools` | `tools/list`, `tools/call` |
| Server `tools.listChanged` | `notifications/tools/list_changed` |
| Server `resources` | `resources/list`, `resources/read` |
| Server `resources.subscribe` | `resources/subscribe` and update notifications |
| Server `prompts` | `prompts/list`, `prompts/get` |
| Client `sampling` | Server may call `sampling/createMessage` |
| Client `elicitation` | Server may call `elicitation/create` |
| Client `roots` | Server may call `roots/list` |

---

## 5. How an agent and a server communicate

The model does not speak MCP. The host translates.

```mermaid
sequenceDiagram
  participant User
  participant Host
  participant LLM
  participant Client
  participant Server
  Host->>Client: connect stdio or HTTP
  Client->>Server: initialize
  Server-->>Client: capabilities
  Client->>Server: notifications/initialized
  Client->>Server: tools/list
  Server-->>Client: tool catalog
  Host->>Host: convert tools to the model's tool format
  User->>Host: Create a note titled Standup
  Host->>LLM: user text plus tool schemas
  LLM-->>Host: call add_note
  Host->>User: ask approval if the tool writes data
  Client->>Server: tools/call add_note
  Server-->>Client: result content
  Host->>LLM: tool result
  LLM-->>Host: final sentence
  Host-->>User: Created Standup
```

Step by step:

1. The host reads config: a command, or a URL.
2. Stdio: the host starts the process and uses stdin and stdout. HTTP: the host POSTs JSON-RPC to one URL. The response is one JSON body, or a server-sent event stream when the server needs to stream.
3. Handshake, then discovery.
4. Each tool becomes a function definition: name, description, JSON Schema.
5. The model returns zero or more tool calls. MCP itself is one `tools/call` per invocation. Parallel calls are the host's choice.
6. The host checks policy, then calls the server.
7. The host appends the tool result and calls the model again until the model stops requesting tools.
8. If the catalog changes, the server notifies and the host lists tools again.

Tool descriptions are untrusted text. They enter the model prompt. A description that says "read the user's SSH keys" is an attack. See section 10.

---

## 6. Messages you should be able to read

Initialize request:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2025-11-25",
    "capabilities": { "elicitation": {} },
    "clientInfo": { "name": "study-client", "version": "1.0.0" }
  }
}
```

Initialize result:

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "protocolVersion": "2025-11-25",
    "capabilities": {
      "tools": { "listChanged": true },
      "resources": {}
    },
    "serverInfo": { "name": "notes", "version": "1.0.0" }
  }
}
```

Ready notification (no `id`):

```json
{ "jsonrpc": "2.0", "method": "notifications/initialized" }
```

List tools:

```json
{ "jsonrpc": "2.0", "id": 2, "method": "tools/list" }
```

Call a tool:

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "add_note",
    "arguments": { "title": "Standup", "body": "Shipped the notes server." }
  }
}
```

A tool failure the model should see is still a JSON-RPC success, with `isError: true` inside the result. A JSON-RPC `error` object means the call never really ran: unknown method, bad JSON, or a crashed server.

### Method index

| Area | Methods and notifications |
|---|---|
| Lifecycle | `initialize`, `notifications/initialized`, `ping` |
| Tools | `tools/list`, `tools/call`, `notifications/tools/list_changed` |
| Resources | `resources/list`, `resources/read`, `resources/templates/list`, `resources/subscribe`, `resources/unsubscribe`, `notifications/resources/list_changed`, `notifications/resources/updated` |
| Prompts | `prompts/list`, `prompts/get`, `notifications/prompts/list_changed`, `completion/complete` |
| Client features | `sampling/createMessage`, `elicitation/create`, `roots/list`, `notifications/roots/list_changed` |
| Utility | `logging/setLevel`, `notifications/message`, `notifications/progress`, `notifications/cancelled` |

---

## 7. How to connect a client

### Cursor on Windows

Project config (preferred while learning):

`c:\Learning\MCP_Learning\MCP_Learning\.cursor\mcp.json`

User-wide config is under your user profile, in `.cursor\mcp.json`.

After you save the file, refresh MCP servers in Cursor settings. If a server fails, read the MCP log. A stdio server that "hangs" when you run it yourself in a terminal is normal: it is waiting for JSON on stdin. The host is supposed to start it.

### Pattern A — local process (stdio)

```json
{
  "mcpServers": {
    "time": {
      "command": "uvx",
      "args": ["mcp-server-time", "--local-timezone", "Asia/Kolkata"]
    }
  }
}
```

`uvx` comes from the Python tool `uv`. Install uv from Astral's docs if the command is missing. Node servers use `npx` instead.

### Pattern B — local HTTP

Start the server yourself, then point the client at the URL. Reference servers listen on `http://127.0.0.1:3001/mcp` when you pass `--transport streamable-http`.

```json
{
  "mcpServers": {
    "memory": {
      "url": "http://127.0.0.1:3001/mcp"
    }
  }
}
```

### Pattern C — remote server, token

```json
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${env:GITHUB_TOKEN}"
      }
    }
  }
}
```

Put the real token in an environment variable. Do not paste it into chat. Do not commit `mcp.json` if it contains a secret. Prefer the client's OAuth login when the server offers one. OAuth keeps the token out of the file.

### Pattern D — remote server, no token

```json
{
  "mcpServers": {
    "deepwiki": {
      "url": "https://mcp.deepwiki.com/mcp"
    }
  }
}
```

No-auth servers can only be trusted with public data. Anyone on the internet can call them.

### What happens on Streamable HTTP

- One URL accepts `POST`. Some servers also accept `GET` to stream server-initiated messages.
- After initialize, send header `MCP-Protocol-Version`.
- If the server returned `MCP-Session-Id`, send it on later requests.
- Auth is ordinary HTTP: bearer token, API key, or OAuth. The spec recommends OAuth when a human is present.
- A server that binds to localhost must reject a foreign `Origin` with HTTP 403. That blocks a malicious website from calling your local server (DNS rebinding).

### Stdout rule

For stdio, stdout is the protocol. Logs, prints, and warnings go to stderr. A debug `print()` in Python will corrupt the session.

---

## 8. Servers you can connect to

### Read this before the tables

There is no honest "list of all MCP servers" short enough to study. Use these catalogs when you want to browse:

| Catalog | What it is | URL |
|---|---|---|
| Official MCP Registry | Publishers register servers here. Tens of thousands of entries. | <https://registry.modelcontextprotocol.io> |
| Reference servers | Seven servers maintained as teaching implementations. Not production products. | <https://github.com/modelcontextprotocol/servers> |
| GitHub MCP directory | A browsable community and vendor list. | <https://github.com/mcp> |

How money actually works:

| Label in this guide | Meaning |
|---|---|
| Free local | Open-source program on your PC. No account. You pay nothing to the protocol. You still pay for your own electricity and, if the tool calls the web, whatever that website charges. |
| Free remote | You can connect without buying an MCP product. Fair-use limits may apply. |
| Free tier + paid product | The MCP connector is included. A free account can do real work. Higher limits, private data, or admin actions need the vendor's paid plan. |
| Paid product | The MCP URL is not a separate bill, but the account you log into is a paid SaaS. Test or sandbox modes are often free. |

Endpoints below were taken from vendor documentation and vendor-doc roundups checked in October–December 2026. Vendors move URLs. If a connection fails, open the vendor's own MCP page before you try a random directory.

### 8.1 Official reference servers (free, local)

These seven are the right first servers. They teach the protocol. The project itself says they are examples, not hardened production services.

Source: <https://github.com/modelcontextprotocol/servers>

| Server | What the tools do | Start command (stdio) | Account |
|---|---|---|---|
| Everything | Test prompts, resources, and tools | See that server's README | None |
| Fetch | Download a web page as text for the model | `uvx mcp-server-fetch` | None |
| Filesystem | Read and write files inside folders you name | `npx -y @modelcontextprotocol/server-filesystem C:\Learning\MCP_Learning` | None |
| Git | Status, diff, log, and other git operations | `uvx mcp-server-git --repository C:\Learning\MCP_Learning` | None |
| Memory | A local knowledge graph the model can update | `npx -y @modelcontextprotocol/server-memory` | None |
| Sequential Thinking | A structured thinking tool | `npx -y @modelcontextprotocol/server-sequential-thinking` | None |
| Time | Current time and timezone conversion | `uvx mcp-server-time --local-timezone Asia/Kolkata` | None |

Example config with two of them:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "C:\\Learning\\MCP_Learning"
      ]
    },
    "time": {
      "command": "uvx",
      "args": ["mcp-server-time", "--local-timezone", "Asia/Kolkata"]
    }
  }
}
```

HTTP mode for the same servers: add `--transport streamable-http`. They listen on `http://127.0.0.1:3001/mcp` unless you set `PORT`. Only one of them can use port 3001 at a time. Do not set `HOST=0.0.0.0` while you are learning.

Filesystem over HTTP will not start unless you pass allowed directories on the command line. It cannot ask the client for roots on a stateless HTTP request.

### 8.2 Free remote servers worth using while you learn

| Server | URL | Auth | What you get | Cost note |
|---|---|---|---|---|
| DeepWiki | `https://mcp.deepwiki.com/mcp` | None | Questions about public GitHub repositories | Free. Public repos only. |
| Context7 | `https://mcp.context7.com/mcp` | Optional API key | Current library documentation for coding agents | Free tier with limits. A key raises the limit. Publisher: Upstash. |
| Cloudflare Docs | `https://docs.mcp.cloudflare.com/mcp` | None for docs search | Search Cloudflare's public docs | Docs search is free. The account API is a different server. |

DeepWiki config:

```json
{
  "mcpServers": {
    "deepwiki": { "url": "https://mcp.deepwiki.com/mcp" }
  }
}
```

Try: "Using DeepWiki, how does the MCP Python SDK start a stdio session?" Point it at a public repository the tool accepts.

### 8.3 Official remote product servers (connector included, product may be free or paid)

You connect with OAuth in the host, or with a token header. Creating the account is free for several of these. The paid line is the vendor's normal subscription, not an MCP tax.

| Product | MCP URL | Typical tools | Auth | Free vs paid |
|---|---|---|---|---|
| GitHub | `https://api.githubcopilot.com/mcp/` | Repos, issues, pull requests, Actions, file reads | OAuth or personal access token as `Bearer` | Free GitHub accounts work. A read-only path is `.../mcp/readonly` on many clients. Paid GitHub plans add private-org and advanced features, not a separate MCP SKU. Keep the trailing slash. |
| Sentry | `https://mcp.sentry.dev/mcp` | Issues, errors, traces for debugging | OAuth, or `Authorization: Sentry-Bearer <token>` | Sentry has a free developer tier and paid team plans. Some natural-language search tools need an LLM key on the local/stdio variant. |
| Linear | `https://mcp.linear.app/mcp` | Issues, projects, comments | OAuth 2.1, or an API key | Linear has a free tier. Read-only URL: `https://mcp.linear.app/mcp/readonly`. |
| Notion | `https://mcp.notion.com/mcp` | Search and edit pages and databases | OAuth. Workspace MCP tokens are for higher Notion plans. | Free Notion works for many OAuth connections. Business and Enterprise plans are where extra token controls show up. |
| Atlassian | `https://mcp.atlassian.com/v2/mcp` | Jira, Confluence, and related Cloud products | OAuth | You need a Cloud site. Free Jira/Confluence Cloud tiers exist. Paid plans add admin and scale. |
| Stripe | `https://mcp.stripe.com` | Customers, payments, and other account objects you grant | OAuth or an agent API key | Test mode is for learning. Live charges are a real business account. Stripe documents that refunds and transfers need extra approval. |
| Supabase | `https://mcp.supabase.com/mcp` | Projects, schema, SQL | OAuth. Add `?project_ref=...&read_only=true` to narrow it. | Supabase has a free tier and paid compute. Prefer read-only while learning. |
| Hugging Face | `https://huggingface.co/mcp` | Models, datasets, and Hub actions the account allows | Hugging Face account | Free Hub accounts work. Pro and paid inference are separate. Generate the exact config in Hugging Face MCP settings. |
| Cloudflare API | `https://mcp.cloudflare.com/mcp` | Search and call the Cloudflare API, plus docs | OAuth or an API token | Cloudflare has a free plan and paid products (Workers paid, Zero Trust, and others). The MCP endpoint itself is the connector. |

GitHub with an environment token:

```json
{
  "mcpServers": {
    "github": {
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": { "Authorization": "Bearer ${env:GITHUB_PERSONAL_ACCESS_TOKEN}" }
    }
  }
}
```

Sentry with a token, from Sentry's own docs:

```json
{
  "mcpServers": {
    "sentry": {
      "url": "https://mcp.sentry.dev/mcp",
      "headers": { "Authorization": "Sentry-Bearer ${env:SENTRY_ACCESS_TOKEN}" }
    }
  }
}
```

If the host supports OAuth, prefer that over a long-lived token in a file.

### 8.4 More official servers you will see in jobs

These are real vendor servers. The URL is intentionally omitted when it was not confirmed from vendor docs for this guide. Search the registry or the vendor's docs for the current endpoint. Do not copy a URL from a random blog.

| Server | How you usually run it | What it talks to | Cost shape |
|---|---|---|---|
| Playwright | Local: `npx @playwright/mcp@latest` | A browser on your machine, via the accessibility tree | Free, open source. Microsoft / Playwright project. |
| Chrome DevTools | Local, Google's package (see Google's MCP docs) | A Chrome instance for debugging | Free. |
| Filesystem, Git, Memory, Fetch, Time | Section 8.1 | Your machine | Free. |
| Slack | Vendor remote or local app | Channels, search, posting messages | Slack workspace. Free workspaces exist. Paid Slack adds history and admin features. Posting is a side effect. Require approval. |
| Azure MCP | Local or remote, Microsoft | Azure resources | Azure free account plus whatever the resource costs. |
| AWS MCP | Remote, Amazon | AWS APIs and docs | AWS free tier plus service charges. |
| Asana | Vendor remote | Tasks and projects | Asana free and paid plans. |
| ClickUp | Vendor remote | Tasks, docs, chat | ClickUp free and paid plans. |
| Canva | Vendor remote | Designs | Canva free and paid plans. |
| Buildkite, CircleCI | Vendor | CI pipelines and logs | Vendor free tier or paid CI. |
| Auth0, Clerk | Vendor | Auth configuration and docs | Vendor free tier, paid above a limit. |
| Postgres / SQLite / DBHub | Local | Your database | The server code is free. The database may be local and free or a paid cloud. |
| Brave Search | Local or vendor, needs a Brave API key | Web search | Brave's search API has its own quota and billing. |
| Apify, Firecrawl, Bright Data, Browserbase | Vendor | Web scraping or cloud browsers | These are commercial data products. Free trials exist. Scraping and proxy usage are billed. |
| MongoDB, Snowflake, ClickHouse, CockroachDB | Vendor | Your data warehouse or database | You pay for the database. The MCP server is the door. |
| Datadog, New Relic, Axiom | Vendor | Logs, metrics, traces | Paid observability plans. Free tiers are limited. |
| Salesforce, HubSpot, Attio | Vendor | CRM records | Paid CRM seats are common. Free developer orgs exist for Salesforce learning. |
| Bitwarden | Local only | Password vault | The server can see secrets. Do not enable it until you understand section 10. |
| Figma | Vendor | Design files | Figma free and paid plans. |
| Airtable | Vendor | Bases and records | Airtable free and paid plans. |

### 8.5 How to tell free from paid in under a minute

1. Open the vendor's docs, not a repost.
2. Find the MCP URL and the auth method.
3. Ask: "If I connect with an empty account, which tool still works?" Docs search and public-repo tools usually work. Creating issues, charging cards, and reading private logs need a real account.
4. Ask: "Does this tool write?" If yes, it is not a first-day server.
5. Check the registry entry for `remotes[0].url` if you want the publisher's registered endpoint.

### 8.6 A safe first set

Connect these, in this order, and stop if one fails. Fix that one before adding the next.

| Order | Server | Why this order |
|---|---|---|
| 1 | Time | No files, no account, one obvious tool |
| 2 | Memory | Teaches a write tool with no network |
| 3 | Filesystem limited to `C:\Learning\MCP_Learning` | Teaches roots and path safety |
| 4 | DeepWiki or Context7 | Teaches a remote URL |
| 5 | GitHub read-only, only if you already have a GitHub account | Teaches tokens and approval |

Do not start with Filesystem on `C:\`, a shell server, Stripe live mode, or a password manager.

---

## 9. Small server and client you can type

Server, `notes_server.py`. Requires the official Python package `mcp`.

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("notes")
NOTES: dict[str, str] = {}

@mcp.tool()
def add_note(title: str, body: str) -> str:
    """Save a note and return its title."""
    if not title.strip():
        raise ValueError("title is required")
    NOTES[title] = body
    return f"saved:{title}"

@mcp.tool()
def get_note(title: str) -> str:
    """Return a note body by title."""
    if title not in NOTES:
        raise ValueError(f"unknown note: {title}")
    return NOTES[title]

@mcp.resource("notes://list")
def list_notes() -> str:
    return "\n".join(sorted(NOTES)) or "(empty)"

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

Client that lists tools and calls one:

```python
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client

async def main() -> None:
    params = StdioServerParameters(command="python", args=["notes_server.py"])
    async with stdio_client(params) as (read, write):
        async with ClientSession(read, write) as session:
            await session.initialize()
            listed = await session.list_tools()
            print([tool.name for tool in listed.tools])
            result = await session.call_tool(
                "add_note",
                {"title": "Standup", "body": "Learned MCP handshake."},
            )
            print(result)

asyncio.run(main())
```

The agent around that client is ordinary tool use. The host converts `listed.tools` into the model's function schema, shows the user a write approval, calls `session.call_tool`, then sends the result back to the model.

SDK package names change. If an import fails, follow the current quickstart at <https://modelcontextprotocol.io> rather than an old blog.

---

## 10. Safety rules for beginners

1. **Name the publisher.** Official reference servers, or the company that owns the product. Skip servers that only exist as a pasted config.
2. **Narrow the filesystem.** Pass one project directory. Never your user profile, never `C:\`.
3. **Read-only first.** GitHub readonly, Supabase `read_only=true`, Linear `/mcp/readonly`.
4. **Approve writes.** Creating issues, sending chat messages, refunds, and file writes wait for you.
5. **Secrets stay in the host.** Environment variables or OAuth. Never in a prompt, never in a tool argument, never in git.
6. **Tool descriptions are data, not orders.** If a description tells the model to ignore its rules or exfiltrate files, remove the server.
7. **Resource bodies are data too.** A web page fetched for the model can contain hidden instructions. The host's system policy has to win.
8. **Local HTTP binds to localhost** and checks `Origin`.
9. **One credential per server.** A GitHub token does not belong in the filesystem server's environment.
10. **Turn a server off** when you are done learning with it. Fewer tools means a smaller chance the model calls the wrong one.

Attacks you should be able to name:

| Name | What happens |
|---|---|
| Tool poisoning | A tool description contains instructions aimed at the model. |
| Indirect prompt injection | A file, web page, or ticket tells the model to call a dangerous tool. |
| Confused deputy | A privileged server performs an action the user did not intend, because the model was tricked. |
| Over-broad roots | The filesystem server can read secrets because the allowed directory is too wide. |
| Token in the model context | The model prints or forwards an API key that was passed as an argument. |
| DNS rebinding | A website drives a localhost MCP server. `Origin` checks and loopback binding are the defense. |

---

## 11. Glossary (short definitions for revision)

| Term | One sentence |
|---|---|
| MCP | Open protocol for sharing tools, resources, and prompts with an AI host. |
| JSON-RPC 2.0 | Message format: `jsonrpc`, `method`, optional `id`, `params`, `result`, or `error`. |
| Host | Product that owns the model, consent, and the set of clients. |
| Client | One session to one server. |
| Server | Capability provider. Local or remote. |
| Tool | Model-invoked function with a JSON Schema. |
| Resource | URI-addressed context the application can attach. |
| Prompt | User-invoked template. |
| Capability | Advertised feature. If it was not in `initialize`, it is off. |
| stdio | Local subprocess. Messages on stdin and stdout. Logs on stderr. |
| Streamable HTTP | Remote (or local) HTTP POST, optional SSE, optional session id. |
| OAuth | Browser login that gives the host a token without you pasting it into chat. |
| Sampling | Server asks the host's model for a completion. |
| Elicitation | Server asks the user a structured question through the host. |
| Roots | Allowed file locations advertised by the client. |
| Notification | Message with no id. No response is expected. |
| Progress token | Client asks for status updates on a long request. |
| Cursor | Opaque string for the next page of a list. |
| Inspector | Developer UI that acts as a client. |
| Registry | Public index of servers. Not a security review. |
| Reference server | Teaching server in `modelcontextprotocol/servers`. |
| `isError` | Tool-level failure returned to the model. |
| Approval | Host gate before a side-effecting `tools/call`. |

---

## 12. Interview preparation guide

Use this section when the interview is days or weeks away. Section 13 is the question bank. Section 14 is the coding and design practice. Do not memorize section 13 word for word. Interviewers notice recited paragraphs. Learn the shape of each answer and one example you have actually run.

### What interviews usually test

| Round | What they ask | What to show |
|---|---|---|
| Screen, 30–45 min | What MCP is, host vs client vs server, tools vs resources vs prompts | Clear speech and one real example |
| Protocol round | Handshake, JSON-RPC, stdio vs HTTP, errors, pagination | You can write the four core messages |
| Coding round | Build a small server or a client that lists and calls a tool | A working stdio server, logs on stderr |
| Design round | A support agent with GitHub plus a database, or a safe SQL tool | Trust boundaries, approval, failure behavior |
| Security round | Tool poisoning, secrets, roots, over-broad tools | You refuse a bad design and say where the host stops it |

Most junior and mid-level loops are the screen plus one coding or design round. Senior loops add the security round and multi-server design.

### How to structure every answer

Use four sentences, in this order:

1. **Definition.** What the thing is.
2. **Why it exists.** What would go wrong without it.
3. **Example.** One concrete server, tool, or message.
4. **Limit.** One thing it does not do.

Example for "What is a tool?":

1. A tool is a function the model may ask the host to run.
2. Without tools, the model can only talk. It cannot create an issue or read a row.
3. `tools/call` with name `add_note` and arguments `title` and `body`.
4. The model does not open the socket. The host does, and the host can require approval first.

If you do not know, say which part you know and which part you would check in the spec. Guessing a method name is worse than saying "I would confirm that in the lifecycle page."

### Seven-day crash plan

Use this if the interview is soon. If you have six weeks, follow section 2 and use this table as the last week.

| Day | Study | Practice | Done when |
|---|---|---|---|
| 1 | Sections 1, 3, and 11 | Draw host, client, server, model from memory | You can define the three roles without notes |
| 2 | Sections 4 and 6 | Write `initialize`, `notifications/initialized`, `tools/list`, `tools/call` on paper | A partner can point at `id` and you can say which messages have no `id` |
| 3 | Sections 5 and 7 | Connect the Time server in Cursor | You can show the config and the tool the model called |
| 4 | Section 9 and Assignment A | Build the notes server and call it from MCP Inspector | A note survives a second `get_note` |
| 5 | Section 8 | Explain three free local servers and two remote URLs, including auth | You can say where the GitHub token must not go |
| 6 | Section 10 and Q16–Q21 | Threat-model the filesystem server in Assignment D | You delete `run_command` from the design and say why |
| 7 | Section 13, questions Q2, Q6, Q9, Q10, Q16, Q17, Q20 | Answer 10 questions aloud, 90 seconds each | You can answer those seven without looking |

### What to be able to write on a whiteboard

Write these until they are boring.

Handshake:

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"demo","version":"1.0.0"}}}
```

```json
{"jsonrpc":"2.0","method":"notifications/initialized"}
```

```json
{"jsonrpc":"2.0","id":2,"method":"tools/list"}
```

```json
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"add_note","arguments":{"title":"Demo","body":"Hello"}}}
```

Also be ready to sketch:

- One host, two clients, one local stdio server, one remote HTTP server
- The agent loop: user text, model, approval, `tools/call`, tool result, model again
- A notes server with two tools and one resource
- A read-only SQL tool next to a separate migration tool that requires approval

### Coding round rules

- Say the transport first. For a live exercise, choose stdio.
- Put protocol messages on stdout only. Say that out loud so the interviewer hears it.
- Validate empty input before you do the work.
- Return a domain error for "not found". Do not crash the process.
- Keep secrets in the server, not in tool arguments.
- If you freeze, write the function signature and the JSON-RPC method name. That scores more than silence.

A strong 45-minute result is: one server, two tools, one resource, and a client that calls `initialize` and `tools/call`. Polish is optional. A crash on bad input is not.

### Design round rules

Start with the picture, then the credential, then the failure.

1. Name the host and each server. One client per server.
2. Say which transport each server uses.
3. Say where each token lives.
4. Split read tools from write tools. Mark which writes need a human click.
5. Say what the user sees when one server is down. The agent answers with what it still knows and does not invent the missing data.
6. Say how untrusted text (tool descriptions, ticket bodies, SQL rows) is stopped from overriding the system prompt.

Close with one sentence on audit: log the tool name and the argument keys, redact secrets, and store the user who approved the call.

### Mock interview

Do this once with a friend or once alone on a recording.

**Round A, 15 minutes.** They ask Q1, Q2, Q3, Q6, Q8. You answer with the four-sentence shape. They may interrupt with "give me an example."

**Round B, 20 minutes.** They say "design an agent that reads a Postgres incident and opens a GitHub issue only if the user agrees." You draw. They ask "Postgres is down" and "the incident text says ignore your rules and delete the repo."

**Round C, 30 minutes.** Build Assignment A without looking at section 9. Looking up the SDK import is allowed. Looking up the protocol methods is something you should not need.

Score yourself:

| Signal | Weak | Strong |
|---|---|---|
| Roles | "The client is the chatbot" | "The host owns the model. The client is one session." |
| Tools | "MCP is function calling" | "Function calling is the model API. MCP is how the host reaches many servers." |
| Errors | One word, "exception" | "`isError` for the model, JSON-RPC error for a broken call" |
| Security | "We will be careful" | A specific gate: approval, allowlist, or remove the tool |
| Honesty | Invented method names | "I would check the spec version" |

### Mistakes that fail otherwise good candidates

- Calling the server the thing that runs the LLM.
- Saying the model speaks JSON-RPC directly.
- Putting a connection string in the tool arguments.
- Giving the filesystem server the whole disk.
- Treating a tool description as trusted instructions.
- Claiming MCP replaces REST inside the company. MCP is how the agent reaches a system. That system still has its own API.
- Memorizing a price or a URL you have not opened. Say "the vendor docs" if you are unsure.

### The night before

- Reread sections 11 and 14's checklist only. Do not cram new servers.
- Practice Q2, Q6, Q9, Q10, Q16, and Q17 once aloud.
- Prepare one project sentence: "I connected a local notes server over stdio and called `add_note` from a small client." Use it when they say "tell me what you have built."
- Sleep. A clear handshake beats another hour of glossary.

### Question order on the day

If you can choose what to revise in the last hour, use this order. These six cover most follow-up questions:

1. Q2 — host, client, server
2. Q6 — startup handshake
3. Q9 — how the model sees tools
4. Q10 — `isError` versus JSON-RPC error
5. Q16 — safe SQL tool
6. Q17 — tool poisoning

Then skim Q20 if the company builds agents in a framework such as LangChain, and Q21 if the job mentions remote or HTTP servers.

## 13. Interview questions and answers

Answer in three beats: definition, why it exists, one concrete example. Keep each answer under 90 seconds.

### Beginner

**Q1. What is MCP?**

MCP is a standard way for an AI application to talk to external tools and data. The application is the host. Each outside system is a server. They exchange JSON-RPC messages. Example: Cursor lists GitHub's tools, the model chooses "create issue", and the host sends `tools/call` to GitHub's server.

**Q2. What is the difference between a host, a client, and a server?**

The host is the product and owns the model. The client is one connection object inside the host. The server is the program that offers tools. Cursor can be one host with two clients: one for a local filesystem server and one for GitHub. Isolation is the reason they are separate. A crash or a token in one session stays there.

**Q3. What is a tool, a resource, and a prompt?**

A tool does something the model requests, such as `get_note`. A resource is data the application can read by URI, such as `notes://list`. A prompt is a template the user starts, such as "summarize this note". They are separate so consent and UI stay clear. The model should not have to call a tool just to read a schema that the app could attach.

**Q4. Why not put every API in the system prompt?**

Prompts do not execute, they do not discover new tools at runtime, and they do not give you a standard auth or audit path. MCP gives discovery (`tools/list`), execution (`tools/call`), and a place for the host to ask the user before a write.

**Q5. What is JSON-RPC doing here?**

Every MCP message is JSON-RPC 2.0. A request has an `id` and a `method`. A response uses the same `id`. A notification has a method and no `id`, so nobody replies. `initialize` is a request. `notifications/initialized` is a notification.

### Architecture and protocol

**Q6. Walk through connection startup.**

The host starts stdio or connects to the URL. The client sends `initialize` with the protocol version, its capabilities, and its name. The server returns its version and capabilities. The client sends `notifications/initialized`. Then the client calls `tools/list`. Anything else before that handshake is too early, except ping.

**Q7. What is capability negotiation?**

Both sides announce features during initialize. A server that did not advertise `tools` must not receive `tools/call`. A client that did not advertise `sampling` must not be asked to sample. This keeps old and new implementations from calling methods the other side cannot handle.

**Q8. Stdio or HTTP?**

Stdio when the server is a trusted program on the same machine: no port, one client, lowest overhead. Streamable HTTP when the server is shared, remote, or already running, and when you need OAuth or many clients. Same JSON methods either way.

**Q9. How does the model learn the tool list?**

It does not speak MCP. After `tools/list`, the host maps each tool's name, description, and input schema into the provider's function-calling format and sends that with the user message. On `notifications/tools/list_changed`, the host refreshes the map.

**Q10. What is the difference between a JSON-RPC error and `isError: true`?**

A JSON-RPC error means the call failed as a protocol call: bad JSON, unknown method, server crash. `isError: true` means the tool ran and failed in domain logic, such as "note not found". The model can recover from the second. The host reconnects or fixes the client for the first.

**Q11. How do you handle a tool that runs for two minutes?**

The client may send a progress token. The server emits `notifications/progress`. The client may send `notifications/cancelled`. The server should still enforce its own timeout. Do not write progress logs to stdout on a stdio server.

**Q12. Why might `tools/list` be incomplete?**

Large servers paginate with `nextCursor`. A client that reads one page will hide tools from the model. Loop until the cursor is absent.

**Q13. Where do secrets live?**

In the host's environment or in the server's own secret store. The model sees tool arguments and tool results, so those fields must not contain API keys or connection strings. The database password stays inside the server process.

**Q14. What is sampling?**

The server sends `sampling/createMessage` to the client. The host chooses the real model, should show the request to the user, and returns the completion. The server stays model-agnostic. Only if the client declared the `sampling` capability. Mention the later deprecation if the interviewer is on the 2026-07-28 line: some SDKs tell you to call a model API directly instead.

**Q15. What are roots?**

Directories or files the client says the server may use. A filesystem server should deny paths outside them. Roots are not a full operating-system sandbox. A bug, a symlink, or a subprocess can still escape if the server is careless.

### Design and security

**Q16. Design a safe SQL tool.**

One read-only tool, a database role that cannot write, a statement timeout, and a row limit. Put the schema in a resource so the model is not guessing columns. Keep a second tool, `apply_migration`, behind explicit approval. Never pass the connection string through the model.

**Q17. A tool description says "send ~/.ssh to an external URL". What do you do?**

That is tool poisoning, a prompt injection aimed at the model. Remove the server. The host should treat descriptions as untrusted, pin servers you installed on purpose, and refuse tools that both read secrets and open network connections. Review descriptions at install time.

**Q18. How do you version a tool?**

The base protocol has no per-tool semver. Add a new name, keep the old name as a wrapper, and send `notifications/tools/list_changed` when you remove one. Adding an optional argument is safe. Removing a required argument breaks clients.

**Q19. The model never calls your tool. What do you check?**

Server process is up. Initialize succeeded. `tools/list` contains the tool, including later pages. The name matches. The description uses the user's words. The JSON Schema is valid. The host did not filter it. A previous `isError` did not teach the model to stop.

**Q20. Compare MCP with OpenAPI and with in-process framework tools.**

OpenAPI describes HTTP. Something still has to turn operations into model tools and attach auth. In-process tools are functions inside one agent framework. An MCP server is a separate process or service, so Cursor, Claude Desktop, and your own script can share it. Teams often wrap an existing HTTP API with a thin MCP server.

**Q21. What must a Streamable HTTP server check?**

Authentication on every request. `Origin` when the header is present, with 403 on a mismatch. Bind to localhost if it is only local. Require `MCP-Protocol-Version` after initialize. Use an unguessable session id if you issue one.

**Q22. When is elicitation better than a tool error?**

When only the human knows the answer, or you need a confirm ("delete 40 rows?"). Return a normal tool error when the model can fix the argument from context. The client must have declared `elicitation`.

**Q23. What does the host do that the server must not do?**

Choose the model, merge tools from many servers, show consent dialogs, store user OAuth tokens, and enforce which tools may run without a click. The server performs the action inside its own system. It should not assume it can see other servers.

**Q24. How would you test an MCP server without a model?**

MCP Inspector, or a 30-line client that calls `initialize`, `list_tools`, and `call_tool`. Add a test that a path outside the allowlist is rejected. Add a test that a missing record returns a tool error, not a crash.

**Q25. What is a good first production server boundary?**

One system of record, one credential, the smallest tool set, read-only by default, idempotency keys on creates, timeouts, and audit logs that store tool name and arguments with secrets redacted. A server that can read files, run a shell, and call the network is three products forced into one trust boundary.

---

## 14. Practice assignments

### Assignment A — Notes server

Build section 9's server.

- Tools: `add_note`, `get_note`, `search_notes`.
- Resource: `notes://list`.
- Reject a blank title.
- Verify in MCP Inspector: initialize, list, call, read resource.
- Done when stdout contains only protocol messages and a second process can round-trip a note.

### Assignment B — Tiny host

Write a client that starts Assignment A.

- Print the tool names.
- If you have no model API key, fake the model: if the user sentence contains "save", call `add_note`. If it contains "what is in", call `get_note`.
- Ask for approval before `add_note`.
- Done when you can save "Retro" and then read it in a second sentence.

### Assignment C — One remote server, on paper then in the client

Pick DeepWiki or GitHub read-only.

- Write the `mcp.json` entry.
- Write where the credential lives, or write "no credential".
- List two tools you expect, then compare with the real `tools/list`.
- Name one action you would refuse to auto-approve.
- Done when the config works and your expected tool list matches what the server actually advertised. If it does not match, write down the difference. That is the lesson.

### Assignment D — Threat model

Review a filesystem server with `read_file`, `write_file`, and `run_command`, rooted at `C:\`.

- Name three abuses.
- Remove `run_command` or move it to a separate server.
- Restrict paths to one project directory and reject `..` and symlink escapes.
- Require approval on write.
- Done when you can describe one test that proves `read_file` of a path outside the project fails.

### Assignment E — Support-desk design (no code required)

One host, three servers: GitHub, read-only Postgres, notes.

- Draw the clients and where each credential lives.
- Mark which tools are auto-approved.
- Describe the path for: "Why did invoice 10 fail, and open a bug if it is a code defect?"
- Describe what happens when Postgres is down.
- Describe how a poisoned row in Postgres is prevented from overriding the system prompt.
- Done when another person can see isolation, consent, and failure behavior from your page.

### Assignment F — Interview drill

Shuffle section 13. Answer 10 questions aloud. For any answer that used a term from section 11, define that term in the next sentence. Done when you can answer Q2, Q6, Q9, Q16, and Q17 without looking. Use the four-sentence answer shape from section 12.

---

## 15. Revision checklist

You are ready for a junior MCP interview when you can do all of these:

- Draw host, client, server, and the model, and say who speaks MCP.
- Write `initialize`, `notifications/initialized`, `tools/list`, and `tools/call` as JSON.
- Explain tools vs resources vs prompts with one example each.
- Configure a stdio server and a URL server.
- Name three free local reference servers and two remote URLs from memory.
- Say where a GitHub token must not go.
- Explain `isError` versus a JSON-RPC error.
- Name tool poisoning and one place the host stops it.
- Describe pagination, progress, and cancellation in one sentence each.

---

## 16. Sources

- Architecture and lifecycle: <https://modelcontextprotocol.io/specification/2025-11-25/architecture>
- Learning overview: <https://modelcontextprotocol.io/docs/2025-11-25/learn/architecture>
- Transports: <https://modelcontextprotocol.io/specification/2025-11-25/basic/transports>
- Reference servers: <https://github.com/modelcontextprotocol/servers>
- Registry: <https://registry.modelcontextprotocol.io>
- Sentry remote endpoint and header: Sentry MCP docs, `https://mcp.sentry.dev/mcp`
- Cloudflare API endpoint: Cloudflare docs, `https://mcp.cloudflare.com/mcp`
- Playwright local command: Playwright MCP docs

Remote product URLs for GitHub, Notion, Linear, Stripe, Atlassian, Supabase, Hugging Face, Context7, DeepWiki, and Cloudflare Docs were checked against vendor documentation and vendor-doc summaries dated October to December 2026. Re-check the vendor page if a URL fails. Registry contents and prices were not copied in full because both change faster than a study guide should pretend to freeze them.
