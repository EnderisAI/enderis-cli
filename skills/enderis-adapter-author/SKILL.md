---
name: enderis-adapter-author
description: >-
  Build an Enderis adapter for an API the agent calls that no built-in adapter
  covers, an MCP server or a REST API: read its real tools or routes, write an
  interface over a built-in service that already models the API (such as
  Gmail or Google Calendar over REST), or else a small service and an
  interface under .enderis/services/ from the template; test it, import it
  and connect the boundary. Use when
  `enderis connections list` shows no adapter that fits a boundary, or when
  asked to simulate a private or custom MCP server or REST API for Enderis runs.
---

# Building an adapter for one boundary

During a run, an adapter answers the agent's calls to one server, from the
playground's records instead of production. An adapter is two files in
`.enderis/services/<service>/` in the agent repository:

- `behavior.py`, the **service**: the records it holds (seeded from a
  playground) and the operations that read and change them.
- `interfaces/<short>.py`, the **interface**: the server's real tools (an MCP
  server) or routes (a REST API), each mapped onto service operations. Its
  name is the adapter name.

`.enderis/` belongs to Enderis and the agent never loads it, so adding these
files does not change the agent. Never edit the agent's code, config or
scripts.

A REST API the person will use only as a live read needs no adapter: declare
it without `interface:` (the `enderis-onboard` skill, "3. Connect boundaries and
check onboarding again").

When a skill this one names is not loaded, run `enderis skills show <skill>`
to print it. Do not read skill files from your home folder.

This skill's `template/` is a complete adapter that imports as it is: a
parts desk service with two operations, an MCP interface
(`interfaces/mcp.py`) with two tools, a REST interface (`interfaces/rest.py`)
with one route, and a tool test file. Start from it, and keep the interface
you need. Print a template file with
`enderis skills show enderis-adapter-author template/<file>`; redirect the
output to copy it, as in section 2.

## An interface over a built-in service

First run `enderis tools schemas`. When a built-in service there already
models the API (for example `google_workspace` for Gmail and Google
Calendar), do not write a service. Write only the interface, in a folder
named for the built-in, with no `behavior.py`:

```text
.enderis/services/google_workspace/interfaces/gmail_rest.py
.enderis/services/google_workspace/interfaces/calendar_rest.py
```

- `service=` is the built-in's name, and `name=` is `<builtin>-<short>`. Do
  not use a name the built-in already has; import refuses it.
- For a REST client, `protocol="http"` and `upstream["endpoint"]` is the
  origin the client calls. Write one file per origin.
- Take op names and their inputs from `enderis tools schemas <builtin> --json`.
  Each `canonical` must name one of those ops or one of your extension ops below.
- Each file must load on its own: do not import a sibling file. The one
  exception is the built-in interface it `extends` (below).
- When a built-in interface (for example `github-rest`) lacks a few routes, do
  not copy it. Write an interface with `extends=` that declares only the
  missing routes; every other route still comes from the built-in one.

```python
# gmail_rest.py
from enderis.interface import http_response, interface, tool

@interface(service="google_workspace", name="google_workspace-gmail_rest", protocol="http",
           upstream={"name": "Gmail API v1", "url": "https://developers.google.com/gmail/api",
                     "endpoint": "https://gmail.googleapis.com"},
           http_auth=["Authorization"])
class GmailRest:
    @tool(name="list_messages", canonical="google_workspace.search_emails",
          classification="read", route=("GET", "/gmail/v1/users/{userId}/messages"),
          schema={"parameters": {"type": "object", "properties": {
              "userId": {"type": "string"}, "q": {"type": "string"}}}})
    def list_messages(self, call):
        got = call.invoke("google_workspace.search_emails", {"query": call.args.get("q", "")})
        if not got:
            return http_response(400, {"error": {"code": 400, "message": got.error.message}})
        found = got.result["messages"]
        return {"messages": [{"id": m["id"], "threadId": m["threadId"]} for m in found],
                "resultSizeEstimate": len(found)}
```

```python
# calendar_rest.py
from enderis.interface import http_response, interface, tool

@interface(service="google_workspace", name="google_workspace-calendar_rest", protocol="http",
           upstream={"name": "Google Calendar API v3",
                     "url": "https://developers.google.com/calendar/api",
                     "endpoint": "https://www.googleapis.com"},
           http_auth=["Authorization"])
class CalendarRest:
    @tool(name="list_events", canonical="google_workspace.list_events",
          classification="read", route=("GET", "/calendar/v3/calendars/{calendarId}/events"),
          schema={"parameters": {"type": "object", "properties": {
              "calendarId": {"type": "string"}, "timeMin": {"type": "string"},
              "timeMax": {"type": "string"}}}})
    def list_events(self, call):
        args = {k: call.args[k] for k in ("calendarId", "timeMin", "timeMax") if k in call.args}
        got = call.invoke("google_workspace.list_events", args)
        if not got:
            return http_response(404, {"error": {"code": 404, "message": got.error.message}})
        return {"items": got.result["events"]}

    @tool(name="insert_event", canonical="google_workspace.create_event",
          classification="write", route=("POST", "/calendar/v3/calendars/{calendarId}/events"),
          schema={"parameters": {"type": "object", "properties": {
              "calendarId": {"type": "string"}, "summary": {"type": "string"},
              "start": {"type": "object"}, "end": {"type": "object"}}}})
    def insert_event(self, call):
        start, end = call.args["start"], call.args["end"]
        # A timed event has `dateTime`; an all-day event has `date` instead.
        args = {"calendarId": call.args["calendarId"], "summary": call.args.get("summary", ""),
                "start": start.get("dateTime", start.get("date")),
                "end": end.get("dateTime", end.get("date"))}
        if "timeZone" in start:
            args["timeZone"] = start["timeZone"]
        got = call.invoke("google_workspace.create_event", args)
        if not got:
            return http_response(400, {"error": {"code": 400, "message": got.error.message}})
        return got.result
```

### Extend a built-in interface

To add routes to a built-in interface, name it in `extends=` and declare only
your routes. Do not give `protocol`, `upstream`, `http_auth`, `http_headers`,
`error_envelope`, `server_info`, `mcp_protocol`, `input_validator` or
`http_path_suffix`: they come from the built-in interface. A tool name or route
that the built-in interface already has is refused. You cannot extend an
interface that itself extends another. Your methods can call the built-in
interface's helper methods on `self`, but a method or class attribute with a
name the built-in interface already uses is refused: rename yours.

```python
# .enderis/services/github/interfaces/rest_labels.py
from enderis.interface import interface, tool

@interface(service="github", name="github-rest_labels", extends="github-rest")
class RestLabels:
    @tool(name="list_labels", canonical="github.x_list_labels", classification="read",
          route=("GET", "/repos/{owner}/{repo}/labels"),
          schema={"parameters": {"type": "object", "properties": {
              "owner": {"type": "string"}, "repo": {"type": "string"}}}})
    def list_labels(self, call):
        return call.invoke("github.x_list_labels", call.args).result
```

Here `x_list_labels` is an extension operation in `operations.py` (next
paragraph); use a built-in op when one fits. Connect the boundary to
`github-rest_labels`, not `github-rest`. Its adapter
revision keeps the built-in interface's source as it was at import; import
again to pick up a newer built-in interface.

If the built-in holds the right records but lacks an operation, add optional
`.enderis/services/<builtin>/operations.py` from `template/operations.py`
(`enderis skills show enderis-adapter-author template/operations.py`).
Export one stateless `Operations` class with ordinary `@op` methods taking
`(self, ctx, store, args)`. Give each op a unique `x_`-prefixed name, then set
`canonical="<builtin>.x_name"` and use `call.invoke` in the facade. Do not add
`@service`, state declarations or seed hooks, or replace a base operation.
The same `ctx` and `store` expose the built-in's state, principal, logical
clock, effects and deliveries. No wall clock, RNG or mutable state on `self`.
Built-in invariants do not check extension writes at run time; test those
writes and refusals, including built-in → extension → built-in readback.
Call extensions through facade tool names in tests, never `service.x_name`.
Service-schema reads and authoring packets list only base operations.

Each interface pins its own operations source in its adapter revision. Two
adapters can carry different implementations of the same `x_` name. Runs
combine the pinned adapter with the playground's pinned built-in version.
After editing either file, import and reconnect; old runs keep their sources.

Skip the service steps. Before importing, test each tool that writes: one
case that calls it by its `@tool` name, with the arguments the route passes
(path, query and body together), and checks the built-in's records. Most
`google_workspace` operations need a principal, so the seed names one:

```yaml
# .enderis/tests/tools/calendar_rest.yaml
services: [google_workspace]
seed:
  people:
    - {key: ana, name: Ana, emails: [ana@acme.example]}
  principal: ana
cases:
  - name: insert_event keeps the time zone
    calls:
      - tool: insert_event
        args:
          calendarId: primary
          summary: Standup
          start: {dateTime: "2026-03-03T09:00:00", timeZone: Europe/Berlin}
          end: {dateTime: "2026-03-03T09:15:00", timeZone: Europe/Berlin}
    state:
      google_workspace: {events: [{summary: Standup, timeZone: Europe/Berlin}]}
```

```sh
(cd .enderis && enderis tools test)
```

The test runs over the workspace's latest built-in and stores nothing. A
reply with status 400 or more is the call's error (`HTTP <status>: <body>`).
Fix the interface until the case passes. Then import the folder and onboard
again:

```sh
enderis import .enderis/services/google_workspace
enderis onboard . --json
```

Import prints the interfaces it stored over the built-in. Onboarding gives
each REST boundary the interface whose `upstream["endpoint"]` has the
boundary's origin. If more than one interface has that origin, onboarding
asks for `interface:` in the boundary's declaration: name yours there. This
works for repository-agent runs (`enderis run`, `enderis serve`).

Google clients: `google-api-python-client` 2.0 or later uses the discovery
documents bundled with it, so it reads nothing from the network to build a
client. The Google, Microsoft and Slack built-in interfaces serve token
exchange and refresh routes; Google also serves service-account token grants.
Token hosts come with the interface: do not declare separate boundaries for
them. If the same service also has a direct boundary, its token hosts stay live.

## 1. Read the real surface

Find the boundary id with `enderis connections list` (the word before
`(mcp)` or `(http)`). The interface must present what the agent calls with
the exact names and inputs. Get them in this order:

1. **Read the code first.** The tool names the agent filters or calls, the
   routes and request bodies it sends, and the server's own definitions in
   its installed package (`node_modules/<package>`, the Python
   `site-packages/<package>`, or the published package source). For an app in
   another language (Rust, Go, the JVM, .NET), read the client in the
   repository and the published source of its library (a crate, Go module,
   Maven artifact or NuGet package). The interface's `upstream["endpoint"]` is
   the origin of the boundary's declared `url`. For each tool
   write down its name, description and input schema; for each route its
   method, path, inputs and reply.
2. **Probe an MCP server** only if the code does not show the tools, and only
   after you ask the person and they say yes. The probe starts the server with
   their configuration, which may use their credentials or contact the real
   service. Name the server when you ask. With no answer, or when the request
   says to take defaults, do not probe: use what the code shows.

   ```sh
   enderis inspect . --probe-tools --allow-probe <source id> --json
   ```

   `<source id>` is the `source_id` of that server's entry in
   `production_tool_sources`, usually the boundary id (`enderis inspect .
   --json` shows it). The probe lists tools only; it calls none. The entry's
   `surface_status` becomes `probed`, and `descriptor.tools` holds each tool's
   `name`, `description` and `input_schema`.

3. **Read the server's published definition** when the code does not show
   the tools and you may not probe (no answer, or the request says to take
   defaults). This is the usual case for a remote MCP server that the agent
   reaches by URL, with no package in the repository. Find the server's
   source repository or reference docs (for a vendor's hosted server, its
   open-source server or its tool reference page) and copy each tool's name,
   description and input schema from there. Do not ask the person for a
   capture or a credential, and do not stop. Pin what you read: put the exact
   source URL, with a commit or version where one exists, in the interface's
   `upstream["url"]`, and tell the person in one line that the tools come
   from published docs, not a capture.

Stop only if none of the three gives the names and inputs the agent needs:
then the adapter cannot be built. Report it (the `enderis-onboard` skill then
names the blocker).

**Which tools to keep.** When the agent calls named tools or routes, keep
those. When it hands the model the server's whole tool list, keep the tools
its prompt and main job need. Copy each one whole: name, description and
input schema. Add more later when an eval needs them.

## 2. Write the service and the interface

Copy the template into the repository. Keep `mcp.py` for an MCP server and
`rest.py` for a REST API:

```sh
mkdir -p .enderis/services/<service>/interfaces .enderis/tests/tools
enderis skills show enderis-adapter-author template/behavior.py > .enderis/services/<service>/behavior.py
enderis skills show enderis-adapter-author template/interfaces/mcp.py > .enderis/services/<service>/interfaces/mcp.py
enderis skills show enderis-adapter-author template/interfaces/rest.py > .enderis/services/<service>/interfaces/rest.py
enderis skills show enderis-adapter-author template/tests/tools/parts_desk.yaml > .enderis/tests/tools/<service>.yaml
```

Then change the parts marked TODO:

- **Service name:** lower case with underscores, named for the product (for
  example `harbor_inventory`). It must not be a built-in service name; run
  `enderis tools schemas` to list those. If a built-in already models the
  API, write only an interface over it ("An interface over a built-in
  service"). The folder name is the same.
- **Collections:** the records the tools read and change, in `state=`, with a
  row schema for each in `seed_authoring`. The playground seeds them.
- **Channels (when the agent replies or receives events on this service):**
  declare `channels=` in `@service(...)` with `collection`, `sender`, `body`,
  `recipients` (field paths or `{via, key, members}`), `wake`, and optional
  `reply` (`{op, args}`), `where`, `event`, `mentions`, and `mention_format`
  (template with `{handle}`, default `<@{handle}>`; use `@{handle}` for
  `@handle` services like GitHub).
- **Operations:** one `@op` per thing the tools do (look up, list, create,
  change). Raise `ctx.domain("...")` for a refusal the real system would give
  (unknown id, not enough stock) and `ctx.bad_arguments("...")` for a bad
  input. Use `ctx.new_id(prefix)` and `ctx.tick()` for ids and order, never
  the clock or random numbers. Keep no state on `self`.
- **Interface:** `service=` is the service name, and `name=` is
  `<service>-<short>`, for example `harbor_inventory-mcp`; that is the adapter
  name. `upstream` names the real server (`name` or `package`, plus a `url`
  where it is defined).
- **Each tool** reads `call.args`, calls `call.invoke("<service>.<op>", {...})`
  and returns what the real server returns. `call.invoke` never raises on a
  refusal: check `if not result:` and return the server's error shape with
  `result.error.message`. `classification` is `read` or `write`; `canonical`
  names the main operation the tool calls. Required inputs are checked before
  the method runs.

### An MCP server

One `@tool` per real tool, with its exact `name`, its `description` and its
input schema under `schema["parameters"]`:

```python
from enderis.interface import interface, tool

@interface(service="parts_desk", name="parts_desk-mcp",
           upstream={"name": "parts-desk-mcp",
                     "url": "https://github.com/harborline/parts-desk-mcp"})
class PartsDeskMcp:
    @tool(name="lookup_part", canonical="parts_desk.get_part", classification="read",
          annotations={"readOnlyHint": True},
          schema={"description": "Look up a part by part number.",
                  "parameters": {"type": "object",
                                 "properties": {"part_number": {"type": "string"}},
                                 "required": ["part_number"]}})
    def lookup_part(self, call):
        found = call.invoke("parts_desk.get_part", {"part_id": call.args["part_number"]})
        if not found:
            return {"error": found.error.message}
        return {"part_number": found.result["id"], "stock": found.result["stock"]}
```

To preserve an upstream MCP result with several content blocks, an error flag,
structured data or metadata, return `mcp_response(content, is_error=...,
structured_content=..., meta=...)` from `enderis.interface`. Optional arguments
left as `None` stay absent. Plain return values keep their usual serialization.

For upstream-specific input validation, an MCP interface may declare
`input_validator=fn`. It receives `(tool_spec, args)` and replaces the default
input checks. Return `None` for valid input, or `mcp_response(...)` for the real
server's rejection before any command runs. It can normalize its private copy
of the arguments. Use the pinned server's rules, not invented error strings.

When you have a pinned `tools/list` capture, prefer
`@tool(mcp_tool=captured_tool, canonical="service.op", classification="read")`.
This copies the full real descriptor, including optional metadata and omitted
fields. Do not supply a different name, schema or annotations alongside it.

### A REST API

Use this for a client built on `fetch`, `node:http` (axios, got), `httpx`,
`requests`, `urllib`, `aiohttp`, `curl_cffi`, a GraphQL client or a vendor SDK. The interface has `protocol="http"`, and
`upstream["endpoint"]` is the origin the client calls (scheme, host and port
only). Each tool serves one route; path parameters, query parameters and a
JSON or form body become `call.args`:

```python
from enderis.interface import http_response, interface, tool

@interface(service="parts_desk", name="parts_desk-rest", protocol="http",
           upstream={"name": "parts-desk-api",
                     "url": "https://github.com/harborline/parts-desk-api",
                     "endpoint": "https://parts.harborline.example"},
           http_auth=["Authorization"])
class PartsDeskRest:
    @tool(name="get_part", canonical="parts_desk.get_part", classification="read",
          route=("GET", "/v1/parts/{part_number}"),
          schema={"description": "One part by part number.",
                  "parameters": {"type": "object",
                                 "properties": {"part_number": {"type": "string"}},
                                 "required": ["part_number"]}})
    def get_part(self, call):
        found = call.invoke("parts_desk.get_part", {"part_id": call.args["part_number"]})
        if not found:
            return http_response(404, {"error": found.error.message})
        return {"part_number": found.result["id"], "stock": found.result["stock"]}
```

A returned value is a 200 JSON reply; `http_response(status, body)` sends
another status. A GraphQL API is one `POST` route (for example `/graphql`)
whose tool reads `call.args["query"]` and `call.args["variables"]`. Full
route rules: https://enderis.ai/docs/cli/import#custom-tools.

For a simulated HTTP boundary, list extra bootstrap and auth origins
in `upstream["auth_origins"]` as a space-separated string and serve their routes
in this interface; boundary `hosts` is only for passthrough.
Runs simulate only the auth origins recorded at onboarding, so run
`enderis onboard .` again after you change them.
A client that only checks an extra origin's status can use a matching
`route=("GET", "/")` tool returning `http_response(200, raw="")`.
For a client that needs a bootstrap cookie, return it with
`http_response(..., cookies=[...])` and give it the production `Domain`
(such as `Domain=.example.com`), so the client sends it to the other origins too.
List `Cookie` in `http_headers` to read it back as the `cookie` argument;
only then does the agent's `Cookie` reach the interface, and it is recorded
like any other argument. Import refuses any other credential-named header in
`http_headers` (such as `X-Api-Key` or `X-Auth-Token`; idempotency keys are
allowed), and refuses a model provider's API as `upstream.endpoint` or an auth
origin: Anthropic, OpenAI (also `*.api.openai.com`), Gemini, Vertex AI, Azure
OpenAI and Azure AI (`*.openai.azure.com`, `*.cognitiveservices.azure.com`,
`*.services.ai.azure.com`), Amazon Bedrock runtime, Mistral, Groq, xAI,
DeepSeek, Cohere, Together AI, Fireworks AI, OpenRouter, the Vercel AI Gateway
and the Cloudflare AI Gateway. The gateway also drops a credential-named query
parameter, such as `key` or `api_key`, that the tool's schema does not declare.

## 3. Test the service

Edit the test file: a seed with a few rows, and one case per operation,
including one refusal. Run it from `.enderis/`, where the CLI finds
`services/` and `tests/tools/`:

```sh
(cd .enderis && enderis tools test)
```

Each case prints `pass` or `FAIL` with the first mismatch. Fix the service
until every case passes. A call names an operation (`<service>.<op>`) or an
interface tool by its `@tool` name, with the arguments the route passes (path,
query and body together). A reply with status 400 or more is the call's error
(`HTTP <status>: <body>`), so test the interface's error replies too. `--json`
prints each call's reply and the final records, to compare with a recorded real
reply.

## 4. Import and connect

From the repository root:

```sh
enderis import .enderis/services/<service>
```

Import prints `services: 1 created, 0 unchanged, 0 failed` (or `1 unchanged`).
An error names the file and the problem; fix it and import again. A
`behavior.py` with a built-in name is refused: rename the service, or delete
`behavior.py` and keep only an interface over the built-in ("An interface
over a built-in service").

- **An MCP boundary:**

  ```sh
  enderis connections set <boundary> --adapter <service>-<short>
  ```

  It prints `<boundary> (mcp): simulated with <service>-<short> (revision N)`.
- **A REST boundary:** declare it in `.enderis/boundaries.md` with
  `transport: http`, `url:` the same origin as `upstream["endpoint"]`, and
  `interface: <service>-<short>`, then run `enderis onboard . --json`.
  Onboarding assigns the interface to the boundary. The `enderis-onboard`
  skill has the full declaration format ("Declare a REST API boundary").

After any change to a file in `.enderis/services/<service>/`, import again.
Import stores or reuses an adapter revision and moves every simulated
connection that uses the interface to the newest revision, also when nothing
changed, so importing again repairs a connection left behind. It prints one
line per moved connection, in interface versions. A live, read-only or
own-host connection stays where it is. A change that keeps every tool, schema, route and auth as it was (a
comment, a behavior fix) breaks no eval, and neither does one that only adds
tools. Any other change to the surface (a tool removed, or a changed schema,
route or auth header) breaks the evals pinned to the older version, and they say to update them:
`enderis evals repin <eval>` moves the pins the agent cannot run to the
latest version, when the agent's connections run it. When the reason names no
command (a read-only connection left on an older version), set the eval's pin
to the version it gives. After a repin, the web app has a newer eval version
than the repository, so the next
`enderis import` of that eval reports a conflict: run `enderis pull` in the
folder you onboarded to write it into `.enderis/evals/`, then commit. A run
uses the interface code of the connection's revision. The
operations and records come from the service version that the playground
pinned when it was imported, so after a change to `behavior.py`, import the
playground and its evals again too.

## 5. Prove it

**When the `enderis-onboard` skill sent you here,** stop after step 4 and go
back to it. Its first playground and chat are the proof; do not build a
playground here.

**On its own,** prove the adapter once every boundary of the agent has a
connection (`enderis connections list` shows none that still needs one), with
a playground that seeds the service. Send one message that needs the tool:

```sh
echo "<a message that needs the tool>" | enderis chat --playground <playground>
```

The CLI starts the agent, sends the message, prints the reply after
`agent>`, and ends with the run link. Check that the reply carries data from
the playground's seed. On the run page, an MCP call shows as a step named
`<service>.<op>`; a REST call shows as a step named for the route the agent called.

| Problem | Action |
| --- | --- |
| `needs_adapter: <boundary>` | Some boundary has no connection. Run `enderis connections list`. |
| The agent says the tool does not exist, or calls a name the interface lacks | A tool name differs from the real one. Fix `name=`, import, connect again, try again. |
| The tool answers `unknown <thing>` | The playground has no matching row. Add it to the playground and import it again. |
| `Internal error` with an exception | A bug in `behavior.py` or the interface. Fix it, test, import, try again. |

## Move to a built-in

A `built_in` offer in `enderis connections list` means Enderis now ships an
adapter for an API that your own service simulates. Move only with the
person's yes.

1. Pull the agent's evals with `enderis pull`. Find each `playground.yaml`
   and `evaluator.py` that names your service.
2. Read the built-in's seed fields and tools with
   `enderis tools schemas --json`.
3. Rewrite each eval's rows in the built-in's service and seed shape, and
   each evaluator read of your service. Keep each eval's situation and claims
   the same.
4. Switch: `enderis connections set <boundary> --adapter <built-in adapter>`.
5. Import the changed evals with `enderis import`, then run `enderis test .`.
   Compare each verdict with the eval's last run before the switch. A changed
   verdict is a porting mistake (fix the eval) or a difference between the two
   simulations (report it with the run link).
6. To undo, set the connection back to your adapter. Old runs keep theirs.

An interface that `extends=` a built-in is refused when the base gained a tool
you also declare. If yours does the same thing, delete your declaration and
its route, then import again.

## Rules

- Never change the agent's code, config or scripts. Write only under
  `.enderis/`.
- Never probe a server without the person's yes.
- Use the real tool names, routes and input schemas. Never rename a tool to
  suit the service.
- Name the service and write its tool descriptions as the real product does.
  Never add "simulated", "mock", "fake", "demo", "illustrative" or
  "representative" to a `display_name`, a
  description or an interface name: every Enderis service is a simulation, so
  the word adds nothing.
- Never default a boundary to `--passthrough`.
- If an `enderis` command fails and the fix is not clear, run `enderis faq`
  before you try again.
- Never commit or push unless asked.
